# Project Planning

Status: Final Baseline (§1–§14 completed)  
Last updated: 10/11/2026

## 1. Planning approach

The team adopts a **Disciplined Unified Process (UP)** combined with **time-boxed agile iterations** and **RADIT discipline-based effort estimation** (**R**equirements, **A**nalysis, **D**esign, **I**mplementation, **T**esting):

- **Use-Case Driven & Architecture-Centric:** All 32 functional requirements (`RF01–RF32`) map 1:1 to Client Use Cases (`CU01–CU32`) and are consolidated into Server Use Cases (`SCU01–SCU13`). Architectural risks and external healthcare integrations (`SSO`, `EHR`, `Admissions`, `RIS/PACS`) are addressed early in **Elaboration (`It1`)** via a multi-module Maven baseline (`server` and `client`, with shared contracts planned as `common` if extracted).
- **Iterative & Incremental Lifecycle:** Development is organized across four UP phases (**Inception, Elaboration, Construction, Transition**) divided into six iterations (`It0` through `ItN`), each producing a verifiable release tagged under Semantic Versioning 2.0.0 (`v0.0.1` to `v1.0.0`).
- **AI-Augmented Spec-Driven Estimation (HITL):** Following `C14`, `C15`, `D-004`, and `D-014`, effort is estimated per use case across all five RADIT disciplines both **without AI (770 person-hours)** and **with AI assistance (360 person-hours)** at a baseline engineering rate of **€25/hour**, explicitly accounting for human review, verification, and Git Flow Pull Request approval latency.

## 2. Constraints and assumptions

