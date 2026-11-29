# Our research question

## The research problem

| | |
|---|---|
| What bothers us | Today developers write a large part of their web code with AI coding tools. Web forms (registration, log-in, payment) are where people with disabilities often get stuck. A field without a label, or an error message that a screen reader cannot read aloud, stops the whole task. If forms made by AI are less accessible, these people pay the price. The team may not notice, because the form works for everyone else. |
| What is already known | The closest study we found (Suh, Tafreshipour, Malek and Ahmed, 2025, arXiv preprint 2503.15885) compared web code from two AI models with code written by people. Its abstract reports a mixed result: the AI code was often better on simple features (colour contrast, text for images) and worse on complex ones (ARIA attributes: code that tells a screen reader what an element is and what state it is in). [found by search; only the abstract was read; floor 4 checks the full paper] |
| What is not known | Whether this result holds when the human side is many different developers who all built the same form from the same task, before AI tools existed. (How Suh et al. chose their human code is checked in the full paper.) [our inference; floor 4 checks that this gap is real] |
| Type of study | A new study. It partly repeats the comparison of Suh et al., with a different human group. This is a research proposal: we plan the study, we do not run it in this course. |

## The research question and hypotheses

| | Text |
|---|---|
| Research question | For one registration form, do versions made by AI coding tools have a different number of accessibility problems than versions made by developers before AI coding tools were available? |
| The question in simple words | When a computer program (AI) builds a registration form on a website, does it make more or fewer mistakes that stop people with disabilities from using it, than people who built the same form before these programs existed? (For explaining only. The research question above is the one that is checked.) |
| Hypothesis (H1) | For this registration form, versions made by AI coding tools have more accessibility problems on average than versions made by developers before AI coding tools were available. |
| Null hypothesis (H0) | For this registration form, versions made by AI coding tools do not have more accessibility problems on average than versions made by developers before AI coding tools were available. |
| Why we expect more problems | The closest study (Suh et al. 2025) found AI code better on simple features (colour contrast, text for images) and worse on complex ones (ARIA). A form needs more than colours and images. It needs error messages that a screen reader reads aloud, and fields marked as "required" or "wrong"; these are usually built with ARIA. It also needs a label for each field, which is plain HTML (not ARIA). So for forms we expect more problems in the AI group. [our inference from one abstract. Suh et al. report only the ARIA weakness; whether AI is also weaker on plain HTML labels is checked in floor 4, with the studies on forms] |
| Why the question has no direction but H1 has one | On purpose (group decision, questions v5, 2026-11-08). The question stays neutral, so it does not assume its answer. The expected direction belongs in the hypothesis. If the AI versions have fewer problems, the question still has an answer (yes, there is a difference) and H1 is rejected. That is a result, not a contradiction. |
| What could weaken this reason | AI versions may be better on the simple features, so the two effects could cancel out in the total. So we also report the problems for each WCAG rule separately (descriptive only), to see where the groups differ. |

## Definitions

| Term | Definition |
|---|---|
| One registration form | One public task on the Frontend Mentor website ("Intro component with sign up form"). The task gives a picture of the design and a text that lists the fields and the error messages. Both groups build their version from this same task. |
| Version | One solution to the task: its HTML, CSS and JavaScript, opened in a browser. |
| AI coding tool | A tool built on a large language model that writes code when you ask in normal language. The study uses at least two tools. For each one we write down its name, version and the date we used it (chosen in the design floor). |
| Version made by an AI coding tool | A version that an AI coding tool wrote from the task, using a prompt written before we start. Several prompts per tool, all decided before we start. Nobody edits the code by hand. |
| Version made by a developer | A solution to the same task that a developer put in a public GitHub repository before AI coding tools were available. We take one solution per developer. |
| Developer | The person who put a solution on GitHub. This includes learners, not only professional developers. |
| Before AI coding tools were available | Before 21 June 2022, the day GitHub Copilot became open to all developers. We use the date GitHub recorded when the repository was created. We do not use the commit dates, because authors can change them. |
| Which solutions we take | We find the repositories with a search written before we start (search words and date), up to a number set before we start by the sample-size calculation. A solution that does not open in a browser is left out, by a rule written before we start, and we report how many were left out. |
| Two checks per form | We check each version twice: (1) when it first opens; (2) after we press "submit" with all fields empty, so the error messages appear. Both groups are checked the same way. |
| Accessibility problem | A place where a version breaks a WCAG 2.1 rule of level A or AA (WCAG: the web accessibility rules of the W3C), as found by the automatic checker axe-core in either of the two checks. axe-core calls this a "violation". We fix the axe-core version and the rule set (only rules marked WCAG 2.1 A and AA) before we measure, and we report them. |
| Number of problems in a version | Each broken rule on each element counts once, even if it appears in both checks. A lower number means a more accessible version. |

## Reasons for our choices

| Choice | Reason | Price |
|---|---|---|
| Web code, not mobile or desktop apps | Accessibility matters where people use the software directly, so we need user-interface code. The web has one agreed, numbered set of rules (WCAG) and automatic checkers that turn "accessible" into a number. It also has many public solutions to one identical task, also from before AI tools. And the closest study (Suh et al. 2025) is about web code, so we can compare our result with theirs. [that checking desktop and mobile apps is less standard: our understanding, to verify] | The result does not cover mobile or desktop apps, or code without a user interface. |
| One task | Both groups build exactly the same form, so the comparison is fair. Many people put solutions to it online, also before 2022 (to be counted before we collect data). | The result holds for this one form only. |
| A registration form | In forms, an accessibility problem stops the whole task. Labels, error messages and field states are where the closest study found AI weakest. | It does not represent whole websites. |
| axe-core as the only checker | Free, open source and widely used. Each of its rules is linked to a WCAG rule. On the same page it should give the same result every time, so the measurement can be repeated [to verify in the measurement floor]. One checker keeps the measurement the same for both groups. | It finds only part of the problems. A second checker, as Suh et al. used, is a possible extra check (measurement floor). |
| WCAG 2.1 level A and AA | The developers' versions were written when WCAG 2.1 was the current version (WCAG 2.2 came later, in 2023). Judging them by a newer standard would be unfair. Level AA is the level most accessibility laws and policies ask for. | The newer WCAG 2.2 rules are not measured. |
| 21 June 2022 | The day GitHub Copilot became open to all developers (checked by web search on 2026-11-08). A stricter check uses only solutions from before 29 June 2021, when Copilot started as a limited preview. | A few authors may have used other AI tools; the stricter check reduces this. |

## Our constraints

| Area | Constraint |
|---|---|
| Scope | This is a research proposal. We plan the study but do not run it in this course. The constraints below describe the study as if it were run. |
| Data | Only public data: solutions on GitHub and the public task on Frontend Mentor. No company code. |
| Participants | None. We recruit no people. |
| Time | One semester. About 5 weeks to collect data. |
| Ethics | There are no participants, but the authors of the GitHub solutions are people. We do not keep usernames or other details that identify them. We ask the university ethics committee whether public repositories need approval. |
| Known limits | An automatic checker finds only part of the accessibility problems. Many authors are learners. The result holds for one task. The total number may hide opposite effects on different rules (so we also report each rule). |
| Floor 2 | Questions v22 use a shorter, simpler question; the meaning is the same as the wording that passed floor 2 on 2026-11-28. Floor 2 must check the new wording again. |
| Most important goal | We have not decided. Explain what each strategy gains and pays for this question. |
