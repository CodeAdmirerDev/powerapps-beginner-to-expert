# 01 — Copilot in Power Apps, Plan Designer & Generative UX

---

## 1. Plan Designer (Copilot for Solution Architecture)

In modern Power Platform (2025–2026), you don't just prompt *"make a single screen"*. With **Plan Designer** (`make.powerapps.com` → **Start with a plan**):
1. Describe a business problem (or upload a legacy diagram/doc): *"Build an Employee Onboarding & IT Asset Request system with manager approvals and IT provisioning."*
2. Copilot generates:
   * **User Roles & Stories** (Employee, Manager, IT Admin)
   * **Proposed Dataverse Data Model** (Tables, Columns, `1:N` / `N:N` Relationships—editable visually before creation!)
   * **Recommended Solutions** (e.g., a Canvas App for Employees, a Model-Driven App for IT Admins, and Power Automate flows).
3. You review, refine, and click **Create** to scaffold the entire Solution!

---

## 2. Copilot for Makers Inside Canvas Studio

* **Natural Language → Power Fx:** In the formula bar, click the **Copilot** icon and type *"Filter Leave Requests where Approval Status is Pending and Total Days is greater than 3, sorted newest first"* → generates valid delegable Power Fx.
* **Data/Screen Generation:** Generate responsive Galleries or Modern Forms directly from a Dataverse table.
* **App Descriptions & Documentation:** Auto-generate readable summaries for apps and formulas inside Solutions.

---

## 3. Copilot for End Users (In-App AI UX)

### A. Smart Paste & Form Fill Assistance
* **Form Fill Assistance (MDA & Canvas):** Users can paste an unstructured email or Slack message (e.g., *"Hi, I'm taking leave Dec 20–24 for family travel in Engineering"*) into a Form, and Copilot **automatically parses and populates** `Start Date`, `End Date`, `Department`, and `Reason`—highlighting suggestions for user review before saving!

### B. Copilot Side Pane (Model-Driven Apps) & Copilot Control (Canvas Apps)
* Allows users to ask natural-language questions about the app's Dataverse data:
  * *"How many Pending leave requests are in Engineering this month?"*
  * *"Summarize the latest notes on Account Contoso."*
* **Security:** Copilot **strictly respects the logged-in user's Dataverse Security Roles**—it will never reveal rows the user doesn't have Read access to!
