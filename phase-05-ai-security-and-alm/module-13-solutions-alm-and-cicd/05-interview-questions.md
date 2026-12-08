# Module 13 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Managed vs. Unmanaged Solutions, Active Unmanaged Layers, Updates vs. Upgrades, Environment Variables, Connection References, and CI/CD Pipelines

---

### 1. Explain the difference between **Unmanaged** and **Managed** Solutions. Why should Production ALWAYS use Managed Solutions?
**Why it's asked:** The #1 ALM interview question across every enterprise Power Platform interview.

**Strong Answer:**
* **Unmanaged Solutions** are editable containers used **only in Dev**. Deleting an Unmanaged Solution only deletes the container—leaving all tables and apps behind.
* **Managed Solutions** are locked, compiled release packages deployed to **Test and Production**. They prevent accidental manual edits in Prod, support clean **Uninstall** (removing all components), and enable clean **Upgrade** deletions and Solution Layering.

---

### 2. You deployed Managed Solution v2.0 to Production with a bug fix on a Form, but Prod users still see the old v1.0 Form. What happened and how do you fix it?
**Why it's asked:** Classic real-world Production ALM incident!

**Strong Answer:**
* Someone previously made a manual edit directly in Production, creating an **Active Unmanaged Layer** at the top of the Solution Layer stack. Because Unmanaged Layers sit above all Managed layers, it overrides v2.0!
* **Fix:** Open the component in Prod → **See solution layers** → **Remove active customizations** so Managed v2.0 takes effect immediately.

---

### 3. What is the difference between a Solution **Update** and a Solution **Upgrade**?
**Why it's asked:** Tests clean schema cleanup during CI/CD.

**Strong Answer:**
* **Update:** Adds new components and overwrites modified ones, but **leaves deleted components behind** in the target environment.
* **Upgrade (Stage for Upgrade → Apply Upgrade):** Automatically compares the old and new versions and **deletes any components/columns that were removed in Dev**—keeping Test/Prod schemas clean.

---

### 4. Why do we use **Connection References** instead of direct Connections inside Solutions?
**Why it's asked:** Prevents broken flows when developers leave or across environments.

**Strong Answer:**
* Personal **Connections** store user-specific OAuth tokens and aren't Solution-aware.
* **Connection References** act as environment-agnostic pointers inside Solutions. During deployment to Test/Prod, you map the Connection Reference once to a **Service Principal / Service Account** connection—ensuring Production flows never break if the original developer leaves the company.

---

### 5. How do **Environment Variables** work during CI/CD, and why must you clear their "Current Value" before exporting from Dev?
**Why it's asked:** Practical DevOps pipeline configuration check.

**Strong Answer:**
* Environment Variables store environment-specific values (API URLs, SharePoint Site/List IDs, Azure Key Vault Secrets).
* If you leave a **Current Value** populated inside Dev when exporting, it gets baked into the Solution zip and can overwrite Test/Prod values! Always remove the Current Value in Dev before export and supply target values via a **Deployment Settings JSON** file during `pac solution import`.

---

### 6. When would you choose **Power Platform Pipelines** vs. **GitHub Actions / Azure DevOps**?
**Why it's asked:** Evaluates DevOps maturity & client fit (TCS, Deloitte, Microsoft).

**Strong Answer:**
* **Power Platform Pipelines:** Best for citizen/low-code teams using Managed Environments who want fast, zero-YAML point-and-click `Dev → Test → Prod` deployments.
* **GitHub Actions / Azure DevOps:** Best for pro-dev/enterprise teams requiring **Git source control (`pac solution unpack`)**, Pull Request code reviews, automated **Solution Checker** gates, and **Playwright / Test Engine** UI test suites.

---

### 7. Why is `pac solution unpack` essential for team collaboration in Power Platform?
**Why it's asked:** Tests Git-based Power Platform engineering.

**Strong Answer:**
* Exported `.zip` files are binary blobs—Git cannot diff or merge two `.zip` files!
* **`pac solution unpack`** extracts the `.zip` into human-readable XML, JSON, and Power Fx source files, enabling real Git branching, PR code reviews, and merge conflict resolution before **`pac solution pack`** rebuilds the Managed `.zip` in CI.

---

### 8. How do CI/CD pipelines authenticate to Dataverse without MFA breaking the build?
**Why it's asked:** Headless DevOps security check.

**Strong Answer:**
* Authenticate using a **Microsoft Entra ID Service Principal (App Registration)** registered as an **Application User** inside each target Dataverse environment (with System Administrator or custom ALM role)—never a human user account with MFA.

---

### 9. What is **Solution Segmentation**, and why shouldn't you add an entire Table ("Include all objects") when you only added 1 column?
**Why it's asked:** Prevents team merge conflicts and bloated solutions.

**Strong Answer:**
* Adding "All objects" pulls every Form, View, and unrelated column into your Solution—causing merge conflicts and unintended overwrites when multiple teams share a table.
* **Solution Segmentation** means adding **only the specific subcomponents** (the 1 new column, 1 edited Form) you created or modified.

---

### 10. How can you automate UI end-to-end testing for Canvas & Model-Driven Apps in CI/CD?
**Why it's asked:** Modern 2026 QA automation question.

**Strong Answer:**
* Use **Power Apps Test Engine** (`pac test run`, built on **Playwright**) to run YAML/Power Fx UI test suites against the Test/UAT environment inside GitHub Actions or Azure DevOps before promoting the Managed Solution to Production.
