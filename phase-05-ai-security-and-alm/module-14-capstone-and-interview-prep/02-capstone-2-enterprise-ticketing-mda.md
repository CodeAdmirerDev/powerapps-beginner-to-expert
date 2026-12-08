# 02 — Capstone Project 2: Enterprise IT Ticketing & Asset System

> **Level:** Advanced (Modules 02, 06, 07, 11, 12)  
> **Stack:** Model-Driven App (MDA), Custom Page, Dataverse (`1:N` + Manual `N:N`), Business Process Flow, Power Fx Command Bar, AI Builder Custom Prompt, RBAC Security Roles

---

## 1. Business Requirements
Build an internal IT Service Desk & Hardware Asset Management portal where:
1. IT Agents manage Tickets through a 4-stage lifecycle (`New → Triage → In Progress → Resolved`).
2. Assets (Laptops, Monitors) are assigned to Employees over time (tracking assignment history!).
3. An **AI Builder Prompt** automatically classifies incoming ticket descriptions (`Hardware`, `Software`, `Network`, `Access`) and suggests priority (`Low/Medium/High`) in JSON.
4. Agents get a sleek **Custom Page** Executive Dashboard + **Quick Escalate** Command Bar button.

---

## 2. Data Model (Dataverse)

* **`IT Ticket`** (User/Team): `Ticket #` (AutoNumber), `Subject`, `Description`, `Category` (Global Choice), `Priority` (Choice), `AI Summary` (Text), `Affected Asset` (Lookup → `Asset`).
* **`Asset`** (Organization or User/Team): `Asset Tag` (**Alternate Key!**), `Serial Number`, `Model`, `Purchase Date` (**Date Only**), `Status` (Available / Assigned / Retired).
* **`Asset Assignment`** (**Manual `N:N` Intersect Table!**):
  * Lookup → `Asset`
  * Lookup → `User` (Employee)
  * `Assigned Date` (Date Only), `Returned Date` (Date Only), `Condition Notes` (Text)
  *(Why Manual `N:N`? Because Native `N:N` cannot store `Assigned Date` / `Returned Date`!)*

---

## 3. Key Features to Implement
1. **Model-Driven App (`IT Service Portal`):**
   * **Main Form** on `Asset` with a **Subgrid** showing `Asset Assignments` history.
   * **Quick View Form** on `IT Ticket` showing `Asset Model & Serial Number` from the linked `Asset`.
   * **Quick Find View** tuned to only 4 indexed columns (`Ticket #`, `Subject`, `Asset Tag`, `Owner`).
2. **Business Process Flow (`Ticket Resolution Flow`):**
   * 4 Stages with required gating fields (`Category` & `Priority` required before leaving *Triage*).
   * Remember to grant Read/Write on the **BPF table** in your `IT Agent` Security Role!
3. **Power Fx Command Bar Button:**
   * `Escalate to P1` button on `IT Ticket` Main Form (`Visible` only when `Priority <> High`), updating `Priority = High` and notifying the user.
4. **Custom Page (`IT Operations Overview`):**
   * Added as the landing page in the MDA Site Map with live KPI cards and `Navigate('IT Tickets')` drill-down.
5. **AI Builder Auto-Triage:**
   * Custom GPT Prompt (`Temperature = 0`, `JSON` output) triggered via Power Automate when a new Ticket is created, populating `Category`, `Priority`, and `AI Summary`.
