# 01 — OpenAPI & Custom Connector Anatomy

---

## 1. Ways to Create a Custom Connector

Inside a **Solution** at [make.powerapps.com](https://make.powerapps.com) → **+ New → Automation → Custom connector**:

1. **From blank:** Manually define Host, Base URL, and each Action's HTTP Verb, Path, Request body, and Response schema.
2. **Import an OpenAPI file / URL:** Upload a `swagger.json` / `openapi.yaml` (best for ASP.NET Core / FastAPI / Spring Boot APIs that auto-generate Swagger!).
3. **Import a Postman collection (v1):** Quick for prototyping.
4. **From Azure Service (APIM / Azure Functions):** Export directly from **Azure API Management (APIM)** into Power Platform with one click!

> ⚠️ **OpenAPI Version Note:** Power Platform Custom Connectors natively use **OpenAPI 2.0 (Swagger)** under the hood. When importing an **OpenAPI 3.0** spec, Power Platform converts it automatically—though complex `oneOf` / `anyOf` polymorphic schemas may need flattening.

---

## 2. The 5 Tabs of the Custom Connector Designer

| Tab | What You Configure | Key Tip |
| :--- | :--- | :--- |
| **1. General** | Icon, Description, **Scheme** (`HTTPS`), **Host** (`api.contoso.com`), **Base URL** (`/v1`) | Never include `https://` in the Host field—just the domain! Use **Environment Variables** for Host/Base URL when deploying across Dev/Test/Prod. |
| **2. Security** | `No authentication`, `API Key`, `Basic`, or `OAuth 2.0` | Always prefer **OAuth 2.0 (Microsoft Entra ID)** for internal enterprise APIs. |
| **3. Definition** | **Actions** (HTTP endpoints), **Triggers** (webhooks/polling), **Policies**, and **Request/Response schemas** | Always paste a real JSON **Response sample** (`Import from sample`)! That's how Power Fx gets typed autocomplete (`result.customerName`). |
| **4. Code (Optional)** | Custom **C# (`ScriptBase`)** code that runs inside the connector! | Allows transforming messy XML/nested JSON into clean flat JSON *before* it reaches Power Apps (5-second execution limit). |
| **5. Test** | Create a Connection and invoke live HTTP calls right in the browser | Verify HTTP `200 OK` and inspect raw headers/body before opening Canvas Studio. |

---

## 3. Policy Templates & Custom C# Code

### Policy Templates (No-Code Request/Response Tweaks)
In the **Definition** tab, you can attach **Policies** without changing the backend API:
* **Set HTTP header** (e.g., inject `X-Api-Version: 2026-01`)
* **Set query string parameter**
* **Route request** (dynamically rewrite URL paths)
* **Set host URL** (route to Dev vs. Prod backend dynamically!)

### Custom C# Code (`ScriptBase`)
When a legacy API returns XML, or deeply nested arrays that Power Fx hates, toggle **Code enabled** ON and write a small C# class inheriting `ScriptBase`:
```csharp
public class Script : ScriptBase
{
    public override async Task<HttpResponseMessage> ExecuteAsync()
    {
        HttpResponseMessage response = await this.Context.SendAsync(
            this.Context.Request, this.CancellationToken).ConfigureAwait(false);

        if (response.IsSuccessStatusCode)
        {
            var body = await response.Content.ReadAsStringAsync().ConfigureAwait(false);
            // Transform response JSON/XML here before returning to Power Apps!
        }
        return response;
    }
}
```
*(Limitations: C# Script must execute within **5 seconds**, max 1 MB code file, and only supports a curated allowlist of `.NET` namespaces like `System.Net.Http`, `Newtonsoft.Json`, `System.Xml.Linq`.)*
