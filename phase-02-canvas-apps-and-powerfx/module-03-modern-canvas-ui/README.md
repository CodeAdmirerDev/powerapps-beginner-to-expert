# Module 03 — Modern Canvas App UI & Responsive Design

> **Goal:** Stop building fragile, fixed-pixel "drag-and-drop" Canvas Apps. Master the **2026 Modern Canvas App stack**: Fluent UI v9 Modern Controls, Modern Themes, Flexbox-style Auto-Layout Containers, Responsive Breakpoints, `App.Formulas` (Named Formulas), and Reusable Component Libraries.

---

## Mental Model for a 10-Year Developer

If you have built web frontends (CSS Flexbox/Grid, React, Angular, Tailwind), Canvas Apps used to feel frustrating because people dragged controls to `X=120, Y=340` like PowerPoint.

In **Modern Power Apps (2026)**:
* **Containers** = CSS `display: flex` (`flex-direction: row` or `column`, `gap`, `justify-content`, `align-items`, `flex-wrap`).
* **Modern Controls** = Microsoft **Fluent UI v9** React components (accessible, responsive, theme-aware out of the box).
* **Modern Themes** = Design tokens (`Primary`, `Background`, `Foreground`) applied globally.
* **Named Formulas (`App.Formulas`)** = Declarative, lazy-evaluated constants/computed state (like React `useMemo` / RxJS derived observables) replacing imperative `App.OnStart` bloat.
* **Components & Component Libraries** = Reusable UI components with `Props` (Input/Output/Behavior properties) shared across apps.

---

## Module 03 Chapters

1. **[01 — Modern Controls (Fluent UI v9), Themes & Accessibility](./01-modern-controls-and-theming.md)**
   * Classic vs. Modern Controls (and when you still need a Classic control)
   * Modern Themes & Custom Palette generation
   * Accessibility (`AccessibleLabel`, `TabIndex`, `Role`, keyboard navigation)
2. **[02 — Responsive Containers & Breakpoints](./02-responsive-containers-and-breakpoints.md)**
   * Turning off `Scale to fit` (the mandatory first step)
   * Horizontal & Vertical Containers, `Fill portions`, `LayoutMinWidth`, `Wrap`
   * `App.ActiveScreen.Size` breakpoints (`Small`, `Medium`, `Large`, `ExtraLarge`)
   * Building a Responsive Header + Collapsible Sidebar + Card Grid
3. **[03 — App Lifecycle: `App.Formulas` vs. `App.OnStart` vs. `App.StartScreen`](./03-app-lifecycle-and-named-formulas.md)**
   * Why `App.OnStart` slows down app launch—and how `App.Formulas` (Named Formulas) fixes it
   * `App.StartScreen` for declarative deep-linking & role-based routing
   * `Concurrent()` for parallel data loading
4. **[04 — Components, Component Libraries & Hands-On Lab](./04-components-libraries-and-lab.md)**
   * Canvas Components: Input, Output, and Behavior (Event) properties
   * Component Libraries for enterprise design systems
   * **Hands-On Lab (25 mins):** Build a responsive Modern App Shell from scratch
5. **[05 — Top 10 Interview Questions (MAANG & Top MNCs)](./05-interview-questions.md)**
   * Real-world UI, performance, responsiveness, and architecture interview questions.
