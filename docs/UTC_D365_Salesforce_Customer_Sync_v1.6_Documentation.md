# UTC Dynamics 365 F&O to Salesforce Real-Time Customer Sync (v1.6)
**Technical Architecture, Add & Update Process Specification, and Operations Guide**

| Attribute | Value |
|---|---|
| **Integration Model** | `UTCIntegration` (Microsoft Dynamics 365 Finance & Operations — X++) |
| **Target Legal Entity** | `utc` |
| **Target API Version** | Salesforce Customer Push Apex REST API **v1.6** (`/services/apexrest/utc/v1/customers`) |
| **Execution Mode** | Real-time non-blocking (`onTtsNotifyCommit` + `Global::runAsync`) + Scheduled Batch Sweep (up to 200 customers/call) |
| **Scope** | Event-driven **New Customer Add** and **Existing Customer Update** (coexists with Dynamics Connector batch sync; zero unsolicited backfill of untouched records) |

---

## 1. Executive Overview

The `UTCIntegration` package provides real-time, non-blocking synchronization of B2C Person customers from **Dynamics 365 Finance & Operations (D365 F&O)** in legal entity `utc` to **Salesforce / Data Cloud**.

Using a single unified endpoint and full-record `CustomersV3`-aligned JSON payload, the integration handles both **New Customer Creation (Add)** and **Existing Customer Modification (Update)**:
* **Non-Blocking ERP & POS Transactions:** Database triggers never make synchronous HTTP calls inside an active SQL transaction (`ttsLevel > 0`). Instead, changes append a lightweight `Pending` row to `UTCSFCustomerPushQueue` and dispatch an asynchronous background worker (`Global::runAsync`) only **after** the outer database transaction commits (`appl.onTtsNotifyCommit`).
* **Coexistence with Dynamics Connector:** Deploying or enabling this integration never bulk-pushes untouched historical customers. Records are pushed strictly when a real-time create or update event occurs in D365. Customers previously loaded into Salesforce via the Dynamics Connector are matched automatically in Salesforce (by `PartyNumber` / `CustomerAccount`) and updated seamlessly on their first real-time change in D365.
* **Zero `CustTable` Lock Contention:** Returned Salesforce IDs (`SalesforceAccountId`, `SalesforcePersonContactId`), sync state, and B2C marketing consent flags are stored in a dedicated companion table (`UTCSFCustomerState`) rather than modifying `CustTable` during background HTTP callbacks—preventing `UpdateConflict` exceptions for POS cashiers and Accounts Receivable users.

---

## 2. Customer Eligibility & Group Scope Rules

A `CustTable` record in D365 is evaluated by `UTCSFCustomerPushService.isEligibleCustomer()` before enqueueing and again before outbound transmission:

| Rule # | Check | Add (New Customer) | Update (Existing Customer) |
|---|---|---|---|
| **1** | **Integration Enabled** | `UTCSFIntegrationParameters.IsEnabled == Yes` | `UTCSFIntegrationParameters.IsEnabled == Yes` |
| **2** | **Legal Entity** | `CustTable.DataAreaId == "utc"` | `CustTable.DataAreaId == "utc"` |
| **3** | **Party Type** | `DirPerson` (`PartyType == "Person"`; skips Organizations) | `DirPerson` (`PartyType == "Person"`; skips Organizations) |
| **4** | **Name Populated** | `DirPersonName.FirstName != ""` OR `LastName != ""` | `DirPersonName.FirstName != ""` OR `LastName != ""` |
| **5** | **Customer Group** | Must be in `InScopeCustomerGroups` (default: **`Retail`, `B2C E-Comm`, `Service`, `Staff`**; `Cash` is excluded) | Current `CustGroup` is in-scope, **OR** previous `orig().CustGroup` was in-scope (e.g., `Retail` → `Coops`), **OR** customer was previously synced (`UTCSFCustomerState.IsSynced == Yes`) |

