# Module 03 — Top 10 Interview Questions (MAANG & Top MNCs)

> **Target Companies:** Microsoft, Amazon, Google, Accenture, TCS, Infosys, Wipro, Cognizant, Capgemini, Deloitte  
> **Focus:** Modern Canvas UI, Fluent UI v9, Responsive Design, `App.Formulas`, `App.StartScreen`, Performance, and Component Libraries

---

### 1. Why must you turn OFF `Scale to fit` when building a responsive Canvas App, and how do `Fill portions` and `LayoutMinWidth` work together?
**Why it's asked:** Tests whether you actually build responsive apps or just let Power Apps zoom a fixed canvas.

**Strong Answer:**
* With `Scale to fit` **ON**, Power Apps treats the screen as a fixed-aspect-ratio rectangle and simply zooms it—making text unreadable on phones and stretched on ultrawide monitors. Turning it **OFF** makes `App.Width` and `App.Height` match the real viewport.
* Inside Auto-Layout Containers, **`Fill portions`** acts like CSS `flex-grow` (distributing remaining space proportionally), while **`LayoutMinWidth`** sets the minimum width a child can shrink to before a wrapping container (`Wrap = ON`) pushes it to the next row or enables scrolling.

---

### 2. Why does Microsoft recommend `App.Formulas` (Named Formulas) over `App.OnStart`?
**Why it's asked:** #1 modern Canvas App performance & architecture question in 2025–2026 interviews.

**Strong Answer:**
* `App.OnStart` is **imperative and eager**—every `Set()` and `ClearCollect()` runs sequentially (unless wrapped in `Concurrent()`) *before* the user can interact with the app, slowing down launch time. Variables set there are also mutable and can be overwritten anywhere.
* `App.Formulas` is **declarative and lazy-evaluated**—Power Apps only computes a Named Formula when a control/screen actually references it, resolves dependencies automatically, keeps values immutable, and automatically reflects refreshed data.

---

### 3. How do you deep-link directly to a specific record screen in a Canvas App without flashing the Home screen first?
**Why it's asked:** Practical enterprise UX question (e.g., clicking a link in an approval email).

**Strong Answer:**
* Use **`App.StartScreen`** combined with `Param("recordId")`:
  ```powerfx
  If(!IsBlank(Param("recordId")), DetailScreen, HomeScreen)
  ```
* `App.StartScreen` is evaluated *before* any screen renders, eliminating the flicker caused by calling `Navigate()` inside `App.OnStart`. Then, on `DetailScreen`, bind the record using `LookUp(Requests, ID = Value(Param("recordId")))` (or GUID).

---

### 4. What are the 4 `ScreenSize` breakpoints in Power Apps, and how do you hide a navigation sidebar on mobile phones?
**Why it's asked:** Checks hands-on responsive implementation.

**Strong Answer:**
* Based on `App.SizeBreakpoints` (`[600, 900, 1200]`):
  * `ScreenSize.Small` (`1`): `< 600px` (Phone)
  * `ScreenSize.Medium` (`2`): `600–899px` (Tablet portrait)
  * `ScreenSize.Large` (`3`): `900–1199px` (Tablet landscape)
  * `ScreenSize.ExtraLarge` (`4`): `>= 1200px` (Desktop)
* Set the Sidebar container's `Visible` property to `App.ActiveScreen.Size >= ScreenSize.Medium` (or `Parent.Size >= ScreenSize.Medium || locMenuOpen` with a hamburger toggle on Small screens).

---

### 5. What are the performance risks of deeply nested Auto-Layout Containers inside a Gallery, and how do you avoid them?
**Why it's asked:** Senior performance debugging question at TCS, Infosys, and Microsoft.

**Strong Answer:**
* Every control inside a Gallery template is multiplied by the number of visible/loaded rows. Putting 3–4 nested containers with 15 controls inside a Gallery creates hundreds of DOM/control nodes, causing sluggish scrolling and high memory usage.
* **Fix:** Keep Gallery templates flat (use 1 horizontal/vertical container max per row), minimize control count per row, use `DelayOutput` on search inputs, and use Modern **Table** controls for tabular grids instead of complex custom Galleries.

---

### 6. Explain the difference between Input, Output, and Behavior (Event) properties in a Canvas Component.
**Why it's asked:** Tests modular UI design and Component Library skills.

**Strong Answer:**
* **Input Property:** Passes data *into* the component from the host screen (e.g., `HeaderTitle`, `MenuItems`).
* **Output Property:** Exposes state *out* of the component to the host screen (e.g., `SelectedTab`).
* **Behavior Property:** Allows the component to trigger an **action/callback** defined by the host screen (e.g., `OnSaveClick` or `OnNavigate`) without turning on `Access app scope`—keeping the component decoupled and reusable in a **Component Library**.

---

### 7. Why should you use a Component Library instead of copy-pasting components across Canvas Apps?
**Why it's asked:** Enterprise maintainability & design-system question (Accenture, Deloitte).

**Strong Answer:**
* Copy-pasting components creates duplicate copies that drift out of sync.
* A **Component Library** acts as a centralized UI package (stored in a Solution). When you update a shared Header, Footer, or Dialog in the library and publish it, consuming apps receive an update notification and can pull the latest version with one click.

---

### 8. How do Modern Controls (Fluent UI v9) and Modern Themes simplify enterprise branding and accessibility compared to Classic controls?
**Why it's asked:** Checks whether your knowledge is up-to-date (2026) vs. legacy 2020 patterns.

**Strong Answer:**
* **Modern Themes** generate a full WCAG-accessible palette from a single Seed Color (`App.Theme`), eliminating the old pattern of binding 20+ manual color variables across hundreds of controls.
* **Fluent UI v9 Modern Controls** inherit `App.Theme` automatically, provide built-in hover/focus/disabled states, and support keyboard navigation and screen-reader semantics out of the box.

---

### 9. How do you speed up a Canvas App that needs to load 5 independent lookup tables (`Departments`, `Locations`, `Categories`, `Statuses`, `Roles`) on a screen?
**Why it's asked:** Classic performance optimization question.

**Strong Answer:**
* First, ask if they even need `ClearCollect`—if they are static/read-only, bind directly or use **`App.Formulas`** so they load lazily only when needed.
* If collections are required, wrap the `ClearCollect()` calls inside **`Concurrent(...)`** so all 5 network requests execute in **parallel** instead of sequentially, cutting load time from the *sum* of all calls down to the *slowest single call*.

---

### 10. What are 4 mandatory Accessibility (WCAG) checks you perform before shipping an enterprise Canvas App?
**Why it's asked:** Enterprise compliance question (government, banking, healthcare clients at Infosys/TCS/Microsoft).

**Strong Answer:**
1. Set meaningful **`AccessibleLabel`** on all interactive controls—especially icon-only buttons and Gallery items.
2. Keep **`TabIndex` at `0`** (or `-1` for decorative/hidden elements) and never use positive `TabIndex > 0` values that break natural keyboard tab order.
3. Verify **color contrast** (use Modern Themes and never rely on color alone without text/icon indicators).
4. Run the built-in **Accessibility Checker** in Power Apps Studio to resolve missing labels, focus indicators, and heading structure.
