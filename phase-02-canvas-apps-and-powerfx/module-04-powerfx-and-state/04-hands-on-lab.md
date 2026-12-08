# 04 — Hands-On Lab: Delegable Filter, UDFs, Bulk `ForAll` & `IfError` (25 Minutes)

Practice all core Module 04 patterns in your `Modern Shell Practice` app (or a new blank Canvas App) connected to the **`Leave Request`** Dataverse table you built in Module 02.

---

### Step 1: Add a User-Defined Function & Named Formula (`App.Formulas`)
1. Select **App** → **`Formulas`** and add:
   ```powerfx
   CurrentUser = User();

   FormatRequestBadge(days: Number): Text =
       If(
           days > 5,
           days & " Days (Long Leave)",
           days & " Days"
       );
   ```
2. Select **App** → **`OnError`** and add:
   ```powerfx
   Notify("Error: " & FirstError.Message, NotificationType.Error);
   ```

---

### Step 2: Build a Delegable Search & Filter Gallery
1. Add a **Modern Text input** (`txtSearch`) with `Placeholder = "Search by request ID..."` and `TriggerOutput = TextInputTriggerOutput.Delayed`.
2. Add a **Modern Dropdown** (`drpStatus`) with `Items = Choices('Approval Status')`.
3. Add a **Vertical Gallery** (`galRequests`) and set its `Items` to a **100% delegable** formula (no blue warning underlines!):
   ```powerfx
   With(
       {
           varSearch: txtSearch.Value,
           varStatus: drpStatus.Selected.Value
       },
       SortByColumns(
           Filter(
               'Leave Requests',
               (IsBlank(varSearch) || StartsWith('Request Name', varSearch)) &&
               (IsBlank(varStatus) || 'Approval Status' = varStatus)
           ),
           "createdon",
           SortOrder.Descending
       )
   )
   ```
4. Inside the Gallery template, add a **Modern Text** label whose `Text` calls your UDF:
   ```powerfx
   FormatRequestBadge(ThisItem.'Total Days')
   ```

---

### Step 3: Safe Create with `IfError()`
1. Add a **Modern Button** (`btnQuickSubmit`) with `OnSelect`:
   ```powerfx
   UpdateContext({ locIsSaving: true });
   IfError(
       Patch(
           'Leave Requests',
           Defaults('Leave Requests'),
           {
               'Start Date': Today(),
               'End Date': DateAdd(Today(), 2, TimeUnit.Days)
           }
       ),
       Notify("Save failed: " & FirstError.Message, NotificationType.Error),
       Notify("Request created!", NotificationType.Success)
   );
   UpdateContext({ locIsSaving: false });
   ```
2. Set `btnQuickSubmit.Disabled` to `locIsSaving` (prevents double-click duplicate submissions!).

---

### Step 4: Verify Zero Delegation Warnings
* Open the **App Checker** (stethoscope icon in the top-right) → **Formulas** → confirm **0 delegation warnings** and **0 errors**!
