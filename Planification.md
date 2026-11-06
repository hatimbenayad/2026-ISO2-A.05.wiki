# Project Planning

Status: Template — not yet completed  
Last updated: [Date]

## 1. Planning approach

[Explain the planning method and estimation approach chosen by the team.]

## 2. Constraints and assumptions

| ID | Type | Constraint / assumption | Source / justification | Planning impact | Status |
|---|---|---|---|---|---|
| C01 | Constraint | Core development must be done in Java, using Eclipse and Visual Paradigm as primary development environments. | Spec p.4 | The development environment is fixed; all members need access to these tools (academic Visual Paradigm license available on the Virtual Campus, p.4 footnote 2). | Confirmed |
| C02 | Constraint | Each component must be treated as an individual Maven submodule within a root multi-module architecture. | Spec p.7 | Planning must identify the system's components, each implemented as a Maven submodule. | Confirmed |
| C03 | Constraint | A Git Flow branching model must be enforced. Direct commits to the main branch are prohibited and all mainline integrations go through peer-reviewed Pull Requests. | Spec p.9 | Every change reaching main needs a peer-reviewed Pull Request. The schedule must account for latency waiting for human review and merge approvals (p.5). | Confirmed |
| C04 | Constraint | Component versioning must follow Semantic Versioning 2.0.0 and be mirrored across Git Flow release and feature branches. | Spec p.9; target releases following SemVer must be formalized during planning (p.7) | Planning must define explicit target releases for each component using SemVer. | Confirmed |
| C05 | Constraint | Client-server architecture supporting desktop clients (Windows, Linux, macOS) and mobile clients (Android, iOS, iPadOS), with web-based accessibility featuring DICOM-compliant medical image viewers. | Spec p.1 | The architecture must support these client types and web access. | Confirmed |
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
| A01 | Assumption | One Functional Requirement maps to one Use Case (1:1). | Spec p.5 (assignment-provided, advised) | The number of use cases equals the number of functional requirements. | To confirm |
| A02 | Assumption | One Use Case is realized within one and only one development iteration (1:1). | Spec p.5 (assignment-provided, advised). The Spec warns that this reduces the UP to a pseudo-waterfall sequence and encourages partitioning the system into cohesive, loosely coupled modules (p.8). | The number of use-case iterations equals the number of use cases. | To confirm |
| A03 | Assumption | The lifecycle comprises Iteration 0 during Inception, several intermediate iterations dedicated to specific use cases, and a final Iteration N during Transition (system integration, integration testing, deployment packaging, user manual authoring). | Spec p.5 (assignment-provided, advised) | The schedule has three parts: Iteration 0, the use-case iterations, and Iteration N. | To confirm |
| A04 | Assumption | Fixed human labor cost of EUR 1,000 for Iteration 0 and EUR 2,000 for Iteration N. These figures cover human labor only; tooling and model licensing fees must be accounted for additionally. | Spec p.5 (assignment-provided, advised) | These amounts are part of the total project cost; tooling and licensing costs are added on top. | To confirm |
| A05 | Assumption | One working week is 40 billable hours for a human consultant. AI agents are not limited by working time, but the schedule must account for latency while agents await human review, verification and merge approvals. | Spec p.5 (assignment-provided, advised) | Human task durations are estimated in 40-hour weeks, and human review capacity bounds the schedule. | To confirm |
| A06 | Assumption | Team size is 6 members. Weekly hours available per member: ... | Team-dependent. Team size stated by the team. Availability is not specified in the Spec. | Determines how many hours per week the team can dedicate to the schedule. | To confirm |
| A07 | Assumption | AI tool and model used by the team, and their licensing cost: ... | Team-dependent. Spec p.4 leaves the choice of toolchain to the team; Spec p.5 requires tooling and model licensing fees to be accounted for. | Affects tooling and licensing costs and the effect of AI agents on project cost and schedule. | To confirm |
| A08 | Assumption | Technologies not fixed by the Spec (e.g. database, web framework): ... | Team-dependent. The Spec fixes only Java, Eclipse and Visual Paradigm (p.4). | Technology choices must be recorded as decisions (C13) and align with the architectural baseline. | To confirm |
| A09 | Assumption | Cost of the intermediate (use-case) iterations: method ... | Team-dependent. The Spec fixes only the costs of Iteration 0 and Iteration N (p.5). | Needed to compute the total project cost. | To confirm |
## 3. Team availability

| Member | Available hours per week | Availability limitations |
|---|---|---|

## 4. Use-case priorities and dependencies

| Use-case ID | Name | Priority | Dependencies | Justification |
|---|---|---|---|---|

## 5. Phases and iterations

| Iteration | UP phase | Assigned use case(s) | Component(s) | Expected outcome | Justification |
|---|---|---|---|---|---|

## 6. Effort estimation assumptions

- Estimation method: [To complete]
- Human hourly rate and justification: [To complete]
- Working-time assumptions: [To complete]
- AI tools/models considered: [To complete]
- Human review and verification assumptions: [To complete]
- Uncertainty and contingency: [To complete]

## 7. Detailed use-case effort estimates

R = Requirements · A = Analysis · D = Design  
I = Implementation · T = Testing

All effort values are measured in person-hours.

### Without AI assistance

| Use-case ID | R | A | D | I | T | Total hours | Justification |
|---|---|---|---|---|---|---|---|

### With AI assistance

| Use-case ID | R | A | D | I | T | Total human hours | Justification |
|---|---|---|---|---|---|---|---|

## 8. Overall iteration estimates

| Iteration | Phase | Component(s) | Hours with AI | Hours without AI | Planned duration | Estimated cost |
|---|---|---|---|---|---|---|

### Explanation of estimates

[Explain how the estimates were obtained and reviewed.]

[Explain how effort is converted into duration, considering dependencies,
parallel work, availability, and review time.]

## 9. AI usage and costs

| Tool / model | Intended use | Pricing / licence basis | Estimated usage | Estimated cost |
|---|---|---|---|---|

### Comparison

[Explain the expected effect of AI on effort, costs, review workload,
and completion dates.]

## 10. Project budget

| Cost item | Without AI | With AI | Basis / justification |
|---|---|---|---|

Total estimated cost without AI: [To calculate]  
Total estimated cost with AI: [To calculate]

## 11. Schedule and release calendar

| Iteration / milestone | Deliverable / component | Target version | Start date | Finish date | Responsible members | Related issues |
|---|---|---|---|---|---|---|

Planned project completion date: [To agree]

## 12. Risks and contingency

| Risk | Planning impact | Mitigation / contingency | Responsible member |
|---|---|---|---|

## 13. Progress and changes

| Date | Planned result | Actual result / deviation | Reason | Corrective action | Related record |
|---|---|---|---|---|---|

## 14. Supporting documents

- Requirements and use cases: [Link]
- Estimation spreadsheet: [Link]
- Meeting minutes: [Links]
- Planning decisions: [Links]
- GitHub milestones: [Links]