# 01 — Modern Controls (Fluent UI v9), Themes & Accessibility

---

## 1. Classic Controls vs. Modern Controls

When you open Canvas App Studio (`make.powerapps.com`), you'll see two sets of UI controls: **Modern** (Fluent UI v9) and **Classic**.

### Why Modern Controls Are the 2026 Standard
* **Built on Microsoft Fluent UI v9:** Same visual language as Microsoft Teams, Microsoft 365, and SharePoint.
* **Theme-aware automatically:** Change your App Theme from Blue to Forest Green, and every Modern Button, Tab List, Header, and Text Input updates automatically—zero manual color-picking on 50 controls!
* **Built-in Accessibility & States:** Hover, focus, pressed, disabled, and keyboard navigation work out of the box.
* **Cleaner Properties:** Fewer redundant properties (`BasePaletteColor`, `Appearance` = `Primary` / `Secondary` / `Outline` / `Subtle` / `Transparent`).

### Key Modern Controls You Will Use Constantly

| Modern Control | Purpose | Why It’s Better Than Classic |
| :--- | :--- | :--- |
| **Button** | Actions (`OnSelect`) | Built-in `Appearance` (`Primary`, `Secondary`, `Outline`, `Subtle`), `Icon` support, Fluent hover states. |
| **Text input / Text** | Labels & form inputs | Clean validation border, `TriggerOutput` (`FocusOut`, `KeyPress`, `Delayed`), placeholder styling. |
| **Header** | Top app bar | Built-in app title, logo, user profile avatar/flyout, and navigation support—no more building headers from 6 rectangles! |
| **Tab list** | Horizontal/vertical navigation tabs | Native keyboard arrow support and active underline indicator. |
| **Table** *(Modern)* | Data grid | Fast, sortable, resizable columns connected directly to Dataverse/Collections (far cleaner than Classic Data Table). |
| **Form** *(Modern)* | Create/Edit records | Auto-wires to Dataverse/SharePoint with Fluent UI fields. |
| **Spinner / Progress bar** | Loading states | Native Fluent animation instead of importing GIFs! |
| **Info button / Badge** | Contextual help & status pills | Clean status tags (`Success`, `Warning`, `Danger`, `Informative`). |

### When Do You Still Need Classic Controls?
Even in 2026, a few specialized controls are still Classic-only or richer in Classic:
* **Gallery** (still the workhorse for custom repeating card/list layouts—place Modern Controls *inside* a Classic Flexible-Height Gallery!).
* **HTML Text** (for rendering custom HTML/CSS/SVG badges or rich email previews).
* **Camera / Barcode Reader / Pen Input / PDF Viewer** (hardware & specialized media controls).
* **Timer** (for polling, debouncing, or animations).

> 💡 **Pro Tip:** Mixing a **Classic Gallery** (as the repeating container) with **Modern Controls** inside it (Modern Text, Modern Badge, Modern Button) is a completely normal and recommended pattern!

---

## 2. Modern Themes (`App.Theme`)

In Classic Canvas Apps, developers used to create a hidden `varTheme` record in `App.OnStart` with 20 hex codes and bind every single control's `Fill`, `Color`, `BorderColor`, and `HoverFill` to it.

With **Modern Themes**:
1. Click **Themes** in the left authoring pane.
2. Pick a built-in theme (e.g., *Steel*, *Teal*, *Red*, *Teams*) **or** click **+ Add a theme** and enter a single **Seed Color** (your company's primary brand hex, e.g., `#0F6CBD`) + Font.
3. Power Apps automatically generates a complete, WCAG-accessible 16-shade **Color Palette** (`Lighter`, `Primary`, `Darker`, etc.).
4. You can reference theme tokens anywhere in Power Fx using `App.Theme`:
   ```powerfx
   App.Theme.Colors.Primary
   App.Theme.Colors.Lighter30
   App.Theme.Font
   ```

---

## 3. Accessibility (Enterprise & Government Requirement)

Top consulting firms (Accenture, Infosys, TCS) and enterprise clients require **WCAG 2.1 AA** compliance. Keep these 4 rules in mind from Day 1:
1. **`AccessibleLabel`:** Every interactive control (especially icon-only buttons) MUST have a descriptive `AccessibleLabel` (e.g., `"Delete Leave Request " & ThisItem.Title`).
2. **`TabIndex`:** Leave at `0` for normal tab order; use `-1` to skip decorative/hidden items. (Avoid positive numbers > 0—they break natural DOM tab order!).
3. **Color Contrast:** Modern Themes enforce accessible contrast automatically. Never put light gray text on a white background.
4. **Screen Headings:** Use the Modern **Text** control with `Role` set appropriately or clear visual hierarchy so screen readers can jump between sections.
