# Sales Delete Log: Technical Design (D365 F&O)

**Problem:** Data Cloud reads `SalesLineBiEntities` incrementally using the modified time. A deleted row is simply gone, so nothing tells Data Cloud (or Salesforce) that it was deleted. Deleted orders and lines therefore stay "alive" in Salesforce.

**Fix:** Write an insert-only **delete log** row inside the same transaction as each `SalesTable`/`SalesLine` delete, and expose it through a read-only OData entity that Data Cloud polls every hour.

```mermaid
flowchart LR
    U["User / Batch / OData / IC"] -->|"salesTable.delete() / salesLine.delete()"| ST["SalesTable / SalesLine"]
    ST -->|"DataEventType::Deleted (same tts)"| H["UTCSalesDeleteLogEventHandler"]
    H --> L[("UTCSalesDeleteLog (per company, insert-only)")]
    L --> E["UTCSalesDeleteLogBiEntities (OData, read-only)"]
    E -->|"hourly, filter SysModifiedDateTime, cross-company"| DC["Data Cloud (ConX)"]
    DC --> SF["Salesforce: mark Deleted"]
```

---

## 1. Where the code goes

The `UTCIntegration` package already references `ApplicationSuite`, so we add the objects there and do **not** create a new deployable package. These objects are for Data Cloud, not the Salesforce customer push, so they use the `UTCSalesDeleteLog*` prefix from the requirement, not `UTCSF*`.

| Type | Name | Purpose |
|---|---|---|
| AxEdt | `UTCSalesDeleteRecordType` (String, size 30) | `"SalesTable"` or `"SalesLine"` (`Edm.String` over OData) |
| AxEdt | `UTCSalesDeletedDateTime` (extends `utcdatetime`) | When the record was deleted |
| AxTable | `UTCSalesDeleteLog` | The log table |
| AxClass | `UTCSalesDeleteLogEventHandler` | Data event handlers on `SalesTable` and `SalesLine` |
| AxDataEntityView | `UTCSalesDeleteLogBiEntity` | Public, read-only OData entity |
| AxSecurityPrivilege | `UTCSalesDeleteLogBiEntityView` | Read access to the entity (BP compliance / future least-privilege) |
| AxSecurityDuty | `UTCDataCloudSalesDeleteLogRead` | Wraps `UTCSalesDeleteLogBiEntityView` |
| AxClass (optional) | `UTCSalesDeleteLogCleanup*` (SysOperation) | Deletes rows older than 13 months |

---

## 2. Table `UTCSalesDeleteLog`

**Table properties**

| Property | Value | Reason |
|---|---|---|
| SaveDataPerCompany | Yes | Required: one set of rows per company |
| TableGroup | Transaction | |
| CreatedDateTime / CreatedBy | Yes | Audit |
| **ModifiedDateTime** | **Yes** | Data Cloud's hourly watermark |
| ModifiedBy | Yes | |
| PrimaryIndex | `RecId` (SurrogateKey) | The entity exposes `RecId` as `LogId` |
| ClusteredIndex | `ModifiedDateTimeIdx` | Supports the hourly range scan (`ModifiedDateTime > watermark`) |
| CacheLookup | None | Insert-only, never read by AOS logic |
| ChangeTracking | No | Not needed |

**Fields**

| Field | EDT / Type | Note |
|---|---|---|
| RecordType | `UTCSalesDeleteRecordType` | Mandatory |
| SalesId | `SalesId` | Mandatory |
| InventTransId | `InventTransId` | Empty for `SalesTable` rows |
| ItemId | `ItemId` | Empty for `SalesTable` rows |
| CustAccount | `CustAccount` | From the header or the line |
| SalesStatus | `SalesStatus` | Status just before the delete |
| SalesType | `SalesType` | *Optional extra.* Useful for telling return orders from sales orders |
| DeletedDateTime | `UTCSalesDeletedDateTime` | `DateTimeUtil::utcNow()` |
| DeletedBy | `UserId` | `curUserId()` |

All fields: `AllowEdit = No`, `AllowEditOnCreate = No` (rows are only ever written by code).

