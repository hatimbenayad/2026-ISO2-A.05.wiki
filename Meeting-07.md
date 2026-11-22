<html><body>
<!--StartFragment--><html><head></head><body><h1>Meeting 7 — Second delivery kickoff and state of Iteration 2</h1>
<h2>1. Meeting details</h2>
<ul>
<li>Date: 20/11/2026</li>
<li>Time: 9:00 pm - 9:30 pm</li>
<li>Platform: Microsoft Teams</li>
<li>Attendees: AYÇA GÖRGÜLÜ, BERKE TAHA ÖZDEMIR, MINA ÖZDOGAN, HATIM BEN AYAD, FELIPE DIONISIO BECERRA SANGEORZAN, BEYZANUR BALOTA.</li>
<li>Minutes prepared by: HATIM BEN AYAD</li>
</ul>
<h2>2. Meeting objective</h2>
<p>Organize the second delivery (Theoretical Exercise 2 and the testing practicum) and check what is left to finish Iteration 2.</p>
<h2>3. Topics discussed</h2>
<ul>
<li>The second delivery: three problems, three pairs and three repositories, due on 15/12/2026.</li>
<li>The rotation between pairs, so nobody tests their own code.</li>
<li>The state of Iteration 2: what is merged and what is left to implement.</li>
<li>The test reports of Lab S.04.02.</li>
</ul>
<h2>4. Questions raised</h2>
<h3>Q1. How do we organize the second delivery?</h3>
<p>Hatim presented the three problems of the second delivery
and the pairs that were communicated to the teacher.</p>
<ul>
<li>Status: Resolved.</li>
<li>Answer / conclusion: We work in three pairs: Hatim and Felipe, Mina and Ayça, and Balota and Berke. Each problem has its own repository: P1 Parking Fee Calculator, P2 University Scholarships and P3 Smart Greenhouse Irrigation. The delivery is due on Tuesday 15/12/2026 and the tests must reach at least 80% coverage.</li>
<li>Related issues: https://hatimbenayad.github.io/Eraiso/second-delivery-kickoff.html</li>
</ul>
<h3>Q2. How do we make sure that nobody tests their own code?</h3>
<p>The subject asks that the developers who write the code
do not test it.</p>
<ul>
<li>Status: Resolved.</li>
<li>Answer / conclusion: The pairs rotate. For each problem, one pair writes the code on develop, another pair designs the test cases in the theory PDF, and the third pair writes the JUnit tests on the hotfix branch. Hatim and Felipe code P1, design the tests of P3 and write the JUnit tests of P2.</li>
<li>Related issues: https://hatimbenayad.github.io/Eraiso/second-delivery-kickoff.html</li>
</ul>
<h3>Q3. What is left to finish Iteration 2?</h3>
<p>We checked the work merged since Meeting 6
and the implementation tasks that are still open.</p>
<ul>
<li>Status: Resolved.</li>
<li>Answer / conclusion: The coverage gate, the server design class diagram and the order test suite are merged, and the communication diagrams and the test report configuration are in review. What is left is the order service, the Swing client, the diagnostic report service, the mock PACS and EHR adapters, the PACS and report tests, the client design diagram, and the final check before tagging v0.2.0.</li>
<li>Related issues: https://github.com/hatimbenayad/2026-ISO2-A.05/pull/80, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/82, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/83, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/84, https://github.com/hatimbenayad/2026-ISO2-A.05/issues/85</li>
</ul>
<h2>5. Decisions made</h2>
<ul>
<li>The second delivery is done in three pairs that rotate between coding, test design and JUnit testing, so no pair tests its own code.</li>
<li>Each problem has its own repository: the code goes on develop and the JUnit tests on hotfix, with at least 80% coverage.</li>
<li>The deadlines of the second delivery are 28/11/2026 for the code, 05/12/2026 for the theory PDF and 12/12/2026 for the JUnit tests.</li>
<li>Iteration 2 is tagged as v0.2.0 when the open implementation tasks are merged and mvn clean verify passes the coverage gate.</li>
</ul>
<h2>6. Agreed tasks</h2>

Task | Responsible member | Deadline | GitHub Issue
-- | -- | -- | --
Order service and in-memory order repository (CU10, CU11, CU12, CU16) | Balota | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/82
Swing client for the Physician | Berke | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/83
Diagnostic report service and in-memory report repository (CU14) | Ayça | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/84
Mock PACS and EHR adapters | Mina | Before v0.2.0 | https://github.com/hatimbenayad/2026-ISO2-A.05/issues/85


<h2>7. Pending matters</h2>
<ul>
<li>The communication diagrams already uploaded have to be reviewed and merged (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/95 to https://github.com/hatimbenayad/2026-ISO2-A.05/pull/100).</li>
<li>The test report configuration of Lab S.04.02 has to be reviewed and merged (https://github.com/hatimbenayad/2026-ISO2-A.05/pull/94).</li>
<li>The client design class diagram is still in progress (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/71).</li>
<li>The PACS and report test suite is still open (https://github.com/hatimbenayad/2026-ISO2-A.05/issues/75).</li>
</ul>
<h2>8. Next meeting</h2>
<ul>
<li>Date and time: Not yet agreed</li>
<li>Agenda: Not yet agreed</li>
</ul></body></html><!--EndFragment-->
</body>
</html>