# 02 — Authentication (OAuth 2.0 / Entra ID) & Enterprise APIs

---

## 1. Choosing the Right Authentication Type

| Auth Type | How It Works | When to Use |
| :--- | :--- | :--- |
| **No authentication** | Public unauthenticated endpoints | Public read-only data (weather, exchange rates). |
| **API Key** | Sends a static secret in a Header (`x-api-key`) or Query param | Quick POCs or third-party SaaS APIs that only issue API keys. *(All app users share the same key!)* |
| **OAuth 2.0 (Generic / Entra ID)** | Per-user delegated token flow (`Authorization: Bearer <JWT>`) | **Enterprise Standard!** Your ASP.NET Core / Azure Function knows *exactly which user* called it and enforces per-user RBAC. |

---

## 2. Securing an Internal API with Microsoft Entra ID (OAuth 2.0)

Suppose you built an **ASP.NET Core Web API** or **Azure Function** protected by Microsoft Entra ID. Here is the exact 2-app-registration pattern used at Microsoft, TCS, and Infosys:

1. **App Registration #1 (The API itself — e.g., `Contoso-Orders-API`):**
   * In Entra ID → **Expose an API** → set Application ID URI (`api://<api-client-id>`) and add a Scope (e.g., `Orders.ReadWrite`).
2. **App Registration #2 (The Custom Connector — e.g., `Contoso-Orders-Connector`):**
   * In **API permissions** → add `Contoso-Orders-API` → `Orders.ReadWrite` (Delegated) and grant admin consent.
   * Create a **Client Secret**.
   * Leave **Redirect URI** blank for a moment...
3. **Configure the Custom Connector's Security Tab:**
   * Authentication type: **OAuth 2.0**
   * Identity Provider: **Azure Active Directory** (Microsoft Entra ID)
   * Enter **Client ID**, **Client Secret**, **Tenant ID**, and **Resource URL** (`api://<api-client-id>`).
   * Click **Create connector** — Power Platform generates a **Redirect URL** (e.g., `https://global.consent.azure-apim.net/redirect/...`).
4. **Copy that Redirect URL** back into **App Registration #2 → Authentication → Add a platform → Web**!

Now, whenever a user opens the Canvas App, Power Apps prompts them once for consent, acquires a delegated Entra ID JWT for that user, and passes it securely to your API!

---

## 3. Private / On-Premises APIs

If your REST API is **not** exposed to the public internet:
* **On-Premises API:** Check **"Connect via on-premises data gateway"** on the Custom Connector's General tab. The gateway tunnels requests securely over Azure Service Bus.
* **Azure Private VNet API (No public endpoint):** Use **Power Platform VNet Integration** (requires Managed Environments) or place **Azure API Management (APIM)** in front of your VNet!

---

## 4. Custom Connector vs. Power Automate `HTTP` Action vs. Virtual Table

| Approach | Best For | Licensing |
| :--- | :--- | :--- |
| **Custom Connector** | Calling REST APIs **directly from Canvas Apps** with Power Fx IntelliSense & per-user OAuth | **Premium** |
| **Power Automate `HTTP` Action** | Quick one-off API calls inside a **background Flow** without building an OpenAPI schema | **Premium** |
| **Dataverse Virtual Table** | Exposing an external SQL/REST table so it works in **Model-Driven Apps, Views, Forms, and Lookups** | **Premium** |
