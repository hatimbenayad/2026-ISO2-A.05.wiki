# Self-assessment and experience

Each team member writes their own section (first person). Contributions are
backed by evidence in the repository (commits, pull requests, issues, wiki
pages, minutes) and can be checked in GitHub Insights.

**Status:** Complete Lifecycle Baseline (`It0–It4` Transition · **`v1.0.0` Released**)  
**Last updated:** 15/12/2026

---

## Index

1. [Hatim Ben Ayad (Coordinator)](#1-hatim-ben-ayad--coordinator)
2. [Felipe Dionisio (Secretary & SQA Lead)](#2-felipe-dionisio--secretary--sqa-lead)
3. [Berke Taha Özdemir (Git expert)](#3-berke-taha-özdemir--git-expert)
4. [Beyza Nur Balota (Git expert)](#4-beyza-nur-balota--git-expert)
5. [Mina Özdoğan (Maven expert)](#5-mina-özdoğan--maven-expert)
6. [Ayça Görgülü (Maven expert)](#6-ayça-görgülü--maven-expert)
7. [Team-level reflection](#7-team-level-reflection)

---

## 1. Hatim Ben Ayad — Coordinator

### 1.1 Role and responsibilities
Team coordinator, SCM manager, and software architect. I initialized and configured the repository (collaborators, Git Flow branching model, `develop` as the default branch, and GitHub Ruleset `24678480` enforcing branch protection with documented emergency coordinator bypass under `D-027`). Across `It1–It4` and Delivery 2, I managed all releases (`v0.0.1`–`v1.0.0`), authored the multi-module Maven structure (`common-contracts`, `server`, `client`, `app/`), implemented Admissions (`CU19–CU23`), configured `-Pquality` / `site:stage`, and co-authored `Testing-P1` code, `P3` Theory PDF, and `P2` JUnit `hotfix` (`120` tests).

### 1.2 Contributions (with evidence)
| Area | What I did | Evidence |
|---|---|---|
| Repository and Git Flow | Repo initialization, branch protection rules on `develop`/`main`, authoring PR template | [PR #5](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/5), [PR #11](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/11), commit `4d92727` |
| Requirements and use cases | Administrative/Admissions requirements (RF19–RF26) review and use case diagram | [Issue #9](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/9), [PR #19](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/19), `docs/diagrams/use-cases/client/administrative/` |
| Architecture and build | Root aggregator POM and multi-module Maven skeleton (`server`, `client`) | commit `58d5651`, [PR #49](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/49), [PR #53](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/53) |
| Release management | Published Releases `v0.1.0`, `v0.2.0`, `v0.3.0`, and final `v1.0.0` (`d7646f4` / PR `#238`) | commits `ab48ec0`, `20c08ce`, [PR #58](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/58), [PR #118](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/118), [PR #215](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/215), [PR #238](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/238) |
| Decisions and planning | Maintained `DECISIONS.md` (`D-001` through `D-032`), coordinated `Planification.md` | [DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md), [Planification](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Planification) |
| Deliverable 1 Lead | Assembled and coordinated Theoretical Assignment 1 report and submission | Submitted on Moodle 13/11/2026 (`It1` `v0.1.0`) |
| PR Reviews & Merges | Peer-reviewed and merged team pull requests | [PR #1](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/1), [PR #4](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/4), [PR #19](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/19), [PR #20](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/20), [PR #21](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/21), [PR #32](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/32), [PR #33](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/33), [PR #50](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/50), [PR #51](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/51), [PR #54](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/54) |
| Construction II & Releases (`v0.2.0–v0.3.0`) | Delivered `It3` shared contracts, Admissions workflows (`CU20–CU23`), Swing portability fix, and `v0.2.0`/`v0.3.0` releases | [PR #165](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/165), [PR #195](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/195)–[PR #197](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/197), [PR #209](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/209), [PR #215](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/215)–[PR #216](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/216) |
| Transition & Delivery 2 (`P1–P3`) | Co-authored `Testing-P1` code, `P3` Theory PDF, `P2` JUnit `hotfix` (`120` tests), plus Transition QA (`-Pquality`), `app/` launcher, Javadoc/JXR site & Wiki | [PR #222](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/222), [PR #229](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/229)–[PR #232](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/232), [`Testing-P1`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1), [`Testing-P2`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2), [`Testing-P3`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) |

### 1.3 What went well
- Setting up branch protection on `develop` and `main` right from Day 1 prevented accidental direct pushes and ensured every contribution went through peer review.
- Partitioning functional requirements by user actor (D-001) allowed all 6 members to work concurrently without blocking each other.
- Delivered Theoretical Assignment 1 on time on November 13 with full alignment across planning, SCM, and quality assurance.

### 1.4 What went wrong or was difficult
- Visual Paradigm binary `.vpp` files cannot be merged automatically via Git diffs. Combining individual actor diagrams into `GeneralClientDiagram.vpp` created an assembly bottleneck that required manual consolidation.
- Managing early commit email attribution when working across multiple IDE environments required re-linking accounts to ensure clean contributor graphs.

### 1.5 What I learned
- **Software configuration management:** How to configure robust GitHub branch protection rules, manage multi-module Maven version increments, and enforce conventional commit conventions across a team.
- **Unified Process / planning:** How to structure iterations around risk and use-case criticality, and how to calibrate planned effort against real member availability and university exam schedules.
- **Working with AI agents under human control:** The necessity of Spec-Driven Development (D-014): generative AI must only be used to implement pre-designed contracts and tests, never to invent architecture or domain boundaries autonomously.
- **Teamwork and coordination:** As coordinator, setting clear expectations, maintaining active milestone boards, and conducting daily asynchronous check-ins are critical to keeping 6 engineers synchronized.

### 1.6 What I would do differently
- Modularize Visual Paradigm diagrams into smaller, isolated package files earlier in Inception to avoid single-file merging bottlenecks.
- Integrate the JaCoCo test coverage plugin into the CI workflow from the very first commit of Elaboration.

### 1.7 Self-grade of my contribution
**9.5 / 10** — Led project governance across `It0–It4`, established the 4-module Maven and QA architecture (`843` tests, `0` SpotBugs/Checkstyle defects), shipped Admissions (`CU19–CU23`), published Releases `v0.1.0`–`v1.0.0`, and delivered `P1`/`P3`/`P2` work in Delivery 2.

---

## 2. Felipe Dionisio — Secretary & SQA Lead

### 2.1 Role and responsibilities
Team secretary and SQA lead. I was responsible for authoring and maintaining official meeting minutes for all team sessions, creating the initial project decisions log (`DECISIONS.md`), defining use case issue templates, modeling the System Administrator client interface, and implementing the core architectural baseline entities, DTOs, and the complete CU19 patient demographic registry service in `common-contracts` and `server`.

### 2.2 Contributions (with evidence)
| Area | What I did | Evidence |
|---|---|---|
| Project Governance | Documented and reviewed official meeting minutes for Meetings 1 through 12 | [Minutes-of-meetings Wiki](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Minutes-of-meetings) |
| Architecture & Contracts | Authored core domain POJOs (`User`, `Role`, `Patient`, `MedicalRecord`, `ExaminationOrder`) | [PR #52](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52), `common-contracts/src/main/java/` |
| Implementation (CU19) | Implemented `PatientRegistryService`, `InMemoryPatientRepository`, DTOs | [PR #52](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52), `server/src/main/java/` |
| Unit Testing | Authored 85+ unit tests with fixed clocks, test doubles, and parameterized edge cases | `PatientRegistryServiceTest.java`, `InMemoryPatientRepositoryTest.java` in [PR #52](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52) |
| Analysis & Design Models | Modeled `CU19-register-patient-communication` and `It1-baseline-design` | `docs/diagrams/design/It1-baseline-design.vpp`, `docs/diagrams/analysis/CU19-communication.vpp` |
| Decisions Log | Created initial `DECISIONS.md` file and maintained iterative entries | [DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md) |
| Templates & Requirements | Authored use case issue template and SysAdmin requirements (RF27–RF32) | [PR #4](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/4), [PR #11](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/11), [Issue #10](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/10), [Issue #30](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/30) |
| Construction II (`CU30–CU32` & Design) | Delivered immutable audit trail, backup service, adapter dashboard, `It3-server-design` UML, and `It2` server architecture | [PR #204](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/204), [PR #206](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/206), [PR #208](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/208), [PR #211](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/211), `docs/testing/it3-audit-metrics-test-design.md` |
| Delivery 2 (`P1`, `P2`, `P3`) | Co-authored `Testing-P1` `develop` code, `P3` Theory PDF, and `P2` JUnit `hotfix` (`120` tests) | [`Testing-P1`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1), [`Testing-P2`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2), [`Testing-P3`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) |

### 2.3 What went well
- Writing unit tests using `Clock.fixed()` and hand-written fake repositories allowed testing complex clinical validation rules (future dates, duplicate DNI, whitespace trimming) with 100% deterministic reproducibility.
- Strictly enforcing Decision D-015 (non-destructive deactivation/discharge) in code ensured patients are never deleted from system memory.
- Maintaining detailed meeting minutes ensured all technical decisions were recorded with explicit rationale.

### 2.4 What went wrong or was difficult
- Bundling multiple domain models, DTOs, and the CU19 service into a single large pull request (PR #52) created a review bottleneck. It should have been partitioned into smaller, atomic PRs.
- Clarifying the exact domain semantics of `Role.PHYSICIAN` inheriting `Role.PATIENT` required multiple iterations to ensure physicians cannot bypass administrative workflows.

### 2.5 What I learned
- **Software configuration management:** How to maintain clean PR scope and the importance of cross-reviewing pull requests before merging.
- **Unified Process / planning:** How domain modeling in Elaboration creates the contract foundation that all subsequent Construction iterations rely upon.
- **Working with AI agents under human control:** AI is effective at generating boilerplate getters/setters and test cases, but human engineering is required to define validation constraints and immutability rules.
- **Teamwork and coordination:** The value of structured meeting agendas and immediate documentation of agreed decisions.

### 2.6 What I would do differently
- Split large architectural contributions into smaller, incremental pull requests (e.g. domain entities first, DTOs second, service and persistence third).

### 2.7 Self-grade of my contribution
**9.5 / 10** — Maintained meeting minutes and `DECISIONS.md`, authored the core domain model (`CU19`) and `CU30–CU32` Audit/Backup/Adapter stack (`PR #204/#206/#208`), delivered `It1–It3` server design UML (`PR #211`), and co-delivered Delivery 2 (`P1` code, `P3` PDF, `P2` `hotfix`).

---

## 3. Berke Taha Özdemir — Git expert

### 3.1 Role and responsibilities
Git expert, UI lead, and integration engineer. Across `It0–It4` and Delivery 2, I modeled the comprehensive server use case diagram (`SCU01–SCU13`, `E01–E04`), co-authored planning constraints and the release calendar in `Planification.md`, authored `It2` (`#71`) and `It3` (`#207`) client design class diagrams, built the `It2` Physician Swing UI (`#83`) and PACS/reporting black-box tests (`#75`), delivered the `CU05–CU09` notifications/PDF/clinical history stack and `MultiRoleNavigationContainer`, fixed `CU32` diagram clarity (`PR #234`), and co-authored `Testing-P3` code, `P2` PDF, and `P1` `hotfix`.

### 3.2 Contributions (with evidence)
| Area | What I did | Evidence |
|---|---|---|
| Server Modeling | Modeled Server Use Case Diagram (SCU01–SCU13, external platform actors E01–E04) | [PR #32](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/32), [PR #50](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/50), `docs/diagrams/use-cases/server/` |
| Planning & SCM | Authored §1 Planning Approach, §4/§5 Priorities/Phases, and §11 Release Calendar | [Planification Wiki](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Planification), [Issue #17](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/17) |
| Project Constraints | Co-authored system constraints C01–C18 and SCM branching specifications | [Issue #18](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18), [Issue #31](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/31) |
| Architecture (Adapters) | Authored specification for simulated external healthcare mock adapters (D-012) | [Issue #46](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/46) |
| Deliverable 1 Support | Contributed SCM release schedules and RADIT effort tables to Theoretical Report 1 | [Planification](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Planification), [DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md) |
| Construction I (`It2` Client, Tests & Design) | Authored `It2-client-design` UML (`#71`), Physician Swing workspace (`#83`), and PACS/reporting black-box suite (`#75`) | [PR #102](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/102), [PR #103](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/103), [PR #108](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/108), `docs/testing/it2-pacs-reporting-test-design.md` |
| Construction II (`CU05–CU09`, UI & `It3` Design) | Authored `CU05–CU09` & `CU26–CU27` BCE diagrams, delivered notifications/PDF/clinical history stack, `MultiRoleNavigationContainer`, `It3-client-design` UML (`#207`), and `CU32` diagram fix | [PR #166](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/166)–[PR #170](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/170), [PR #187](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/187)–[PR #191](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/191), [PR #213](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/213), [PR #234](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/234), `docs/testing/it3-notifications-history-test-design.md` |
| Delivery 2 (`P1`, `P2`, `P3`) | Co-authored `Testing-P3` `develop` code, `P2` Theory PDF, and `P1` JUnit `hotfix` (`84` tests) | [`Testing-P1`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1), [`Testing-P2`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2), [`Testing-P3`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) |

### 3.3 What went well
- Decoupling the 13 server orchestrations from client UI interactions provided clear architectural separation of concerns.
- Successfully aligned the release calendar with university examination blackout periods and the Santa Tecla holiday break.

### 3.4 What went wrong or was difficult
- Formatting 13 server use cases and 4 external system actors in Visual Paradigm without overlapping connector lines required substantial layout refactoring.
- Resolving Git branch tracking across multiple feature branches required careful rebasing against `develop`.

### 3.5 What I learned
- **Software configuration management:** Advanced Git Flow management, resolving branch divergency, and configuring CI workflow checks.
- **Unified Process / planning:** How to align RADIT effort allocations across iterations and maintain critical paths.
- **Working with AI agents under human control:** Using AI to validate model consistency and check traceability between functional requirements and use cases.
- **Teamwork and coordination:** Collaborating closely with the planning team to ensure constraints and availability tables aligned.

### 3.6 What I would do differently
- Scaffold the mock adapter interfaces in code earlier in Elaboration so backend test suites could link against them sooner.

### 3.7 Self-grade of my contribution
**9.0 / 10** — Authored the server use case model, `It2`/`It3` client design UMLs (`#71`, `#207`), `It2` Physician UI & PACS tests (`#83`, `#75`), `CU05–CU09` notifications/PDF/history stack, and co-delivered Delivery 2 (`P3`/`P2`/`P1`).

---

## 4. Beyza Nur Balota — Git expert

### 4.1 Role and responsibilities
Git expert, planning analyst and backend developer. In Inception/Elaboration I drafted the team constraints, the Team Availability and capacity model (66 person-hours/week, blackout dates) and the project Risk Matrix for Theoretical Assignment 1. In Construction I and II I owned the examination order backend (`CU10–CU12`, `CU16`) and the complete patient self-service stack (`CU01–CU04`) from analysis diagrams to server, Swing views and black-box tests. In Delivery 2 I worked in Pair 3 (with Berke) on P3 code, the P2 theory report and the P1 JUnit suite.

### 4.2 Contributions (with evidence)
| Area | What I did | Evidence |
|---|---|---|
| Team Availability | Authored §3 Team Availability table (66 h/week aggregate, exam & travel blackout dates) | [Planification Wiki §3](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Planification) |
| Constraints Formulation | Co-authored constraints C01–C18 on GitHub Wiki and project plan | [Issue #18](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/18), [Issue #31](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/31) |
| Risk Management | Formulated §12 Risk Matrix identifying risks R01–R05 with concrete mitigations | [Planification Wiki §12](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Planification) |
| Assumptions & Deliverable 1 | Reviewed assumptions A01–A09 and audited RADIT calculations for Santa Tecla academic-break alignment (`30/10–06/11`, `D-016`) | [Planification Wiki §2](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Planification), submitted on Moodle 13/11/2026 |
| It2 — Orders backend (`CU10–CU12`, `CU16`) | `InMemoryOrderRepository` (no delete, D-015) and `ExaminationOrderService` (prescribe, modify, cancel, record procedure execution) with unit tests | [Issue #82](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/82), [PR #107](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/107), [PR #111](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/111) |
| It2 — Analysis | Drafted BCE communication diagrams for `CU16` and `CU17` | commits `9e3bd3f`, `4b92ead` |
| It3 Stage 1 — Analysis (`CU01–CU04`) | BCE communication diagrams for the Patient Portal core | `docs/diagrams/analysis/CU01–CU04-communication.vpp/.png` (#129–#132) |
| It3 Stage 2 — Patient self-service (`CU01–CU04`) | `AppointmentService` with own-care RBAC (D-018) and soft cancel (D-015), reschedule requests routed to Admissions, `PatientAppointmentView` Swing views, EP/BVA design + `PatientAppointmentBlackBoxTest` (36 test methods) | [PR #182](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/182), [PR #183](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/183), [PR #184](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/184), `docs/testing/it3-patient-appointment-test-design.md` |
| AI accounting | Logged my AI sessions (D-024) | [`AI_TOKEN_LOG.md`](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/docs/management/AI_TOKEN_LOG.md) |
| Delivery 2 — P3 code (`develop`) | `SensorReading` entity with sensor validations and `IrrigationMode` enum | [`Testing-P3` PR #4](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3/pull/4) |
| Delivery 2 — P2 Theory PDF | Co-authored the TW.02.01 report (Q1–Q10, real Microsoft PICT run, mutation analysis: 53/53 killable mutants) and the PICT model | [`ISO2-2026-GrupoA05-Testing-P2.pdf`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2/blob/hotfix/docs/ISO2-2026-GrupoA05-Testing-P2.pdf) |
| Delivery 2 — P1 JUnit (`hotfix`) | `ParkingCalculatorTest` (54 of the 84 tests: BVA, each-choice/pairwise, DC/MC-DC, error guessing) | [`Testing-P1` hotfix](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1/tree/hotfix), commit `69f2f02` |

### 4.3 What went well
- Establishing individual availability limits early prevented the team from over-committing during heavy midterm exam weeks (Nov 18–21).
- Writing the EP/BVA table for `CU01–CU04` before the JUnit suite made the own-care rule (D-018) concrete: every "another patient's appointment" class became a negative test.
- Using a fixed `Clock` in `AppointmentService` made time-dependent rules (reschedule only to a future time) fully deterministic in tests.
- In Delivery 2, running the real PICT tool instead of building the pairwise table by hand gave us a verifiable, reproducible test set for P2.

### 4.4 What went wrong or was difficult
- I was late with my first planning task (Meeting 3); the split of the Planification page agreed in Meeting 4 made my part clearer and I delivered it.
- Physician inheritance (D-018) was harder than expected: a physician may consult their own appointments (`CU01`) but not confirm, reschedule or cancel (`CU02–CU04`), which needed two different role checks.
- Swing tests failed on my Mac until I ran them headless (`-Djava.awt.headless=true`).
- Some of my early commits were made under an old Git name, which I fixed in my local Git configuration.

### 4.5 What I learned
- **Software configuration management:** Documentation (Wiki, Markdown) must be governed like code, and small PRs with one issue each are much easier to review than large ones.
- **Unified Process / planning:** The relationship between team velocity, availability constraints and iteration scope, and how analysis diagrams in one stage drive the code of the next.
- **Testing:** How EP/BVA, pairwise and MC/DC complement each other, and that mutation analysis shows which suite really detects faults.
- **Working with AI agents under human control:** AI speeds up boilerplate and test scaffolding, but the role rules, boundaries and expected results must come from a human-designed specification and be reviewed.

### 4.6 What I would do differently
- Start my planning tasks immediately after they are assigned instead of waiting for the whole team's input.
- Write the black-box test design for my use cases already in It2, not only in It3.

### 4.7 Self-grade of my contribution
**9.0 / 10** — Authored the team availability model and risk matrix, delivered the order backend (`CU10–CU12`, `CU16`) and the full patient self-service stack (`CU01–CU04`) with black-box tests, and contributed in all three Delivery 2 repositories.

## 5. Mina Özdoğan — Maven expert

### 5.1 Role and responsibilities
Maven expert and analysis contributor, and owner of the System Administrator user and catalogue features (`CU27–CU29`). I analyzed the Patient actor functional requirements (`RF01–RF09`), authored the Patient client use case diagram, assembled the master `GeneralClientDiagram.vpp`, resolved the Physician–Patient actor generalization (Issue #28), and used the Maven Wrapper (`mvnw.cmd`) for all my Windows builds.

### 5.2 Contributions (with evidence)
| Area | What I did | Evidence |
|---|---|---|
| Patient Use Cases | Analyzed RF01–RF09 and authored Patient client use case diagram | [PR #20](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/20), [Issue #7](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/7), `docs/diagrams/use-cases/client/patient/` |
| Master Diagram Assembly | Assembled master `GeneralClientDiagram.vpp` consolidating all 4 actor packages | [PR #54](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/54), [Issue #35](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/35), `docs/diagrams/GeneralClientDiagram.png` |
| Actor Generalization | Modeled Physician specializing Patient (`Physician ──▷ Patient`) resolving Issue #28 | [PR #51](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/51), [Issue #28](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28), [Issue #36](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/36) |
| Peer Review | Conducted peer reviews of Administrative and Physician use case models | [PR #19](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/19), [PR #21](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/21) |
| BCE Communication Diagrams (It2) | Drew the analysis communication diagrams for CU10, CU11, CU12, CU13, CU16 and CU18 (boundary–control–entity) in Visual Paradigm | [PR #95](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/95)–[PR #100](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/100), `docs/diagrams/analysis/` |
| Mock EHR / PACS Adapters (It2) | Implemented deterministic mock adapters for the external EHR (`E02`) and PACS (`E04`) systems with unit tests (`D-012`) | [PR #110](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/110), `server/src/main/java/es/uclm/esi/iso2/server/adapters/` |
| Construction II (`CU27–CU29`) | Implemented `UserAccountService`, `ModalityCatalogService`, `ExamTypeCatalogService` (deactivation with `deactivatedAt`, `D-015`), the SysAdmin Swing console and the EP/BVA black-box suite (45 rows) | [PR #199](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/199), [PR #200](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/200), [PR #201](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/201), `docs/testing/it3-admin-management-test-design.md` |
| Delivery 2 (`P1`, `P2`, `P3`) | Co-authored `Testing-P2` `develop` code (`StudentProfile`), the `P1` Theory PDF, and the `P3` JUnit suite on `hotfix` (`IrrigationControllerTest` MC/DC and `IrrigationControllerEachChoiceTest` Each Choice, 50 of the 95 tests) | [`Testing-P1`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1), [`Testing-P2`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2), [`Testing-P3`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) |

### 5.3 What went well
- Applying UML actor generalization (`Physician ──▷ Patient`) eliminated redundant use case duplication across the client model.
- In It3, building against the shared `IAdminService` contract (#120) let me develop and test the server services and the Swing console independently, using `NoOpAdminService` in the client tests.
- In Delivery 2, choosing boundary values (29/30/31 and 429/430/431 minutes) for the P1 report paid off: combined with error guessing they killed every killable mutant with only 26 test cases.

### 5.4 What went wrong or was difficult
- Consolidating four independently created `.vpp` models into one master diagram caused connector overlapping that required manual tidying.
- My SysAdmin Swing panel was finished and tested, but wiring it into the main navigation (`MultiRoleNavigationContainer`) was not part of my issue and was not done before the release, so it is not reachable from the `v1.0.0` launcher.
- I first implemented deactivation without a timestamp and had to amend my commit after re-reading `D-015` in `AGENTS.md`.
- I was travelling at the start of It3 (risk `R02`), so my Stage 1 diagrams were reassigned and I caught up on the code afterwards.
- In P3, the first test split only covered MC/DC, so the Each Choice, pairwise and decision coverage suites (sections 6–8) were added in the final audit.

### 5.5 What I learned
- **Unified Process / analysis:** How BCE communication diagrams turn a use case into the boundary, control and entity classes that later appear in the code.
- **Testing:** In the P1 report, mutation analysis showed that full decision coverage (7 tests) killed only 75% of the mutants, while pairwise and boundary values with error guessing killed all of them. Coverage is not the same as fault detection.
- **Working with AI agents under human control:** AI (Copilot) wrote most of the code from my prompts, but I had to design the test cases, check every file against the issue and the team rules, and log the usage (`D-014`).
- **Teamwork and coordination:** Stacked branches (`test/*` on top of `feature/*`) and one reviewer per pair (`D-009`) kept parallel work reviewable.

### 5.6 What I would do differently
- Define standardized Visual Paradigm styling templates (font sizes, box dimensions) before individual modeling begins.
- Include the navigation wiring in the same issue as a UI panel, so a feature is not "done" until it can be reached in the app.
- Check a test split against every required section of the statement before starting, not at the end.

### 5.7 Self-grade of my contribution
**9.0 / 10** — Authored the patient use case model, assembled `GeneralClientDiagram`, resolved `Physician ──▷ Patient` (`#28`), drew six It2 BCE communication diagrams and the mock EHR/PACS adapters, delivered SysAdmin (`CU27–CU29`) backend/UI/tests, and co-delivered Delivery 2 (`P2`/`P1`/`P3`, 50 of the 95 P3 tests).

---

## 6. Ayça Görgülü - Maven expert

### 6.1 Role and responsibilities
Maven expert. I analyzed the Physician functional requirements (`RF10–RF18`) and authored the Physician client use case diagram, modeled the BCE communication diagrams of `CU14`, `CU15` and `CU17`, implemented the diagnostic report service (`CU14`) and the billing and tariffs stack (`CU24–CU26`: server service, black-box test suite and Swing views), and kept diagram files consistent in the repository. In Delivery 2 I worked in Pair 2 with Mina Özdoğan: the `Testing-P2` evaluator and CLI (Step 1), the `Testing-P1` test design PDF (Step 2) and the `Testing-P3` JUnit suites on `hotfix` (Step 3).

### 6.2 Contributions (with evidence)
| Area | What I did | Evidence |
|---|---|---|
| Physician use cases | Analyzed RF10–RF18 and authored the Physician client use case diagram; removed RIS/PACS from the client diagram (it belongs to the server diagram) | [PR #21](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/21), [Issue #8](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/8), commit `a8be6f2` |
| Physician–Patient applicability | Wrote the CU01–CU09 applicability table for the Physician, used for the generalization scope in D-007/D-018 | [Issue #28](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/28) |
| Analysis (BCE communication diagrams) | `CU14` Manage diagnostic report, `CU15` View medical images, and the redrawn `CU17` Document incident (the old file contained CU16 because #68/#69 had swapped titles) | [PR #105](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/105), [PR #106](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/106), [PR #214](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/214) |
| Diagram maintenance | Renamed `CU14-communication.vpp`, removed the duplicate `Physician/Physician/` folder, fixed the CU32 and actor labels of the SysAdmin diagram | [PR #210](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/210), [PR #235](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/235) |
| Construction I (`CU14`) | `DiagnosticReportService` (reports and clinical incidents) with its unit tests | [PR #109](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/109) (Issue #84) |
| Construction II (`CU24–CU26`) | Server `BillingService`, black-box EP/BVA test design and JUnit suite, client billing Swing views | [PR #198](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/198), [PR #202](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/202), [PR #203](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/203), `docs/testing/it3-billing-tariffs-test-design.md` |
| Delivery 2 · Step 1 (`Testing-P2`) | `ScholarshipEvaluator` (priority-ordered rules) and the decoupled `ScholarshipCLI` | [`Testing-P2`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2) commits `1127806`, `163bd82` |
| Delivery 2 · Step 2 (`Testing-P1`) | Test design PDF with Mina: assumptions justified from Pair 1's issues, technique per test value, pairwise suite built with the class algorithm (AETG, 37 cases, minimum size) and checked with PICT, MC/DC on boundary values, and a mutation analysis of 18 mutants executed against the code | [`ISO2-2026-GrupoA05-Testing-P1.pdf`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1/blob/hotfix/docs/ISO2-2026-GrupoA05-Testing-P1.pdf) |
| Delivery 2 · Step 3 (`Testing-P3`) | `SensorReadingTest` (EQ01–EQ02, EQ04–EQ09) and `GreenhouseCLITest` (CL1–CL5 and the end-of-input defect); with Mina's suite, 31 tests and JaCoCo ≥ 80% on `hotfix` | [`Testing-P3`](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) commits `91f1ff3`, `a00a9ea` |
| Maven | Ran `mvn verify` with the JaCoCo gate before every push; added the Maven `target/` folder to `.gitignore` in `Testing-P3` | `Testing-P3` commit `5657cc1` |

### 6.3 What went well
- Drawing the BCE communication diagrams before coding made the `CU14` service straightforward: the control's checks and the entities were already decided.
- Designing the billing black-box cases (EP/BVA) before writing the JUnit suite meant every test had a clear reason and an expected value.
- In the P1 test design, executing every test case and every mutant against the real code caught wrong claims early and turned the coverage discussion into measured results.

### 6.4 What went wrong or was difficult
- Some issue specifications were wrong (`#68`/`#69` had swapped titles), so the `CU17` diagram had to be redrawn late.
- Commit author configuration: some commits were first made with the wrong email or account and had to be corrected.
- Visual Paradigm `.vpp` files are binary, so small label fixes always meant re-exporting the image and checking that nothing else changed.

### 6.5 What I learned
- **Software configuration management:** Git Flow in practice (`feature/`, `docs/`, `hotfix` branches, PRs into `develop`, keeping branches after merge), cross-repository issue references, and rewriting my own unpublished-by-others commits safely with `--force-with-lease`.
- **Unified Process / planning:** how analysis (BCE diagrams) feeds design and code in the next iteration, and how wrong specifications propagate if they are not reviewed.
- **Testing:** equivalence classes, boundary values, pairwise with the AETG algorithm, MC/DC, and mutation testing as a way to judge whether coverage actually finds faults.
- **Working with AI agents under human control:** AI speeds up boilerplate and checks, but the test values, assumptions and expected results must be decided and verified by us.

### 6.6 What I would do differently
- Review the issue specifications against the use case catalogue before starting a diagram.
- Configure Git (name and university email) once at the start, globally, to avoid author problems.

### 6.7 Self-grade of my contribution
**9.0 / 10** — Physician requirements and use case model, the `CU14`, `CU15` and `CU17` communication diagrams, the `CU14` and `CU24–CU26` implementation and tests, and Pair 2's work in all three steps of Delivery 2.

---

## 7. Team-level reflection

### 7.1 Project Diary — Planning: plan vs. reality
> Full chronological issue-and-fix diary: see [Engineering-Retrospective-and-Growth](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Engineering-Retrospective-and-Growth).

| Planned Milestone | Target Date | Actual Completion | Cause of Deviation | Corrective Action Taken |
|---|---|---|---|---|
| Inception Scope & Models (`v0.0.1`) | 08/11/2026 | 08/11/2026 | None — completed on schedule | Work divided concurrently by actor (D-001) |
| Elaboration Baseline & Mocks (`v0.1.0`) | 13/11/2026 | 13/11/2026 | None — Deliverable 1 submitted | Synchronized PR #52 with report delivery |
| Construction I Scope (`v0.2.0`) | 22/11/2026 | 24/11/2026 (Released) | Midterm exams (Nov 18–21) & travel | Scoped It2 to 60h, deferring non-core UCs to It3 (D-016) |
| Santa Tecla Holiday Break | 30/10–06/11/2026 | 06/11/2026 (Completed) | University holiday | No in-person lab session; remote async `It0/It1` prep logged in Excel (`D-016`) |
| Construction II Scope (`v0.3.0`; `v0.4.0` consolidated) | 08/12/2026 | 11/12/2026 (Released) | Originally planned `v0.4.0` in `D-020`, but consolidated all remaining 23 UCs (`CU01–CU09`, `CU20–CU32`) in 3 RADIT stages (`#119`, `#144`, `#151`) to protect the Dec 15 deadline | Rather than publishing an empty `v0.4.0` tag, logged Decision `D-028`, shipped `v0.3.0` ([PR #215](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/215)), and transitioned directly to `v1.0.0` |
| Final QA & Evaluation (`v1.0.0`) | 15/12/2026 | **Released (`14/12/2026`, `d7646f4`)** | Consolidated Transition & pre-submission audit | Merged `-Pquality` (`#225`), `app/` launcher (`#226`), Javadoc/JXR site & `TESTING_PLAN.md` (`#227`), `README`/Excel (`#222`), Decisions `D-028..D-032` (`#224`, `#237`, `#240`), Wiki (`#219`, `#228`), Delivery 2 `P1–P3`, and tagged `v1.0.0` (`#238`–`#239`). |

### 7.2 Use of AI agents
- **Tasks delegated to AI agents:** Generating Maven POM boilerplate, scaffolding DTO records, generating repetitive unit test assertion patterns (AAA layout), drafting initial LaTeX tables, and cross-checking requirements-to-use-case traceability.
- **Tasks kept strictly for humans:** System boundary definitions, architectural layer partitioning, clinical domain validation, security and privilege scoping (e.g. physician own-care constraint), test boundary value design, and formal PR approval/merge authority.
- **Errors or hallucinations caught in review:**
  - AI proposed implementing SQL databases and JPA entities; human engineers rejected this in favor of in-memory data structures (Assumption A08 / Decision D-017).
  - AI generated destructive `DELETE` methods for patient records; human engineers corrected this to non-destructive soft cancellation/deactivation (Decision D-015).
  - AI initially allowed unrestricted patient operations under `Role.PHYSICIAN`; human engineers restricted this strictly to own personal care (Decision D-018).
- **Effort comparison:** Traditional unassisted effort was estimated at **770 person-hours** (€19,250); with disciplined AI assistance, planned effort was reduced to **360 person-hours** (€9,060), representing a **53.2% effort savings** while maintaining full human oversight.

### 7.3 Git Flow and Maven in practice
- **What worked:**
  - Mandatory branch protection on `develop` and `main` with two-person peer reviews eliminated regressions.
  - Maven multi-module architecture cleanly decoupled contracts (`common-contracts`) from business logic (`server`) and interfaces (`client`).
  - Maven Wrapper (`mvnw`) enabled uniform build execution across diverse developer environments (Windows, macOS, Linux).
- **Problems encountered (GitHub, Maven & Integration Diary):**
  - **Visual Paradigm & Diagram Swaps (`#68/#69`, `#214`):** Binary `.vpp` files caused merge conflicts and swapped `CU16`/`CU17`; solved by assigning one owner per actor diagram and re-drawing `CU17` (`PR #214`).
  - **GitHub Issue & Board Workflow:** Creating issues and dragging board cards manually was slow and error-prone early on; later we structured templates and automated issue creation/pushing via `gh` CLI and Project Board automation, while fixing early email attribution mismatches cleanly.
  - **Maven Module Isolation & `app/` Launcher (`D-030`, `#226`):** Adding an executable desktop JAR inside `client` would have violated `D-017` (`client` must not import `server`). Solved by introducing a thin 4th Maven module (`app/`) verified by `ArchUnit` (`ClientArchitectureTest`).
  - **Concurrent UI Collision (`#196 -> #205`) & Hidden SpotBugs Defects (`#230`):** Concurrent `It3` UI PRs overwrote navigation constructors (fixed by preserving 1–5-arg constructors in `#205/#206`), and enabling `-Pquality` (`SpotBugs Max`) uncovered `35` real defects under `96%` coverage (`MockPacsAdapter` `Random`, PDF `xref` `\n` hazard), all fixed to `0`.
  - **Standalone Swing Panels (`v1.0.0` Scope):** `PatientAppointmentView` (`CU01–CU04`) and `SystemAdminWorkspacePanel` (`CU27–CU29`) were missed from the 6-button demo sidebar before `v1.0.0` was tagged; rather than rushing a `v1.0.1`, we verified both via headless Swing/JUnit suites and documented them in [Requirements-and-use-cases](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Requirements-and-use-cases).

### 7.4 Testing and quality
- **Test strategy and coverage obtained:**
  - Adopted JUnit 6 Jupiter test architecture with descriptive `@DisplayName`, parameterized testing (`@ParameterizedTest`), and Arrange-Act-Assert structure.
  - Configured `jacoco-maven-plugin` (0.8.14) in the root POM enforcing a strict quality gate of **≥80% line coverage** and **≥75% branch coverage** on `mvn clean verify` alongside `Checkstyle` (`10.21.4`), `SpotBugs` (`4.10.5.0`), `ArchUnit` (`1.5.1`), and optional `PITest` (`1.30.2`).
  - **843 JUnit 6 unit & E2E tests** passing across all 4 reactor modules (`common-contracts`, `server`, `client`, `app`) with zero failures (`88.74%`–`98.83%` line coverage, `83.33%`–`93.92%` branch coverage; **95.69%** overall line / **91.27%** overall branch coverage verified on `v1.0.0`).
  - **Delivery 2 Cross-Testing (`Testing-P1`, `Testing-P2`, `Testing-P3`):** `84` tests (`100%` line/branch) in P1, `183` tests (`100%` line/branch, incl. `PW01–PW63`) in P2, and `31` core + `EC01–EC12`/`EV01–EV22` tests in P3.
- **Quality attributes (ISO/IEC 25010) prioritised:**
  1. **Functional Suitability:** Strict 1:1 mapping between all 32 SESCAM requirements and system use cases.
  2. **Reliability:** Non-destructive cancellation and status tracking (D-015) preventing clinical data loss.
  3. **Maintainability:** Modular Maven architecture, high unit test coverage, and clear interface decoupling.

### 7.5 Main lessons for a future project (Tips for Next Year's Students)
1. **Enforce Automated SQA on Day One:** Setting up automated coverage gates (JaCoCo) and CI workflows early prevents technical debt from accumulating during Construction.
2. **Modularize Modeling Assets:** Binary UML files (`.vpp`) must be decomposed into independent sub-models by package from the start to prevent integration bottlenecks.
3. **Spec-Driven AI Governance:** Generative AI is a massive productivity multiplier for implementation and test scaffolding, but only when guided by unambiguous human specifications, rigorous contract definitions, and mandatory peer-review gates.

### 7.6 Group Self-Assessment & End-to-End Traceability Trail
* **Proposed Group Grade:** **9.5 / 10** — All 6 team members contributed across all Unified Process phases (`It0` Inception through `It4` Transition), delivering all 32 functional requirements (`CU01–CU32`) 1:1 with `843` passing JUnit 6 tests (`95.69%` line / `91.27%` branch coverage, `0` Checkstyle violations, `0` SpotBugs defects), full Git Flow branch retention (`242` PRs, `4` SemVer releases `v0.1.0–v1.0.0`), continuous time & AI token accounting (`360.0 h` RADIT + `AI_TOKEN_LOG.md`), and all 3 Delivery 2 cross-testing repositories (`P1`, `P2`, `P3`).
* **End-to-End Traceability Example (`RF19` — Patient Registration and Discharge):**
  1. **Requirement (`It0`):** `RF19` (*Patient registration and discharge*) assigned to Administrative Staff ([Issue #9](https://github.com/hatimbenayad/2026-ISO2-A.05/issues/9), [PR #19](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/19)) and documented in [Requirements-and-use-cases](https://github.com/hatimbenayad/2026-ISO2-A.05/wiki/Requirements-and-use-cases).
  2. **Analysis & Design (`It1`):** BCE communication diagram (`docs/diagrams/analysis/CU19-communication.{png,vpp}` and `docs/diagrams/design/CU19-register-patient-communication.{png,vpp}`) and class architecture (`It1-baseline-design.svg`, `D-015` non-destructive discharge, `D-017` contract decoupling).
  3. **Contracts & Implementation (`It1` -> `It3`):** Domain models and interface (`Patient`, `PatientDto`, `MedicalRecord`, `IPatientRegistryService` in `common-contracts`), implemented by `PatientRegistryService` and `InMemoryPatientRepository` (`server`, [PR #52](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52)) and surfaced in `AdmissionsWorkspacePanel` (`client`).
  4. **Verification & Releases:** Verified by `PatientRegistryServiceTest`, `InMemoryPatientRepositoryTest`, `PatientTest`, and `EndToEndWorkflowTest`, shipped in [Release `v0.1.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.1.0) and consolidated into [Release `v1.0.0`](https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v1.0.0) (`d7646f4`).

### 7.7 Course Evaluation
* **What we liked:** Learning software engineering as an integrated lifecycle rather than isolated coding—combining Unified Process planning (RADIT, effort estimation, risks), real Git Flow (`develop`/`main`, PR peer reviews, branch protection), multi-module Maven + JaCoCo/Checkstyle/SpotBugs/Site reporting, and cross-testing (`P1–P3`) mirrored how real engineering teams work. Using AI under strict human-in-the-loop (HITL) control also taught us where AI helps and where human architectural judgment is irreplaceable.
* **What we found challenging / would change:** Coordinating binary Visual Paradigm (`.vpp`) merges across 6 engineers created avoidable friction compared to text-based or modular diagrams, and the heavy overlap between `It3` construction, Transition, and Delivery 2 in the final two weeks made scheduling tight alongside exams. Having a brief checkpoint template for Delivery 2 (`Testing-P1..P3`) earlier in the semester would make the cross-pair handoffs even smoother.

