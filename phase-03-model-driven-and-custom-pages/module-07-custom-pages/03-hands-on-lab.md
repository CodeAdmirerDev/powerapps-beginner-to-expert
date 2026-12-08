# 03 — Hands-On Lab: Embed a Custom Page in Your Model-Driven App (20 Minutes)

Add a sleek Canvas-style **Executive Dashboard / Quick Leave Summary** Custom Page inside your `HR Leave Portal` Model-Driven App from Module 06.

---

### Step 1: Create the Custom Page
1. Open [make.powerapps.com](https://make.powerapps.com) → **Solutions** → open your Solution.
2. Click **+ New → App → Page** (or **Custom page**).
3. Name it **`Leave Overview Dashboard`** and click **Create**.
4. Notice `Scale to fit` is already **OFF**—it's responsive by default!

---

### Step 2: Build a Responsive KPI Summary UI
1. Insert a **Vertical Container** (`conRoot`, `Width = Parent.Width`, `Height = Parent.Height`, `Padding = 24`, `Gap = 20`).
2. Add a **Modern Text** heading:
   ```powerfx
   "Welcome back, " & User().FullName
   ```
3. Add a **Horizontal Container** (`conKPIs`, `Wrap = ON`, `Gap = 16`, `Flexible height = OFF`, `Height = 130`).
4. Inside `conKPIs`, add **3 KPI Cards** (Vertical Containers with `LayoutMinWidth = 220`, `Fill = RGBA(243, 246, 250, 1)`, `BorderRadius = 8`, `Padding = 16`):
   * **Card 1 — Total Requests:**
     ```powerfx
     CountRows('Leave Requests')
     ```
   * **Card 2 — Pending Approval:**
     ```powerfx
     CountRows(Filter('Leave Requests', 'Approval Status' = 'Approval Status (Leave Requests)'.Pending))
     ```
   * **Card 3 — Approved:**
     ```powerfx
     CountRows(Filter('Leave Requests', 'Approval Status' = 'Approval Status (Leave Requests)'.Approved))
     ```
5. Add a **Modern Button** (`"View All Leave Requests"`) with `OnSelect`:
   ```powerfx
   Navigate('Leave Requests')
   ```
6. **Save** and **Publish** the Custom Page, then close its designer tab.

---

### Step 3: Add the Custom Page to `HR Leave Portal`
1. Edit your **`HR Leave Portal`** Model-Driven App in the Modern App Designer.
2. Click **+ Add page → Custom page** → select **Use an existing custom page** → pick **`Leave Overview Dashboard`** → check **Show in navigation** → **Add**.
3. Drag **`Leave Overview Dashboard`** to the top of your **Leave Operations** navigation group so it's the landing page!
4. **Save** and **Publish** the Model-Driven App → click **Play** and test clicking `"View All Leave Requests"` to jump seamlessly from your Custom Page into the native Dataverse Grid!
