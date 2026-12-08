# 01 — Modern App Designer & Site Map Navigation

---

## 1. Creating a Model-Driven App

1. Open [make.powerapps.com](https://make.powerapps.com) → **Solutions** (always create inside a Solution!).
2. Click **+ New → App → Model-driven app**.
3. Give it a **Name** (e.g., `HR Leave Management`) and click **Create**.
4. You land in the **Modern App Designer**, which has 3 panes:
   * **Left:** Navigation (Site Map) & Pages
   * **Center:** Live interactive preview of your app (Desktop / Tablet / Phone toggle!)
   * **Right:** Properties panel

---

## 2. Understanding the Site Map (Navigation Hierarchy)

The left sidebar navigation in a Model-Driven App follows a strict 3-level hierarchy:

```text
Area (Bottom-left switcher, e.g., "HR Operations", "Admin Settings")
└── Group (Collapsible section header, e.g., "Requests", "Master Data")
    └── Subarea (Clickable menu item, e.g., "Leave Requests", "Departments")
```

### What Can a Subarea Point To?
When you click **+ Add page** in the Modern App Designer, you choose one of 5 page types:
1. **Dataverse table:** Shows the table's Views (grid) and Forms (record detail). You can select *all* forms/views or restrict to specific ones for this app!
2. **Dashboard:** Shows a multi-chart System or Interactive Dashboard.
3. **Custom page:** Embeds a Canvas-style Custom Page (covered in Module 07).
4. **Web resource:** Embeds custom HTML/JS assets (legacy/pro-dev).
5. **URL:** Opens an external link.

---

## 3. Modern App Settings ("New Look")

Click **Settings** in the Modern App Designer top bar:
* **General:** App Icon, Title, Description.
* **Features:**
  * **Modern, refreshed look (Fluent UI):** Enabled by default in 2026—gives rounded cards, elevated command bars, and Fluent UI v9 controls across forms and views.
  * **Async save / In-app notifications:** Enables toast notifications and smoother saves.
* **Upcoming / Offline:** Bind a Dataverse Mobile Offline Profile directly to this Model-Driven App.
* **Save & Publish:** Remember—in Model-Driven Apps, **Save** stores your draft, and **Publish** makes it live for end users!