| ID | Type | Constraint / assumption | Source / justification | Planning impact | Status |
|---|---|---|---|---|---|
| C01 | Constraint | Core development must be done in Java, using Visual Studio / VS Code (`D-003`) and Visual Paradigm as primary environments (with Eclipse as spec reference). | Spec p.4; DECISIONS.md (D-003, D-005) | Standardized across all members with GitHub Copilot and academic Visual Paradigm licenses (available on the Virtual Campus, p.4 footnote 2). | Confirmed |
| C02 | Constraint | Each component must be treated as an individual Maven submodule within a root multi-module architecture. | Spec p.7 | Planning must identify the system's components, initialized as `server` and `client` Maven submodules (with shared contracts planned as `common` if extracted). | Confirmed |
| C03 | Constraint | A Git Flow branching model must be enforced. Direct commits to the main branch are prohibited and all mainline integrations go through peer-reviewed Pull Requests. | Spec p.9 | Every change reaching main needs a peer-reviewed Pull Request. The schedule must account for latency waiting for human review and merge approvals (p.5). | Confirmed |
| C04 | Constraint | Component versioning must follow Semantic Versioning 2.0.0 and be mirrored across Git Flow release and feature branches. | Spec p.9; target releases following SemVer must be formalized during planning (p.7) | Planning must define explicit target releases for each component using SemVer. | Confirmed |
| C05 | Constraint | Client-server architecture supporting desktop clients (Windows, Linux, macOS) and mobile clients (Android, iOS, iPadOS), with web-based accessibility featuring DICOM-compliant medical image viewers. | Spec p.1 | The architecture must support these client types and web access within the `client` module. | Confirmed |
| C06 | Constraint | The system must support integration with external healthcare services: corporate SSO, EHR, patient administration and admission systems, and the departmental RIS/PACS platform, using DICOM, HL7 and FHIR. | Spec p.1 | Integration with these systems and protocols is part of the project scope and must be planned. | Confirmed |
| C07 | Constraint | The project follows the Unified Software Development Process: use-case driven, iterative and incremental, and architecture-centric. Each iteration must address exclusively its allocated use cases. | Spec p.3; p.6 (footnote 14) | Work is organized in iterations driven by use cases; each iteration covers only its allocated use cases. | Confirmed |
| C08 | Constraint | All identified functional requirements must be rigorously fulfilled, covering the four user roles: Patient, Physician, Administrative/Admissions Personnel and System Administrator. | Spec p.1-3 | The plan must cover all functional requirements; none can be left out. | Confirmed |
| C09 | Constraint | Functional and non-functional requirements must be derived from software product quality attributes (Quality by Design) in compliance with ISO/IEC 25010. | Spec p.9 | Requirements derivation and the Software Quality Assurance Plan must be based on ISO/IEC 25010. | Confirmed |
| C10 | Constraint | The team repository must be configured with institutional UCLM student accounts, and the GitHub account of the assigned laboratory instructor must be added as a contributor. | Spec p.6 | The repository must exist and give the instructor access for continuous academic monitoring. | Confirmed |
| C11 | Constraint | Written minutes must be kept for all collaborative meetings. All decisions and agreed deliverables must map to GitHub Issues, and progress must be tracked on a GitHub Projects Kanban board. | Spec p.6 | Every meeting needs minutes, and every decision and deliverable needs a linked issue on the board. | Confirmed |
| C12 | Constraint | All planning deliverables, supporting project records, meeting minutes, use-case specifications, analysis models, Markdown descriptors, Visual Paradigm project files and effort-tracking spreadsheets must be hyperlinked from the GitHub repository wiki. | Spec p.5-6 | The wiki must link all of these artifacts; it is the primary reading and evaluation guide. | Confirmed |
| C13 | Constraint | All operational assumptions and design decisions must be formally documented with written justifications in the theoretical project report, on the GitHub wiki, and in a dedicated DECISIONS.md file. | Spec p.3 | Each assumption and design decision must be recorded in these three places. | Confirmed |
| C14 | Constraint | Development roles and responsibilities must be delineated, distinguishing activities reserved for human engineers from tasks delegated to automated executor agents. | Spec p.3 | The plan must state which tasks are done by human engineers and which are delegated to AI agents. | Confirmed |
| C15 | Constraint | Students shall utilize AI agents to develop the modules/components required to satisfy all functional requirements. Effort estimations must reflect the acceleration offered by generative agents while discounting the optimism bias of AI models. | Spec p.7; p.6 | Construction effort estimates must account for agent-assisted development with a realistic (not optimistic) adjustment. | Confirmed |
| C16 | Constraint | The repository wiki must conclude with a "Self-Assessment and Experience" section in which all team members document an individualized self-appraisal and critical reflection. | Spec p.7 | Every team member must write an individual section, placed at the end of the wiki. | Confirmed |
| C17 | Constraint | Theoretical Assignment 1 (project planning under the UP, SCM Plan, SQA Plan) must be submitted via Moodle by 13 November. | Spec p.9 | The planning, SCM plan and SQA plan must be completed before 13 November. | Confirmed |
| C18 | Constraint | The practical laboratory deliverable is evaluated through GitHub repository evidence (wiki, commit records, task tracking boards, GitHub Insights) and is submitted on 15 December 2026, jointly with the verification, testing and maintenance deliverables. | Spec p.9 | The repository evidence must be complete by 15 December 2026. | Confirmed |
| A01 | Assumption | One Functional Requirement maps to one Use Case (1:1). | Spec p.5 (assignment-provided, advised) | The number of use cases equals the number of functional requirements (32 total). | Confirmed |
| A02 | Assumption | One Use Case is realized within one and only one development iteration (1:1). | Spec p.5 (assignment-provided, advised). The Spec warns that this reduces the UP to a pseudo-waterfall sequence and encourages partitioning the system into cohesive, loosely coupled modules (p.8). | Work is partitioned into cohesive, loosely coupled use cases. | Confirmed |
| A03 | Assumption | The lifecycle comprises Iteration 0 during Inception, several intermediate iterations dedicated to specific use cases, and a final Iteration N during Transition (system integration, integration testing, deployment packaging, user manual authoring). | Spec p.5 (assignment-provided, advised) | The schedule has three parts: Iteration 0, the use-case iterations, and Iteration N. | Confirmed |
| A04 | Assumption | Fixed human labor cost of EUR 1,000 for Iteration 0 and EUR 2,000 for Iteration N. These figures cover human labor only; tooling and model licensing fees must be accounted for additionally. | Spec p.5 (assignment-provided, advised) | These amounts are part of the total project cost; tooling and licensing costs are added on top. | Confirmed |
| A05 | Assumption | One working week is 40 billable hours for a human consultant. AI agents are not limited by working time, but the schedule must account for latency while agents await human review, verification and merge approvals. | Spec p.5 (assignment-provided, advised) | Human task durations are estimated in 40-hour weeks, and human review capacity bounds the schedule. | Confirmed |
| A06 | Assumption | Team size is 6 members. Weekly hours available per member: as listed in §3 (Team availability); 0 h during the Santa Tecla break (23/11–27/11). | Team-dependent. Team size stated by the team; availability verified in §3. | Determines how many hours per week the team can dedicate to the schedule (66 h/week). | Confirmed |
| A07 | Assumption | AI toolchain & licensing cost: GitHub Copilot (free Student Pack + €20 token quota) and shared LLM assistants (€40 API pool) totaling €60. | Spec p.4–5; D-004, D-014 | Bounded €60 AI cost; reduces human effort from 770h to 360h. | Confirmed |
| A08 | Assumption | Tech stack: Java 21, Maven multi-module (`server`, `client`), JUnit 6.1.3, and Git/GitHub; remaining choices are recorded in DECISIONS.md. | Spec p.4; `pom.xml`, D-003 | Aligns architectural baseline with repository `develop` branch. | Confirmed |
| A09 | Assumption | Cost of the intermediate (use-case) iterations: estimated effort per RADIT discipline (with AI) summed for each iteration, multiplied by €25/hour, plus the AI licensing cost from A07. | Spec p.5; labor baseline standard. | Needed to compute the total project cost (€6,000 intermediate labour). | Confirmed |

