# Level 3: Difficult / Expert Scenarios (Pro-Dev & Enterprise Architect)

> **Who this is for:** Senior & 10-year experienced developers tackling **TypeScript/React PCF**, **C# `.NET` Dataverse Plug-ins**, **High-Scale Integrations**, **Offline Mobile**, **Entra ID OAuth 2.0**, and **GitHub Actions CI/CD**.

---

### Scenario 3.1 — Virtual React PCF Control for an SLA Countdown Badge (Frontend Pro-Dev)
**Problem:** A Model-Driven Form needs a live, color-coded **SLA Countdown Progress Bar** (`Green > 4h`, `Amber < 4h`, `Red = Overdue`) bound to a `Due Date` DateTime column—and it must be lightweight and Fluent-themed.
* **Requirements:**
  * Must use **Virtual Control (`--framework react`)** so it shares the host platform's React runtime.
  * Must handle read-only (`isControlDisabled`) and container resize gracefully.
* **Tips to Solve:**
  1. Scaffold with `pac pcf init -ns Contoso -n SlaCountdown -t field -fw react --run-npm-install`.
  2. Bind `of-type="DateAndTime.DateAndTime"` in `ControlManifest.Input.xml` and set `control-type="virtual"`.
  3. In `updateView(context)`, compute remaining minutes from `context.parameters.dueDate.raw` and return `React.createElement(SlaBar, { ... })`.
  4. Use `destroy()` to clear any `setInterval` timer so you don't leak memory when navigating between records!
  5. Test live with `npm start watch`, then package via `pac solution init` + `pac solution add-reference`.
* **Definition of Done:** Renders cleanly in the PCF Test Harness and inside a Dataverse Model-Driven Form with zero console errors.

---

### Scenario 3.2 — Stateless Stage 20 C# Plug-in with `PreImage` & Loop Guard (Backend .NET Pro-Dev)
**Problem:** On `Leave Request` update, if `Start Date` or `End Date` changes, validate that `End Date >= Start Date`, check that the employee doesn't have an overlapping `Approved` leave, and auto-stamp `ca_validatedon = DateTime.UtcNow`—**without** making an extra `service.Update()` call.
* **Requirements:**
  * Must work whether the user changed *both* dates or *only one* date.
  * Must be 100% thread-safe and immune to infinite recursion.
* **Tips to Solve:**
  1. Register the plug-in on **Stage 20 (Pre-Operation, Synchronous)**—this lets you mutate `target["ca_validatedon"] = DateTime.UtcNow;` directly before Stage 30 saves to SQL, saving an extra round-trip!
  2. Register a **Pre-Image** (`PreImage`) with `ca_startdate, ca_enddate, ownerid`—because on `Update`, `Target` only contains changed columns!
  3. Keep `IPlugin` **100% stateless** (no class-level fields), add `if (context.Depth > 1) return;`, and throw `InvalidPluginExecutionException` with a clear message on overlap.
* **Definition of Done:** Updating only `End Date` to be earlier than the existing `Start Date` aborts cleanly in both Canvas App and Model-Driven App; `ca_validatedon` updates in 1 SQL write.

---

