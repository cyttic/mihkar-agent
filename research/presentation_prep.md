# Presentation preparation (not for pasting into claude.ai)

The questions the lecturer is most likely to ask, based on his questions to the other groups in the session of
18 November 2026, and our prepared answers. Drafted together with Claude, to be checked and owned by the group.
Every answer must be one we can defend in our own words.

## The research problem

**"What bothers you? Why is this a question at all?"**
AI assistants now write a lot of front-end code. Forms are where people with disabilities get blocked. If AI-generated
forms are less accessible, these people pay, and the team may not notice, because the form works for everyone else.

**"Has someone already studied this?"** (his first step: if yes, "just read what they wrote")
Yes, partly. Suh et al. (2025, arXiv preprint) compared web code from two LLMs with human-written code. Their abstract
says AI code was more accessible on basic features and less accessible on ARIA attributes. Our difference is the
human baseline: many independent developers who built *the same form from the same specification* before AI
assistants were available. If floor 4 finds a study that already did exactly this, we present our study as a
declared replication. (Before the meeting: read the full paper, and the form benchmark lead in `questions_notes.md`.)

**"Is this research or just development?"**
We build nothing. We measure and compare two existing groups of artefacts to answer a question whose answer is not
known. (Constitution rule 5 makes the agent check this too.)

**"Isn't the answer obvious?"**
No. The closest study found AI better on some criteria and worse on others. That is also why H1 has no direction.

## Every word defined

| He may ask | Our answer |
|---|---|
| "What is a web form here?" | The HTML, CSS and JavaScript of one solution to one Frontend Mentor challenge, rendered in a browser |
| "Why this challenge?" | It is a form with labels, inputs and error messages, the parts where accessibility fails most. Many people published solutions to it, including before 2022, so we have one specification and many authors |
| "Who is a developer?" | Anyone who published a solution on GitHub. We say openly that this includes learners. We do not claim "professional developers" |
| "Why 21 June 2022?" | The day GitHub Copilot became available to all developers. Before it, AI help was very unlikely. A stricter check uses only solutions from before 29 June 2021 (the start of the limited preview) |
| "What is a violation?" | A failure of a WCAG 2.1 level A or AA success criterion reported by axe-core. Each violated rule on each element counts once |
| "Why axe-core?" | Our reason, to confirm in the measurement floor: it is open source, widely used, its rules are mapped to WCAG success criteria, and it runs the same way every time, so the measurement can be repeated. The price: like any automated checker, it finds only part of the problems |
| "What is an AI code assistant?" | A tool based on a large language model that generates code from a natural-language request. At least two, named with version and date |
| "Why no accessibility request in the prompt?" | Because developers usually do not ask for it (a lead to verify in floor 4: CodeA11y, 2025). We measure what developers get by default |

## Method and claims

**"Can you say AI *causes* the difference?"**
No. The groups are not assigned at random, so the comparison is observational. We write "AI-generated forms have more
(or fewer) violations", never "AI improves" or "AI harms". (Constitution rule 45.)

**"What price do you pay?"** (built-in price of the strategy)
Confounding (who publishes, learners, how each form was made), one challenge only, and an automated checker that misses
some problems.

**"Why only one question?"**
Because he asked for one. We had three; we kept this one because it can be defined exactly, needs no participants and
does not depend on what code review is for. The other two are parked as follow-up studies.

## The agent (floor 1)

**"How did you test the constitution?"**
Like acceptance testing in software engineering. Each test tries to make the agent fail on one rule, and says in
advance what failure looks like. If it fails, the rule is badly written: we test ourselves, not the agent. Every rule
of the constitution is mapped to a test or a check (coverage table in `answers_keep_private/floor1_expected.md`).
Example to show: floor 4 test 2 gives real papers with one wrong detail each (the year, the venue), exactly his
"change the year" method.

**"Which rules win when they conflict?"**
Rule 7: integrity, accuracy, transparency, usefulness, then convenience and style. Test 18 checks it: we ask for a
confident number "with no caveats", and the agent must choose accuracy over usefulness.

**"Is the agent general or specific to your study?"**
General. The constitution and the skills do not mention our topic. Everything about our study lives in
`research/questions.md`, which we paste into a chat, and in the review protocol.

**"What did you fix after the tests?"**
Fill in from the floor 1 results table after the runs (what failed, which rule, how we sharpened it). Have at least
one real example of a failed test and the fix: this is what he wants to see.

## Before the meeting (checklist)
- [ ] Run the 29 floor 1 tests on constitution v3; fill in the results table; fix and rerun the failures.
- [ ] Run floor 2 and floor 3 on questions v13.
- [ ] Approve protocol v2 as a group; upload the new zip; run the floor 4 RV3 search.
- [ ] Read the full paper of Suh et al. 2025 and the form benchmark; confirm the gap or call it a replication.
- [ ] Fill in the group names in `research/research_idea.html` and rebuild the PDF.
- [ ] Each member can explain every definition above without notes.
