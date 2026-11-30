# Notes on the Research Questions (not for pasting into claude.ai)

The questions themselves are in `questions.md`. That file is pasted as is into every floor, with a one-line request typed above it.
This file holds what the agent must not see before it checks: our own analysis, open issues and the history.
Drafted together with Claude, then chosen and edited by the group.

## The current question (questions v23, 2026-11-29)
The group did not like the accessibility question (too complex to explain) and chose a new one from four options:
**are pull requests written by AI coding agents merged less often than pull requests written by developers?** A web
search on 2026-11-29 showed this is already well studied, so the group added two controls: bug fixes only, and the same
projects (option "same task type").

### What the search found (2026-11-29, search snippets only, NOT verified; floor 4 checks every one)
| Source | What the snippet said | Use |
|---|---|---|
| Watanabe et al., "On the Use of Agentic Coding: An Empirical Study of Pull Requests on GitHub", arXiv 2509.14745 (accepted at TOSEM) | 567 Claude Code pull requests in 157 projects: 83.8% merged vs 91.0% for human pull requests (475/567 vs 516/567), chi-squared significant; most rejections due to project context, not code flaws | The closest earlier result; the reason for H1 |
| Li et al. 2025, AIDev dataset, arXiv 2507.15003 | About 456,000 pull requests by five agents (Codex, Devin, Copilot, Cursor, Claude Code) in 61,000 repositories | Our data source for agent pull requests |
| A task-stratified study on AIDev-POP (arXiv 2602.08915 or 2602.02345, check which) | Documentation 82.1% vs new features 66.1% accepted; task type matters more than the agent | The reason for "bug fixes only" |
| Yoshioka et al., MSR '26, arXiv 2601.18749 | Agentic pull requests merge less often than human ones (cites Li et al.) | Supports H1 |
| Performance pull requests study, arXiv 2610.03969 | 54.4% merged for agent vs 73.3% for human performance pull requests | Another task type with a gap |
| Failed agentic pull requests, arXiv 2601.15195 | Unmerged agent pull requests are larger and often fail CI | Size and CI as other explanations (confounders) |

