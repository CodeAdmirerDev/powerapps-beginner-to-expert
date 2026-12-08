# 03 — Copilot Studio Agents, Governance & Responsible AI

---

## 1. Building & Embedding a Copilot Studio Agent

**Microsoft Copilot Studio** lets you build conversational & autonomous AI agents that don't just chat—they **answer from your company's documents (RAG)** and **take actions** via Power Automate / Connectors.

### Key Building Blocks
1. **Knowledge Sources (RAG):** Connect SharePoint sites, uploaded PDFs (`HR Leave Policy 2026.pdf`), Dataverse tables, or public URLs. The agent grounds answers in your docs and cites sources!
2. **Tools / Actions (Connectors & Flows):** Give the agent tools like *"Check Employee Leave Balance"* or *"Submit Leave Request"* (backed by a Power Automate flow or Custom Connector).
3. **Orchestration (Generative Orchestration):** Instead of rigid keyword-matching decision trees, the agent uses an LLM planner to automatically choose *which* Knowledge source or Tool to invoke based on user intent!

### Embedding Inside Power Apps
* **Model-Driven App:** Configure the app's Copilot experience or embed the Copilot Studio Agent in a **Side Pane** / **Custom Page**.
* **Canvas App:** Insert the **Copilot** / **Chatbot** component bound to your published Copilot Studio Agent, or call an Agent flow via Power Automate.

---

## 2. Responsible AI & Enterprise Security Rules

When deploying AI inside enterprise Power Apps (Microsoft, TCS, Infosys banking/healthcare clients), always enforce these 4 guardrails:

1. **Human-in-the-Loop (HITL) for Writes:**
   * Never let an LLM or Agent automatically approve high-value financial/HR transactions or delete records without a confirmation step or **Power Automate Approval**.
2. **Respect Existing RBAC:**
   * Ensure Knowledge sources use **User Authentication (Entra ID)**—so an employee cannot ask the HR Agent *"What is the CEO's salary?"* if they don't have SharePoint/Dataverse Read permission to that file/row!
3. **Prompt Injection & Input Sanitization:**
   * Keep system instructions strict, set **Temperature = 0** for classification/extraction prompts, and validate JSON outputs with `IfError()` before writing to Dataverse.
4. **DLP & Admin Governance:**
   * Admins can toggle **AI Builder**, **Copilot**, and **Generative AI data movement across regions** per Environment in the **Power Platform Admin Center (PPAC)**.
