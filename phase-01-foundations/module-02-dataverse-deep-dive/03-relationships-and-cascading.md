# 03 — Relationships & Cascading Behavior

> **Analogy:** In SQL, you link tables with **Foreign Keys** and **Join Tables**. In Dataverse, you create **Relationships**—which automatically create the Lookup column, foreign-key constraint, subgrids on Forms, and cascading security/delete rules.

---

## 1. One-to-Many (`1:N`) and Many-to-One (`N:1`)

These are two sides of the **exact same relationship**:
* **Example:** One `Department` (`1`) has many `Employees` (`N`).
  * From `Department`’s perspective → **`1:N`** (One Department to Many Employees)
  * From `Employee`’s perspective → **`N:1`** (Many Employees to One Department)

### How It Works Under the Hood
* Creating a `1:N` relationship from `Department` → `Employee` automatically adds a **Lookup column** (`Department`) on the `Employee` table.
* That Lookup column stores the **GUID** of the parent `Department`, while displaying the **Primary Name** (e.g., `"Engineering"`) in the UI.

---

## 2. Many-to-Many (`N:N`): Native vs. Manual Intersect Table

Suppose **One Student** can enroll in **Many Courses**, and **One Course** can have **Many Students**. You have **two ways** to model this in Dataverse:

### Option A: Native `N:N` Relationship
* You click **+ New relationship → Many-to-many** between `Student` and `Course`.
* Dataverse creates a hidden intersect table behind the scenes.
* **Pros:** Zero extra setup; works with simple subgrids out of the box.
* **Cons (Huge Limitation):** You **cannot** add extra columns to the link! What if you need `Enrollment Date`, `Grade`, or `Status`? You can't store them in a native `N:N`. Also harder to query in Canvas Apps and Power Automate.

### Option B: Manual `N:N` (Custom Intersect / Junction Table) — *Senior Dev Best Practice*
* You explicitly create a 3rd table called **`Enrollment`** with:
  * A `N:1` Lookup to `Student`
  * A `N:1` Lookup to `Course`
  * Any extra columns you need: `Enrollment Date`, `Grade`, `Completion Status`!

```text
[Student] 1 ────< N [Enrollment] N >──── 1 [Course]
                     (Grade, Date, Status)
```

> 💡 **Best Practice:** Unless you are 100% certain you will *never* need metadata (dates, roles, statuses) on the relationship, **always use a Manual Intersect Table**.

---

## 3. Relationship Behaviors (Cascading Rules)

When you create a `1:N` relationship (e.g., `Account` → `Contact`, or `Order` → `Order Line`), Dataverse asks: **What should happen to all the Child records when something happens to the Parent record?**

The 5 actions controlled by Cascading Rules are:
1. **Assign** (Parent owner changes)
2. **Share / Unshare** (Parent is shared/unshared with another user)
3. **Reparent** (Child is moved to a different Parent)
4. **Delete** (Parent is deleted)
5. **Merge** (Two parent records are merged)

### The 4 Relationship Behavior Presets

| Behavior Type | Delete Parent? | Assign / Share / Reparent Parent? | Real-World Use Case |
| :--- | :--- | :--- | :--- |
| **Parental** | **Cascade All:** Deleting Parent **automatically deletes all Children**. | **Cascade All:** Reassigning/sharing Parent automatically reassigns/shares all Children. | Tightly coupled data: `Order` → `Order Line Items` (an order line cannot exist without its order). |
| **Referential** | **Remove Link:** Deleting Parent sets the Lookup on Children to `Blank/Null` (Children survive). | **Cascade None:** Children keep their own owner/sharing. | Loosely coupled data: `Department` → `Employee` (if a department closes, you don't want to delete the employees!). |
| **Referential, Restrict Delete** *(Recommended default)* | **Restrict:** **Blocks** deleting the Parent if *any* Child records still exist. | **Cascade None:** Children keep their own owner/sharing. | Financial/Audit safety: `Customer` → `Invoices` (prevent someone from accidentally deleting a Customer who has unpaid Invoices!). |
| **Custom** | You configure each action (`Cascade All`, `Cascade Active`, `Cascade User-Owned`, `Cascade None`, `Restrict`) individually. | Fine-grained control per action. | Enterprise security: e.g., Cascade Share to children, but Restrict Delete. |

---

## 4. Polymorphic Lookups (Special Built-in Lookups)

Normally, a Lookup column points to **one** target table. Dataverse has special built-in **Polymorphic Lookups** that can point to **more than one** table type:

* **`Customer` Lookup:** Can point to either an **`Account`** (company) OR a **`Contact`** (person).
* **`Owner` Lookup:** Can point to either a **`User`** OR a **`Team`**.
* **`Regarding` Lookup** (on Activity tables): Can point to `Account`, `Contact`, `Case`, `Lead`, or any custom table that has *Activities* enabled.

*(As of 2026, Dataverse also supports custom **Multi-table Lookups** via SDK/API/Community tools like XrmToolBox when a single lookup needs to reference multiple custom tables.)*

---

## Key Takeaways
1. Prefer a **Manual Intersect Table** over Native `N:N` whenever you might need extra fields like `Date`, `Role`, or `Status`.
2. Choose **Referential, Restrict Delete** by default to prevent accidental data loss, and **Parental** only for true parent-child ownership (`Order` → `Order Items`).
3. Understanding **Cascading Assign/Share** is critical for security—if you use **Parental**, sharing a Parent silently shares all its Child records too!
