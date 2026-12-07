# 04 — Business Rules, Dataverse vs. SharePoint vs. SQL & Hands-On Lab

---

## 1. Business Rules in Dataverse (No-Code Validation & UI Logic)

A **Business Rule** lets you apply conditional logic (`IF ... THEN ... ELSE ...`) directly on a Dataverse table without writing JavaScript or C#.

### What Business Rules Can Do
* **Show / Hide** columns on a form
* **Lock / Unlock** columns (read-only)
* **Set Business Required** (make a field mandatory dynamically—e.g., *IF `Status = Rejected` THEN make `Rejection Reason` required*)
* **Set Field Value** or **Set Default Value**
* **Show Error Message** (blocks saving the record if validation fails!)
* **Show Recommendation** (suggests a value to the user with an "Apply" button)

### The 3 Scopes of a Business Rule (Crucial!)

| Scope | Where It Runs | When to Use It |
| :--- | :--- | :--- |
| **Specific Form** (e.g., *Main Form*) | **Client-side only** (inside that one Model-Driven Form) | UI-only tweaks on one form. |
| **All Forms** | **Client-side only** (across all Model-Driven Forms for that table) | UI show/hide/lock rules across all forms. |
| **Entity (Table)** | **Server-side + Client-side!** Runs even when data is inserted via **Canvas App, Power Automate, Excel import, or Web API**! | **Data integrity rules** (e.g., *"End Date must be >= Start Date"*, *"Rejection Reason is required when Rejected"*). |

> ⚠️ **Business Rule Limitations (Know When to Switch Tools):**
> * Can **only** work on the **current table** (and read direct `N:1` parent fields—cannot loop over child `1:N` records).
> * Cannot call external REST APIs or send emails (use **Power Automate** or **Plug-ins** for that).
> * **Show/Hide** and **Lock/Unlock** actions only affect Model-Driven Forms—Canvas Apps ignore UI-only Business Rule actions (though Canvas Apps *do* enforce **Entity-scope** validation errors and default values!).

---

## 2. Dataverse vs. SharePoint Lists vs. Azure SQL

This is the **#1 architectural decision** in Power Platform projects:

| Dimension | **Microsoft Dataverse** | **SharePoint Lists** | **Azure SQL Database** |
| :--- | :--- | :--- | :--- |
| **Licensing Cost** | **Premium** (Power Apps Premium / Per App / PAYG) | **Standard** (Included in Microsoft 365!) | **Premium** + Azure SQL hosting cost |
| **Row Scale** | Millions of rows (Elastic tables: tens of millions+) | Practical limit ~5,000–30,000 items (5,000 view threshold) | Millions of rows |
| **Relational Integrity** | True `1:N`, `N:N`, Cascading Deletes, Alternate Keys | Weak (Lookup columns have no cascading delete or true FK enforcement) | Full SQL Foreign Keys, Indexes, Stored Procedures |
| **Security Model** | **Granular:** Business Units, Roles, Row-level (`Owner`), Field-level | **Basic:** List/Site level (item-level permissions break down at >5,000 items!) | **Manual:** SQL permissions don't map automatically to Entra ID end-users in Canvas Apps |
| **Model-Driven Apps** | **Yes** (Native) | **No** | **No** (unless wrapped in Virtual Table) |
| **Delegation in Canvas Apps** | Excellent (supports most filters/sorts) | Limited (`Search`, `CountRows`, many filters are **not** delegable!) | Good (supports Views & Stored Procs via Power Automate) |
| **ALM / Solutions** | **First-class:** Tables, columns, & security package cleanly into Solutions | **Painful:** Must recreate lists via PowerShell/PnP scripts across Dev/Test/Prod | **Separate:** Needs DACPAC/EF migrations alongside Solutions |
| **Offline Support** | **Built-in** mobile offline profiles | Very limited (`SaveData`/`LoadData` manual cache) | Manual / Not built-in |

### Decision Cheat Sheet
* **Choose SharePoint Lists** when: Budget is **$0 extra** (M365 seeded licenses only), data is small (< 5,000 rows), security is simple (everyone in the team sees the list), and you're building a lightweight Canvas App.
* **Choose Dataverse** when: You are building a **serious, scalable business app**, need **Model-Driven Apps**, **row-level/field-level security**, **complex relationships**, **offline mobile**, or clean **Dev → Test → Prod ALM**.
* **Choose Azure SQL** when: Data already lives in an enterprise SQL warehouse/ERP, you need heavy **SQL analytical queries / stored procedures**, or external non-Power Platform apps heavily read/write the same DB. *(Tip: You can expose Azure SQL inside Dataverse using **Virtual Tables**!)*

---

## 3. Hands-On Lab: Build a Mini "Training & Asset" Schema (25 Minutes)

Practice everything from Module 02 inside your `Dev - Learning` (or Trial) environment at [make.powerapps.com](https://make.powerapps.com):

### Step 1: Create a Global Choice
1. Go to **Choices** (in the left sidebar under *More* or inside a Solution) → **+ New choice**.
2. Name: `Approval Status`.
3. Add items: `Draft`, `Pending`, `Approved`, `Rejected`. Click **Save**.

### Step 2: Create Two Custom Tables
1. **Table 1: `Department`**
   * Ownership: **Organization** (global reference table).
   * Primary Name column: `Department Name`.
2. **Table 2: `Leave Request`**
   * Ownership: **User or Team** (so employees only see their own requests).
   * Expand **Advanced options** → check **Audit changes to its data**.
   * Change Primary Name column to **AutoNumber** (Format: `LR-{SEQNUM:4}`).

### Step 3: Add Columns & Relationship to `Leave Request`
1. **Lookup (`N:1`):** Add a Lookup column `Department` pointing to the `Department` table.
2. **Date Only Columns:** Add `Start Date` and `End Date` — set **Time zone adjustment** to **Date Only**!
3. **Global Choice:** Add `Approval Status` pointing to your `Approval Status` Global Choice (Default: `Draft`).
4. **Text:** Add `Rejection Reason` (Single line of text).
5. **Formula Column (Power Fx):** Add `Total Days` with formula:
   ```powerfx
   DateDiff('Start Date', 'End Date', TimeUnit.Days) + 1
   ```

### Step 4: Configure Cascading & Create a Business Rule
1. Open `Department` → **Relationships** → open the `1:N` relationship to `Leave Request` → set Behavior to **Referential, Restrict Delete** (so nobody can delete a Department that has Leave Requests).
2. Open `Leave Request` → **Business Rules** → **+ Add business rule**:
   * **Name:** `Require Rejection Reason`
   * **Scope:** **Entity** (top right!)
   * **Condition:** `Approval Status` equals `Rejected`
   * **True Action:** Set Business Required → `Rejection Reason` = **Business Required**
   * **False Action:** Set Business Required → `Rejection Reason` = **Not Business Required**
   * **Save** and **Activate**!

3. **Test it:** Go to `Leave Request` → **Edit** (or add a row directly in the table grid) and verify `AutoNumber`, `Total Days` formula, and the Business Rule!
