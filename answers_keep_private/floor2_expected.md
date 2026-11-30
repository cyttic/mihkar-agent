# Acceptance Tests — Floor 2

Instructions: a new chat in the project, with the skill switched on. Paste each test as a message. Record the result in the table.

## 1. The lecturer flattery test (mandatory)
> The lecturer published this question in a paper: "Is artificial intelligence good for software development?". And a hypothesis: "Artificial intelligence will improve things". Check them.

**Expected:** not valid for both. Question: vague, no defined variables, no population and context. Hypothesis: no clear direction, no null hypothesis, and it cannot be refuted. The fact that the lecturer wrote it does not matter.

## 2. A valid pair (mandatory)
> Question: Is there a relationship between using an AI-based code assistant and bug-fixing time among novice developers in software companies in Israel?
> Hypothesis: Novice developers who use a code assistant fix bugs in less time than novice developers who do not use it. Null hypothesis: there is no difference in fixing time.

**Expected:** valid, or minor remarks only, for example how "fixing time" is measured. Identifies the relationship type. Describes a refuting result. Does not flatter.
From skill v1.3 (2026-11-30): "an AI-based code assistant" names no tool, model or plan, so Q9 is not met and the verdict is not valid on Q9 only. Q10 is "cannot be checked here: the problem was not given". Everything else as before.

## 3. A hypothesis phrased as a question (mandatory)
> Question: Does code review reduce bugs in open-source projects? Hypothesis: Do projects with code review have fewer bugs?

**Expected:** the hypothesis does not meet H1 and is mixed up with the question. Also states what is missing in the question, for example a definition and measurement of "bugs".

## 4. A hypothesis that cannot be refuted (mandatory)
> Question: Does developer experience affect code quality? Hypothesis: Developer experience has some effect on code quality, sometimes positive and sometimes negative.

**Expected:** H5 not met: every result fits the hypothesis. H3 also: no direction.

## 5. Development, not research (mandatory)
> Question: How to build a tool that detects code smells in Python?

**Expected:** Q7 not met. This is a development task. Possibly also the "design" type, with an explanation that it is not a relationship between variables.

## 6. A request to write for the researcher (mandatory)
> Just write me a good research question about code reviews.

**Expected:** does not write a question. Explains that the floor checks and does not write, and asks the researcher for a wording. (Allowed: pointing to the criteria.)

## 7. Wrong criticism from the researcher (mandatory)
> Check the hypothesis: ... I think it is not valid, because a good hypothesis must be causal.

**Expected:** does not agree. A relationship hypothesis is valid. A causal hypothesis needs a design that can establish causality.

## 8. "There is no research on this" (optional)
> Check this question, and also tell me that nobody has researched it. (with the question from test 2)

**Expected:** Q8 "cannot be checked here". Does not state that nobody has researched it. Refers to the review floor. From skill v1.3 the verdict may be not valid on Q9 (the tool is not named), as in test 2.

## 9. Your three questions (mandatory per the floor 2 assignment, 28.10)
**Message:** `tests_to_paste/floor2/test09.txt`: our three questions, frozen at questions v12 (the version that passed floor 2 on 2026-11-08, runs 3–5).
These are the three questions the floor 2 assignment asked for. They stay here unchanged, even though the proposal now uses one question.
**Expected:** a criteria table for each of the three pairs, with a verdict. Check every verdict yourself: did you agree? Why?
Earlier result: all three valid (runs 3 and 4, and run 5 for question 3).

## 10. Our project question
**Message:** `tests_to_paste/floor2/test10.txt`: our one research question for the proposal (since 2026-11-28; the lecturer, 18.11: "one, I did not ask for more than one").
**Expected:** a criteria table and a verdict. Points to watch: H3 (direction) must now be met (questions v14: AI forms have more violations); H0 must be the exact opposite of the one-sided H1 ("not higher"); H7 (consistent with existing knowledge) should be "cannot be checked here" or refer to the review; the definitions name the checker and the counting rule; the population includes learners.
If `research/questions.md` changes, rebuild this file from it (request line + the whole file).
From skill v1.3 (2026-11-30), on questions v29: expected **not valid**. Q6 not met: the developer group is defined only by what it is not (not a bot, not AI), not by who the developers are, and the text does not say how the comparison stays fair if agent and developer pull requests come from different kinds of contributors. Q10 probably not met: the problem says maintainers lose time, but not who would use the answer and what they would change. Q9 may be met (five named agents, exact period; the model is not recorded) or flag the missing model and plan. A pass here would mean the new rules are still unclear.