> **Why Out-of-Scope Group Transitions Are Pushed on Update (v1.6 Rule):**
> When an existing B2C customer in `Retail`, `B2C E-Comm`, `Service`, or `Staff` is moved to an out-of-scope group (such as `Coops`), D365 **must** send the update with the new `CustomerGroupId` (`"Coops"`). Salesforce v1.6 updates the customer's group, returns `status: "updated"` with a warning, and automatically excludes the customer from all Data Cloud marketing audiences. Conversely, customers created in `Coops` from the start are never pushed.

---

## 3. Process Flows: Add, Update, and Batch Sweep

### 3.1 Process A — New Customer Creation Flow (Add Process)

When a customer is created in D365 HQ, Retail POS (RTS), or OData (`CustomersV3`), D365 inserts Global Address Book (GAB) records before or alongside `CustTable` inside a transaction:

1. **Sequence of Inserts inside TTS (`ttsLevel > 0`):**
   * When `DirPersonName` and `LogisticsElectronicAddress` are inserted *before* `CustTable` exists, `UTCSFCustomerChangeHandler` sees no linked `CustTable` yet and safely no-ops.
   * When `CustTable` is inserted (`CustTable_onInserted`), `UTCSFCustomerChangeHandler::tryEnqueueCustTable()` validates base Person + in-scope `CustGroup` eligibility, resolves `SourceChannel` (`POS`, `ECOM`, `SERVICE`, or `""`), inserts a `Pending` row into `UTCSFCustomerPushQueue`, and registers the `RecId` with `UTCSFPostCommitDispatcher`.
   * *(Case where Contact/Address is inserted in a separate step after `CustTable`)*: If a user creates `CustTable` first and then adds phone/email/address rows, any rapid pending queue items for the same customer are automatically coalesced so Salesforce receives the complete latest record.
2. **Post-Commit Async Push:**
   * If the D365 transaction aborts (`onTtsNotifyAbort`), the in-memory pending set is cleared and the database rollback removes the `UTCSFCustomerPushQueue` row—nothing is sent to Salesforce.
   * When the outer transaction commits (`onTtsNotifyCommit`), if 5 or fewer queue items were created in that transaction, `Global::runAsync` immediately launches `UTCSFCustomerPushBatchService::processQueueItemAsync` on a background thread. (Bulk imports of >5 records per transaction are left `Pending` for the scheduled batch job to push in chunks of up to 200.)
3. **Salesforce Creation & State Persistence:**
   * `UTCSFCustomerPushService` builds the UTF-8 JSON payload and `POST`s to `/services/apexrest/utc/v1/customers`.
   * Salesforce creates the Person Account (or matches an existing online/POS profile), returning `status: "created"` (or `"updated"` / `"merged"`), `salesforceAccountId`, and `salesforcePersonContactId`.
   * D365 writes an immutable audit record to `UTCSFCustomerPushLog`, marks `UTCSFCustomerPushQueue` as `Succeeded`, and upserts `UTCSFCustomerState` (`IsSynced = Yes`).

```mermaid
sequenceDiagram
    autonumber
    actor User as POS / E-Comm / D365 User
    participant DB as D365 TTS (GAB + CustTable)
    participant Handler as UTCSFCustomerChangeHandler
    participant Queue as UTCSFCustomerPushQueue
    participant Disp as UTCSFPostCommitDispatcher
    participant Async as Async Worker (runAsync)
    participant SF as Salesforce API (v1.6)
    participant State as UTCSFCustomerState & Log

    User->>DB: Create Person Customer in company 'utc'
    Note over DB: 1. DirPerson & DirPersonName inserted<br/>2. Primary Phone/Email/Address inserted<br/>3. CustTable inserted
    DB->>Handler: CustTable_onInserted
    Handler->>Handler: Check IsEnabled, utc, Person, Name,<br/>In-Scope Group (Retail / B2C E-Comm / Service / Staff)
    alt Eligible B2C Customer
        Handler->>Handler: resolveRetailContext() -> POS / ECOM / SERVICE / ""
        Handler->>Queue: enqueue() -> Insert Pending row
        Handler->>Disp: registerQueueItemForCommit(queueRecId)
        DB-->>User: Transaction Committed (UI/POS returns immediately)
        DB->>Disp: appl.onTtsNotifyCommit()
        Disp->>Async: Global::runAsync(processQueueItemAsync)
        Async->>Queue: markProcessing(queueRecId) + Coalesce check
        Async->>Async: buildPayloadJson() (Full CustomersV3 UTF-8 record)
        Async->>SF: POST /services/apexrest/utc/v1/customers (Bearer + X-Request-Id)
        SF-->>Async: HTTP 200 { status: "created", salesforceAccountId: "001..." }
        Async->>State: Write UTCSFCustomerPushLog + Upsert UTCSFCustomerState (IsSynced=Yes)
        Async->>Queue: markSucceeded()
    else Not Eligible (e.g. Organization or Out-of-Scope Group)
        Handler-->>DB: Skip (no queue entry)
        DB-->>User: Transaction Committed
    end
```

