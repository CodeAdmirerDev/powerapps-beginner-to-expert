# 02 — Delegation Deep Dive (The #1 Real-World Bottleneck)

> **If you remember only ONE topic from Phase 2, make it Delegation.** Almost every broken production Canvas App built by beginners fails because of a delegation bug.

---

## 1. What Is Delegation?

Imagine your Dataverse `Invoices` table has **50,000 rows**, and you write:
```powerfx
Filter(Invoices, Status = "Overdue")
```

There are two ways Power Apps can execute this:
1. **Delegable (Server-Side):** Power Apps translates `Status = "Overdue"` into an OData/SQL query and sends it to Dataverse. Dataverse searches all 50,000 rows on the server and returns *only* the matching rows (paged 100 at a time as you scroll). **Fast, accurate, scales to millions!**
2. **Non-Delegable (Client-Side):** Power Apps **cannot** translate your formula for that data source. So it downloads **only the first 500 rows** (the *Data row limit*), runs the filter locally in the browser, and **silently ignores rows 501 to 50,000!**

### How You Know You Have a Delegation Problem
* Power Apps Studio shows a **blue/yellow warning triangle** (`⚠️`) on the control and a **blue squiggly underline** under the non-delegable part of the formula.
* **Never ignore the blue underline!** If your table grows past 500 rows, users will get missing search results with **zero error messages**.

### What About Increasing the Limit from 500 to 2,000?
In **Settings → General → Data row limit**, you can bump the non-delegable limit from `500` up to `2,000`.
* **Is that a real fix?** **NO.** If your table has 2,001 rows, row #2,001 is still silently invisible—and downloading 2,000 rows into mobile browser RAM makes your app sluggish!

---

## 2. Delegation Support: Dataverse vs. SharePoint vs. SQL

| Operation / Function | **Dataverse** | **SharePoint** | **SQL Server** |
| :--- | :--- | :--- | :--- |
| `Filter` with `=`, `<>`, `<`, `>`, `<=`, `>=` | ✅ Yes | ✅ Yes | ✅ Yes |
| `And` (`&&`), `Or` (`||`), `Not` (`!`) | ✅ Yes | ✅ Yes | ✅ Yes |
| `StartsWith(Col, txt)` | ✅ Yes | ✅ Yes | ✅ Yes |
| `Search(Table, txt, "Col")` *(contains)* | ✅ **Yes!** | ❌ **NO** | ❌ **NO** *(use `in` or SQL View)* |
| `txt in Col` *(substring contains)* | ✅ Yes (on text) | ❌ **NO** | ✅ Yes |
| `CountRows(Table)` / `CountIf` | ✅ **Yes** *(cached/approx on large)* | ❌ **NO** | ❌ **NO** |
| `Sum`, `Average`, `Min`, `Max` | ✅ Yes *(in many contexts)* | ❌ **NO** | ❌ **NO** |
| `DateTime` comparisons | ✅ Yes | ⚠️ Partial (Date-only columns can fail!) | ✅ Yes |
| `IsBlank()` | ✅ Yes | ❌ **NO** | ✅ Yes |
| `Sort` / `SortByColumns` | ✅ Yes | ✅ Yes *(indexed/simple)* | ✅ Yes |

> 💡 **Key Takeaway:** **Dataverse** has the best delegation support in Power Platform (including `Search()` and `IsBlank()`), which is a huge reason enterprise teams prefer Dataverse over SharePoint.

---

## 3. Common Delegation Traps (and How to Fix Them)

### Trap 1: Calling a Function Inside `Filter()`
```powerfx
// ❌ NON-DELEGABLE: Today() or Year() evaluated per row on SharePoint/some sources
Filter(LeaveRequests, Year(StartDate) = 2026)

// ✅ DELEGABLE: Pre-compute the date boundaries in With()!
With(
    {
        varStart: Date(2026, 1, 1),
        varEnd: Date(2026, 12, 31)
    },
    Filter(LeaveRequests, StartDate >= varStart && StartDate <= varEnd)
)
```

### Trap 2: Using `User().Email` Directly Inside `Filter()`
```powerfx
// ⚠️ Can trigger delegation warnings depending on connector
Filter(Requests, RequesterEmail = User().Email)

// ✅ DELEGABLE: Store User().Email in App.Formulas or With() first
With(
    { varEmail: CurrentUser.Email },
    Filter(Requests, RequesterEmail = varEmail)
)
```

### Trap 3: Using `Search()` on SharePoint
```powerfx
// ❌ NON-DELEGABLE on SharePoint!
Search(SharePointTasks, txtSearch.Text, "Title")

// ✅ DELEGABLE on SharePoint: Use StartsWith() instead
Filter(
    SharePointTasks,
    IsBlank(txtSearch.Text) || StartsWith(Title, txtSearch.Text)
)
```
*(Wait: on SharePoint, `IsBlank()` isn't delegable either—use `txtSearch.Text = "" || StartsWith(Title, txtSearch.Text)` or `Len(txtSearch.Text) = 0`!)*

---

## 4. The 5 Proven Delegation Workarounds (When You Must Use Non-Delegable Logic)

If you genuinely need a non-delegable operation (like `GroupBy`, complex `in` on SharePoint, or `Distinct` on 50,000 rows):

1. **Pre-Filter First with `With()`:** Use a *delegable* `Filter()` to narrow 50,000 rows down to `< 500` rows (e.g., current year + current department), and *then* run the non-delegable `Search()` or `GroupBy()` on that small subset!
   ```powerfx
   With(
       {
           colFiltered: Filter(Orders, Region = drpRegion.Selected.Value && OrderDate >= varStart)
       },
       Search(colFiltered, txtSearch.Text, "CustomerName")
   )
   ```
2. **Use Dataverse Views:** Create a saved **Dataverse View** (or **Formula column**) on the server and bind your Gallery/Table directly to it.
3. **Offload to Power Automate (FetchXML / OData):** Trigger a flow that queries Dataverse/SharePoint with server-side FetchXML/OData or SQL Stored Procedures and returns the JSON result to Power Apps.
4. **Use Dataverse Rollup Columns:** Instead of `CountIf()` or `Sum()` in Canvas Apps, let Dataverse compute the aggregate in a Rollup column.
5. **Sequential Chunking (Last Resort):** Loop over ID ranges in `ForAll()`—rarely needed if you design your data model properly.
