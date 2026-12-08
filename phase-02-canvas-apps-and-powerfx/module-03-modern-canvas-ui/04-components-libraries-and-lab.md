# 04 — Components, Component Libraries & Hands-On Lab

---

## 1. Canvas Components (DRY UI Engineering)

If you have 10 screens and copy-paste the same Header or Left Navigation Sidebar onto all 10 screens, changing one icon later means editing **10 screens**!

A **Canvas Component** lets you build a reusable UI widget once and drop instances onto every screen—just like a React/Angular component.

### Component Properties (Inputs, Outputs & Events)

| Property Type | Direction | Example Use Case |
| :--- | :--- | :--- |
| **Input Property** | App → Component | Pass `HeaderTitle` (Text), `NavItems` (Table), or `PrimaryColor` (Color) into the component. |
| **Output Property** | Component → App | Expose `SelectedMenuKey` or `IsSidebarExpanded` (Boolean) back to the screen. |
| **Behavior (Event) Property** | Component → App callback | Trigger an action in the parent app when a button inside the component is clicked (e.g., `OnBackClick`, `OnSaveClick`). |

### `Access app scope` Setting
* By default, Components are **isolated** (they cannot read global variables or `Navigate()` directly—which makes them clean and portable).
* If you toggle **`Access app scope`** ON (for app-local components), the component can access app data sources and `Navigate()`.
* **Best Practice:** Keep `Access app scope` **OFF** for shared navigation/UI components and pass `NavItems` + `OnNavigate` via properties so the component can be moved into a **Component Library**.

---

## 2. Component Libraries (Enterprise Design Systems)

A **Component Library** is a standalone Power Apps artifact stored inside a **Solution** (e.g., `Contoso UI Kit`).
* Your team builds standardized **Header**, **Sidebar**, **Confirm Dialog**, **Toast Notification**, and **Loading Spinner** components once in the library.
* Multiple Canvas Apps across the company **import** those components.
* When the brand logo or header design changes, you update the **Component Library** once—and every app gets a *"Component updates available — Review & Update"* prompt!

---

## 3. Hands-On Lab: Build a Responsive Modern App Shell (25 Minutes)

Practice everything in Module 03 inside `make.powerapps.com` (in your `Dev - Learning` or Trial environment):

### Step 1: Create & Configure the App
1. Go to [make.powerapps.com](https://make.powerapps.com) → **+ Create** → **Start with a blank canvas** → **Tablet** (or Responsive).
2. Name it `Modern Shell Practice`.
3. Open **Settings → Display**:
   * Turn **Scale to fit** → **OFF**.
   * Turn **Lock aspect ratio** → **OFF**.
4. Open **Themes** (left panel) → select **Steel** (or click **+ Add a theme** with your favorite primary color).

### Step 2: Add Named Formulas (`App.Formulas`)
Click **App** in the Tree View → select **`Formulas`** property and paste:
```powerfx
CurrentUser = User();

NavMenu = Table(
    { Id: "home", Label: "Dashboard" },
    { Id: "requests", Label: "My Requests" },
    { Id: "approvals", Label: "Approvals" }
);
```

### Step 3: Build the 4-Container Responsive Shell
On `Screen1`:
1. Insert a **Vertical container** (`conRoot`):
   * `X = 0`, `Y = 0`, `Width = Parent.Width`, `Height = Parent.Height`
   * `Gap = 0`
2. Inside `conRoot`, insert a **Horizontal container** (`conHeader`):
   * `Flexible height = OFF`, `Height = 60`, `Align in container = Stretch`
   * Inside `conHeader`, insert a **Modern Header** control (or a **Modern Text** title `"Employee Portal"` + **Modern Button** `"Menu"` whose `Visible` is `Parent.Size = ScreenSize.Small`).
3. Inside `conRoot`, insert a **Horizontal container** (`conBody`):
   * `Flexible height = ON`, `Fill portions = 1`, `Align in container = Stretch`
4. Inside `conBody`, insert:
   * **Vertical container** (`conSidebar`):
     * `Flexible width = OFF`, `Width = 220`, `Align in container = Stretch`
     * `Visible = App.ActiveScreen.Size >= ScreenSize.Medium || locShowMenu`
     * Inside `conSidebar`, add a **Modern Tab list** (`Items = NavMenu`, `Alignment = LayoutDirection.Vertical`).
   * **Vertical container** (`conMain`):
     * `Flexible width = ON`, `Fill portions = 1`, `Align in container = Stretch`
     * `Vertical overflow = LayoutOverflow.Scroll`, `Padding = 20`, `Gap = 16`
     * Inside `conMain`, add a **Horizontal container** (`conCards`) with **`Wrap = ON`**, `Gap = 16`, `Flexible height = ON`.
     * Add 3 **Vertical containers** inside `conCards` (each with `LayoutMinWidth = 280`, `Height = 140`, `Fill = App.Theme.Colors.Lighter30`, `BorderRadius = 8`) containing a **Modern Text** label (`"Card 1"`, `"Card 2"`, `"Card 3"`).

### Step 4: Test Responsiveness!
1. Click **Preview (Play)** in the top right.
2. Click the **Window size / Device switcher** at the top right of Preview (Desktop → Tablet → Phone).
3. Watch the **Sidebar** automatically hide on Phone and the **3 Cards** automatically wrap from `3-in-a-row` → `2-in-a-row` → `1-column`!