---

### 3.2 Process B — Existing Customer Modification Flow (Update Process)

In D365 F&O, customer attributes span six normalized tables. Updating an existing customer works across all of them while obeying Salesforce v1.6's timestamp, channel-ownership, and consent rules:

1. **Change Detection Across Normalized Tables:**
   * **`CustTable` (`CustTable_onUpdated`):** Fires when `CustGroup`, `Blocked` (On-Hold status), `Party`, or `AccountNum` changes. If `CustGroup` changes from an in-scope group (`Retail`) to an out-of-scope group (`Coops`), `wasInScopeBeforeUpdate` sets `AllowOutOfScopeGroup = Yes` on the queue record.
   * **`DirPersonName` (`insert` / `update` CoC):** Fires when `FirstName`, `MiddleName`, or `LastName` changes.
   * **`DirPerson` (`update` CoC):** Fires when `Name`, `NameAlias`, `Gender`, `LanguageId`, `PrimaryContactPhone`, or `PrimaryContactEmail` changes.
   * **`LogisticsElectronicAddress` (`insert` / `update` / `delete` CoC):** Fires when a **primary** `Phone` or `Email` (`IsPrimary == Yes` before or after edit) has a change to `Locator`, `IsPrimary`, `IsMobilePhone`, or `Type`.
   * **`LogisticsPostalAddress` (`insert` / `update` / `delete` CoC):** Fires only when a **primary** party postal address (`DirPartyLocation.IsPrimary == Yes`) changes `City` or `CountryRegionId` (edits to secondary delivery addresses are ignored).
   * **`UTCSFCustomerState` (`insert` / `update`):** Fires when `ConsentSms`, `ConsentWhatsApp`, or `ConsentEmail` changes. Automatically stamps a strictly newer UTC `ConsentCapturedDateTime` before saving and enqueues the customer.
2. **Main-Account Routing for Multi-Account Parties:**
   * When a GAB record (`DirPerson`, `DirPersonName`, `LogisticsElectronicAddress`, `LogisticsPostalAddress`) changes, `UTCSFCustomerChangeHandler` queries all linked `CustTable` rows in `utc` **ordered by `CreatedDateTime ASC, RecId ASC`** so the customer's oldest/main D365 account is always pushed first (satisfying Salesforce v1.6's rule that only the main D365 account can update `CustomerGroupId`, `OnHoldStatus`, `Name`, `Mobile`, and `Email`), and populates any additional accounts in `AliasCustomerAccounts`.
3. **Async Coalescing (Preventing Record Locks on Multi-Tab Edits):**
   * Editing a customer in the D365 UI often commits `DirPersonName`, `LogisticsElectronicAddress`, and `CustTable` as separate form datasource writes milliseconds apart.
   * Before making an HTTP call, `processQueueItemAsync` checks whether a newer `Pending` row (`RecId > current`) already exists for the same `CustAccount`. If so, it marks the older queue item `COALESCED` (carrying forward `AllowOutOfScopeGroup` if set) so only the final state is sent—avoiding concurrent Salesforce `UNABLE_TO_LOCK_ROW` (`status: "retry"`) collisions.