### Scenario 3.3 — 200,000-Row SAP Sync + 2M/Day IoT Telemetry Architecture (Data & Integration Architect)
**Problem:** Your enterprise needs to:
1. Sync 200,000 `Customer` records nightly from SAP into Dataverse (`SAP_Customer_ID` is SAP's key, not Dataverse GUIDs).
2. Ingest 2 million IoT temperature readings/day without blowing up Dataverse SQL Database capacity.
* **Requirements:**
  * SAP sync must support fast **Upserts** and incremental **Delta exports** back to SAP.
* **Tips to Solve:**
  1. On `Account`, create an **Alternate Key** on `SAP_Customer_ID` → enables 1-call `PATCH` upserts without 200,000 `GET` GUID lookups!
  2. Enable **Change Tracking** on `Account` so Azure Data Factory / integration pulls *only* modified/deleted rows since the last sync token.
  3. Store the 2M/day IoT readings in a **Dataverse Elastic Table** (Cosmos DB-backed with TTL auto-cleanup) or keep them in Azure Data Lake and surface them via a **Virtual Table**—writing only critical **Alerts** into Standard Dataverse tables.
* **Definition of Done:** Upserting an existing SAP customer updates the record in 1 API call; Dataverse DB capacity stays flat despite 2M daily telemetry events.

---

### Scenario 3.4 — Offline-First Field Inspection Mobile App (Mobile / Offline Architect)
**Problem:** 500 wind-turbine technicians inspect remote sites with zero cell signal. They need to view assigned `Work Orders`, fill checklists, capture photos, and sync automatically when back in range.
* **Requirements:**
  * Standard `Filter()` / `Patch()` Power Fx must continue working offline.
  * Must **not** rely on `SaveData()` / `LoadData()` manual queues.
* **Tips to Solve:**
  1. Enable **Can be taken offline** on `Work Order` and `Inspection Checklist` Dataverse tables (plus `Image/File` columns).
  2. Create a **Mobile Offline Profile** in Power Platform Admin Center scoped tightly to *"Work Orders assigned to Current User where Status != Closed and Scheduled Date <= Next 7 Days"* (keeping local SQLite sync fast!).
  3. Enable **Offline** in Canvas App Settings and bind the Offline Profile—test in the **Power Apps Mobile App** with Airplane Mode toggled ON/OFF.
* **Definition of Done:** Creating an inspection + photo in Airplane Mode succeeds locally and automatically syncs to Dataverse within seconds of reconnecting.

---

### Scenario 3.5 — Private Azure API + Entra ID OAuth 2.0 Custom Connector (Cloud Security Dev)
**Problem:** Your `.NET 8` / Azure Function Order API is protected by **Microsoft Entra ID** and sits behind **Azure API Management (APIM)**. Expose it to Power Apps with per-user delegated permissions and strict DLP governance.
* **Requirements:**
  * API must receive the **actual logged-in user's JWT** (no shared API key!).
  * Environment promotion (`Dev → Prod`) must switch API hosts without editing the connector manually.
* **Tips to Solve:**
  1. Use the **2-App-Registration** pattern in Entra ID: App #1 (`Expose an API` scope `Orders.ReadWrite`), App #2 (Delegated permission + Client Secret + Power Platform Redirect URI `https://global.consent.azure-apim.net/redirect/...`).
  2. Export OpenAPI from APIM directly into a **Custom Connector** inside your Solution, and bind the Host/Base URL to an **Environment Variable** (or **"Set host URL"** Policy Template).
  3. In PPAC **DLP Policies**, place the Custom Connector in **Business** and use **Connector Endpoint Filtering** (`Allow https://*.contoso.com/*`, `Deny *`).
* **Definition of Done:** Different users calling the Canvas App send their own Entra ID `oid`/`upn` claims to the `.NET 8` API; `HTTP` calls to non-Contoso URLs are blocked by DLP.

---

### Scenario 3.6 — End-to-End GitHub Actions CI/CD + Automated Playwright Testing (ALM / DevOps Engineer)
**Problem:** A 10-person team is currently exporting `.zip` files manually and accidentally overwriting each other's changes in Production. Automate the entire `Dev → Git → Test → Prod` pipeline.
* **Requirements:**
  * Zero manual MFA prompts; zero **Active Unmanaged Layers** in Prod.
  * Block Prod deployment if **Solution Checker** finds High/Critical issues or if smoke tests fail.
* **Tips to Solve:**
  1. Register an **Entra ID Service Principal** as an **Application User** in `Dev`, `Test`, and `Prod` environments.
  2. Store **Environment Variable** overrides and **Connection Reference** mappings in `config/test.json` and `config/prod.json` (clearing Dev Current Values before export!).
  3. Workflow 1 (`dev-to-git.yml`): `export-solution` (Unmanaged) → `unpack-solution` → open a **Git Pull Request** for code review.
  4. Workflow 2 (`release.yml`): `pack-solution` (**Managed**) → **`checker`** (Solution Checker gate) → `import-solution` (Upgrade = true) to `Test` → **`pac test run`** (Playwright / Test Engine) → manual approval gate → `import-solution` to `Prod`.
* **Definition of Done:** Merging a PR automatically packs a Managed Solution, passes Solution Checker & Test Engine, and upgrades `Prod` with zero Active Unmanaged Layers.