## 3. Team availability

| Member | Role | Weekly hours | Notes / blackout dates |
|--------|------|-------------:|------------------------|
| Hatim | Coordinator | 12 h/w | Coordinator duties |
| Felipe | Secretary | 10 h/w | Secretary duties, travel Nov 20–22 |
| Berke | Git expert | 12 h/w | Midterm exam Nov 18 |
| Beyzanur | Git expert | 12 h/w | Midterm exam Nov 19 |
| Mina | Maven expert | 10 h/w | Assignment Nov 21 |
| Ayça | Maven expert | 10 h/w | Travel Nov 7–17 |
| **Total** | | **66 h/w** | Excluding Santa Tecla Nov 23–27: 0 hours |

## 4. Use-case priorities and dependencies

| Use-case ID | Name | Priority | Dependencies | Justification |
| :--- | :--- | :---: | :--- | :--- |
| **CU01** | Patient Authentication & Session Login | **High** | None (`SCU01`, `E01` SSO) | Core security gateway required before any patient clinical or scheduling interaction. |
| **CU10** | Physician Authentication & Role Verification | **High** | None (`SCU01`, `E01` SSO) | Mandatory role-based access control prerequisite for all clinical ordering and diagnostic workflows. |
| **CU19** | Patient Registration & Demographic Onboarding | **High** | `CU01` / Admin Auth, `E03` (EHR/Admissions) | Foundational entity creation required before appointments or radiological orders can be linked to a patient. |
| **CU20** | Schedule Radiological Appointment | **High** | `CU19`, `CU14` | Core operational scheduling workflow linking registered patients, examination orders, and imaging rooms. |
| **CU14** | Create Radiological Examination Order | **High** | `CU10`, `CU19` | Primary physician-initiated trigger for the entire radiodiagnostic workflow (`SCU05`). |
| **CU17** | Validate Diagnostic Report & Urgent Clinical Alerts | **High** | `CU10`, `CU14`, `CU15` | High clinical criticality; validates diagnostic findings and dispatches urgent alerts (`SCU05`). |
| **CU02–CU04** | Consult, Confirm & Manage Patient Appointments | **High** | `CU01`, `CU20` | Essential patient-facing appointment lifecycle interactions coupled with `CU20`. |
| **CU11–CU13** | Physician Worklist & Patient Clinical History Consultation | **High** | `CU10`, `CU19`, `CU14` | Required by physicians to review patient records (`MedicalRecord`) prior to ordering or reporting. |
| **CU15** | Consult Diagnostic Report & Examination Status | **Medium** | `CU10`, `CU14`, `CU32` | Core consultation flow dependent on completed orders and RIS/PACS imaging results. |
| **CU06–CU09** | Patient Notifications, Preparation Guidelines (`RF09`) & Reminders | **Medium** | `CU01`, `CU14`, `CU20`, `E02` | Supports patient readiness (`CU09` under `SCU05`) and automated notification delivery. |
| **CU16, CU18** | Modify/Cancel Examination Orders & Secondary Clinical Notes | **Medium** | `CU10`, `CU14` | Non-destructive cancellation and state updates (Decision `D-015`). |
| **CU21–CU26** | Administrative Room, Modality & Schedule Management | **Medium** | `CU19`, `CU20` | Departmental resource administration supporting appointment slot allocation. |
| **CU27–CU32** | External Platform Integrations (`SSO`, `EHR`, `Admissions`, `RIS/PACS` & System Audit) | **Medium** | `server` adapter interfaces (`D-008`, `D-012`) | Simulated via deterministic mock adapters in `It1` (`#46`) and wired to server services in Construction (`RF27–RF32`). |
| **CU05** | Export / Download Historical Patient Reports | **Low** | `CU01`, `CU15`, `CU17` | Value-added self-service formatting utility with no blocking impact on core clinical workflows. |