**Indexes**
- `ModifiedDateTimeIdx` on (`ModifiedDateTime`, `RecId`): non-unique, clustered
- `SalesIdIdx` on (`SalesId`, `RecordType`): non-unique, for support lookups

**Table methods**

```xpp
public class UTCSalesDeleteLog extends common
{
    /// Logs the deletion of a whole sales order header.
    public static void logSalesTable(SalesTable _salesTable)
    {
        UTCSalesDeleteLog log;

        log.RecordType  = tableStr(SalesTable);
        log.SalesId     = _salesTable.SalesId;
        log.CustAccount = _salesTable.CustAccount;
        log.SalesStatus = _salesTable.SalesStatus;
        log.SalesType   = _salesTable.SalesType;

        log.insertLog(_salesTable.DataAreaId);
    }

    /// Logs the deletion of a single sales order line.
    public static void logSalesLine(SalesLine _salesLine)
    {
        UTCSalesDeleteLog log;

        log.RecordType    = tableStr(SalesLine);
        log.SalesId       = _salesLine.SalesId;
        log.InventTransId = _salesLine.InventTransId;
        log.ItemId        = _salesLine.ItemId;
        log.CustAccount   = _salesLine.CustAccount;
        log.SalesStatus   = _salesLine.SalesStatus;
        log.SalesType     = _salesLine.SalesType;

        log.insertLog(_salesLine.DataAreaId);
    }

    private void insertLog(DataAreaId _company)
    {
        this.DeletedDateTime = DateTimeUtil::utcNow();
        this.DeletedBy       = curUserId();

        // Write the log row in the company of the deleted record, even if the delete
        // runs from another company context (e.g. intercompany chain deletes).
        changecompany(_company)
        {
            ttsbegin;   // nested: joins the caller's delete transaction
            this.insert();
            ttscommit;
        }
    }

    // ---- Insert-only guard ----
    public void update()
    {
        throw error("Sales delete log records are immutable and cannot be updated.");
    }

    public void delete()
    {
        throw error("Sales delete log records are immutable and cannot be deleted.");
    }
}
```

> [!NOTE]
> `changecompany` is cheap when the target company is already the current one. It is a safety net for code that deletes records through a cross-company buffer.

---

## 3. Delete hooks

To match the existing model (`UTCSFCustTable_Extension` uses `DataEventHandler` instead of CoC), we subscribe to **`DataEventType::Deleted`**:

- It only fires **after the delete has succeeded**, and it runs **inside the caller's transaction**. If the delete rolls back, the log row rolls back with it, which meets "same transaction".
- The `_sender` buffer still contains every field value from before the delete, so `SalesStatus` is the "status just before delete".
- It does not depend on the `SalesLine.delete(...)` method signature, which has optional parameters that change between versions.
- Subscribing to a data event, plus the fact that `SalesLine`/`SalesTable` override `delete()`, makes the kernel downgrade any standard `delete_from` to row-by-row. Each row then raises the event, unless the code explicitly calls `skip*()`.

```xpp
/// Writes UTCSalesDeleteLog tombstones when sales orders / lines are deleted,
/// so Data Cloud can propagate deletions to Salesforce.
public static class UTCSalesDeleteLogEventHandler
{
    [DataEventHandler(tableStr(SalesTable), DataEventType::Deleted)]
    public static void SalesTable_onDeleted(Common _sender, DataEventArgs _e)
    {
        SalesTable salesTable = _sender as SalesTable;
        if (salesTable)
        {
            UTCSalesDeleteLog::logSalesTable(salesTable);
        }
    }

    [DataEventHandler(tableStr(SalesLine), DataEventType::Deleted)]
    public static void SalesLine_onDeleted(Common _sender, DataEventArgs _e)
    {
        SalesLine salesLine = _sender as SalesLine;
        if (salesLine)
        {
            UTCSalesDeleteLog::logSalesLine(salesLine);
        }
    }
}
```

**Deleting a whole order:** `SalesTable.delete()` deletes its lines (through `SalesTableType` and the cascade delete action) by calling `SalesLine.delete()` for each line. This gives 1 `SalesTable` row plus N `SalesLine` rows, all with the same `SalesId`, as required. Rows may be written lines-first; the order does not matter to Data Cloud. UAT test 2 verifies this.

