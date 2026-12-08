# Module 04 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Delegation, State Management, `With()`, `ForAll()` vs. Bulk `Patch()`, User-Defined Functions, `ParseJSON()`, and Error Handling

---

### 1. Explain Delegation in Power Apps. Why is increasing the Data Row Limit from 500 to 2,000 NOT a real solution?
**Why it's asked:** The #1 Canvas App interview question across every company (TCS, Infosys, Accenture, Microsoft).

**Strong Answer:**
* **Delegation** means Power Apps pushes `Filter`, `Sort`, and `Search` queries down to the **server** (Dataverse, SQL, SharePoint) so the server processes all rows and returns only matching pages.
* When a formula is **non-delegable**, Power Apps downloads only the first **500 rows** (default Data Row Limit) into the client and filters locally—**silently ignoring** rows 501+.
* Increasing the limit to `2,000` still silently drops row `2,001+` and degrades mobile/browser memory and startup performance. The real fix is rewriting formulas to use delegable operators, pre-filtering with `With()`, or offloading to Dataverse Views / Power Automate FetchXML.

---

### 2. Why is `Search(SharePointList, txt.Text, "Title")` non-delegable, while `StartsWith()` is delegable—and how do you handle "contains" search on a 20,000-row SharePoint list?
**Why it's asked:** Classic SharePoint + Power Apps real-world bottleneck question.

**Strong Answer:**
* SharePoint's REST/OData API does not support delegable substring `contains` (`Search()` or `in`) queries in Power Apps, whereas `StartsWith()` maps cleanly to SharePoint's indexed `startswith` filter.
* **Workaround for 20,000+ rows:**
  1. **Pre-filter with `With()`:** Apply delegable filters first (e.g., `Department` + `Created >= DateAdd(Today(), -90, TimeUnit.Days)`) to shrink the result set below `500–2,000` rows, then apply `Search()` in-memory on that subset.
  2. **Or** call a **Power Automate flow** using SharePoint Search API / Graph API.
  3. **Or** migrate the table to **Dataverse**, where `Search()` *is* delegable!

---

### 3. Why is `Patch(Table, ForAll(colItems, { ... }))` dramatically faster than `ForAll(colItems, Patch(Table, Defaults(Table), { ... }))`?
**Why it's asked:** Senior performance & network-optimization question.

**Strong Answer:**
* `ForAll(colItems, Patch(...))` executes **N sequential/individual HTTP API calls** (100 rows = 100 round-trips, which can take 20–40 seconds and hit throttling).
* Passing `ForAll(...)` as the **second argument to `Patch()`** builds a single table payload in memory and sends **one batched request** to the data source—often 10×–20× faster.

---

### 4. Why can't you call `Set()` or `UpdateContext()` inside a `ForAll()` loop, and how do you disambiguate column names in nested `ForAll()`?
**Why it's asked:** Tests functional Power Fx understanding vs. imperative habits.

**Strong Answer:**
* `ForAll()` is a **functional** operator (like `map`) whose iterations are independent and may execute out of order or in parallel—so mutating shared state (`Set`/`UpdateContext`) is disallowed by design.
* To avoid ambiguity when the inner and outer tables share column names (like `ID` or `Title`), use the **`As` operator**:
  `ForAll(colOrders As ord, LookUp(Customers, ID = ord.CustomerId))`.

---

### 5. Compare `Set()`, `UpdateContext()`, `ClearCollect()`, and `App.Formulas`. When should you choose each?
**Why it's asked:** Evaluates clean state management and maintainability.

**Strong Answer:**
* **`App.Formulas` (Named Formulas):** Immutable, lazy-evaluated global constants/derived data (user profile, roles, config). **Preferred default.**
* **`Set()` (Global Variable):** Mutable app-wide state (e.g., selected record ID across screens).
* **`UpdateContext()` (Context Variable):** Mutable **screen-scoped** UI state (modal open/close, loading spinner)—keeps screens decoupled.
* **`ClearCollect()` (Collection):** In-memory mutable table for staging multi-row edits (carts) or caching small lookup lists.

---

### 6. How does `With()` improve both performance and delegation in Canvas Apps?
**Why it's asked:** Tests clean, modern Power Fx coding patterns.

**Strong Answer:**
* **Performance:** Evaluates an expression (like a `LookUp()` or API call) **once**, binds it to a local alias, and reuses it multiple times in the formula—preventing redundant N+1 network calls.
* **Delegation:** Pre-evaluates non-delegable expressions (like `DateAdd(Today(), -30, TimeUnit.Days)` or `User().Email`) into a scalar value *before* passing it to `Filter()`, keeping the `Filter()` itself delegable.

---

### 7. What are User-Defined Functions (UDFs) in Power Fx, and what problem do they solve?
**Why it's asked:** Tests 2025–2026 modern Power Fx fluency.

**Strong Answer:**
* **UDFs** (declared in `App.Formulas` with typed parameters and return types) allow developers to define reusable business logic once (e.g., tax/SLA calculations, formatting) and call it across any screen.
* Before UDFs, teams had to duplicate formulas across screens or use fragile "hidden Toggle/Button `OnSelect`" hacks.

---

### 8. How do you safely consume an untyped JSON string returned from a Power Automate flow or REST API in Power Fx?
**Why it's asked:** Common integration question (Infosys, Accenture, Amazon).

**Strong Answer:**
* Use **`ParseJSON(jsonText)`**, which returns a `Dynamic` object, and explicitly cast each field using typed constructors (`Text()`, `Value()`, `Boolean()`, `DateTimeValue()`, `Table()`), or pass a **User-Defined Type (UDT)** as the second argument `ParseJSON(jsonText, MyType)` for compile-time schema safety.
* Always wrap with `IfError()` in case the JSON is malformed or missing fields.

---

### 9. How do you implement structured error handling at both the action level and app level in Canvas Apps?
**Why it's asked:** Production reliability question.

**Strong Answer:**
* **Action-level:** Wrap `Patch()`, `SubmitForm()`, or Flow calls in **`IfError(action, fallbackOnError, onSuccess)`**, inspecting `FirstError.Message` / `AllErrors` to show user-friendly `Notify()` messages and prevent navigation on failure.
* **App-level:** Implement **`App.OnError`** to catch any unhandled errors globally and log them via `Trace()` to **Azure Application Insights** (or a Dataverse error log table).

---

### 10. How do you prevent a user from double-clicking a "Submit" button and creating duplicate records in Dataverse?
**Why it's asked:** Classic real-world UI/state race-condition question.

**Strong Answer:**
* Use a local context variable (`locIsSubmitting`) initialized to `false`:
  1. Bind `btnSubmit.DisplayMode` (or `Disabled`) to `If(locIsSubmitting, DisplayMode.Disabled, DisplayMode.Edit)`.
  2. In `OnSelect`: immediately call `UpdateContext({ locIsSubmitting: true })`, wrap the `Patch()` / `SubmitForm()` in `IfError(...)`, and reset `UpdateContext({ locIsSubmitting: false })` at the end (both on error and success).