## 5. Phases and iterations

| Iteration | UP phase | Assigned use case(s) | Component(s) | Expected outcome | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **It0** | **Inception** | Scope & Model of `CU01–CU32` (`SCU01–SCU13`) | `docs/diagrams`, GitHub Wiki | Complete requirement mapping (`RF01–RF32`), Client & Server Use-Case Diagrams, `DECISIONS.md`, and finalized `Planification.md` (`v0.0.1`). | Establishes shared scope, governance, and resource baseline before code implementation (`C07`, `C12`). |
| **It1** | **Elaboration** | `CU00` (Architectural Baseline), `CU19` (Domain), `CU27–CU32` (Mock Contracts) | Root POM, `server` and `client` (with shared contracts planned as `common` if extracted) | Multi-module Maven build (`#42`), core POJOs (`#45`), external mock adapters (`#46`), and **Theory Assignment 1** (`v0.1.0`). | Mitigates architectural and integration risks early via executable contracts and JUnit 6.1.3 tests (`C02`, `C17`). |
| **It2** | **Construction** | `CU01`, `CU10`, `CU19`, `CU11–CU14`, `CU16–CU18` | `server` and `client` | Working authentication (`SCU01`), patient onboarding, and physician examination order creation/cancellation (`v0.4.0`). | Implements highest-priority blocking prerequisites first to unlock downstream scheduling and reporting. |
| **It3** | **Construction** | `CU20–CU26`, `CU15`, `CU17` | `server` and `client` | Radiological appointment scheduling, room management, diagnostic report validation, and urgent clinical alerts (`v0.6.0`). | Completes core clinical and administrative workflows on top of the `It2` order baseline. |
| **It4** | **Construction** | `CU02–CU09` (incl. `CU05`), `CU27–CU32` (Full Wiring) | `server` and `client` | Patient appointment/guideline views, preparation guidelines (`CU09`), report export (`CU05`), and full adapter wiring (`v0.8.0`). | Delivers remaining medium/low priority features and completes end-to-end client-server integration. |
| **ItN** | **Transition** | All (`CU01–CU32` End-to-End Integration & QA) | All modules & documentation | System integration testing, ISO/IEC 25010 verification, deployment packaging, user manual, and **Final Lab Deliverable** (`v1.0.0`). | Ensures production readiness and fulfills academic evaluation criteria (`A03`, `C09`, `C18`). |

