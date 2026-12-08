# 02 — DLP Policies & Tenant Governance

---

## 1. Data Loss Prevention (DLP) Policies

A **DLP Policy** (configured in [admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com) → **Policies → Data policies**) prevents sensitive company data from leaking to unauthorized apps/services.

Every connector in an environment must sit in one of **3 buckets**:

| Bucket | Rule | Example Connectors |
| :--- | :--- | :--- |
| **Business** | Can **only** talk to other connectors in **Business** | `Dataverse`, `SharePoint`, `Outlook`, `Teams`, `Azure SQL`, `Key Vault` |
| **Non-Business** | Can **only** talk to other connectors in **Non-Business** *(Cannot mix with Business in the same app/flow!)* | `MSN Weather`, `RSS`, `Calculator` |
| **Blocked** | **Completely prohibited**—cannot be used anywhere in the environment | `Twitter/X`, `Dropbox`, `Personal Gmail`, `TikTok` |

### How DLP Stops Data Exfiltration
If a maker tries to build a flow that reads from **Dataverse (`Business`)** and posts to **Dropbox (`Blocked`)** or **RSS (`Non-Business`)**, Power Platform **immediately blocks saving/running** the flow with a DLP violation error!

---

## 2. Granular DLP: Action Control & Endpoint Filtering

For powerful connectors like **`HTTP`** or **`SQL Server`**, binary "Allow vs. Block" isn't enough:
* **Connector Action Control:** Allow `SharePoint - Get items` while blocking `SharePoint - Create sharing link`.
* **Connector Endpoint Filtering:** Allow the **`HTTP`** / **`Custom Connector`** to call **`https://*.contoso.com/*`**, while **denying** `*` (all other external domains)!

---

## 3. Enterprise Governance Tools

* **Environment Security Groups:** Bind an Environment to a **Microsoft Entra ID Security Group** so *only* members of that group appear in the Environment and can be assigned Security Roles.
* **Tenant Isolation:** Prevents cross-tenant Azure AD/Entra ID connector leaks (e.g., blocking a maker from using their personal/external tenant's Outlook inside your corporate environment).
* **CoE (Center of Excellence) Starter Kit:** Microsoft's free open-source Solution suite that gives your Admin team a central dashboard of every app, flow, orphan app (owner left the company), and license usage across all environments!
