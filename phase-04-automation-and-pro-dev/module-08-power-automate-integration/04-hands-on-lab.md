# 04 — Hands-On Lab: Approval Flow & Instant JSON Flow (25 Minutes)

Build two real-world flows inside your **Solution** at [make.powerapps.com](https://make.powerapps.com):

---

### Part 1: Automated Dataverse Approval Flow (With `Scope` Try-Catch)
1. In your Solution, click **+ New → Automation → Cloud flow → Automated**.
2. Name: `Leave Request - Manager Approval`.
3. Trigger: **Microsoft Dataverse — `When a row is added, modified or deleted`**:
   * **Change type:** `Added or Modified`
   * **Table name:** `Leave Requests`
   * **Scope:** `Organization`
   * **Select columns:** `ca_approvalstatus` *(prevents infinite loops!)*
   * **Filter rows:** `ca_approvalstatus eq 100000001` *(only fires when Pending!)*
4. Add a **Scope** named `Try`:
   * Inside `Try`, add **Approvals — `Start and wait for an approval`** (`Approve/Reject - First to respond`), Title: `Leave Approval: @{triggerOutputs()?['body/ca_name']}`, Assigned to: your trial admin email.
   * Add a **Condition**: `Outcome` is equal to `Approve`.
     * **If Yes:** Dataverse **`Update a row`** (`Leave Requests`, Row ID = `triggerOutputs()?['body/ca_leaverequestid']`, `Approval Status` = `Approved`).
     * **If No:** Dataverse **`Update a row`** (`Approval Status` = `Rejected`, `Rejection Reason` = `Responses Comments`).
5. Add a **Scope** named `Catch`:
   * Click `...` → **Configure run after** → uncheck *is successful*, check **has failed**, **is skipped**, **has timed out**.
   * Inside `Catch`, add **Send an email (V2)** (or **Compose** `result('Try')`) to notify yourself of the failure, followed by **Terminate** (`Failed`).
6. **Save** and test by changing a `Leave Request` row to `Pending`!

---

### Part 2: Instant `Power Apps (V2)` Flow Returning JSON Array
1. In your Solution, click **+ New → Automation → Cloud flow → Instant**.
2. Trigger: **`Power Apps (V2)`** → add Text input: `statusFilter`.
3. Add Dataverse **`List rows`** (`Leave Requests`):
   * **Select columns:** `ca_name,ca_totaldays`
   * **Filter rows:** `ca_approvalstatus eq @{triggerBody()['text']}`
4. Add Data Operation **`Select`**:
   * **From:** `outputs('List_rows')?['body/value']`
   * **Map:** `name` → `item()?['ca_name']`, `days` → `item()?['ca_totaldays']`
5. Add **`Respond to a PowerApp or flow`**:
   * Output Type: `Text`, Name: `jsonPayload`, Value: `@{string(body('Select'))}`
6. Connect this flow to a Canvas App button and parse it with `Table(ParseJSON(YourFlow.Run("100000002").jsonpayload))`!