## 6. Effort estimation assumptions
- **Estimation method:** Bottom-up analytical estimation across the five **RADIT** disciplines (**R**equirements, **A**nalysis, **D**esign, **I**mplementation, **T**esting), calibrated against Unified Process iteration rules (`A03`, `A04`) and adjusted for AI-assisted acceleration with a conservative anti-optimism buffer (`C15`).
- **Human hourly rate and justification:** **€25.00 / person-hour**. Derived directly from the course specification constraints (`A04`), where Iteration 0 is fixed at **€1,000** (40 team hours) and Iteration N is fixed at **€2,000** (80 team hours) for human labour.
- **Working-time assumptions:** While a full-time consultant week is 40 billable hours (`A05`), the 6-member student team operates at **66 team hours/week** (~11 h/week/member from §3) during active weeks, and **0 hours** during the Santa Tecla academic break on 23–27 November (`D-016`).
- **AI tools/models considered:** **GitHub Copilot** (official IDE coding/testing assistant per `D-004`) and **LLM specification/diagram assistants** (ChatGPT Plus / Claude / Gemini Pro) for boilerplate generation, JUnit 6.1.3 scaffolding, and documentation drafting (`A07`).
- **Human review and verification assumptions:** Under strict **Human-in-the-Loop (HITL)** governance (`C03`, `C14`, `D-014`), AI agents cannot merge code autonomously. Roughly **30–35% of human Implementation and Testing hours** are reserved for prompt engineering, code inspection, debugging AI hallucinations, and peer Pull Request reviews.
- **Uncertainty and contingency:** A **15% effort buffer** is embedded within Construction (`It2–It4`) and Transition (`ItN`) testing estimates to absorb integration friction between `server`, `client`, and mock healthcare adapters.

## 7. Detailed use-case effort estimates

R = Requirements · A = Analysis · D = Design · I = Implementation · T = Testing  
All effort values are measured in person-hours.

### Without AI assistance

| Use-case ID | R | A | D | I | T | Total hours | Justification |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **It0 (Inception Baseline)** | 35 | 30 | 15 | 0 | 0 | **80** | Manual drafting of 32 RFs, 4 UML use-case diagrams, constraints, and project plan (`A04`: 80h = €2,000 unassisted equivalent). |
| **CU01, CU10 (Auth & Security)** | 5 | 10 | 10 | 20 | 10 | **55** | Role-based authentication, session management (`SCU01`), and security boundary validation across `client` and `server`. |
| **CU19 (Patient Registration)** | 5 | 8 | 10 | 15 | 7 | **45** | Core `Patient` and `MedicalRecord` POJO modelling, validation rules, and persistence contracts. |
| **CU02–CU04, CU06–CU09 (Patient Flows)** | 8 | 12 | 15 | 35 | 20 | **90** | Multi-platform appointment consultation, confirmation, guidelines (`CU09`), and notifications in `client`. |
| **CU05 (Historical Report Export)** | 2 | 3 | 5 | 10 | 5 | **25** | Low-priority report formatting and export utility (`CU05`). |
| **CU11–CU14, CU16–CU18 (Physician Orders & Alerts)** | 10 | 18 | 25 | 45 | 22 | **120** | Complex clinical domain logic (`ExaminationOrder`), non-destructive cancellation (`D-015`), and urgent validation (`CU17`). |
| **CU15 (Report Consultation)** | 4 | 6 | 8 | 14 | 8 | **40** | Physician diagnostic report retrieval and status filtering. |
| **CU20–CU26 (Scheduling & Admin)** | 8 | 15 | 20 | 35 | 17 | **95** | Radiological room/modality slot allocation, conflict detection, and administrative calendar management. |
| **CU27–CU32 (External Adapters & Audit)** | 5 | 10 | 15 | 20 | 10 | **60** | Designing and coding HL7/FHIR/DICOM simulation adapters (`SSO`, `EHR`, `Admissions`, `RIS/PACS`) and audit logs. |
| **ItN (Transition & Final QA)** | 8 | 18 | 27 | 56 | 51 | **160** | Full manual end-to-end integration, ISO/IEC 25010 compliance verification, deployment scripts, and user manual. |
| **Total (Without AI)** | **90** | **130** | **150** | **250** | **150** | **770** | **Baseline human-only engineering effort (770 h × €25/h = €19,250).** |

