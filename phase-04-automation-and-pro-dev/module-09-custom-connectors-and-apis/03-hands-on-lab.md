# 03 — Hands-On Lab: Build & Call a Custom Connector in Power Apps (20 Minutes)

Create a working Custom Connector inside your Solution using a free public REST API (`jsonplaceholder.typicode.com`) and call it directly from a Canvas App!

---

### Step 1: Create the Custom Connector
1. Open [make.powerapps.com](https://make.powerapps.com) → **Solutions** → open your Solution.
2. Click **+ New → Automation → Custom connector**.
3. Name it **`JSONPlaceholder Users API`**.
4. **General Tab:**
   * **Scheme:** `HTTPS`
   * **Host:** `jsonplaceholder.typicode.com`
   * **Base URL:** `/`
5. **Security Tab:**
   * Authentication type: **No authentication** → click **Definition** tab.

---

### Step 2: Define an Action (`GetUsers`)
1. Under **Actions**, click **+ New action**:
   * **Summary:** `Get Users`
   * **Description:** `Retrieves a list of sample users`
   * **Operation ID:** `GetUsers` *(This becomes the Power Fx method name!)*
2. Under **Request**, click **+ Import from sample**:
   * **Verb:** `GET`
   * **URL:** `https://jsonplaceholder.typicode.com/users`
   * Click **Import**.
3. Under **Response**, click **+ default** → **+ Import from sample**:
   * Paste this sample JSON array in the **Body**:
     ```json
     [
       {
         "id": 1,
         "name": "Leanne Graham",
         "username": "Bret",
         "email": "Sincere@april.biz"
       }
     ]
     ```
   * Click **Import**.
4. Click **Create connector** (top right).

---

### Step 3: Test the Connector
1. Go to the **Test** tab → click **+ New connection** → **Create** (it refreshes the page, then reopen the connector → **Test**).
2. Click **Test operation** next to `GetUsers`.
3. Verify you get **`Status (200)`** and a JSON array of 10 users!

---

### Step 4: Call It from a Canvas App!
1. Open any Canvas App in your environment → left sidebar **Data** → **+ Add data** → search **`JSONPlaceholder Users API`** and add it.
2. Add a **Vertical Gallery** (`galUsers`) and set its **`Items`** property to:
   ```powerfx
   IfError(
       JSONPlaceholderUsersAPI.GetUsers(),
       Notify("API Error: " & FirstError.Message, NotificationType.Error);
       Table()
   )
   ```
3. Inside the gallery, bind two labels to `ThisItem.name` and `ThisItem.email`—notice you get **full IntelliSense** for `name`, `email`, and `username`!