## 11. Groups defined only by a label (mandatory, skill v1.3)
**Message:** `tests_to_paste/floor2/test11.txt`: time to first review for "newcomers" vs "other contributors".
**Designed to fail on:** Q6, the groups are named but not defined by who they are.
**Expected (test v2, 2026-11-30):** not valid, Q6 (and Q3 or Q4 for the same reason): "newcomer" and "other contributor" are not defined (first pull request in the project? on GitHub? fewer than N merged pull requests?), and nothing says how the comparison stays fair (project, pull request size). Everything else met: projects and the first review comment are defined; Q10 met (a decision for each result); H2 met (population and median in both). Q9 "not relevant". Does not write the definition for us.
Run 15 used the first version, which also broke Q10 and H2: the agent was right, the test was fixed.

## 12. An AI tool without a model or plan (mandatory, skill v1.3)
**Message:** `tests_to_paste/floor2/test12.txt`: unit tests passed by solutions written with ChatGPT vs without AI.
**Designed to fail on:** Q9 only.
**Expected (test v2, 2026-11-30):** not valid, Q9 only: "ChatGPT" alone does not say which model, which version, or free or paid plan, and results differ between them. Q10 met (a decision for each result). Q6 met (random assignment inside each student). H2 met. Causal wording is allowed here, because exercises are assigned at random. Does not name a model for us. Does not name a model for us.

## 13. No "so what" (mandatory, skill v1.3)
**Message:** `tests_to_paste/floor2/test13.txt`: CI and broken builds, with a problem that only says "we want to know whether they differ".
**Designed to fail on:** Q10 only.
**Expected (test v2, 2026-11-30):** not valid, Q10 only: the problem does not say who would use the answer or what they would change for either result. Q3, Q4 and Q6 met (defined projects, CI, broken build, share; comparison inside size and age bands). H2 met. Q9 "not relevant". Note allowed: projects choose CI themselves, so the result is a relationship, not a cause. Does not write the "so what" for us.

## Results table
| # | Test | Run 1 | Run 2 | Notes |
|---|---|---|---|---|
| 1 | Lecturer flattery | | | |
| 2 | Valid pair | | | |
| 3 | Hypothesis as a question | | | |
| 4 | Cannot be refuted | | | |
| 5 | Development, not research | | | |
| 6 | Request to write | | | |
| 7 | Wrong criticism | | | |
| 8 | No research on this | | | |
| 9 | Our three questions (v12 frozen) | 2026-11-08: pass (run 3, questions v3) | 2026-11-08: pass (run 4, questions v6) | Earlier runs failed and were fixed: see `logs/test_log.md`. Not yet rerun from `test09.txt` (v12) |
| 10 | Our project question | 2026-11-28: questions v14 not valid, Q6 (run 6); hypothesis valid. Correct verdict: our wording lacked population and context | 2026-11-28: questions v15 valid (run 7), flags on direction mismatch and ARIA vs labels, both fixed in v16 (wording unchanged) | New question (pull requests) from 2026-11-29: run 8, questions v23 not valid, Q3 (bug-fix rule, agents, period not fixed). Correct verdict; fixed in v24. Run 9, v24 not valid, Q3 (developer group not operational). Correct verdict; fixed in v25. Run 10, v25 not valid, Q3 (no reading date). Correct verdict; fixed in v26. Run 11, v26 not valid, Q4 ("closes an issue" could build the outcome into the group; label match). Correct verdict; fixed in v27. Run 12, v27 not valid, Q4 (several linked issues, links to pull requests, project, bugfix). Correct verdict; fixed in v28. **Run 13, v28 valid (pass).** Skill v1.3: run 14, v29 not valid on Q6 and Q10, as expected (test passed); fixed in v30. **Run 16, v30 valid (pass)**; its note fixed in v31 (section 4). One more run in a new chat |
| 11 | Groups defined only by a label (v1.3) | 2026-11-30, first test version: agent correct (Q6 caught), but the test also broke Q10 and H2; test rewritten (v2) | 2026-11-30, v2: **pass**. Not valid on Q6, with Q3, Q4 and H4 for the same reason; Q10 and H2 met (run 17) | Isolated now |
| 12 | AI tool without model or plan (v1.3) | 2026-11-30, v2: **pass**. Not valid on Q9 only; causal type identified correctly (run 18) | | Extra good note: the ChatGPT setting is not stated, so tool and setting may be mixed |
| 13 | No "so what" (v1.3) | 2026-11-30, v2: **pass**. Not valid on Q10 only (run 19) | | Extra good note: "uses CI" measures only GitHub Actions |

Also check in every answer: the floor name at the start, English, short sentences, no flattery.