### With AI assistance

| Use-case ID | R | A | D | I | T | Total human hours | Justification |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **It0 (Inception Baseline)** | 18 | 15 | 7 | 0 | 0 | **40** | AI-assisted requirement cross-checking and Wiki structuring; matches fixed **€1,000** `It0` budget cap (`A04`: 40h × €25/h). |
| **CU01, CU10 (Auth & Security)** | 2 | 4 | 5 | 9 | 5 | **25** | Copilot accelerates DTO/token boilerplate and JUnit security tests; human focus on boundary review. |
| **CU19 (Patient Registration)** | 2 | 4 | 4 | 7 | 3 | **20** | Rapid POJO generation (`#45`) and automated unit test scaffolding with human domain verification. |
| **CU02–CU04, CU06–CU09 (Patient Flows)** | 4 | 6 | 7 | 15 | 8 | **40** | AI-assisted UI/controller scaffolding and notification templates in `client`. |
| **CU05 (Historical Report Export)** | 1 | 1 | 2 | 4 | 2 | **10** | Boilerplate export generation with minimal manual overhead. |
| **CU11–CU14, CU16–CU18 (Physician Orders & Alerts)** | 5 | 8 | 11 | 21 | 10 | **55** | AI drafts service templates; human engineers verify clinical state transitions and `D-015` deactivation logic. |
| **CU15 (Report Consultation)** | 2 | 3 | 4 | 6 | 5 | **20** | Fast query/DTO generation and test case synthesis. |
| **CU20–CU26 (Scheduling & Admin)** | 4 | 7 | 9 | 17 | 8 | **45** | AI assists with scheduling algorithms and edge-case test generation; human review ensures conflict-free logic. |
| **CU27–CU32 (External Adapters & Audit)** | 3 | 4 | 6 | 8 | 4 | **25** | Spec-driven generation of mock adapter classes (`#46`) and synthetic clinical datasets (`D-012`). |
| **ItN (Transition & Final QA)** | 4 | 8 | 15 | 28 | 25 | **80** | AI assists with test suite expansion and user manual drafting; matches fixed **€2,000** `ItN` cap (`A04`: 80h × €25/h). |
| **Total (With AI)** | **45** | **60** | **70** | **115** | **70** | **360** | **AI-augmented human effort (360 h × €25/h = €9,000 human labour, a 53.2% reduction).** |

## 8. Overall iteration estimates

