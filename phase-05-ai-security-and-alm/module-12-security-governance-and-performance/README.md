# Module 12 — Security, Governance & Performance

> **Goal:** Design enterprise-grade security and governance. Master the **Dataverse Security Model** (Business Units, Security Roles, `Append` vs. `Append To`, Teams, Column-Level Security), **DLP Policies**, and **Performance Profiling** with **Power Apps Monitor** & **Azure Application Insights**.

---

## Mental Model for a 10-Year Developer

In a traditional app, you write `if (user.role === 'Manager' && record.deptId === user.deptId)` in your backend API.
In Power Platform, **security is enforced at the database/platform layer automatically**:
* **Never hide data only in Canvas App UI** (`Visible = false`)—a user could still query the Dataverse Web API directly! Always enforce row & column security in **Dataverse Security Roles**.
* **DLP Policies** act like a corporate firewall for Connectors—preventing a maker from accidentally wiring `Dataverse` (Business) directly to `Twitter/X` or `Personal Gmail` (Non-Business).

---

## Module 12 Chapters

1. **[01 — Dataverse Security Model (BUs, Roles, `Append` vs. `Append To`, Teams & FLS)](./01-dataverse-security-model.md)**
   * Business Units & Cross-BU ownership
   * The 8 Privileges & 5 Access Levels (`User`, `BU`, `Parent: Child BU`, `Organization`)
   * **`Append` vs. `Append To`** (the #1 interview question!)
   * Owner Teams vs. Access Teams vs. Microsoft Entra ID Group Teams
   * Column-Level (Field) Security & Hierarchy Security
2. **[02 — DLP Policies & Tenant Governance](./02-dlp-and-tenant-governance.md)**
   * `Business`, `Non-Business`, and `Blocked` connector groups
   * Connector Endpoint Filtering & Action Control
   * CoE Starter Kit & Tenant Isolation
3. **[03 — Performance Profiling: Power Apps Monitor & Application Insights](./03-monitor-and-performance-tuning.md)**
   * Using **Power Apps Monitor** to catch slow queries & N+1 calls
   * Streaming production telemetry to **Azure Application Insights**
   * The Top 8 Enterprise Performance Checklist
4. **[04 — Hands-On Lab (25 Minutes)](./04-hands-on-lab.md)**
   * Build a custom Security Role, apply Column-Level Security, and profile an app with **Power Apps Monitor**.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Deep security, `Append`/`Append To`, DLP, Entra Group Teams, and performance debugging questions.
