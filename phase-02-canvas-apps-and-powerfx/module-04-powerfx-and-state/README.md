# Module 04 — Power Fx Language & State Management

> **Goal:** Write clean, fast, bug-free Power Fx code. Master State Management (Global, Context, Collections, Named Formulas), conquer **Delegation** (the #1 real-world Power Apps bottleneck), and use modern 2026 Power Fx features like **User-Defined Functions (UDFs)**, **`With()`**, **`ForAll()`**, and **`IfError()` / `App.OnError`**.

---

## Mental Model for a 10-Year Developer

Power Fx is **not** JavaScript or C#—it is modeled after **Excel**:
* **Declarative & Reactive:** Just like `=SUM(A1:A10)` in Excel automatically recalculates when `A1` changes, setting `Label.Text = varCount * 2` automatically updates the UI whenever `varCount` changes.
* **Strongly Typed:** Every column, variable, and record has a strict compile-time schema (Text, Number, Date, Record, Table).
* **Behavior vs. Non-Behavior Properties:**
  * *Data/UI properties* (`Text`, `Items`, `Visible`, `Fill`) are **pure formulas**—you cannot run side effects (`Set`, `Patch`, `Navigate`) inside them.
  * *Event properties* (`OnSelect`, `OnVisible`, `OnChange`, `OnError`) are **imperative**—you chain actions with `;` (or `;;` in some locales).

---

## Module 04 Chapters

1. **[01 — Variables, Collections & Table Shaping](./01-variables-and-collections.md)**
   * `Set()` vs. `UpdateContext()` vs. `ClearCollect()` vs. `App.Formulas`
   * Updating & removing items in Collections (`UpdateIf`, `RemoveIf`)
   * Table shaping (`AddColumns`, `ShowColumns`, `DropColumns`, `GroupBy`, `Distinct`)
2. **[02 — Delegation Deep Dive (The #1 Bottleneck)](./02-delegation-deep-dive.md)**
   * What Delegation is & why the 500/2,000-row limit silently breaks apps
   * Dataverse vs. SharePoint vs. SQL Server delegation matrix
   * 5 proven workarounds for non-delegable queries
3. **[03 — Modern Power Fx: `With()`, `ForAll()`, UDFs, `ParseJSON` & Error Handling](./03-functional-powerfx-udfs-and-errors.md)**
   * `With()` for local scopes & eliminating duplicate calls
   * `ForAll()` functional iteration + `As` disambiguation
   * **User-Defined Functions (UDFs)** & **User-Defined Types (UDTs)** in `App.Formulas`
   * `ParseJSON()` and structured Error Handling (`IfError`, `App.OnError`)
4. **[04 — Hands-On Lab (25 Minutes)](./04-hands-on-lab.md)**
   * Build a delegable filterable screen using `With()`, a UDF, `ForAll()`, and `App.OnError`.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world questions on Delegation, `ForAll` vs. `Patch`, `With()`, UDFs, and state management.
