# Team and roles

## Team members

| Member | GitHub | Role | Main responsibilities |
|---|---|---|---|
| Hatim Ben Ayad | [@hatimbenayad](https://github.com/hatimbenayad) | Coordinator | Coordinate meetings, follow up on tasks and deadlines, manage releases/Wiki, and ensure project documentation remains aligned with team agreements. |
| Felipe Dionisio Becerra Sangeorzan | [@Felipe-Dionisio](https://github.com/Felipe-Dionisio) | Secretary | Record meeting minutes, document decisions and commitments, lead `server` architecture & audit/integration services, and link minutes to issues. |
| Berke Taha Özdemir | [@berquepica](https://github.com/berquepica) | Git expert | Support Git Flow, branch management, pull requests, release planning, client UI architecture, and repository configuration. |
| Beyza Nur Balota | [@beyzabalota1](https://github.com/beyzabalota1) | Git expert | Support Git Flow, branch management, constraints/availability tracking, patient/order workflows, and repository configuration. |
| Mina Özdoğan | [@minaOZ](https://github.com/minaOZ) | Maven expert | Support Maven configuration, module organization, mock adapters, SysAdmin catalog workflows, and build troubleshooting. |
| Ayça Görgülü | [@aycagorgulu0](https://github.com/aycagorgulu0) | Maven expert | Support Maven configuration, dependency management, diagnostic reporting/billing workflows, black-box EP/BVA design, and build troubleshooting. |

## Shared responsibilities

All team members participate in:
- Requirements analysis and use-case identification.
- Project planning and effort estimation.
- Analysis and design.
- Implementation and testing.
- Peer review of deliverables and pull requests.
- Maintaining documentation related to their assigned tasks.

Roles identify each member’s main area of responsibility; they do not
restrict participation in other areas.

Maven experts may also support Git-related tasks when needed,
coordinating with the Git expert. All members are responsible for
using Git and Maven in their own work.

The coordinator organizes and follows up on the work, while the
secretary records meeting outcomes. Neither role replaces each
member’s responsibility for completing their assigned tasks.

## Task allocation and tracking

Specific tasks, owners, and deadlines are agreed during team meetings
and recorded in the meeting minutes.

Tasks are tracked through GitHub Issues and the project board.
Role assignments do not replace individual task assignments.

## Delivery 2 pair rotation (Independent Testing)

Under Decision `D-022`, pairs rotate across the three Delivery 2 cross-testing repositories so no developer tests their own implementation:

| Problem | Repository | Step 1 (`develop` Code) | Step 2 (Theory PDF) | Step 3 (`hotfix` JUnit & JaCoCo) |
|---|---|---|---|---|
| **P1 — Parking Fee (`ET.02.02`)** | [ISO2-2026-GrupoA05-Testing-P1](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P1) | Pair 1 (`@hatimbenayad` & `@Felipe-Dionisio`) | Pair 2 (`@minaOZ` & `@aycagorgulu0`) | Pair 3 (`@berquepica` & `@beyzabalota1`) |
| **P2 — Scholarships (`ET.02.03`)** | [ISO2-2026-GrupoA05-Testing-P2](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P2) | Pair 2 (`@minaOZ` & `@aycagorgulu0`) | Pair 3 (`@berquepica` & `@beyzabalota1`) | Pair 1 (`@hatimbenayad` & `@Felipe-Dionisio`) |
| **P3 — Greenhouse (`ET.02.04`)** | [ISO2-2026-GrupoA05-Testing-P3](https://github.com/hatimbenayad/ISO2-2026-GrupoA05-Testing-P3) | Pair 3 (`@berquepica` & `@beyzabalota1`) | Pair 1 (`@hatimbenayad` & `@Felipe-Dionisio`) | Pair 2 (`@minaOZ` & `@aycagorgulu0`) |
