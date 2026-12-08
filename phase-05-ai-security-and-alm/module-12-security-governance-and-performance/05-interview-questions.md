# Module 12 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Dataverse Security Roles, `Append` vs. `Append To`, Teams, Column-Level Security, DLP Policies, and Power Apps Monitor

---

### 1. Explain `Append` vs. `Append To` in Dataverse Security Roles with a concrete example.
**Why it's asked:** The #1 most famous Dataverse security interview question across TCS, Infosys, Accenture, and Microsoft.

**Strong Answer:**
* **"Append `Child` TO `Parent`":**
  * **`Append`** is required on the **Child** table (the table that *holds* the Lookup column).
  * **`Append To`** is required on the **Parent** table (the table being *referenced* by the Lookup).
* *Example:* If an employee creates a **`Leave Request`** and selects a **`Department`** in the Lookup field, they need **`Append`** on `Leave Request` and **`Append To`** on `Department`. Without both, Dataverse throws an `"Insufficient Permissions: prvAppend / prvAppendTo"` error!

---

### 2. A developer hides a `Salary` text box in a Canvas App using `Visible = (User().Email = "hr@contoso.com")`. Why is this a critical security flaw, and how do you fix it?
**Why it's asked:** Tests "Security by Obscurity" vs. true server-side RBAC.

**Strong Answer:**
* Setting `Visible = false` in Canvas App UI is **only cosmetic**—the data is still downloaded to the client browser or accessible directly via the **Dataverse Web API** / Power BI / Excel export!
* **Fix:** Enable **Column-Level Security (Field-Level Security)** on the `Salary` column in Dataverse and create a **Column Security Profile** granting Read/Write *only* to the HR Payroll team. Dataverse then strips/masks the column server-side for everyone else.

---

### 3. Compare **Owner Teams**, **Access Teams**, and **Microsoft Entra ID Group Teams**. Which do you recommend for enterprise role management?
**Why it's asked:** Enterprise identity & RBAC architecture question (Deloitte, Microsoft, Infosys).

**Strong Answer:**
* **Owner Team:** Owns records and holds Security Roles.
* **Access Team:** Lightweight per-record sharing (no Security Roles, cannot own records)—great for ad-hoc collaboration on a single Case/Deal.
* **Entra ID Group Team (Recommended):** Binds a Dataverse Team directly to a **Microsoft Entra ID Security Group**. Admins manage group membership in Entra ID/IT ServiceNow, and Dataverse automatically syncs Security Roles when users sign in—eliminating manual role administration.

---

### 4. What happens if a user is assigned two Security Roles: Role A gives `User`-level Read on `Orders`, and Role B gives `Business Unit`-level Read on `Orders`?
**Why it's asked:** Tests cumulative/additive privilege evaluation.

**Strong Answer:**
* Security Roles in Dataverse are **cumulative (additive / least-restrictive)**—the user receives the **union (highest level)** of privileges across all assigned roles (and their Teams). So the user gets **`Business Unit`-level Read** on `Orders`. *(Note: Column Security Profiles are also additive).*

---

### 5. Explain the 3 DLP Policy connector buckets (`Business`, `Non-Business`, `Blocked`) and how **Connector Endpoint Filtering** works.
**Why it's asked:** Core Power Platform governance question.

**Strong Answer:**
* Connectors in **Business** can only communicate with other **Business** connectors inside the same app/flow; **Non-Business** can only talk to **Non-Business**; **Blocked** connectors cannot be used at all. Mixing `Business` (`Dataverse`) and `Non-Business` (`RSS`) is blocked at save/runtime.
* **Connector Endpoint Filtering** adds granular URL rules inside `HTTP` / `Custom Connectors` (e.g., `Allow https://*.contoso.com/*`, `Deny *`), letting makers call approved internal APIs while blocking arbitrary external endpoints.

---

### 6. How do you debug a Canvas App where a Gallery screen takes 8 seconds to load, and what is the most common culprit you find in **Power Apps Monitor**?
**Why it's asked:** Senior performance debugging question.

**Strong Answer:**
* Open **Power Apps Monitor** and watch the network timeline during screen load.
* The #1 culprit is the **N+1 query pattern**—seeing dozens of tiny `getRow` calls fired by `LookUp()` formulas placed *inside* a Gallery row template.
* **Fix:** Replace `LookUp()` inside Galleries with Dataverse dot-notation (`ThisItem.Department.Name`), `With()`, or pre-joined/Explicit Column Selection (`ShowColumns()`).

---

### 7. What is the difference between **Manager Hierarchy** and **Position Hierarchy** security in Dataverse?
**Why it's asked:** Tests advanced enterprise reporting-line security.

**Strong Answer:**
* **Manager Hierarchy:** Uses the user's `Manager` lookup (synced from Entra ID) so managers automatically see their direct/indirect reports' records—restricted to the **same Business Unit**.
* **Position Hierarchy:** Uses custom Job Positions (`VP → Director → Manager`), allowing managers to view records **across different Business Units**.

---

### 8. How does **Cross-BU (Matrix) Record Ownership** work in modern Dataverse?
**Why it's asked:** Checks modern Dataverse security vs. legacy pre-2022 limits.

**Strong Answer:**
* Historically, a user could only own records in their *own* Business Unit. Modern Dataverse allows enabling **Matrix Data Access**, where a user in `BU A` can be assigned a Security Role scoped to `BU B` and own/access records inside `BU B` without changing their primary BU.

---

### 9. How do you capture production errors and custom user-journey metrics from a live Canvas App?
**Why it's asked:** Production observability question (MAANG / Accenture).

**Strong Answer:**
* Connect the Canvas App to **Azure Application Insights** via its **Instrumentation Key / Connection String** on the `App` object, implement **`App.OnError`** for global unhandled error capture, and call **`Trace("EventName", TraceSeverity.Information, { ... })`** for custom business telemetry.

---

### 10. What is **Tenant Isolation** in Power Platform Admin Center, and when do enterprises enable it?
**Why it's asked:** Enterprise data-exfiltration prevention question.

**Strong Answer:**
* **Tenant Isolation** blocks cross-tenant connections using Microsoft Entra ID-based connectors (e.g., Outlook, SharePoint, Teams, Dataverse)—preventing a user from signing into their personal/external company's Microsoft 365 account inside a corporate Power Automate flow to exfiltrate data. Enterprises can whitelist specific partner tenants if needed.