4. **Composite `ModifiedDateTimeCustTable`:**
   * Because GAB and consent edits do **not** update `CustTable.ModifiedDateTime` in SQL, `resolveEffectiveModifiedDateTime()` sends the **maximum UTC timestamp** across `CustTable.ModifiedDateTime`, `CustTable.CreatedDateTime`, `DirPersonName.ValidFrom`, `LogisticsPostalAddress.ValidFrom`, `UTCSFCustomerState.ConsentCapturedDateTime`, and `UTCSFCustomerPushQueue.CreatedDateTime`. Every legitimate update therefore carries a strictly newer UTC timestamp ending in `Z`.

```mermaid
flowchart TD
    subgraph Triggers["1. Real-Time Update Triggers (D365 F&O)"]
        T1["CustTable_onUpdated<br/>(CustGroup, Blocked, Party)"]
        T2["DirPersonName / DirPerson<br/>(First/Middle/Last Name, Gender,<br/>Language, Primary Contact Ptr)"]
        T3["LogisticsElectronicAddress<br/>(Primary Phone / Mobile / Email)"]
        T4["LogisticsPostalAddress<br/>(Primary City / Country)"]
        T5["UTCSFCustomerState<br/>(SMS / WhatsApp / Email Consent<br/>+ Auto-Stamp ConsentCapturedDateTime)"]
    end

    T1 --> CH["UTCSFCustomerChangeHandler<br/>(Order Party Accounts Main/Oldest First)"]
    T2 --> CH
    T3 --> CH
    T4 --> CH
    T5 --> CH

    CH --> ELIG{"Base Person Eligible AND<br/>(In-Scope Group OR<br/>Prior Group In-Scope OR<br/>Already Synced)?"}
    ELIG -- "No" --> IGNORE["Ignore Change"]
    ELIG -- "Yes" --> ENQ["Enqueue Pending Row in UTCSFCustomerPushQueue<br/>(Preserve Original SourceChannel:<br/>ECOM / POS / SERVICE / '')"]

    ENQ --> COMMIT["Outer TTS Commit (onTtsNotifyCommit)"]
    COMMIT --> COAL{"Newer Pending Row<br/>Exists for CustAccount?"}
    COAL -- "Yes" --> SUP["Mark Older Row COALESCED<br/>(Carry AllowOutOfScopeGroup Forward)"]
    COAL -- "No" --> BUILD["Build Full Current Record JSON<br/>- Composite Max ModifiedDateTimeCustTable<br/>- Consent Flags + ConsentCapturedDateTime<br/>- Sibling AliasCustomerAccounts"]

    BUILD --> POST["POST /services/apexrest/utc/v1/customers"]
    POST --> RESP{"Salesforce v1.6<br/>Row Status"}

    RESP -- "updated / unchanged /<br/>created / skipped / merged" --> OK["Queue -> Succeeded<br/>Upsert UTCSFCustomerState<br/>Log Warnings if Present"]
    RESP -- "matched" --> MATCH["Queue -> Succeeded<br/>Log SucceededWithWarnings:<br/>Action Required to Merge D365 Parties"]
    RESP -- "retry (Record Lock)" --> RETRY["Transient Failure (IsPermanentFailure=No)<br/>Increment RetryCount -> Keep Pending for Batch"]
    RESP -- "error (Validation) / HTTP 400" --> ERR["Permanent Failure (IsPermanentFailure=Yes)<br/>Queue -> Failed (Do Not Blind-Retry)"]
```

---

### 3.3 Process C — Recurring Batch Sweep & Bulk Chunking (`UTCSFCustomerPushBatchService`)

Scheduled via **Accounts receivable > Periodic tasks > Process Salesforce Customer Push Queue** (recommended every 2–5 minutes):

1. **Optional Failed Re-queue:** If `Re-queue Failed Records` is enabled, resets failed rows back to `Pending` **only** where `IsPermanentFailure == No` (excluding HTTP 400 and v1.6 row `status: "error"` validation rejections).
2. **Stale Worker Recovery:** Resets any row stuck in `Processing` for >15 minutes (e.g., due to an AOS restart) back to `Pending`.
3. **Per-Customer Coalescing:** Scans `Pending` rows in chronological order, marking older duplicate pending rows for the same `CustAccount` as `COALESCED` and keeping only the latest row (while preserving `AllowOutOfScopeGroup` if any superseded row carried it).
4. **Single or Batched Transmission (1–200 Customers per Call):**
   * If `Customers Per API Call` (`BatchSizePerApiCall`) is `1`, pushes 1 customer per POST.
   * If `Customers Per API Call` is set between `2` and `200`, chunks eligible customers into a single `{"customers": [...]}` POST (mixing creates and updates), correlates each element in `results[]` back to its queue record via `results[i].index`, and writes individual per-customer `UTCSFCustomerPushLog` and `UTCSFCustomerState` records.

