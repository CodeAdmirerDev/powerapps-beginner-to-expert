# Module 02 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Dataverse Architecture, Tables, Ownership, Alternate Keys, Date Behaviors, Relationships, Cascading, Smart Columns, and Storage Comparison

---

### 1. What is the difference between User/Team-owned and Organization-owned tables in Dataverse, and can you change ownership after creation?
**Why it's asked:** One of the most common Dataverse data-modeling questions at TCS, Infosys, and Accenture.

**Strong Answer:**
* **User or Team-owned** tables include an `Owner` column, enabling granular **row-level security** (User, Business Unit, Parent-Child BU, Organization).
* **Organization-owned** tables have **no** `Owner` column—access is all-or-nothing (Read/Write all rows or none), ideal for global reference data like `Country`, `Currency`, or `Department`.
* **No**, ownership **cannot** be changed after the table is created. You would have to delete and recreate the table.

---

### 2. Why would a senior developer choose a Manual Intersect Table over a Native Many-to-Many (`N:N`) relationship in Dataverse?
**Why it's asked:** Tests real-world data modeling maturity (asked in Microsoft and enterprise architect interviews).

**Strong Answer:**
* A **Native `N:N`** relationship creates a hidden junction table that **cannot store extra metadata**.
* A **Manual Intersect Table** (a custom table with two `N:1` Lookups) lets you:
  1. Store attributes on the relationship itself (e.g., `Enrollment Date`, `Role`, `Approval Status`).
  2. Apply **Business Rules, Plug-ins, Power Automate triggers, and Auditing** directly on the join record.
  3. Query, filter, and delegate cleanly in Canvas Apps and Model-Driven views.

---

### 3. You are syncing 200,000 customer records nightly from SAP into Dataverse. SAP uses `CustomerCode` (e.g., `CUST-8891`), not Dataverse GUIDs. How do you design the integration for fast, idempotent upserts?
**Why it's asked:** Classic system-integration / MAANG-style scalability question.

**Strong Answer:**
* Define an **Alternate Key** on the `CustomerCode` column in Dataverse.
* **Why:**
  1. Dataverse creates a unique database index on `CustomerCode`, preventing duplicates.
  2. External integrations (Azure Data Factory, Power Automate, or Web API) can perform a direct **Upsert (`PATCH`)** using `accounts(ca_customercode='CUST-8891')` in **one API call**—avoiding 200,000 extra `GET` lookups to resolve GUIDs first.
  3. Also enable **Change Tracking** on the table if SAP needs incremental delta pulls back from Dataverse.

---

### 4. An employee's Birthday is saved as `1995-07-10` by an HR admin in India (IST), but a manager in New York (EST) sees `1995-07-09`. Why did this happen and how do you fix it?
**Why it's asked:** Classic production bug scenario tested at Infosys, Wipro, and Microsoft.

**Strong Answer:**
* The `Birthday` column was created with the default **User Local** time-zone behavior. Dataverse stored `1995-07-10 00:00:00 IST` as `1995-07-09 18:30:00 UTC`, and then converted it to EST (`1995-07-09 13:30:00`) for the New York manager.
* **Fix:** Set the Date/Time column's **Time zone adjustment** to **Date Only** (for birthdays, hire dates, holidays) or **Time-Zone Independent** (for fixed local timestamps). *Note: While User Local → Date Only can be changed, Date Only cannot be reverted back to User Local.*

---

### 5. Compare Formula (Power Fx), Calculated, and Rollup columns in Dataverse. What is a critical limitation of Rollup columns?
**Why it's asked:** Tests understanding of synchronous vs. asynchronous computation in Dataverse.

**Strong Answer:**
* **Formula (Power Fx) & Calculated columns** run **synchronously** in real time when a record is queried/read, and operate on the current row (or `N:1` parent fields). For new development, **Formula (Power Fx)** is preferred.
* **Rollup columns** aggregate child records (`1:N` using `SUM`, `COUNT`, `AVG`, `MIN`, `MAX`).
* **Critical Limitation:** Rollup columns are **asynchronous**—they run via a scheduled background job (default: every **1 hour**), so the value is *not* updated immediately when a child record changes unless triggered via API (`CalculateRollupField`) or a plugin/flow.

