# 04 — Hands-On Lab: Security Role, Column Security & Monitor (25 Minutes)

Practice Dataverse security and Canvas performance profiling in your `Dev - Learning` / Trial environment:

---

### Part 1: Create a Custom Security Role (`Employee Self-Service`)
1. Open [admin.powerplatform.microsoft.com](https://admin.powerplatform.microsoft.com) → **Environments** → select your environment → **Settings → Users + permissions → Security roles**.
2. Click **+ New role**, name it **`Employee Self-Service`**.
3. Under **Custom Entities / Tables**, find **`Leave Request`** and set:
   * **Create:** `User` (Quarter pie)
   * **Read:** `User` (Quarter pie — employees only see their own requests!)
   * **Write:** `User`
   * **Delete:** `None`
   * **Append:** `User` *(so they can attach a Department Lookup to their Leave Request!)*
4. Find **`Department`** and set:
   * **Read:** `Organization` (Full circle)
   * **Append To:** `Organization` *(so Leave Requests can point TO any Department!)*
5. Find your **Business Process Flow** table (`Leave Approval Process`) under *Business Process Flows* tab and grant **Read / Write / Append / Append To = Organization**.
6. Click **Save**.

---

### Part 2: Apply Column-Level Security (FLS)
1. Go to [make.powerapps.com](https://make.powerapps.com) → **Tables → `Leave Request` → Columns** → edit `Rejection Reason` (or a new `HR Internal Notes` column).
2. Expand **Advanced options** → check **Enable column security** → **Save**.
3. In **Power Platform Admin Center → Settings → Users + permissions → Column security profiles** → **+ New profile** (`HR Confidential`).
4. Under **Column permissions**, set `HR Internal Notes` → **Read = Allowed, Update = Allowed, Create = Allowed** for HR Admins (while regular employees have **Not Allowed**).

---

### Part 3: Profile Your Canvas App with Monitor
1. Open your Canvas App in Studio → left sidebar **Advanced tools** (wrench icon) → **Open monitor**.
2. Click **Play published app** (or preview in Studio) and type in your Search box / click a Gallery item.
3. Return to the **Monitor** tab and inspect:
   * Each **`getRows`** event's **Duration (ms)** and **Response Size**.
   * Expand the **Response** JSON to verify **Explicit Column Selection (`$select`)** only fetched the columns your screen actually uses!
