# 04 — Hands-On Lab: Master-Detail CRUD & Offline Queue (25 Minutes)

Build a clean Master-Detail screen using `Patch()`, `LookUp()`, `IfError()`, and an offline queue pattern.

---

### Step 1: Master-Detail Layout (`Leave Requests`)
1. On a new screen (`ManageRequestsScreen`), add a **Horizontal Container** split into:
   * **Left (`galList`):** Vertical Gallery bound to `'Leave Requests'`.
   * **Right (`conEditor`):** Vertical Container with inputs:
     * `dpStart` (Date Picker)
     * `dpEnd` (Date Picker)
     * `drpDept` (Modern Dropdown, `Items = Departments`)
     * `drpStatus` (Modern Dropdown, `Items = Choices('Approval Status (Leave Requests)')`)
2. Set `galList.OnSelect`:
   ```powerfx
   UpdateContext({ locSelectedRecord: ThisItem, locIsNew: false })
   ```
3. Add a **"+ New Request"** button (`OnSelect`):
   ```powerfx
   UpdateContext({ locSelectedRecord: Blank(), locIsNew: true });
   Reset(dpStart);
   Reset(dpEnd);
   ```

---

### Step 2: Save (Create OR Update) with One `Patch()` Formula
Add a **"Save"** button (`OnSelect`):
```powerfx
UpdateContext({ locSaving: true });
IfError(
    With(
        {
            baseRecord: If(locIsNew, Defaults('Leave Requests'), locSelectedRecord)
        },
        Set(
            gblLastSaved,
            Patch(
                'Leave Requests',
                baseRecord,
                {
                    'Start Date': dpStart.SelectedDate,
                    'End Date': dpEnd.SelectedDate,
                    Department: drpDept.Selected,
                    'Approval Status': drpStatus.Selected.Value
                }
            )
        )
    ),
    Notify("Save failed: " & FirstError.Message, NotificationType.Error),
    Notify("Saved Request #" & gblLastSaved.'Request Name', NotificationType.Success);
    UpdateContext({ locSelectedRecord: gblLastSaved, locIsNew: false })
);
UpdateContext({ locSaving: false });
```

---

### Step 3: Safe Delete with Confirmation Popup
1. Add a **"Delete"** button (`Visible = !locIsNew && !IsBlank(locSelectedRecord)`):
   ```powerfx
   UpdateContext({ locConfirmDelete: true })
   ```
2. Add a small confirmation container (`Visible = locConfirmDelete`) with **"Confirm Delete"** (`OnSelect`):
   ```powerfx
   IfError(
       Remove('Leave Requests', locSelectedRecord),
       Notify("Delete failed: " & FirstError.Message, NotificationType.Error),
       Notify("Deleted!", NotificationType.Success);
       UpdateContext({ locConfirmDelete: false, locSelectedRecord: Blank() })
   )
   ```
*(Notice: No `Refresh('Leave Requests')` needed—`galList` updates automatically!)*
