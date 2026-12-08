# Module 07 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Converged Apps, Custom Pages vs. Canvas Apps, Context Passing (`Param`, `GUID`), Modal Dialogs, Side Panes, and Performance

---

### 1. What is a Converged App in Power Platform, and why are Custom Pages preferred over legacy Embedded Canvas Apps?
**Why it's asked:** Tests modern (2024–2026) Model-Driven architecture knowledge.

**Strong Answer:**
* A **Converged App** combines the data-first speed of a **Model-Driven App** with targeted **Custom Pages** (Canvas-style screens) inside one unified app.
* **Custom Pages** are preferred over legacy *Embedded Canvas Apps on Forms* because Custom Pages use **Fluent UI v9 Modern Controls**, are **responsive by default**, load faster, can be hosted as Full Pages, Modal Dialogs, or Side Panes, and are packaged cleanly inside Solutions.

---

### 2. How do you pass the current record from a Model-Driven Form into a Custom Page Dialog, and how do you read it in Power Fx?
**Why it's asked:** Most common hands-on Custom Page interview question at TCS, Infosys, and Accenture.

**Strong Answer:**
* Pass `entityName` and `recordId` (stripped of curly braces `{}`) in `pageInput` via `Xrm.Navigation.navigateTo(pageInput, navigationOptions)`.
* Inside the Custom Page (`App.Formulas` or `App.OnStart`), read `Param("recordId")` and wrap it in **`GUID(...)`** before calling `LookUp()`, because `Param()` returns Text while Dataverse primary keys are GUIDs:
  ```powerfx
  LookUp('Leave Requests', 'Leave Request' = GUID(Param("recordId")))
  ```

---

### 3. After a user submits changes inside a Custom Page Modal Dialog and closes it with `Back()`, the underlying Model-Driven Form still shows old values. Why, and how do you fix it?
**Why it's asked:** Classic real-world Custom Page bug!

**Strong Answer:**
* The underlying Model-Driven Form caches its loaded record in memory and doesn't automatically re-query when a Custom Page dialog closes.
* **Fix:** In the JavaScript `Xrm.Navigation.navigateTo(pageInput, navigationOptions).then(...)` callback, call **`primaryControl.data.refresh(false)`** (for a Form) or **`primaryControl.refresh()`** (for a Grid) so the parent UI immediately reflects the updated Dataverse data.

---

### 4. When would you host a Custom Page as a **Side Pane** (`Xrm.App.sidePanes`) instead of a **Center Modal Dialog**?
**Why it's asked:** Evaluates UX/product design judgment (Microsoft, Deloitte).

**Strong Answer:**
* Use a **Modal Dialog** when the user must complete a blocking action before continuing (e.g., *"Enter Rejection Reason"*, *"Confirm Bulk Approval"*).
* Use a **Side Pane** when the user needs **side-by-side reference or assistance while continuing to edit the main record** on the left (e.g., an AI Copilot helper, policy checklist, or live calculator).

---

### 5. How do you navigate from inside a Custom Page back to a specific Dataverse record Form or Table View in the host Model-Driven App?
**Why it's asked:** Tests `Navigate()` differences between standalone Canvas Apps and Custom Pages.

**Strong Answer:**
* Use `Navigate(RecordVariable)` to open that record's Model-Driven Main Form, `Navigate('Table Name')` to open the table's default View, or `Back()` to close a Custom Page dialog/return to the previous page.

---

### 6. Why is the best practice "1 Screen per Custom Page" instead of building a 10-screen Custom Page inside a Model-Driven App?
**Why it's asked:** Performance & modularity question.

**Strong Answer:**
* Every screen added to a single Custom Page increases its bundle size and initial load time inside the Model-Driven App.
* Keeping Custom Pages **single-purpose (1 screen)** keeps them fast, modular, easier to link directly from Site Map subareas or specific Command Bar buttons, and avoids duplicating navigation inside a navigation shell that MDA already provides.

---

### 7. What happens to licensing when you add a Custom Page (connected to SharePoint or SQL) inside a Model-Driven App?
**Why it's asked:** Licensing clarity check.

**Strong Answer:**
* Model-Driven Apps already require **Power Apps Premium** (or **Per App** / **Pay-As-You-Go**) licensing. Adding a Custom Page does not add extra licensing tiers beyond the Model-Driven App's Premium license, and the Custom Page can freely use Dataverse and other Premium/Standard connectors.

---

### 8. Where do you find the `name` property required by `Xrm.Navigation.navigateTo({ pageType: "custom", name: "..." })`?
**Why it's asked:** Practical debugging check—people often pass the Display Name (`"Leave Reject Dialog"`) instead of the Logical Name (`"ca_leaverejectdialog_a1b2c"`).

**Strong Answer:**
* `pageInput.name` requires the Custom Page's **Logical Name** (e.g., `ca_leaverejectdialog_a1b2c` with publisher prefix and suffix), **not** its Display Name. You can find it in the **Solution** under the *Pages* / *Canvas apps* **Name** column.

---

### 9. Can a Custom Page use Classic Canvas controls, or is it restricted to Modern/Responsive design?
**Why it's asked:** Tests studio parity knowledge.

**Strong Answer:**
* Custom Pages default to **Modern Fluent UI controls** and **`Scale to fit = OFF`** (responsive by default) so they seamlessly match the Model-Driven App's Fluent UI look and work inside both Side Panes and Full Pages. Classic controls are hidden/discouraged except where specialized controls (like Classic Gallery or HTML Text) are needed.

---

### 10. How do you decide between building a **Custom Page** vs. a **PCF (Power Apps Component Framework) Control** inside a Model-Driven App?
**Why it's asked:** Senior/Architect differentiation question (MAANG / Accenture / Infosys).

**Strong Answer:**
* **Custom Page (Low-code / Power Fx):** Best for **page-level, dialog-level, or side-pane** custom experiences (dashboards, multi-step wizards, custom CRUD screens) built rapidly with Power Fx and Connectors.
* **PCF Control (Pro-code / TypeScript + React):** Best for **field-level or dataset/grid-level** reusable UI widgets embedded *directly inside* a Model-Driven Form field or View (e.g., a custom Star Rating input, Interactive Map, or Kanban Board bound to a Dataverse field/subgrid) with full npm/React ecosystem power.
