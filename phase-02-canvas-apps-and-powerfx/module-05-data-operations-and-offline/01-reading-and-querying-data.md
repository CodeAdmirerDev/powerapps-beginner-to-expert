# 01 — Reading & Querying Data (`LookUp`, `Filter`, Polymorphic Lookups & ECS)

---

## 1. `LookUp()` vs. `Filter()`

Beginners often confuse these two because both take a condition:

* **`Filter(Table, Condition)`** → Always returns a **Table** (array of records). Use this for **Galleries**, **Modern Tables**, and **Dropdowns**.
* **`LookUp(Table, Condition)`** → Always returns a **single Record** (the *first* match) or `Blank()`. Use this for **Forms**, **Detail labels**, or finding a parent record.

```powerfx
// ✅ Get single record (stops searching at first match!)
LookUp(Employees, Email = CurrentUser.Email)

// ❌ Anti-pattern: Filter() fetches a whole page before First() takes 1
First(Filter(Employees, Email = CurrentUser.Email))
```

### Reading a Specific Field Directly
You can pass a 3rd argument to `LookUp()` to return just one column (like a scalar value):
```powerfx
LookUp(Departments, Name = "Engineering", ManagerEmail)
```

---

## 2. Reading Dataverse Choices & Lookups

In Dataverse, related columns and Choices are strongly typed objects—not plain strings:

### Choices (Option Sets)
```powerfx
// Display the text label of a Choice column
Text(ThisItem.'Approval Status')

// Compare against the Choice enum (NOT a string!)
Filter('Leave Requests', 'Approval Status' = 'Approval Status (Leave Requests)'.Approved)
```

### Lookups (`N:1`)
```powerfx
// Access columns on the related Parent record via dot notation
ThisItem.Department.'Department Name'
ThisItem.Department.Location
```

### Polymorphic Lookups (`IsType` & `AsType`)
Remember from Module 02 that `Customer` (`Account` or `Contact`) and `Owner` (`User` or `Team`) can point to **more than one table**. Before accessing table-specific columns, check the type safely:
```powerfx
If(
    IsType(ThisItem.Owner, Users),
    AsType(ThisItem.Owner, Users).'Full Name',
    AsType(ThisItem.Owner, Teams).'Team Name'
)
```

---

## 3. Explicit Column Selection (ECS) — Automatic Payload Optimization

If a Dataverse table has **80 columns**, downloading all 80 columns for 500 rows wastes huge bandwidth.
* Power Apps has **Explicit Column Selection (ECS)** enabled by default in **Settings → Updates → Explicit column selection**.
* With ECS ON, Power Apps inspects your formulas and generates an OData `$select=...` query that fetches **only the columns your screens actually reference**!

> ⚠️ **Gotcha:** If you store a table inside a Collection (`ClearCollect(colData, Orders)`) or pass `ThisItem` into a `Set(gblRecord, ThisItem)`, ECS may not know which columns you'll use later—so use `ShowColumns(Orders, "ca_name", "ca_total")` when collecting!
