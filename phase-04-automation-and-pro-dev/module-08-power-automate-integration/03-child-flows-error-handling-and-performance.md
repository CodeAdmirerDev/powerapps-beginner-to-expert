# 03 — Child Flows, Error Handling (`Scope`) & Performance

---

## 1. Try-Catch-Finally Error Handling with `Scope`

Every production Power Automate flow must handle failures gracefully—never let a flow silently fail in Run History!

```text
[Scope: Try]
   ├── List rows / Update row / Call API
   └── ...
[Scope: Catch]  <-- Configure run after: "has failed", "is skipped", "has timed out"
   ├── Filter array / result('Scope_Try') to extract exact failed action message
   ├── Log error to Dataverse Error Log table OR send Teams alert
   └── Terminate (Status: Failed)
[Scope: Finally] <-- Configure run after: ALL (Succeeded, Failed, Skipped, TimedOut)
   └── Clean up temp flags / Respond to PowerApps with error status
```

* **How to extract the exact error message in `Catch`:**
  Use the `result('Scope_Try')` expression inside a **Filter array** (`item()?['status']` is equal to `'Failed'`) to grab the exact failing action name and error message!

---

## 2. Child Flows (Modular Reuse Inside Solutions)

If 5 different flows all need to *"Generate an Approval PDF and Upload to SharePoint"* or *"Send Standardized Error Alert"*, don't copy-paste 15 actions 5 times!

1. Create both the **Parent Flow** and **Child Flow** inside the **same Solution**.
2. Child Flow trigger: **`Manually trigger a flow`** (or `Power Apps (V2)`) with defined inputs.
3. Child Flow end: **`Respond to a PowerApp or flow`** (mandatory, even if returning a simple `status = "OK"`).
4. In the Child Flow's properties → **Run only users** → set connections to **Use this connection** (not *"Provided by run-only user"*), otherwise the Parent Flow cannot call it!
5. In the Parent Flow, use the **`Run a Child Flow`** action.

---

## 3. Performance & Concurrency Traps

### Trap 1: `Apply to each` Sequential Slowness vs. Variable Race Conditions
* By default, `Apply to each` runs **sequentially (`Concurrency = 1`)**. Looping 1,000 items sequentially can take 30+ minutes!
* You can turn on **Concurrency Control** (in `Apply to each → Settings`, up to **50** parallel threads) to make it 20× faster—**HOWEVER**:
  > ⚠️ **CRITICAL BUG:** Never use **`Set variable`** or **`Append to array variable`** inside a parallel `Apply to each`! Parallel threads overwrite the shared variable and corrupt your data.
  * **Fix:** Use **`Select`** and **`Filter array`** (which are pure, lock-free server transformations that run in milliseconds!) instead of `Apply to each` + `Append to array variable`.

### Trap 2: Power Platform Requests (PPR) & API Throttling (`429`)
* Every action inside a loop counts as a **Power Platform Request** (daily limits apply per license).
* **Best Practices:**
  * Always set **Select columns** and **Filter rows** on Dataverse `List rows`.
  * Use **`Select`** / **`Join`** / **`Filter array`** instead of `Apply to each` wherever possible.
  * Configure **Retry Policy** (Exponential Interval) on HTTP/API actions to handle transient `429` / `503` errors.
