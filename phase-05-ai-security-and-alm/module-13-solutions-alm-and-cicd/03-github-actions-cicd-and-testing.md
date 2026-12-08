# 03 — GitHub Actions CI/CD & Automated Testing

---

## 1. Service Principal Setup (Headless Authentication)

CI/CD pipelines should **never** use a human's username/password (MFA will break it!). Instead:
1. Create an **App Registration** in Microsoft Entra ID (`PowerPlatform-CICD-SPN`) with a Client Secret (or Federated Identity / OIDC).
2. Grant it Power Platform API permissions (or register via `pac admin create-service-principal`).
3. In **Power Platform Admin Center (PPAC)** → each Environment (`Dev`, `Test`, `Prod`) → **Settings → Users + permissions → Application users → + New app user** → assign **System Administrator** security role.

---

## 2. GitHub Actions CI/CD Workflow (`export` → `unpack` → `deploy`)

Microsoft provides official actions under **`microsoft/powerplatform-actions`**:

### A. Export & Commit to Git (`dev-to-git.yml`)
```yaml
name: Export Solution from Dev to Git
on:
  workflow_dispatch:

jobs:
  export:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4

      - name: Export Unmanaged Solution
        uses: microsoft/powerplatform-actions/export-solution@v1
        with:
          environment-url: ${{ vars.DEV_ENV_URL }}
          app-id: ${{ vars.SPN_APP_ID }}
          client-secret: ${{ secrets.SPN_CLIENT_SECRET }}
          tenant-id: ${{ vars.TENANT_ID }}
          solution-name: HRLeaveManagement
          managed: false
          solution-output-file: out/HRLeaveManagement.zip

      - name: Unpack Solution for Git Diff
        uses: microsoft/powerplatform-actions/unpack-solution@v1
        with:
          solution-file: out/HRLeaveManagement.zip
          solution-folder: solutions/HRLeaveManagement
          solution-type: Unmanaged

      - name: Commit Unpacked Source
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add solutions/HRLeaveManagement
          git commit -m "Sync HRLeaveManagement from Dev" || exit 0
          git push
```

### B. Build Managed & Deploy to Prod (`deploy-to-prod.yml`)
1. **`pack-solution`** (`solution-type: Managed`) from `solutions/HRLeaveManagement`.
2. **`checker`** (Solution Checker static analysis—fail build on Critical/High issues!).
3. **`import-solution`** into `Prod` using `--deployment-settings-file config/prod-settings.json` (which injects Prod Environment Variables & Connection References!).

---

## 3. Automated Testing: Power Apps Test Engine (Playwright)

In 2026, you don't have to test Canvas Apps & Model-Driven Apps manually before every release:
* **Power Apps Test Engine** (open-source CLI built on **Playwright** and integrated into `pac test run`) lets you write YAML/Power Fx UI tests:
  ```yaml
  testSuite:
    testSuiteName: LeaveRequestSmokeTest
    testCases:
      - testCaseName: SubmitLeaveRequest
        testSteps: |
          SetProperty(txtDays.Text, "3");
          Select(btnSubmit);
          Assert(lblStatus.Text = "Pending", "Status should be Pending");
  ```
* Run `pac test run` inside your GitHub Actions **Test/UAT** stage before promoting to Production!
