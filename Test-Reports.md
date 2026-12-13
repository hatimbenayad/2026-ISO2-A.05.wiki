# Test Reports & Quality Gate Tracking

> **Project:** SESCAM Radiodiagnostics and Medical Imaging Management System  
> **Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)  
> **Course:** Software Engineering II (ISO2) · Academic Year 2026/2027  
> **Lab Reference:** S.04.02 (Test Report Automation with Maven)  
> **Audit Status:** Release `v0.3.0` Verified (`It4 — Transition`, `12/12/2026`)

---

## 1. Quality Gate Objectives & Policy

In accordance with course standards, our testing infrastructure enforces:
* **Framework:** JUnit 6 Jupiter (`6.1.3`) executed via Maven Surefire Plugin (`3.2.5`).
* **Coverage Engine:** JaCoCo (`0.8.14`) enforcing strict quality thresholds:
  * Minimum **$\ge 75\%$ Line / Instruction Coverage** (official course gate).
  * Minimum **$\ge 70\%$ Branch / Decision Coverage**.
* **Zero-Bypass Policy:** Builds fail if any unit test fails or if coverage drops below thresholds.
* **Multi-Module Reporting:** HTML reports are aggregated across `common-contracts`, `server`, and `client` into `target/staging/index.html`.

---

## 2. Iteration Test & Coverage Evolution

This table is updated in every iteration to demonstrate continuous testing quality up to final submission:

