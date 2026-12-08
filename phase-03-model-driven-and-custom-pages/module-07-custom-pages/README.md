# Module 07 — Converged Apps: Custom Pages

> **Goal:** Stop choosing between "boring Model-Driven UI" and "rebuilding everything from scratch in a Canvas App." Master **Converged Apps**—embedding sleek, responsive Canvas-style **Custom Pages** directly inside Model-Driven Apps as full pages, modal dialogs, and side panes.

---

## Mental Model for a 10-Year Developer

In a **Converged App**:
* **90% of the app** is a **Model-Driven App** (Dataverse handles grids, standard CRUD forms, security, search, and BPFs automatically).
* **10% of the app** is **Custom Pages** (custom visual wizards, multi-table dashboards, drag-and-drop schedulers, or Copilot/AI cards built with Power Fx + Fluent UI v9).

Instead of maintaining two separate apps, users get **one unified URL, one navigation bar, and one cohesive Fluent UI experience**.

---

## Module 07 Chapters

1. **[01 — Custom Pages Architecture & Hosting Modes](./01-custom-pages-architecture.md)**
   * Custom Page vs. Standalone Canvas App vs. Embedded Canvas App on a Form
   * The 4 hosting modes: Full Page, Modal Dialog, Side Pane, Form Dialog
   * Design & performance best practices (single-screen vs. multi-screen, Modern Controls)
2. **[02 — Passing Context, Dialogs & Side Panes](./02-context-dialogs-and-side-panes.md)**
   * Reading `Param("recordId")` and `GUID()` in `App.OnStart` / `App.Formulas`
   * Navigating from a Custom Page back to a Model-Driven View or Record (`Navigate()`)
   * Opening Custom Pages as **Modal Dialogs** & **Side Panes** (`Xrm.Navigation.navigateTo` & `Xrm.App.sidePanes`)
3. **[03 — Hands-On Lab (20 Minutes)](./03-hands-on-lab.md)**
   * Build a Custom Page (`Leave Balance & Quick Request`) and embed it into your `HR Leave Portal` Model-Driven App!
4. **[04 — Top 10 Interview Questions (MAANG & Top MNCs)](./04-interview-questions.md)**
   * Real-world converged architecture, context passing, licensing, and dialog/side-pane interview questions.