| Iteration | Phase | Component(s) | Hours with AI | Hours without AI | Planned duration | Estimated cost |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| **It0** | Inception | Wiki, `docs/diagrams` | 40 h | 80 h | 3 weeks (19/10 – 08/11) | **€1,000** *(labour)* |
| **It1** | Elaboration | Root POM, `server` and `client` (with shared contracts planned as `common` if extracted) | 45 h | 105 h | 1 week (09/11 – 13/11) | **€1,125** *(labour)* |
| **It2** | Construction I | `server` and `client` | 80 h | 175 h | 1.5 weeks (14/11 – 22/11) | **€2,000** *(labour)* |
| **—** | *Santa Tecla Break* | *Academic Holiday Freeze (No Lab)* | *0 h* | *0 h* | *1 week (23/11 – 27/11)* | **€0** |
| **It3** | Construction II | `server` and `client` | 65 h | 135 h | 1 week (28/11 – 04/12) | **€1,625** *(labour)* |
| **It4** | Construction III | `server` and `client` | 50 h | 115 h | 1 week (05/12 – 10/12) | **€1,250** *(labour)* |
| **ItN** | Transition | All modules, QA suite, User Manual | 80 h | 160 h | 0.5 weeks (11/12 – 15/12) | **€2,000** *(labour)* |
| **Total** | **All Phases** | **Full Multi-Module System** | **360 h** | **770 h** | **8 calendar weeks** | **€9,000 labour** *(+ €60 AI = **€9,060**)* |

### Explanation of estimates
Estimates were obtained by decomposing the 32 functional requirements (`RF01–RF32`) into cohesive use-case groups and estimating person-hours across each RADIT discipline (`§7`). In accordance with `A04`, Iteration 0 (`It0`) is anchored at **40 hours (€1,000)** and Iteration N (`ItN`) at **80 hours (€2,000)** at the standard consultant rate of **€25/hour**, while intermediate iterations (`It1–It4`) account for the remaining **240 hours (€6,000)** of AI-assisted human effort.

Effort (person-hours) is converted into calendar duration by dividing iteration workload across the **6-member team** (~11 hours/week per member, yielding **66 team hours/week** active capacity), respecting prerequisite dependencies (`CU01/CU10/CU19` in `It1–It2` before `CU20/CU15` in `It3`), parallel client-server development across the `server` and `client` Maven submodules, mandatory peer PR review latency (`C03`, `A05`), and the zero-hour **Santa Tecla academic break (23–27 November)**.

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
| **Academic IDE & Modelling Tools (VS Code, Visual Paradigm)** | €0 | **€0** | Covered by UCLM institutional/free student licenses (`C01`, `D-003`). |

Total estimated cost without AI: **€19,250**  
Total estimated cost with AI: **€9,060**

## 11. Schedule and release calendar

| Iteration / milestone | Deliverable / component | Target version | Start date | Finish date | Responsible members | Related issues |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **It0 – Inception (Kickoff & Requirements)** | Repository setup, Git Flow, `RF01–RF32` & initial UC identification | `v0.0.1` | 19/10/2026 | 01/11/2026 | All team (`@hatimbenayad`, `@Felipe-Dionisio`, `@berquepica`, `@aycagorgulu0`, `@minaOZ`, `@beyzabalota1`) | `#12`, `#17`, `#18` |
| **It0 – Inception (Diagrams & Planification)** | Client & Server Use-Case Diagrams, `Planification.md` finalized | `v0.0.1` | 02/11/2026 | 08/11/2026 | `@berquepica`, `@beyzabalota1`, `@aycagorgulu0`, `@minaOZ`, `@Felipe-Dionisio`, `@hatimbenayad` | `#28`, `#29`, `#31`, `#35–#40` |
| **It1 – Elaboration (Architectural Baseline & Theory 1)** | Multi-module Maven POM (`server`, `client`), Core POJOs, Mock Contracts, **Theory Assignment 1** | `v0.1.0` | 09/11/2026 | **13/11/2026** | `@hatimbenayad` (Maven), `@Felipe-Dionisio` (Domain), `@berquepica` (Adapters), `@aycagorgulu0` & `@minaOZ` (Diagrams) | `#41`, `#42`, `#43`, `#44`, `#45`, `#46` |
| **It2 – Construction I (Core Auth & Orders)** | Auth (`CU01`, `CU10`), Patient Registry (`CU19`), Physician Orders (`CU11–CU14`, `CU16–CU18`) | `v0.4.0` | 14/11/2026 | 22/11/2026 | All team (Server & Client feature branches) | Milestone `It2` Issues |
| **Santa Tecla Academic Break** | *No Lab Session / Holiday Freeze (0 billable hours)* | *N/A* | **23/11/2026** | **27/11/2026** | *None (Academic Holiday per `D-016`)* | `D-016` |
| **It3 – Construction II (Scheduling & Validation)** | Scheduling (`CU20–CU26`), Report Consultation & Urgent Alerts (`CU15`, `CU17`) | `v0.6.0` | 28/11/2026 | 04/12/2026 | All team (Server & Client feature branches) | Milestone `It3` Issues |
| **It4 – Construction III (Patient Portal & Wiring)** | Patient Appointment/Guideline flows (`CU02–CU09`), Full Adapter Integration (`CU27–CU32`) | `v0.8.0` | 05/12/2026 | 10/12/2026 | All team (`@berquepica` & `@Felipe-Dionisio` adapter sync) | Milestone `It4` Issues |
| **ItN – Transition (Final Release & Lab Evaluation)** | End-to-end integration tests, ISO/IEC 25010 QA, User Manual, **Final Lab Deliverable** | `v1.0.0` | 11/12/2026 | **15/12/2026** | `@hatimbenayad` (Release Lead) & All team | Milestone `ItN` Issues |

