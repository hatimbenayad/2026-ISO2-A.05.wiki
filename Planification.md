# Project Planning

Status: Final Baseline + Transition Reconciliation (§1–§14)  
Last updated: 13/12/2026

## 1. Planning approach

The team adopts a **Disciplined Unified Process (UP)** combined with **time-boxed agile iterations** and **RADIT discipline-based effort estimation** (**R**equirements, **A**nalysis, **D**esign, **I**mplementation, **T**esting):

- **Use-Case Driven & Architecture-Centric:** All 32 functional requirements (`RF01–RF32`) map 1:1 to Client Use Cases (`CU01–CU32`) per the Wiki mapping and are consolidated into Server Use Cases (`SCU01–SCU13`). Architectural risks and external healthcare integrations (`SSO`, `EHR`, `Admissions`, `RIS/PACS`) are addressed early in **Elaboration (`It1`)** via a multi-module Maven baseline (`common-contracts`, `server`, `client` per `D-017`).
- **Iterative & Incremental Lifecycle:** Development is organized across four UP phases (**Inception, Elaboration, Construction, Transition**) divided into six iterations (`It0` through `ItN`), each producing a verifiable release tagged under Semantic Versioning 2.0.0 (`v0.0.1` to `v1.0.0`).
- **AI-Augmented Spec-Driven Estimation (HITL):** Following `C14`, `C15`, `D-004`, and `D-014`, effort is estimated per use-case group across all five RADIT disciplines both **without AI (770 person-hours)** and **with AI assistance (360 person-hours)** at a baseline engineering rate of **€25/hour**, explicitly accounting for human review, verification, and Git Flow Pull Request approval latency.

## 2. Constraints and assumptions

