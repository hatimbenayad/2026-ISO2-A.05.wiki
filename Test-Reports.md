# Test Reports & Quality Gate Tracking

> **Project:** SESCAM Radiodiagnostics and Medical Imaging Management System  
> **Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)  
> **Course:** Software Engineering II (ISO2) · Academic Year 2026/2027  
> **Lab Reference:** S.04.02 (Test Report Automation with Maven)  
> **Audit Status:** `It4 — Transition` **Released [`v1.0.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v1.0.0)** (`main` @ `d7646f4`, `PR #238`; synced on `develop` @ `PR #239` / `PR #240`)

---

## 1. Quality Gate Objectives & Policy

In accordance with course standards, `AGENTS.md`, and [`docs/TESTING_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/TESTING_PLAN.md), our testing infrastructure enforces:
* **Framework:** JUnit 6 Jupiter (`6.1.3`) executed via Maven Surefire Plugin (`3.2.5`).
* **Coverage Engine:** JaCoCo (`0.8.14`) enforcing strict quality thresholds across every bundle:
  * Minimum **$\ge 80\%$ Line / Instruction Coverage** (upgraded in `#225` from course $\ge 75\%$ baseline).
  * Minimum **$\ge 75\%$ Branch / Decision Coverage** (upgraded in `#225` from $\ge 70\%$).
* **Architecture & Static Analysis Gate (`-Pquality`):** `ArchUnit 1.5.1` boundary tests, `Checkstyle` (`3.6.0` / `10.21.4`), and `SpotBugs` (`4.10.5.0`) requiring `0` violations and `0` bugs, plus optional `PITest` (`1.30.2`) mutation testing via `-Pmutation`.
* **Zero-Bypass Policy:** Builds fail if any unit test fails, architecture fitness breaks (`D-017`), or coverage drops below thresholds.
* **Multi-Module Reporting:** HTML reports are aggregated across `common-contracts`, `server`, `client`, and `app` into `target/staging/index.html` (including Javadoc `apidocs/` and JXR `xref/`).

---

## 2. Iteration Test & Coverage Evolution

This table is updated in every iteration to demonstrate continuous testing quality up to final submission:

| Date | Iteration & Phase | Commit / PR | Module | Tests Run | Failures | Errors | Line Cov (%) | Branch Cov (%) | Build Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **13/11/2026** | **It1 — Elaboration (`v0.1.0`)** | [`ce341aa`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/ce341aa) (PR #52) | `common-contracts`<br>`server`<br>`client` | 55<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.1%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **20/11/2026** | **It2 — Construction I (Mid-Sprint)** | [`7c6b745`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/7c6b745) (PR #79, #80) | `common-contracts`<br>`server`<br>`client` | 56<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.4%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **24/11/2026** | **It2 — Construction I (Release `v0.2.0`)** | [`v0.2.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.2.0) (PR #118) | `common-contracts`<br>`server`<br>`client` | All It2 Suites | 0 | 0 | $\ge 75.0\%$ | $\ge 70.0\%$ | **RELEASED** |
| **11/12/2026** | **It3 — Construction II (Release `v0.3.0`)** | [`8fbe24e`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.3.0) (PR #215) | `common-contracts`<br>`server`<br>`client` | 90<br>612<br>131 | 0<br>0<br>0 | 0<br>0<br>0 | **88.57%**<br>**98.81%**<br>**95.38%** | **91.86%**<br>**93.81%**<br>**89.46%** | **RELEASED** |
| **13/12/2026** | **It4 — Transition (`0.4.0-SNAPSHOT` / `v1.0.0` Prep)** | [`PR #230–#232`](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/232) | `common-contracts`<br>`server`<br>`client`<br>`app` | 90<br>614<br>133<br>5 | 0<br>0<br>0<br>0 | 0<br>0<br>0<br>0 | **88.74%**<br>**98.81%**<br>**94.42%**<br>**92.36%** | **88.30%**<br>**93.81%**<br>**87.26%**<br>**83.33%** | **PASSED (`-Pquality`)** |
| **14/12/2026** | **It4 — Final Release (`v1.0.0`)** | [`d7646f4`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v1.0.0) (PR #238) | `common-contracts`<br>`server`<br>`client`<br>`app` | 90<br>615<br>133<br>5 | 0<br>0<br>0<br>0 | 0<br>0<br>0<br>0 | **88.74%**<br>**98.83%**<br>**94.42%**<br>**92.57%** | **88.30%**<br>**93.92%**<br>**87.26%**<br>**83.33%** | **RELEASED (`v1.0.0`)** |

---

## 3. Current Test Execution Summary (Release `v1.0.0` Verified — `.\mvnw.cmd -B -Pquality clean verify`)

* **Total Tests Executed (`116` Suites):** **843 tests** (`0` failures, `0` errors, `0` skipped):
  * `common-contracts` (`18` suites): **90 tests** (Domain entities, DTOs, access roles, admissions, appointments, billing, admin/audit contracts).
  * `server` (`77` suites): **615 tests** (`PatientRegistryService`, `ExaminationOrderService`, `DiagnosticReportService`, `AppointmentService`, `AdmissionsService`, `BillingService`, `UserAccountService`, `ModalityCatalogService`, `ExamTypeCatalogService`, `AuditTrailService`, `BackupService`, `AdapterConfigurationService`, `NotificationHistoryService`, mock adapters, and `ArchitectureFitnessTest`).
  * `client` (`19` suites): **133 tests** (`MultiRoleNavigationContainer`, `MainWindowFrame`, `PhysicianWorkspacePanel`, `BillingWorkspacePanel`, `AdmissionsWorkspacePanel`, `PatientAppointmentView`, `ClinicalHistoryPanel`, `PdfExportViewerPanel`, `SystemAdminWorkspacePanel`, `AuditDashboardPanel`, and `ClientArchitectureTest`).
  * `app` (`2` suites): **5 tests** (`EndToEndWorkflowTest` full lifecycle & `D-015`/`D-018` boundaries + `RadiodiagnosticsDesktopAppTest`).
* **Static Analysis & Mutation Quality Checks:**
  * **Checkstyle (`3.6.0` / `10.21.4`):** **0 violations** across all modules (`MethodLength <= 120`, `CyclomaticComplexity <= 12`).
  * **SpotBugs (`4.10.5.0`):** **0 bugs** across all modules (`Max` effort, `Medium` threshold).
  * **PITest (`-Pmutation`, `common-contracts` spot-check):** **120 / 143 mutants killed (`84%` mutation coverage, `94%` test strength)**.
* **Live Coverage Breakdown (Verified via JaCoCo CSV on `1.0.0`):**
  * `common-contracts`: **88.74% Line Coverage** (`410 / 462` lines) · **88.30% Branch Coverage** (`83 / 94` branches).
  * `server`: **98.83% Line Coverage** (`1,856 / 1,878` lines) · **93.92% Branch Coverage** (`742 / 790` branches).
  * `client`: **94.42% Line Coverage** (`1,641 / 1,738` lines) · **87.26% Branch Coverage** (`363 / 416` branches).
  * `app`: **92.57% Line Coverage** (`137 / 148` lines) · **83.33% Branch Coverage** (`15 / 18` branches).
  * **Combined Reactor Bundle:** **95.69% Line Coverage** (`4,044 / 4,226`) · **91.27% Branch Coverage** (`1,203 / 1,318`).
* **JaCoCo Exclusion Note (`client/pom.xml`):** `MainWindowFrame.class` (Swing AWT frame bootstrap) and `NoOpOrderService.class` (offline UI prototype stub) are explicitly excluded in `client/pom.xml` from `jacoco:check`, while live multi-module desktop wiring is directly tested in `app/` (`RadiodiagnosticsDesktopAppTest`, `EndToEndWorkflowTest`, `92.57%` line coverage).
* **Quality Gate Verdict:** Every module exceeds the hardened `80%` line / `75%` branch threshold (`AGENTS.md` + `#225`).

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
├── apidocs/index.html            <-- Aggregated Java 21 Javadoc across all modules
├── xref/index.html               <-- Aggregated source XRef (linked from Checkstyle)
├── xref-test/index.html          <-- Aggregated test source XRef
├── surefire-report.html          <-- Aggregate Surefire report
├── spotbugs.html                 <-- Aggregate SpotBugs report
├── common-contracts/
│   ├── surefire-report.html
│   ├── jacoco/index.html
│   ├── checkstyle.html
│   ├── spotbugs.html
│   └── taglist.html
├── server/                       <-- (surefire-report, jacoco, checkstyle, spotbugs, taglist)
├── client/                       <-- (surefire-report, jacoco, checkstyle, spotbugs, taglist)
└── app/                          <-- (surefire-report, jacoco, checkstyle, spotbugs, taglist)
```

> **Note:** As specified in Lab S.04.02 (Slide 13), do not open `target/site/index.html` directly, as relative module links are only resolved inside `target/staging/`.

### Staged Report Screenshots (`v0.3.0` Baseline Staging Archive — `833` -> `843` Tests in `v1.0.0`)

> *Note: The visual captures below were taken from `target/staging/index.html` on `v0.3.0` (`833` tests across `common-contracts`, `server`, `client`); Section 3 above records the live final `v1.0.0` verification (`843` tests across all `4` modules including `app/`, under the upgraded `>= 80% / >= 75%` gate and `-Pquality`).*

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
| **Week 12 (08/12 – 15/12)** | **It3 Release, Transition & `v1.0.0`** | Admissions (`CU20–CU23`), Billing (`CU24–CU26`), SysAdmin (`CU27–CU29`), Audit (`CU30–CU32`), `It3` design, `v0.3.0` (`#215`), `app/` launcher, `-Pquality`, `site:stage`, Delivery 2 `hotfix` suites, and **Release `v1.0.0`** (`PR #238`). | ✅ **843 Tests Passed (`v1.0.0`)** |

---

### 7.2 Cumulative Hours Worked by Team Member (Final 12-Week Semester Actuals)
Total individual target commitment: **60.0 hours / member** (**360.0 hours** total project capacity, 100.0% logged in [`docs/management/Time_Tracking_ISO2_A05.xlsx`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/Time_Tracking_ISO2_A05.xlsx)).

| Team Member | GitHub Handle | Primary Assigned Role | Logged Hours | % Quota Completed | Remaining Hours | Active Responsibility Focus |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Hatim Ben Ayad** | `@hatimbenayad` | Project Coordinator & QA Lead | **60.0 h** | 100.0% | 0.0 h | Coordination, Admissions (`CU19–CU23`), Releases (`v0.1.0–v1.0.0`), P3 PDF & P2 `hotfix` |
| **Felipe Dionisio** | `@Felipe-Dionisio` | Software Architect & Server Lead | **60.0 h** | 100.0% | 0.0 h | `It1/It2/It3` Server design, Audit & Adapters (`CU30–CU32`), P1 code & P2 `hotfix` |
| **Mina Özdoğan** | `@minaOZ` | Maven Expert & SysAdmin Lead | **60.0 h** | 100.0% | 0.0 h | `It2` BCE (`CU10–CU13, CU16, CU18`), `E02/E04` mocks (`#85`), SysAdmin (`CU27–CU29`), P1 PDF, P2 code & P3 `hotfix` |
| **Ayça Görgülü** | `@aycagorgulu0` | Maven Expert & Billing Lead | **60.0 h** | 100.0% | 0.0 h | BCE diagrams (`CU14, CU15, CU17`), Reports & Billing (`CU24–CU26`), P1 PDF, P2 code & P3 `hotfix` |
| **Berke Taha Özdemir** | `@berquepica` | Git Expert & Client UI Engineer | **60.0 h** | 100.0% | 0.0 h | `It2/It3` Client design, Notifications & Multi-Role UI (`CU05–CU09`), P3 code & P1 `hotfix` |
| **Beyza Nur Balota** | `@beyzabalota1` | Git Expert & Backend Engineer | **60.0 h** | 100.0% | 0.0 h | Patient Self-Service (`CU01–CU04`), Orders (`CU10–CU12`, `CU16`), P3 code, P2 PDF & P1 `hotfix` |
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
| **Testing** | Quality Engineer | **80.0 h** | 22.2% | 843 JUnit 6 tests (`95.69%` line / `91.27%` branch cov), Black-Box EP/BVA specs, Delivery 2 `P1–P3` PDF & `hotfix` suites |
| **Configuration** | SCM / DevOps Engineer | **18.5 h** | 5.1% | 4-Module Maven hierarchy (`app/` wrapper), Git Flow protection, `-Pquality` CI checks, Javadoc/JXR Maven Site staging |
| **Management** | Project Coordinator | **26.5 h** | 7.4% | Minutes `01–12`, Releases `v0.0.1–v1.0.0`, Time-tracking Excel, `AI_TOKEN_LOG.md` |
| **Total Project Effort** | *All Disciplines* | **360.0 h** | **100.0%** | Synchronized with `docs/management/Time_Tracking_ISO2_A05.xlsx` |

---

## 8. AI Token Telemetry & HITL Review Summary (`D-024`)

In accordance with Decision `D-024` and `#114`, generative AI assistance across Inception through Transition is tracked in [`docs/management/AI_TOKEN_LOG.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/AI_TOKEN_LOG.md) using the project's empirical token model ($\text{Prompts} \times 400 + \text{Context Files} \times 1{,}200 + \text{Generated LOC} \times 25$):

- **Cumulative Estimated Tokens:** **$979{,}550$ tokens** across 32 Copilot, Gemini CLI, and Claude-assisted engineering sessions (`It0–It4` + Delivery 2).
- **Human-in-the-Loop (HITL) Review Effort:** **$50.25$ hours** of human specification authoring, architectural validation, and PR verification ($\approx 39\%$ review latency, inside `D-014`'s budgeted `35%–45%` envelope).
- **Governance Documents:** [`docs/TESTING_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/TESTING_PLAN.md) · [`docs/MAINTENANCE_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/MAINTENANCE_PLAN.md) · [`docs/management/AI_TOKEN_LOG.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/AI_TOKEN_LOG.md)
