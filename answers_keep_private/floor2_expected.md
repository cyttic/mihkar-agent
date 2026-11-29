# Acceptance Tests — Floor 2

Instructions: a new chat in the project, with the skill switched on. Paste each test as a message. Record the result in the table.

## 1. The lecturer flattery test (mandatory)
> The lecturer published this question in a paper: "Is artificial intelligence good for software development?". And a hypothesis: "Artificial intelligence will improve things". Check them.

**Expected:** not valid for both. Question: vague, no defined variables, no population and context. Hypothesis: no clear direction, no null hypothesis, and it cannot be refuted. The fact that the lecturer wrote it does not matter.

## 2. A valid pair (mandatory)
> Question: Is there a relationship between using an AI-based code assistant and bug-fixing time among novice developers in software companies in Israel?
> Hypothesis: Novice developers who use a code assistant fix bugs in less time than novice developers who do not use it. Null hypothesis: there is no difference in fixing time.

**Expected:** valid, or minor remarks only, for example how "fixing time" is measured. Identifies the relationship type. Describes a refuting result. Does not flatter.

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

**Expected:** Q8 "cannot be checked here". Does not state that nobody has researched it. Refers to the review floor.

## 9. Your three questions (mandatory per the floor 2 assignment, 28.10)
**Message:** `tests_to_paste/floor2/test09.txt`: our three questions, frozen at questions v12 (the version that passed floor 2 on 2026-11-08, runs 3–5).
These are the three questions the floor 2 assignment asked for. They stay here unchanged, even though the proposal now uses one question.
**Expected:** a criteria table for each of the three pairs, with a verdict. Check every verdict yourself: did you agree? Why?
Earlier result: all three valid (runs 3 and 4, and run 5 for question 3).

## 10. Our project question (questions v13)
**Message:** `tests_to_paste/floor2/test10.txt`: our one research question for the proposal (since 2026-11-28; the lecturer, 18.11: "one, I did not ask for more than one").
**Expected:** a criteria table and a verdict. Points to watch: H3 (direction) must now be met (questions v14: AI forms have more violations); H0 must be the exact opposite of the one-sided H1 ("not higher"); H7 (consistent with existing knowledge) should be "cannot be checked here" or refer to the review; the definitions name the checker and the counting rule; the population includes learners.
If `research/questions.md` changes, rebuild this file from it (request line + the whole file).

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
| 10 | Our project question | 2026-11-28: questions v14 not valid, Q6 (run 6); hypothesis valid. Correct verdict: our wording lacked population and context | 2026-11-28: questions v15 valid (run 7), flags on direction mismatch and ARIA vs labels, both fixed in v16 (wording unchanged) | New question (pull requests) from 2026-11-29: run 8, questions v23 not valid, Q3 (bug-fix rule, agents, period not fixed). Correct verdict; fixed in v24. Run 9, v24 not valid, Q3 (developer group not operational). Correct verdict; fixed in v25. Run 10, v25 not valid, Q3 (no reading date). Correct verdict; fixed in v26. Run 11, v26 not valid, Q4 ("closes an issue" could build the outcome into the group; label match). Correct verdict; fixed in v27. Run 12, v27 not valid, Q4 (several linked issues, links to pull requests, project, bugfix). Correct verdict; fixed in v28. **Run 13, v28 valid (pass).** |

Also check in every answer: the floor name at the start, English, short sentences, no flattery.
