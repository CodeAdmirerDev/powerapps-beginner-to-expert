# 03 — Modern Power Fx: `With()`, `ForAll()`, UDFs, `ParseJSON` & Error Handling

---

## 1. `With()` — Local Scoped Variables & Performance Booster

Think of `With()` as creating temporary `const` variables **only for one formula**.

### Why `With()` Is Essential
1. **Eliminates duplicate API calls:**
   ```powerfx
   // ❌ BAD: Calls LookUp() THREE separate times to Dataverse!
   If(
       !IsBlank(LookUp(Employees, Email = User().Email)),
       LookUp(Employees, Email = User().Email).Department & " - " & LookUp(Employees, Email = User().Email).Title,
       "Guest"
   )

   // ✅ GOOD: Calls LookUp() ONCE!
   With(
       { varEmp: LookUp(Employees, Email = CurrentUser.Email) },
       If(
           !IsBlank(varEmp),
           varEmp.Department & " - " & varEmp.Title,
           "Guest"
       )
   )
   ```
2. **Fixes Delegation** (pre-computes dates/user emails before `Filter()`).
3. **Keeps formulas readable** without polluting the app with dozens of `Set()` global variables.

---

## 2. `ForAll()` — Functional Iteration (Not a `for` Loop!)

Developers coming from C#/Java/JS often misunderstand `ForAll()`.
* In Power Fx, `ForAll(Table, Formula)` is like **`Array.map()`**—it evaluates `Formula` for every row and **returns a new Table** (or executes an action like `Patch()` per row).

### The 3 Golden Rules of `ForAll()`
1. **You CANNOT use `Set()` or `UpdateContext()` inside `ForAll()`!** Power Fx blocks mutating variables inside `ForAll` because iterations may run in parallel/out of order.
2. **Use `As` to avoid column name ambiguity:**
   ```powerfx
   ForAll(
       colCart As cartItem,
       Patch(
           OrderLines,
           Defaults(OrderLines),
           {
               Product: LookUp(Products, ProductId = cartItem.Id),
               Quantity: cartItem.Qty
           }
       )
   )
   ```
3. **Bulk `Patch()` is 10× faster than `ForAll(..., Patch(...))`!**
   * `ForAll(colItems, Patch(...))` sends **100 separate HTTP requests** for 100 rows.
   * Wrapping `ForAll` *inside* `Patch` sends **1 single batch request**:
   ```powerfx
   // ✅ BEST PRACTICE: Single-batch bulk insert/update!
   Patch(
       OrderLines,
       ForAll(
           colCart As item,
           {
               Title: item.Name,
               Quantity: item.Qty
           }
       )
   )
   ```

---

## 3. User-Defined Functions (UDFs) & Types (UDTs) — 2026 Modern Power Fx

In classic Power Apps, if you needed the same tax calculation or date formatting on 8 screens, you had to copy-paste the formula 8 times (or abuse a hidden Toggle control!).

In modern Power Fx, you write **User-Defined Functions (UDFs)** directly inside **`App.Formulas`**!

### Pure UDF Example (Returns a Value)
```powerfx
// App.Formulas
CalculateWorkingDays(startDate: Date, endDate: Date): Number =
    With(
        { totalDays: DateDiff(startDate, endDate, TimeUnit.Days) + 1 },
        totalDays - (RoundDown(totalDays / 7, 0) * 2)
    );

FormatCurrencyINR(amount: Number): Text =
    Text(amount, "₹#,##0.00");
```
Now on *any* screen, you simply call:
```powerfx
CalculateWorkingDays(dpStart.SelectedDate, dpEnd.SelectedDate)
FormatCurrencyINR(ThisItem.Salary)
```

### User-Defined Types (UDTs)
You can also define reusable record schemas in `App.Formulas` for `ParseJSON()` or UDF parameters:
```powerfx
// App.Formulas
UserSummary := Type({ Name: Text, Email: Text, IsActive: Boolean });
```

---

## 4. `ParseJSON()` — Reading Untyped JSON from APIs & Flows

When a Power Automate flow or Custom Connector returns a raw JSON string, `ParseJSON()` turns it into a `Dynamic` (untyped) object that you cast with typed functions (`Text()`, `Value()`, `Boolean()`, `DateTimeValue()`, `Table()`):

```powerfx
With(
    {
        jsonObj: ParseJSON(GetWeatherFlow.Run("Bengaluru").response)
    },
    {
        City: Text(jsonObj.city),
        TempC: Value(jsonObj.temperature),
        IsRaining: Boolean(jsonObj.raining)
    }
)
```
*(Or pass a UDT directly: `ParseJSON(jsonString, UserSummary)` for instant strong typing!)*

---

## 5. Error Handling (`IfError`, `IsError`, `Notify`, `App.OnError`)

Never let a raw red Power Apps banner confuse end users!

### Local Error Handling (`IfError`)
Use `IfError()` like `try / catch` around `Patch()`, `SubmitForm()`, or Flow calls:
```powerfx
IfError(
    Patch(
        LeaveRequests,
        Defaults(LeaveRequests),
        { Title: txtTitle.Value, Days: Value(txtDays.Value) }
    ),
    // Catch block: runs ONLY if Patch fails
    Notify(
        "Could not save request: " & FirstError.Message,
        NotificationType.Error,
        5000
    ),
    // Success block (optional 3rd argument): runs ONLY if Patch succeeds!
    Notify("Leave request submitted!", NotificationType.Success);
    Navigate(HomeScreen)
)
```

### Global Error Handler (`App.OnError`)
In **`App.OnError`**, catch any unhandled error across the entire app (great for logging to Azure Application Insights or Dataverse Error Logs):
```powerfx
// App.OnError
Notify(
    "Something went wrong (" & FirstError.Source & "): " & FirstError.Message,
    NotificationType.Error
);
Trace(
    "UnhandledAppError",
    TraceSeverity.Error,
    { Message: FirstError.Message, Source: FirstError.Source, Observed: FirstError.Observed }
)
```
