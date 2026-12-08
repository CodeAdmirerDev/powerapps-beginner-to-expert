# 01 — PCF (Power Apps Component Framework) with TypeScript & React

> **What Is PCF?** PCF lets you build custom, reusable UI components using **HTML, CSS, TypeScript, and React** that run natively inside **Model-Driven Forms**, **Model-Driven Views (Subgrids)**, **Canvas Apps**, and **Power Pages**.

---

## 1. Two Types of PCF Controls

1. **Field Control (`standard`):** Replaces a single input field on a Form (e.g., turning a plain Whole Number into a **5-Star Rating** widget, an **Interactive Slider**, or an **Address Autocomplete** box).
2. **Dataset Control:** Replaces an entire Table/View/Subgrid (e.g., turning a flat list of Tasks into a **Drag-and-Drop Kanban Board**, **Gantt Chart**, or **Interactive Map**).

### Virtual Controls (`--framework react`) — The 2026 Standard!
* In classic PCF, every control bundled its *own* copy of React (~130 KB+ each).
* With **Virtual Controls**, PCF shares the **host platform's built-in React 16/17/18 & Fluent UI** runtime—making your bundle **tiny, fast, and visually identical** to the rest of Power Apps!

---

## 2. Scaffolding & Local Debugging

Prerequisites: **Node.js (LTS)**, **VS Code**, and **Power Platform CLI (`pac`)**.

```bash
# 1. Create a folder and scaffold a React Virtual PCF control
mkdir StarRatingControl && cd StarRatingControl
pac pcf init --namespace Contoso --name StarRating --template field --framework react --run-npm-install

# 2. Launch the local browser Test Harness (live hot-reload!)
npm start watch
```

---

## 3. PCF File Structure & Lifecycle

Inside the generated folder:
* **`ControlManifest.Input.xml`:** Declares the control's name, bound **properties** (e.g., `ratingValue` of type `Whole.None`), and required **features** (like `WebAPI` or `Utility`).
* **`index.ts`:** The entry point implementing `ComponentFramework.ReactControl<IInputs, IOutputs>`:

| Lifecycle Method | When Power Apps Calls It | What You Do Here |
| :--- | :--- | :--- |
| **`init(context, notifyOutputChanged, state)`** | Once when the control mounts | Save `notifyOutputChanged` callback; initialize one-time setup. |
| **`updateView(context)`** | Every time bound data, container size, or theme changes! | Return your **`React.createElement(MyReactComponent, props)`** with latest `context.parameters`. |
| **`getOutputs()`** | Right after you call `notifyOutputChanged()` | Return `{ ratingValue: this.currentValue }` so Dataverse/Canvas App receives the new value! |
| **`destroy()`** | When the user navigates away / control unmounts | Clean up event listeners, timers, or subscriptions. |

---

## 4. Packaging & Deploying to Dataverse

Never use `pac pcf push` directly to Production—package it inside a **Solution**:

```bash
# Create a Solution folder & link your PCF project
mkdir Solution && cd Solution
pac solution init --publisher-name Contoso --publisher-prefix ca
pac solution add-reference --path ../

# Build Solution zip (managed or unmanaged)
dotnet build

# Or quick-push to a Dev environment during prototyping:
pac pcf push --publisher-prefix ca
```
*(In Canvas Apps, enable **Power Apps component framework for canvas apps** in PPAC → Environment → Settings → Features, then click **+ Insert → Get more components → Code**.)*