| ID | Type | Constraint / assumption | Source / justification | Planning impact | Status |
|---|---|---|---|---|---|
| C01 | Constraint | Core development must be done in Java, using Visual Studio / VS Code (`D-003`) and Visual Paradigm (`D-005`) as primary environments (with Eclipse as spec reference). | Spec p.4; DECISIONS.md (D-003, D-005) | Standardized across all members with GitHub Copilot and academic Visual Paradigm licenses (available on the Virtual Campus, p.4 footnote 2). | Confirmed |
| C02 | Constraint | Each component must be treated as an individual Maven submodule or package within a root multi-module architecture. | Spec p.7; DECISIONS.md (D-017) | System builds under `es.uclm.esi.iso2:radiodiagnostics` (`common-contracts`, `server`, `client`) with Maven Wrapper (`D-019`). | Confirmed |
| C03 | Constraint | A Git Flow branching model must be enforced. Direct commits to the `main` and `develop` branches are prohibited and all integrations go through peer-reviewed Pull Requests. | Spec p.9; D-009 | Every change reaching `develop`/`main` needs a peer-reviewed PR. Schedule accounts for human review latency (p.5). | Confirmed |
| C04 | Constraint | Component versioning must follow Semantic Versioning 2.0.0 and be mirrored across Git Flow release and feature branches. | Spec p.9; target releases formalized during planning (p.7) | Explicit target versions defined for each milestone using SemVer (`v0.0.1` to `v1.0.0`). | Confirmed |
| C05 | Constraint | Client-server architecture supporting desktop clients (Windows, Linux, macOS) and mobile clients (Android, iOS, iPadOS), with web-based accessibility featuring DICOM-compliant medical image viewers. | Spec p.1 | Presentation interfaces are decoupled cleanly inside `client`, consuming DTOs and contracts from `common-contracts`. | Confirmed |
| C06 | Constraint | The system must support integration with external healthcare services: corporate SSO, EHR, patient administration and admission systems, and the departmental RIS/PACS platform, using DICOM, HL7 and FHIR. | Spec p.1; D-008, D-012 | Integration interfaces and deterministic mock adapters are isolated on `common-contracts` / `server`. | Confirmed |
| C07 | Constraint | The project follows the Unified Software Development Process: use-case driven, iterative and incremental, and architecture-centric. Each iteration addresses its allocated use cases. | Spec p.3; p.6 (footnote 14) | Work is organized in iterations driven by use cases (`CU01–CU32`). | Confirmed |
| C08 | Constraint | All identified functional requirements must be rigorously fulfilled, covering the four user roles: Patient, Physician, Administrative/Admissions Personnel and System Administrator. | Spec p.1–3 | All 32 functional requirements (`RF01–RF32`) are mapped 1:1 to `CU01–CU32`. | Confirmed |
| C09 | Constraint | Functional and non-functional requirements must be derived from software product quality attributes (Quality by Design) in compliance with ISO/IEC 25010. | Spec p.9 | Product quality attributes govern requirements derivation and the Software Quality Assurance Plan. | Confirmed |
| C10 | Constraint | The team repository must be configured with institutional UCLM student accounts, and the GitHub account of the assigned laboratory instructor must be added as a contributor. | Spec p.6 | Repository `hatimbenayad/2026-ISO2-A.05` hosts full academic audit evidence. | Confirmed |
| C11 | Constraint | Written minutes must be kept for all collaborative meetings. All decisions and agreed deliverables must map to GitHub Issues, and progress must be tracked on a GitHub Projects Kanban board. | Spec p.6 | Every meeting has minutes, and every decision/deliverable links to tracked GitHub Issues. | Confirmed |
| C12 | Constraint | All planning deliverables, supporting project records, meeting minutes, use-case specifications, analysis models, Markdown descriptors, Visual Paradigm project files and effort tables must be hyperlinked from the GitHub Wiki. | Spec p.5–6 | The GitHub Wiki serves as the primary navigation and evaluation guide. | Confirmed |
| C13 | Constraint | All operational assumptions and design decisions must be formally documented with written justifications in the theoretical project report, on the GitHub wiki, and in `DECISIONS.md`. | Spec p.3; D-013 | Decisions `D-001`–`D-032` are synchronized across the repository and Wiki. | Confirmed |
| C14 | Constraint | Development roles and responsibilities must be delineated, distinguishing activities reserved for human engineers from tasks delegated to automated executor agents. | Spec p.3; D-014 | Engineers design interfaces, diagrams, and test cases; AI assists implementation and boilerplate under human review. | Confirmed |
| C15 | Constraint | Students shall utilize AI agents to develop the modules/components required to satisfy all functional requirements. Effort estimations must reflect AI acceleration while discounting optimism bias. | Spec p.7; p.6; D-014 | AI estimates explicitly reserve 30–35% human time for prompting, verification, debugging, and PR review. | Confirmed |
| C16 | Constraint | The repository wiki must conclude with a "Self-Assessment and Experience" section in which all team members document an individualized self-appraisal and critical reflection. | Spec p.7 | Placed in the Wiki section for all 6 members prior to Dec 15. | Confirmed |
| C17 | Constraint | Theoretical Assignment 1 (project planning under the UP, SCM Plan, SQA Plan) must be submitted via Moodle by 13 November. | Spec p.9; D-016 | Completed before November 13, 2026. | Confirmed |
| C18 | Constraint | The practical laboratory deliverable is evaluated through GitHub repository evidence (wiki, commit records, task tracking boards, GitHub Insights) and is submitted on 15 December 2026. | Spec p.9; D-016 | Final lab milestone completes on December 15, 2026. | Confirmed |
| A01 | Assumption | One Functional Requirement maps to one Client Use Case (1:1). | Spec p.5 (assignment-provided, advised) | 32 client use cases (`CU01–CU32`) matching `RF01–RF32` 1:1. | Confirmed |
| A02 | Assumption | One Use Case is realized within one and only one development iteration (1:1). | Spec p.5 (assignment-provided, advised). The Spec encourages loosely coupled modules (p.8). | Each use case (`CU01–CU32`) is scheduled cleanly in a dedicated iteration. | Confirmed |
| A03 | Assumption | The lifecycle comprises Iteration 0 during Inception, intermediate use-case iterations (`It1–It4`), and a final Iteration N during Transition (integration, testing, deployment, user manual). | Spec p.5 (assignment-provided, advised) | Six structured iterations: `It0`, `It1`, `It2`, `It3`, `It4`, `ItN`. | Confirmed |
| A04 | Assumption | Fixed human labor cost of EUR 1,000 for Iteration 0 and EUR 2,000 for Iteration N. These figures cover human labor only; tooling and model licensing fees are added on top. | Spec p.5 (assignment-provided, advised) | Anchors `It0` (40h) and `ItN` (80h) at €25/h, plus €60 AI tooling fees. | Confirmed |
| A05 | Assumption | One working week is 40 billable hours for a full-time consultant. AI agents work asynchronously, bounded by human review, verification, and merge approvals. | Spec p.5 (assignment-provided, advised) | Durations convert effort using real weekly student availability (`§3`) bounded by peer review latency. | Confirmed |
| A06 | Assumption | Team size is 6 members. Weekly hours available per member are listed in `§3` (66 h/week active); no in-person lab session during the Santa Tecla break (30/10–06/11), while remote asynchronous work continued. | Team-dependent (`D-010`, `D-016`) | Determines active throughput (~66 h/week) and calendar finish dates. | Confirmed |
| A07 | Assumption | AI toolchain & licensing cost: GitHub Copilot (free Student Developer Pack + €20 quota) and shared LLM assistants (€40 API token pool) totaling €60. | Spec p.4–5; D-004, D-014 | Bounded €60 AI fee; reduces total human labor from 770h to 360h. | Confirmed |
| A08 | Assumption | Tech stack: Java 21, Maven multi-module (`common-contracts`, `server`, `client`) with Maven Wrapper 3.3.4 (`3.9.16`), JUnit 6.1.3, in-memory persistence (pending final DB choice), and Git/GitHub. | Spec p.4; `pom.xml`, D-003, D-017, D-019 | Aligns architectural baseline with repository `develop` branch and CI (`mvn -B verify`). | Confirmed |
| A09 | Assumption | Cost of intermediate iterations (`It1–It4`): estimated RADIT effort (with AI) summed per iteration, multiplied by €25/hour, plus AI licensing cost from A07. | Spec p.5; labor baseline standard | Total project cost: €9,000 labor + €60 AI = **€9,060** (vs. €19,250 without AI). | Confirmed |

