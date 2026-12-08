# 04 — Hands-On Lab: React PCF Control & `pac` CLI (30 Minutes)

Build and test a **React Virtual PCF Control** locally on your machine using `pac` CLI and Node.js!

---

### Prerequisites
* **Node.js (LTS)** installed (`node -v`)
* **Power Platform CLI (`pac`)** installed (`winget install Microsoft.PowerPlatformCLI` or via VS Code *Power Platform Tools* extension)

---

### Step 1: Scaffold a React PCF Control
Open a terminal and run:
```bash
mkdir StarRatingPCF && cd StarRatingPCF
pac pcf init --namespace Contoso --name StarRating --template field --framework react --run-npm-install
```

---

### Step 2: Inspect `ControlManifest.Input.xml`
Open `StarRating/ControlManifest.Input.xml` and verify the bound property:
```xml
<property name="sampleProperty" display-name-key="Rating" description-key="Rating 1 to 5" of-type="Whole.None" usage="bound" required="true" />
```
*(Change `of-type="SingleLine.Text"` to `of-type="Whole.None"` if you want to bind it to a Whole Number column!)*

---

### Step 3: Build a Clean React Component (`RatingView.tsx`)
Create `StarRating/RatingView.tsx`:
```tsx
import * as React from "react";

export interface IRatingProps {
    rating: number;
    disabled: boolean;
    onChange: (newRating: number) => void;
}

export const RatingView: React.FC<IRatingProps> = ({ rating, disabled, onChange }) => {
    return (
        <div style={{ display: "flex", gap: "6px", fontSize: "22px", cursor: disabled ? "default" : "pointer" }}>
            {[1, 2, 3, 4, 5].map((star) => (
                <span
                    key={star}
                    onClick={() => !disabled && onChange(star)}
                    style={{ color: star <= rating ? "#FFB900" : "#C8C6C4" }}
                    role="button"
                    aria-label={`Rate ${star} stars`}
                >
                    ★
                </span>
            ))}
        </div>
    );
};
```

---

### Step 4: Wire `index.ts`
In `StarRating/index.ts`:
* Store `private currentValue = 0;` and `private notifyOutputChanged: () => void;`.
* In `updateView(context)`:
  ```ts
  this.currentValue = context.parameters.sampleProperty.raw ?? 0;
  return React.createElement(RatingView, {
      rating: this.currentValue,
      disabled: context.mode.isControlDisabled,
      onChange: (val: number) => {
          this.currentValue = val;
          this.notifyOutputChanged();
      }
  });
  ```
* In `getOutputs()`:
  ```ts
  return { sampleProperty: this.currentValue };
  ```

---

### Step 5: Test Live in the Browser Harness!
```bash
npm start watch
```
Your browser opens the **PCF Test Harness**—click the stars and watch **`Data Outputs`** update live in real time!
*(When ready to push to your Dev environment: `pac auth create` → `pac pcf push --publisher-prefix ca`.)*
