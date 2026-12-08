# Module 10 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** PCF (TypeScript/React), Dataverse Plugin Pipeline, Pre/Post Images, `IPlugin` Thread Safety, `Depth`, `formContext`, and OData Web API

---

### 1. Explain the 4 stages of the Dataverse Plug-in Event Execution Pipeline. When should you register a plugin in Stage 20 vs. Stage 40?
**Why it's asked:** The #1 C# Dataverse Pro-Dev interview question at Microsoft, TCS, Infosys, and Accenture.

**Strong Answer:**
* **Stage 10 (Pre-Validation):** Runs **outside** the SQL transaction; ideal for fast input/security validation before starting a DB lock.
* **Stage 20 (Pre-Operation):** Runs **inside** the SQL transaction *before* the core write. Ideal for modifying fields on the **current `Target` record**—because you don't need an extra `service.Update()` call!
* **Stage 30 (Main Operation):** Core Dataverse platform DB write (internal).
* **Stage 40 (Post-Operation):** Runs *after* the DB write (can be Sync inside the transaction, or Async after commit). Ideal for creating/updating **related child records** or calling external webhooks.

---

### 2. Why should you NEVER store request-specific data (like `IOrganizationService` or `Target` entity) in class-level fields of an `IPlugin` class?
**Why it's asked:** Classic .NET concurrency / thread-safety trap!

**Strong Answer:**
* Dataverse **caches and reuses a single instance** of your `IPlugin` class across multiple concurrent user requests for performance.
* Any class-level mutable field is **not thread-safe** and will leak or corrupt data between different users' transactions. Always keep `IPlugin` implementations **100% stateless** (local variables inside `Execute()` only).

---

### 3. On an `Update` plugin, why is `Target` missing columns that weren't modified—and how do you read their existing values without an extra `service.Retrieve()` call?
**Why it's asked:** Tests Pre-Image / Post-Image mastery.

**Strong Answer:**
* For efficiency, Dataverse's `Target` entity on an `Update` message **only contains the dirty (changed) attributes**.
* Register a **Pre-Image** (snapshot *before* the DB write) or **Post-Image** (snapshot *after* the DB write) on the plugin step so Dataverse passes those columns automatically in `context.PreEntityImages`—saving an expensive network/SQL `Retrieve()` call.

---

### 4. How do you prevent an infinite loop in a Post-Operation `Update` plugin that updates the same record?
**Why it's asked:** Production stability check.

**Strong Answer:**
1. Check **`if (context.Depth > 1) return;`** (being careful if a legitimate upstream plugin/flow triggered it with `Depth == 2`, in which case use `FilteringAttributes` + checking `Target.Contains(...)`).
2. Set **Filtering Attributes** on the plugin step so it only fires when specific columns change, and update a *different* column.
3. Ideally, if you are modifying fields on the *same* record, move the logic to **Stage 20 (Pre-Operation)** and mutate `Target` directly—zero extra `Update()` call and zero recursion!

---

### 5. What is a **Virtual Control** (`--framework react`) in PCF, and why is it preferred over Standard React PCF controls?
**Why it's asked:** Tests modern 2025–2026 PCF architecture.

**Strong Answer:**
* Standard React PCF controls bundle their own copy of React and Fluent UI inside every control's `bundle.js`, bloating solution size and load time.
* **Virtual Controls** (`--framework react`) share the **host Power Apps platform's React & Fluent UI runtime**, resulting in dramatically smaller bundles, faster rendering, and automatic theme/version alignment.

---

### 6. Explain the 4 lifecycle methods of a PCF control (`init`, `updateView`, `getOutputs`, `destroy`) and how data flows back to Power Apps.
**Why it's asked:** Core PCF implementation question.

**Strong Answer:**
* **`init()`:** Runs once on mount; stores `notifyOutputChanged`.
* **`updateView()`:** Runs whenever bound inputs, container size, or state change; renders/returns the React tree.
* **`getOutputs()`:** Triggered by Power Apps right after your control calls `notifyOutputChanged()`; returns the updated bound property object back to the Form/Canvas App.
* **`destroy()`:** Cleans up listeners/timers on unmount.

---

### 7. Why is `Xrm.Page` deprecated in Model-Driven Form Scripting, and what replaces it?
**Why it's asked:** Checks modern Client API fluency.

**Strong Answer:**
* `Xrm.Page` relied on a global static namespace that broke when multiple forms or dialogs were open simultaneously.
* It is replaced by **`executionContext.getFormContext()`** (checking *"Pass execution context as first parameter"* in the Form event handler).

---

### 8. How do you set a Lookup column when creating or updating a record via the Dataverse OData v4 Web API?
**Why it's asked:** Practical REST integration question.

**Strong Answer:**
* Use the **`@odata.bind`** annotation with the **navigation property name** (case-sensitive!) and the **entity set plural name + GUID**:
  ```json
  "ca_Department@odata.bind": "/ca_departments(00000000-0000-0000-0000-000000000001)"
  ```

---

### 9. When would you choose a **Low-Code Plug-in (Power Fx)** vs. a **C# `.NET` Plug-in** vs. a **Power Automate Flow**?
**Why it's asked:** Modern 2026 architectural trade-off question.

**Strong Answer:**
* **C# `.NET` Plug-in:** Complex synchronous server-side transactions, heavy parsing/math, Pre-Operation `Target` mutation, or third-party NuGet/SDK logic.
* **Low-Code Plug-in (Power Fx):** Simple synchronous server-side validation/data logic or instant Dataverse actions without Visual Studio/C# overhead.
* **Power Automate Flow:** Asynchronous multi-system orchestration, long-running human approvals, and 1,000+ connectors.

---

### 10. How do you unpack a Dataverse Solution into Git-friendly source files using `pac` CLI?
**Why it's asked:** Bridges Module 10 into Module 13 (ALM & CI/CD).

**Strong Answer:**
* Export the unmanaged solution with **`pac solution export`** and unpack it with **`pac solution unpack --zipfile MySolution.zip --folder ./src`** (or `pac solution clone` to initialize a `.cdsproj` directly), which extracts XML/Power Fx/PCF source files so teams can do proper Git PR reviews and merge diffs.