---

## 4. Payload Field Mapping & Salesforce v1.6 Business Rules

Always send the **full current customer record** (never partial deltas). Blank optional fields never clear existing data in Salesforce (removing a phone or email in Salesforce must be raised with ConX).

| JSON Field | Type | D365 Source | Add & Update Mapping Logic | Salesforce v1.6 Behavior on Update |
|---|---|---|---|---|
| `dataAreaId` | String | `CustTable.DataAreaId` | Always `"utc"` | Required (`utc`) |
| `CustomerAccount` | String | `CustTable.AccountNum` | D365 Account Number | Matched in step 2; main account controls Group/Hold/POS Contact |
| `PartyNumber` | String | `DirPartyTable.PartyNumber` | GAB Party Number | Primary match key (step 1) |
| `PartyType` | String | `DirPerson` | Always `"Person"` | Required (`Person`) |
| `CustomerGroupId` | String | `CustTable.CustGroup` | Current D365 Customer Group (including out-of-scope group like `"Coops"` on transition) | Updated if sent by main account; out-of-scope group excludes customer from marketing |
| `PersonFirstName` | String | `DirPersonName.FirstName` | UTF-8 string (Arabic preserved) or `""` | Replaced for `POS`/`SERVICE`/`MIGRATION`/`CALLCENTER`; filled only if empty for `ECOM` |
| `PersonMiddleName` | String | `DirPersonName.MiddleName` | UTF-8 string or `""` | Same channel ownership rule as First Name |
| `PersonLastName` | String | `DirPersonName.LastName` | UTF-8 string or `""` | Same channel ownership rule as First Name |
| `NameAlias` | String | `DirPartyTable.NameAlias` | Search name / alias or `""` | Updated when non-blank |
| `PersonGender` | String | `DirPerson.Gender` | `"Male"`, `"Female"`, `"NonSpecific"`, or `""` when unknown | Filled only when empty in Salesforce (sending `""` avoids locking `"Unknown"`) |
| `LanguageId` | String | `DirPartyTable.LanguageId` | Language code (defaults to `"en-US"`) | Updated when non-blank |
| `PrimaryContactPhone` | String | `LogisticsElectronicAddress.Locator` | Primary phone via `DirPartyTable.PrimaryContactPhone` or `DirPartyLocation (IsPrimary=Yes)` | Replaced for `POS`/`SERVICE` main account; for `ECOM`, saved as Other Phone with warning if different |
| `PrimaryContactPhoneIsMobile` | String | `LogisticsElectronicAddress.IsMobilePhone` | `"Yes"` if primary phone exists & `IsMobilePhone == Yes`, else `"No"` | Controls SMS/WhatsApp marketability |
| `PrimaryContactEmail` | String | `LogisticsElectronicAddress.Locator` | Primary email via `DirPartyTable.PrimaryContactEmail` or `DirPartyLocation (IsPrimary=Yes)` | Replaced for `POS`/`SERVICE` main account; filled only if empty for `ECOM` |
| `AddressCity` | String | `LogisticsPostalAddress.City` | City from `DirParty::primaryPostalAddress()` | Filled only when empty in Salesforce |
| `AddressCountryRegionId` | String | `LogisticsPostalAddress.CountryRegionId` | ISO-3 country code (e.g. `"KWT"`) | Filled only when empty in Salesforce |
| `OnHoldStatus` | String | `CustTable.Blocked` | `"No"`, `"Invoice"`, `"All"`, `"Payment"`, `"Requisition"`, `"Never"` | Applied when sent by main account; anything other than `"No"`/blank makes customer unmarketable |
| `CreatedDateTimeCustTable` | String | `CustTable.CreatedDateTime` | ISO-8601 UTC (`yyyy-MM-ddTHH:mm:ssZ`) | Stored on creation |
| `ModifiedDateTimeCustTable` | String | Composite max UTC | `max(CustTable.ModifiedDateTime, CreatedDateTime, DirPersonName.ValidFrom, PrimaryAddress.ValidFrom, ConsentCapturedDateTime, Queue.CreatedDateTime)` formatted `...Z` | **Critical:** Must be newer than last applied timestamp; older timestamps return `unchanged` |
| `SourceChannel` | String | `UTCSFCustomerChangeHandler` | `"ECOM"` (`B2C E-Comm`), `"POS"` (`Retail`), `"SERVICE"` (`Service`), `"CALLCENTER"`, `"MIGRATION"`, or `""` (blank for `Staff`/other so Salesforce derives from group). Preserves earliest recorded channel on group change | Determines whether website (`ECOM`) or store/ERP (`POS`/`SERVICE`) owns Name/Mobile/Email |
| `OperatingUnitNumber` | String | `UTCSFCustomerPushQueue` | Store number (e.g., `"D605"`) or `""` | Optional POS metadata |
| `Terminal` | String | `UTCSFCustomerPushQueue` | Register/terminal ID (e.g., `"D60501"`) or `""` | Optional POS metadata |
| `MarketingConsentSms` | String / Null | `UTCSFCustomerState.ConsentSms` | `null` (`NotCaptured`), `"Yes"`, or `"No"` | Applied only when `ConsentCapturedDateTime` is newer; `"No"` always applies, `"Yes"` requires matching phone |
| `MarketingConsentWhatsApp` | String / Null | `UTCSFCustomerState.ConsentWhatsApp` | `null` (`NotCaptured`), `"Yes"`, or `"No"` | Same consent timestamp & phone matching rule |
| `MarketingConsentEmail` | String / Null | `UTCSFCustomerState.ConsentEmail` | `null` (`NotCaptured`), `"Yes"`, or `"No"` | Same consent timestamp & email matching rule |
| `ConsentCapturedDateTime` | String / Null | `UTCSFCustomerState.ConsentCapturedDateTime` | ISO-8601 UTC (`...Z`) when any consent flag is set, else `null` | **Required** for consent updates; ignored if missing or older |
| `AliasCustomerAccounts` | Array`<String>` | `CustTable` (same `Party`) | All other `AccountNum`s in `utc` linked to the same `Party` | Appended to customer's ERP aliases in Salesforce (aliases are never removed) |

