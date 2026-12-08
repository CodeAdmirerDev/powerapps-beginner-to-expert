# 02 — Dataverse Triggers, OData Filters & FetchXML

---

## 1. Dataverse Trigger: `When a row is added, modified or deleted`

This is the most powerful—and most commonly misconfigured—trigger in Power Automate.

### Always Configure These 3 Settings!
1. **Change type:** Pick *only* what you need (`Added`, `Modified`, `Added or Modified`, `Deleted`).
2. **Select columns:** List the **exact logical column names** that should trigger the flow (e.g., `ca_approvalstatus`).
   * *Why:* If you leave **Select columns** blank, updating *any* column (even `Modified On` or `Notes`) fires the flow!
3. **Filter rows (OData):** Filter on the server *before* the flow even starts (e.g., `ca_approvalstatus eq 100000001`).
   * *Why:* Saves thousands of unnecessary flow runs and Power Platform Requests (PPR)!

### Preventing Infinite Trigger Loops!
> ⚠️ **Classic Production Disaster:**  
> Flow triggers on `Modified` of `Leave Request` → Flow updates `Leave Request` → Dataverse fires `Modified` again → **Infinite loop** until your tenant hits API throttling!

**How to prevent it:**
1. Put `ca_approvalstatus` in **Select columns**, and make sure the flow updates a *different* column (e.g., `ca_notifiedon`)—not `ca_approvalstatus`.
2. **Or** use **Filter rows** (`ca_approvalstatus eq 100000001` = *Pending*) and update status to *Approved* (`100000002`)—the second update won't match the filter!
3. **Or** add a **Trigger Condition** in Trigger Settings (`... → Settings → Trigger conditions`):
   ```text
   @not(equals(triggerOutputs()?['body/ca_processedbyflow'], true))
   ```

---

## 2. Querying Dataverse: OData vs. FetchXML

In the **`List rows`** Dataverse action, you have two ways to query data:

### A. OData Query (Simple & Fast for Flat Filters)
* **Filter rows:** `ca_totaldays gt 5 and _ca_department_value eq <GUID>`
  *(Note: Dataverse Lookup logical names in OData start with `_` and end with `_value`!)*
* **Select columns:** `ca_name,ca_startdate,ca_enddate` *(Always select only needed columns!)*
* **Expand Query:** Pull parent fields in the same call: `ca_Department($select=ca_departmentname)`
* **Row count / Pagination:** By default `List rows` returns up to **5,000 rows**. Turn on **Pagination** (in action Settings) to fetch up to 100,000 rows.

### B. FetchXML Query (Complex Joins & Server-Side Aggregations)
Use **FetchXML** when OData isn't enough—for example:
* Multi-table `INNER` / `LEFT OUTER` joins (`link-entity`)
* Server-side `SUM`, `COUNT`, `AVG`, `GROUP BY` (`aggregate="true"`)

```xml
<fetch aggregate="true">
  <entity name="ca_leaverequest">
    <attribute name="ca_totaldays" alias="TotalDaysSum" aggregate="sum" />
    <filter>
      <condition attribute="ca_approvalstatus" operator="eq" value="100000002" />
    </filter>
  </entity>
</fetch>
```
> 💡 **Pro Tip:** Use **FetchXML Builder** inside **XrmToolBox** (or Model-Driven View's *Edit filters → Download FetchXML*) to generate 100% valid FetchXML in seconds instead of writing XML by hand!
