# Level 2: Medium Scenarios (Intermediate / Senior Maker)

> **Who this is for:** Developers comfortable with Canvas & Model-Driven basics who want to master **Delegation**, **Bulk Operations**, **Converged Apps**, **Production Flow Error Handling**, **AI Prompts**, and **Dataverse Security**.

---

### Scenario 2.1 — Zero-Delegation 50,000-Row Order Search + Reusable UDF (Canvas / Power Fx Dev)
**Problem:** A sales Canvas App queries an `Orders` table with 50,000+ rows. Users need to filter by `Region`, `Order Date` (last 30 days), and `Customer Name`, plus see a formatted tax total (`₹1,250.00`).
* **Requirements:**
  * **Zero delegation warnings** in App Checker.
  * Tax calculation (`Amount * 1.18`) and currency formatting must be reusable across 4 screens without duplicating formulas.
* **Tips to Solve:**
  1. Never call `DateAdd(Today(), -30, ...)` directly inside `Filter()`—pre-compute `varCutoffDate` inside **`With()`** first!
  2. On Dataverse, use `StartsWith()` or `Search()` (both delegable). On SharePoint, stick to `StartsWith()` and pre-filter by `Region` + `Order Date` inside `With()` first.
  3. Define a **User-Defined Function (UDF)** in `App.Formulas`:
     `FormatWithGst(amt: Number): Text = Text(amt * 1.18, "₹#,##0.00");`
* **Definition of Done:** App Checker shows **0 delegation warnings**; `Power Apps Monitor` confirms `$filter` and `$select` are sent to the server.

---

### Scenario 2.2 — High-Speed Bulk Timesheet Submission (Power Fx Performance Dev)
**Problem:** Consultants log 5 project rows for the week in an in-memory staging grid and click **Submit Week**. Currently, `ForAll(colRows, Patch(...))` takes 12 seconds and throws errors silently.
* **Requirements:**
  * Submit all 5+ rows in a **single batched network request**.
  * Catch any server validation error cleanly and keep the user's unsaved grid intact.
* **Tips to Solve:**
  1. Invert the pattern: use **`Patch(Timesheets, ForAll(colRows As r, { ... }))`** instead of `ForAll(..., Patch(...))`.
  2. Wrap the bulk `Patch()` in **`IfError()`**—only call `Clear(colRows)` inside the 3rd (success) argument!
  3. Verify in **Power Apps Monitor** that only **1 batch request** fires instead of 5–10 sequential `createRow` calls.
* **Definition of Done:** Saving 10 rows takes ~1 second in a single batch; failed saves preserve `colRows`.

---

### Scenario 2.3 — Converged "Reject with Reason" Modal Dialog (Model-Driven + Custom Page Dev)
**Problem:** In your Model-Driven App, managers clicking **Reject** currently have to manually change Status, scroll down, type `Rejection Reason`, and click Save. Build a sleek 1-click **Reject** popup dialog.
* **Requirements:**
  * Clicking **Reject** on the Command Bar opens a centered **Custom Page Modal Dialog** pre-loaded with that record's details.
  * Submitting updates Dataverse (`Status = Rejected`, `Rejection Reason`), closes the dialog, and **immediately refreshes** the underlying Model-Driven Form.
* **Tips to Solve:**
  1. Create a 1-screen **Custom Page** (`Scale to fit = OFF`), read `Param("recordId")`, and wrap it in **`GUID(...)`** inside `LookUp()`.
  2. On **Confirm Reject**, call `Patch(...)` then `Back()` to close the dialog.
  3. Trigger the dialog from a Command Bar JS Web Resource using `Xrm.Navigation.navigateTo({ pageType: "custom", name: "<logical_name>", ... }, { target: 2, ... })` and call **`primaryControl.data.refresh(false)`** inside `.then()`.
* **Definition of Done:** Underlying MDA Form shows `Rejected` + the new reason immediately after the modal closes without a manual browser F5.

---

### Scenario 2.4 — Infinite-Loop-Safe Approval Flow with `Scope` Try-Catch & FetchXML (Power Automate Dev)
**Problem:** When a `Leave Request` changes to `Pending`, trigger a Teams Approval, update the status, and also calculate the employee's **Total Approved Days This Year** using FetchXML.
* **Requirements:**
  * Must **never** trigger an infinite loop when updating the same row.
  * Any API/Dataverse failure must be caught and logged with the exact failing action name.
* **Tips to Solve:**
  1. On the Dataverse trigger, set **Select columns = `ca_approvalstatus`** and **Filter rows = `ca_approvalstatus eq 100000001`** (`Pending`).
  2. Use a FetchXML query with `aggregate="true"` (`SUM` on `ca_totaldays`) in `List rows`—avoid pulling 500 rows just to sum them in a loop!
  3. Wrap main steps in **`Scope: Try`** and add **`Scope: Catch`** (`Configure run after: has failed, is skipped, has timed out`), extracting the error via `result('Try')`.
* **Definition of Done:** Approving a request updates the row once (1 flow run, no recursion); forcing an error triggers `Catch` and logs the exact failing step.

---

### Scenario 2.5 — AI Builder Ticket Triage with Deterministic JSON (AI / Automation Dev)
**Problem:** Support emails arrive in free-form English (`"VPN keeps dropping since morning, can't join client call!"`). Automatically classify `Category`, `Urgency`, and draft a 1-sentence `Triage Note`.
* **Requirements:**
  * Must return structured **JSON** (never messy paragraphs) and handle low-confidence/invalid outputs safely.
* **Tips to Solve:**
  1. Build an **AI Builder Custom Prompt** with **Output = JSON** and **Temperature = `0`** (deterministic!).
  2. Call it from Power Automate (`Create text with GPT using a prompt`) or Power Fx (`MyPrompt.Predict(...)` + `ParseJSON()`).
  3. Always wrap `ParseJSON()` in `IfError()` and route `Urgency = High` to a human approval/notification before auto-closing anything.
* **Definition of Done:** Free-form text produces valid JSON every time and populates Dataverse columns cleanly.

---

### Scenario 2.6 — Multi-Tier HR Security: Row + Column-Level Security (Security / Admin Dev)
**Problem:** In an `Employee` table, Employees can view their own record, Managers can view their Business Unit's records, and **only Payroll Admins** can view or edit `Bank Account` and `Base Salary`.
* **Requirements:**
  * Hiding fields in Canvas UI (`Visible = false`) is **not** allowed as a security control.
* **Tips to Solve:**
  1. Ensure `Employee` table ownership is **User or Team**.
  2. Create Security Roles with `Read`: `User` (for Employees) vs. `Business Unit` (for Managers), and assign them via **Microsoft Entra ID Group Teams**.
  3. Enable **Column Security** on `Bank Account` and `Base Salary`, and create a **Column Security Profile** granting `Read/Update` *only* to Payroll Admins.
* **Definition of Done:** Testing as a non-Payroll Manager via Dataverse Web API or Model-Driven Form returns masked/null values for `Base Salary`.
