# 02 — Columns, Data Types & Smart Columns

> **Analogy:** Columns are the fields (attributes) of your Dataverse table. Picking the right data type upfront prevents painful data migrations later—because most column data types **cannot be changed** once created.

---

## 1. Standard Data Types You Will Use Every Day

### Text Columns
| Subtype | Max Length / Behavior | Use Case |
| :--- | :--- | :--- |
| **Single line of text** | Up to 4,000 chars (default 100) | Names, titles, short codes |
| **Text formats:** `Email`, `URL`, `Phone`, `Ticker` | Adds click-to-email (`mailto:`), clickable link, click-to-call | Contact info, website links |
| **Plain Text Area / Multiple lines of text** | Up to 1,048,576 chars (1 MB) | Descriptions, comments, notes |
| **Rich Text** | Stores HTML formatting | Formatted emails, knowledge base articles |
| **AutoNumber** | Auto-generates sequential strings (e.g., `INC-2026-0001`) | Ticket numbers, invoice IDs, employee IDs |

### Number & Currency Columns
| Type | Precision | Use Case |
| :--- | :--- | :--- |
| **Whole Number (`Integer`)** | Whole numbers (`-2B` to `+2B`) | Quantity, Age, Duration (in minutes) |
| **Decimal** | Exact precision up to **10** decimal places | Financial rates, percentages, exact weights |
| **Floating Point (`Float`)** | Approximate precision (up to 5 decimals) | Scientific measurements, coordinates |
| **Currency (`Money`)** | Automatically creates **two** columns: `Amount` + `Amount (Base)` | Invoices, salaries, budgets |

> 💡 **How Currency Works in Dataverse:**  
> Whenever you add a **Currency** column (e.g., `ca_salary`), Dataverse automatically adds a `Currency` lookup to the record and creates a hidden `ca_salary_base` column converted to your organization's base currency (e.g., USD). This makes multi-currency reporting automatic!

---

## 2. Date & Time Behavior (A Classic Senior Interview Trap!)

When creating a **Date and Time** column, look under **Advanced options → Time zone adjustment**. You must pick one of three behaviors:

| Behavior | How It Stores & Displays | When to Use It |
| :--- | :--- | :--- |
| **User Local** *(Default)* | Stored in **UTC** in the database. Automatically converted to **each viewer's local time zone** in the UI. | **Meeting times, Created On, Ticket timestamps** (where 2:00 PM IST should show as 8:30 AM UTC to a London user). |
| **Date Only** | Stored with no time-zone conversion (`00:00:00`). Shows the **exact same date** to everyone globally. | **Birthdays, Hire Dates, Holiday Dates, Invoice Dates** (a birthday on July 5 should NEVER shift to July 4 for a user in New York!). |
| **Time-Zone Independent** | Stored and displayed **as-is** with no time-zone math. | **Hotel check-in times, Flight local departure times** (if a hotel check-in is 3:00 PM local hotel time, everyone should see 3:00 PM). |

> ⚠️ **Gotcha:** You can change **User Local → Date Only / Time-Zone Independent**, but once set to **Date Only** or **Time-Zone Independent**, you **cannot** switch it back to User Local!

---

## 3. Choices (Option Sets): Global vs. Local

Instead of letting users type `"Approved"`, `"approved"`, or `"Apprved"` into a text box, use a **Choice** (dropdown) column.

* **Choice (Single-select)** vs. **Choices (Multi-select)**
* **Local Choice:** Created *inside* one specific table (e.g., `Ticket Priority` used only on `Support Ticket`).
* **Global Choice:** Created once at the **Solution/Environment** level and **reused** across multiple tables (e.g., `Approval Status`: *Draft, Pending, Approved, Rejected* shared across Leave Requests, Expense Reports, and Purchase Orders).
* **Under the hood:** Each choice item has a **Label** (e.g., `"Approved"`) and an integer **Value** (e.g., `100000002`). Always filter by the numeric/enum value in code/flows when possible, because Labels can be renamed or translated!

---

## 4. File & Image Columns

* **Image Column:** Stores thumbnails in Dataverse DB and full-resolution images in **File storage** (Azure Blob). A table can have one "Primary Image" (shown on record cards/headers).
* **File Column:** Stores documents/PDFs/attachments up to 128 MB per file in **File storage** (much cheaper than Database storage).

---

## 5. Smart Columns: Formula (Power Fx) vs. Calculated vs. Rollup

Dataverse gives you 3 ways to compute column values automatically without writing C# plugins or Power Automate flows:

| Feature | **Formula Column (Power Fx)** *(Modern 2026 Standard)* | **Calculated Column** *(Legacy)* | **Rollup Column** |
| :--- | :--- | :--- | :--- |
| **What it does** | Computes values using **Excel-like Power Fx** (`Price * Qty`, `DateDiff(...)`, `If(...)`, string manipulation) | Computes values using a limited visual rule editor | **Aggregates child records** (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`) across a `1:N` relationship |
| **When it runs** | **Real-time (synchronous)** on read/query | **Real-time (synchronous)** on read/query | **Asynchronous** (scheduled system job runs every **1 hour** by default, or manual recalculate button) |
| **Can reference Parent (`N:1`)?** | Yes (`Parent.Name`) | Yes | No (it aggregates *Children* into *Parent*) |
| **Can aggregate Children (`1:N`)?** | No | No | **Yes!** (e.g., Total Order Amount = Sum of Order Line Items) |
| **Filterable / Sortable?** | Yes (supports delegation in Canvas Apps!) | Yes (with limits) | Yes (uses the last calculated stored value) |

### Example: When to Use Which
* **Formula Column:** `TotalPrice = UnitPrice * Quantity` or `FullName = Concatenate(FirstName, " ", LastName)` or `DaysRemaining = DateDiff(Today(), DueDate, TimeUnit.Days)`.
* **Rollup Column:** On an `Account` table, `Total Open Opportunities = SUM(Opportunities.EstimatedValue WHERE Status = Open)`.
* **Calculated Column:** Only use if you need legacy compatibility; for new development in 2026, **prefer Formula (Power Fx) columns**—they are far more expressive.

---

## Key Takeaways
1. Always set **Date Only** for birthdays/hire dates so time zones never shift the date by 1 day.
2. Use **Global Choices** for reusable statuses (`Active`, `Pending`, `Approved`) across tables.
3. Use **Formula (Power Fx)** columns for same-row/parent math and **Rollup** columns for aggregating child rows (`1:N`).
