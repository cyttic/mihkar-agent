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

**Biggest risk:** one of these studies may already compare agents and developers within bug fixes. Then our study is a
declared replication (allowed, but we must say so). Floor 4 must check this first.

Open for the design and measurement floors: which agents and period; the exact bug-fix rule; how to handle pull
requests that are still open; the statistical test (two proportions, or a model with project as a factor); sample size.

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
