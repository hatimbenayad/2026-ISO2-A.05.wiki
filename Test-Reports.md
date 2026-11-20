# Test Reports & Quality Gate Tracking

> **Project:** SESCAM Radiodiagnostics and Medical Imaging Management System  
> **Repository:** [hatimbenayad/2026-ISO2-A.05](https://github.com/hatimbenayad/2026-ISO2-A.05)  
> **Course:** Software Engineering II (ISO2) · Academic Year 2026/2027  
> **Lab Reference:** S.04.02 (Test Report Automation with Maven)  

---

## 1. Quality Gate Objectives & Policy

In accordance with course standards, our testing infrastructure enforces:
* **Framework:** **JUnit 6 Jupiter (`6.1.3`)** executed via Maven Surefire Plugin.
* **Coverage Engine:** **JaCoCo (`0.8.14`)** enforcing strict thresholds:
  * Minimum **$\ge 75\%$ Statement / Instruction Coverage** (official course gate).
  * Minimum **$\ge 70\%$ Branch / Decision Coverage**.
* **Zero-Bypass Policy:** Build fails if any unit test fails or if coverage drops below thresholds.
* **Multi-Module Reporting:** HTML reports are aggregated across `common-contracts`, `server`, and `client` into `target/staging/index.html`.

---

## 2. Iteration Test & Coverage Evolution

This table is updated in every iteration to demonstrate continuous testing quality up to final submission:

| Date | Iteration & Phase | Commit / PR | Module | Tests Run | Failures | Errors | Statement Cov (%) | Branch Cov (%) | Build Status |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **13/11/2026** | **It1 — Elaboration** | [`ce341aa`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/ce341aa) (PR #52) | `common-contracts`<br>`server`<br>`client` | 55<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | 85.1%<br>98.7%<br>0.0% | 88.9%<br>97.6%<br>0.0% | **PASSED** |
| **20/11/2026** | **It2 — Construction I (Mid-Sprint)** | [`7c6b745`](https://github.com/hatimbenayad/2026-ISO2-A.05/commit/7c6b745) (PR #79, #80) | `common-contracts`<br>`server`<br>`client` | 56<br>29<br>1 | 0<br>0<br>0 | 0<br>0<br>0 | **85.4%**<br>**98.7%**<br>0.0% | **88.9%**<br>**97.6%**<br>0.0% | **PASSED** |
| *28/11/2026* | *It2 — Construction I (Release v0.2.0)* | *Target v0.2.0* | `common-contracts`<br>`server`<br>`client` | *TBD* | *0* | *0* | *&ge; 75.0%* | *&ge; 70.0%* | *PLANNED* |
| *08/12/2026* | *It3 — Construction II (Release v0.3.0)* | *Target v0.3.0* | *All Modules* | *TBD* | *0* | *0* | *&ge; 75.0%* | *&ge; 70.0%* | *PLANNED* |
| *15/12/2026* | *It4 — Transition (Final v1.0.0)* | *Final Submission 2* | *All Modules* | *TBD* | *0* | *0* | *&ge; 80.0%* | *&ge; 75.0%* | *PLANNED* |

---

## 3. Current Test Execution Summary (As of 20/11/2026)

* **Total Tests Executed:** **86 tests**
  * `common-contracts`: **56 tests** (Domain entities: `User`, `Role`, `AuthSession`, `Patient`, `ExaminationOrder`, DTOs, and edge cases).
  * `server`: **29 tests** (`InMemoryPatientRepository` and `PatientRegistryService`).
  * `client`: **1 smoke test**.
* **Failures / Errors:** **0 Failures · 0 Errors · 0 Skipped** (100% Success Rate).
* **Execution Time:** ~7.7 seconds total.

### Live Coverage Breakdown (Verified via JaCoCo CSV):
* **`common-contracts`:** **85.4% Statement Coverage** (995 / 1,165 instructions) · **88.9% Branch Coverage** (48 / 54 branches).
* **`server`:** **98.7% Statement Coverage** (369 / 374 instructions) · **97.6% Branch Coverage** (41 / 42 branches).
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

* **Current Active Test Failures:** **0**
* *Policy:* Any test assertion failure or unexpected exception encountered during builds must be documented in a dedicated GitHub Issue and linked in this section.