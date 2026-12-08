# 02 — Writing Data (`Patch` vs. `SubmitForm`, `Relate`, `Remove`)

---

## 1. `SubmitForm()` vs. `Patch()` — When to Use Which?

| Criteria | **`SubmitForm(Form1)`** | **`Patch(Table, Record, { ... })`** |
| :--- | :--- | :--- |
| **Setup Speed** | Very fast for standard Create/Edit forms | Requires listing each column in Power Fx |
| **Control** | Tied to a Form control's DataCards | Works anywhere (custom containers, galleries, multi-table saves) |
| **Return Value** | Access saved row via `Form1.LastSubmit` | Directly returns the newly created/updated **Record**! |
| **Multi-Table / Bulk** | Cannot save to multiple tables or bulk-insert easily | Can save to **multiple tables** and **bulk-patch** in one call! |
| **Validation** | Built-in `Form1.Valid` & DataCard `Required` checks | You write custom validation (`IfError`, `IsBlank`) |

**Senior Dev Rule:** Use **Modern Form + `SubmitForm()`** for standard single-table CRUD forms; use **`Patch()`** for custom UIs, multi-table transactions, or bulk updates.

---

## 2. `Patch()` Mastery: Create, Update, and Return Value

### A. Create a New Record (`Defaults(Table)`)
```powerfx
Set(
    gblSavedRequest,
    Patch(
        'Leave Requests',
        Defaults('Leave Requests'),
        {
            'Start Date': dpStart.SelectedDate,
            'End Date': dpEnd.SelectedDate,
            'Approval Status': 'Approval Status (Leave Requests)'.Pending,
            Department: drpDepartment.Selected
        }
    )
);
```
*(Notice two huge things: **1.** `Patch()` returns the newly created record including its server-generated GUID & AutoNumber! **2.** For a Dataverse Lookup like `Department`, you pass the full parent **Record** `drpDepartment.Selected`.)*

### B. Update an Existing Record
```powerfx
Patch(
    'Leave Requests',
    LookUp('Leave Requests', 'Leave Request' = gblSelectedId),
    {
        'Approval Status': 'Approval Status (Leave Requests)'.Approved
    }
)
```
*(Tip: If you already have the record in a Gallery or variable, pass `ThisItem` or `gblSelectedRecord` directly instead of calling `LookUp()` again!)*

### C. Updating a Lookup to Blank (Clearing a Lookup)
Make sure **Formula-level error management** is enabled (default in modern apps) and pass `Blank()`:
```powerfx
Patch('Leave Requests', ThisItem, { Department: Blank() })
```

---

## 3. Linking `N:N` / `1:N` Records with `Relate()` & `Unrelate()`

If you have a Native `N:N` (or `1:N`) relationship (e.g., `Student` ↔ `Course`), you don't use `Patch()` to link them—you use **`Relate()`** and **`Unrelate()`**:

```powerfx
// Link a Student to a Course
Relate(varSelectedStudent.Courses, varSelectedCourse);

// Unlink them
Unrelate(varSelectedStudent.Courses, varSelectedCourse);
```
*(Remember from Module 02: If you used a **Manual Intersect Table** like `Enrollment`, you use standard `Patch(Enrollments, Defaults(Enrollments), { Student: ..., Course: ... })` instead!)*

---

## 4. Deleting Data (`Remove` & `RemoveIf`)

```powerfx
// Delete a specific record
Remove('Leave Requests', ThisItem);

// Delete all matching records (careful!)
RemoveIf(colCart, Quantity = 0);
```
> ⚠️ **Always show a Confirmation Dialog** before calling `Remove()` on a live server table!

---

## 5. `Refresh()` — When Do You Actually Need It?

* When *your* Canvas App calls `Patch()` or `SubmitForm()`, Power Apps **automatically** updates its local cache for that data source—you do **NOT** need to call `Refresh()` after your own `Patch()`!
* Call `Refresh(Table)` **only** when an **external** process changed the data (e.g., a Power Automate flow ran in the background, or another user updated a record and the user clicked a "Refresh" button).
