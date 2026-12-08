# Module 05 — Data Operations & Offline Capabilities

> **Goal:** Master reading, writing, relating, and deleting data in Canvas Apps (`LookUp`, `Filter`, `Patch`, `SubmitForm`, `Relate`), handle Images/Files cleanly, and design **Offline-Capable** mobile apps using both **Dataverse Mobile Offline Profiles** and **`SaveData` / `LoadData`**.

---

## Mental Model for a 10-Year Developer

In a traditional REST/SQL app, you write `GET /items/:id`, `POST /items`, `PATCH /items/:id`, and `DELETE /items/:id`.
In Power Apps, those map directly to Power Fx data functions:

| HTTP / SQL Equivalent | Power Fx Function | What It Returns / Does |
| :--- | :--- | :--- |
| `SELECT TOP 1 * WHERE ...` | **`LookUp(Table, Condition)`** | Returns a **single Record** (first match) or `Blank()`. |
| `SELECT * WHERE ...` | **`Filter(Table, Condition)`** | Returns a **Table** of matching records (even if 0 or 1 match). |
| `INSERT` / `UPDATE` / `BULK` | **`Patch(Table, BaseRecord, Updates)`** | Creates or updates record(s) and **returns the saved Record**! |
| Form `SAVE` | **`SubmitForm(FormName)`** | Validates and saves a Modern/Classic **Form** control. |
| `INSERT` into `N:N` join | **`Relate(Parent.ChildRel, Child)`** | Links two records across a `1:N` or `N:N` relationship. |
| `DELETE` | **`Remove(Table, Record)`** / **`RemoveIf(...)`** | Deletes record(s) from the data source. |

---

## Module 05 Chapters

1. **[01 — Reading & Querying Data (`LookUp`, `Filter`, Polymorphic Lookups & ECS)](./01-reading-and-querying-data.md)**
   * `LookUp` vs. `Filter` vs. `First(Filter(...))`
   * Reading Dataverse Lookups, Choices, and Polymorphic Lookups (`IsType`, `AsType`)
   * Explicit Column Selection (ECS) for blazing-fast app performance
2. **[02 — Writing Data (`Patch` vs. `SubmitForm`, `Relate`, `Remove`)](./02-writing-data-patch-vs-forms.md)**
   * `SubmitForm()` vs. `Patch()`—when to use which
   * Creating, Updating, and Bulk-Patching Dataverse Lookups & Choices
   * `Relate()` & `Unrelate()`, `Remove()` & `RemoveIf()`, `Refresh()`
3. **[03 — Files, Images & Offline Capabilities](./03-files-images-and-offline.md)**
   * Handling Camera/Images & File attachments (Dataverse File columns vs. SharePoint)
   * **Dataverse Mobile Offline Profiles** (Enterprise automatic sync)
   * **Classic `SaveData()` / `LoadData()`** + `Connection.Connected` pattern
4. **[04 — Hands-On Lab (25 Minutes)](./04-hands-on-lab.md)**
   * Build a Master-Detail CRUD & Offline-ready screen using `Patch()`, `LookUp()`, `Connection.Connected`, and `SaveData()`/`LoadData()`.
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world questions on `Patch` vs. `SubmitForm`, `N+1` queries, Polymorphic lookups, Offline sync, and File storage.
