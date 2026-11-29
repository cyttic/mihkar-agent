# Work Status

The current state of the agent and of our research. Updated after every change (each change also gets a row in
`update_log.md`). Upload to the project Context together with the update log.

Last update: 2026-11-29.

## The agent, component by component (the five components, session 3)

| Component | Where it lives in Claude | Current version | Status |
|---|---|---|---|
| Constitution (floor 1) | Project Instructions | v3 (2026-11-28) | Rules 2, 17, 33 sharpened; rules 58–61 added (scope, short answers, new study or replication, missing reasons). Must be pasted again into Instructions. 29 one-rule tests written, none run yet |
| Floor 2, question-checker | Skill in every member's account | v1.2 (2026-11-14) | Tested on our questions. Description shortened: upload the new zip again |
| Floor 3, strategy-advisor + decision table | Skill in every member's account | v1.1 + decision table v1 | Tested on our questions. Description shortened: upload the new zip again. The three-papers part of test 12 is not done |
| Floor 4, review-manager + protocol | Skill in every member's account | v1.1 + protocol v2 (one review question; E6 and three scope rules proposed after test 8; waits for group approval; upload the zip only after approval) | Test 1 done (two passes on v1.1). Tests 2, 6 and 7 passed once on v1.1: one more run each. Tests 3–5 not run. Test 8 (our RV3 search) passed on 2026-11-28: 18 studies screened; its manual part is not done. Tests 5 and 8 to rerun after approval. Needs web search on |
| Knowledge files | Project Context | — | Syllabus; requirements of floors 2–4; research idea document; this file; update log |
| Acceptance tests | Our repository only (never in Context) | — | Floor 1: 29 tests, one rule each, with a coverage table of all 61 rules. Floor 2, 3 tests written; floor 4 tests 1–8 written, test 9 waits for the lecturer's list |
| Log | Test log and full runs: repository. Update log and work status: repository and Context | — | Up to date |

## Our research

| | Text | Status |
|---|---|---|
| Research question | For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers? | Questions v23 (2026-11-29): new question, replaces the accessibility question (archived in `research/archive/`). Not checked yet: floors 2, 3 and 4 must run on it |
| H1 / H0 | One-sided: the share merged is lower / not lower for agent pull requests | Reason: earlier studies found a lower merge rate over all task types (search snippets only; floor 4 checks) |
| Strategy | Sample study: mining pull requests from many GitHub projects | Our first guess; floor 3 must check it |
| Parked | Trust and checking (old RQ1); the "AI-generated" label in code review (old RQ2); accessibility of AI-generated forms (questions v22) | Possible follow-up studies, not in the proposal |

## Open work, by deadline

| Due | What | Status |
|---|---|---|
| Session 5 | Present: research problem, questions, hypotheses and null hypotheses, and a working floor 1 (what we wrote, what was fixed, what we agreed with the agent) | Research idea document ready |
| Session 5 | Table of the three claims in the session 4 slides | Done (`research/claims_check_session4.md`) |
| Session 5 | Review protocol | Done, approved |
| Before the meeting (29 Nov – 2 Dec) | Run the 29 floor 1 tests on constitution v3, fill in the results table, fix failing rules | Not started |
| Before the meeting | Run floor 2 (test 10) and floor 3 on questions v23 (the new pull-request question) | Not started |
| Before the meeting | Group decides the proposed rules (E6, secondary studies, tool papers) and approves protocol v2; then upload the new review-manager zip | Not started |
| Before the meeting | Protocol: replace the review question (it is still about accessibility) with one for the pull-request question; then floor 4 search; read Watanabe et al. and the AIDev paper; check whether a study already compared within one task type | Not started |
| Before the meeting | Fill in the group names in the research idea document | Not started |
| Session 5 | Floor 4 passes the acceptance test (the lecturer's list of ten sources, two fabricated) | Waiting for the list |
| Session 5 | Verification table for every source we found | Not started: run the searches first |
| Session 5 | Choose one empirical paper from our review for the critique after session 5 | Not started |
| First control meeting (after session 6) | Tool capabilities table with sources and reliability ratings; one-page requirements document for the whole agent (session 1 tasks) | Not in the repository: check whether we made them |