---

### 6. Explain the difference between Parental, Referential, and Referential (Restrict Delete) cascading behaviors. Give a real-world example of each.
**Why it's asked:** Tests data integrity and accidental-deletion prevention.

**Strong Answer:**
* **Parental:** Deleting or reassigning/sharing the Parent cascades to **all Child records** (e.g., `Order` → `Order Line Items`—if an Order is deleted, its line items should be deleted too).
* **Referential:** Deleting the Parent sets the Lookup on Child records to `Null` (Children remain). Ownership/sharing does not cascade (e.g., `Campaign` → `Lead`).
* **Referential, Restrict Delete:** **Blocks** deleting the Parent if any Child records exist (e.g., `Customer` → `Invoices`—you must never allow deleting a Customer who has Invoices).

---

### 7. What is the difference between a Virtual Table and an Elastic Table in Dataverse?
**Why it's asked:** Evaluates whether you know modern Dataverse storage architectures beyond standard custom tables.

**Strong Answer:**
* **Virtual Table:** Data **does not live in Dataverse**—it stays in an external source (Azure SQL, SharePoint, REST API) and is queried live via a Virtual Table data provider. Used to avoid data duplication and Dataverse DB storage costs.
* **Elastic Table:** Data **lives inside Dataverse**, backed by **Azure Cosmos DB** instead of Azure SQL. Built for massive high-throughput writes (millions of telemetry/IoT/log rows per day), flexible JSON schemas, and automatic TTL expiration.

---

### 8. Why would a Business Rule work in a Model-Driven App Form, yet fail to hide a field in a Canvas App—while an Entity-scoped error rule still blocks saving in the Canvas App?
**Why it's asked:** Tests deep understanding of Business Rule scopes (`Form` vs. `Entity`) and client vs. server execution.

**Strong Answer:**
* Business Rule **UI actions** (Show/Hide, Lock/Unlock, Set Focus) are translated into client-side scripts that **only** run inside **Model-Driven Forms**—Canvas Apps ignore them.
* However, when a Business Rule's **Scope** is set to **Entity**, Dataverse executes its **data validation** (`Show Error Message`) and **default/set value** logic **server-side** on the Dataverse platform itself—so it applies across Model-Driven Apps, Canvas Apps, Power Automate, and the Web API.

---

### 9. When would you recommend Dataverse over SharePoint Lists, and when is Azure SQL better than Dataverse?
**Why it's asked:** Top-level architecture question asked in almost every senior Power Platform interview (TCS, Deloitte, Accenture, Amazon).

**Strong Answer:**
* **SharePoint Lists:** Best for small (<5,000 rows), simple departmental apps when the client only has **M365 Seeded licenses** and simple list-level security. Fails at scale (5,000-item threshold, weak delegation, no true FKs or row-level security).
* **Dataverse:** Best for enterprise business apps needing **Model-Driven Apps**, **granular row/field security**, **complex relationships**, **clean Solution ALM**, and **offline mobile**.
* **Azure SQL:** Best when data is already part of an enterprise ERP/data warehouse, requires complex **SQL stored procedures / analytical joins**, or is heavily shared with non-Power Platform apps. *(Can also be surfaced in Dataverse via Virtual Tables.)*

---

### 10. How does Dataverse handle Currency columns under the hood?
**Why it's asked:** Subtle multi-currency detail tested in enterprise/finance projects.

**Strong Answer:**
* Whenever you create a **Currency** (`Money`) column (e.g., `ca_budget`), Dataverse automatically:
  1. Adds a `Currency` (`transactioncurrencyid`) lookup and an `Exchange Rate` column to the table.
  2. Creates a second read-only **`_base`** column (`ca_budget_base`) that converts the transaction amount into the **organization's base currency** using the current exchange rate—allowing accurate global aggregation in Rollup columns and Power BI reports.
