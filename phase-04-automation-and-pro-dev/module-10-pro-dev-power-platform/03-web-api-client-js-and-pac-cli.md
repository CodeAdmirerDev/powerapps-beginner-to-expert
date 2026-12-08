# 03 — Dataverse Web API, Client Scripting (`formContext`) & `pac` CLI

---

## 1. Dataverse Web API (OData v4)

Every Dataverse environment exposes an OData v4 REST API at:
`https://<your-org>.api.crm.dynamics.com/api/data/v9.2/`

### Common Operations
* **GET (Query with `$select`, `$filter`, `$top`):**
  ```http
  GET /api/data/v9.2/ca_leaverequests?$select=ca_name,ca_totaldays&$filter=ca_approvalstatus eq 100000001&$top=10
  ```
* **POST (Create + Bind a Lookup with `@odata.bind`):**
  ```json
  POST /api/data/v9.2/ca_leaverequests
  {
    "ca_startdate": "2026-12-20T00:00:00Z",
    "ca_enddate": "2026-12-22T00:00:00Z",
    "ca_Department@odata.bind": "/ca_departments(00000000-0000-0000-0000-000000000001)"
  }
  ```
  *(Notice `@odata.bind`! That's how you set a Lookup column via the Web API using the target entity set's plural name and GUID.)*
* **PATCH (Upsert with Alternate Key):**
  ```http
  PATCH /api/data/v9.2/accounts(ca_customercode='CUST-101')
  ```

---

## 2. Client-Side JavaScript in Model-Driven Forms (`formContext`)

When Business Rules aren't enough (e.g., regex validation, calling `Xrm.WebApi`, opening Custom Page dialogs), attach a **JavaScript Web Resource** to a Form's `OnLoad`, `OnChange`, or `OnSave` event.

> ⚠️ **Important:** Always check **"Pass execution context as first parameter"** in the Form event handler—never use the deprecated global `Xrm.Page`!

```javascript
var Contoso = Contoso || {};
Contoso.LeaveForm = {
    onLoad: function (executionContext) {
        const formContext = executionContext.getFormContext();
        const statusAttr = formContext.getAttribute("ca_approvalstatus");

        if (statusAttr && statusAttr.getValue() === 100000002) {
            // Lock End Date if already Approved
            const endDateCtrl = formContext.getControl("ca_enddate");
            if (endDateCtrl) endDateCtrl.setDisabled(true);
        }
    },

    onEndDateChange: function (executionContext) {
        const formContext = executionContext.getFormContext();
        const start = formContext.getAttribute("ca_startdate").getValue();
        const end = formContext.getAttribute("ca_enddate").getValue();

        const endCtrl = formContext.getControl("ca_enddate");
        if (start && end && end < start) {
            endCtrl.setNotification("End Date cannot be before Start Date.", "dateErr1");
        } else {
            endCtrl.clearNotification("dateErr1");
        }
    }
};
```

---

## 3. Essential Power Platform CLI (`pac`) Commands

Install via `winget install Microsoft.PowerPlatformCLI` or the VS Code **Power Platform Tools** extension:

```bash
# Authenticate to an environment
pac auth create --environment https://yourorg.crm.dynamics.com

# List environments & switch
pac env list
pac auth select --index 1

# Scaffold a React PCF control
pac pcf init -ns Contoso -n MyControl -t field -fw react

# Scaffold a C# Plugin project
pac plugin init

# Export & unpack a Solution into Git-friendly XML/source files!
pac solution export --path ./MySolution.zip --name MySolution --managed false
pac solution unpack --zipfile ./MySolution.zip --folder ./src
```

*(Bonus Pro-Dev Tool: **XrmToolBox** — free Windows desktop suite with **FetchXML Builder**, **Plugin Registration Tool**, **SQL 4 CDS**, and **Metadata Browser**.)*
