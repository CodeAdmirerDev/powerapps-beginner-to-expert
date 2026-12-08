# 02 — AI Builder: Custom Prompts (GPT) & Document Processing

> **What Is AI Builder?** A turnkey AI capability built into Power Platform (powered by Azure OpenAI & Azure AI Document Intelligence) that lets you run LLM prompts and OCR models without provisioning Azure resources or managing API keys.

---

## 1. Custom Prompts (Prompt Builder) — The #1 Everyday AI Feature

Inside [make.powerapps.com](https://make.powerapps.com) → **AI hub → Prompts → Build your own prompt**:

### Key Capabilities
1. **Dynamic Input Variables:** Define typed inputs (e.g., `RequestReason`, `TotalDays`, `EmployeeHistory`).
2. **Knowledge Grounding (RAG!):** Attach **Dataverse tables** directly inside the prompt as knowledge sources—so the LLM looks up real company policies/records instead of hallucinating!
3. **Structured JSON Output:** Toggle **Output** from `Text` to **`JSON`** and provide a sample schema:
   ```json
   {
     "urgency": "High",
     "category": "Medical",
     "suggestedReply": "Approved with priority."
   }
   ```
   *(Why this is huge: You get deterministic, strongly-typed fields back instead of messy paragraphs!)*
4. **Model Selection & Temperature:** Choose between fast/cost-effective models (e.g., GPT-4o mini) vs. reasoning models, and adjust **Temperature (`0` = deterministic, `1` = creative)**.

### Calling a Custom Prompt from Power Fx (Canvas App)
Add the prompt under **Data → + Add data → AI models**, then call `.Predict()`:
```powerfx
With(
    {
        aiResult: LeaveClassifierPrompt.Predict(
            txtReason.Value,
            Value(txtDays.Value)
        )
    },
    UpdateContext({
        locUrgency: aiResult.Text // Or parse JSON fields if JSON output is enabled!
    })
)
```

### Calling a Custom Prompt from Power Automate
Use the **`Create text with GPT using a prompt`** (AI Builder) action—ideal for background classification, email drafting, or summarization before saving to Dataverse.

---

## 2. Document Processing (OCR & Data Extraction)

Need to extract Vendor Name, Invoice Number, Date, Total, and Line-Item Tables from PDFs/images?
* **Prebuilt Models:** Ready out of the box for **Invoices**, **Receipts**, **Business Cards**, and **IDs**.
* **Custom Document Processing:** Upload 5+ sample PDFs of your company's specific forms, tag the fields visually, train the model, and call it from Power Automate whenever a PDF lands in SharePoint/Outlook—writing extracted rows straight into Dataverse!

---

## 3. Licensing: AI Builder Credits & Copilot Studio Messages

* AI Builder uses **AI Builder Credits** (purchased in capacity add-on packs or included in select Power Automate/Apps plans, or billed via Pay-As-You-Go).
* **Cost Optimization Tip:** Never call an AI Builder Prompt inside a `ForAll()` loop over 500 rows in a Canvas App UI—run batch AI classification asynchronously in Power Automate or only on-demand when a user clicks a button!
