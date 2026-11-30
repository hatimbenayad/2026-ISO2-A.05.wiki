# Meeting 8 — Iteration 2 closure, Release v0.2.0 and Architectural Decisions update

## 1. Meeting details
- Date: 23/11/2026
- Time: 9:00 pm - 9:45 pm
- Platform: Microsoft Teams
- Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.
- Minutes prepared by: HATIM BEN AYAD

## 2. Meeting objective
Verify and close Iteration 2 (Construction I), execute the Quality Verification Gate, publish Release v0.2.0, and formalize Decisions D-016 through D-020 in the project documentation.

## 3. Topics discussed
- Verification of Iteration 2 implementation tasks: order lifecycle, diagnostic reporting service, Swing views, and PACS/EHR mock adapters.
- Multi-module JaCoCo coverage verification passing the mandatory gate of at least 75% line and 70% branch coverage.
- Release engineering: merging `develop` into `main`, tagging `v0.2.0`, creating the GitHub Release, and bumping `develop` to `0.3.0-SNAPSHOT`.
- Review and formalization of architectural decisions:
  - **D-016**: Release calendar aligned with the academic deadlines and the Santa Tecla break.
  - **D-017**: Standardizing multi-module separation and contracts baseline in `common-contracts`.
  - **D-018**: Formalizing `Physician ──▷ Patient` generalization scope and patient data isolation.
  - **D-019**: Mandatory use of the Maven Wrapper (`mvnw` / `mvnw.cmd`) across all developer environments.
  - **D-020**: Semantic Versioning progression, release tagging workflows, and permanent branch retention.

## 4. Questions raised

### Q1. How do we execute the release v0.2.0 without destabilizing develop?
We reviewed the Git Flow procedure to publish release v0.2.0 while keeping the development branch clean.

- Status: Resolved.
- Answer / conclusion: We followed the standard Git Flow release protocol: verified that `develop` passed all tests and JaCoCo coverage gates, created branch `release/0.2.0`, merged it into `main` with a pull request, created the annotated tag `v0.2.0` on `main`, published the GitHub Release with comprehensive release notes, and back-merged `main` into `develop`, bumping the POM version to `0.3.0-SNAPSHOT`.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.2.0, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/118

### Q2. Why do we need to formalize Decisions D-016 through D-020?
The team discussed whether architectural and process agreements made during Iteration 2 needed explicit documentation in `DECISIONS.md`.

- Status: Resolved.
- Answer / conclusion: Professor Ismael Caballero requires written justifications for every operational assumption and architectural pattern in three places: the theoretical project report, the GitHub Wiki, and `DECISIONS.md`. Formalizing D-016 (release calendar), D-017 (common-contracts isolation), D-018 (patient privacy scope), D-019 (Maven wrapper mandate), and D-020 (SemVer progression) ensures 100% compliance during academic evaluation.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md

### Q3. How does Decision D-018 affect patient privacy and access control?
We clarified the boundaries of the `Physician ──▷ Patient` UML generalization in clinical practice.

- Status: Resolved.
- Answer / conclusion: Under D-018, the inherited patient features (CU01–CU09) apply strictly to a user's own personal care as a patient. A physician accessing their own patient portal only sees their own appointments and history, never those of other patients. Professional access to assigned patients' imaging orders and diagnostic reports is strictly separated under CU10–CU18.
- Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md

## 5. Decisions made
- Iteration 2 is officially closed and tagged as release `v0.2.0` on `main`.
- The project moves to version `0.3.0-SNAPSHOT` on `develop`.
- Decisions D-016, D-017, D-018, D-019, and D-020 are approved, merged into `DECISIONS.md`, and mirrored on the Wiki Decisions page.
- All team members must execute builds using `.\mvnw.cmd` (Windows) or `./mvnw` (Linux/macOS) with `-Djava.awt.headless=true`.

## 6. Agreed tasks

| Task | Responsible member | Deadline | GitHub Issue |
|------|--------------------|----------|--------------|
| Tag release v0.2.0 and bump develop to 0.3.0-SNAPSHOT | Hatim | 23/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/releases/tag/v0.2.0 |
| Sync DECISIONS.md with D-016 through D-020 | Felipe | 25/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/blob/develop/DECISIONS.md |
| Update project wiki pages with release v0.2.0 milestones | Balota & Berke | 25/11/2026 | — |
| Verify local clones with up-to-date develop branch | All members | 25/11/2026 | — |

## 7. Pending matters
- Preparation of the Iteration 3 backlog and work breakdown structure.
- Discussion on how to handle the remaining 23 functional use cases.

## 8. Next meeting
- Date and time: Thursday 26/11/2026 at 9:00 pm
- Agenda: Iteration 3 planning, 3-Stage RADIT discipline breakdown, and issue backlog creation.