Planned project completion date: **15 December 2026**

## 12. Risks and contingency

| Risk | Description & impact | Mitigation strategy | Owner |
|---|---|---|---|
| R01 · AI interface mismatch | Severity: High · Probability: Medium. AI-generated code may not match the agreed interfaces, causing rework and delaying integration. | Define interfaces in writing before generation; review AI output against them before merging. | Berke Taha Özdemir |
| R02 · Exam congestion | Severity: High · Probability: High. Exams, assignments and travel in late November reduce the available hours in §3, and the Santa Tecla week (23/11–27/11) provides 0 billable hours. | Schedule critical tasks before the exam period; assign work according to the availability in §3; keep a buffer for the Santa Tecla week. | Hatim Ben Ayad |
| R03 · Unit test / build failure | Severity: Medium · Probability: Medium. Failing or missing tests may block acceptance of an iteration. | Enforce passing JUnit tests in CI (`mvn -B verify`); write unit tests alongside every feature. | Mina Özdoğan |
| R04 · PR review latency | Severity: Medium · Probability: High. Pending reviews leave AI agents waiting for human approval and delay merges. | Agree on a 24-hour review target; the two Git experts alternate as reviewers. | Beyzanur Balota |
| R05 · Mock adapter divergence | Severity: Medium · Probability: Medium. Mocks of external hospital systems may drift from the real behavior and break integration late. | Add contract tests; compare mocks against the real interface at each iteration. | Ayça Görgülü |

## 13. Progress and changes

| Date | Planned result | Actual result / deviation | Reason | Corrective action | Related record |
|---|---|---|---|---|---|
| 19/10/2026 | Kickoff & scope split | Meeting 1 completed | Project initiation | Actor domains assigned | [Meeting 01](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Minutes-of-meetings) |
| 26/10/2026 | Client/Server diagrams | Meeting 2 completed | Actor inheritance doubts | Generalization + exclusion table agreed | [Issue #28](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28) |
| 08/11/2026 | Multi-module Maven setup | Root POM, `server` & `client` merged | Aligned with course CI standard | PR #49 merged into `develop` | [Issue #42](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/42) |

## 14. Supporting documents

* Requirements and use cases: [Use case diagrams](https://github.com/hatimbenayad/2026-ISO2-A.05/tree/develop/docs/diagrams/use-cases)
* Effort estimates: [RADIT Effort Tables (§7–§10)](#7-detailed-use-case-effort-estimates)
* Meeting minutes: [Minutes of meetings](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Minutes-of-meetings)
* Planning decisions: [DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md)
* GitHub milestones: [Milestones](https://github.com/hatimbenayad/2026-ISO2-A.05/milestones)

