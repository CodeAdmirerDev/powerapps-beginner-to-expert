# Module 08 — Power Automate Integration

> **Goal:** Connect Power Apps to enterprise automation. Learn how to trigger flows from Canvas & Model-Driven Apps using the **Power Apps (V2)** trigger, query Dataverse efficiently with **OData & FetchXML**, prevent **infinite trigger loops**, modularize with **Child Flows**, and build **Try-Catch-Finally** error handling.

---

## Mental Model for a 10-Year Developer

Think of **Power Automate** as **AWS Step Functions / Azure Logic Apps** built for business workflows:
* **Power Apps** = Frontend UI (synchronous, interactive).
* **Power Automate** = Background / Orchestration layer (long-running approvals, PDF generation, multi-system sync, scheduled batch jobs, calling external APIs).

> 💡 **Rule of Thumb:** If an operation takes **> 2 seconds**, involves **approvals**, needs **elevated service-account permissions**, or touches **3+ external systems**, offload it from Power Fx to **Power Automate**.

---

## Module 08 Chapters

1. **[01 — Calling Flows from Power Apps (`Power Apps (V2)` & Returning JSON)](./01-powerapps-v2-triggers-and-responses.md)**
   * Why `Power Apps (V2)` replaced the legacy V1 trigger
   * Passing parameters, files, and returning structured JSON to `ParseJSON()`
   * **Run-Only Users** & Connection security
2. **[02 — Dataverse Triggers, OData Filters & FetchXML](./02-dataverse-triggers-odata-and-fetchxml.md)**
   * `When a row is added, modified or deleted` (Select Columns, Filter Rows, Preventing Infinite Loops!)
   * Trigger Conditions (`@equals(...)`)
   * **OData** vs. **FetchXML** (aggregates, multi-table joins, >5,000 rows)
3. **[03 — Child Flows, Error Handling (`Scope`) & Performance](./03-child-flows-error-handling-and-performance.md)**
   * **Try-Catch-Finally** using `Scope` + `Configure run after`
   * **Child Flows** inside Solutions
   * `Apply to each` Concurrency trap, `Select` / `Filter Array` optimization, and API Throttling (PPR)
4. **[04 — Hands-On Lab (25 Minutes)](./04-hands-on-lab.md)**
   * Build an Automated `Leave Request` Approval Flow + an Instant `Power Apps (V2)` JSON Summary Flow.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world questions on infinite loops, `Scope` error handling, `Apply to each` concurrency, FetchXML vs. OData, and Run-Only Users.