## 3. Team availability

| Member | Role | Weekly hours | Notes / blackout dates |
|--------|------|-------------:|------------------------|
| Hatim Ben Ayad | Coordinator | 12 h/w | Coordinator duties & merge reviews |
| Felipe Dionisio | Secretary | 10 h/w | Secretary duties, travel Nov 20–22 |
| Berke Taha Özdemir | Git expert | 12 h/w | Midterm exam Nov 18 |
| Beyza Nur Balota | Git expert | 12 h/w | Midterm exam Nov 19 |
| Mina Özdoğan | Maven expert | 10 h/w | Assignment deadline Nov 21 |
| Ayça Görgülü | Maven expert | 10 h/w | Travel Nov 7–17 |
| **Total** | | **66 h/w** | Santa Tecla (30/10–06/11): no in-person lab session (remote async work) |

## 4. Use-case priorities and dependencies

*Use-case IDs and names match the approved Wiki Requirements & Use-Case Mapping (`CU01–CU32` ⟷ `RF01–RF32`).*

| Use-case ID | Name | Priority | Dependencies | Justification |
| :--- | :--- | :---: | :--- | :--- |
| **CU29–CU31** | User Roles/Permissions (`CU29`), Activity Audit (`CU30`) & External Integrations (`CU31`) | **High** | `E01` (SSO), `E02` (EHR), `E03` (Admissions), `E04` (PACS) (`SCU01`, `SCU12`, `SCU13`) | Core security gateway, RBAC (`Role.includes` per `D-007`/`D-018`), audit log, and external mock adapters required before all other workflows. |
| **CU19** | Manage patient demographics | **High** | `CU29`, `E03` (Admissions) (`SCU02`) | Foundational entity creation (`Patient`, `MedicalRecord`) required before orders or appointments can reference a patient. |
| **CU27–CU28** | Maintain examination-type catalogue (`CU27`) & Configure protocols/policies (`CU28`) | **High** | `CU29` (`SCU11`) | Defines diagnostic modalities, durations, preparation protocols, and priority rules consumed by ordering and scheduling. |
| **CU10–CU12** | Order diagnostic procedure (`CU10`), Periodic follow-up (`CU11`) & Manage procedure orders (`CU12`) | **High** | `CU19`, `CU27`, `CU28`, `E02` (`SCU05`) | Primary physician clinical trigger generating single and recurring procedure orders with priority levels and non-destructive cancellation (`D-015`). |
| **CU13, CU16, CU18** | Consult execution schedules (`CU13`), Record execution (`CU16`) & Consult order metrics (`CU18`) | **High** | `CU10`, `CU12`, `E03`, `E04` (`SCU06`, `SCU07`, `SCU10`) | Supports clinical execution visibility, technician/physician recording, and order performance tracking. |
| **CU14–CU15, CU17** | Manage diagnostic report (`CU14`), View medical images (`CU15`) & Document incident (`CU17`) | **High** | `CU10`, `CU16`, `E02`, `E04` (`SCU07`, `SCU08`, `SCU09`) | Core clinical reporting and RIS/PACS imaging workflow (`CU14`, `CU15`) plus clinical/operational incident logging (`CU17`). |
| **CU20–CU24** | Allocate slots (`CU20`), Reschedule (`CU21`), Cancel (`CU22`), Daily schedules (`CU23`) & Waiting lists (`CU24`) | **High** | `CU10`, `CU19`, `CU28`, `E03` (`SCU03`, `SCU06`) | Core administrative booking and waiting-list management connecting physician orders with patient appointments. |
| **CU25–CU26, CU32** | Manage calendar openings (`CU25`), Operational reports (`CU26`) & Global usage statistics (`CU32`) | **Medium** | `CU20–CU24`, `CU30` (`SCU06`, `SCU10`) | Capacity management and departmental/global operational reporting. |
| **CU01–CU05, CU09** | Patient appointments: Consult (`CU01`), Confirm (`CU02`), Reschedule req (`CU03`), Cancel (`CU04`), Notifications (`CU05`) & Guidelines (`CU09`) | **Medium** | `CU19`, `CU20`, Timer (`SCU03`, `SCU04`, `SCU05`) | Complete patient portal appointment lifecycle, automated 48h reminders (`CU05`), and preparation instructions (`CU09` shared under `D-018`). |
| **CU06–CU08** | Consult procedure history (`CU06`), Submit incident report (`CU07`) & Satisfaction survey (`CU08`) | **Low** | `CU01`, `CU14` (`SCU07`, `SCU09`) | Patient post-procedure history (`CU06`), patient incident feedback (`CU07`), and experience surveys (`CU08`, patient-only per `D-018`). |

## 5. Phases and iterations

