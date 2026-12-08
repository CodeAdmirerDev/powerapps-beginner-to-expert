# 03 — Capstone Project 3: Pro-Dev End-to-End Platform

> **Level:** Expert / Architect (Modules 09, 10, 13)  
> **Stack:** Virtual React PCF Control (`TypeScript`), C# `.NET` Dataverse Plug-in (`IPlugin`), ASP.NET Core / Azure Function API + Entra ID Custom Connector, Solution Packaging (`pac`), GitHub Actions CI/CD, Playwright Test Engine

---

## Why This Project Sets You Apart
Most Power Platform candidates only know drag-and-drop Canvas/Flow. Building this single Pro-Dev project proves you can bridge **Low-Code speed** with **10 years of Enterprise Software Engineering**—which is exactly what Microsoft, Amazon, Accenture, Deloitte, TCS, and Infosys pay top-band Senior/Lead salaries for.

---

## 1. System Architecture

```text
[Model-Driven / Canvas UI]
   ├── Custom Virtual React PCF Control (SLA Countdown / Status Timeline)
   └── Custom Connector (OAuth 2.0 Entra ID) ──▶ [Azure Function / ASP.NET Core API]
         │
         ▼
[Microsoft Dataverse]
   ├── Stage 20 Pre-Operation C# Plug-in (Stateless validation + SLA calculation)
   └── Stage 40 Async C# Plug-in / Power Automate (External Webhook)
         │
         ▼
[GitHub Actions CI/CD]
   └── pac solution unpack ──▶ Solution Checker ──▶ Managed Build ──▶ Prod Import (SPN)
```

---

## 2. Deliverables Checklist
1. **Virtual React PCF Control (`SlaCountdownControl`):**
   * Scaffolded with `pac pcf init --template field --framework react`.
   * Displays a color-coded Fluent UI SLA progress bar & countdown timer bound to a Dataverse `Due Date` column.
2. **C# Dataverse Plug-in (`CalculateSlaPlugin`):**
   * Registered on **Stage 20 (Pre-Operation)** of `Create` & `Update` (with Filtering Attributes + `PreImage`).
   * Computes `Due Date` on `Target` directly before SQL commit—zero extra `Update()` calls!
   * Includes `ITracingService` logs and `context.Depth > 1` guard.
3. **Custom Connector + Entra ID OAuth 2.0:**
   * Wraps an Azure Function / ASP.NET Core endpoint (`GET /api/holidays`) with Environment Variable base URL.
4. **GitHub Actions CI/CD:**
   * Unpacks Unmanaged Solution to Git (`solutions/`), runs **Solution Checker**, packs **Managed** `.zip`, and deploys to Test/Prod using a **Service Principal** + `deployment-settings.json` + **Power Apps Test Engine** smoke test.
