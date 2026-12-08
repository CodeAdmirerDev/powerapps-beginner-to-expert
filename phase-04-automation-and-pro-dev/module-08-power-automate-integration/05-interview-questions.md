# Module 08 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Power Apps V2, Infinite Trigger Loops, OData vs. FetchXML, `Scope` Error Handling, Child Flows, Concurrency & PPR Throttling

---

### 1. A Dataverse flow triggers on `Modified` and updates the same record—causing an infinite loop that throttles the tenant. How do you prevent this?
**Why it's asked:** The #1 real-world Power Automate production incident question across TCS, Infosys, Accenture, and Microsoft.

**Strong Answer:**
1. Set **Select columns** on the trigger to only the specific column(s) you care about (e.g., `ca_status`), and ensure the flow updates a *different* column (e.g., `ca_lastsyncedon`).
2. Use **Filter rows** (OData) on the trigger so it only fires on a specific state (e.g., `ca_status eq 100000001` = *Pending*) and updates it to *Approved* (`100000002`).
3. Add a **Trigger Condition** (`@not(equals(triggerOutputs()?['body/ca_updatedbyflow'], true))`) or check `Modified By` != Service Principal.

---

### 2. How do you return an array/table of 500 records from Power Automate back to a Canvas App without using a Premium HTTP Response action?
**Why it's asked:** Very common Canvas App + Flow integration pattern.

**Strong Answer:**
* Use **`Select`** in Power Automate to shape the data into a minimal JSON array, convert it to a string with `string(body('Select'))`, and return it via **`Respond to a PowerApp or flow`** as a **Text** output.
* In Power Apps, parse it cleanly with **`Table(ParseJSON(MyFlow.Run(...).jsonpayload))`** and map the typed fields inside `ForAll()`.

---

### 3. When would you use **FetchXML** instead of an **OData filter** in the Dataverse `List rows` action?
**Why it's asked:** Tests Dataverse querying depth.

**Strong Answer:**
* Use **OData** for simple, flat single-table filters and single-hop `$expand` lookups.
* Use **FetchXML** when you need **multi-table joins** (`link-entity` inner/left outer joins), **complex OR/AND groupings across related tables**, or **server-side aggregations** (`SUM`, `COUNT`, `AVG`, `GROUP BY` with `aggregate="true"`).

---

### 4. How do you implement structured Try-Catch-Finally error handling in Power Automate, and how do you capture the exact failing action's error message?
**Why it's asked:** Production reliability standard at MAANG & top consulting firms.

**Strong Answer:**
* Group main logic in a **`Scope` (`Try`)**, add a **`Scope` (`Catch`)** with **Configure run after** set to `has failed`, `is skipped`, `has timed out`, and optionally a **`Scope` (`Finally`)** set to run after *all* states.
* Inside `Catch`, call **`result('Try')`** and filter where `item()?['status']` equals `'Failed'` to extract the exact failing action name and `error.message` for logging or alerting.

---

### 5. Why is turning on **Concurrency Control** inside an `Apply to each` loop dangerous if you use `Set variable` or `Append to array variable`? What is the better alternative?
**Why it's asked:** Classic multi-threading / race-condition bug in Power Automate!

**Strong Answer:**
* Variables in Power Automate are **global to the flow run**. With `Concurrency > 1`, parallel loop iterations read and overwrite the same variable simultaneously—producing corrupted/missing data.
* **Better Alternative:** Replace `Apply to each` + `Append to array variable` with the **`Select`** and **`Filter array`** data operations, which transform arrays in a single lock-free server step in milliseconds (and consume only 1 PPR action instead of N!).

---

### 6. A Canvas App triggers an instant flow that writes to a restricted Dataverse/SharePoint table. End users get "Access Denied" when clicking the button. How do you fix it?
**Why it's asked:** Tests Run-Only User security & Connection References.

**Strong Answer:**
* By default, `Power Apps (V2)` flows run under the **invoking user's** connection.
* Open the Flow's **Run only users** settings and switch the restricted connector from *"Provided by run-only user"* to **"Use this connection (Service Account / Service Principal)"**—while keeping input validation in the flow so users can't abuse elevated access.

---

### 7. What are the prerequisites for using **Child Flows** in Power Automate?
**Why it's asked:** Modularity & Solution ALM check.

**Strong Answer:**
1. Both Parent and Child flows must live inside a **Solution**.
2. The Child flow must end with **`Respond to a PowerApp or flow`** (or HTTP Response).
3. The Child flow's **Run only users** connections must be explicitly bound to embedded connections (not *"Provided by run-only user"*).

---

### 8. Your `List rows` action only returns 5,000 records out of 25,000 in Dataverse. Why, and how do you retrieve all 25,000?
**Why it's asked:** Common scale/pagination question.

**Strong Answer:**
* `List rows` has a default page size of **5,000 rows**.
* Open the action's **Settings → Pagination → ON** and set the **Threshold** (up to `100,000`), **or** manually loop using `@odata.nextLink` / FetchXML `paging-cookie` for >100,000 rows.

---

### 9. What happens if a synchronous `Power Apps (V2)` flow takes 3 minutes to finish?
**Why it's asked:** Tests platform timeout limits.

**Strong Answer:**
* Power Apps synchronous calls to Power Automate hit a **120-second (2-minute) HTTP timeout** and throw a timeout error in the app—even though the flow continues running in the background.
* **Fix:** Place **`Respond to a PowerApp or flow`** *early* in the flow (returning `"Processing started"`) before the long-running work, or trigger the flow via a Dataverse status change (`Pending`) instead of a direct synchronous `.Run()` call.

---

### 10. How do you reduce Power Platform Requests (PPR) and prevent `429 Too Many Requests` throttling in high-volume flows?
**Why it's asked:** Enterprise cost & scalability question (Microsoft, Deloitte, Infosys).

**Strong Answer:**
1. Filter at the **Trigger** (`Select columns` + `Filter rows` + `Trigger conditions`).
2. Filter at **`List rows`** (`$filter`, `$select`, `$expand` instead of looping and calling `Get a row by ID` inside `Apply to each`!).
3. Replace `Apply to each` loops with **`Select`**, **`Filter array`**, and **`Join`**.
4. Use **Dataverse batching** (`$batch` / Changeset) or **Service Principal** app-user licenses for high-volume integration flows.
