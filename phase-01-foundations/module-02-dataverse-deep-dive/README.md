# Module 02 — Microsoft Dataverse Deep Dive

> **Goal:** Master Microsoft Dataverse from the ground up—understanding how it differs from a traditional SQL database, how to design Tables, Keys, Columns, Relationships, and Cascading Rules, when to use Business Rules vs. Formula/Calculated/Rollup columns, and when to choose Dataverse vs. SharePoint Lists vs. Azure SQL.

---

## Why Dataverse Is NOT "Just a Database"

If you have 10 years of software engineering experience, it helps to think of Dataverse this way:

```text
Traditional App = You build: SQL DB + REST API + Auth/RBAC + Audit Logs + Validation + Search + Blob Storage
Microsoft Dataverse = All of those built into ONE managed platform!
```

When you create a Table in Dataverse, you automatically get:
1. **Relational Storage** (Azure SQL under the hood) + **Elastic NoSQL Storage** (Azure Cosmos DB for Elastic tables) + **Blob Storage** (for File/Image columns).
2. **Auto-generated OData v4 REST API** (every table and column is instantly queryable via Web API).
3. **Enterprise Security** (Role-based, Row-level, Business Unit, and Field-level security).
4. **Built-in Audit Logging, Change Tracking, and Dataverse Search**.
5. **Metadata-driven UI** (Forms and Views for Model-Driven Apps).

---

## Module 02 Chapters

Read these guides in order:

1. **[01 — Tables, Ownership & Keys](./01-tables-and-keys.md)**
   * Standard, Custom, Virtual, and Elastic tables
   * **User/Team vs. Organization** ownership (and why it's permanent!)
   * Primary Name vs. Primary Key (GUID) vs. **Alternate Keys**
   * Table properties (Auditing, Change Tracking, Activity tables)
2. **[02 — Columns, Data Types & Smart Columns](./02-columns-and-data-types.md)**
   * Text, AutoNumber, Numbers, **Currency** (base vs. transaction), **Date & Time** behaviors
   * **Choices** (Global vs. Local), File & Image columns
   * **Formula (Power Fx)** vs. **Calculated** vs. **Rollup** columns
3. **[03 — Relationships & Cascading Behavior](./03-relationships-and-cascading.md)**
   * `1:N` / `N:1` (Lookups) and `N:N` (**Native vs. Manual Intersect Table**)
   * **Cascading Rules:** Parental, Referential, Restrict Delete, Custom
   * Polymorphic Lookups (`Customer`, `Owner`, `Regarding`)
4. **[04 — Business Rules, Dataverse vs. SharePoint vs. SQL & Hands-On Lab](./04-business-rules-and-comparison.md)**
   * Business Rules (scopes, capabilities, and hard limitations)
   * Architecture Comparison: **Dataverse vs. SharePoint Lists vs. Azure SQL**
   * **Hands-On Lab:** Build a complete relational schema in `make.powerapps.com`
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world senior & architect interview questions asked at Microsoft, Amazon, Google, TCS, Infosys, Accenture, and Wipro.
