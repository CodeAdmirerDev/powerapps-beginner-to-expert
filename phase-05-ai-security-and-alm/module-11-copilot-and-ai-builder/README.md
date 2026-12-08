# Module 11 — Copilot, AI Builder & Generative Capabilities

> **Goal:** Master the **2026 AI-Native Power Platform stack**. Learn how to use **Copilot** (Plan Designer, Data/App generation, Form Fill Assistance), build **AI Builder Custom Prompts** (with Dataverse RAG & structured JSON output) and **Document Processing**, and embed **Copilot Studio Agents** inside your Power Apps safely.

---

## Mental Model for a 10-Year Developer

In 2026, AI in Power Platform is split into **3 distinct layers** (just like an enterprise LLM stack, but managed):

| Layer | Power Platform Feature | What You Use It For |
| :--- | :--- | :--- |
| **1. Developer & User Copilot** | **Power Apps Copilot / Plan Designer / Form Fill** | Accelerating *building* (schema, UI, Power Fx) and helping end-users *query/fill* forms with natural language. |
| **2. Embedded AI / LLM APIs** | **AI Builder (Custom Prompts & Document OCR)** | Running deterministic, structured LLM/OCR tasks inside **Power Fx** or **Power Automate** (e.g., *"Extract Invoice Line Items as JSON"* or *"Classify Support Ticket"*). |
| **3. Conversational & Autonomous Agents** | **Copilot Studio** | Multi-turn chatbots & autonomous agents grounded on your company's SharePoint/Dataverse docs (RAG) that can trigger Flows & Tools. |

---

## Module 11 Chapters

1. **[01 — Copilot in Power Apps, Plan Designer & Generative UX](./01-copilot-in-power-apps-and-generative-pages.md)**
   * **Plan Designer:** Natural language → Personas, Dataverse ERD, Apps, and Flows
   * In-app Copilot control & MDA Copilot Chat Side Pane
   * **Smart Paste** & **Form Fill Assistance**
2. **[02 — AI Builder: Custom Prompts (GPT) & Document Processing](./02-ai-builder-and-custom-prompts.md)**
   * Prompt Builder with Dataverse **Knowledge Grounding (RAG)** & JSON Output
   * Calling AI Builder Prompts directly from **Power Fx** & **Power Automate**
   * Document Processing (Invoices/Receipts) & AI Builder Credits
3. **[03 — Copilot Studio Agents, Governance & Responsible AI](./03-copilot-studio-integration.md)**
   * Grounding Agents on SharePoint/Dataverse & adding Flow Actions
   * Embedding Agents inside Canvas & Model-Driven Apps
   * Human-in-the-loop, Prompt Injection defense & AI DLP policies
4. **[04 — Hands-On Lab (25 Minutes)](./04-hands-on-lab.md)**
   * Build an AI Builder Custom Prompt that classifies & drafts a response for a `Leave Request` in structured JSON, and wire it into Power Automate / Canvas App.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world AI architecture, RAG grounding, JSON output, AI Builder vs. Azure OpenAI, and governance interview questions.
