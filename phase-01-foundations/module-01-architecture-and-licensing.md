# Module 01 — Power Platform Architecture & Licensing

> **Goal:** Understand how Microsoft Power Platform is structured under the hood, how Tenants and Environments work, when to choose Canvas vs. Model-Driven vs. Power Pages, how Connectors work, and how Licensing impacts every architectural decision you make.

---

## 1. The Big Picture: What Is Microsoft Power Platform?

Think of **Microsoft Power Platform** as a unified low-code/pro-code toolbox built on top of Microsoft Azure and Microsoft 365. Instead of writing an entire web frontend, backend API, authentication layer, and database schema from scratch for every business app, Power Platform gives you pre-built building blocks.

It consists of **5 main products** powered by **3 shared foundations**:

| Layer | Component | What It Does (Plain English) |
| :--- | :--- | :--- |
| **Apps & Websites** | **Power Apps** | Build custom internal business apps (Canvas & Model-Driven). |
| **Apps & Websites** | **Power Pages** | Build secure, external-facing websites for customers, partners, or the public. |
| **Automation** | **Power Automate** | Automate workflows, approvals, notifications, and background jobs (like Zapier/Logic Apps). |
| **Analytics** | **Power BI** | Build interactive dashboards, reports, and data models. |
| **AI Agents** | **Copilot Studio** | Build custom conversational AI chatbots and autonomous agents. |
| **Foundation** | **Microsoft Dataverse** | The built-in, enterprise-grade cloud database & business logic engine. |
| **Foundation** | **Connectors** | 1,000+ pre-built API bridges to talk to SharePoint, SQL, SAP, Salesforce, REST APIs, etc. |
| **Foundation** | **AI Builder** | Pre-built and custom AI models (OCR, document extraction, GPT prompts). |

---

## 2. Tenants & Environments (The Architecture Hierarchy)

If you come from traditional software development, you're used to **Dev**, **Test/QA**, and **Prod** servers or cloud resource groups. In Power Platform, that isolation is handled by **Tenants** and **Environments**.

```text
Microsoft Entra ID Tenant (e.g., contoso.onmicrosoft.com)
│
├── Environment: Default (Personal productivity — DO NOT build prod apps here)
├── Environment: Dev (Sandbox + Dataverse)
├── Environment: Test / UAT (Sandbox + Dataverse)
└── Environment: Production (Live users + Dataverse)
```

### What Is a Tenant?
* A **Tenant** is your organization’s top-level Microsoft cloud account (managed by **Microsoft Entra ID**, formerly Azure AD).
* Every user, security group, and license lives inside the Tenant (e.g., `alice@contoso.com` or your trial `admin@m365t95634626.onmicrosoft.com`).
* A Tenant usually maps to **one company**, and it contains **many Environments**.

### What Is an Environment?
An **Environment** is an isolated container inside your Tenant where you store, manage, and run your apps, flows, and data.
* **Key rule:** Each environment can have **zero or one** Microsoft Dataverse database.
* Environments are also tied to a **geographic region** (e.g., United States, Europe, India, UK) for data residency and latency.
* Users only see the apps and data inside the environment they have access to.

### Types of Environments

| Environment Type | Purpose | Has Dataverse? | Notes |
| :--- | :--- | :--- | :--- |
| **Default** | Automatically created for every tenant. Every licensed user has Maker access here. | Optional | **Best Practice:** Use only for personal productivity/quick tests. Never put mission-critical apps here because everyone has access to create things in it. |
| **Production** | Hosts live business apps used by real end users. | Yes (recommended) | Cannot be easily reset; backed up automatically by Microsoft. |
| **Sandbox** | Used for Development (`Dev`), Testing (`QA`/`UAT`), and Staging. | Yes | Can be **reset**, **copied** from Production, or **switched** to Production when ready. |
| **Trial (Subscription-based)** | Free 30-day environment for learning or POCs. | Yes | Expires after 30 days unless converted to Production/Sandbox. |
| **Developer** | Isolated personal environment for an individual developer to build and test. | Yes | Great for solo learning and pro-dev testing. *(Note: As of late 2026, Microsoft transitioned developer environments to **Managed Developer Environments** governed by tenant admins.)* |