| Iteration | UP phase | Assigned use case(s) | Component(s) | Expected outcome | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **It0** | **Inception** | Scope & Model of `CU01–CU32` (`SCU01–SCU13`) | `docs/diagrams`, GitHub Wiki, `DECISIONS.md` | Complete requirement mapping (`RF01–RF32`), Client & Server Use-Case Diagrams, `DECISIONS.md`, and finalized `Planification.md` (`v0.0.1`). | Establishes shared scope, governance, and resource baseline before code implementation (`C07`, `C12`). |
| **It1** | **Elaboration** | `CU29–CU31` Contracts & Mock Adapters, `CU19` Baseline, `CU27–CU28` Schemas | Root POM, Maven Wrapper, `common-contracts`, `server`, `client` | Multi-module Maven CI (`#42`, `#43`), core POJOs & `CU19` baseline (`#45`), external mock adapters (`#46`), and **Theory Assignment 1** (`v0.1.0`). | Mitigates architectural and integration risks early via executable contracts and JUnit 6.1.3 tests (`C02`, `C17`, `D-017`, `D-019`). |
| **It2** | **Construction I** | `CU10–CU18` (Physician Orders, Reports, Images & Execution) | `common-contracts`, `server`, `client` | Working order prescribing (`CU10–CU12`), execution recording (`CU16`), diagnostic reports & PACS image retrieval (`CU14–CU15`), incidents (`CU17`), metrics (`CU18`) (**`v0.2.0`**, per `D-020`). | Implements highest-priority physician clinical workflows first to drive scheduling and diagnostics. |
| **It3** | **Construction II** | `CU01–CU09`, `CU20–CU32` (Consolidated Patient Self-Service, Admissions, Billing, SysAdmin & Audit) | `common-contracts`, `server`, `client` | Consolidated all remaining 23 use cases across 3 RADIT stages (`#119–#164`): slot booking/worklists, tariffs/billing, alerts/PDF, SysAdmin catalogs, audit/backups & adapters (**`v0.3.0`**, per `D-020`). | Consolidated planned Construction II & III ahead of Transition to reach 100% `RF01–RF32` implementation before final QA (`Meeting-09`). |
| **It4 / ItN** | **Transition** | All (`CU01–CU32` End-to-End Integration, QA & Delivery 2) | All modules (`common-contracts`, `server`, `client`, `app`) & docs | Desktop launcher & Demo Role Switcher (`#226`), `-Pquality` Checkstyle/SpotBugs/ArchUnit/PITest (`#225`), Javadoc/JXR site staging & `TESTING_PLAN.md` (`#227`), `842` passing tests, Delivery 2 (`P1–P3`), `USER_MANUAL.md`, self-assessments, and **Final Lab Deliverable (`v1.0.0`)**. | Ensures production readiness, strict maintainability, and fulfills all academic evaluation criteria (`A03`, `C09`, `C16`, `C18`, `D-028`, `D-030`). |

> **Plan-vs-Actual Architecture Reconciliation (`D-020`, `D-028`, `D-030`):**
> - **Release Cadence (`D-028`):** Original planning (`D-020` / §8) sketched a separate Construction III tag (`v0.4.0`). During `It3` execution (`Meeting-09`), all 23 remaining use cases (`CU01–CU09`, `CU20–CU32`) were consolidated into **`v0.3.0`**; `0.4.0-SNAPSHOT` on `develop` therefore serves directly as the Transition working line leading to **`v1.0.0`** without an intermediate `v0.4.0` tag.
> - **Composition Root (`D-030`):** To provide a runnable shaded JAR (`RadiodiagnosticsDesktopApp`) and multi-module `EndToEndWorkflowTest` without weakening `D-017` (`client` depending solely on `common-contracts`), Transition (`#226`) introduced a thin `app/` wrapper module in root `pom.xml`.

## 6. Effort estimation assumptions
- **Estimation method:** Bottom-up analytical estimation across the five **RADIT** disciplines (**R**equirements, **A**nalysis, **D**esign, **I**mplementation, **T**esting), calibrated against Unified Process iteration rules (`A03`, `A04`) and adjusted for AI-assisted acceleration with a conservative anti-optimism buffer (`C15`).
- **Human hourly rate and justification:** **€25.00 / person-hour**. Derived directly from the course specification constraints (`A04`), where Iteration 0 is fixed at **€1,000** (40 team hours) and Iteration N is fixed at **€2,000** (80 team hours) for human labour.
- **Working-time assumptions:** While a full-time consultant week is 40 billable hours (`A05`), the 6-member student team operates at **66 team hours/week** (~11 h/week/member from `§3`) during active weeks, and **0 hours** during the Santa Tecla academic break on 23–27 November (`D-016`).
- **AI tools/models considered:** **GitHub Copilot** (official IDE coding/testing assistant per `D-004`) and **LLM specification/diagram assistants** (ChatGPT Plus / Claude / Gemini Pro) for boilerplate generation, JUnit 6.1.3 scaffolding, and documentation drafting (`A07`).
- **Human review and verification assumptions:** Under strict **Human-in-the-Loop (HITL)** governance (`C03`, `C14`, `D-014`), AI agents cannot merge code autonomously. Roughly **30–35% of human Implementation and Testing hours** are reserved for prompt engineering, code inspection, debugging AI hallucinations, and peer Pull Request reviews.
- **Uncertainty and contingency:** A **15% effort buffer** is embedded within Construction (`It2–It4`) and Transition (`ItN`) testing estimates to absorb integration friction between `common-contracts`, `server`, `client`, and mock healthcare adapters.

