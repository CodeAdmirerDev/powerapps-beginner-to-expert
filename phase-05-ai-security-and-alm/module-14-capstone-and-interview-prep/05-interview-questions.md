# Module 14 — Top 10 Senior / Architect System Design Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** End-to-End System Design, High-Volume Scale, Migration, Multi-Region Architecture, Cost/Licensing Optimization, and Production Troubleshooting

---

### 1. Design an Enterprise Field-Service App for 3,000 Technicians (iOS/Android) who frequently work underground with NO internet, need to upload inspection photos, and sync Work Orders from SAP.
**Why it's asked:** Classic end-to-end Architect case study (Microsoft, Amazon, Accenture).

**Strong Answer:**
* **Data Layer:** **Microsoft Dataverse** (SAP Work Orders synced nightly/delta via Azure Data Factory using **Alternate Keys** + **Change Tracking**).
* **Offline Strategy:** **Dataverse Mobile Offline Profiles** (scoped to *"Work Orders assigned to Me for the next 7 days"*)—avoiding fragile `SaveData()`/`LoadData()` queues and providing automatic SQLite caching + conflict resolution.
* **Media:** Dataverse **Image/File** columns (cheaper File storage capacity, not DB capacity).
* **App UI:** Responsive **Canvas App** (or Model-Driven Mobile) with Modern Controls.
* **Licensing:** **Power Apps Per App** (if they only use this 1 app) or **Power Apps Premium**.

---

### 2. A client has 150,000 rows in a SharePoint List powering a Canvas App. Users are hitting 5,000-item threshold errors, broken searches, and data leaks. How do you migrate and re-architect it?
**Why it's asked:** Very common real-world rescue project at TCS, Infosys, and Deloitte!

**Strong Answer:**
1. **Migrate Data to Dataverse** (using Power Platform Dataflows or Azure Data Factory), splitting flat columns into normalized tables (`1:N` Lookups, Global Choices, User/Team Ownership for row-level security).
2. **Fix Licensing:** Assess **Per App** vs. **Pay-As-You-Go** vs. **Premium** TCO.
3. **Fix Canvas App:** Replace non-delegable formulas with delegable Dataverse `Filter`/`Search`/`With()`, remove `LookUp()` inside Galleries, and use `App.Formulas` + `Concurrent()`.

---

### 3. You need to ingest 2 million IoT sensor events/day into Power Platform and show alerts to supervisors in a Model-Driven App. How do you avoid blowing up Dataverse DB capacity costs?
**Why it's asked:** Tests modern Dataverse **Elastic Tables** & storage architecture.

**Strong Answer:**
* Never dump 2M raw telemetry rows/day into Standard Dataverse SQL tables!
* Store high-volume raw telemetry in **Dataverse Elastic Tables** (Azure Cosmos DB-backed, supports TTL auto-expiration) **or** keep raw logs in **Azure Data Lake / SQL** and surface anomalies via **Virtual Tables**—writing *only* actionable **Alert** records into Standard Dataverse tables.

---

### 4. An enterprise wants 12,000 employees to submit an Annual Compliance Form once a year (opening the app 1–2 times/year). Which licensing model saves the most money?
**Why it's asked:** TCO / Licensing optimization question.

**Strong Answer:**
* **Pay-As-You-Go (Azure Meter)**!
* Buying 12,000 annual `Per App` licenses ($5 × 12,000 × 12 = $720,000/yr) wastes 11 months of licenses. With **Pay-As-You-Go** (~$10/active user/month), you pay **only in the single month** each employee actually opens the app (~$120,000/yr—an 83% cost reduction!). *(Or M365 Seeded + SharePoint if <5k rows/simple security suffices, though 12k employees usually needs Dataverse security.)*

---

### 5. Walk through how you would debug a Production Model-Driven App + Power Automate incident where "Approved" requests randomly revert to "Pending" 10 seconds after saving.
**Why it's asked:** Senior root-cause analysis (RCA) question!