**Scope:** "All sales order types" covers Sales, Return order, Subscription, Journal, and call-center or POS *customer orders*, because they are all `SalesTable`. POS cash-and-carry transactions are stored in `RetailTransactionTable`, not `SalesTable`, so they are out of scope without any extra filter.

> [!TIP]
> **Alternative: CoC on `delete()`.** CoC still runs when a caller uses `skipEvents(true)`, which the data event does not. The cost is a brittle signature on `SalesLine.delete(...)`. Choose CoC only if the scan in section 6 finds a `skipEvents()` path that matters.

---

## 4. Data entity `UTCSalesDeleteLogBiEntity`

**Properties**

| Property | Value |
|---|---|
| PublicEntityName | `UTCSalesDeleteLogBiEntity` |
| PublicCollectionName | **`UTCSalesDeleteLogBiEntities`** |
| IsPublic | Yes |
| IsReadOnly | Yes |
| DataManagementEnabled | No (OData only; set to Yes if DMF export is ever needed) |
| PrimaryCompanyContext | `DataAreaId` |
| PrimaryKey | `EntityKey` = `LogId` (OData adds `dataAreaId` to the key automatically, giving **LogId + dataAreaId**) |
| EntityCategory | Transaction |
| Data source | `UTCSalesDeleteLog` (single root, no joins) |

**Fields**

| Entity field | Mapped to | OData type |
|---|---|---|
| LogId | `UTCSalesDeleteLog.RecId` | Int64 |
| dataAreaId | (implicit) | String |
| RecordType | RecordType | String (`Edm.String`: `"SalesTable"` or `"SalesLine"`) |
| SalesId | SalesId | String |
| InventTransId | InventTransId | String |
| ItemId | ItemId | String |
| CustAccount | CustAccount | String |
| SalesStatus | SalesStatus | Enum (`Backorder`, `Delivered`, `Invoiced`, `Canceled`, `None`) |
| DeletedDateTime | DeletedDateTime | DateTimeOffset |
| DeletedBy | DeletedBy | String |
| SysModifiedDateTime | `UTCSalesDeleteLog.ModifiedDateTime` | DateTimeOffset |

Sample Data Cloud query:
```
GET /data/UTCSalesDeleteLogBiEntities?cross-company=true
    &$filter=SysModifiedDateTime gt 2026-12-29T09:00:00Z
    &$orderby=SysModifiedDateTime,LogId
```

---

## 5. Security

- Data Cloud connects through the **Salesforce Data Cloud Dynamics 365 connector**, and its mapped Entra application user in D365 has the **System administrator** role, so it can read `UTCSalesDeleteLogBiEntities` immediately after deployment with no manual role changes.
- Privilege `UTCSalesDeleteLogBiEntityView` (Read = Allow on `UTCSalesDeleteLogBiEntity`) and duty `UTCDataCloudSalesDeleteLogRead` are included to satisfy D365 data-entity best-practice checks and allow switching the integration user to least-privilege later without a code change.

---

## 6. The confirmation ConX asked for: `doDelete()`, `skipDataMethods()`, `skipEvents()`

We cannot just say "confirmed"; we need to scan for it. Run this on a dev VM (standard + ISV + UTC packages):

```powershell
$root = 'K:\AosService\PackagesLocalDirectory'
Get-ChildItem $root -Recurse -Include *.xml -Path "$root\*\*\AxClass","$root\*\*\AxTable","$root\*\*\AxForm" -ErrorAction SilentlyContinue |
  Select-String -Pattern '(?i)(salesLine|salesTable)\w*\.(doDelete|skipDataMethods\(\s*true|skipEvents\(\s*true)' |
  Select-Object Path, LineNumber, Line | Export-Csv C:\Temp\SalesDeleteSkipScan.csv -NoTypeInformation
```

Review every hit by hand. Also search for `delete_from` statements on `SalesLine`/`SalesTable` buffers that had `skip*` set earlier in the method.

