# Engineering Retrospective & Before/After Lessons (`It0–It4`)

> **Team:** Group `2026-ISO2-A.05` · **Course:** Software Engineering II (ISO2, UCLM) · **Lifecycle:** `It0` Inception -> `It4` Transition (`v1.0.0`)  
> **Purpose:** An honest, evidence-backed engineering post-mortem showing the concrete technical mistakes, process collisions, static-analysis discoveries, and usability bugs we hit—how we diagnosed them, what changed (**Before -> After**), and how our engineering maturity evolved across the semester.

---

## 1. Engineering Maturity Progression (`It0 -> It4`)

Before diving into individual incidents, the table below summarizes how our engineering standards evolved from Day 1 of Inception to final Transition:

| Engineering Dimension | Early Baseline (`It0` / `It1`) | Final Transition State (`It4` / `v1.0.0`) | Measurable Growth |
| :--- | :--- | :--- | :--- |
| **Module Boundaries** | Monolithic early sketches (`D-011`) -> manual discipline between `server` & `client` | 4-module isolation (`common-contracts`, `server`, `client`, thin `app/` wrapper) verified automatically by **ArchUnit 1.5.1** | Zero accidental cross-tier leaks (`D-017`, `D-030`) |
| **Verification & Coverage** | `85` baseline JUnit tests; `>= 75%` line / `>= 70%` branch target; `client` at `0%` | **`843` JUnit 6 tests** (`0` failures); **95.69% line / 91.27% branch**; hardened **`>= 80% / >= 75%`** gate + `-Pmutation` (**PITest**) | **+758 automated tests** + fault-injection verification |
| **Code & Bytecode Quality** | Manual PR eye checks (`35` hidden SpotBugs defects existed under `96%` coverage) | Failing **`-Pquality`** build gate (`Checkstyle 10.21.4` + `SpotBugs 4.10.5.0`) + aggregated **Javadoc & JXR** (`site:stage`) | **`35 -> 0`** SpotBugs defects; **`0`** Checkstyle violations |
| **Desktop Packaging & UX** | Client ran only against `NoOp*Service` stubs inside tests; Swing tests failed on Windows | Executable shaded uber-JAR (`radiodiagnostics-<version>.jar`) wired to live `server` services + **Demo Role Switcher** | Full 4-role clinical/admin demo runnable in 1 command |
| **Traceability & Governance** | Stale Wiki sections, surname typos, Unicode link bug, unsynced Excel & diagram mix-ups | Synced 20-page Wiki (`D-001–D-032`), `360.0 h` RADIT Excel, `~1.01M` AI token log, live screenshots & Delivery 2 (`P1–P3`) | 100% bidirectional traceability (`RF01–RF32` -> tests) |

---

## 2. Architecture & Integration Turning Points