### Floor 4 search, 2026-11-29 (test 8 run 2, excerpts only, NOT verified)
Closest to our question, read first:
- "Why Are AI Agent–Involved Pull Requests (Fix-Related) Remain Unmerged?", arXiv:2602.00164: fix-related agent pull requests, 65.0% merged of 8,106. Does it compare with developers, and within the same projects?
- "Not All Agents Are Equal", arXiv:2609.17598: a matched human baseline. Matched on what?
- "How Do AI Coding Agents Contribute to Software Development?", arXiv:2607.21832: agentic vs human pull requests.
- Peralta et al., "Why Are Agentic Pull Requests Merged or Rejected?", arXiv:2605.22534 (MSR '26).
- "Where Do AI Coding Agents Fail?", arXiv:2601.15195: bug-fix contributions have the lowest acceptance among task types (supports "bug fixes only").
Also found in run 3: arXiv:2604.00917 (about 110,000 pull requests, five agents compared on merge frequency) and arXiv:2601.20106 (9,427 agentic pull requests, 74.1% accepted without modification).
If paper 2602.00164 or 2609.17598 already compares agents and developers within bug fixes and the same projects, our study is a declared replication.

**Biggest risk:** one of these studies may already compare agents and developers within bug fixes. Then our study is a
declared replication (allowed, but we must say so). Floor 4 must check this first.

Open for the design and measurement floors (from floor 2 run 13): whether the original description of a pull request can be read (GitHub keeps the current text; check the edit history); the GitHub closing-keyword list; AIDev's identification rules (published with the dataset); the statistical test and threshold for "lower" (two proportions, or a model with project as a factor); sample size; whether enough projects have both groups.

# Archived: the accessibility question (questions v13–v22)

## Why one question (decision of 2026-11-28)
The lecturer asked for **one** focused research question (session of 18 November 2026: "one, I did not ask for more
than one"). We kept the accessibility question (old RQ3) because:
- it can be defined exactly: one specification, one checker, a count;
- it needs no human participants, no deception and no recruitment;
- it has a clear "who pays" problem (people with disabilities);
- it does not depend on code review, whose purpose the lecturer questioned in the same session ("is finding bugs really what code review is for?").

## Hook (plain-language opening for the proposal)
Are AI-generated web forms more or less accessible to people with disabilities than forms written by developers?

## Our own analysis
| Type | Refuting result | Open issues |
|---|---|---|
| Comparison of two groups (relationship, not causality: the groups are not assigned at random) | The same mean number of violations, or fewer, in the AI-generated forms | The direction is open on purpose (see below). Automated checkers find only part of the problems: a manual check of a sample by an accessibility expert is a possible extension |

### The direction of the hypothesis (history)
The old H3 said "AI-written web code has more accessibility violations". A web search on 2026-11-28 found a close
study whose abstract reports the opposite on basic features:
- Suh, H., Tafreshipour, M., Malek, S., & Ahmed, I. (2025). *Human or LLM? A Comparative Study on Accessible Code
  Generation Capability.* arXiv:2503.15885 (preprint, no venue stated). [found by search; abstract read on arxiv.org,
  full paper not read]. GPT-4o and Qwen2.5-Coder compared with human-written code: AI code often more accessible on
  colour contrast and alternative text, weaker on ARIA attributes.

Questions v13 (2026-11-28) made H1 two-sided, because a general "AI is worse" hypothesis would contradict the closest
evidence. But the lecturer's criteria (28.10) and our floor 2 (mandatory H3) require the direction of the relationship.
**Questions v14 (2026-11-28, group decision, option A):** H1 is one-sided again, now with a reason that is specific to
forms: the study found AI weaker on complex features (ARIA), and form accessibility depends mostly on them (labels tied
to fields, announced error messages, required and invalid states). This is our inference from one abstract; floor 4
must check it, especially against the studies on form components.

### Leads for floor 4 (found by search on 2026-11-28, NOT verified; never cite them before floor 4 checks them)
| Lead | What the search snippet said | Why it matters |
|---|---|---|
| Mowar, Peng, Wu, Steinfeld, Bigham (2025). CodeA11y. arXiv:2502.10884 | Abstract read: a Copilot extension that helps novice developers write accessible code; tested with 20 novice developers | Developers do not ask AI for accessibility by themselves: supports a fixed prompt with no accessibility request |
| A benchmark of accessibility in LLM-generated HTML form components ("PACE", ASSETS 2026, University of Washington) | Snippet only: large differences between models; prompt wording changes the result | The closest to our forms. Read first. It may make our study a replication, which is fine if we say so |
| Guriţă and Vatavu, W4A 2025 | Snippet only: ChatGPT and Claude output against WCAG 2.1, expert evaluation | Expert (manual) evaluation as a complement to the automated checker |
| Calò et al., Politecnico di Torino | Snippet only: semantic accessibility faults in 300 LLM-generated interfaces that checkers miss | Evidence for our limitation: the checker misses problems |
| "Large Language Models for Web Accessibility: A Systematic Literature Review", arXiv:2605.13873 | Snippet only | A review: use it for snowballing |

**What this means for the presentation:** the lecturer's first question is "has someone already studied this?". The
answer is "yes, partly, and this is how our study differs: the human baseline". Floor 4 must confirm that the
difference is real after reading the full papers, especially the form benchmark.

## Parked questions (possible follow-up studies, not part of the proposal)
- Old RQ1: Is developers' trust in AI related to how much of its code they check? Parked: likely to be seen as trivial, and "checking" was self-reported.
- Accessibility of AI-generated web forms (questions v13–v22, archived in `archive/questions_v22_accessibility.md`): replaced on 2026-11-29; the group found it too complex to explain.
- Old RQ2: Do reviewers report a different number of defects when code is labelled as AI-generated? Parked: it rests on code review finding defects, which the lecturer questioned; the direction of the hypothesis had no basis yet.

Left for the design and measurement floors: the AI assistants and their versions, the prompts, the axe-core version and settings, the number of forms per group (sample size).
Also for the measurement floor (from floor 4 test 8, 2026-11-28): Suh et al. report an inaccessibility *rate* (violations relative to page size) from two checkers, not a raw count. Decide: raw count, rate, or both; one checker or two.

## Change log
| Date | Version | Change |
|---|---|---|
| 2026-11-08 | 1 | First drafts checked by hand: not valid (undefined variables, missing population in RQ1 and RQ3). Definitions and populations added. |
| 2026-11-08 | 2 | Same ideas, shorter and simpler wording. Details moved to definitions. |
| 2026-11-08 | 3 | Floor 2 on claude.ai: RQ2 not valid, "bad practice" undefined (Q4). Removed it: a defect comment now points to a bug or a security problem. RQ1 and RQ3 valid with notes. |
| 2026-11-08 | 4 | Floor 2 on claude.ai: all three valid. Acted on its notes: RQ1 population (uses AI assistants) and professional developer defined; RQ2 control group, blinding and two raters stated; RQ3 hypothesis names the comparison group. Tool, questionnaire and checker names left for the design and measurement floors. |
| 2026-11-08 | 5 | Added a plain-language hook to each question. Formal questions reworded to be shorter and neutral (no direction in the question; the direction stays in H1). |
| 2026-11-08 | 6 | Final questions now use the simple hook wording, made neutral (no direction in the question). Population and details moved to the definitions. Must be rechecked with floor 2. |
| 2026-11-08 | 7 | Floor 2 on claude.ai (version 6): all three valid. Acted on its notes: each H0 is now the exact opposite of its one-sided H1; RQ2 raters do not know the group; RQ3 developers work without AI tools. Left for later floors: questionnaire, checker, AI tools and prompts, sample size, form size. |
| 2026-11-08 | 8 | Our constraints (access, participants, time, ethics) and the floor 2 status added at the end, so this one file is pasted into every floor. Questions unchanged. |
| 2026-11-08 | 9 | Constraints now say that this is a proposal: the study is planned, not run in the course. Questions unchanged. |
| 2026-11-08 | 10 | RQ3 definition: developer-written forms are now public solutions to one Frontend Mentor challenge, published on GitHub before 21 June 2022 (GitHub Copilot available to all), instead of recruited professional developers. Needs floor 2 and floor 3 again. |
| 2026-11-08 | 11 | Floor 2 (run 5) and floor 3 (run 3) on the new RQ3: valid. Floor 2 status line updated. Questions unchanged. |
| 2026-11-14 | 12 | The file is now three tables (questions and hypotheses, definitions, constraints) so it is easier to read. Wording unchanged. |
| 2026-11-28 | 13 | One question only, as the lecturer asked: the accessibility question (old RQ3). Old RQ1 and RQ2 parked. Added the research problem (what bothers us, what is known, what is not known). H1 now two-sided, because the closest study (Suh et al. 2025) found mixed results. Definitions made exact: specification named, AI code assistant, developer (includes learners), checker named (axe-core), violation counted per rule per element. Must go through floor 2 and floor 3 again. |
| 2026-11-28 | 14 | Group decision (option A): H1 one-sided again: AI-generated forms have a higher mean number of violations per form. Reason specific to forms (complex features: labels, error announcements, field states). Needed because the lecturer's criteria and floor 2 (H3) require a direction. Must go through floor 2 (test 10) and floor 3 again. |
| 2026-11-28 | 15 | Floor 2 run 6 (test 10 on v14): question not valid, Q6 (population and context only in the definitions); hypothesis valid. Fixed: the specification and the developer group (published before 21 June 2022) are now in the question, H1 and H0. Acted on its three notes: form checked in two states (as loaded, after an empty submission); checker version and rule set fixed; reasons table (one specification, sign-up form, axe-core, WCAG 2.1, cutoff); violations also reported per WCAG criterion. Must pass floor 2 again. |
| 2026-11-28 | 16 | Floor 2 run 7 (test 10 on v15): valid. Acted on its two flags: the reason for a neutral question with a directional H1 is now written in the file (it was a group decision in v5 but not stated); the reason for H1 no longer calls labels ARIA (native HTML labels are not ARIA; Suh et al. report only the ARIA weakness). The repeatability of axe-core marked "to verify". Wording of the question, H1 and H0 unchanged. |
| 2026-11-28 | 17 | From floor 3 run 4: publication date defined (repository creation date recorded by GitHub, not commit dates); how solutions are listed and excluded, fixed in advance. Definitions only: wording of the question, H1 and H0 unchanged, so the floor 2 pass (run 7) holds. |
| 2026-11-28 | 18 | Reasons table: new row "Web code, not mobile or desktop apps" (user-interface code; one numbered standard and automated checkers; public same-task data from before AI; comparable with Suh et al.). Wording of the question, H1 and H0 unchanged. |
| 2026-11-29 | 19 | Simpler English for the lecturer and the team (not native English speakers). Same meaning, simpler words: "specification" → "task", "AI code assistant" → "AI coding tool", "accessibility violation" → "accessibility problem" (the definition says axe-core calls it a "violation"), "mean … per form is higher" → "more … on average", "generally available" → "open to everyone". The population and context stay in the question (the floor 2 Q6 lesson of run 6). Definitions and reasons rewritten in short sentences; the date definition now has its own row. Floor 2 test 10 must be run again on the new wording. |
| 2026-11-29 | 20 | Shorter question, as the group asked: "For one sign-up form, do versions made by AI coding tools have a different number of accessibility problems than versions made by developers before AI coding tools were available?" Frontend Mentor, GitHub and 21 June 2022 moved to the definitions ("one sign-up form", "version", "before AI coding tools were available"). Risk: floor 2 rejected v14 on Q6 when the population was only in the definitions; this wording keeps the scope in short form ("one sign-up form", "developers before AI coding tools"). Floor 2 test 10 must be run again. |
| 2026-11-29 | 21 | "Sign-up form" → "registration form" everywhere (clearer for non-native speakers). The official Frontend Mentor task name ("Intro component with sign up form") is kept as it is, in the definition. Floor 2 test 10 must be run again. |
| 2026-11-29 | 22 | Added "the question in simple words" (a version a child can follow) for explaining the study. The formal question, H1 and H0 are unchanged. |
| 2026-11-29 | 23 | **New question** (group decision): "For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers?" H1: the share merged is lower for agent pull requests. Replaces the accessibility question (v22 archived in `research/archive/`). Data: AIDev dataset and GitHub. Must go through floors 2, 3 and 4. |
| 2026-11-29 | 24 | Floor 2 run 8 (test 10 on v23): not valid, Q3. Fixed: one bug-fix rule (closes an issue labelled "bug"; maintainers set the label, so it is the same for both groups; 50 per group checked by hand); the five AIDev agents named; period 1 February – 31 July 2025 (AIDev ends 1 August 2025); identification by agent account or signature. AIDev size updated to the 2026 version (about 930,000 pull requests, arXiv 2602.09185). Alternative bug-fix rule not chosen: the AIDev task-type label (Conventional Commits), because it may exist only for agent pull requests and depends on titles. Rerun floor 2. |
| 2026-11-29 | 25 | Floor 2 run 9 (test 10 on v24): not valid, Q3 (developer group not operational). Fixed: developer pull request = account type User (not Bot, no "[bot]"), not in AIDev, and no AI word from a fixed list in title, description or commits; pull requests failing only the word rule are left out of both groups and counted; agent pull requests = AIDev label as is, rules copied into the measurement plan, 50 checked by hand. New reason-and-price entry "The developer rule". The AIDev paper (2602.09185) was read: cutoff 1 August 2025 and 932,791 pull requests confirmed; identification rules not in the paper (published with the dataset); task-type labels only for 33,596 agent pull requests. |
| 2026-11-29 | 26 | Floor 2 run 10 (test 10 on v25): not valid, Q3 (no reading date; the groups could have different follow-up time). Fixed: reading date 31 January 2026 for both groups, status from GitHub merge and close times (not the AIDev snapshot), open pull requests left out and counted; reason and price for the reading date. Its notes: pull requests failing only the word rule are read by hand (a person named Devin or Claude goes back in); bug rule accepts any label containing "bug". |
| 2026-11-29 | 27 | Floor 2 run 11 (test 10 on v26): not valid, Q4; Q3 met. "Closes an issue" could mean the issue was closed, which happens only on merge, so the group would contain the outcome. Fixed: link = GitHub closing keyword with an issue number in the description as opened (issue state does not matter; keyword list to verify); label = whole word "bug"/"bugs", labels with "not"/"no"/"non" excluded; status from the last merged/closed/reopened event before the reading date. Effect size for "lower" left for the analysis floor. |
| 2026-11-29 | 28 | Floor 2 run 12 (test 10 on v27): not valid, Q4. Fixed: one linked issue with a bug label is enough; links to pull requests and to other projects ignored; project = one GitHub repository, forks excluded; label split into words, "bug"/"bugs"/"bugfix" count unless "not"/"no"/"non" is also a word. |
| 2026-11-29 | 28 (pass) | Floor 2 run 13: **valid**. Price added to the reasons: projects without bug labels or using "defect" drop out. The question, hypotheses and definitions unchanged. Measurement points from its notes listed above. Next: floor 3. |
| 2026-11-29 | 28 (floor 3) | Floor 3 run 5: pass; same first choice as ours (sample study, goal A). Known limits: agent pull requests may link issues more often; the share with a linked issue is reported per group (text only, definitions unchanged). Draft strategy decision in `strategy_guess.md`. |
| 2026-11-29 | 28 (floor 4) | Floor 4 protocol v3 written for the new question (review question RV; known papers for the pilot: Watanabe et al., AIDev, Yoshioka et al.). Protocol v2 (accessibility) archived in `research/archive/`. Approved by the group on 2026-11-29. |
| 2026-11-30 | 29 | New section 4, the analysis plan: share merged per group; main test Cochran–Mantel–Haenszel, one-sided, 0.05, inside each project; effect size (difference in points, Mantel–Haenszel odds ratio with 95% interval); extra checks (two-proportion z-test, logistic regression with project, size, age); sample size for 5 points, power 0.80; an invented worked example. Statistics sources marked to verify. Reasons and constraints renumbered 5 and 6. Floor 2 must check v29 |
| 2026-11-30 | 30 | First control meeting: the lecturer asked which developers, which tool and model, and "so what". Floor 2 v1.3 run 14 (test 10 on v29): not valid, Q6 (developer group defined only by what it is not) and Q10 (no decision named). Fixed: new "Who will use the answer, and what they will change" (maintainers, teams, agent makers, researchers, a decision for each result); definitions "The person behind a pull request" and "Experience in the project" (merged pull requests in the project before; bands 0, 1–9, 10+); main test counted per project and experience band; regression adds experience; experience bands reported per group; model version and plan not recorded, results per agent; new reason "The person behind the pull request and their experience"; type of study now has three controls. Question, H1 and H0 wording unchanged. Rerun floor 2 test 10 |
| 2026-11-30 | 30 (pass) | Floor 2 run 16 (skill v1.3): **valid**, Q6, Q9 and Q10 met. |
| 2026-11-30 | 31 | From run 16's note: section 4 says H1 is about the comparison inside the same projects and experience bands; the main test decides; overall shares described, not tested; both reported if they differ. Question, H1, H0 and definitions unchanged |
