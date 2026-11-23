# Test Reports & Quality Gate Tracking

> **Project:** SESCAM Radiodiagnostics and Medical Imaging Management System  
> **Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)  
> **Course:** Software Engineering II (ISO2) · Academic Year 2026/2027  
> **Lab Reference:** S.04.02 (Test Report Automation with Maven)  
> **Audit Status:** Continuous Quality Gate Verification (Iteration 2 — Construction I)

---

## 1. Quality Gate Objectives & Policy

In accordance with course standards, our testing infrastructure enforces:
* **Framework:** JUnit 6 Jupiter (`6.1.3`) executed via Maven Surefire Plugin.
* **Coverage Engine:** JaCoCo (`0.8.14`) enforcing strict quality thresholds:
  * Minimum **$\ge 75\%$ Statement / Instruction Coverage** (official course gate).
  * Minimum **$\ge 70\%$ Branch / Decision Coverage**.
* **Zero-Bypass Policy:** Builds fail if any unit test fails or if coverage drops below thresholds.
* **Multi-Module Reporting:** HTML reports are aggregated across `common-contracts`, `server`, and `client` into `target/staging/index.html`.

---

## 2. Iteration Test & Coverage Evolution

This table is updated in every iteration to demonstrate continuous testing quality up to final submission:

| Date | Iteration & Phase | Commit / PR | Module | Tests Run | Failures | Errors | Statement Cov (%) | Branch Cov (%) | Build Status |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **13/11/2026** | **It1 — Elaboration** | [`ce341aa`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/ce341aa) (PR #52) | `common-contracts`<br>`server`<br>`client` | 55<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.1%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **20/11/2026** | **It2 — Construction I (Mid-Sprint)** | [`7c6b745`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/7c6b745) (PR #79, #80) | `common-contracts`<br>`server`<br>`client` | 56<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.4%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **28/11/2026** | **It2 — Construction I (Release v0.2.0)** | Target `v0.2.0` | `common-contracts`<br>`server`<br>`client` | TBD | 0 | 0 | $\ge 75.0\%$ | $\ge 70.0\%$ | *PLANNED* |
| **08/12/2026** | **It3 — Construction II (Release v0.3.0)** | Target `v0.3.0` | All Modules | TBD | 0 | 0 | $\ge 75.0\%$ | $\ge 70.0\%$ | *PLANNED* |
| **15/12/2026** | **It4 — Transition (Final v1.0.0)** | Final Submission 2 | All Modules | TBD | 0 | 0 | $\ge 80.0\%$ | $\ge 75.0\%$ | *PLANNED* |

---

## 3. Current Test Execution Summary (As of 20/11/2026)

* **Total Tests Executed:** **86 tests**
  * `common-contracts`: **56 tests** (Domain entities: `User`, `Role`, `AuthSession`, `Patient`, `ExaminationOrder`, DTOs, and edge cases).
  * `server`: **29 tests** (`InMemoryPatientRepository` and `PatientRegistryService`).
  * `client`: **1 smoke test**.
* **Failures / Errors:** **0 Failures · 0 Errors · 0 Skipped** (100% Success Rate).
* **Execution Time:** ~7.7 seconds total.
* **Live Coverage Breakdown (Verified via JaCoCo CSV):**
  * `common-contracts`: **85.4% Statement Coverage** (995 / 1,165 instructions) · **88.9% Branch Coverage** (48 / 54 branches).
  * `server`: **98.7% Statement Coverage** (369 / 374 instructions) · **97.6% Branch Coverage** (41 / 42 branches).
* **Quality Gate Verdict:** Both modules significantly exceed the course requirement ($\ge 75\%$ line, $\ge 70\%$ branch).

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
│   ├── surefire.html             <-- Detailed JUnit test execution report
│   └── jacoco/index.html         <-- Submodule coverage report
├── server/
│   ├── surefire.html
│   └── jacoco/index.html
└── client/
    ├── surefire.html
    └── jacoco/index.html
```

> **Note:** As specified in Lab S.04.02 (Slide 13), do not open `target/site/index.html` directly, as relative module links are only resolved inside `target/staging/`.

---

## 5. Failed Test Incidents & Bug Tracking

* **Current Active Test Failures:** `0`
* **Policy:** Any test assertion failure or unexpected exception encountered during builds must be documented in a dedicated GitHub Issue and linked in this section.

---

## 6. Testing Part (Delivery 2 — Theoretical Exercise & Testing Practicum)

> **Submission Deadline:** **Tuesday 15/12/2026** (ZIP upload to Virtual Campus)  
> **Independent Verification Rule:** Developers responsible for writing code must not perform testing. The team is organized into 3 rotating pairs across 3 dedicated repositories.

### Cross-Testing Rotational Matrix (Table 1)

| Problem | Specification & Core Rules | Step 1: Program Code (`develop`) | Step 2: Test Design (`PDF Report`) | Step 3: JUnit 6 & JaCoCo $\ge 80\%$ (`hotfix`) | Repository Link |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Problem 1** | **Parking Fee Calculator (ET.02.02)**<br>• First 30 min free (€0.00)<br>• €0.05/min, daily cap €20.00<br>• `exitTime >= entryTime` validation | **Pair 1**<br>Hatim Ben Ayad<br>Felipe Dionisio | **Pair 2**<br>Mina Alimohammadi<br>Ayça Beril Gümüş | **Pair 3**<br>Berke Taha Özdemir<br>Beyza Nur Topuz | [ISO2-2026-GrupoA05-Testing-P1](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1) |
| **Problem 2** | **University Scholarship Eligibility (ET.02.03)**<br>• Criteria: GPA, Income, Distance, Disability, Siblings<br>• 4 mutually exclusive scholarship categories | **Pair 2**<br>Mina Alimohammadi<br>Ayça Beril Gümüş | **Pair 3**<br>Berke Taha Özdemir<br>Beyza Nur Topuz | **Pair 1**<br>Hatim Ben Ayad<br>Felipe Dionisio | [ISO2-2026-GrupoA05-Testing-P2](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2) |
| **Problem 3** | **Agricultural Greenhouse Smart Irrigation (ET.02.04)**<br>• Sensor triggers: Soil Moisture, Temp, Rain Forecast<br>• Solar peak radiation protection rules | **Pair 3**<br>Berke Taha Özdemir<br>Beyza Nur Topuz | **Pair 1**<br>Hatim Ben Ayad<br>Felipe Dionisio | **Pair 2**<br>Mina Alimohammadi<br>Ayça Beril Gümüş | [ISO2-2026-GrupoA05-Testing-P3](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) |

### Branching & Quality Gates in Testing Repositories
* **Program Implementation:** Developed on branch `develop`.
* **JUnit 6 Test Suites:** Implemented on a dedicated branch named **`hotfix`** branched off `develop`.
* **Coverage Gate:** Must achieve at least **$\ge 80\%$ Statement Coverage** via JaCoCo on all critical business logic methods.
* **Synchronization:** All test results and reports are synchronized with each repository's wiki.

---

## 7. Engineering Effort & Time-Tracking (Weekly Log & RADIT Allocation)

In accordance with course guidelines (*Lab S.04.02 Slide 22: "Always log today's hours in the time-tracking Excel"*), our engineering effort is logged continuously in the versioned Excel workbook:  
📁 `docs/management/Time_Tracking_ISO2_A05.xlsx`

### 7.1 Course Roadmap & Weekly Delivery Milestones
| Week & Dates | Sprint & Scope Focus | Key Technical Deliverables | Quality Gate Status |
| :--- | :--- | :--- | :---: |
| **Week 08 (10/11 – 16/11)** | **It1 Wrap-up & Delivery 1** | Theoretical Exercise 1 submitted on Moodle (13/11); Inception & Elaboration baseline locked. | ✅ **85 Tests Passed** |
| **Week 09 (17/11 – 23/11)**<br>*(Current Sprint)* | **It2 Construction I & Lab S.04.02** | Parent POM report configuration; Test Reports Wiki published; 3 Testing repositories scaffolded (P1, P2, P3); Implementation of CU10–CU18 started (#81–#87). | ✅ **86 Tests Passed** |
| **Week 10 (24/11 – 30/11)** | **Release v0.2.0 Quality Gate** | Maintenance reports with Maven; Swing UI order entry and backend services merged; JaCoCo gate verified; Release `v0.2.0` tagged. | ⏳ *In Progress* |
| **Week 11 (01/12 – 07/12)** | **It3 Construction II** | Diagnostic reports & patient communication workflows; Release `v0.3.0`; Delivery 2 test suites implemented on `hotfix`. | 📅 *Scheduled* |
| **Week 12 (08/12 – 15/12)** | **Final Submission & Transition** | Delivery 2 Testing Practicum (ZIP with 3 PDFs to Moodle); $\ge 75\%$ global coverage gate; Final v1.0.0 release. | 🎯 **Target Deadline: 15/12** |

---

### 7.2 Cumulative Hours Worked by Team Member (As of Week 09 / Mid-Sprint)
Total individual target commitment: **60.0 hours / member** (360.0 hours total project capacity).

| Team Member | GitHub Handle | Primary Assigned Role | Logged Hours | % Quota Completed | Remaining Hours | Active Responsibility Focus |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| **Hatim Ben Ayad** | `@hatimbenayad` | Project Coordinator & QA Lead | **42.0 h** | 70.0% | 18.0 h | Test reports automation, Wiki management, Delivery 2 repos setup |
| **Felipe Dionisio** | `@Felipe-Dionisio` | Software Architect & Server Lead | **40.0 h** | 66.7% | 20.0 h | Component design class diagrams, interface contracts, Server Lead |
| **Mina Alimohammadi** | `@minaOZ` | Maven Expert & Physician Lead | **38.0 h** | 63.3% | 22.0 h | BCE communication diagrams, mock external adapters (E02/E04) (#85) |
| **Ayça Beril Gümüş** | `@aycagorgulu0` | Maven Expert & Patient Lead | **37.0 h** | 61.7% | 23.0 h | BCE communication diagrams, DiagnosticReportService backend (#84) |
| **Berke Taha Özdemir** | `@berquepica` | Developer & Client UI Engineer | **35.5 h** | 59.2% | 24.5 h | Desktop Swing UI scaffold, Physician order workspace views (#83) |
| **Beyza Nur Topuz** | `@beyzabalota1` | Developer & Backend Engineer | **35.0 h** | 58.3% | 25.0 h | ExaminationOrderService, In-memory concurrent persistence (#82) |
| **Team Total** | *All 6 Members* | *Group A.05 Roster* | **227.5 h** | **63.2%** | **132.5 h** | **60 Work Packages Logged (Healthy Semester Pace)** |

---

### 7.3 Effort Allocation by RADIT Discipline
Demonstrates balanced engineering distribution across the Unified Process disciplines:

| RADIT Discipline | UP Role Equivalent | Hours Dedicated | % of Total Effort | Key Evidence & Deliverables |
| :--- | :--- | :---: | :---: | :--- |
| **Requirements** | System Analyst | **25.5 h** | 11.2% | RF01–RF32 specifications, Actor matrix, Traceability matrices |
| **Analysis** | Software Architect | **45.0 h** | 19.8% | Boundary-Control-Entity (BCE) communication diagrams (#62–#69) |
| **Design** | System Designer | **24.5 h** | 10.8% | Server Component Design Class Diagram (`It2-server-design.svg`, #72) |
| **Implementation** | Programmer / Developer | **51.5 h** | 22.6% | PatientRegistryService, ExaminationOrderService, Swing Desktop UI (#81–#85) |
| **Testing** | Quality Engineer | **48.0 h** | 21.1% | 86 JUnit 6 tests, JaCoCo gates ($\ge 75\%/\ge 70\%$), Black-Box matrices (#74) |
| **Configuration** | SCM / DevOps Engineer | **18.5 h** | 8.1% | 3-Module Maven hierarchy, Git Flow protection, CI workflows, Maven Site |
| **Management** | Project Coordinator | **14.5 h** | 6.4% | Minutes of meetings 01–05, Supervision prep, Time-tracking Excel |
| **Total Project Effort** | *All Disciplines* | **227.5 h** | **100.0%** | Synchronized with `Time_Tracking_ISO2_A05.xlsx` |