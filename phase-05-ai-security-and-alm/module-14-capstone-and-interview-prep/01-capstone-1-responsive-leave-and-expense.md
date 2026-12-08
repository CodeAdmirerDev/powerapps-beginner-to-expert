# 01 — Capstone Project 1: Responsive Leave & Expense Tracker

> **Level:** Intermediate (Modules 01–05, 08, 12)  
> **Stack:** Canvas App (Fluent UI v9 + Responsive Containers), Dataverse, Power Fx (`App.Formulas`, UDFs, `With`, `IfError`), Power Automate (`Scope` Try-Catch)

---

## 1. Business Requirements
Build a mobile-and-desktop app for employees and managers to:
1. Submit Leave Requests and Expense Claims with receipt uploads.
2. Calculate working days automatically and enforce zero-delegation filtering.
3. Trigger an automated Manager Approval workflow in Teams/Email.
4. Ensure employees only see their own requests, while managers see their team's requests.

---

## 2. Data Model (Dataverse)

| Table | Ownership | Key Columns |
| :--- | :--- | :--- |
| **`Department`** | Organization | `Department Name` (Text), `Cost Center` (Text), `Manager` (Lookup → `User`) |
| **`Leave Request`** | User/Team | `Request ID` (AutoNumber `LR-{SEQNUM:4}`), `Start Date` (**Date Only**), `End Date` (**Date Only**), `Total Days` (**Formula**), `Approval Status` (**Global Choice**), `Department` (Lookup → `Department`), `Rejection Reason` (Text) |
| **`Expense Claim`** | User/Team | `Claim ID` (AutoNumber `EXP-{SEQNUM:4}`), `Amount` (**Currency**), `Receipt` (**File** column), `Approval Status` (**Global Choice**) |

* **Business Rule (Entity Scope):** On `Leave Request`, if `Approval Status = Rejected` → make `Rejection Reason` **Business Required**.

---

## 3. Canvas App Architecture Checklist
* [ ] **Settings:** `Scale to fit = OFF`, Modern Controls + Modern Theme (`App.Theme`).
* [ ] **4-Container Shell:** `Root (Vertical)` → `Header` + `Body (Horizontal: Collapsible Sidebar + Scrollable Main)`.
* [ ] **`App.Formulas`:** Define `CurrentUser`, `IsManager`, and `FormatDaysBadge(days: Number): Text` UDF.
* [ ] **`App.StartScreen`:** Deep-link support (`If(!IsBlank(Param("reqId")), DetailScreen, HomeScreen)`).
* [ ] **Zero Delegation Warnings:** Use `With()` + `StartsWith()` + `SortByColumns()` in Galleries.
* [ ] **Double-Click Protection & Error Handling:** `IfError()` around `Patch()` + `locIsSaving` disable state + `App.OnError` logging via `Trace()`.
* [ ] **Power Automate Flow:** Automated trigger (`Select columns = ca_approvalstatus`, `Filter rows = Pending`) inside `Scope: Try / Catch` sending an Approval card and updating Dataverse.

---

## 4. Definition of Done
* Verified **0 errors / 0 delegation warnings** in App Checker.
* Verified responsiveness across Desktop, Tablet, and Phone in Preview.
* Profiled screen load in **Power Apps Monitor** (`getRows` only, zero N+1 `LookUp` calls).