### 2.1 Separating Contracts, Services & Composition (`D-011` -> `D-017` -> `D-030`)
- **Before:** Initial planning (`D-011`) split clients into speculative web/mobile skeletons (`servidor`, `cliente-web`, `cliente-movil`), while initial Maven imports placed classes in `server` and `client` without a shared contract module. Later in Transition, building a runnable desktop app tempted adding `<artifactId>server</artifactId>` directly into `client/pom.xml`.
- **What Happened & Diagnosis:** Coupling `client` directly to `server` would have destroyed `D-017`—every Swing panel could bypass interfaces and reach into repositories.
- **After:** We locked **`common-contracts`** in `It1` ([PR #52](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52), `D-017`), guarded it with **`ClientArchitectureTest`** & **`ArchitectureFitnessTest`**, and later added a thin **`app/`** composition-root module ([PR #231](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/231), `D-030`) holding `RadiodiagnosticsDesktopApp` and `EndToEndWorkflowTest`.
- **Lesson Learned:** *Architectural rules only survive deadline pressure when automated fitness tests reject violations at compile/verify time.*

### 2.2 Multi-Role Navigation Collisions (`PR #196` -> `PR #205` & `PR #206`)
- **Before:** Multiple UI teams developed feature panels concurrently (`CU05–CU09`, `CU20–CU23`, `CU24–CU26`, `CU30–CU32`). [PR #196](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/196) overwrote the Billing card inside `MultiRoleNavigationContainer` with Admissions, and [PR #206](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/206) initially broke CI (`AdmissionsWorkspacePanelTest`) by replacing constructor signatures without keeping older overloads.
- **What Happened & Diagnosis:** Feature branches diverged from `develop` before upstream merges and treated a shared container constructor as single-owner code.
- **After:** [PR #205](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/205) restored Billing and Admissions side-by-side; `MultiRoleNavigationContainer` and `MainWindowFrame` now preserve backward-compatible 1/2/3/4/5-argument constructors, verified by live multi-controller tests in `app/`.
- **Lesson Learned:** *Shared UI composition hubs must evolve additively (preserving overloaded constructors and card keys) and branches must rebase against `develop` immediately after concurrent UI merges.*

### 2.3 Cross-Identifier Clinical Lookup Bug Found During Live App Testing (`It4`)
- **Before:** During hands-on desktop testing of the packaged JAR, typing `CIP-DEMO-001` into `ClinicalHistoryPanel` loaded unread alerts (`CU05`) but returned **zero** clinical reports (`CU06`), while `Manage orders` started blank until `Refresh` was manually clicked.
- **What Happened & Diagnosis:** Examination orders (`CU10`) and reports (`CU14`) store internal patient key `PAT-0001`, whereas notifications (`CU05`) and self-service appointments (`CU01`) key by health card `CIP-DEMO-001`. Sending one input field to both endpoints left half the screen blank.
- **After:** Extended `NotificationHistoryService` with an optional `IPatientRepository` resolver matching either `PAT-*` IDs or `CIP-*` health card numbers across history, alerts, and PDF exports, and wired `RadiodiagnosticsDesktopApp` to pre-populate `OrderManagementView` and `ClinicalHistoryPanel` at launch.
- **Lesson Learned:** *Unit tests mocking isolated services miss cross-module key mismatches—end-to-end integration tests plus actually launching and clicking the built application catch real user-facing friction.*

---

## 3. Requirements, Modeling & Traceability Evolution

### 3.1 Physician–Patient Inheritance Boundaries (`#28` -> `D-018`)
- **Before:** Early use-case drafts duplicated all 9 patient workflows under `Physician`, placed external `RIS/PACS` actors onto the client diagram, and linked `CU01`/`CU06` to mismatched requirements.
- **What Happened & Diagnosis:** "Physician specializes Patient" was ambiguous—without constraints, it implied a physician could confirm or cancel *any* patient's appointment.
- **After:** Modeled `Physician ──▷ Patient` strictly for personal own-care consultation ([PR #21](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/21), [PR #51](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/51), `D-018`), kept external hospital systems on the server boundary (`D-008`), and enforced `Role.PHYSICIAN.includes(Role.PATIENT)` vs. `PATIENT`-only actions (`CU02–CU04`, `CU08`) in both `AppointmentService` and `EndToEndWorkflowTest`.
- **Lesson Learned:** *UML generalization is not syntax sugar—every inheritance arrow in Analysis must map directly to an explicit authorization rule and negative security test in Code.*

### 3.2 Visual Paradigm `.vpp` Opacity & Diagram Hygiene (`#68/#69` -> `#214`, `#210`, `#222`)
- **Before:** Issues `#68` and `#69` swapped `CU16` (*Execute Procedure*) and `CU17` (*Document Incident*), causing `CU17-communication.vpp` to store a duplicate `CU16` diagram without a `.png` export. Repository hygiene checks also uncovered `CU14_communication.vpp` (underscore), nested `Physician/Physician/`, generic SysAdmin names (`Screenshot_1.png`), and later visual inspection of `sysadmin-use-cases.png` & `CU32-communication.png` caught a copy-pasted `CU32` label and dangling `7:` line.
- **What Happened & Diagnosis:** Binary `.vpp` files cannot be inspected in GitHub's text diff UI, so diagram content errors slipped past text-only PR reviews.
- **After:** Clarified `#68/#69`, drew the authentic `CU17` clinical incident diagram ([PR #214](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/214)), standardized folder/file names ([PR #210](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/210), [PR #222](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/222)), and audited every exported PNG/SVG visually alongside `.vpp` sources.
- **Lesson Learned:** *Never merge a binary UML commit without visually opening the exported PNG/SVG and reading every label against the requirement specification.*

### 3.3 Consolidation Drift & Traceability Reconciliation (`D-020`, `D-028`, `D-029`)
- **Before:** Early planning (`D-020`) anticipated `v0.4.0` Construction III after `v0.3.0`, and Inception `RF27–RF32` numbering (`RF27` exam catalog, `RF29` roles) shifted during `It3` issue creation (`CU27` users, `CU28` modalities, `CU29` exam catalog). Meanwhile, Wiki RTM tables initially listed unverified placeholder class names.
- **What Happened & Diagnosis:** Delivering all 23 remaining use cases cleanly in `v0.3.0` (`Meeting-09`) outpaced earlier planning tables, creating drift between docs and code.
- **After:** Logged `D-028` (`v0.3.0 -> v1.0.0` direct Transition) and `D-029` (`RF27–RF32` <-> `CU27–CU32` cross-mapping) in `DECISIONS.md` ([PR #229](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/229)), added explicit **Plan-vs-Actual Reconciliation** in `Planification.md`, and audited every RTM symbol directly against compiled Java classes.
- **Lesson Learned:** *Living documentation means documenting plan deviations transparently in decision records (`DECISIONS.md`) instead of pretending the initial November schedule never evolved.*

---

## 4. Testing, Portability & Static Analysis Discoveries

### 4.1 Cross-Platform Headless vs. Desktop Swing Execution (`PR #209`, `PR #231`)
- **Before:** `ClientSwingViewTest` asserted `MainWindowFrame.createIfSupported(...) == null`, passing on headless Linux GitHub Actions runners while failing on local Windows desktops with displays; Windows `mvnw` builds also surfaced line-ending friction before `.gitattributes` (`PR #53`).
- **What Happened & Diagnosis:** Tests hardcoded assumptions about the execution environment instead of checking runtime display capabilities.
- **After:** [PR #209](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/209) and `RadiodiagnosticsDesktopApp.start(...)` branch cleanly on `GraphicsEnvironment.isHeadless()` and `--no-gui` flags, verified on both desktop Windows and headless CI.
- **Lesson Learned:** *Software that passes CI "only on Linux headless runners" is half-tested—test behavior must remain deterministic across both developer workstations and headless CI.*

### 4.2 What Static Analysis & Mutation Testing Caught Under 96% Line Coverage (`PR #230`)
- **Before:** At `v0.3.0`, line coverage stood at **96.19%** (`833` passing tests), yet running **SpotBugs (`4.10.5.0`)** and **Checkstyle (`10.21.4`)** revealed **35 bytecode defects**:
  - `MockPacsAdapter` constructed a fresh `new Random(...)` per slice call (`DMI_RANDOM_USED_ONLY_ONCE`).
  - `ReportPdfGenerator` and `ClientNotificationController` embedded `\n` inside `String.format(...)` (`VA_FORMAT_STRING_USES_NEWLINE`), risking platform-dependent line breaks inside byte-offset-sensitive PDF `xref` tables.
  - `AuthSessionDto`, `UserDto`, and `MedicalRecordDto` exposed internal lists (`EI_EXPOSE_REP`), and domain/service classes threw validation exceptions from non-`final` constructors (`CT_CONSTRUCTOR_THROW`).
- **What Happened & Diagnosis:** Functional unit tests verify happy/error logic paths; they rarely catch cross-platform format-string hazards, finalizer attacks, or shallow-copy leaks.
- **After:** Replaced `Random` with `SplittableRandom`, moved `\n` outside `String.format` via `.append('\n')`, enforced `List.copyOf(...)`, marked non-extensible classes `final`, enforced **`>= 80%` line / `>= 75%` branch** JaCoCo thresholds + failing `-Pquality` profile ([PR #230](https://github.com/hatimbenayad/2026-ISO2-A.05/pull/230)), and added `-Pmutation` (`PITest 1.30.2`, achieving `84%` mutation coverage / `94%` test strength on `common-contracts`).
- **Lesson Learned:** *High coverage is the floor, not the ceiling. Combining EP/BVA black-box suites, SpotBugs bytecode analysis, Checkstyle complexity bounds, and mutation testing produces genuinely dependable code.*

---

## 5. Governance, AI Accountability & Delivery 2 Cross-Testing

### 5.1 AI Guardrails in Practice (`D-014`, `D-015`, `D-024`)
- **Before:** Early AI-assisted drafts invented SQL/JPA schemas (violating `A08`), added physical `DELETE` methods on medical entities (violating healthcare auditability `D-015`), and risked AI `Co-Authored-By` metadata leaks in Git contributor graphs.
- **What Happened & Diagnosis:** Generative assistants default to generic web-app CRUD patterns unless explicitly constrained by domain decisions and human code review.
- **After:** Formalized `AGENTS.md`, Spec-Driven Development (`D-014` — humans author interfaces/tests first), non-destructive `CANCELLED`/`INACTIVE` state transitions (`D-015`), and empirical token accounting (`AI_TOKEN_LOG.md`, `~894,500` tokens across `43.75 h` HITL review, keeping human review within `~38%` of effort). All repository contributors remain 100% verified team members (`6` UCLM student accounts + `IsmaelCaballero` as collaborator).
- **Lesson Learned:** *AI accelerates boilerplate by >50%, but human engineers remain strictly accountable for architecture boundaries, security invariants, and final quality verification.*

### 5.2 Wiki & Documentation Audit Discipline (`#217`, `#219`, `#228`)
- **Before:** Wiki page `Self‐assessment-and-experience` used a Unicode hyphen (`U+2010`), causing ASCII links (`Self-assessment-and-experience`) in `Home.md` to open blank page-creation prompts; `Test-Reports.md` carried outdated teammate surnames and `TBD` metrics; `README.md` still referenced `File -> Clear session` after the menu moved to `Session -> Clear session`.
- **After:** Fixed `_Sidebar.md`, `Home.md` (adding prominent `Testing Part` & `Evaluator Quick Links`), `Test-Reports.md` (7 Maven Site screenshots, `360.0 h` RADIT Excel, AI token telemetry), `USER_MANUAL.md`, `TESTING_PLAN.md`, `MAINTENANCE_PLAN.md`, and verified all Wiki pages via automated HTTP & link-integrity checks.
- **Lesson Learned:** *Documentation suffers silent rot whenever code evolves—automated link checks and full-repo audits before release are essential.*

### 5.3 Independent Verification Payoff in Delivery 2 (`Testing-P1..P3`)
- **Before:** Rotating implementation (`develop`), test design (PDF), and JUnit testing (`hotfix`) across three separate pairs exposed issues that self-testing misses: `Testing-P1` initially labeled its PDF `2025`, `Testing-P2` needed both Pair 1 members' suites (`ScholarshipEvaluatorTest` + `StudentProfileTest`/`ScholarshipCLITest`) to exceed `80%` coverage, and `Testing-P3`'s black-box analysis uncovered **5 specification-vs-code oracle discrepancies** inside `IrrigationController.evaluate` (`temp < 5.0`, `moisture < 30` / `[30, 60)`, `imminentRain`, unused `rainForecastedWithin24Hours`).
- **After:** Standardized PDF deliverables (`ISO2-2026-GrupoA05-Testing-P1/P2/P3.pdf`), explicitly documented the `P3` oracle deltas (`Table 22`), and achieved **84 / 120 / 31** passing JUnit 5 tests with **100% / 100% / 96.88%** line coverage and `IsmaelCaballero` onboarded across all three repositories.
- **Lesson Learned:** *Having an independent engineer derive black-box tests purely from the specification is one of the fastest ways to uncover hidden edge-case assumptions.*

---

## 6. Key Commitments Carried Forward

1. **Design Contracts Before Boilerplate:** Keep interfaces, DTO immutability, `BigDecimal` precision, and `Clock` injection decoupled from UI and adapters.
2. **Automate Every Quality Invariant:** Enforce `ArchUnit`, `Checkstyle`, `SpotBugs`, `JaCoCo >= 80%/75%`, and unified `site:stage` from the first commit.
3. **Inspect Visual & End-to-End Artifacts Manually:** Always launch the built binary JAR and inspect rendered `.png`/`.svg` diagrams alongside text code before tagging a release.
