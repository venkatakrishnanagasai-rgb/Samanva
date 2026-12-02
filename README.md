Samanva AI Task Assistant - User Documentation

Samanva AI Task Assistant - User Documentation

# Samanva AI Task Assistant - User Documentation

## Introduction
Samanva pairs intelligent local task analysis with Jira Cloud and optional Atlassian Rovo integration to help engineering teams streamline backlog management and eliminate duplicate work. By eliminating duplicate work before tickets enter the backlog, teams save both AI tokens and manual engineering effort.

## Key Features
- **Local AI Analysis & Matcher (`Kaarvaan`):** Offline semantic task analysis and duplicate detection running directly on Windows and Linux workstations at $0.00 cost (0 credits used), without sending proprietary code or requirements to third-party cloud LLMs.
- **Atlassian OAuth 2.0 (3LO) Authentication:** Connects securely to Jira Cloud via standard Atlassian OAuth 2.0 (3LO) consent flow — **no Atlassian user API tokens are required or collected**.
- **Atlassian Rovo Agent:** Native Rovo agent integration in Jira Cloud (`samanva-task-manager`) to inspect projects, validate task batches, and assist in Jira chat (for sites with Atlassian Rovo enabled).
- **Backlog Duplicate Radar & Sync History:** Detects overlapping tasks, previews every Jira change before writing, tracks synced Jira keys locally (`sync_history`) for both duplicate groups and distinct tasks, and lets you selectively clear/override sync history for loaded tasks.
- **Excel & CSV Batch Import:** Built-in `.xlsx` and `.csv` import for planning tasks locally before human-approved synchronization with Jira.

---

## 1. Desktop Companion Setup