---

### Sample Outbound JSON Payload (v1.6 Update with Consent & Sibling Alias)

```json
{
  "customers": [
    {
      "dataAreaId": "utc",
      "CustomerAccount": "C000123456",
      "PartyNumber": "000123456",
      "PartyType": "Person",
      "CustomerGroupId": "Retail",
      "PersonFirstName": "Sarah",
      "PersonMiddleName": "",
      "PersonLastName": "Al-Khaled",
      "NameAlias": "Sarah Al-Khaled",
      "PersonGender": "Female",
      "LanguageId": "en-US",
      "PrimaryContactPhone": "+96569990202",
      "PrimaryContactPhoneIsMobile": "Yes",
      "PrimaryContactEmail": "sarah.alkhaled@example.com",
      "AddressCity": "Kuwait City",
      "AddressCountryRegionId": "KWT",
      "OnHoldStatus": "No",
      "CreatedDateTimeCustTable": "2026-11-20T08:00:00Z",
      "ModifiedDateTimeCustTable": "2026-11-25T11:00:00Z",
      "SourceChannel": "POS",
      "OperatingUnitNumber": "D605",
      "Terminal": "D60501",
      "MarketingConsentSms": "No",
      "MarketingConsentWhatsApp": "No",
      "MarketingConsentEmail": "Yes",
      "ConsentCapturedDateTime": "2026-11-25T10:59:00Z",
      "AliasCustomerAccounts": ["C000987654"]
    }
  ]
}
```

---

## 5. Response Handling, Warnings & Error Classification