## 7. Detailed use-case effort estimates

R = Requirements · A = Analysis · D = Design · I = Implementation · T = Testing  
All effort values are measured in person-hours.

### Without AI assistance

| Use-case ID | R | A | D | I | T | Total hours | Justification |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **It0 (Inception Baseline)** | 35 | 30 | 15 | 0 | 0 | **80** | Manual drafting of 32 RFs, client/server UML use-case diagrams, constraints, and project plan (`A04`: 80h unassisted equivalent). |
| **CU29–CU31 (Access, Audit & External Adapters)** | 5 | 10 | 15 | 20 | 10 | **60** | Designing `Role.includes`, `User`, audit logging (`CU30`), and HL7/FHIR/DICOM simulation adapters (`SSO`, `EHR`, `Admissions`, `PACS`). |
| **CU19, CU27–CU28 (Patient Demographics & Catalogue)** | 5 | 8 | 10 | 15 | 7 | **45** | Core `Patient` & `MedicalRecord` entities (`CU19`), exam-type catalogue (`CU27`), and scheduling protocols (`CU28`). |
| **CU10–CU13, CU16, CU18 (Orders & Clinical Execution)** | 10 | 18 | 22 | 40 | 20 | **110** | Prescribing (`CU10`), recurring follow-ups (`CU11`), non-destructive order cancellation (`D-015`), schedules (`CU13`), execution (`CU16`), and metrics (`CU18`). |
| **CU14–CU15, CU17 (Reports, Imaging & Incidents)** | 5 | 10 | 15 | 23 | 12 | **65** | Managing diagnostic reports (`CU14`), PACS image viewing (`CU15`), and physician incident recording (`CU17`). |
| **CU20–CU24 (Bookings, Waiting Lists & Worklists)** | 8 | 15 | 18 | 33 | 16 | **90** | Slot allocation (`CU20`), admin rescheduling/cancellation (`CU21–CU22`), daily schedules (`CU23`), and waiting-list triage (`CU24`). |
| **CU25–CU26, CU32 (Openings & Operational/Global Reports)** | 4 | 7 | 9 | 16 | 9 | **45** | Calendar schedule openings (`CU25`), operational occupancy reports (`CU26`), and global system statistics (`CU32`). |
| **CU01–CU05, CU09 (Patient Appointments & Notifications)** | 7 | 11 | 14 | 30 | 18 | **80** | Patient appointment consulting/confirmation/rescheduling/canceling (`CU01–CU04`), timer alerts (`CU05`), and clinical guidelines (`CU09`). |
| **CU06–CU08 (Patient History, Incidents & Surveys)** | 3 | 3 | 5 | 17 | 7 | **35** | Procedure history consultation (`CU06`), patient incident submission (`CU07`), and patient satisfaction surveys (`CU08`). |
| **ItN (Transition & Final QA)** | 8 | 18 | 27 | 56 | 51 | **160** | Full manual end-to-end integration, ISO/IEC 25010 compliance verification, deployment scripts, and user manual. |
| **Total (Without AI)** | **90** | **130** | **150** | **250** | **150** | **770** | **Baseline human-only engineering effort (770 h × €25/h = €19,250).** |

### With AI assistance

| Use-case ID | R | A | D | I | T | Total human hours | Justification |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **It0 (Inception Baseline)** | 18 | 15 | 7 | 0 | 0 | **40** | AI-assisted requirement cross-checking and Wiki structuring; matches fixed **€1,000** `It0` budget cap (`A04`: 40h × €25/h). |
| **CU29–CU31 (Access, Audit & External Adapters)** | 3 | 4 | 6 | 8 | 4 | **25** | Spec-driven generation of adapter contracts, synthetic clinical datasets (`#46`), and RBAC unit tests (`D-012`). |
| **CU19, CU27–CU28 (Patient Demographics & Catalogue)** | 2 | 4 | 4 | 7 | 3 | **20** | Rapid POJO/DTO generation (`#45`) and CU19 `PatientRegistryService` test scaffolding with human domain review. |
| **CU10–CU13, CU16, CU18 (Orders & Clinical Execution)** | 4 | 8 | 10 | 19 | 9 | **50** | AI drafts order/metric services and JUnit suites; engineers validate state transitions and recurrence logic. |
| **CU14–CU15, CU17 (Reports, Imaging & Incidents)** | 3 | 4 | 6 | 11 | 6 | **30** | Copilot generates report DTOs and PACS viewer hooks; human verification focuses on clinical authorization boundaries. |
| **CU20–CU24 (Bookings, Waiting Lists & Worklists)** | 4 | 7 | 9 | 17 | 8 | **45** | AI assists scheduling conflict detection algorithms and comprehensive boundary test cases. |
| **CU25–CU26, CU32 (Openings & Operational/Global Reports)** | 2 | 3 | 4 | 7 | 4 | **20** | Boilerplate aggregation query and statistical report formatting with human correctness review. |
| **CU01–CU05, CU09 (Patient Appointments & Notifications)** | 3 | 5 | 6 | 13 | 8 | **35** | AI-assisted `client` UI scaffolding, notification templates (`CU05`), and own-care authorization checks (`D-018`). |
| **CU06–CU08 (Patient History, Incidents & Surveys)** | 2 | 2 | 3 | 5 | 3 | **15** | Quick UI/service scaffolding and unit tests enforcing patient-only isolation on `CU08`. |
| **ItN (Transition & Final QA)** | 4 | 8 | 15 | 28 | 25 | **80** | AI assists with integration suite expansion and user manual drafting; matches fixed **€2,000** `ItN` cap (`A04`: 80h × €25/h). |
| **Total (With AI)** | **45** | **60** | **70** | **115** | **70** | **360** | **AI-augmented human effort (360 h × €25/h = €9,000 human labour, a 53.2% reduction).** |

