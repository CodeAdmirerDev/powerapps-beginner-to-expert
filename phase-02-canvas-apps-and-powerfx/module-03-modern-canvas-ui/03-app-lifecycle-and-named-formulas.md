# 03 — App Lifecycle: `App.Formulas` vs. `App.OnStart` vs. `App.StartScreen`

> **Why this matters:** The #1 complaint users have about poorly built Canvas Apps is *"It takes 15 seconds on a blank spinner just to open!"* Almost always, that's caused by misusing `App.OnStart`.

---

## 1. The App Startup Sequence (In Order)

When a user opens a Canvas App, Power Apps executes in this order:
1. **`App.Formulas`** (Registered declaratively—**not** executed until actually referenced!)
2. **`App.StartScreen`** (Determines which screen to show first)
3. **`App.OnStart`** *(Legacy/Imperative—blocks rendering if heavy, avoid whenever possible)*
4. **First Screen's `OnVisible`** (Runs when the initial screen appears)

---

## 2. `App.Formulas` (Named Formulas) — The 2026 Standard

Introduced to replace 90% of what developers used to put in `App.OnStart`.

### How Named Formulas Work
In `App.Formulas`, you write declarative definitions using `=` and `;` (similar to `const` / computed selectors):

```powerfx
// App.Formulas
CurrentUser = User();

CurrentEmployee = LookUp(
    Employees,
    Email = CurrentUser.Email
);

IsAdmin = !IsBlank(
    LookUp(
        AppRoles,
        UserEmail = CurrentUser.Email && Role = "Admin"
    )
);

NavItems = Table(
    { Label: "Home", Screen: HomeScreen, Icon: "Home" },
    { Label: "My Requests", Screen: RequestsScreen, Icon: "Document" },
    { Label: "Admin", Screen: AdminScreen, Icon: "Settings" }
);
```

### Why `App.Formulas` Beats `App.OnStart`
| Feature | `App.OnStart` (`Set(...)` / `ClearCollect(...)`) | `App.Formulas` (Named Formulas) |
| :--- | :--- | :--- |
| **When it runs** | Runs **everything** eagerly at startup before the user sees the app | **Lazy-evaluated:** Runs *only* when a screen/control actually uses that formula |
| **Mutability** | Mutable (any button anywhere can accidentally overwrite `Set(gblUser, ...)`) | **Immutable:** Guaranteed single source of truth—impossible to accidentally overwrite |
| **Data freshness** | Stale unless you manually re-run `Set()` or `ClearCollect()` | Automatically stays in sync when underlying data refreshes |
| **Order dependency** | You must carefully order `Set(A)` before `Set(B)` | Dependency graph is resolved automatically by Power Apps |

### When Do You Still Need `App.OnStart`?
Almost never! Only use `App.OnStart` for **one-time imperative side effects** (e.g., logging an app-open telemetry event or pre-loading an offline cache with `LoadData`).

---

## 3. `App.StartScreen` (Declarative Routing)

Previously, developers put `If(Param("id") <> "", Navigate(DetailScreen))` inside `App.OnStart`—which caused a visible "flash" of the home screen before jumping to `DetailScreen`.

With **`App.StartScreen`**, routing is evaluated **before** any screen renders:

```powerfx
// App.StartScreen
If(
    !IsBlank(Param("requestId")),
    RequestDetailScreen,
    IsAdmin,
    AdminDashboardScreen,
    HomeScreen
)
```
*(Notice how `App.StartScreen` can cleanly reference `IsAdmin` defined in `App.Formulas`!)*

---

## 4. `Concurrent()` — Parallel Execution

When you *do* have multiple independent data calls (for example, inside a Screen's `OnVisible` or a Refresh button's `OnSelect`), sequential lines wait for each other one by one:

```powerfx
// ❌ SLOW (Sequential: 1s + 1s + 1s = 3 seconds)
ClearCollect(colDepts, Departments);
ClearCollect(colLocations, Locations);
ClearCollect(colCategories, Categories);

// ✅ FAST (Parallel: max(1s, 1s, 1s) = ~1 second)
Concurrent(
    ClearCollect(colDepts, Departments),
    ClearCollect(colLocations, Locations),
    ClearCollect(colCategories, Categories)
)
```
> ⚠️ **Rule:** Never reference the result of call #1 inside call #2 inside the same `Concurrent()` block—they run in parallel!