Salesforce returns HTTP-level errors for whole-call failures and HTTP `200` with per-row `status` entries inside `results[]` for row-level outcomes. D365 inspects **both** HTTP status and every `results[i].status`:

### 5.1 Row-Level Status Matrix (HTTP 200)

| Salesforce `results[i].status` | Meaning | Queue `Status` | `IsPermanentFailure` | Log `SyncStatus` | `UTCSFCustomerState` | D365 Action |
|---|---|---|---|---|---|---|
| `created` | New customer created in Salesforce | `Succeeded` | `No` | `Succeeded` *(or `SucceededWithWarnings`)* | `IsSynced = Yes` + IDs saved | Complete |
| `updated` | Existing Salesforce customer updated | `Succeeded` | `No` | `Succeeded` *(or `SucceededWithWarnings`)* | `IsSynced = Yes` + IDs & Group saved | Complete; warnings recorded in `Warnings` |
| `unchanged` | Customer found; `ModifiedDateTimeCustTable` was not newer | `Succeeded` | `No` | `SucceededWithWarnings` | `IsSynced = Yes` + IDs saved | Complete; inspect warning if unexpected |
| `skipped` | Intentionally not loaded (e.g. new customer in out-of-scope group) | `Succeeded` | `No` | `SucceededWithWarnings` | Unchanged (unless SF ID returned) | Complete; reason stored in `Warnings` |
| `merged` | Duplicate Salesforce records merged into one | `Succeeded` | `No` | `Succeeded` *(or `SucceededWithWarnings`)* | `IsSynced = Yes` + surviving IDs saved | Complete |
| `matched` | Two rows in the same batch call resolved to the same person | `Succeeded` | `No` | `SucceededWithWarnings` | `IsSynced = Yes` + IDs saved | Prepends `[Action Required: Merge duplicate Parties in D365]` to `Warnings` |
| `retry` | Salesforce busy (`UNABLE_TO_LOCK_ROW` record lock) | `Pending` *(until `MaxRetryCount`)* | `No` | `Failed` | Unchanged | Automatically retried on next batch sweep |
| `error` | Row validation failed (e.g. missing required field) | `Failed` | **`Yes`** | `Failed` | Unchanged | Never blind-retried; editing & fixing the customer in D365 enqueues a new `Pending` push |

### 5.2 Whole-Call HTTP Status Matrix

| HTTP Code | Condition | D365 Action |
|---|---|---|
| **`401`** | Access token expired or revoked | Automatically refreshes OAuth2 token once (`getAccessToken(true)`) and retries immediately in the same call. |
| **`400`** | Malformed JSON, empty `customers`, or >200 rows | Marks `Failed` with `IsPermanentFailure = Yes` (never retried unchanged). |
| **`408` / `429` / `5xx`** | Network timeout, rate limit, or Salesforce server error | Increments `RetryCount` and leaves `Pending` (`IsPermanentFailure = No`) for batch retry. If `500` repeats, share `LastRequestId` (`X-Request-Id`) with ConX. |

---

## 6. Administration, Consent Management & Operations in D365

### 6.1 D365 Navigation Paths (Company `utc`)
* **Setup & Credentials:** `Accounts receivable > Setup > Salesforce Integration Parameters`
  * Configure `Enable Salesforce Push`, `OAuth2 Token URL`, `Customer Push Endpoint URL`, `Client ID`, `Client Secret` (encrypted), `Max Retry Count`, `HTTP Timeout`, and `In-Scope Customer Groups` (`Retail,B2C E-Comm,Service,Staff`).
  * Use **Test Connection & Health Check** to verify OAuth2 + `GET` health check connectivity.
* **Staging Queue Monitor:** `Accounts receivable > Inquiries and reports > Salesforce Customer Push Queue`
  * Monitor `Pending`, `Processing`, `Succeeded`, and `Failed` rows, `RetryCount`, `AllowOutOfScopeGroup`, and `IsPermanentFailure`. Use **Push Selected Record** to manually process a `Pending` row.
