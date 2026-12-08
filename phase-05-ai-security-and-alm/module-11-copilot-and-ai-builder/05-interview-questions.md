# Module 11 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Copilot, Plan Designer, AI Builder Custom Prompts (JSON + RAG), Document Processing, Copilot Studio, and Responsible AI Governance

---

### 1. How do **AI Builder Custom Prompts** prevent LLM hallucinations and unstructured text headaches when integrating with Power Apps?
**Why it's asked:** Tests practical enterprise LLM engineering inside Power Platform (2025–2026).

**Strong Answer:**
1. **Knowledge Grounding (RAG):** Attach Dataverse tables directly to the prompt so the model retrieves verified enterprise records rather than guessing.
2. **Structured JSON Output:** Set Output format to **JSON** with a defined schema so Power Apps / Power Automate receives strongly-typed properties (`urgency`, `category`) instead of brittle free-form text.
3. **Low Temperature (`0`):** Keeps classification and extraction deterministic.

---

### 2. When would you use **AI Builder Custom Prompts** vs. **Azure OpenAI Service (via Custom Connector)** vs. **Copilot Studio**?
**Why it's asked:** Classic AI architecture comparison at Microsoft, Accenture, and Amazon.

**Strong Answer:**
* **AI Builder Custom Prompts:** Best for **single-turn** tasks embedded inside Power Apps or Power Automate (summarization, classification, JSON extraction) with zero Azure infrastructure setup.
* **Azure OpenAI via Custom Connector / APIM:** Best when you need **fine-tuned models**, **private VNet isolation**, **custom vector databases (Azure AI Search)**, or enterprise token-based billing across non-Power Platform apps.
* **Copilot Studio:** Best for **multi-turn conversational agents** and **autonomous agents** that combine RAG (SharePoint/Dataverse) with tool/flow execution.

---

### 3. Does Power Apps Copilot (or a Copilot Studio Agent) bypass Dataverse Security Roles when answering user questions?
**Why it's asked:** #1 enterprise security/compliance concern for AI adoption!

**Strong Answer:**
* **No—when configured properly with User Authentication (Microsoft Entra ID).**
* Power Apps' built-in Copilot Chat respects the logged-in user's **Dataverse Security Roles** (row-level and column-level). Similarly, Copilot Studio Agents using delegated user auth only retrieve SharePoint/Dataverse knowledge the invoking user is permitted to read.

---

### 4. What is **Plan Designer** in Power Apps, and how does it accelerate enterprise solution delivery?
**Why it's asked:** Checks up-to-date 2026 Power Platform maker fluency.

**Strong Answer:**
* **Plan Designer** lets makers describe a full business problem (or upload process diagrams) in natural language, and Copilot generates **user personas, user stories, a normalized Dataverse ERD (tables & relationships), Canvas/Model-Driven Apps, and Power Automate flows** inside one Solution—cutting initial discovery-to-prototype time from weeks to hours.

---

### 5. How does **Form Fill Assistance / Smart Paste** work in modern Power Apps?
**Why it's asked:** Tests knowledge of modern 2026 AI UX features.

**Strong Answer:**
* Users copy unstructured text (an email, chat message, or PDF snippet) and paste/click **Smart Paste** inside a Model-Driven or Canvas Form. Copilot extracts matching values into each field and highlights them as **AI suggestions** for human review before the user clicks **Save**.

---

### 6. You need to extract Vendor Name, Invoice Total, and 10–20 Line Items from 5,000 PDF invoices arriving by email every month. How do you architect this?
**Why it's asked:** Real-world Intelligent Document Processing (IDP) scenario at TCS, Infosys, and Deloitte.

**Strong Answer:**
* Trigger a **Power Automate flow** when an email/attachment arrives (`When a new email arrives (V3)`).
* Pass the PDF to **AI Builder's Prebuilt Invoice Processing model** (or a **Custom Document Processing** model if the layout is proprietary).
* Loop through the extracted `LineItems` array (`Apply to each` or batch) and write Header + Line Items into **Dataverse** (`Invoice` + `Invoice Line` tables), routing low-confidence extractions (`confidenceScore < 0.85`) to a **Human-in-the-Loop** Model-Driven review queue!

---

### 7. Why is calling `MyAIPrompt.Predict()` inside a `ForAll()` loop over 200 Gallery rows in a Canvas App an anti-pattern?
**Why it's asked:** Performance + cost (AI Builder Credits) optimization question.

**Strong Answer:**
1. **Latency:** 200 synchronous LLM calls from the client UI will freeze/time out the user experience.
2. **Cost:** Every `.Predict()` call consumes **AI Builder Credits**—running it eagerly on UI load burns credits even for rows the user never looks at.
* **Fix:** Trigger AI Prompts **on-demand** (button click) or asynchronously in **Power Automate** when rows are created/updated, and store the AI result in Dataverse.

---

### 8. How do you implement **Human-in-the-Loop (HITL)** safety for an AI Agent that can modify production Dataverse records?
**Why it's asked:** Responsible AI & governance question (MAANG).

**Strong Answer:**
* Never allow unverified autonomous writes on sensitive tables. Have the AI/Agent stage a **Draft** record or send a **Power Automate Approval / Adaptive Card** (or confirmation modal in Canvas App) showing the AI-proposed changes and requiring explicit human approval before committing the final `Patch` / `Update`.

---

### 9. How can administrators control or disable Copilot and AI Builder features across Environments?
**Why it's asked:** Enterprise governance check.

**Strong Answer:**
* In the **Power Platform Admin Center (PPAC)** → **Environments → Settings → Product → Features**, admins can toggle Copilot, Form Fill Assistance, and AI Builder per environment, configure **cross-region AI data movement** compliance, and restrict AI connectors via **DLP policies**.

---

### 10. What is the difference between **Prompt Temperature `0`** and **`1`**, and which should you use for data extraction in Power Apps?
**Why it's asked:** Quick LLM fundamentals check.

**Strong Answer:**
* **Temperature `0`** makes the model deterministic and focused on the highest-probability tokens—always use **`0` (or near `0`)** for JSON extraction, classification, and routing.
* **Higher Temperature (`0.7–1.0`)** increases creativity/randomness—only useful for brainstorming or drafting varied marketing copy.