## 8. Overall iteration estimates

| Iteration | Phase | Component(s) | Hours with AI | Hours without AI | Planned duration | Estimated cost |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **It0** | Inception | Wiki, `docs/diagrams`, `DECISIONS.md` | 40 h | 80 h | 3 weeks (19/10 – 08/11) | **€1,000** *(labour)* |
| **It1** | Elaboration | Root POM, `common-contracts`, `server` (Mocks), `client` | 45 h | 105 h | 1 week (09/11 – 13/11) | **€1,125** *(labour)* |
| **It2** | Construction I | `common-contracts`, `server`, `client` | 80 h | 175 h | 1.5 weeks (14/11 – 22/11) | **€2,000** *(labour)* |
| **—** | *Santa Tecla Break* | *Academic Holiday Freeze (No Lab)* | *0 h* | *0 h* | *1 week (23/11 – 27/11)* | **€0** |
| **It3** | Construction II | `common-contracts`, `server`, `client` | 65 h | 135 h | 1 week (28/11 – 04/12) | **€1,625** *(labour)* |
| **It4** | Construction III | `common-contracts`, `server`, `client` | 50 h | 115 h | 1 week (05/12 – 10/12) | **€1,250** *(labour)* |
| **ItN** | Transition | All modules, QA suite, User Manual | 80 h | 160 h | 0.5 weeks (11/12 – 15/12) | **€2,000** *(labour)* |
| **Total** | **All Phases** | **Full Multi-Module System** | **360 h** | **770 h** | **8 calendar weeks** | **€9,000 labour** *(+ €60 AI = **€9,060**)* |

### Explanation of estimates
Estimates were obtained by decomposing the 32 functional requirements (`RF01–RF32`) into cohesive use-case clusters and estimating person-hours across each RADIT discipline (`§7`). In accordance with `A04`, Iteration 0 (`It0`) is anchored at **40 hours (€1,000)** and Iteration N (`ItN`) at **80 hours (€2,000)** at the standard consultant rate of **€25/hour**, while intermediate iterations (`It1–It4`) account for the remaining **240 hours (€6,000)** of AI-assisted human effort.

Effort (person-hours) is converted into calendar duration by dividing iteration workload across the **6-member team** (~11 hours/week per member, yielding **66 team hours/week** active capacity), respecting prerequisite dependencies (`CU29–CU31`/`CU19` in `It1` before physician orders `It2`, admin scheduling `It3`, and patient portal `It4`), parallel development across `common-contracts`, `server`, and `client`, mandatory peer PR review latency (`C03`, `A05`), and the **Santa Tecla academic break (30 October – 6 November, no in-person lab session)**.

## 9. AI usage and costs

| Tool / model | Intended use | Pricing / licence basis | Estimated usage | Estimated cost |
| :--- | :--- | :--- | :--- | :---: |
| **GitHub Copilot** | IDE code completion, POJO/adapter boilerplate, and JUnit 6.1.3 unit test generation (`D-004`). | GitHub Student Developer Pack (free base seat) + supplementary token quota allocation. | Continuous across `It1–ItN` (all 6 members) | **€20.00** |
| **LLM Assistants (ChatGPT Plus / Claude / Gemini)** | Specification analysis, UML verification, RADIT documentation drafting, and synthetic clinical test data generation (`D-014`). | Shared monthly API / Pro token pool across the 8-week project lifecycle (`A07`). | ~150 structured prompts / reviews per iteration | **€40.00** |
| **Total AI Tooling** | **End-to-end RADIT augmentation** | **Combined seat & API token allocation** | **Full project lifecycle (`It0–ItN`)** | **€60.00** |

### Comparison
Integrating AI agents reduces total human engineering effort from **770 hours to 360 hours (-53.2%)** and cuts total project cost from **€19,250 to €9,060 (-52.9%, saving €10,190)**. While AI eliminates repetitive coding and test-scaffolding bottlenecks, it shifts human workload toward **specification precision, architectural verification, and peer Pull Request review (`C03`, `C14`)**. This enables a 6-member student team working ~11 hours/week each to meet the fixed **15 December 2026** deadline without exceeding academic availability constraints.

