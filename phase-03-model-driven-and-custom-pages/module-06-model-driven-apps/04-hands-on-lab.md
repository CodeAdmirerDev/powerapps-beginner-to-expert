# 04 — Hands-On Lab: Build an Enterprise Model-Driven App (25 Minutes)

Use the **`Department`** and **`Leave Request`** Dataverse tables from Module 02 to build a full Model-Driven App!

---

### Step 1: Customize the `Leave Request` Main Form & Views
1. Open [make.powerapps.com](https://make.powerapps.com) → **Tables** → **`Leave Request`** → **Forms** → open the **Main Form** (`Information`).
2. Organize the form into **2 Columns**:
   * Left column: `Request Name` (read-only AutoNumber), `Department`, `Start Date`, `End Date`, `Total Days` (read-only Formula).
   * Right column: `Approval Status`, `Rejection Reason`, `Owner`.
3. Add a **Quick View** component (optional): if `Department` has a `Manager` or `Location` field, insert **Quick View** → select `Department` lookup.
4. Click **Save and publish**.
5. Open **Views** → edit **Active Leave Requests** to display: `Request Name`, `Department`, `Start Date`, `End Date`, `Total Days`, `Approval Status`. **Save and publish**.

---

### Step 2: Add a Subgrid on `Department`
1. Open **`Department`** → **Forms** → **Main Form**.
2. Insert **Subgrid** → check **Show related records** → select **`Leave Requests (Department)`**.
3. **Save and publish**.

---

### Step 3: Create the Model-Driven App
1. Go to **Apps** (or inside your **Solution**) → **+ New → App → Model-driven app**.
2. Name it **`HR Leave Portal`** → **Create**.
3. Click **+ Add page → Dataverse table**:
   * Select **`Leave Request`** and **`Department`** → **Add**.
4. In the left Navigation pane, rename the Group to **`Leave Operations`**.
5. Click **Save** → **Publish**.

---

### Step 4: Add a Power Fx "Quick Approve" Command Bar Button
1. In the Modern App Designer, hover over **`Leave Request`** in the left Navigation → click **`...` → Edit command bar**.
2. Choose **Main form** → **Edit**.
3. Click **+ New → Command** (choose **Power Fx**).
4. Set:
   * **Label:** `Quick Approve`
   * **Icon:** Checkmark
   * **`OnSelect`:**
     ```powerfx
     Patch(
         'Leave Requests',
         Self.Selected.Item,
         { 'Approval Status': 'Approval Status (Leave Requests)'.Approved }
     );
     Notify("Approved!", NotificationType.Success)
     ```
   * **`Visible`:**
     ```powerfx
     Self.Selected.Item.'Approval Status' = 'Approval Status (Leave Requests)'.Pending
     ```
5. Click **Save and Publish** → click **Play** on your Model-Driven App and test creating a Pending Leave Request and clicking **Quick Approve**!

---

### Step 5: (Bonus) Add a 3-Stage Business Process Flow
1. Go to **Power Automate** (`make.powerautomate.com`) or Solution → **+ New → Automation → Process → Business process flow**.
2. Name: `Leave Approval Process`, Table: `Leave Request`.
3. Create 3 Stages:
   * **Stage 1 (`Submit Request`):** Steps = `Department`, `Start Date`, `End Date` (mark Required!).
   * **Stage 2 (`Manager Review`):** Step = `Approval Status`.
   * **Stage 3 (`Completed`):** Step = `Owner`.
4. **Save** and **Activate**! Refresh your `HR Leave Portal` app and open a Leave Request to see the chevron bar at the top!
