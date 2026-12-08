# 02 — Forms, Views, Subgrids, Charts & Dashboards

---

## 1. The 4 Types of Forms in Dataverse

When you open a table in Dataverse → **Forms**, you'll see 4 distinct form types. Every Model-Driven developer must know when to use each:

| Form Type | Where It Appears | Purpose & Best Practice |
| :--- | :--- | :--- |
| **Main Form** | Full-screen record editor when you click a row in a View | Primary editing experience. Organized into **Tabs** (top-level sections like *General*, *Approval*, *Audit*) → **Sections** (1, 2, or 3 columns) → **Fields / Subgrids**. |
| **Quick Create Form** | Slide-out right pane when clicking **`+`** in the top nav bar (or `+ New` from a Lookup) | Fast data entry with only **4–6 essential fields**. Must be enabled in Table → *Advanced options → Enable quick create forms*. |
| **Quick View Form** | Embedded **read-only** card *inside* a Child table's Main Form | Displays parent fields without duplicating data! *(Example: On a `Leave Request` form, show a Quick View of the selected `Department`'s `Manager` and `Budget Code`.)* |
| **Card Form** | Compact card layout used in **Mobile** views or **Subgrids** on narrow screens | Shows 3–4 key fields (Title, Status badge, Date) in a clean card. |

> 💡 **Senior Tip:** Never duplicate parent columns (like `Department Manager Email`) onto a child table (`Leave Request`) just to display them on the form—use a **Quick View Form** instead!

---

## 2. Subgrids (Showing Related Child Records on a Parent Form)

Suppose you open the **`Department`** Main Form (`Engineering`). You want to see a table of all **`Leave Requests`** belonging to `Engineering` right inside that form.
* In the Form Designer, click **+ Component → Grid → Subgrid**.
* Check **Show related records** (`Leave Requests (Department)`).
* Now users can view, sort, and `+ New Leave Request` directly from inside the `Department` record—and Dataverse automatically pre-fills the `Department` Lookup!

---

## 3. The 5 Types of Views (Saved Queries)

Views define **which columns**, **which filter criteria**, and **default sort order** appear in grids.

| View Type | Who Sees / Uses It | Key Detail |
| :--- | :--- | :--- |
| **Public View** | Appears in the View dropdown for all users (e.g., *Active Leave Requests*, *My Pending Requests*) | You can set one Public View as the **Default View**. |
| **Personal View** | Created by an individual end user using **Edit filters** → *Save as new view* | Stored per-user; can be shared with teammates. |
| **Quick Find View** | Controls what happens when a user types in the **Search box** above a grid | **Find columns** define which columns are searched (`WHERE col LIKE '%term%'`). *Performance trap: Keep Find columns to 3–5 indexed text fields!* |
| **Lookup View** | Appears when a user clicks a **Lookup** field on a form | Controls the 2–3 preview columns shown in the Lookup dropdown. |
| **Associated View** | Appears when viewing related child records under the **Related** tab | Auto-filtered to the parent record. |

> ⚠️ **Performance Trap:** Adding 15 columns (especially related Lookup columns or multi-line text) to a **Quick Find View** slows down grid searches dramatically across large tables!

---

## 4. Charts & Dashboards

* **Charts:** Created per table (Bar, Column, Pie, Funnel, Line). Interactive! Clicking a slice of a Pie Chart (e.g., `Status = Pending`) automatically filters the adjacent grid to show only Pending rows.
* **Dashboards:** Combine up to 6 Charts/Views/Web Resources on one landing page:
  * **Standard Dashboard:** Classic multi-tile overview.
  * **Interactive Experience Dashboard:** Modern filterable dashboard with Visual Filters (charts at the top) + Stream tiles—great for high-volume queues like Support Tickets.
