# 01 — Custom Pages Architecture & Hosting Modes

---

## 1. Custom Page vs. Standalone Canvas App vs. Embedded Canvas App

| Feature | **Custom Page** *(2026 Standard)* | **Standalone Canvas App** | **Legacy Embedded Canvas App (on Form)** |
| :--- | :--- | :--- | :--- |
| **Where it lives** | Inside a **Model-Driven App** | Runs independently (`apps.powerapps.com`) | Inside a single section on a Classic/Main Form |
| **UI Controls** | Fluent UI v9 Modern Controls (matches MDA!) | Classic + Modern Controls | Legacy Canvas controls |
| **Solution Packaging** | Native Solution component inside the MDA | Separate App component | Tied to a specific Form XML |
| **Performance** | Lightweight (designed to load fast inside MDA) | Full app runtime | Heavy (loads full Canvas player inside an iframe) |
| **Responsive by default?** | **Yes!** (`Scale to fit` is OFF by default) | Only if you turn `Scale to fit` OFF | Fixed or constrained by form section |
| **Number of Screens** | **Best Practice: 1 screen per Custom Page** | Multi-screen | 1–3 screens |

> 💡 **Rule of Thumb:** Never use the legacy *Embedded Canvas App on a Form* for new projects—use a **Custom Page** (opened as a Full Page, Dialog, or Side Pane) or a **PCF Control** instead!

---

## 2. The 4 Ways to Host a Custom Page in a Model-Driven App

1. **Full Page in the Site Map:**
   * Appears as a menu item in the Model-Driven App's left sidebar (great for a custom **Home Dashboard**, **Calendar**, or **Multi-Step Wizard**).
2. **Center Modal Dialog:**
   * Pops up in the middle of the screen over a Form or Grid (great for *"Reject with Reason"*, *"Bulk Reassign"*, or *"Clone Order with Line Items"*).
3. **Side Pane (`App Side Panes`):**
   * Docks on the right side of the Model-Driven App—allowing the user to **keep viewing/editing the main record on the left** while interacting with the Custom Page on the right (great for *AI Assistant*, *Related History Lookup*, or *Quick Calculator*).
4. **Full-Screen Page Opened via Button:**
   * Triggered from a Command Bar button, passing the selected record's ID.

---

## 3. Key Custom Page Constraints to Know

* **Always Responsive:** You must use Auto-Layout Containers (Horizontal/Vertical) so your Custom Page scales cleanly inside both a `400px` Side Pane and a `1920px` Full Page!
* **Connectors:** Custom Pages can connect to **Dataverse** and **Power Platform Connectors** (SharePoint, SQL, Custom Connectors, Power Automate flows)—just remember licensing follows the Model-Driven App (Premium).
* **Keep It Focused:** A Custom Page should have **1 screen** (or 2 max). If you need 10 screens, create 10 separate Custom Pages or use Model-Driven Views/Forms.
