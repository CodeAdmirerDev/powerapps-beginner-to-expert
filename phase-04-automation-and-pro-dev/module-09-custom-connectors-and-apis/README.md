# Module 09 — Custom Connectors & APIs

> **Goal:** Connect Power Apps and Power Automate to *any* REST API—whether it's an internal **ASP.NET Core Web API**, **Azure Function**, **Java/Spring microservice**, or third-party SaaS—with full **Power Fx IntelliSense**, **OAuth 2.0 / Microsoft Entra ID** security, and clean **Solution ALM**.

---

## Mental Model for a 10-Year Developer

Think of a **Custom Connector** as a **strongly-typed API SDK / Proxy** generated from an **OpenAPI (Swagger)** specification:
* Instead of hardcoding raw `fetch()` / `HttpClient` calls and token refresh logic inside every app, you register the API **once** as a Custom Connector inside a **Solution**.
* Power Platform handles **OAuth 2.0 token acquisition & refresh**, **throttling/routing**, and **OpenAPI schema typing**—so Canvas App makers can call `MyOrdersAPI.GetOrderById(1042)` directly in Power Fx with autocomplete!

---

## Module 09 Chapters

1. **[01 — OpenAPI & Custom Connector Anatomy](./01-openapi-and-connector-anatomy.md)**
   * The 5 tabs of a Custom Connector (General, Security, Definition, Code, Test)
   * Importing OpenAPI / Swagger, Postman, or **Azure API Management (APIM)**
   * Policy Templates & **C# Custom Code** transformations (`ScriptBase`)
2. **[02 — Authentication (OAuth 2.0 / Entra ID) & Enterprise APIs](./02-authentication-and-azure-apis.md)**
   * No Auth vs. API Key vs. **OAuth 2.0 (Microsoft Entra ID)** step-by-step
   * Calling **Azure Functions** & **ASP.NET Core Web APIs** securely
   * Private/On-prem APIs (On-Premises Data Gateway vs. VNet Integration)
   * Custom Connector vs. Power Automate `HTTP` action vs. Virtual Tables
3. **[03 — Hands-On Lab (20 Minutes)](./03-hands-on-lab.md)**
   * Build, test, and call a Custom Connector directly from a Canvas App.
4. **[04 — Top 10 Interview Questions (MAANG & Top MNCs)](./04-interview-questions.md)**
   * Real-world questions on OAuth 2.0 / Entra ID, OpenAPI v2 vs. v3, Policy Templates, C# Code transforms, Licensing, and Private APIs.
