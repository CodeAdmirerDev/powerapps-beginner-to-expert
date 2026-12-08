# Level 1: Easy Scenarios (Beginner / Foundations)

> **Who this is for:** Developers new to Power Platform learning Dataverse modeling, Modern Canvas UI, basic Power Fx, Model-Driven Apps, and simple Power Automate / API connections.

---

### Scenario 1.1 — Responsive Employee Directory (Canvas UI Dev)
**Problem:** HR wants a clean, mobile-and-desktop **Employee Directory** where staff can search colleagues by name and view their Department and Email.
* **Requirements:**
  * Must adapt cleanly from a `1920px` desktop monitor down to a `390px` mobile phone.
  * Must use **Modern Controls (Fluent UI v9)** and a custom brand color theme.
* **Tips to Solve:**
  1. Turn **OFF** `Scale to fit` in *Settings → Display* first—otherwise containers won't reflow.
  2. Use a **Vertical Root Container** → **Header** + **Horizontal Wrapping Container** (`Wrap = ON`) or a **Vertical Gallery** with `WrapCount` driven by `App.ActiveScreen.Size`.
  3. Set `DelayOutput` (`TextInputTriggerOutput.Delayed`) on the search input so filtering doesn't lag while typing.
  4. Use `App.Formulas` for `CurrentUser = User();` instead of `App.OnStart`.
* **Definition of Done:** 0 errors in App Checker; cards/rows stack to 1 column on `Small` preview and 3–4 columns on `ExtraLarge`.

---

### Scenario 1.2 — Office Supply Request Form with Safe Save (Canvas + Power Fx Dev)
**Problem:** Employees need a quick form to request office supplies (Monitor, Keyboard, Chair), with quantity > 0 validation and friendly error handling.
* **Requirements:**
  * Save requests to a Dataverse table (`Supply Request`).
  * Prevent double-clicking the **Submit** button.
  * Show a green success toast or red error toast if saving fails.
* **Tips to Solve:**
  1. Create a `Supply Request` table with **User or Team** ownership, an **AutoNumber** Primary Name (`SUP-{SEQNUM:4}`), and a Global Choice for `Item Category`.
  2. Use a local context variable `locIsSaving` to disable the Submit button during the `Patch()` call.
  3. Wrap `Patch('Supply Requests', Defaults('Supply Requests'), { ... })` inside **`IfError()`** with both an error `Notify()` and success `Notify()`.
* **Definition of Done:** Clicking Submit once disables the button until save completes; `AutoNumber` generates `SUP-0001` automatically.

---

### Scenario 1.3 — Company Library & Book Tracker (Dataverse Data Modeler)
**Problem:** Build the Dataverse schema for a company library where books have genres, authors, and checkout dates—and users in different time zones must see the exact same `Published Date`.
* **Requirements:**
  * Prevent anyone from deleting a `Publisher` if `Books` still reference it.
  * Make `ISBN` unique across all books.
* **Tips to Solve:**
  1. Set `Published Date` to **Date Only** (under *Advanced options → Time zone adjustment*) so UTC offsets never shift the date by 1 day!
  2. Add an **Alternate Key** on the `ISBN` column to enforce database-level uniqueness.
  3. On the `1:N` relationship (`Publisher → Book`), set Delete behavior to **Referential, Restrict Delete**.
* **Definition of Done:** Attempting to insert two books with the same `ISBN` fails; deleting a `Publisher` with linked books is blocked.

---

### Scenario 1.4 — Vendor Onboarding Portal (Model-Driven App Dev)
**Problem:** Procurement needs a back-office portal to track `Vendors` and their `Contracts` with a 3-stage onboarding bar (`1. Submitted → 2. Legal Review → 3. Active`).
* **Requirements:**
  * When viewing a `Vendor`, staff must see all related `Contracts` on the same screen.
  * Staff must be blocked from moving to `Active` until `Tax ID` is filled.
* **Tips to Solve:**
  1. Build a **Model-Driven App** (no Canvas screens needed!).
  2. Add a **Subgrid** (`Show related records`) for `Contracts` onto the `Vendor` Main Form.
  3. Create a **Business Process Flow** (`Vendor Onboarding`) with `Tax ID` marked **Required** inside Stage 2 (`Legal Review`).
* **Definition of Done:** `Next Stage` in the BPF refuses to advance while `Tax ID` is blank; `+ New Contract` inside the Vendor subgrid pre-fills the Vendor lookup.

---

### Scenario 1.5 — Daily Pending Approvals Digest (Power Automate Dev)
**Problem:** Managers forget to check the portal. Every weekday at 9:00 AM, send each manager an email listing how many `Pending` requests are waiting for them.
* **Requirements:**
  * Run on a schedule (Mon–Fri at 9:00 AM).
  * Fetch only `Pending` rows and only the columns needed (`Name`, `Created On`).
* **Tips to Solve:**
  1. Use a **Scheduled cloud flow** (Frequency: `Week`, Mon–Fri).
  2. In Dataverse **`List rows`**, always fill in **Filter rows** (`ca_approvalstatus eq 100000001`) and **Select columns** (`ca_name,createdon`)—never pull all rows and filter in a loop!
  3. Use **`Create HTML table`** on the filtered array before sending via **Send an email (V2)**.
* **Definition of Done:** Flow runs in < 3 seconds and sends a clean HTML table email.

---

### Scenario 1.6 — Public Holiday Lookup via Custom Connector (API / Integration Dev)
**Problem:** Display upcoming public holidays inside a Canvas App by calling a public REST API (`date.nager.at/api/v3/PublicHolidays/2026/IN`).
* **Requirements:**
  * Wrap the REST endpoint in a **Custom Connector** with typed IntelliSense in Power Fx.
* **Tips to Solve:**
  1. In your Solution, create a **Custom Connector** (`Host: date.nager.at`, `Base URL: /`, `Auth: No authentication`).
  2. Add a `GET` action (`GetHolidays`) using **Import from sample** with the full URL.
  3. Paste a real JSON response array into **Response → Import from sample** so Power Apps generates strong types (`ThisItem.localName`, `ThisItem.date`).
* **Definition of Done:** Connector returns `200 OK` in the Test tab, and a Canvas Gallery binds directly to `PublicHolidayAPI.GetHolidays()`.
