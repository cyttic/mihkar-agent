# How the agent changed our research question

This page shows the "ping-pong" between us and floor 2, the question checker. We write the question; floor 2 checks it against its criteria and says what is missing; we fix it; it checks again. Floor 2 never writes the question for us (its rule 6).
Every run is saved in full in `logs/floor2/`. The version history is in `research/questions_notes.md`.

Short answer to "Is this question the result of the agent?": yes. Floor 2 has checked our questions 15 times. On the current question it said "not valid" six times, and each time we fixed what it found; it is now valid (run 16).

## The log table: our current question

One row per run. "Sent" is the version of `questions.md` we gave the agent. "Our change" is what we fixed ourselves after the run; the agent did not write it.

| Run | Date | Floor | Sent | Verdict | What the agent said (short) | Our change | New version | Full log |
|---|---|---|---|---|---|---|---|---|
| 8 | 29.11 | 2 | v23 (first version) | Not valid, Q3 | "Bug-fix" given only as examples; no list of agents; no period | One bug-fix rule; the five AIDev agents; period Feb–Jul 2025 | v24 | [run 8](../logs/floor2/2026-11-29_run8.md) |
| 9 | 29.11 | 2 | v24 | Not valid, Q3 | Developer group not operational: which signs of AI, other AI tools, bot accounts | Developer rule: account type "User", not in AIDev, no AI word | v25 | [run 9](../logs/floor2/2026-11-29_run9.md) |
| 10 | 29.11 | 2 | v25 | Not valid, Q3 | No single reading date: the groups could have different follow-up time | One reading date, 31 Jan 2026, status from GitHub's event times | v26 | [run 10](../logs/floor2/2026-11-29_run10.md) |
| 11 | 29.11 | 2 | v26 | Not valid, Q4 | "Closes an issue" could mean the issue was closed, which happens only on merge: 100% merged by construction | Link = closing keyword in the description as opened; exact "bug" label rule | v27 | [run 11](../logs/floor2/2026-11-29_run11.md) |
| 12 | 29.11 | 2 | v27 | Not valid, Q4 | Several linked issues; "#number" may be a pull request; "project" undefined; "bugfix" excluded | One bug issue is enough; project = one repository, no forks; "bugfix" counts | v28 | [run 12](../logs/floor2/2026-11-29_run12.md) |
| 13 | 29.11 | 2 | v28 | **Valid** | "Every term in section 3 has a rule that can be applied to GitHub data" | Price added to the reasons (projects without bug labels drop out) | v28 | [run 13](../logs/floor2/2026-11-29_run13.md) |
| 5 | 29.11 | 3 | v28 | Pass: sample study, goal A | Same first choice as ours; risk: agent pull requests may link issues more often | Share of pull requests with a linked issue reported per group | v28 | [floor 3 run 5](../logs/floor3/2026-11-29_run5.md) |
| — | 30.11 | — | v28 | — | (no run) | Analysis plan added: formula and statistical test | v29 | — |
| Meeting | 30.11 | Lecturer | v29 | Gaps found | Which developers? Which tool and model? So what? Measurable H0 | Floor 2 rules sharpened first (skill v1.3: Q6, new Q9, new Q10, H4) | — | [notes below](#stage-4-what-the-lecturer-found-that-floor-2-missed-control-meeting-30-november) |
| 14 | 30.11 | 2 (v1.3) | v29 | Not valid, Q6 and Q10 | Developers defined only by what they are not; agent pull requests may come from people close to the project; no decision for any result | Person behind each pull request and their experience in the project; test inside project and experience band; "Who will use the answer" | v30 | [run 14](../logs/floor2/2026-11-30_run14.md) |
| 16 | 30.11 | 2 (v1.3) | v30 | **Valid** | "No mandatory criterion fails." Note: H1 speaks of the share merged, the test of an odds ratio inside projects and bands; they can point in different directions | Section 4 says H1 is about the comparison inside projects and bands; the main test decides; overall shares described | v31 | [run 16](../logs/floor2/2026-11-30_run16.md) |

## The log table: earlier questions

| Run | Date | Sent | Verdict | What the agent said (short) | Our change | Full log |
|---|---|---|---|---|---|---|
| 1 | 08.11 | three questions, v2 | Fail (format) | Table rows showed only codes (Q1, Q8…), not names | Skill v1.1: code and name in every row (the floor was fixed, not the questions) | [run 1](../logs/floor2/2026-11-08_run1.md) |
| 2 | 08.11 | v2 | Question 2 not valid, Q4 | "Bad practice" not defined | Removed; a defect comment points to a bug or a security problem (v3) | [run 2](../logs/floor2/2026-11-08_run2.md) |
| 3 | 08.11 | v3 | Valid, with notes | "Professional developer" undefined; no control group or raters; comparison group missing in a hypothesis | Population and definitions added (v4–v6) | [run 3](../logs/floor2/2026-11-08_run3.md) |
| 4 | 08.11 | v6 | Valid, with a note | Each H0 two-sided while H1 one-sided | Each H0 the exact opposite of its H1 (v7) | [run 4](../logs/floor2/2026-11-08_run4.md) |
| 5 | 08.11 | v10 (question 3) | Valid | New definition of the developer forms accepted | None | [run 5](../logs/floor2/2026-11-08_run5.md) |
| 6 | 28.11 | v14 (accessibility) | Not valid, Q6 | Population and context only in the definitions | Put into the question, H1 and H0 (v15) | [run 6](../logs/floor2/2026-11-28_run6.md) |
| 7 | 28.11 | v15 | Valid | Neutral question with a one-sided H1; a wrong technical claim | Both fixed (v16) | [run 7](../logs/floor2/2026-11-28_run7.md) |

Run 15 was a trap test of floor 2 itself (test 11), not our question: see `logs/test_log.md`.

## Stage 1: three first questions (8 November)

We started with three questions: developers' trust in AI and how much of its code they check; defect comments in code review; and the accessibility of AI-written web forms.
- First check, by hand: not valid. Undefined variables; no population in questions 1 and 3.
- Floor 2 run 2: question 2 not valid (Q4): "bad practice" was not defined. We removed it.
- Floor 2 run 3: valid, with notes: "professional developer" was not defined; question 2 had no control group or raters; question 3's hypothesis did not name the comparison group. We added all of them.
- Floor 2 run 4: valid, with a note: each null hypothesis was two-sided while the hypothesis was one-sided. We made each H0 the exact opposite of its H1.

## Stage 2: one question, accessibility of AI-written web forms (28 November)

The lecturer asked for one question, so we kept the third one.
- Floor 2 run 6: not valid (Q6). The population and the context were only in the definitions, not in the question. We put them into the question, H1 and H0.
- Floor 2 run 7: valid. It flagged a neutral question with a one-sided H1, and a wrong technical claim in our reasons. Both fixed.
- On 29 November the group replaced this question (archived in `research/archive/`).

## Stage 3: the pull-request question (29–30 November)

Our first wording (v23), which is also the wording that passed:
"For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers?"
The wording stayed the same. What floor 2 changed was the meaning of every word in it.

- **Run 8, v23: not valid (Q3).** Floor 2: "'Bug-fix' has two alternative rules given 'for example'; no single rule chosen. The list of agents does not exist yet. The period is not fixed."
  We fixed: one bug-fix rule; the five AIDev agents named; the period 1 February – 31 July 2025.
- **Run 9, v24: not valid (Q3).** Floor 2: "'No sign of an agent' does not say which signs or how they are detected; whether agents outside the five count; how bot accounts are told apart from a person's account."
  We fixed: a developer rule with three checkable conditions (account type "User", not in AIDev, no AI word from a fixed list).
- **Run 10, v25: not valid (Q3).** Floor 2: "No single observation date… the groups could have different follow-up time, which changes the share merged."
  We fixed: one reading date, 31 January 2026, for both groups, with the status taken from GitHub's event times.
- **Run 11, v26: not valid (Q4).** Floor 2: "'Closes an issue': a closing keyword that links the pull request, or an issue that was actually closed? GitHub closes the issue only when the pull request is merged, so the second reading makes the merge share 100% by construction."
  We fixed: the link is the closing keyword in the description as it was opened, whatever happened to the issue; exact rules for the "bug" label ("debug" and "not a bug" do not count).
- **Run 12, v27: not valid (Q4).** Floor 2: several linked issues; a "#number" that points to a pull request; "project" not defined; "bugfix" excluded by our own word rule.
  We fixed: one bug-labelled issue is enough; links to pull requests and other projects ignored; project = one repository, forks excluded; "bugfix" counts.
- **Run 13, v28: valid.** "Every term in section 3 has a rule that can be applied to GitHub data."
- **v29 (30 November):** we added the analysis plan (the formula and the statistical test).

## Stage 4: what the lecturer found that floor 2 missed (control meeting, 30 November)

In the meeting the lecturer found gaps that floor 2 had not flagged:
1. "Which kind of developers are these? What is their professionality?" Our developer group was defined only by what it is not (not a bot, not AI), not by who the developers are.
2. "Which AI tool, which model?" A study of an older model may say nothing about today's tools, and free and paid plans give different results.
3. "So what?" What would change if we had the answer, and for whom.
4. Start from the null hypothesis, and make sure it can be measured.

By the lecturer's method, a failure means the rule was not clear enough. So we fixed floor 2 first, not the question:
- Floor 2 v1.3 (30 November): Q6 now asks that every compared group is defined by who it is, and how the comparison stays fair; new Q9 asks that an AI tool is named with its model or version (or period) and plan; new Q10 asks what would change with the answer and for whom; H4 asks for a measurable null hypothesis.
- **Run 14, v29, with floor 2 v1.3: not valid (Q6, Q10).** Floor 2: "The developer group is defined by exclusion: not a bot, not in AIDev, no AI words. The only positive element is the account type 'User', which is a technical label and says nothing about who the person is… Agent PRs may be opened mostly by people close to the project, while developer PRs include many outside contributors. That alone could change merge rates." And: "It gives no decision for the 'lower' result and none for the 'no difference' or 'higher' result."
  We fixed (v30): the person behind each pull request (for an agent pull request, the person who gave the agent the task) and their experience in the project, counted as pull requests merged there before (newcomer 0, occasional 1–9, regular 10 or more); the test compares the groups inside the same project and the same experience band; a new section "Who will use the answer, and what they will change", with a decision for each result; and the note that the model version and plan are not recorded, so results are given per agent.
- **Run 16, v30: valid.** One note: say whether H1 is about the overall shares or the comparison inside projects and bands. Fixed in v31 (section 4).
