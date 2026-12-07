# Module 01 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Power Platform Architecture, Environments, App Types, Connectors, and Licensing

---

### 1. Why should an organization never build production apps in the `Default` environment? What is your recommended environment strategy?
**Why it's asked:** Tests enterprise governance and real-world project hygiene (asked heavily at TCS, Infosys, Accenture, and Microsoft).

**Strong Answer:**
* Every licensed user in the Microsoft Entra ID tenant automatically gets **Environment Maker** permissions in the `Default` environment. You cannot restrict who creates apps or flows there, and it cannot be deleted or backed up/restored independently like a Sandbox.
* **Recommended Strategy:**
  1. Rename/restrict `Default` to personal productivity only (with a strict DLP policy).
  2. Provision dedicated **Dev** (Sandbox), **Test/UAT** (Sandbox), and **Prod** (Production) environments—ideally as **Managed Environments** with Power Platform Pipelines or GitHub Actions ALM.
  3. Give individual developers **Managed Developer Environments** for isolated prototyping.

---

### 2. If you have a complex back-office system with 15 related tables, strict row-level security, and a multi-stage approval bar, would you choose a Canvas App or a Model-Driven App? Why?
**Why it's asked:** Evaluates architectural judgment and cost/time-to-market awareness.

**Strong Answer:**
* Choose a **Model-Driven App (MDA)** on **Microsoft Dataverse**.
* **Why:** MDAs are *data-first*—views, forms, sorting, filtering, Excel export, responsive layout, Business Process Flows (the stage chevron bar), and Dataverse role/row-level security are generated automatically from the data model. Building 15 interconnected CRUD screens in a Canvas App would take weeks of manual UI/delegation/validation work.
* **Modern 2026 Twist:** If 1 or 2 screens need a highly customized wizard or visual UX, embed a **Custom Page** (converged Canvas page) inside the Model-Driven App.

---

### 3. A Canvas App uses SharePoint Lists on 8 screens, and on Screen 9 it calls an internal REST API via a Custom Connector. What happens to the licensing cost?
**Why it's asked:** Classic licensing trap question at consulting firms (Infosys, Deloitte, Accenture) to see if you protect clients from unexpected bills.

**Strong Answer:**
* **Every user** who opens the app will require a **Power Apps Premium** (or **Per App** / **Pay-As-You-Go**) license—not just the users who visit Screen 9.
* **Why:** Custom Connectors (and HTTP, SQL Server, Dataverse) are **Premium** connectors. Including even *one* Premium connector in an app upgrades the entire app's licensing requirement.

---

### 4. What is the difference between Power Apps Per User (Premium), Per App, and Pay-As-You-Go licensing? When would you recommend each?
**Why it's asked:** Architects and senior devs are expected to estimate TCO (Total Cost of Ownership).

**Strong Answer:**
* **Power Apps Premium (~$20/user/month):** Best when a user runs **4+ premium apps** regularly (unlimited apps + Dataverse).
* **Power Apps Per App (~$5/user/app/month):** Best when a user only needs **1–2 specific premium apps** (cheaper than Premium).
* **Pay-As-You-Go (~$10/active user/app/month via Azure):** Best for **infrequent/seasonal apps** (e.g., an annual performance review or quarterly audit app) where many employees have access, but only a small percentage open the app in any given month.

---

### 5. How many Dataverse databases can a single Power Platform Environment have, and how does Environment Region affect architecture?
**Why it's asked:** Checks foundational platform limits.

**Strong Answer:**
* An environment can have **zero or one** Dataverse database (never multiple).
* The **Region** is chosen when creating the environment and **cannot be changed later**. It determines data residency (GDPR/compliance) and network latency between the app, Dataverse, and external data sources (e.g., keep your Azure SQL / API in the same Azure region as your Power Platform environment).

---

### 6. How can a cloud-hosted Power App securely read and write to an on-premises SQL Server without exposing SQL Server to the public internet?
**Why it's asked:** Standard enterprise integration question (MAANG / banking / healthcare clients at TCS/Wipro).

**Strong Answer:**
* Install the **On-Premises Data Gateway** on a Windows machine inside the corporate network (ideally in a high-availability cluster for production).
* The gateway establishes an **outbound** encrypted connection to **Azure Service Bus**—no inbound firewall ports need to be opened.
* Note that using SQL Server via the On-Premises Data Gateway requires **Premium** Power Apps licensing.

---

### 7. What are Managed Environments in Power Platform, and what governance problems do they solve?
**Why it's asked:** Tests whether you know modern (2024–2026) Power Platform governance vs. legacy setups.

**Strong Answer:**
* **Managed Environments** add built-in enterprise governance on top of standard environments:
  1. **Sharing limits** (e.g., block sharing Canvas Apps with "Everyone" or limit to specific security groups).
  2. **Built-in Power Platform Pipelines** for low-friction Dev → Test → Prod ALM.
  3. **Solution Checker enforcement** (block or warn on deployment if solutions fail static analysis).
  4. **Weekly admin digests** and maker welcome content.
* *Trade-off:* All users running apps in a Managed Environment require a standalone Power Apps/Automate Premium (or Pay-As-You-Go) license—M365 seeded-only users cannot run apps in a Managed Environment.

---

### 8. When would you choose Power Pages over a Canvas App?
**Why it's asked:** Clarifies internal vs. external user boundaries.

**Strong Answer:**
* Choose **Power Pages** when the users are **external** (customers, vendors, citizens, job applicants) who do not have Microsoft 365 accounts in your Entra ID tenant, or when you need public/anonymous web pages with external authentication (Google, LinkedIn, Entra External ID).
* Canvas Apps and Model-Driven Apps are for **internal** (or invited B2B guest) users licensed within your tenant.

---

### 9. What are the 3 types of Dataverse Storage Capacity, and how do you prevent blowing through Database capacity?
**Why it's asked:** Real-world cost optimization question for senior developers.

**Strong Answer:**
* The 3 buckets are **Database** (table rows & indexes—most expensive), **File** (attachments, File/Image columns), and **Log** (audit logs).
* **Optimization:** Never store large documents, PDFs, or videos in text/DB columns or heavy Notes attachments. Use Dataverse **File** columns (which consume cheaper File capacity), **SharePoint** document libraries integrated with Dataverse, or **Azure Blob Storage** (via Virtual Tables or links). Also configure retention/archival policies for Audit Logs and consider **Elastic Tables** for high-volume telemetry.

---

### 10. Explain the difference between Sandbox, Production, and Trial environments. Can you convert one to another?
**Why it's asked:** Tests operational lifecycle knowledge.

**Strong Answer:**
* **Sandbox:** Non-production environment for Dev/Test/UAT. Supports **Reset** (wipe data/config) and **Copy** (clone Prod schema/data into Test).
* **Production:** Live environment with automatic backups; cannot be reset directly while marked Production.
* **Trial:** 30-day free environment for POCs/learning.
* **Conversion:** Yes—you can convert a **Trial** to **Sandbox** or **Production** (if you have available Dataverse capacity), and you can switch a **Sandbox** to **Production** (and vice versa) in the Power Platform Admin Center.
