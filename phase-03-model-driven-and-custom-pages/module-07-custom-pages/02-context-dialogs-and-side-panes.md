# 02 — Passing Context, Dialogs & Side Panes

---

## 1. Passing Record Context Into a Custom Page

Suppose a user opens a **`Leave Request`** Main Form in your Model-Driven App and clicks a **"Request Extension"** button that opens a Custom Page dialog. How does the Custom Page know *which* `Leave Request` record was open?

### Reading Context Inside the Custom Page
Power Apps automatically passes URL/navigation parameters (`recordId` and `entityName`) into the Custom Page, which you read using **`Param()`** in `App.Formulas` or `App.OnStart`:

```powerfx
// App.Formulas inside the Custom Page
RecordIdParam = Param("recordId");

SelectedLeaveRequest = If(
    !IsBlank(RecordIdParam),
    LookUp(
        'Leave Requests',
        'Leave Request' = GUID(RecordIdParam)
    ),
    Blank()
);
```
> ⚠️ **Important:** `Param("recordId")` returns a **Text string** (e.g., `"3f2504e0-..."`), whereas Dataverse primary keys are **GUID** types. Always wrap it in **`GUID(...)`** before comparing in `LookUp()`!

---

## 2. Navigating *Out* of a Custom Page (Back to MDA)

Inside a Custom Page, `Navigate()` works for **both** Dataverse tables and Views:

```powerfx
// Navigate to a specific Model-Driven Record Form
Navigate(SelectedLeaveRequest);

// Navigate to a Table's Default View (grid)
Navigate('Leave Requests');

// Close a Custom Page Dialog / go back to the previous MDA page
Back();
```

---

## 3. Opening a Custom Page as a Modal Dialog or Side Pane

While a **Full Page** Custom Page is added directly in the Modern App Designer's Site Map, opening a Custom Page as a **Modal Dialog** or **Side Pane** from a **Command Bar button** uses a small, standard JavaScript Web Resource (`Xrm.Navigation.navigateTo` or `Xrm.App.sidePanes`):

### A. Open as a Center Modal Dialog (`Xrm.Navigation.navigateTo`)
```javascript
function openCustomPageDialog(primaryControl) {
    const recordId = primaryControl.data.entity.getId().replace(/[{}]/g, "");

    const pageInput = {
        pageType: "custom",
        name: "ca_leaverejectdialog_a1b2c", // Logical name of your Custom Page!
        entityName: "ca_leaverequest",
        recordId: recordId
    };

    const navigationOptions = {
        target: 2, // 2 = Open in Dialog (1 = Inline)
        width: { value: 50, unit: "%" },
        height: { value: 60, unit: "%" },
        position: 1, // 1 = Center, 2 = Side
        title: "Reject Leave Request"
    };

    Xrm.Navigation.navigateTo(pageInput, navigationOptions).then(
        function () {
            // Refresh the MDA form after the user closes the dialog!
            primaryControl.data.refresh(false);
        }
    );
}
```

### B. Open as a Persistent Right-Side Pane (`Xrm.App.sidePanes`)
```javascript
async function openHelperSidePane() {
    const pane = await Xrm.App.sidePanes.createPane({
        title: "Leave Policy Assistant",
        paneId: "LeavePolicyPane",
        canClose: true,
        width: 400
    });

    await pane.navigate({
        pageType: "custom",
        name: "ca_leavepolicyassistant_x9y8z"
    });
}
```
> 💡 **Why `primaryControl.data.refresh(false)` matters:** When a Custom Page dialog updates a Dataverse record and calls `Back()` to close, the underlying Model-Driven Form won't show the new values until you refresh it in the `.then()` promise callback!