| Date | Iteration & Phase | Commit / PR | Module | Tests Run | Failures | Errors | Line Cov (%) | Branch Cov (%) | Build Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **13/11/2026** | **It1 — Elaboration (`v0.1.0`)** | [`ce341aa`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/ce341aa) (PR #52) | `common-contracts`<br>`server`<br>`client` | 55<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.1%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **20/11/2026** | **It2 — Construction I (Mid-Sprint)** | [`7c6b745`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/7c6b745) (PR #79, #80) | `common-contracts`<br>`server`<br>`client` | 56<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.4%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **24/11/2026** | **It2 — Construction I (Release `v0.2.0`)** | [`v0.2.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.2.0) (PR #118) | `common-contracts`<br>`server`<br>`client` | All It2 Suites | 0 | 0 | $\ge 75.0\%$ | $\ge 70.0\%$ | **RELEASED** |
| **11/12/2026** | **It3 — Construction II (Release `v0.3.0`)** | [`8fbe24e`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.3.0) (PR #215) | `common-contracts`<br>`server`<br>`client` | 90<br>612<br>131 | 0<br>0<br>0 | 0<br>0<br>0 | **88.57%**<br>**98.81%**<br>**95.38%** | **91.86%**<br>**93.81%**<br>**89.46%** | **RELEASED** |
| **15/12/2026** | **It4 — Transition (Final `v1.0.0`)** | Final Submission 2 | All Modules | 833+ | 0 | 0 | $\ge 80.0\%$ | $\ge 75.0\%$ | *TARGET* |

---

## 3. Current Test Execution Summary (As of `v0.3.0` Release — 11/12/2026)

* **Total Tests Executed:** **833 tests** across **112 test suites**
  * `common-contracts`: **90 tests** across 18 suites (Domain entities, DTOs, access roles, admissions, appointments, billing, admin/audit contracts).
  * `server`: **612 tests** across 76 suites (`PatientRegistryService`, `ExaminationOrderService`, `DiagnosticReportService`, `AppointmentService`, `AdmissionsService`, `BillingService`, `AdminService`, `AuditLogService`, mock adapters).
  * `client`: **131 tests** across 18 suites (`MultiRoleNavigationContainer`, `PhysicianWorkspacePanel`, `BillingWorkspacePanel`, `AdmissionsWorkspacePanel`, `PatientAppointmentPanel`, `ClinicalHistoryPanel`, `PdfExportViewerPanel`, `SystemAdminWorkspacePanel`, `AuditDashboardPanel`).
* **Failures / Errors:** **0 Failures · 0 Errors · 0 Skipped** (100% Success Rate).
* **Execution Time:** ~19.3 seconds total (`mvn clean verify`).
* **Live Coverage Breakdown (Verified via JaCoCo CSV on `0.3.0`):**
  * `common-contracts`: **88.57% Line Coverage** (`403 / 455` lines) · **91.86% Branch Coverage** (`79 / 86` branches).
  * `server`: **98.81% Line Coverage** (`1,829 / 1,851` lines) · **93.81% Branch Coverage** (`728 / 776` branches).
  * `client`: **95.38% Line Coverage** (`1,630 / 1,709` lines) · **89.46% Branch Coverage** (`365 / 408` branches).
  * **Overall Bundle:** **96.19% Line Coverage** (`3,862 / 4,015`) · **92.28% Branch Coverage** (`1,172 / 1,270`).
* **Quality Gate Verdict:** All three modules exceed the course requirement ($\ge 75\%$ line, $\ge 70\%$ branch).

---

## 4. How Reports Are Generated (Maven Site Staging)

To generate and inspect the aggregated multi-module test reports locally:

```bash
# Clean, compile, execute tests, and merge reports into staging
mvn clean install site site:stage
```

### Report Directory Structure:
```text
target/staging/
├── index.html                    <-- OPEN THIS FILE (Unified portal)
├── common-contracts/
│   ├── surefire-report.html      <-- Detailed JUnit test execution report
│   └── jacoco/index.html         <-- Submodule coverage report
├── server/
│   ├── surefire-report.html
│   └── jacoco/index.html
└── client/
    ├── surefire-report.html
    └── jacoco/index.html
```

> **Note:** As specified in Lab S.04.02 (Slide 13), do not open `target/site/index.html` directly, as relative module links are only resolved inside `target/staging/`.

### Staged Report Screenshots (`v0.3.0` / `0.4.0-SNAPSHOT` — Verified 12/12/2026)

#### Unified Staging Portal (`target/staging/index.html`)
![Maven Site Staging Portal](images/01-staging-home.png)

#### Surefire Test Execution Reports (`833` Tests · `0` Failures · `0` Errors · `0` Skipped)
| Module | Surefire Report (`surefire-report.html`) |
| :--- | :--- |
| **`common-contracts` (90 tests)** | ![common-contracts Surefire](images/05-common-contracts-surefire.png) |
| **`server` (612 tests)** | ![server Surefire](images/06-server-surefire.png) |
| **`client` (131 tests)** | ![client Surefire](images/07-client-surefire.png) |

#### JaCoCo Coverage Reports (`jacoco/index.html` — Gate $\ge 75\%$ Line / $\ge 70\%$ Branch)
| Module | JaCoCo Coverage Report |
| :--- | :--- |
| **`common-contracts` (88.57% line · 91.86% branch)** | ![common-contracts JaCoCo](images/02-common-contracts-jacoco.png) |
| **`server` (98.81% line · 93.81% branch)** | ![server JaCoCo](images/03-server-jacoco.png) |
| **`client` (95.38% line · 89.46% branch)** | ![client JaCoCo](images/04-client-jacoco.png) |

---

## 5. Failed Test Incidents & Bug Tracking

* **Current Active Test Failures on `develop`:** `0`
* **Resolved Incident:** PR #196 temporarily broke `BillingNavigationTest` compilation by replacing Billing with Admissions in `MultiRoleNavigationContainer`; fixed in [PR #205](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/205) by supporting both workspaces side by side.
* **Policy:** Any test assertion failure or unexpected exception encountered during builds must be documented in a dedicated GitHub Issue and linked in this section.

---

## 6. Testing Part (Delivery 2 — Theoretical Exercise & Testing Practicum)

> **Submission Deadline:** **Tuesday 15/12/2026** (ZIP upload to Virtual Campus)  
> **Independent Verification Rule:** Developers responsible for writing code must not perform testing. The team is organized into 3 rotating pairs across 3 dedicated repositories.

### Cross-Testing Rotational Matrix (Table 1)

| Problem | Specification & Core Rules | Step 1: Program Code (`develop`) | Step 2: Test Design (`PDF Report`) | Step 3: JUnit & JaCoCo $\ge 80\%$ (`hotfix`) | Repository Link |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Problem 1** | **Parking Fee Calculator (ET.02.02)**<br>• First 30 min free (€0.00)<br>• €0.05/min, daily cap €20.00<br>• `exitTime >= entryTime` validation | **Pair 1**<br>Hatim Ben Ayad<br>Felipe Dionisio | **Pair 2**<br>Mina Özdoğan<br>Ayça Görgülü | **Pair 3**<br>Berke Taha Özdemir<br>Beyza Nur Balota | [ISO2-2026-GrupoA05-Testing-P1](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1) |
| **Problem 2** | **University Scholarship Eligibility (ET.02.03)**<br>• Criteria: GPA, Income, Distance, Disability, Siblings<br>• 4 mutually exclusive scholarship categories | **Pair 2**<br>Mina Özdoğan<br>Ayça Görgülü | **Pair 3**<br>Berke Taha Özdemir<br>Beyza Nur Balota | **Pair 1**<br>Hatim Ben Ayad<br>Felipe Dionisio | [ISO2-2026-GrupoA05-Testing-P2](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2) |
| **Problem 3** | **Agricultural Greenhouse Smart Irrigation (ET.02.04)**<br>• Sensor triggers: Soil Moisture, Temp, Rain Forecast<br>• Solar peak radiation protection rules | **Pair 3**<br>Berke Taha Özdemir<br>Beyza Nur Balota | **Pair 1**<br>Hatim Ben Ayad<br>Felipe Dionisio | **Pair 2**<br>Mina Özdoğan<br>Ayça Görgülü | [ISO2-2026-GrupoA05-Testing-P3](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) |

### Branching & Quality Gates in Testing Repositories
* **Program Implementation:** Developed on branch `develop` (completed for P1, P2, and P3).
* **Test Design Reports:** Theory PDFs (TW.02.01 Questions 1–10) completed for P1, P2, and P3.
* **JUnit Test Suites (`hotfix`):** **Completed & Verified** across all 3 repositories (`Testing-P1`: **84 tests, 100% line/branch**; `Testing-P2`: **120 tests, 100% line/branch**; `Testing-P3`: **31 tests, 96.88% line / 100% branch**).
* **Coverage Gate:** Must achieve at least **$\ge 80\%$ Line Coverage** via JaCoCo (`jacoco:check`).
* **Synchronization:** All test results and reports are synchronized with each repository's wiki.

---

## 7. Engineering Effort & Time-Tracking (Weekly Log & RADIT Allocation)

In accordance with course guidelines (*Lab S.04.02 Slide 22: "Always log today's hours in the time-tracking Excel"*), our engineering effort is logged continuously in the versioned Excel workbook:  
📁 `docs/management/Time_Tracking_ISO2_A05.xlsx`

### 7.1 Course Roadmap & Weekly Delivery Milestones
| Week & Dates | Sprint & Scope Focus | Key Technical Deliverables | Quality Gate Status |
| :--- | :--- | :--- | :---: |
| **Week 08 (10/11 – 16/11)** | **It1 Wrap-up & Delivery 1** | Theoretical Exercise 1 submitted on Moodle (13/11); Inception & Elaboration baseline locked (`v0.1.0`). | ✅ **85 Tests Passed** |
| **Week 09 (17/11 – 23/11)** | **It2 Construction I & Lab S.04.02** | Parent POM report configuration; Test Reports Wiki published; 3 Testing repositories scaffolded (P1, P2, P3); CU10–CU18 started (#81–#87). | ✅ **86 Tests Passed** |
| **Week 10 (24/11 – 30/11)** | **Release `v0.2.0` Quality Gate** | Swing UI order entry, diagnostic report services, and mock adapters merged; JaCoCo gate verified; Release `v0.2.0` tagged. | ✅ **Released `v0.2.0`** |
| **Week 11 (01/12 – 07/12)** | **It3 Construction II** | Patient portal, appointments, admissions (`CU20–CU23`), billing, notifications, and audit services (`CU30–CU32` server) merged. | ✅ **757 Tests Passed** |
| **Week 12 (08/12 – 15/12)** | **It3 Release & Transition (`v0.3.0`)** | Admissions (`CU20–CU23`), Billing (`CU24–CU26`), SysAdmin (`CU27–CU29`), Audit (`CU30–CU32`), `It3` design & `v0.3.0` (`#215`); Delivery 2 `hotfix` suites; Lab S.04.02 site (`#218`). | ✅ **833 Tests Passed (`v0.3.0`)** |

---

### 7.2 Cumulative Hours Worked by Team Member (Final 12-Week Semester Actuals)
Total individual target commitment: **60.0 hours / member** (**360.0 hours** total project capacity, 100.0% logged in [`docs/management/Time_Tracking_ISO2_A05.xlsx`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/Time_Tracking_ISO2_A05.xlsx)).

| Team Member | GitHub Handle | Primary Assigned Role | Logged Hours | % Quota Completed | Remaining Hours | Active Responsibility Focus |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Hatim Ben Ayad** | `@hatimbenayad` | Project Coordinator & QA Lead | **60.0 h** | 100.0% | 0.0 h | Coordination, Admissions (`CU19–CU23`), Releases (`v0.1.0–v0.3.0`), P3 PDF & P2 `hotfix` |
| **Felipe Dionisio** | `@Felipe-Dionisio` | Software Architect & Server Lead | **60.0 h** | 100.0% | 0.0 h | `It1/It2/It3` Server design, Audit & Adapters (`CU30–CU32`), P1 code & P2 `hotfix` |
| **Mina Özdoğan** | `@minaOZ` | Maven Expert & SysAdmin Lead | **60.0 h** | 100.0% | 0.0 h | BCE diagrams, `E02/E04` mocks, SysAdmin (`CU27–CU29`), P1 PDF, P2 code & P3 `hotfix` |
| **Ayça Görgülü** | `@aycagorgulu0` | Maven Expert & Billing Lead | **60.0 h** | 100.0% | 0.0 h | BCE diagrams (`CU14–CU17`), Reports & Billing (`CU24–CU26`), P1 PDF, P2 code & P3 `hotfix` |
| **Berke Taha Özdemir** | `@berquepica` | Git Expert & Client UI Engineer | **60.0 h** | 100.0% | 0.0 h | `It2/It3` Client design, Notifications & Multi-Role UI (`CU05–CU09`), P3 code & P1 `hotfix` |
| **Beyza Nur Balota** | `@beyzabalota1` | Git Expert & Backend Engineer | **60.0 h** | 100.0% | 0.0 h | Patient Self-Service (`CU01–CU04`), Orders (`CU10–CU12`), P3 code, P2 PDF & P1 `hotfix` |
| **Team Total** | *All 6 Members* | *Group A.05 Roster* | **360.0 h** | **100.0%** | **0.0 h** | **99 Work Packages Logged (`LOG-001`–`LOG-099`)** |

---

### 7.3 Effort Allocation by RADIT Discipline
Demonstrates balanced engineering distribution across the Unified Process disciplines:

| RADIT Discipline | UP Role Equivalent | Hours Dedicated | % of Total Effort | Key Evidence & Deliverables |
| :--- | :--- | :---: | :---: | :--- |
| **Requirements** | System Analyst | **35.5 h** | 9.9% | RF01–RF32 specifications, Actor matrix, Traceability matrices |
| **Analysis** | Software Architect | **76.5 h** | 21.3% | Boundary-Control-Entity (BCE) communication diagrams (`CU01–CU32`) |
| **Design** | System Designer | **42.0 h** | 11.7% | `common-contracts` DTOs (`#165`) and `It1`/`It2`/`It3` Client & Server Class Diagrams |
| **Implementation** | Programmer / Developer | **81.0 h** | 22.5% | Full `server` & Desktop Swing `client` (`CU01–CU32`) + Delivery 2 implementations |
| **Testing** | Quality Engineer | **80.0 h** | 22.2% | 833 JUnit 6 tests (`96.19%` line cov), Black-Box EP/BVA specs, Delivery 2 `P1–P3` PDF & `hotfix` suites |
| **Configuration** | SCM / DevOps Engineer | **18.5 h** | 5.1% | 3-Module Maven hierarchy, Git Flow protection, CI workflows, Maven Site staging |
| **Management** | Project Coordinator | **26.5 h** | 7.4% | Minutes `01–10`, Releases `v0.0.1–v0.3.0`, Time-tracking Excel, `AI_TOKEN_LOG.md` |
| **Total Project Effort** | *All Disciplines* | **360.0 h** | **100.0%** | Synchronized with `docs/management/Time_Tracking_ISO2_A05.xlsx` |
