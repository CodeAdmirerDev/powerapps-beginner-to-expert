# Module 05 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** `Patch` vs. `SubmitForm`, `LookUp` vs. `Filter`, Polymorphic Lookups, ECS, `Relate`, File Uploads, and Offline Architecture

---

### 1. When would you choose `Patch()` over `SubmitForm()`, and why is `First(Filter(...))` an anti-pattern compared to `LookUp(...)`?
**Why it's asked:** Foundational Canvas App coding interview question at TCS, Infosys, and Accenture.

**Strong Answer:**
* **`SubmitForm()`** is fast for single-table Form controls with built-in DataCard validation, whereas **`Patch()`** is essential for custom responsive layouts, updating multiple tables in one action, bulk-inserting via `Patch(Table, ForAll(...))`, and capturing the returned saved record directly (`Set(varSaved, Patch(...))`).
* **`LookUp()`** stops on the first matching row and returns a single Record; **`Filter()`** retrieves an entire page of records before `First()` discards the rest—wasting bandwidth and latency.

---

### 2. Why should you NOT call `Refresh(DataSource)` immediately after `Patch()` or `SubmitForm()`?
**Why it's asked:** Checks whether a developer understands Power Apps client caching vs. unnecessary network round-trips.

**Strong Answer:**
* `Patch()` and `SubmitForm()` automatically update Power Apps' local data-source cache with the server response.
* Calling `Refresh()` immediately afterward triggers an unnecessary full re-query of every Gallery/Table bound to that source, hurting performance. Only call `Refresh()` when an *external* process (Power Automate flow, plugin, another user) modified data on the server.

---

### 3. How do you read a Polymorphic Lookup like `Owner` or `Customer` in Power Fx without compile errors?
**Why it's asked:** Tests Dataverse-specific Power Fx depth.

**Strong Answer:**
* Polymorphic lookups can reference multiple tables (`Customer` = `Account` or `Contact`; `Owner` = `User` or `Team`).
* Use **`IsType(ThisItem.Customer, Accounts)`** to check the runtime type, and **`AsType(ThisItem.Customer, Accounts).'Account Name'`** to safely cast and read table-specific columns.

---

### 4. What is Explicit Column Selection (ECS), and when can it accidentally be defeated?
**Why it's asked:** Senior performance tuning question (Microsoft, Deloitte).

**Strong Answer:**
* **ECS** automatically inspects your screen formulas and appends an OData `$select` clause so Dataverse only sends the columns actually used in the UI—cutting payload size dramatically on wide tables.
* It can be defeated if you copy an entire table into a collection (`ClearCollect(col, MyTable)`) or store `ThisItem` in a global variable without shaping it first with `ShowColumns()`, forcing Power Apps to fetch all columns.

---

### 5. How do you link and unlink records in a Dataverse `N:N` relationship from a Canvas App?
**Why it's asked:** Practical relational CRUD question.

**Strong Answer:**
* For a **Native `N:N`** relationship, use **`Relate(ParentRecord.ChildTable, ChildRecord)`** and **`Unrelate(ParentRecord.ChildTable, ChildRecord)`**—never `Patch()`.
* For a **Manual Intersect Table**, use standard **`Patch(IntersectTable, Defaults(IntersectTable), { Parent: ..., Child: ... })`** and `Remove()` to unlink.

---

### 6. Compare Dataverse Mobile Offline Profiles vs. `SaveData()` / `LoadData()`. Which would you architect for 1,000 field technicians?
**Why it's asked:** Enterprise mobile architecture question (Amazon, Accenture, TCS).

**Strong Answer:**
* Architect **Dataverse Mobile Offline Profiles**.
* **Why:** `SaveData()`/`LoadData()` require manual sync queues, have ~10–30 MB device limits, lack conflict resolution, and **only work in the Power Apps Mobile player** (not web browsers).
* **Dataverse Offline Profiles** automatically sync filtered subsets (`My Work Orders for next 7 days`) to an encrypted local SQLite store, keep standard `Filter`/`Patch` formulas working seamlessly offline, and handle background sync + conflict resolution out of the box.

---

### 7. What happens if you try to run `SaveData()` and `LoadData()` while testing your app in Chrome or Edge?
**Why it's asked:** Classic debugging gotcha!

**Strong Answer:**
* `SaveData()` and `LoadData()` are **not supported in desktop web browsers**—they only persist data inside the native **Power Apps Mobile App** (iOS, Android, Windows). In Studio/browser, you can test logic using `Connection.Connected` or wrap `SaveData` in `IfError()` so it doesn't crash web users.

---

### 8. How do you upload a photo or PDF from a Canvas App to SharePoint vs. Dataverse?
**Why it's asked:** Very common real-world requirement across Indian MNC projects.

**Strong Answer:**
* **Dataverse:** Use a **File** or **Image** column and `Patch()` directly—data is stored in cheaper Dataverse **File** (Azure Blob) capacity.
* **SharePoint:** You cannot `Patch()` SharePoint List attachments directly; either use a **Form control** (`SubmitForm()`) for list attachments, or convert the file/image via `JSON(..., JSONFormat.IncludeBinaryData)` and send it to a **Power Automate flow** to upload into a **SharePoint Document Library**.

---

### 9. How do you handle Optimistic Concurrency / prevent overwriting another user's changes during a `Patch()`?
**Why it's asked:** Data integrity question for multi-user enterprise apps (MAANG / banking).

**Strong Answer:**
* Dataverse uses **ETags** (`@odata.etag`) under the hood. When passing a stale record to `Patch()`, if another user modified it on the server, `IfError()` catches a **conflict error** (`ErrorKind.Conflict`).
* Handle it by calling `Refresh(Table)` inside the `IfError` fallback and prompting the user to review the latest values before overwriting.

---

### 10. You need to clear an existing Lookup value in Dataverse (set it back to empty/null) using `Patch()`. Why does `Patch(Table, Record, { Dept: Blank() })` sometimes fail if a legacy setting is off?
**Why it's asked:** Subtle Power Apps Studio setting trap.

**Strong Answer:**
* In older Canvas Apps, **Formula-level error management** (under *Settings → Updates / Retired*) was disabled by default, which caused Power Apps to ignore `Blank()` values inside `Patch()` instead of sending `null` to the server.
* Ensure **Formula-level error management** is **ON** (default in modern 2026 apps) so `Patch(Table, Record, { Dept: Blank() })` cleanly clears the Lookup in Dataverse.
