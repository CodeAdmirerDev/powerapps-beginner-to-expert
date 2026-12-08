# 02 — Environment Variables, Connection References & Power Platform Pipelines

---

## 1. Environment Variables (Your `.env` / `appsettings.json`)

Never hardcode URLs, SharePoint Site/List IDs, API keys, or notification email addresses inside Apps or Flows!

Create **Environment Variables** inside your Solution:
* **Text / Decimal / Yes-No / JSON:** e.g., `ca_AdminNotificationEmail`, `ca_ApiBaseUrl`.
* **Data Source (SharePoint):** Dynamically points Canvas Apps & Flows to `Dev SharePoint Site` in Dev and `Prod SharePoint Site` in Prod!
* **Secret (Azure Key Vault):** References a secret stored securely in **Azure Key Vault** without storing plaintext passwords in Dataverse.

> 💡 **Important ALM Tip:** Before exporting your Solution from Dev, **remove the "Current Value"** from Environment Variables (keep only the Default Value or leave blank), so your deployment pipeline supplies the target environment's values via a **Deployment Settings JSON** file!

---

## 2. Connection References (Zero Broken Flows on Deploy)

* A **Connection** stores personal OAuth credentials (e.g., `alice@contoso.com`'s Outlook connection) and **cannot** be packaged into a Solution.
* A **Connection Reference** is a Solution-aware pointer that your Flows & Canvas Apps bind to.
* When deploying to **Test** or **Prod**, you map the Connection Reference once to a **Service Account / Service Principal** connection—so if Alice leaves the company, Production Flows keep running!

---

## 3. Power Platform Pipelines vs. GitHub Actions / Azure DevOps

| Approach | Setup Effort | Best For |
| :--- | :--- | :--- |
| **Power Platform Pipelines** *(Built-in to Managed Environments)* | **Low** (Point-and-click inside Maker Portal) | Teams without dedicated DevOps engineers who want fast, governed `Dev → Test → Prod` deployments with automated Connection Reference/Env Var prompts. |
| **GitHub Actions / Azure DevOps** | **Medium** (YAML + Service Principal + Git) | **Enterprise / Pro-Dev teams** needing Git PR code reviews, source-code history (`pac solution unpack`), automated **Solution Checker**, and **Playwright** test gates. |
