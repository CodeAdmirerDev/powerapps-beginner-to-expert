# 01 — Solutions, Publishers & Solution Layering

---

## 1. Publishers (Do This First!)

Never use the `Default Publisher` (which stamps everything with ugly `new_` prefixes!).
Create a **Publisher** for your organization/team:
* **Name:** `CodeAdmirer`
* **Prefix:** `ca` → Every table/column/app you create gets `ca_leaverequest`, `ca_totaldays`.
* **Option Value Prefix:** e.g., `10000` → Prevents integer collisions on Global Choices when merging solutions from multiple teams!

---

## 2. Unmanaged vs. Managed Solutions

| Dimension | **Unmanaged Solution** | **Managed Solution** |
| :--- | :--- | :--- |
| **Where it belongs** | **Dev environment ONLY** | **Test, UAT, Staging, and Production** |
| **Editable?** | Yes—makers can add/modify/delete components freely | **Locked**—components cannot be edited directly in Prod |
| **What happens if you delete the Solution?** | Only deletes the *folder/container*—all tables & apps remain orphaned! | **Clean Uninstall:** Deletes all components & tables cleanly (unless referenced by another solution). |
| **Enterprise ALM Rule** | Export as Unmanaged → unpack into **Git** | Build/Export as **Managed** → deploy via CI/CD to Test & Prod |

---

## 3. Solution Layering & The "Active Unmanaged Layer" Trap

Power Platform resolves component definitions from bottom to top in **Layers**:

```text
Top:    [Active Unmanaged Layer]  <-- ⚠️ DANGER! Manual hotfix done directly in Prod!
        [Managed Solution B (v1.2)]
        [Managed Solution A (v1.0)]
Bottom: [System Solution (Microsoft Base)]
```

### The #1 Production Deployment Nightmare
Suppose someone logs into **Production** and edits a Form or Flow directly inside Prod. That creates an **Active Unmanaged Layer** at the very top of the stack!
* Next week, your CI/CD pipeline deploys **Managed Solution v1.3** with bug fixes to that Form/Flow.
* **The Active Unmanaged Layer sits ON TOP of v1.3 and completely masks your deployment!** Users still see the old broken version!
* **Fix:** Select the component in Prod → **Advanced → See solution layers** → click **`...` → Remove active customizations**!

---

## 4. Solution Updates vs. Upgrades (Deleting Removed Components)

When deploying a newer version of a Managed Solution (`1.0.0.0` → `1.1.0.0`):
* **Update:** Overwrites existing components and adds new ones—**does NOT delete** columns/tables you removed in Dev!
* **Upgrade (Stage for Upgrade → Apply Upgrade):** Compares old vs. new and **cleanly deletes** any components you removed in Dev! Always use **Upgrade** in CI/CD pipelines.