### What Are "Managed Environments"?
In modern Power Platform (2026), admins can toggle an environment into a **Managed Environment**. This unlocks enterprise governance features:
* **Sharing limits:** Prevent makers from accidentally sharing an app with "Everyone" in the company.
* **Weekly usage digests:** Automated email reports to admins about unused or heavily used apps.
* **Power Platform Pipelines:** Built-in, point-and-click deployment from `Dev` → `Test` → `Prod` without needing complex external CI/CD setup.
* **Solution Checker enforcement:** Automatically blocks deploying buggy or insecure solutions to Production.

---

## 3. The 3 Types of Power Apps (When to Use Which?)

Beginners often ask: *"Should I build a Canvas App or a Model-Driven App?"* Here is the clearest way to think about it:

### A. Canvas Apps ("UI-First")
* **Mental Model:** Like PowerPoint meets Excel. You start with a blank screen (canvas), drag-and-drop buttons, galleries, forms, and input controls, and wire them together using **Power Fx** formulas.
* **Data Sources:** Can connect to **anything**—SharePoint Lists, Excel, SQL Server, Dataverse, REST APIs, or multiple sources in the same app.
* **Strengths:**
  * Complete control over layout, branding, colors, and animations.
  * Great for mobile/tablet apps, kiosks, and task-focused screens (e.g., "Submit an Expense", "Inspect Equipment").
  * Modern Canvas Apps use **Fluent UI v9 Modern Controls** and **Auto-layout Containers** for responsive design.
* **Trade-offs:** You have to build the navigation, responsiveness, and form validation yourself.

### B. Model-Driven Apps ("Data-First")
* **Mental Model:** You don't design screens from scratch. Instead, you design your **data model in Dataverse** (Tables, Columns, Relationships, Forms, Views, and Business Process Flows), and Power Apps **automatically generates** a clean, responsive enterprise web/mobile UI for you.
* **Data Sources:** **Requires Microsoft Dataverse.** (Cannot be built directly on SharePoint Lists.)
* **Strengths:**
  * Extremely fast to build complex back-office apps with dozens of related tables.
  * Built-in sorting, filtering, Excel export, role-based security, and responsive layout out of the box.
  * Supports **Business Process Flows** (the step-by-step chevron bar at the top of a record, e.g., `New → Review → Approved → Closed`).
* **Trade-offs:** Less pixel-level visual customization—all Model-Driven Apps share a consistent Microsoft Dynamics-style layout.

### C. Power Pages ("External Websites")
* **Mental Model:** A secure website builder for **external users** (customers, vendors, job applicants, citizens) who do *not* have a Microsoft 365 account in your company.
* **Data Sources:** Built on **Microsoft Dataverse** (external users submit forms on the website, and data lands directly in your Dataverse tables).
* **Authentication:** Supports external logins (Google, LinkedIn, Microsoft Account, Azure AD B2C / Entra External ID) or anonymous public pages.

### D. Bonus: Converged Apps (Custom Pages)
You no longer have to pick *only* Canvas or *only* Model-Driven!
* Inside a **Model-Driven App**, you can add a **Custom Page**—which is essentially a Canvas App screen embedded directly inside the Model-Driven navigation, side pane, or dialog.
* **Why this matters:** You get 90% of your app generated automatically by Model-Driven + Dataverse, and use Custom Pages for the 10% that needs a custom wizard or rich visual UI.

### Quick Decision Matrix

| Criteria | Choose **Canvas App** | Choose **Model-Driven App** | Choose **Power Pages** |
| :--- | :--- | :--- | :--- |
| **Audience** | Internal employees | Internal employees | External users (customers/public) |
| **Primary Data Source** | Any (SharePoint, SQL, Dataverse, APIs) | **Dataverse only** | **Dataverse only** |
| **UI Control** | 100% custom pixel-perfect | Standardized, auto-generated | Web templates + HTML/CSS/Liquid |
| **Best Use Case** | Mobile field apps, simple forms, custom UX | Complex CRM, HR, ticketing, case management | Customer portals, vendor onboarding |
| **Development Speed (Complex Data)** | Slower (you build every screen) | Very fast (UI generated from schema) | Moderate |

---

## 4. Connectors: How Power Apps Talks to the World

A **Connector** is a proxy/wrapper around an API that lets Power Apps and Power Automate talk to external services without you writing raw HTTP/OAuth boilerplate every time.

