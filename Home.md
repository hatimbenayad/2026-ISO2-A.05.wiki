# SESCAM Radiodiagnostics and Medical Imaging Management System

Software Engineering II · UCLM · Academic Year 2026/2027  
Group: 2026-ISO2-A.05  
Coordinator: Hatim Ben Ayad

## Project overview

We are developing a management system for the SESCAM Radiodiagnostics
and Medical Imaging Service.

The system supports patients, physicians, administrative/admissions
personnel, and system administrators. Its scope includes diagnostic
orders, appointment management, procedure execution, diagnostic reports,
medical images, and integration with external hospital systems.

The project follows the Unified Process: use-case driven, iterative
and incremental, and architecture-centric.

This wiki is the entry point to our project documentation. It links
requirements, models, planning, meeting records, decisions, and
development evidence.

> **Evaluator Quick Links:**
> - **Desktop User Manual:** [`docs/USER_MANUAL.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/USER_MANUAL.md) (Executable JAR + Live Demo Role Switcher)
> - **Testing & Maintenance Plans:** [`docs/TESTING_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/TESTING_PLAN.md) · [`docs/MAINTENANCE_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/MAINTENANCE_PLAN.md)
> - **Latest Release & Decisions:** [Release `v1.0.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v1.0.0) · [`DECISIONS.md` (`D-001`–`D-032`)](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md)
> - **Master Traceability & Test Evidence:** [Master RTM (`RF01–RF32`)](Requirements-and-use-cases#6-master-requirements-traceability-matrix-rtm) · [Test Reports & Screenshots](Test-Reports) · [Testing Part (`P1–P3`)](#testing-part)

## Current progress

Last updated: 15 December 2026

| Area | Current position |
|---|---|
| Repository and workflow | Git Flow enforced on `develop` and `main`; Releases `v0.0.1`, `v0.1.0`, `v0.2.0`, `v0.3.0`, and **`v1.0.0`** published (`d7646f4` / PR `#238`). |
| Project documentation | Wiki structure, Meeting Minutes (`01–12`), `DECISIONS.md` (`D-001–D-032`), `USER_MANUAL.md`, `TESTING_PLAN.md`, `MAINTENANCE_PLAN.md`, `AI_TOKEN_LOG.md`, and `Time_Tracking_ISO2_A05.xlsx` synced. |
| Requirements & Use Cases | `RF01–RF32` mapped to `CU01–CU32` across 4 human roles and 4 external actors (`E01–E04`) with `D-029` & `D-032` reconciliations. |
| Analysis & Design | All BCE communication diagrams (`CU01–CU32`) and `It1`/`It2`/`It3` component design diagrams completed. |
| Implementation & Launcher | `common-contracts`, `server`, `client`, and `app` (`RadiodiagnosticsDesktopApp`, Demo Role Switcher, shaded JAR `radiodiagnostics-1.0.0.jar`) implemented across all `CU01–CU32`. |
| Testing & Quality Gate | **843 JUnit 6 tests** passing (`0` failures); **95.69%** line / **91.27%** branch coverage (`>= 80%` / `>= 75%` JaCoCo, `0` Checkstyle violations, `0` SpotBugs bugs, ArchUnit + optional PITest + aggregated Javadoc/JXR site). |
| Delivery 2 (Testing Part) | All 3 Maven repos (`develop` & `hotfix`) and all 3 Theory PDFs **completed & verified** (`84`, `120`, and `31` tests; `96.88%–100%` line coverage). |

## Testing Part

In compliance with **Delivery 2 (Theoretical Exercise 2 & Testing Practicum)**, our 6-member team rotates across three independent verification repositories so no developer tests their own code:

| Problem | Repository Link | Code (`develop`) | Theory PDF | JUnit Tests (`hotfix`) |
|---|---|---|---|---|
| **Problem 1 — Parking Fee Calculator (ET.02.02)** | [ISO2-2026-GrupoA05-Testing-P1](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1) | Pair 1 (Hatim & Felipe) | Pair 2 (Mina & Ayça) | Pair 3 (Berke & Beyza) |
| **Problem 2 — University Scholarships (ET.02.03)** | [ISO2-2026-GrupoA05-Testing-P2](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2) | Pair 2 (Mina & Ayça) | Pair 3 (Berke & Beyza) | Pair 1 (Hatim & Felipe) |
| **Problem 3 — Smart Greenhouse Irrigation (ET.02.04)** | [ISO2-2026-GrupoA05-Testing-P3](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) | Pair 3 (Berke & Beyza) | Pair 1 (Hatim & Felipe) | Pair 2 (Mina & Ayça) |

See [Test Reports — Section 6 (Testing Part)](Test-Reports#6-testing-part-delivery-2--theoretical-exercise--testing-practicum) for full coverage targets ($\ge 80\%$ JaCoCo) and execution tracking.

## Key deadlines

| Deliverable | Deadline |
|---|---|
| Theoretical Assignment 1: UP project planning, Configuration Management Plan, and Quality Assurance Plan | 13 November 2026 *(Submitted)* |
| Progress Test | 14 December 2026 |
| Joint practical submission, including testing and maintenance work + Delivery 2 Moodle ZIP | 15 December 2026 |

## Reading guide

| Page | Contents |
|---|---|
| [Team and roles](Team-and-roles) | Team members, responsibilities, and task ownership. |
| [Minutes of meetings](Minutes-of-meetings) | Meeting records, decisions, agreed tasks, responsible members, and deadlines. |
| [Requirements and use cases](Requirements-and-use-cases) | Human and external actors, functional requirements, RF-to-CU mapping, and client/server diagrams. |
| [Planification](Planification) | Constraints, assumptions, priorities, phases, iterations, effort, costs, and delivery schedule. |
| [Decisions](Decisions) | Access to DECISIONS.md and the reasoning behind project choices. |
| [Test Reports](Test-Reports) | Surefire test execution, JaCoCo coverage metrics, Maven Site staging, and Delivery 2 Testing Part. |
| [Self-assessment and experience](Self‐assessment-and-experience) | Individual reflections and lessons learned throughout the project. |

### Suggested reading order

1. Read “Requirements and use cases” to understand the system scope.
2. Read “Planification” to understand the proposed delivery approach.
3. Read “Test Reports” and “Testing Part” for verification evidence and Delivery 2 repositories.
4. Consult the latest meeting record for current commitments.
5. Follow the linked issues and pull requests to inspect the work.

## Repository and work tracking

- [Repository](https://github.com/hatimbenayad/2026-ISO2-A.05)
- [User Manual (`USER_MANUAL.md`)](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/USER_MANUAL.md)
- [Testing Plan (`TESTING_PLAN.md`)](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/TESTING_PLAN.md) & [Maintenance Plan (`MAINTENANCE_PLAN.md`)](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/MAINTENANCE_PLAN.md)
- [Decision log — DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md)
- [Issues](https://github.com/hatimbenayad/2026-ISO2-A.05/issues) · [Pull requests](https://github.com/hatimbenayad/2026-ISO2-A.05/pulls) · [Project boards](https://github.com/hatimbenayad/2026-ISO2-A.05/projects)

## Team and current assignments

| Member | Role & Primary Focus |
|---|---|
| **Hatim Ben Ayad** | Coordinator, QA Lead, Administrative/Admissions workflows, Wiki & Release management. |
| **Felipe Dionisio** | Secretary, Software Architect, Server Lead, SysAdmin & Audit workflows. |
| **Mina Özdoğan** | Maven Expert, Patient & Physician client workflows, External mock adapters. |
| **Ayça Görgülü** | Maven Expert, Physician workflows, Diagnostic reporting, Black-box test design. |
| **Berke Taha Özdemir** | Git Expert, SCM & Release calendar, Desktop Swing UI & Server workflows. |
| **Beyza Nur Balota** | Git Expert, Constraints & Availability tracking, Backend Services & Persistence. |

## Working approach

- Record meeting decisions and commitments in the wiki.
- Track assigned work through GitHub issues and the project board.
- Develop repository changes on working branches (`feature/...`, `fix/...`).
- Review changes through pull requests before merging into `develop`.
- Link diagram exports and editable model files from the wiki.
- Document significant assumptions and decisions in `DECISIONS.md`.
- Use AI assistance under human direction, review, and responsibility.
