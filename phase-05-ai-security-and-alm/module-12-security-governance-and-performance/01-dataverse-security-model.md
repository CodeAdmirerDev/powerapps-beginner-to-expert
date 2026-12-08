# 01 — Dataverse Security Model (BUs, Roles, Teams & Column Security)

---

## 1. Business Units (BUs) — Organizational Boundaries

A **Business Unit (BU)** represents a department, regional branch, or subsidiary (e.g., `Root BU` → `India BU`, `US BU`, `EMEA BU`).
* Every user and team belongs to **one** primary Business Unit.
* *(Modern Dataverse supports **Matrix/Cross-BU ownership**, allowing a user in `India BU` to own records in `EMEA BU` if assigned a Security Role scoped to `EMEA BU`.)*

---

## 2. Security Roles: The 8 Privileges & 5 Access Levels

A **Security Role** is a permission matrix applied to a **User** or **Team** (multiple roles are **additive**—the user gets the *highest* privilege across all their assigned roles!).

### The 5 Access Levels (Circles / Pie Icons)
1. **None (Empty):** No access.
2. **User (Quarter pie):** Only records **owned by the user** (or shared with them).
3. **Business Unit (Half pie):** Records owned by anyone in the user's **same Business Unit**.
4. **Parent: Child Business Units (Three-quarter pie):** Records in the user's BU **plus all child BUs** underneath it.
5. **Organization (Full green circle):** **All records** in the entire Dataverse environment. *(Organization-owned tables only have None or Organization!)*

### The 8 Privileges (Especially `Append` vs. `Append To`!)
`Create`, `Read`, `Write`, `Delete`, `Assign` (change Owner), `Share` (grant ad-hoc access), plus the two most misunderstood privileges:

| Privilege | Plain-English Meaning | Concrete Example (`Leave Request` → `Department`) |
| :--- | :--- | :--- |
| **`Append`** | *"I can attach THIS record to another record (set a Lookup ON this record)."* | To set the `Department` Lookup *on* a `Leave Request`, the user needs **`Append`** on `Leave Request`. |
| **`Append To`** | *"Other records can link TO this record (point a Lookup AT this record)."* | To allow `Leave Request` to point to `Department`, the user needs **`Append To`** on `Department`! |

> 💡 **Memory Trick:** **"Append `Child` TO `Parent`"** — `Append` goes on the **Child** (table holding the Lookup); `Append To` goes on the **Parent** (table being looked up)!

---

## 3. Teams: Owner Teams vs. Access Teams vs. Entra ID Group Teams

| Team Type | Can Own Records? | Has Security Roles? | Best Use Case |
| :--- | :--- | :--- | :--- |
| **Owner Team** | **Yes** | **Yes** | A persistent group (e.g., *HR Payroll Team*) that owns records together and shares a common Security Role. |
| **Access Team** | **No** | **No** | Dynamic, ad-hoc sharing on **individual records** (e.g., adding 3 external reviewers to *one* specific Deal/Case without creating hundreds of Owner Teams). |
| **Microsoft Entra ID Group Team** | **Yes** | **Yes** | **Enterprise Best Practice!** Link a Dataverse Team to an **Entra ID Security Group**—when IT adds/removes a user in Entra ID, Dataverse automatically grants/removes their Security Role on next login! |

---

## 4. Column-Level (Field-Level) Security & Hierarchy Security

* **Column-Level Security (FLS):** Suppose HR employees can Read/Write `Employee` records, **but only Payroll Admins** should see or edit the `Salary` and `SSN` columns.
  * Enable **Enable column security** on that specific column → create a **Column Security Profile** (`Read`, `Update`, `Create` = Allowed/Not Allowed) → assign to Payroll users/teams.
  * Enforced **server-side** across Canvas Apps, Model-Driven Apps, Flows, and Web API!
* **Hierarchy Security:**
  * **Manager Hierarchy:** Automatically lets a manager (defined via `User.Manager` in Entra ID) read/edit their direct & indirect reports' records without manual sharing.
  * **Position Hierarchy:** Allows cross-BU reporting lines based on job positions.
