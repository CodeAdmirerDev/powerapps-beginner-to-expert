# 03 — Files, Images & Offline Capabilities

---

## 1. Working with Images, Camera & File Attachments

### A. Dataverse Image & File Columns (Recommended)
* **Image Column:**
  * Use the **Add Picture** control (`AddMediaButton1.Media`) or **Camera** control (`Camera1.Photo`).
  * Save directly with `Patch()`:
    ```powerfx
    Patch(
        Inspections,
        Defaults(Inspections),
        {
            Title: "Site A Check",
            Photo: AddMediaButton1.Media
        }
    )
    ```
* **File Column (PDFs, Docs up to 128 MB):**
  * Use an **Attachments** control (or Modern Form DataCard) and pass `{ FileName: First(attFiles.Attachments).Name, Value: First(attFiles.Attachments).Value }` to the Dataverse File column.

### B. SharePoint Attachments vs. Document Libraries
* SharePoint List **Attachments** work inside a Form control (`SubmitForm()`), **but** cannot be patched directly via `Patch()` from a Canvas App.
* **Best Practice for SharePoint:** For multiple documents or custom UIs, upload files to a **SharePoint Document Library** via a **Power Automate flow** (passing `Base64` or `JSON(Image, JSONFormat.IncludeBinaryData)`).

---

## 2. Offline Capabilities: The Two Approaches

Field workers (inspectors, delivery drivers, technicians in basements) often lose internet connectivity. Power Apps supports offline apps in **two very different ways**:

### Approach A: Dataverse Mobile Offline Profiles *(2026 Enterprise Standard)*
* **How it works:** Built natively into **Dataverse + Power Apps Mobile** (iOS/Android/Windows).
* **Setup (Zero manual `SaveData` code!):**
  1. Enable **Can be taken offline** on your Dataverse tables.
  2. In **Power Platform Admin Center (PPAC)** → **Offline profiles**, define *which rows* sync to the device (e.g., *"Only Work Orders assigned to Me for the next 7 days"*).
  3. Enable **Offline** in your Canvas App Settings → **Upcoming / General → Offline**.
* **Why it's superior:**
  * Your `Filter()`, `Patch()`, and `LookUp()` formulas stay **100% identical**—Dataverse automatically reads/writes to the local SQLite device cache when offline and syncs deltas when back online!
  * Built-in **conflict resolution** (server wins or client wins) and automatic background sync.

### Approach B: Manual Offline (`Connection.Connected` + `SaveData` / `LoadData`)
Use this **only** when your data source is **SharePoint / SQL** (not Dataverse), or you need custom lightweight local caching on mobile:

```powerfx
// 1. On App Start / Screen Visible: load from server if online, else load local cache
If(
    Connection.Connected,
    ClearCollect(colLocalTasks, Tasks);
    SaveData(colLocalTasks, "TasksCache"),
    LoadData(colLocalTasks, "TasksCache", true)
);

// 2. When user saves a record:
If(
    Connection.Connected,
    Patch(Tasks, Defaults(Tasks), { Title: txtTitle.Value }),
    // Queue offline changes in a separate pending collection!
    Collect(colPendingSync, { Title: txtTitle.Value, CreatedAt: Now() });
    SaveData(colPendingSync, "PendingSyncCache");
    Notify("Saved offline. Will sync when online.", NotificationType.Information)
);
```

> ⚠️ **Important Limitations of `SaveData` / `LoadData`:**
> * Works **only** in the **Power Apps Mobile App** (iOS/Android/Windows)—**does NOT work in standard desktop web browsers** (due to browser storage/security limits)!
> * Has storage size limits (~10–30 MB depending on device) and **no built-in conflict resolution** (you must build the sync loop yourself when `Connection.Connected` becomes `true`).