## 10. Project budget

| Cost item | Without AI | With AI | Basis / justification |
| :--- | :---: | :---: | :--- |
| **Iteration 0 (Inception) Human Labour** | €2,000 *(80 h)* | **€1,000** *(40 h)* | Fixed `It0` human labour allocation per course constraint `A04` (€25/h). |
| **Intermediate Iterations (`It1–It4`) Human Labour** | €13,250 *(530 h)* | **€6,000** *(240 h)* | Elaboration (`45h`) + Construction I–III (`195h`) at €25/h (`A09`). |
| **Iteration N (Transition) Human Labour** | €4,000 *(160 h)* | **€2,000** *(80 h)* | Fixed `ItN` human labour allocation per course constraint `A04` (€25/h). |
| **AI Tooling & Model Licensing Fees** | €0 | **€60** | LLM API token pool (€40) and supplementary Copilot quota (€20) (`A04`, `A07`). |
| **Academic IDE & Modelling Tools (VS Code, Visual Paradigm)** | €0 | **€0** | Covered by UCLM institutional/free student licenses (`C01`, `D-003`, `D-005`). |

Total estimated cost without AI: **€19,250**  
Total estimated cost with AI: **€9,060**

## 11. Schedule and release calendar

| Iteration / milestone | Deliverable / component | Target version | Start date | Finish date | Responsible members | Related issues |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **It0 – Inception (Kickoff & Requirements)** | Repository setup, Git Flow, `RF01–RF32` & initial UC identification | `v0.0.1` | 19/10/2026 | 01/11/2026 | All team (`@hatimbenayad`, `@Felipe-Dionisio`, `@berquepica`, `@aycagorgulu0`, `@minaOZ`, `@beyzabalota1`) | `#12`, `#17`, `#18` |
| **It0 – Inception (Diagrams & Planification)** | Client & Server Use-Case Diagrams, `Planification.md` finalized | `v0.0.1` | 02/11/2026 | 08/11/2026 | `@berquepica`, `@beyzabalota1`, `@aycagorgulu0`, `@minaOZ`, `@Felipe-Dionisio`, `@hatimbenayad` | `#28`, `#29`, `#31`, `#35–#40` |
| **It1 – Elaboration (Architectural Baseline & Theory 1)** | Root POM, Maven Wrapper, `common-contracts`, Core POJOs & `CU19`, Mock Adapters (`E01–E04`), **Theory Assignment 1** | `v0.1.0` | 09/11/2026 | **13/11/2026** | `@hatimbenayad` (Maven), `@Felipe-Dionisio` (Domain/Wrapper), `@berquepica` (Adapters), `@aycagorgulu0` & `@minaOZ` (Diagrams) | `#41`, `#42`, `#43`, `#44`, `#45`, `#46` |
| **It2 – Construction I (Physician Orders, Reports & Imaging)** | `CU10–CU18` (Order prescribing, reports, PACS viewing, incidents, metrics) | **`v0.2.0`** *(Released)* | 14/11/2026 | 24/11/2026 | All team (Server & Client feature branches) | Milestone `It2` (`#118`) |
| **Santa Tecla Academic Break** | *No In-Person Lab Session (Remote Async Work Continued)* | *N/A* | **30/10/2026** | **06/11/2026** | *Academic Holiday per `D-016`* | `D-016` |
| **It3 – Construction II (Consolidated Remaining Domains `CU01–CU09`, `CU20–CU32`)** | Patient portal, admissions worklists, tariff billing, SysAdmin catalogs, audit & adapters | **`v0.3.0`** *(Released)* | 28/11/2026 | 11/12/2026 | All team (`#119–#164`, 3 RADIT stages) | `#119`, `#144`, `#151`, `#164` |
| **It4 – Transition (Final QA, Delivery 2 & Lab Evaluation)** | Decisions (`#224`, `#237`, `#240`), `-Pquality` static analysis (`#225`), `app/` launcher & Manual (`#226`), Javadoc/JXR Site & `TESTING_PLAN.md` (`#227`), Wiki (`#219`, `#228`), Delivery 2 (`P1–P3`), **Final Release `v1.0.0`** | **`v1.0.0`** *(Released `14/12/2026`)* | 11/12/2026 | **15/12/2026** | `@hatimbenayad` (Release Lead) & All team | `#217–#228`, `#238–#240` |

*Release Note (`D-028`): No separate `v0.4.0` tag is issued on `main`; `v0.3.0` shipped 100% of `CU01–CU32` and `0.4.0-SNAPSHOT` transitions directly to `v1.0.0`.*

Planned project completion date: **15 December 2026**

## 12. Risks and contingency

