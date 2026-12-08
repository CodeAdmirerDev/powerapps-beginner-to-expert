# 02 — Responsive Containers & Breakpoints

> **Golden Rule:** Never hardcode `X`, `Y`, `Width`, or `Height` pixels for a responsive app. Use **Auto-Layout Containers** (Flexbox) + **Parent-relative sizing**.

---

## 1. Step Zero: Disable `Scale to fit` (Mandatory!)

By default, a new Canvas App has **Scale to fit** turned **ON**. That just zooms a fixed 1366×768 rectangle up or down—making text tiny on phones and blurry on 4K monitors.

To make an app truly responsive:
1. Open **Settings** (top bar) → **Display**.
2. Turn **Scale to fit** → **OFF**.
3. Turn **Lock aspect ratio** → **OFF** (optional, recommended for full-bleed responsive).
4. Turn **Lock orientation** → **OFF** (if mobile users rotate their device).

Once `Scale to fit` is OFF, `App.Width` and `App.Height` dynamically reflect the user's actual browser window or phone screen!

---

## 2. How Auto-Layout Containers Work (CSS Flexbox Equivalent)

Power Apps has two Auto-Layout Containers:
* **Horizontal Container** (`flex-direction: row`) — places children side-by-side left-to-right.
* **Vertical Container** (`flex-direction: column`) — stacks children top-to-bottom.

### Container Properties (Parent)

| Power Apps Property | CSS Flexbox Equivalent | What It Controls |
| :--- | :--- | :--- |
| **Direction** | `flex-direction` | Horizontal (`row`) or Vertical (`column`) |
| **Justify (main axis)** | `justify-content` | `Start`, `Center`, `End`, `Space between` |
| **Align (cross axis)** | `align-items` | `Start`, `Center`, `End`, `Stretch` |
| **Gap** | `gap` | Space in pixels between child controls (e.g., `12`) |
| **Wrap** | `flex-wrap: wrap` | If children run out of horizontal space, wrap them to the next row! |
| **Padding (Top/Bottom/Left/Right)** | `padding` | Inner spacing inside the container |
| **Overflow (Horizontal / Vertical)** | `overflow-x / overflow-y` | `Hidden` or **`Scroll`** (creates a scrollable area!) |

### Child Properties (Inside a Container)
When you place a button, card, or nested container *inside* an Auto-Layout Container, its `X` and `Y` become read-only and are replaced by:

* **Align in container:** Override cross-axis alignment for this one child (e.g., `Stretch` to fill full width/height).
* **Flexible width / height:**
  * **OFF:** Fixed size (e.g., Sidebar width = `240` px, Header height = `60` px).
  * **ON (`Fill portions`):** Acts like CSS `flex-grow`!
    * Example: If Child A has `Fill portions = 1` and Child B has `Fill portions = 2`, Child A gets `1/3` of remaining space and Child B gets `2/3`.
* **`LayoutMinWidth` / `LayoutMinHeight`:** Minimum size before the child stops shrinking and triggers **Wrap** or **Scroll**!
  * *Example:* Set `LayoutMinWidth = 300` on cards inside a wrapping Horizontal Container → on a `1200px` desktop you get **4 cards per row**; on a `700px` tablet you get **2 cards per row**; on a `390px` phone you get **1 card per row** automatically!

---

## 3. Responsive Breakpoints (`Screen.Size`)

Every screen in Power Apps has a built-in `Size` property that returns an integer (`1` to `4`) based on `App.SizeBreakpoints` (default: `[600, 900, 1200]`):

| `Parent.Size` / `Screen.Size` | Enum Constant | Default Width Range | Typical Device |
| :--- | :--- | :--- | :--- |
| `1` | `ScreenSize.Small` | `< 600 px` | Phone (portrait) |
| `2` | `ScreenSize.Medium` | `600 px – 899 px` | Tablet (portrait) / Large phone |
| `3` | `ScreenSize.Large` | `900 px – 1199 px` | Tablet (landscape) / Small laptop |
| `4` | `ScreenSize.ExtraLarge` | `>= 1200 px` | Desktop / Wide monitor |

### Practical Power Fx Patterns Using Breakpoints

1. **Hide Sidebar on Mobile (`Visible` property of Sidebar Container):**
   ```powerfx
   Parent.Size >= ScreenSize.Medium
   ```
   *(Or toggle with a hamburger button on Small screens!)*

2. **Dynamic Padding or Font Size:**
   ```powerfx
   If(App.ActiveScreen.Size = ScreenSize.Small, 12, 24)
   ```

3. **Responsive Gallery Columns (`WrapCount` property of a Vertical Gallery):**
   ```powerfx
   Switch(
       App.ActiveScreen.Size,
       ScreenSize.Small, 1,
       ScreenSize.Medium, 2,
       ScreenSize.Large, 3,
       4
   )
   ```

---

## 4. The Standard Enterprise App Shell (Nesting Pattern)

Almost every modern enterprise Canvas App uses this exact 4-container hierarchy:

```text
Screen (100% Parent.Width x Parent.Height)
└── RootContainer (Vertical Container, Width: Parent.Width, Height: Parent.Height)
    ├── HeaderContainer (Horizontal, Fixed Height: 60, FillPortions: 0)
    │   └── Modern Header / Hamburger Icon + Title + User Avatar
    └── BodyContainer (Horizontal, Flexible Height: ON, FillPortions: 1)
        ├── SidebarContainer (Vertical, Fixed Width: 240, Visible: Parent.Size >= ScreenSize.Medium)
        │   └── Modern Tab List (Navigation)
        └── MainContentContainer (Vertical, Flexible Width: ON, FillPortions: 1, Vertical Overflow: Scroll)
            ├── FilterBarContainer (Horizontal, Wrap: ON)
            └── DataContainer (Modern Table or Responsive Gallery)
```

> ⚠️ **Performance Warning on Deep Nesting:** Avoid nesting containers more than **4–5 levels deep**, and avoid putting 10 nested containers *inside* a Gallery row (which repeats 100 times = 1,000+ controls!). Keep Gallery templates lean.
