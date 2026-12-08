# Module 06 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Model-Driven Apps, Form Types, Views & Quick Find Performance, Subgrids, Business Process Flows, and Power Fx Command Bar

---

### 1. Explain the 4 Form types in Model-Driven Apps and give a real-world use case for each.
**Why it's asked:** Standard foundational MDA question at TCS, Infosys, Accenture, and Wipro.

**Strong Answer:**
* **Main Form:** Primary full-page record editor with Tabs, Sections, and Subgrids.
* **Quick Create Form:** Slide-out right pane from the `+` button with 4–6 minimal fields for rapid data entry.
* **Quick View Form:** Read-only embedded card on a *child* form that displays *parent* fields (e.g., showing `Account Phone & City` on a `Case` form without duplicating columns).
* **Card Form:** Compact 3–4 field layout used on mobile views and narrow subgrids.

---

### 2. How do you display related child records on a parent form without writing any code?
**Why it's asked:** Checks basic MDA data-modeling & UI fluency.

**Strong Answer:**
* Add a **Subgrid** component onto the Parent table's **Main Form** and enable **"Show related records"** pointing to the `1:N` (or `N:N`) relationship. Clicking `+ New` inside the Subgrid automatically pre-populates the Parent Lookup on the new child record.

---

### 3. Users complain that searching in a Model-Driven App grid is extremely slow. You inspect the table's Quick Find View and see 18 Find Columns including multi-line text and related lookups. What's wrong and how do you fix it?
**Why it's asked:** Classic enterprise performance debugging question (Microsoft, Deloitte, Infosys).

**Strong Answer:**
* The **Quick Find View's "Find columns"** control the SQL `LIKE '%term%'` / full-text search query executed whenever a user types in the grid search box.
* Having 18 columns (especially multi-line text or cross-table lookups) forces expensive table scans/joins.
* **Fix:** Trim **Find columns** down to **3–5 essential, indexed single-line text/number columns** (e.g., `Name`, `Ticket ID`, `Email`), and enable **Dataverse Search** (relevance search) at the environment level for fast indexed full-text search.

---

### 4. You created and activated a Business Process Flow (BPF), added it to your Model-Driven App, and admins can see it—but regular end users CANNOT see the BPF bar. Why?
**Why it's asked:** Classic real-world security trap tested in senior MDA interviews!

**Strong Answer:**
* Every Business Process Flow creates its **own dedicated Dataverse table** behind the scenes.
* Even if users have Read/Write access to the main table (e.g., `Leave Request`), they will **not** see the BPF chevron bar unless their **Security Role** also grants **Read, Write, Append, and Append To** permissions on that **BPF table** (under the *Business Process Flows* tab in Security Roles)!

---

### 5. How do you enforce that a user cannot move a Business Process Flow from Stage 1 to Stage 2 until specific fields are filled?
**Why it's asked:** Tests practical BPF configuration.

**Strong Answer:**
* Add those columns as **Data Steps** inside Stage 1 of the BPF and mark them **Required** inside the BPF designer. Even if the fields aren't globally required at the table level, the BPF blocks clicking **Next Stage** until they contain values.

---

### 6. Compare Power Fx Command Bar Designer vs. Legacy Ribbon Workbench + JavaScript. When would you still use each?
**Why it's asked:** Evaluates whether you know modern 2026 MDA extensibility vs. legacy Dynamics 365 patterns.

**Strong Answer:**
* **Power Fx Command Bar Designer (Default in 2026):** Built natively into Make Power Apps, uses declarative Power Fx (`Self.Selected.Item`, `Self.Selected.AllItems`, `Patch()`, `Notify()`), requires no third-party tools or XML editing, and packages cleanly in Solutions.
* **Ribbon Workbench + JS:** Still needed for heavily customizing out-of-the-box system ribbon buttons, complex legacy `EnableRule` / `DisplayRule` XML, or opening legacy HTML web resources / custom `formContext` DOM manipulations.

---

### 7. What is the difference between a Public View, Personal View, Associated View, and Lookup View?
**Why it's asked:** Tests core MDA metadata literacy.

**Strong Answer:**
* **Public View:** Shared system views visible to all users in the grid dropdown.
* **Personal View:** User-created custom filtered views (can be shared with specific peers).
* **Associated View:** Auto-filtered view shown when navigating to a record's **Related** tab.
* **Lookup View:** Controls which 2–3 preview columns appear inside a Lookup dropdown on a form.

---

### 8. How can you make a Model-Driven App show a sleek, custom wizard or multi-step visual UI for one specific screen without abandoning the Model-Driven App?
**Why it's asked:** Bridges Module 06 to Module 07 (Converged Apps).

**Strong Answer:**
* Add a **Custom Page** (a Canvas-style page inside the Model-Driven App) via the Modern App Designer—either as a full page in the left Site Map, a **Modal Dialog**, or a **Side Pane** opened from a Command Bar button!

---

### 9. In a Model-Driven App, what is the difference between **Save** and **Publish**—and why does "Publish All Customizations" matter before exporting a Solution?
**Why it's asked:** Prevents a classic deployment/testing mistake.

**Strong Answer:**
* **Save** stores your draft metadata changes (Forms, Views, App Designer) in an unpublished draft state; end users still see the old version.
* **Publish** compiles and pushes those changes live to end users. Always **Publish All Customizations** before exporting an Unmanaged Solution, or your exported zip may contain stale metadata.

---

### 10. Can a Model-Driven App be built directly on top of SharePoint Lists or Azure SQL without Dataverse?
**Why it's asked:** Tests fundamental platform boundaries.

**Strong Answer:**
* **No—directly, Model-Driven Apps require Microsoft Dataverse.**
* However, if your data lives in Azure SQL or SharePoint and you don't want to copy it into Dataverse, you can expose it as a **Dataverse Virtual Table** and then build a Model-Driven App on top of that Virtual Table (keeping in mind Virtual Table limitations like no offline sync or Dataverse auditing).
