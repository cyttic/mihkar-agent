# Notes on the Research Questions (not for pasting into claude.ai)

The questions themselves are in `questions.md`. That file is pasted as is into every floor, with a one-line request typed above it.
This file holds what the agent must not see before it checks: our own analysis, open issues and the history.
Drafted together with Claude, then chosen and edited by the group.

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
| Comparison of two groups (relationship, not causality: the groups are not assigned at random) | No difference in the mean number of violations | The direction is open on purpose (see below). Automated checkers find only part of the problems: a manual check of a sample by an accessibility expert is a possible extension |

### Why the hypothesis changed from one-sided to two-sided
The old H3 said "AI-written web code has more accessibility violations". A web search on 2026-11-28 found a close
study whose abstract reports the opposite on basic features:
- Suh, H., Tafreshipour, M., Malek, S., & Ahmed, I. (2025). *Human or LLM? A Comparative Study on Accessible Code
  Generation Capability.* arXiv:2503.15885 (preprint, no venue stated). [found by search; abstract read on arxiv.org,
  full paper not read]. GPT-4o and Qwen2.5-Coder compared with human-written code: AI code often more accessible on
  colour contrast and alternative text, weaker on ARIA attributes.

A one-sided "AI is worse" hypothesis would contradict the closest evidence. The lecturer asks "why do you expect
that?", and we have no answer for a direction, so H1 is two-sided.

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
- Old RQ2: Do reviewers report a different number of defects when code is labelled as AI-generated? Parked: it rests on code review finding defects, which the lecturer questioned; the direction of the hypothesis had no basis yet.

Left for the design and measurement floors: the AI assistants and their versions, the prompts, the axe-core version and settings, the number of forms per group (sample size).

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
