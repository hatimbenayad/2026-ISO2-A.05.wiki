<html><body>
<!--StartFragment--><html><head></head><body><h1>Meeting 6 — Iteration 2 kickoff and work distribution</h1>
<h2>1. Meeting details</h2>
<ul>
<li>Date: 15/11/2026</li>
<li>Time: 9:00 pm - 9:30 pm</li>
<li>Platform: Microsoft Teams</li>
<li>Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.</li>
<li>Minutes prepared by: HATIM BEN AYAD</li>
</ul>
<h2>2. Meeting objective</h2>
<p>Close the work of Iteration 1 and split the analysis, design and testing tasks of Iteration 2 (CU10–CU18).</p>
<h2>3. Topics discussed</h2>
<ul>
<li>Closing Iteration 1: the tasks of Meetings 4 and 5, Theoretical Assignment 1, the architectural baseline and the coverage gate.</li>
<li>Aligning the titles of the Iteration 2 use cases with the Requirements and use cases page.</li>
<li>Splitting the communication diagrams of CU10–CU18.</li>
<li>Assigning the client and server design class diagrams and the black-box test suites.</li>
</ul>
<h2>4. Questions raised</h2>
<h3>Q1. What is left to close Iteration 1?</h3>
<p>We checked the pull requests that were still open from the Elaboration tasks,
and what was needed before starting Iteration 2.</p>
<ul>
<li>Status: Resolved.</li>
<li>Answer / conclusion: Theoretical Assignment 1 was delivered with release v0.1.0, and the general client diagram, the Physician → Patient generalization and the Maven Wrapper are already in develop. The architectural baseline is merged into develop tonight, the project moves to version 0.2.0-SNAPSHOT, and JaCoCo is added to the build with at least 75% line and 70% branch coverage.</li>
<li>Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/pull/51, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/53, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/54, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/56, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/58, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/60</li>
</ul>
<h3>Q2. Which names do we use for the use cases of Iteration 2?</h3>
<p>Some issues used titles that did not match
the Requirements and use cases page.</p>
<ul>
<li>Status: Resolved.</li>
<li>Answer / conclusion: We use the titles of the Requirements and use cases page, for example CU11 periodic follow-up through the Timer, CU12 manage and cancel orders, CU14 manage diagnostic report and CU15 view medical images.</li>
<li>Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/63, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/64, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/65</li>
</ul>
<h3>Q3. How do we split the work of Iteration 2?</h3>
<p>We discussed how to share the analysis of the nine use cases of the Physician,
the design diagrams and the tests between the six members.</p>
<ul>
<li>Status: Resolved.</li>
<li>Answer / conclusion: The communication diagrams are split three by three: Mina (CU10–CU12), Balota (CU13–CU15) and Ayça (CU16–CU18). Hatim and Felipe make the client and server design class diagrams, and Hatim and Berke prepare the black-box test suites.</li>
<li>Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/72, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/74, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/75</li>
</ul>
<h2>5. Decisions made</h2>
<ul>
<li>Iteration 1 is closed with release v0.1.0, the architectural baseline merged and the project moved to version 0.2.0-SNAPSHOT (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/52, https://github.com/hatimbenayad/2026-ISO2-A.05/pull/58).</li>
<li>Every build has to pass the JaCoCo coverage gate of 75% of lines and 70% of branches (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/60).</li>
<li>The use cases of Iteration 2 keep the titles of the Requirements and use cases page.</li>
<li>The communication diagrams of CU10–CU18 are split three by three between Mina, Balota and Ayça.</li>
</ul>
<h2>6. Agreed tasks</h2>

Task | Responsible member | Deadline | GitHub Issue
-- | -- | -- | --
Communication diagrams of CU10, CU11 and CU12 | Mina | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/63, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/64, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/65
Communication diagrams of CU13, CU14 and CU15 | Balota | Friday 20/11/2026 | —
Communication diagrams of CU16, CU17 and CU18 | Ayça | Friday 20/11/2026 | —
Client component design class diagram | Hatim | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71
Server component design class diagram | Felipe | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/72
Black-box test suite for the examination order lifecycle | Hatim | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/74
Black-box test suite for PACS images and diagnostic reports | Berke | Friday 20/11/2026 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/75


<h2>7. Pending matters</h2>
<ul>
<li>The JaCoCo pull request has to be reviewed and merged (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/76).</li>
</ul>
<h2>8. Next meeting</h2>
<ul>
<li>Date and time: Friday 20/11/2026</li>
<li>Agenda: State of Iteration 2 and start of the second delivery</li>
</ul></body></html><!--EndFragment-->
</body>
</html>