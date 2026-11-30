# Work Status

The current state of the agent and of our research. Updated after every change (each change also gets a row in
`update_log.md`). Upload to the project Context together with the update log.

Last update: 2026-11-29.

## The agent, component by component (the five components, session 3)

| Component | Where it lives in Claude | Current version | Status |
|---|---|---|---|
| Constitution (floor 1) | Project Instructions | v3 (2026-11-28) | Rules 2, 17, 33 sharpened; rules 58–61 added (scope, short answers, new study or replication, missing reasons). Must be pasted again into Instructions. 61 tests written, one for every rule (test NN = rule NN), none run yet |
| Floor 2, question-checker | Skill in every member's account | v1.3 (2026-11-30: after the control meeting, Q6 groups defined by who they are, new Q9 AI tool named precisely, new Q10 what the answer changes, H4 measurable null) | Tested on our questions (13 runs, see `research/question_evolution.md`). Trap tests 11, 12 and 13 passed (runs 17–19): each failed on its one planted criterion. Test 10 on v29 with v1.3: not valid on Q6 and Q10, as expected (run 14); fixed in questions v30; run 16 on v30: valid. Upload the new zip |
| Floor 3, strategy-advisor + decision table | Skill in every member's account | v1.1 + decision table v1 | Tested on our questions. Test 8 (development, not research) passed on 2026-11-30. Upload the current zip again (the claude.ai copy still shows an old "draft" label). Tests 1–7, 9–11 and the three-papers part of test 12 not run |
| Floor 4, review-manager + protocol | Skill in every member's account | v1.3 (2026-11-29: rule 17 exact string first; open protocol.md before every answer) + protocol v4 (2026-11-30, approved: one review question RV for the pull-request question; v4 aligns I5 with the grey literature rule) | Test 1 done (two passes on v1.1). Tests 2, 6 and 7 passed once on v1.1: one more run each. Tests 3 and 4 not run. Test 8 on protocol v3: run 2 partly passed (added a term to the string; rule 17 sharpened in v1.2), run 3 passed (exact string). Test 5 passed on 2026-11-30 (found the I5 conflict, fixed in protocol v4). Test 9 waits for the lecturer's list. Needs web search on |
| Knowledge files | Project Context | — | Syllabus; requirements of floors 2–4; research idea document; this file; update log |
| Acceptance tests | Our repository only (never in Context) | — | Floor 1: 61 tests, one for every rule of the constitution (test NN = rule NN), plus checks in every answer. Floor 2, 3 tests written; floor 4 tests 1–8 written, test 9 waits for the lecturer's list |
| Log | Test log and full runs: repository. Update log and work status: repository and Context | — | Up to date |

## Our research

| | Text | Status |
|---|---|---|
| Research question | For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers? | Questions v31 (2026-11-30: section 4 says which result H1 is about). v30 (2026-11-30: developer experience, who uses the answer; after floor 2 run 14; **valid in run 16**). v29 (2026-11-30: analysis plan added). v28 (2026-11-29): new question, replaces the accessibility question (archived in `research/archive/`). Floor 2 runs 8–12 not valid (each fixed); **run 13 on v28: valid (passed floor 2 on 2026-11-29)**. Floor 3 run 5: pass, same choice as ours; strategy decided 2026-11-29. Next: floor 4 (protocol must be updated first) |
| H1 / H0 | One-sided: the share merged is lower / not lower for agent pull requests | Reason: earlier studies found a lower merge rate over all task types (search snippets only; floor 4 checks) |
| Strategy | Sample study: mining pull requests from many GitHub projects; most important goal A (optional second step: field study of public review threads of closed agent pull requests) | Decided by the group on 2026-11-29, after floor 3 run 5 agreed |
| Parked | Trust and checking (old RQ1); the "AI-generated" label in code review (old RQ2); accessibility of AI-generated forms (questions v22) | Possible follow-up studies, not in the proposal |

## Open work, by deadline

| Due | What | Status |
|---|---|---|
| Session 5 | Present: research problem, questions, hypotheses and null hypotheses, and a working floor 1 (what we wrote, what was fixed, what we agreed with the agent) | Research idea document ready |
| Session 5 | Table of the three claims in the session 4 slides | Done (`research/claims_check_session4.md`) |
| Session 5 | Review protocol | Done, approved |
| Before the meeting (29 Nov – 2 Dec) | Run the 61 floor 1 tests on constitution v3 (split among the team), fill in the results table, fix failing rules | Not started |
| Before the meeting | Floor 2 (test 10) and floor 3 (test 12) on questions v28 | Floor 2 passed (run 13). Floor 3 passed (run 5) |
| Next | Control meeting 1 held on 2026-11-30. Upload floor 2 v1.3; floor 2 test 10 on v29 done (run 14, not valid Q6 and Q10), `questions.md` v30 fixed from it; test 10 on v30 valid (run 16); trap tests 11, 12, 13 passed (runs 17–19); a second test 10 run left | `research/question_evolution.md` written for the next meeting |
| Before the meeting | Upload the new review-manager zip (skill v1.3, protocol v4) in every account; read the closest papers (arXiv 2602.00164, 2609.17598, 2607.21832, 2605.22534, 2601.15195) to decide new study or declared replication; run the pilot in a real database | Protocol v3 approved 2026-11-29; skill v1.3 and zip ready |
| Before the meeting | Protocol: replace the review question (it is still about accessibility) with one for the pull-request question; then floor 4 search; read Watanabe et al. and the AIDev paper; check whether a study already compared within one task type | Not started |
| Session 5 | Floor 4 passes the acceptance test (the lecturer's list of ten sources, two fabricated) | Waiting for the list |
| Session 5 | Verification table for every source we found | Not started: run the searches first |
| Session 5 | Choose one empirical paper from our review for the critique after session 5 | Not started |
| First control meeting (after session 6) | Tool capabilities table with sources and reliability ratings; one-page requirements document for the whole agent (session 1 tasks) | Not in the repository: check whether we made them |
