# 04 — Hands-On Lab: Build an AI Builder Custom GPT Prompt (25 Minutes)

Create a structured **AI Builder Custom Prompt** that analyzes a `Leave Request` reason and returns deterministic **JSON** (`urgency`, `category`, `suggestedReply`), then test and connect it!

---

### Step 1: Create the Custom Prompt
1. Open [make.powerapps.com](https://make.powerapps.com) → left sidebar **AI hub** (under *More*) → **Prompts** → **Build your own prompt**.
2. Name it **`Leave Request Analyzer`**.
3. Add two **Input variables**:
   * `reasonText` (Text)
   * `totalDays` (Number)
4. Paste this prompt into the editor (inserting your two input variables where marked):
   ```text
   You are an HR assistant. Analyze the employee leave request below and classify it.
   Leave Reason: {{reasonText}}
   Total Days: {{totalDays}}

   Return a JSON object with:
   - category: one of ["Medical", "Family", "Vacation", "Emergency", "Other"]
   - urgency: one of ["Low", "Medium", "High"]
   - suggestedReply: a polite 1-sentence acknowledgement for the manager.
   ```
5. Under **Output** (top-right of prompt editor), switch from `Text` to **`JSON`** and click **Settings** → set **Temperature** to **`0`** (for consistent, deterministic results).

---

### Step 2: Test & Save
1. In the **Sample data** panel on the right, enter:
   * `reasonText`: `"My father was hospitalized unexpectedly and I need to travel tonight."`
   * `totalDays`: `4`
2. Click **Test prompt** and verify it returns clean JSON (`"category": "Emergency"`, `"urgency": "High"`).
3. Click **Save custom prompt**.

---

### Step 3: Call It from a Canvas App (or Power Automate)
* **In Canvas App:**
  1. Left sidebar **Data** → **+ Add data** → **AI models** → select **`Leave Request Analyzer`**.
  2. Add a **Modern Button** (`OnSelect`):
     ```powerfx
     Set(
         gblAnalysis,
         'Leave Request Analyzer'.Predict(txtReason.Value, Value(txtDays.Value))
     );
     ```
  3. Display `gblAnalysis.Text` (or `ParseJSON(gblAnalysis.Text).urgency` if returning JSON text) in a **Modern Badge**!
* *(Note: If your Trial environment doesn't have AI Builder trial credits activated yet, click **Start AI Builder trial** under AI hub.)*
