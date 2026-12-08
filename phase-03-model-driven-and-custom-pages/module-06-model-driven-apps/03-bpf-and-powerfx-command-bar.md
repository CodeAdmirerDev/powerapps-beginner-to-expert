# 03 — Business Process Flows (BPF) & Power Fx Command Bar

---

## 1. Business Process Flows (BPFs)

A **Business Process Flow** is the signature horizontal chevron bar at the top of a Model-Driven Form (e.g., `1. Draft ──▶ 2. Manager Review ──▶ 3. HR Approval ──▶ 4. Completed`).

### Why Use a BPF?
* Guides users through a standardized business process step-by-step.
* Enforces **Stage Gating**: You can mark Data Steps inside Stage 1 as **Required**—blocking the user from clicking **Next Stage** until those fields are filled!
* Supports **Conditional Branching**: `IF Total Days > 5 THEN add "Director Approval" stage ELSE skip to "HR Finalize"`.
* Supports **Cross-Table Transitions**: Stage 1 can live on `Lead`, Stage 2 on `Opportunity`, and Stage 3 on `Quote`!

### What Happens Under the Hood? (Important for Devs & Interviews!)
* Every BPF automatically creates its **own hidden Dataverse Table** (named after the BPF, storing `Active Stage`, `Traversed Path`, and `Duration` in each stage).
* That means you can build **Power BI reports** on how long requests sit in `Manager Review` vs. `HR Approval`, and you must remember to grant users **Read/Write privileges on the BPF table** in their **Security Role** (otherwise they won't see the BPF bar!).

---

## 2. Command Bar Customization with Power Fx (Modern 2026 Standard)

In legacy Dynamics 365 / Model-Driven Apps, adding a custom button to the top Command Bar (Ribbon) required exporting XML and using a third-party tool (**Ribbon Workbench**) + writing custom JavaScript web resources.

Today, Power Apps includes the built-in **Command Designer** powered by **Power Fx**!

### The 4 Command Bar Locations You Can Customize
1. **Main Grid:** Top bar above a table's list view (works on `Self.Selected.AllItems` for bulk actions!).
2. **Main Form:** Top bar when editing a single record (`Self.Selected.Item`).
3. **Subgrid View:** Bar above a child Subgrid inside a form.
4. **Associated View:** Bar on the Related tab.

### Power Fx Command Bar Examples

1. **Single-Record Action (`Main Form` → "Quick Approve" button):**
   * **`OnSelect`:**
     ```powerfx
     Patch(
         'Leave Requests',
         Self.Selected.Item,
         { 'Approval Status': 'Approval Status (Leave Requests)'.Approved }
     );
     Notify("Leave Request Approved!", NotificationType.Success)
     ```
   * **`Visible`** *(only show when status is Pending!)*:
     ```powerfx
     Self.Selected.Item.'Approval Status' = 'Approval Status (Leave Requests)'.Pending
     ```

2. **Bulk Action (`Main Grid` → "Approve Selected" button):**
   * **`OnSelect`:**
     ```powerfx
     ForAll(
         Self.Selected.AllItems As req,
         Patch(
             'Leave Requests',
             req,
             { 'Approval Status': 'Approval Status (Leave Requests)'.Approved }
         )
     );
     Notify(CountRows(Self.Selected.AllItems) & " requests approved!", NotificationType.Success)
     ```
   * **`Visible`** *(only show when at least 1 row is selected!)*:
     ```powerfx
     !IsEmpty(Self.Selected.AllItems)
     ```

### When Do You Still Need JavaScript + Ribbon Workbench?
* Opening complex legacy HTML web resources or running synchronous client-side DOM/formContext scripting not yet supported in Power Fx Command Designer.
* Customizing **out-of-the-box system buttons** heavily or sharing one button definition across multiple tables via legacy ribbon rules.
* For **90%+ of new custom buttons in 2026**, **Power Fx Command Designer** is faster, cleaner, and lives natively inside your Solution!