**Strong Answer:**
1. Enable/check **Dataverse Audit History** on the record to see *who* (which User or Service Principal) and *what* changed `Approval Status` back to `Pending`.
2. Check **System Jobs / Plugin Trace Logs** (`ITracingService`) for a synchronous/asynchronous **C# Plug-in** missing a `context.Depth > 1` or `FilteringAttributes` guard.
3. Check **Power Automate Run History** for a flow missing **Select columns** / **Filter rows** / **Trigger conditions** that is firing on `Modified` and overwriting stale fields.
4. Check **Solution Layers** on the Form/Flow for an **Active Unmanaged Layer** left in Production.

---

### 6. How do you decide where business logic should live: **Power Fx (Canvas)** vs. **Business Rule** vs. **Power Automate** vs. **C# Plug-in**?
**Why it's asked:** The ultimate Power Platform Architect decision matrix!

**Strong Answer:**
* **Power Fx (Canvas):** UI-only interactions, screen navigation, local responsiveness. *(Never trust UI-only validation for security!)*
* **Dataverse Business Rule (Entity Scope):** Simple no-code synchronous field validation & default values across all entry points.
* **C# `.NET` Plug-in (or Low-Code Plug-in):** Complex **synchronous, transactional** server-side logic (`Stage 20` Pre-Op mutations, atomic rollbacks across tables).
* **Power Automate Flow:** **Asynchronous** orchestration, human approvals, emails/Teams, PDFs, and external 1,000+ connector integrations.

---

### 7. A global company (US, EU, India) needs one HR Power App, but EU employee data MUST physically stay in Europe (GDPR). How do you architect Environments?
**Why it's asked:** Multi-region compliance & data residency question (MAANG / global MNCs).

**Strong Answer:**
* Environment **Region** is permanent at creation and dictates where Dataverse data lives.
* Provision **separate Regional Environments** (`Prod-EU` in Europe, `Prod-US` in US, `Prod-IN` in India) within the same Tenant, and deploy the **same Managed Solution** to all 3 regions via GitHub Actions / Azure DevOps CI/CD!

---

### 8. How do you allow 50 developers to collaborate on the same Power Platform Solution without overwriting each other's changes?
**Why it's asked:** Large-team ALM & Git engineering question.

**Strong Answer:**
1. Use **Solution Segmentation** (add only modified subcomponents, never "All objects").
2. Give developers isolated **Managed Developer Environments** (or feature-branched Dev Sandboxes) for major features.
3. Unpack Solutions into **Git** using `pac solution unpack`, enforce **Pull Request reviews** on XML/Power Fx diffs, and use **GitHub Actions** to pack & deploy **Managed Solutions** to Integration/Test/Prod.

---

### 9. Your company has an existing `.NET 8` Microservices backend on Azure AKS behind an internal VNet. How should Power Apps securely consume it?
**Why it's asked:** Cloud-native enterprise integration question.

**Strong Answer:**
* Put **Azure API Management (APIM)** in front of AKS (or enable **Power Platform VNet Integration** in Managed Environments).
* Export the OpenAPI spec from APIM into a **Custom Connector** secured with **Microsoft Entra ID (OAuth 2.0)** delegated user tokens, bind the Host URL to an **Environment Variable**, and enforce **DLP Connector Endpoint Filtering** (`https://api.internal.contoso.com/*`).

---

### 10. What are the top 3 mistakes you see 10-year traditional developers make when switching to Power Platform—and how do you avoid them?
**Why it's asked:** Culture & mindset fit check for senior hires!

**Strong Answer:**
1. **Treating Power Apps like raw HTML/SQL:** Overusing `ForAll()` loops, ignoring **Delegation**, or building 30-screen Canvas CRUD apps when a **Model-Driven App + Custom Page** takes 1/5th the time.
2. **Ignoring Licensing & Connectors early:** Adding a single Premium/Custom Connector into an M365-licensed Canvas App without checking budget impact.
3. **Editing directly in Production:** Creating **Active Unmanaged Layers** instead of using **Managed Solutions + `pac` CLI + Git CI/CD**.