Every connector provides:
* **Actions** (e.g., *Create a file in SharePoint*, *Send an email in Outlook*, *Run a SQL query*)
* **Triggers** (used in Power Automate, e.g., *When a new row is added in Dataverse*)

### Connector Tiers

1. **Standard Connectors** *(Included with most Microsoft 365 licenses)*
   * Examples: **SharePoint**, **Outlook / Office 365**, **Microsoft Teams**, **OneDrive**, **Planner**, **Excel Online**.
   * *Note:* Great for getting started at zero extra license cost, but SharePoint has scaling/security/relationship limits compared to Dataverse.

2. **Premium Connectors** *(Require a paid Power Apps / Power Automate license)*
   * Examples: **Microsoft Dataverse**, **SQL Server**, **Azure SQL**, **Salesforce**, **Oracle**, **SAP**, **HTTP (raw REST calls)**, **Custom Connectors**.
   * *Important:* Even if a Canvas App uses 90% SharePoint and adds **just one** Premium connector (like SQL or HTTP), **every user who opens that app needs a Premium license**.

3. **Custom Connectors** *(Premium)*
   * If you have your own internal **ASP.NET Core Web API**, **Node/Express API**, or **Azure Function**, you can import its **OpenAPI (Swagger)** specification into Power Platform as a Custom Connector—making your API appear just like a native Microsoft connector with IntelliSense in Power Fx!

4. **On-Premises Data Gateway**
   * Need a cloud Power App to read from a SQL Server or File Share sitting inside a private corporate network?
   * You install a lightweight Windows service called the **On-Premises Data Gateway** on an internal server. It creates an outbound encrypted tunnel to Azure Service Bus—no inbound firewall ports needed.

---

## 5. Licensing Basics (Why Developers Must Care)

In traditional web development, you don't think about per-user software licenses for a button click. In Power Platform, **architecture and licensing are inseparable**: choosing Dataverse or SQL Server instead of SharePoint directly changes the monthly cost per user.

### The 4 Main Licensing Models

| License Type | Typical Use Case | Cost Model (Approx.) | What It Unlocks |
| :--- | :--- | :--- | :--- |
| **Microsoft 365 Seeded** | Basic internal apps | Included with M365 E3/E5/Business | Canvas Apps + **Standard** connectors only (SharePoint, Teams, Outlook). **No Dataverse, No Model-Driven, No Premium connectors.** |
| **Power Apps Per App** | Users only need 1–2 specific apps | ~$5 / user / app / month | Access to **1** Canvas or Model-Driven app (or 1 portal) + **Dataverse** + **Premium connectors**. |
| **Power Apps Premium** *(formerly Per User)* | Power users / companies with many apps | ~$20 / user / month | **Unlimited** Canvas & Model-Driven apps + **Dataverse** + **Premium connectors**. |
| **Pay-As-You-Go (Azure)** | Occasional users (e.g., annual leave/review app) | ~$10 / active user / app / month | Billed to an **Azure Subscription** *only* in months a user actually opens the app. Zero cost if they don't open it that month. |

### Dataverse Storage Capacity
When you buy Power Apps Premium or Per App licenses, your tenant gets pooled **Dataverse Capacity** across 3 buckets:
1. **Database Capacity:** Stores table rows and indexes (most expensive—keep text/relational data here).
2. **File Capacity:** Stores file attachments, images, and notes (cheaper than DB).
3. **Log Capacity:** Stores audit history logs.

> **Architectural Rule of Thumb:** Never store large videos or thousands of high-res PDFs directly in Dataverse Database columns; use Dataverse **File** columns, **SharePoint**, or **Azure Blob Storage** to keep DB capacity lean.

---

## 6. Key Portals You Will Use Every Day

Bookmark these 3 URLs—they are your daily workspace:

