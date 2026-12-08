# 03 — Performance Profiling: Power Apps Monitor & Application Insights

> **Rule of Engineering:** Never guess why an app is slow—**measure it!** Power Platform gives you Chrome DevTools-style network profiling via **Monitor** and production observability via **Azure Application Insights**.

---

## 1. Power Apps Monitor (Your Network & Formula Profiler)

Open **Monitor** from Canvas Studio (**Tools → Monitor**) or from `make.powerapps.com` (**Apps → ... → Monitor**):

### What Monitor Shows You in Real Time
* Every **`getRows`** / **`createRow`** / **`patchRow`** HTTP call to Dataverse/SharePoint/SQL.
* Exact **Duration (ms)**, **Response Size (bytes)**, and **HTTP Status (`200`, `400`, `429`)**.
* Which exact **Control & Formula** triggered the network call!
* **How to spot bugs in Monitor:**
  * **N+1 Query Problem:** Seeing 50 consecutive `getRow` calls when a Gallery loads → caused by putting `LookUp()` *inside* a Gallery label! Fix by using Dataverse `$expand` (`ThisItem.Department.Name`) or `With()`.
  * **Bloated Payload:** `getRows` returning 4 MB for 100 rows → check **Explicit Column Selection (ECS)** or use `ShowColumns()`.
  * **Redundant Calls:** Same table fetched 3 times on `OnVisible` → wrap in `App.Formulas` or `With()`.

*(You can even **Invite a user** to a live Monitor session to debug a bug happening only on their laptop/phone!)*

---

## 2. Production Telemetry: Azure Application Insights

In **App → Instrumentation key** (in Canvas Studio) or **PPAC → Analytics** (for Dataverse/MDA):
* Paste your **Azure Application Insights Connection String / Instrumentation Key**.
* Power Apps automatically logs **screen load times, session counts, browser/OS, and unhandled errors**.
* Add custom telemetry anywhere in Power Fx using **`Trace()`**:
  ```powerfx
  Trace(
      "LeaveRequestSubmitted",
      TraceSeverity.Information,
      {
          Department: drpDepartment.Selected.'Department Name',
          TotalDays: Value(txtDays.Value)
      }
  )
  ```

---

## 3. Top 8 Enterprise Performance Checklist

1. **Use `App.Formulas` instead of `App.OnStart`** (lazy evaluation = instant startup).
2. **Wrap independent data loads in `Concurrent()`**.
3. **Zero Delegation Warnings** (never rely on 500/2,000-row client filtering).
4. **Never put `LookUp()` inside a Gallery row** (use Dataverse dot-notation `ThisItem.Parent.Name` or pre-join).
5. **Use `Patch(Table, ForAll(...))` for bulk writes** instead of `ForAll(..., Patch(...))`.
6. **Keep Gallery templates flat** (avoid 4+ nested containers inside a repeating row).
7. **Enable `DelayOutput` (`TextInputTriggerOutput.Delayed`)** on search boxes so `Filter()` doesn't fire on every single keystroke!
8. **Compress media & avoid >10 screens with heavy cross-screen control references** (split huge 40-screen monoliths into focused apps or Custom Pages).
