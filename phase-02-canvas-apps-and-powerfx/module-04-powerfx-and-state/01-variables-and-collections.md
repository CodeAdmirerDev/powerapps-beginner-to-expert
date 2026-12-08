# 01 — Variables, Collections & Table Shaping

---

## 1. The 4 Ways to Store State in Power Apps

| State Type | How You Declare It | Scope | Mutability | Best Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **Named Formula** | `App.Formulas`: `MyConst = ...;` | Whole App | **Immutable** | User profile, role checks, static config, derived data |
| **Global Variable** | `Set(gblUser, ...)` | Whole App | Mutable | App-wide mutable state (e.g., `gblSelectedRequest`, `gblIsDarkMode`) |
| **Context Variable** | `UpdateContext({ locShowModal: true })` | **Current Screen only** | Mutable | UI state local to one screen (popups, loading spinners, edit mode) |
| **Collection** | `ClearCollect(colCart, ...)` | Whole App (In-memory Table) | Mutable | Shopping carts, multi-row staging before bulk save, offline cache |

### Naming Conventions (Industry Standard)
Always prefix variables so any developer reading your code knows the scope immediately:
* `gbl...` → Global (`gblCurrentUser`, `gblAppVersion`)
* `loc...` → Local / Context (`locIsLoading`, `locShowDeleteDialog`)
* `col...` → Collection (`colSelectedItems`, `colCart`)

### Passing Context Between Screens
You can pass a context variable directly into the target screen using `Navigate()`:
```powerfx
Navigate(
    DetailScreen,
    ScreenTransition.Fade,
    { locRecordId: ThisItem.ID, locIsEditMode: false }
)
```
And to reset/clear a variable to empty:
```powerfx
Set(gblSelectedItem, Blank());
UpdateContext({ locShowPopup: false });
```

---

## 2. Working with Collections (`Collect`, `ClearCollect`, `UpdateIf`, `RemoveIf`)

A **Collection** is an in-memory table (like an array of objects in JS or `List<T>` in C#).

```powerfx
// Replace entire collection with fresh data
ClearCollect(
    colTasks,
    { Id: 1, Title: "Review PR", Done: false },
    { Id: 2, Title: "Deploy Prod", Done: false }
);

// Append a single row without clearing
Collect(colTasks, { Id: 3, Title: "Write Docs", Done: false });

// Update matching rows in-memory
UpdateIf(colTasks, Id = 1, { Done: true });

// Remove matching rows in-memory
RemoveIf(colTasks, Done = true);

// Clear all rows
Clear(colTasks);
```

> ⚠️ **Anti-Pattern Warning:** Beginners often run `ClearCollect(colAllEmployees, Employees)` on every table in `App.OnStart` "just in case." Don't! That pulls thousands of rows into browser memory and defeats Dataverse's lazy paging & delegation. Only collect data when you actually need an in-memory copy (e.g., a multi-item cart or small static dropdown < 100 rows).

---

## 3. Essential Table Shaping Functions

Power Fx treats tables as immutable values—these functions return a **new** shaped table without mutating the original source:

| Function | What It Does | Example |
| :--- | :--- | :--- |
| **`ShowColumns`** | Keeps *only* specified columns (great for performance!) | `ShowColumns(Employees, "fullname", "email")` |
| **`DropColumns`** | Removes specified columns | `DropColumns(colCart, "TempFlag")` |
| **`AddColumns`** | Adds a computed column to a table | `AddColumns(OrderLines, "LineTotal", Price * Qty)` |
| **`RenameColumns`** | Renames columns (useful when merging schemas) | `RenameColumns(colA, "Title", "Name")` |
| **`Distinct`** | Returns unique values of one column (`Value`) | `Distinct(Employees, Department)` |
| **`GroupBy` / `Ungroup`** | Groups rows by key into nested tables | `GroupBy(Requests, "Status", "GroupedItems")` |
| **`Sort` / `SortByColumns`** | Sorts a table | `SortByColumns(Requests, "createdon", SortOrder.Descending)` |

> ⚠️ **Delegation Note:** `AddColumns`, `GroupBy`, and `Distinct` are **non-delegable** on large server tables—use them on already-filtered subsets or small collections!