| Risk | Description & impact | Mitigation strategy | Owner |
|---|---|---|---|
| R01 · AI interface mismatch | Severity: High · Probability: Medium. AI-generated code may not match the agreed `common-contracts` interfaces, causing rework and delaying integration. | Define interfaces in writing before generation (`D-014`); review AI output against them before merging. | Berke Taha Özdemir |
| R02 · Exam congestion | Severity: High · Probability: High. Exams, assignments and travel in late November reduce the available hours in §3, and the Santa Tecla week (30/10–06/11) had no in-person lab session. | Schedule critical tasks before the exam period; assign work according to the availability in §3; keep a buffer for academic breaks. | Hatim Ben Ayad |
| R03 · Unit test / build failure | Severity: Medium · Probability: Medium. Failing or missing JUnit tests may block acceptance of an iteration. | Enforce passing JUnit 6.1.3 tests in CI (`mvn -B verify`) and Maven Wrapper checks (`D-019`); write unit tests alongside every feature. | Mina Özdoğan |
| R04 · PR review latency | Severity: Medium · Probability: High. Pending reviews leave AI agents and developers blocked awaiting coordinator merge approvals. | Agree on a 24-hour review target; the two Git experts alternate as reviewers under `D-009`. | Beyza Nur Balota |
| R05 · Mock adapter divergence | Severity: Medium · Probability: Medium. Mocks of external hospital systems (`E01–E04`) may drift from contract behavior and break integration late. | Add deterministic contract tests; validate mock adapters against shared interfaces (`D-012`) at each iteration. | Ayça Görgülü |

## 13. Progress and changes

| Date | Planned result | Actual result / deviation | Reason | Corrective action | Related record |
|---|---|---|---|---|---|
| 19/10/2026 | Kickoff & RF split | Meeting 1 completed | Project initiation | Actor domains assigned (`D-001`) | [Meeting 01](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Minutes-of-meetings) |
| 26/10/2026 | Client/Server diagrams | Meeting 2 completed | Actor inheritance clarification | Combined diagram updated via PR #51 (`D-018`) | [Issue #28](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28) · [Issue #36](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/36) |
| 08/11/2026 | Multi-module Maven setup | Root POM, `server` & `client` merged | Simplified initial CI baseline | PR #49 merged into `develop` (`D-017`) | [Issue #42](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/42) |
| 10/11/2026 | Wrapper & domain contracts | PR #52 & PR #53 opened | Cross-OS builds + Elaboration entities | Maven Wrapper & `common-contracts` reviewed (`D-017`, `D-019`) | [Issue #43](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/43) · [Issue #45](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/45) |
| 24/11/2026 | Construction I baseline (`v0.2.0`) | `CU10–CU18`, mock adapters, Swing UI & Maven Site merged | Midterm exams (`Nov 18–21`) | Aligned SemVer cadence (`D-020`) and tagged **`v0.2.0`** ([PR #118](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/118)) | [Meeting 08](Meeting-08) · [`v0.2.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.2.0) |
| 11/12/2026 | Consolidated Construction II (`v0.3.0`) | All remaining 23 UCs (`CU01–CU09`, `CU20–CU32`), `It3` design & `833` tests passed | Single-pass 3-stage RADIT plan (`Meeting-09`) | Consolidated planned `It3` + `It4` construction into **`v0.3.0`** ([PR #215](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/215)) | [Issue #164](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/164) · [`v0.3.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.3.0) |
| 13/12/2026 | Transition QA, Launcher, Site & Docs | `D-028..D-030` logged; `-Pquality` (`80%/75%` JaCoCo + Checkstyle + SpotBugs + PITest), `app/` shaded JAR + E2E tests (`843` tests), Javadoc/JXR site & Wiki updated | Direct `v0.3.0 -> v1.0.0` transition (`D-028`) and `app/` wrapper (`D-030`) | Merged [PR #222](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/222), [PR #229](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/229)–[PR #236](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/236) | [Issues #217–#228](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/221) |
| 14–15/12/2026 | Final Release `v1.0.0` & Pre-Submission Audit | `D-031` (single-source tracking), `D-032` (`RF24–RF26` alignment), **`v1.0.0`** released on `main` (`d7646f4`), back-merged (`cf12225`), Wiki synced through `Meeting-12`, `#220–#221` & milestone `it4-Transition` closed | Final pre-submission audit & `RF24–RF26` RTM traceability | Merged [PR #237](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/237)–[PR #240](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/240), tagged [`v1.0.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v1.0.0) | [`Release v1.0.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v1.0.0) |

## 14. Supporting documents

* Requirements and use cases: [Use case diagrams](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams/use-cases)
* Effort & time-tracking ledger: [`Time_Tracking_ISO2_A05.xlsx`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/Time_Tracking_ISO2_A05.xlsx) · [`AI_TOKEN_LOG.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/AI_TOKEN_LOG.md)
* Engineering plans & manuals: [`TESTING_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/TESTING_PLAN.md) · [`MAINTENANCE_PLAN.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/MAINTENANCE_PLAN.md) · [`USER_MANUAL.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/USER_MANUAL.md)
* Meeting minutes: [Minutes of meetings](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Minutes-of-meetings)
* Planning decisions: [DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md)
* GitHub milestones: [Milestones](https://github.com/hatimbenayad/2026-ISO2-A.05/milestones)
