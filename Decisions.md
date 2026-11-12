# Decisions

## Purpose

This page provides an index of the project's decision records.

The detailed records are maintained in
[DECISIONS.md](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md)
in the root of the repository.

## Decision index

| ID | Decision title | Date | Status | Brief summary | Detailed record | Meeting minutes |
|---|---|---|---|---|---|---|
| **D-001** | Division of RF review and UC diagrams by actor | 19/10/2026 | Confirmed | Mina (Patient), Ayça (Physician), Hatim (Admin), and Felipe (SysAdmin) work in parallel on their assigned actor scope. | [DECISIONS.md · D-001](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-001--division-of-functional-requirements-and-use-case-diagrams-by-actor-mina-ay%C3%A7a-hatim-felipe) | [Meeting 01](Minutes-of-meetings) |
| **D-002** | Assembly of general client diagram from individual actor models | 19/10/2026 | Confirmed | Each actor `.vpp` diagram is built in parallel and consolidated centrally by the Coordinator (avoiding binary `.vpp` Git conflicts). | [DECISIONS.md · D-002](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-002--assembly-of-general-client-diagram-from-individual-actor-diagrams) | [Meeting 01](Minutes-of-meetings) · [Meeting 2](Minutes-of-meetings) |
| **D-003** | Development IDE: Visual Studio / VS Code as primary IDE | 19/10/2026 | Confirmed | Standardized on Visual Studio / VS Code with Java Extension Pack for cross-platform Java/Maven/Copilot workflow (Eclipse as spec reference). | [DECISIONS.md · D-003](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-003--development-ide-visual-studio--visual-studio-code-as-primary-ide) | [Meeting 01](Minutes-of-meetings) |
| **D-004** | AI Agent: GitHub Copilot as official AI coding assistant | 19/10/2026 | Confirmed | Adopted GitHub Copilot under Student Developer Pack; AI assists boilerplate/tests while humans retain code ownership. | [DECISIONS.md · D-004](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-004--ai-agent-github-copilot-as-official-ai-coding-assistant) | [Meeting 01](Minutes-of-meetings) |
| **D-005** | Visual Paradigm as the official UML modeling tool | 23/10/2026 | Confirmed | Standardized on Visual Paradigm (`.vpp` editable sources + exported `.png` images in `docs/diagrams/`). | [DECISIONS.md · D-005](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-005--visual-paradigm-as-the-official-uml-modeling-tool) | [Meeting 2](Minutes-of-meetings) |
| **D-006** | Separate client and server use-case diagrams | 23/10/2026 | Confirmed | Split client UI interactions (`CU01–CU32`) from backend orchestrations (`SCU01–SCU13`) to prevent clutter and enforce tier separation. | [DECISIONS.md · D-006](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-006--separate-client-and-server-use-case-diagrams) | [Meeting 2](Minutes-of-meetings) |
| **D-007** | Actor inheritance: Physician specializes Patient | 23/10/2026 | Updated by D-018 | Models `Physician ──▷ Patient` generalization in the client diagram; detailed scope and clinical exclusions specified in D-018. | [DECISIONS.md · D-007](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-007--actor-inheritance-physician-specializes-patient) | [Meeting 2](Minutes-of-meetings) |
| **D-008** | Server system boundary and external system actors (`E01–E04`) | 23/10/2026 | Confirmed | External hospital systems (SSO, EHR, Admissions, RIS/PACS) and Timer modeled outside the server boundary. | [DECISIONS.md · D-008](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-008--server-system-boundary-and-external-system-actors-e01e04) | [Meeting 2](Minutes-of-meetings) |
| **D-009** | Peer-review matrix and Git Flow pull request approvals | 23/10/2026 | Confirmed | Cross-review pairs (Mina ↔ Felipe, Hatim ↔ Ayça, Berke ↔ Balota); `main` and `develop` protected; minimum 1 approval + green CI required. | [DECISIONS.md · D-009](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-009--peer-review-matrix-and-git-flow-pull-request-approvals) | [Meeting 2](Minutes-of-meetings) |
| **D-010** | Planning governance: Balota and Berke shared ownership | 23/10/2026 | Confirmed | Balota leads constraints, availability (§2, §3), and risks (§12); Berke leads SCM, RADIT effort, and release calendar (§6–§8, §11). | [DECISIONS.md · D-010](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-010--planning-governance-balota-leads-constraints-and-availability-berke-leads-scm-and-release-calendar) | [Meeting 2](Minutes-of-meetings) |
| **D-011** | Multi-module Maven architecture initial proposal | 27/10/2026 | Updated by D-017 | Initial 4-module Maven aggregator design (`common-contracts`, `servidor`, `cliente-web`, `cliente-movil`), streamlined in D-017. | [DECISIONS.md · D-011](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-011--multi-module-maven-architecture-root-aggregator-with-4-decoupled-submodules) | [Meeting 2](Minutes-of-meetings) |
| **D-012** | Simulation of external healthcare platforms (`E01–E04`) | 27/10/2026 | Confirmed | External hospital protocols (SSO, HL7/FHIR, DICOM) isolated behind Java interfaces and deterministic mock adapters. | [DECISIONS.md · D-012](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-012--simulation-of-external-healthcare-platforms-sso-ehr-admissions-pacs) | [Meeting 2](Minutes-of-meetings) |
| **D-013** | Direct editing for GitHub Wiki vs. Git Flow for repository code | 06/11/2026 | Confirmed | Wiki documentation updated directly; all code, POM, diagram, and CI changes require `feature/...` branches and PR approvals. | [DECISIONS.md · D-013](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-013--direct-self-service-editing-for-github-wiki-vs-git-flow-for-repository-code) | [Meeting 2](Minutes-of-meetings) |
| **D-014** | AI agent governance: Spec-Driven Development & HITL | 06/11/2026 | Confirmed | Humans design interfaces and tests; AI implements contracts; ~35–45% human review latency budgeted; AI never merges/commits unreviewed. | [DECISIONS.md · D-014](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-014--ai-agent-governance-spec-driven-development-and-human-in-the-loop-accountability) | [Meeting 01](Minutes-of-meetings) · [Meeting 2](Minutes-of-meetings) |
| **D-015** | Non-destructive clinical record lifecycle (`CANCELLED` / `INACTIVE`) | 06/11/2026 | Confirmed | Zero hard `DELETE` operations on clinical records; entities deactivate/cancel with timestamps to satisfy healthcare audit & GDPR/LOPD rules. | [DECISIONS.md · D-015](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-015--clinical-records-deactivation-and-cancellation-instead-of-destructive-deletion) | [Meeting 2](Minutes-of-meetings) |
| **D-016** | Release calendar alignment with academic dates & Santa Tecla break | 06/11/2026 | Updated by D-020 | Locks Theory 1 (13/11), 0h Santa Tecla academic break (23–27/11), and Final Lab evaluation (15/12) into release milestones. | [DECISIONS.md · D-016](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-016--release-calendar-alignment-with-academic-deadlines-and-santa-tecla-holiday) | [Meeting 2](Minutes-of-meetings) |
| **D-017** | Maven architecture reconciliation (`common-contracts`, `server`, `client`) | 09/11/2026 | Confirmed | Reconciles `es.uclm.esi.iso2:radiodiagnostics` (`server`, `client` from PR #49) with shared `common-contracts` module (PR #52), keeping English naming. | [DECISIONS.md · D-017](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-017--multi-module-maven-architecture-reconciliation-common-contracts-server-client) | [Meeting 3](Minutes-of-meetings) · [Meeting 4](Minutes-of-meetings) |
| **D-018** | Scope and clinical exclusions of Physician–Patient generalization | 10/11/2026 | Confirmed | Retains `Physician ──▷ Patient` for physician's own care (`CU01–CU09`), excludes patient-only clinical flows (`CU02–CU04`, `CU07`, `CU08`), corrects `RF01`/`RF06`, rejects `CU18 «extend» CU12`. | [DECISIONS.md · D-018](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-018--scope-and-clinical-exclusions-of-physicianpatient-actor-generalization) | [Meeting 3](Minutes-of-meetings) |
| **D-019** | Multi-platform build standardization via Maven Wrapper and CI | 10/11/2026 | Confirmed | Enforces Java 21, JUnit 6.1.3, Maven Wrapper 3.3.4 (Maven 3.9.16), `.gitattributes` line endings, and GitHub Actions `mvn -B verify`. | [DECISIONS.md · D-019](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-019--multi-platform-build-standardization-via-maven-wrapper-and-ci) | [Meeting 3](Minutes-of-meetings) |
| **D-020** | SemVer 2.0.0 release cadence & Git Flow branch preservation | 10/11/2026 | Confirmed | Defines monotonic `v0.0.1 -> v0.1.0 -> v0.2.0 -> v0.3.0 -> v0.4.0 -> v1.0.0` product tags, submodule SemVer evolution, and branch retention after merging (Kickoff Slide 9). | [DECISIONS.md · D-020](https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md#d-020--semantic-versioning-200-release-progression-and-git-flow-branch-preservation) | [Meeting 4](Minutes-of-meetings) |

## Recording a decision

For each decision, document:
- A unique decision ID.
- The date and relevant meeting record.
- The context or problem being addressed.
- The alternatives considered.
- The chosen approach and its justification.
- The consequences and affected artifacts.
- Related requirements, issues, or pull requests where applicable.

## Changes to previous decisions

| Previous decision | Replacement / update | Date | Reason |
|---|---|---|---|
| **D-007** · Actor inheritance: Physician specializes Patient | Updated by **D-018** | 10/11/2026 | Clarified own-care scope vs. clinical exclusions (`CU02–CU04`, `CU07`, `CU08`), fixed `RF02`/`RF03` typo to `RF01`/`RF06`, and documented rejection of unmapped `CU18 «extend» CU12` from Issue #36. |
| **D-011** · Root aggregator with 4 submodules (`servidor`, `cliente-web`, `cliente-movil`) | Updated by **D-017** | 09/11/2026 | Aligned module naming with actual `pom.xml` baseline (`es.uclm.esi.iso2:radiodiagnostics`: `common-contracts`, `server`, `client`) avoiding empty redundant client splits and enforcing English package names. |
| **D-016** · Release calendar Construction version range (`v0.2.0–v0.8.0`) | Updated by **D-020** | 10/11/2026 | Refined Construction product tags to monotonic `v0.2.0`, `v0.3.0`, `v0.4.0` leading cleanly into `v1.0.0`, paired with Kickoff Slide 9 branch-preservation policy. |

