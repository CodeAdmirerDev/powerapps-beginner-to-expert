# 01 — Tables, Ownership & Keys

> **Analogy:** A **Table** in Dataverse is like a SQL table (or an Excel sheet with strict column types), except it also carries security rules, an automatic REST API, and UI metadata.

---

## 1. The 4 Types of Dataverse Tables

| Table Type | Backing Storage | When to Use It |
| :--- | :--- | :--- |
| **Standard Tables** | Azure SQL (managed) | Pre-built by Microsoft (`Account`, `Contact`, `User`, `Task`, `Email`). **Always check if a Standard table already exists** before creating a Custom one—it saves work and integrates with Microsoft 365/Dynamics. |
| **Custom Tables** | Azure SQL (managed) | Tables you create for your specific business domain (e.g., `Leave Request`, `Asset`, `Expense Report`). Prefixed with your **Publisher prefix** (e.g., `ca_leaverequest`). |
| **Virtual Tables** | External (Azure SQL, SharePoint, SAP, REST API) | Data **stays in the external system** and is NOT copied into Dataverse, yet appears inside Power Apps as a normal Dataverse table. Great for reading legacy SQL tables without paying for Dataverse DB storage. *(Limitations: no offline sync, no Dataverse auditing/rollup on virtual data).* |
| **Elastic Tables** | Azure Cosmos DB | Designed for **massive scale** (millions of rows/day, IoT telemetry, logs, high-throughput writes). Supports JSON documents and automatic TTL (time-to-live) expiration, but has limitations on relationships and some Power Apps features. |

### Special Table Subtype: Activity Tables
* Normal tables store nouns (*Employee*, *Project*, *Invoice*).
* **Activity tables** represent time-bound actions with a **Start/End time**, **Subject**, and **Regarding** lookup (e.g., *Email*, *Phone Call*, *Task*, *Appointment*).
* All Activity tables roll up into a unified **Activity** timeline on records like *Account* or *Case*.

---

## 2. Table Ownership: User/Team vs. Organization

When you create a new Custom Table, Dataverse forces you to choose **Ownership**.

> ⚠️ **CRITICAL RULE:** You **CANNOT** change a table's ownership type after the table is created! You would have to delete and recreate the table.

| Ownership Type | What It Means | Real-World Examples |
| :--- | :--- | :--- |
| **User or Team** | Every row has an `Owner` column (pointing to a specific **User** or **Team**). You can apply **row-level security** (e.g., *"Employees can only see their own Leave Requests; Managers can see their team's"*). | `Leave Request`, `Expense Report`, `Sales Lead`, `Support Ticket` |
| **Organization** | Rows belong to the **entire organization**—no `Owner` column. Users either have access to **all** rows (Read/Write) or **none**. | `Country`, `Department`, `Currency`, `Office Location`, `Holiday Calendar` |

**Beginner Rule of Thumb:** If in doubt, choose **User or Team**. It gives you full security flexibility later; **Organization** is only for global reference/lookup tables.

---

## 3. Keys in Dataverse: Primary Key vs. Primary Name vs. Alternate Key

This trips up almost every developer coming from SQL Server or PostgreSQL:

### A. Primary Key (System GUID)
* Automatically created by Dataverse as `<tablelogicalname>id` (e.g., `ca_leaverequestid`).
* Data type: **GUID** (Uniqueidentifier, e.g., `3f2504e0-4f89-11d3-9a0c-0305e82c3301`).
* **You do not type this in**—Dataverse generates it automatically when a row is created.

### B. Primary Name Column (Display Text)
* Every table **must** have one text column designated as the **Primary Name** (default: `Name`, e.g., `ca_name`).
* **Why it exists:** Whenever another table creates a **Lookup** to this table, Dataverse displays the **Primary Name** text in the dropdown/form instead of the ugly GUID!
* *Tip:* You can configure the Primary Name column to be **AutoNumber** (e.g., `REQ-0001`, `REQ-0002`) so users don't have to manually type a name for every ticket or request.

### C. Alternate Keys (External / Business Keys)
* Suppose you sync Employee data nightly from an external HR system (SAP/Workday) where each employee has an `EmployeeID` (`EMP-1042`).
* Dataverse's Primary Key is a random GUID, so SAP doesn't know the GUID.
* Solution: Define an **Alternate Key** on the `EmployeeID` column (or a composite key like `CountryCode + EmployeeID`).
* **Benefits:**
  1. Enforces **uniqueness** at the database level (creates a unique index).
  2. Enables fast **Upsert** (`PATCH` via Web API or Power Automate) using `EmployeeID` without doing a `GET` lookup for the GUID first!

---

## 4. Essential Table Properties (Checkboxes When Creating a Table)

When you create a table in `make.powerapps.com`, expand **Advanced options** to see key switches:

* **Audit changes to its data:** Tracks who changed what column, old value, new value, and timestamp (stored in **Log** capacity). Must also be enabled at the Environment level.
* **Track changes (Change Tracking):** Required if you integrate with Azure Data Factory / Synapse Link / external sync tools to pull *only* incremental deltas (`created/updated/deleted` rows) instead of full table scans.
* **Enable attachments (including notes and files):** Adds a `Notes` (`annotation`) relationship so users can attach files and comments to records. *(Note: Cannot be turned off easily once enabled).*
* **Enable quick create forms:** Allows users to click `+` in the top bar of a Model-Driven App to rapidly add a record in a slide-out pane.
* **Duplicate detection:** Warns users when creating a record that matches existing rows (e.g., same Email).

---

## Key Takeaways
1. Always check **Standard Tables** before creating Custom ones.
2. **User or Team** ownership is required for row-level security and **cannot be changed** after creation.
3. **Primary Key** = GUID; **Primary Name** = human-readable label shown in Lookups; **Alternate Key** = unique business key for external integrations & upserts.