Known scenarios that need a **business decision**, not just a code check:

| Scenario | Behaviour with this design | Decision needed |
|---|---|---|
| AR parameter **"Delete orders after invoicing"** | Logged as deleted with `SalesStatus = Invoiced` | Should Salesforce show invoiced orders as *Deleted*? Data Cloud may need to ignore `Invoiced` rows |
| **Sales order archiving** (Dataverse long-term retention, 10.0.39+) | Archive jobs use set-based moves, so these are probably **not** logged | Archived orders should probably *not* show as deleted. Confirm and test if archiving is enabled |
| Intercompany chain delete | The IC order is logged in its own company | None (expected) |
| Order line deleted via OData / DMF (`SalesOrderLineV2Entity`) | Logged; `DeletedBy` = the integration user | None |
| Order **cancelled** (not deleted) | Not logged; this is already visible through `SalesStatus` in `SalesLineBiEntities` | None |

---

## 7. Data Cloud watermark: an important caveat for ConX

`ModifiedDateTime` is stamped when the row is **inserted**, but other sessions only see the row when the transaction **commits**. Suppose a long transaction (for example a batch that deletes 500 orders in one `ttsbegin`) inserts a row at 10:58 and commits at 11:03, and Data Cloud polled at 11:00. If Data Cloud then moves its watermark to 11:00, it **misses that row for good**.

> [!IMPORTANT]
> Ask ConX to poll with an **overlap window** (for example `SysModifiedDateTime gt lastWatermark - 2h`) and dedupe on `LogId + dataAreaId`. Rows never change, so re-reading them does no harm.

---

## 8. Retention (at least 13 months)

Nothing deletes from the table, so the 13-month minimum is met automatically. To limit growth, add an **optional** SysOperation batch job (monthly, all companies):

```xpp
utcdatetime       cutoff = DateTimeUtil::addMonths(DateTimeUtil::utcNow(), -max(13, contract.parmRetentionMonths()));
UTCSalesDeleteLog log;

log.skipDataMethods(true);   // bypass the immutability guard on purpose
log.skipEvents(true);
log.skipDeleteActions(true);

ttsbegin;
delete_from crosscompany log where log.CreatedDateTime < cutoff;
ttscommit;
```

The `max(13, …)` keeps retention at 13 months or more even if the parameter is set lower by mistake.

---

## 9. UAT Test Plan

1. Create an order with 3 lines and delete 1 line: **1 `SalesLine` row** is logged.
2. Create an order with 2 lines and delete the whole order: **3 rows** are logged (1 `SalesTable`, 2 `SalesLine`).
3. Call `GET .../data/UTCSalesDeleteLogBiEntities?cross-company=true` using the **Data Cloud Entra app token** (verifies both data and security): all 4 rows are returned with every field filled.
4. Extra checks: delete a return order and a line through OData; delete an order in a second company.
5. Send both order numbers to ConX to confirm they show as Deleted in Data Cloud.

---

## 10. Deployment checklist
- [ ] Build `UTCIntegration` and sync DB (new table + entity view) in the dev box.
- [ ] Deploy package to UAT (Data Cloud Entra app user is already System administrator, so no role assignment is required).
- [ ] Run the UAT tests and get ConX sign-off.
- [ ] Deploy to Prod during a maintenance window.
- [ ] ConX enables hourly polling **with the overlap window**.

## Decisions (confirmed by UTC, 29 Dec 2026)
- Sales orders are **never** deleted with `doDelete()`, `skipDataMethods()` or `skipEvents()`, so the data-event approach is confirmed and CoC is not needed.
- **"Delete orders after invoicing"** is not used.
- **Sales order archiving** is not used.
- **Security:** Data Cloud uses the Salesforce Data Cloud Dynamics 365 connector whose mapped Entra app user is **System administrator** (privilege/duty still included for BP compliance).
- **`RecordType` type:** Implemented as a string EDT (`Edm.String` in OData `$metadata`), populated with `tableStr(SalesTable)` / `tableStr(SalesLine)`.
- The overlap-window recommendation (section 7) is to be passed on to ConX.