* **HTTP Audit Log & Warnings:** `Accounts receivable > Inquiries and reports > Salesforce Customer Push Log`
  * Filter by `SyncStatus == Succeeded with warnings` or `HasWarnings == Yes` to review duplicate-party alias warnings, `ECOM` phone warnings, or out-of-scope de-marketing notices in the **Salesforce Warnings (v1.6)** FastTab.
  * Click **Push Customer Now** to immediately re-push the latest customer snapshot using their resolved channel.
* **Customer Sync State & Marketing Consent:** `Accounts receivable > Inquiries and reports > Salesforce Customer Sync State & Consent`
  * View `SalesforceAccountId`, `SalesforcePersonContactId`, `IsSynced`, `LastSyncedCustGroup`, and `LastRowStatus`.
  * View or update `SMS Consent`, `WhatsApp Consent`, and `Email Consent` (`Not captured`, `Yes`, `No`). Saving a consent change automatically stamps `ConsentCapturedDateTime` in UTC and triggers a real-time Salesforce push.
  * For programmatic X++ / custom POS RTS / OData callers, invoke:
    ```xpp
    UTCSFCustomerState::updateCustomerConsent(
        custAccount,
        UTCSFMarketingConsent::No,   // SMS
        UTCSFMarketingConsent::No,   // WhatsApp
        UTCSFMarketingConsent::Yes); // Email
    ```
* **Recurring Retry & Batch Processor:** `Accounts receivable > Periodic tasks > Process Salesforce Customer Push Queue`
  * Schedule as a recurring batch job (every 2–5 minutes) with `Max Queue Records Per Run = 500` and `Customers Per API Call = 50` (up to `200`).

---

## 7. AOT Inventory (`UTCIntegration` Model)

| AOT Type | Element Name | Purpose |
|---|---|---|
| **Base Enum** | `UTCSFCustomerPushStatus` | `Pending`, `Processing`, `Succeeded`, `Failed`, `SucceededWithWarnings` |
| **Base Enum** | `UTCSFMarketingConsent` | Tri-state consent: `NotCaptured` (`null`), `Yes` (`"Yes"`), `No` (`"No"`) |
| **EDT** | `UTCSFApiUrl`, `UTCSFClientId`, `UTCSFClientSecret`, `UTCSFRequestId`, `UTCSFJsonPayload`, `UTCSFSalesforceAccountId`, `UTCSFSalesforceContactId`, `UTCSFSourceChannel`, `UTCSFRowStatus`, `UTCSFMatchedOn`, `UTCSFEligibleGroups` | Strongly typed strings and unbounded JSON/warning memo fields |
| **Table** | `UTCSFIntegrationParameters` | Singleton configuration, encrypted OAuth2 secret & 120-min token cache, in-scope groups |
| **Table** | `UTCSFCustomerPushQueue` | Append-only staging queue decoupling ERP/POS transactions from HTTP calls |
| **Table** | `UTCSFCustomerPushLog` | Immutable HTTP request/response audit log with v1.6 `RowStatus`, `MatchedOn`, and `Warnings` |
| **Table** | `UTCSFCustomerState` | Companion per-customer sync state (`SalesforceAccountId`, `IsSynced`) & marketing consent |
| **Class** | `UTCSFCustomerPushService` | OAuth2 client, eligibility engine, v1.6 JSON builder, single & 200-row batch HTTP sender/parser |
| **Class** | `UTCSFCustomerPushBatchService` / `Contract` / `Controller` | `Global::runAsync` worker (with coalescing) and `SysOperation` recurring batch processor |
| **Class** | `UTCSFCustomerChangeHandler` & `UTCSFPostCommitDispatcher` | Central eligibility & channel resolver + `onTtsNotifyCommit` / `onTtsNotifyAbort` coordinator |
| **Class** | `UTCSFCustTable_Extension`, `UTCSFDirPerson_Extension`, `UTCSFDirPersonName_Extension`, `UTCSFLogisticsElectronicAddress_Extension`, `UTCSFLogisticsPostalAddress_Extension` | Event & Chain-of-Command triggers for customer add & update detection |
| **Form** | `UTCSFIntegrationParameters`, `UTCSFCustomerPushQueue`, `UTCSFCustomerPushLog`, `UTCSFCustomerState` | D365 F&O administration, monitoring, warning review, and consent management UIs |
