# Module 13 — Solutions, ALM & CI/CD

> **Goal:** Eliminate "works on my machine / broke in Prod" deployments. Master **Application Lifecycle Management (ALM)** in Power Platform: Unmanaged vs. Managed Solutions, Solution Layering, Environment Variables, Connection References, **Power Platform Pipelines**, **GitHub Actions CI/CD**, and **Automated Testing**.

---

## Mental Model for a 10-Year Developer

In traditional software engineering, you never SSH into Production and edit `.cs` or `.ts` files by hand. You commit source code to **Git**, run a **CI/CD pipeline**, and deploy a compiled artifact to **Test** and **Prod**.

In Power Platform:
* **Unmanaged Solution** = Your editable **Source Code** (lives *only* in `Dev`).
* **`pac solution unpack`** = Extracting that Solution into **Git-friendly XML/Power Fx/JSON files** for Pull Requests.
* **Managed Solution** = Your **Compiled Release Artifact** (`.zip` deployed to `Test` and `Prod`, locked against accidental manual edits!).
* **Environment Variables & Connection References** = `.env` / `appsettings.json` config files per environment.

---

## Module 13 Chapters

1. **[01 — Solutions, Publishers & Solution Layering](./01-solutions-publishers-and-layering.md)**
   * Unmanaged vs. Managed Solutions (and why Prod must ALWAYS be Managed)
   * Publishers, Prefixes, Versioning, Updates vs. Upgrades
   * **Solution Layering** & removing **Active Unmanaged Layers**
2. **[02 — Environment Variables, Connection References & Power Platform Pipelines](./02-env-vars-connection-refs-and-pipelines.md)**
   * Environment Variables (including **Azure Key Vault Secrets** & SharePoint Data Sources)
   * Connection References (preventing broken flows when a dev leaves!)
   * Built-in **Power Platform Pipelines** vs. External CI/CD
3. **[03 — GitHub Actions CI/CD & Automated Testing](./03-github-actions-cicd-and-testing.md)**
   * Service Principal authentication for headless deployments
   * Complete **GitHub Actions YAML** (`export` → `unpack` → `pack` → `import` Managed)
   * **Solution Checker** & **Power Apps Test Engine (Playwright)**
4. **[04 — Hands-On Lab (25 Minutes)](./04-hands-on-lab.md)**
   * Package your Solution cleanly with Environment Variables + Connection References, and unpack it to Git with `pac solution`.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world ALM, Active Layer bugs, Managed vs. Unmanaged, Connection References, and CI/CD pipeline interview questions.
