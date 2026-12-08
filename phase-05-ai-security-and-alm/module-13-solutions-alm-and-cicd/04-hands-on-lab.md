# 04 — Hands-On Lab: Solution Packaging, Env Vars & `pac solution unpack` (25 Minutes)

Practice enterprise ALM hygiene with your `HR Leave Portal` components:

---

### Step 1: Create a Clean Publisher & Solution
1. Open [make.powerapps.com](https://make.powerapps.com) → **Solutions** → **+ New solution**.
2. **Display name:** `HR Leave Management`, **Name:** `HRLeaveManagement`.
3. Click **+ New publisher**:
   * **Display name:** `CodeAdmirer`, **Prefix:** `ca`, **Choice value prefix:** `10000` → **Save**.
4. Select `CodeAdmirer` as Publisher → **Create**.

---

### Step 2: Add an Environment Variable & Connection Reference
1. Inside `HRLeaveManagement`, click **+ New → More → Environment variable**:
   * **Display name:** `HR Admin Notification Email`
   * **Data type:** `Text`
   * **Default value:** `hr-dev@contoso.com` → **Save**.
2. Click **+ New → More → Connection reference**:
   * **Display name:** `Dataverse Service Connection`
   * **Connector:** `Microsoft Dataverse` → select your connection → **Create**.
3. Click **Add existing** to include your `Leave Request` table, `Department` table, `HR Leave Portal` Model-Driven App, and `Leave Approval Process` flow inside this Solution!

---

### Step 3: Export & Unpack Locally with `pac` CLI
In your terminal:
```bash
# Authenticate to your Dev/Trial environment
pac auth create --environment https://<your-org>.crm.dynamics.com

# Export as Unmanaged Solution
pac solution export --path ./HRLeaveManagement.zip --name HRLeaveManagement --managed false

# Unpack into Git-friendly source files!
pac solution unpack --zipfile ./HRLeaveManagement.zip --folder ./src/HRLeaveManagement --packagetype Unmanaged
```
Explore `./src/HRLeaveManagement`—you'll see clean `Entities/`, `AppModules/`, `Workflows/`, and `environmentvariabledefinitions/` folders ready for Git PRs!