### Download Links (v1.1.0)
- **Windows (x64):** [samanva-windows-x64.zip](https://github.com/venkatakrishnanagasai-rgb/Samanva/releases/download/v1.1.0/samanva-windows-x64.zip)
- **Linux / Ubuntu (x64):** [samanva-ubuntu-x64.tar.gz](https://github.com/venkatakrishnanagasai-rgb/Samanva/releases/download/v1.1.0/samanva-ubuntu-x64.tar.gz)

### Prerequisites
- **Windows:** Windows 10/11 (64-bit), local port `8000` available.
- **Linux:** Ubuntu 22.04+ / Debian-based x64, local port `8000` available.
- No separate Python installation is required — both release packages include the verified standalone runtime and Ed25519 signed integrity manifest.

### Installation & Startup
- **Windows:**
  1. Download and extract `samanva-windows-x64.zip`.
  2. Run `install.bat` (installs to `%ProgramFiles%\Samanva`, verifies package integrity, provisions and trusts the local HTTPS certificate, and creates Start Menu shortcuts).
  3. Launch **Samanva** from the Start Menu (or run `start_samanva.bat`).
  4. The app opens automatically at `https://127.0.0.1:8000/`.
- **Linux (Ubuntu):**
  1. Download and extract `samanva-ubuntu-x64.tar.gz`.
  2. Run `sudo ./install.sh` (installs to `/opt/samanva`, verifies package integrity, provisions the local HTTPS certificate, and registers the Applications menu shortcut).
  3. Launch **Samanva** from your Applications menu (or run `/opt/samanva/start_samanva.sh`).
  4. The app opens automatically at `https://127.0.0.1:8000/`.

---

## 2. Jira Cloud Authorization (OAuth 2.0 3LO) & Required Permissions

Samanva authenticates exclusively via **Atlassian OAuth 2.0 (3LO)**. **Atlassian user API tokens are not required, requested, or accepted.**

### Required OAuth 2.0 Scopes & Jira Permissions

| Scope / Permission | Purpose |
|---|---|
| `read:jira-work` | Read Jira issues, issue types, and verify existing Jira issue keys before syncing. |
| `write:jira-work` | Create approved Jira issues and collaborator subtasks, post review comments, link duplicate/related issues, and update approved fields. |
| `read:jira-user` | Look up assignable Jira users in the target project for accountable owner, collaborator, watcher selection, and `@mention` pills. |
| `read:project:jira` | List accessible Jira Cloud projects in the project selector. |
| `read:board-scope:jira-software` | Read Agile boards and backlog configuration for the selected Jira project. |
| `read:sprint:jira-software` | Read active and future Agile sprints for sprint planning. |
| `write:sprint:jira-software` | Assign approved Jira issues to the selected Agile sprint. |
| **Forge App Scopes** | `storage:app`, `manage:jira-configuration`, `read:jira-work` (used by the Samanva Forge app inside Jira Cloud). |
| **Jira Project Permissions** | The signed-in user must have **Browse Projects**, **Create Issues**, **Edit Issues**, **Assign Issues**, **Add Comments**, and **Link Issues** in the selected Jira project. |

### Step-by-Step Authorization Procedure
1. **Install the Forge App:** Install **Samanva AI Task Assistant** (`com.samanva.jira.assistant`) onto your Jira Cloud site from the Atlassian Marketplace.
2. **Authorize Jira Cloud via OAuth 2.0 (3LO):**
   - Open the Desktop Companion at `https://127.0.0.1:8000/`.
   - In the **Jira connection & project** panel, click **Connect with Atlassian (OAuth 2.0)**.
   - Sign in on `auth.atlassian.com`, choose your Jira Cloud site, and click **Accept** to grant the OAuth scopes listed above.
   - Atlassian redirects back to `https://127.0.0.1:8000/auth/callback` in the same tab. Samanva completes the OAuth code exchange via a stateless token-exchange proxy (no client secrets are stored on the workstation), resolves your site's `cloud_id`, encrypts the OAuth token at rest in local SQLite (`AES-256-GCM`), and displays your signed-in Jira account and accessible projects.
   - **Note:** Connecting is read-only by default — Jira sync stays disabled until you explicitly click **Enable Jira sync**.
3. **Select a Target Project:**
   - Choose your target Jira project (e.g., `SCRUM`) from the **Project** dropdown (or click **Load projects** to refresh).
   - Samanva automatically loads assignable project users and active/future Agile sprints (plus **Keep in backlog**).
4. **Activate Workspace Subscription / Pairing Key:**
   - Because the app is installed via Atlassian Marketplace, your Jira Cloud site receives an active Marketplace evaluation/subscription entitlement managed by the Samanva Forge app (`get-subscription-entitlement` and `manage-subscription-pairing`).
   - Open **Samanva** inside Jira Cloud to generate a single-use pairing code (`smv_code_...`) or view your signed license key (`SMV1...`).
   - In the Desktop Companion's **Workspace subscription** panel, paste the pairing code and click **Pair with Jira code** (or paste the signed license key and click **Activate license token**).

---

## 3. End-to-End Jira Synchronization Testing Procedure

### Sample Files (v1.1.0)
- **Sample Excel Workbook:** [samanva_test_team_dimonds.xlsx](https://github.com/venkatakrishnanagasai-rgb/Samanva/releases/download/v1.1.0/samanva_test_team_dimonds.xlsx)
- **CSV Template:** [task_import_template.csv](https://github.com/venkatakrishnanagasai-rgb/Samanva/releases/download/v1.1.0/task_import_template.csv)
- *(Both files are also bundled inside the `examples/` folder of the release archive.)*

> **Important Note on Excel Templates & Team Member Names:** Please use the Excel/CSV template format from the `examples/` folder (`samanva_test_team_dimonds.xlsx` or `task_import_template.csv`), and make sure the team member names in your sheet (`assignee`, `assigned_by`, `requirement_given_by`, `contributors`) match the actual user names in your connected Jira Cloud project so there are no issues while running Jira sync (owner assignment, collaborator subtasks, watchers, and `@mention` pills).

### Step-by-Step Test Walkthrough
1. **Import Tasks:**
   - In **Bring in tasks**, click **Load sample** or upload `samanva_test_team_dimonds.xlsx` / `task_import_template.csv`.
   - Verify the parsed task rows and columns (`Task`, `Priority`, `Status`, `Owner`, `Due Date`) appear in the **Imported tasks** table.
2. **Run Semantic Duplicate Analysis (`Kaarvaan`):**
   - Click **Analyze with Kaarvaan (Default · 0 credits)**.
   - Verify candidate duplicate groups appear under **Review candidate groups** (with conflict warnings for priority/deadline/owner differences) and non-duplicate items appear as **distinct tasks**.
3. **Review, Save & Preview:**
   - For each candidate duplicate group, choose **Merge identical work**, **Link related work**, or **Keep tasks separate**, select the **Accountable Jira owner**, optional **Collaborators** and **Watchers**, deadline policy, and sprint/backlog target.
   - Click **Save review decision**, then click **Preview Jira changes** to inspect the exact non-destructive action plan (issues to create, subtasks for collaborators, `@mention` comments, and duplicate links).
4. **Enable Sync & Execute:**
   - Click **Enable Jira sync** in the **Jira connection & project** panel (the button toggles to **Disable Jira sync** once enabled).
   - Review the **Final Jira sync** batch summary and click **Sync all approved tasks to Jira**.
   - Verify the returned Jira issue keys (e.g., `PROJ-123`) directly in your Jira Cloud project.
5. **Verify Re-upload Sync History & Override:**
   - Re-upload the same Excel/CSV workbook and click **Analyze** — Samanva automatically displays the previously synced Jira keys from local `sync_history` for both duplicate groups and distinct tasks.
   - Click **Override / Clear sync history** to clear `sync_history` only for the currently loaded tasks if you want to re-sync them as new Jira issues.

---

## 4. Rovo Agent (`samanva-task-manager`)
- **How to locate:** In a Jira Cloud site with Atlassian Rovo enabled (paid Standard/Premium/Enterprise plan), open **Rovo Chat** or **Agents** and select **Samanva Task Manager** (`samanva-task-manager`).
- **How to test:**
  - Ask: *"Get project info for PROJ"* → invokes `get-project-info` and returns project metadata.
  - Ask: *"Prepare a task batch for..."* → invokes `prepare-task-batch` and returns structured batch validation (`status: VALID`).
- *(Optional in Desktop Companion: Paid Jira Cloud sites with Rovo A2A enabled can also click **Connect Atlassian Rovo** and switch the analysis engine from local Kaarvaan to Atlassian Rovo; Jira Free sites automatically use local Kaarvaan at $0.00 cost.)*

---

## 5. Microsoft 365 Excel Add-in Note
- Built-in `.xlsx` and `.csv` batch import is available immediately in the Desktop Companion web UI (`https://127.0.0.1:8000/`).
- The standalone Microsoft 365 Excel Add-in listing on Microsoft AppSource will be published in a future update using the same workspace subscription.

---

## Support & Help
For customer support, technical assistance, or bug reports:
- Support Portal: https://venkatakrishnanagasai.atlassian.net/servicedesk/customer/portal/1
- Email: software.support@samanva.net

## Security Policy
- **OAuth 2.0 (3LO) Only:** Samanva never requests or stores Atlassian user API tokens.
- **Data Protection:** All task analysis runs locally on your workstation. OAuth tokens are encrypted at rest with AES-256-GCM in local SQLite, and no customer task data or intellectual property is stored outside your Jira Cloud environment and local machine.
- **Reporting Vulnerabilities:** Please report security issues to security@samanva.net (response within 48 hours).
