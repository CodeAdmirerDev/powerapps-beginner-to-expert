# Module 10 — Pro-Dev Power Platform (PCF, C# Plug-ins, Web API & PAC CLI)

> **Goal:** Unlock your 10-year software engineering superpowers inside Power Platform. Learn how to build custom **TypeScript + React UI controls (PCF)**, server-side **C# .NET Dataverse Plug-ins** (and Low-Code Plug-ins), client-side **`formContext` JavaScript**, **Dataverse OData Web API** calls, and automate everything with the **Power Platform CLI (`pac`)**.

---

## Mental Model for a 10-Year Developer

Low-code gets you 80% of the way fast. **Pro-Dev** solves the remaining 20% cleanly without ugly hacks:

| Need | Pro-Dev Tool | Familiar Tech Stack |
| :--- | :--- | :--- |
| Custom UI widget on a Form/View/Canvas | **PCF (Power Apps Component Framework)** | TypeScript + **React** + Fluent UI |
| Complex server-side validation, transactions, or integration on DB write | **Dataverse Plug-in** | **C# / .NET** (`IPlugin`) |
| Client-side Form DOM/field scripting in Model-Driven Apps | **Form Scripting** | JavaScript / TypeScript (`formContext`) |
| External apps reading/writing Dataverse | **Dataverse Web API** | REST / OData v4 / JSON |
| Scaffolding, packaging, & CI/CD automation | **Power Platform CLI (`pac`)** | CLI (`pac auth`, `pac pcf`, `pac solution`) |

---

## Module 10 Chapters

1. **[01 — PCF (Power Apps Component Framework) with TypeScript & React](./01-pcf-typescript-and-react.md)**
   * Field vs. Dataset PCF controls & Virtual React controls (`--framework react`)
   * Lifecycle methods: `init()`, `updateView()`, `getOutputs()`, `destroy()`
   * Local test harness (`npm start watch`) & Solution deployment
2. **[02 — Dataverse Server-Side Plug-ins (C# .NET) & Low-Code Plug-ins](./02-dataverse-plugins-and-lowcode.md)**
   * Event Execution Pipeline (Stages 10, 20, 30, 40 — Sync vs. Async)
   * `IPlugin`, `IOrganizationService`, Pre/Post Images, and preventing infinite loops (`Depth`)
   * Modern **Low-Code Plug-ins** (Power Fx on the server)
3. **[03 — Dataverse Web API, Client Scripting (`formContext`) & `pac` CLI](./03-web-api-client-js-and-pac-cli.md)**
   * OData v4 Web API (`$select`, `$filter`, `$batch`, `@odata.bind`)
   * Client-side JS (`executionContext.getFormContext()`, `Xrm.WebApi`)
   * Essential `pac` CLI commands & XrmToolBox
4. **[04 — Hands-On Lab (30 Minutes)](./04-hands-on-lab.md)**
   * Scaffold a React PCF control & write a C# Pre-Operation Validation Plug-in.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Deep technical questions on Pipeline Stages, Pre/Post Images, `Depth`, PCF Virtual Controls, `formContext` vs. Business Rules, and Web API `@odata.bind`.
