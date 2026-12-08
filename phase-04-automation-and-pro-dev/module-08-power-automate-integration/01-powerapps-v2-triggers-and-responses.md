# 01 — Calling Flows from Power Apps (`Power Apps (V2)` & Returning JSON)

---

## 1. The `Power Apps (V2)` Trigger

Always choose **`Power Apps (V2)`** (never the legacy V1 trigger).
* **Explicit Typed Inputs:** You define clean input parameters (`Text`, `Number`, `Yes/No`, `Email`, `Date`, `File`).
* **Calling from Power Fx:**
  ```powerfx
  // Synchronous call (waits for Respond to a PowerApp or flow)
  Set(
      gblFlowResult,
      GenerateReportFlow.Run(
          drpDepartment.Selected.'Department Name',
          Text(dpStart.SelectedDate, "yyyy-mm-dd")
      )
  );
  ```
* **Timeout Limit:** Synchronous calls from Power Apps to Power Automate have a **120-second (2-minute)** HTTP timeout. If a flow takes longer, return immediately (`Respond` early) or run it asynchronously!

---

## 2. Returning Data Back to Power Apps

### Option A: `Respond to a PowerApp or flow` (Standard)
* Returns scalar outputs (`Text`, `Number`, `Boolean`) back to Power Fx.
* **How to return a Table/Array (Pro Pattern):**
  `Respond to a PowerApp or flow` doesn't have a native "Table" output type—so convert your JSON array to a **Text string** (`string(outputs('Select_Items'))`), return it as `jsonPayload` (Text), and parse it in Power Apps with **`ParseJSON()`**:
  ```powerfx
  ClearCollect(
      colReportRows,
      ForAll(
          Table(ParseJSON(GenerateReportFlow.Run("IT").jsonpayload)) As row,
          {
              Name: Text(row.Value.name),
              TotalDays: Value(row.Value.days)
          }
      )
  )
  ```

### Option B: HTTP `Response` Action *(Premium)*
* Can return a native typed JSON schema directly, **but** requires a Premium license and does not authenticate via the Power Apps connector context cleanly in all scenarios—so **V2 + `Respond to a PowerApp or flow` + `ParseJSON()`** is the cleanest 2026 pattern.

---

## 3. Security: Run-Only Users & Connection Context

When a user clicks a button in a Canvas App that triggers a flow:
* By default, Power Apps asks the end user to **sign in** to every connector inside the flow (using the *end user's* permissions).
* **What if the flow needs to write to a restricted Admin table or SharePoint folder the user doesn't have direct access to?**
  * Go to the Flow's details page → **Run only users** → **Edit** → switch the connection from *"Provided by run-only user"* to **"Use this connection (Service Account)"**.
  * *(Note: For Dataverse triggers/actions inside Solutions, use **Connection References** owned by a Service Principal / Service Account.)*