1. **Power Apps Maker Portal:** [https://make.powerapps.com](https://make.powerapps.com)
   * Where you create Tables (Dataverse), Canvas Apps, Model-Driven Apps, Solutions, and Connections.
2. **Power Automate Portal:** [https://make.powerautomate.com](https://make.powerautomate.com)
   * Where you build Cloud Flows, Approvals, and Scheduled Automations.
3. **Power Platform Admin Center (PPAC):** [https://admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com)
   * Where you create/manage Environments, check Dataverse storage capacity, configure DLP policies, and monitor analytics.

*(Later in Phase 4, we will also use the **Power Platform CLI (`pac`)** from VS Code / terminal for pro-dev workflows.)*

---

## 7. Hands-On Lab (15–20 Minutes)

Do this right now in your Power Apps Trial / Sandbox environment:

1. **Explore the Maker Portal:**
   * Open [make.powerapps.com](https://make.powerapps.com) and sign in with your work/trial account.
   * Look at the **top-right corner** — click the **Environment** picker and note which environment is currently selected (probably `Contoso (default)` or your trial environment).
2. **Check Your Environments in the Admin Center:**
   * Open [admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com).
   * In the left menu, click **Manage → Environments**.
   * Inspect the list of environments: note each one's **Type** (`Default`, `Trial`, `Sandbox`, `Production`) and **Region**.
   * *(Optional)* If you don't have a non-default environment with Dataverse yet, click **+ New**, name it `Dev - Learning`, choose **Trial (subscription-based)**, toggle **Add a Dataverse data store** to **Yes**, and click **Save**.
3. **Verify Dataverse Is Ready:**
   * Go back to [make.powerapps.com](https://make.powerapps.com), select your `Dev - Learning` (or Trial) environment in the top-right.
   * Click **Tables** in the left sidebar. You should see standard Dataverse tables like **Account**, **Contact**, and **User**.
   * Click **Connectors** (under *More* in the left sidebar) and browse the difference between **Standard** (e.g., SharePoint) and **Premium** (e.g., SQL Server, Dataverse) badges.

---

## 8. Common Beginner Mistakes to Avoid

* ❌ **Building everything in the `Default` environment:** Always create a dedicated `Dev` / `Sandbox` / `Trial` environment for your projects.
* ❌ **Assuming SharePoint is "just as good" as Dataverse:** SharePoint is great for simple, small lists with Standard licenses, but it lacks true relational integrity, row-level security, and high-scale delegation.
* ❌ **Forgetting about Premium licensing until launch day:** Mixing a single SQL/HTTP connector into a Canvas App flips the *entire app* to Premium licensing for all users.
* ❌ **Building a 30-screen Canvas App for a back-office CRUD system:** If the data model is complex and lives in Dataverse, a **Model-Driven App** (with optional Custom Pages) will save you weeks of UI work.

---

## 9. Self-Check Quiz

Test yourself before moving to **Module 02 (Microsoft Dataverse Deep Dive)**:

1. **You are building a mobile inspection app for 500 field workers. It needs custom branding, camera capture, and reads/writes to a SharePoint List. Which app type and license tier fit best?**
2. **You are building an internal HR Case Management system with 12 related tables, strict row-level security, and a 5-stage approval process bar. Which app type fits best?**
3. **True or False:** A single Environment in Power Platform can contain multiple separate Dataverse databases.
4. **Why should you avoid building production apps in the `Default` environment?**
5. **A Canvas App uses SharePoint for 9 screens, and on Screen 10 it calls an Azure Function via a Custom Connector. What license do users need to open the app?**

<details>
<summary><strong>Click to reveal answers</strong></summary>

1. **Canvas App** with **Microsoft 365 Seeded** licensing (since SharePoint is a Standard connector and you need custom mobile UI/camera control).
2. **Model-Driven App** on **Dataverse** (data-first, complex relationships, Business Process Flows, and built-in role/row security—plus **Power Apps Premium** or **Per App** licensing).
3. **False.** One Environment can have **at most one** Dataverse database (0 or 1).
4. Because every user in the tenant has Maker access in the `Default` environment, it lacks clean isolation/ALM lifecycle controls, and Microsoft reserves it for personal productivity.
5. **Premium licensing** (Per App, Power Apps Premium, or Pay-As-You-Go) for **every user** who opens the app—because Custom Connectors are Premium, and any Premium connector in an app upgrades the whole app's requirement.

</details>

---

## 10. Next Step: Interview Prep & Module 02

* **[Module 01 — Top 10 Interview Questions (MAANG & Top MNCs)](./module-01-interview-questions.md)**
* **[Module 02 — Microsoft Dataverse Deep Dive](./module-02-dataverse-deep-dive/README.md)**
