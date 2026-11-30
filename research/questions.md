# Our research question

## 1. The research problem

### What bothers us

AI coding agents now write code and open pull requests on GitHub by themselves. The maintainers of a project must read each pull request and decide: merge it or close it. If agent pull requests are closed more often, the maintainers spend time on code that is thrown away, and the agents are less useful than they look.

### What is already known

Several studies found that pull requests written by AI coding agents are merged less often than pull requests written by developers. For example, Watanabe et al. (arXiv 2509.14745, accepted at TOSEM) found 83.8% merged for Claude Code pull requests and 91.0% for developer pull requests. A public dataset, AIDev (arXiv 2602.09185, 2026 version), holds about 930,000 pull requests written by five agents, up to 1 August 2025. One study found that the type of task changes the merge rate a lot (documentation 82.1%, new features 66.1%).
[found by search; only search snippets were read; floor 4 checks the full papers]

### What is not known

Whether agent pull requests are still merged less often when the task is the same (bug fixes only) and the projects are the same. If agents mostly get easy tasks, or mostly hard ones, a comparison that mixes tasks can hide or create a difference.
[our inference; floor 4 checks whether a study already compared within one task type]

### Who will use the answer, and what they will change

- **Maintainers of open-source projects.** If agent bug fixes are merged less often, even inside the same project and among people with the same experience in it, maintainers have a reason to set rules for agent pull requests (for example: a test that shows the bug, or a named person who answers for the pull request) and to plan review time for them. If they are not merged less often, maintainers have no reason to treat agent bug fixes differently from people's bug fixes, and rules that block agent bug fixes are not supported by the data.
- **Teams that decide which tasks to give an agent.** A lower share tells them that agent bug fixes need more human checking before the pull request is opened. The same or a higher share tells them that bug fixes are a task they can give to agents.
- **Agent makers.** A lower share, together with the closing reasons read in the public review threads of closed agent pull requests (a possible second step, a small field study), shows where the agents' bug fixes fail.
- **Researchers.** If the gap disappears for bug fixes, the earlier comparisons that mixed tasks made it look larger than it is, and later studies must compare within one task type.

### Type of study

Partly a replication of the earlier comparisons, with three controls added: the same task type, the same projects, and the same experience of the person behind the pull request. This is a research proposal: we plan the study, we do not run it in this course.

## 2. The research question and hypotheses

### Research question

For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers?

### The question in simple words

When a computer program (AI) sends a fix for a bug to a project, do the project owners accept it less often than a fix sent by a person?

### Hypothesis (H1)

For bug-fix pull requests in the same GitHub projects, the share of pull requests that are merged is lower for pull requests written by AI coding agents than for pull requests written by developers.

### Null hypothesis (H0)

For bug-fix pull requests in the same GitHub projects, the share of pull requests that are merged is not lower for pull requests written by AI coding agents than for pull requests written by developers.

### Why we expect a lower share

The earlier studies found a lower merge rate for agent pull requests, over all task types. We expect the same for bug fixes.
[based on search snippets; floor 4 checks the full papers]

### What could make us wrong

If the earlier gap came only from the task mix (for example, agents getting more new-feature tasks, which are merged less often), the gap may disappear when we compare bug fixes only. That would also be a useful result.

## 3. Definitions

- **Pull request:** a request, on GitHub, to add a set of code changes to a project. The project's maintainers either merge it or close it without merging.
- **Merged:** GitHub records the time a pull request was merged. A pull request counts as merged if that time is on or before the reading date (below).
- **Share merged:** the number of merged pull requests divided by the number of pull requests that were merged or closed by the reading date. Pull requests still open on the reading date are not counted, and we report how many there are in each group.
- **Reading date:** 31 January 2026, the same for both groups: six months after the last pull request in the period was opened. The status of every pull request on that date (merged, closed or open) is worked out from the events that GitHub records with their times: merged, closed and reopened. The last of these events on or before the reading date decides the status, so a pull request closed and later reopened counts as open if it was reopened before the reading date. It does not matter on which day we download the data. We take the status from GitHub, not from the AIDev snapshot, for both groups.
- **AI coding agent:** a tool that gets a task in normal language, writes the code and opens the pull request by itself. The study uses the five agents in the AIDev dataset: OpenAI Codex, Devin, GitHub Copilot coding agent, Cursor and Claude Code. The data does not record which model version or which plan (free or paid) was behind each pull request, so the result holds for these five agents as they were used between February and July 2025, and we report it for each agent separately as well as together.
- **Pull request written by an AI coding agent:** a pull request that the AIDev dataset labels as written by one of the five agents. We use the dataset's label as it is. AIDev publishes its identification rules with the dataset; we copy them into our measurement plan. To check the label, two of us look at a random sample of 50 agent pull requests and confirm that each one shows the agent's account or signature.
- **Pull request written by a developer:** a pull request in the same projects and the same period that meets all three conditions: (1) on GitHub, its author account is of type "User", not "Bot", and the account name does not end in "[bot]"; (2) it is not in the AIDev dataset; (3) its title, description and commit messages contain none of these words (upper or lower case): Copilot, Codex, Devin, Cursor, Claude, ChatGPT, GPT, Gemini, LLM, "AI-generated", "generated with". Two of us read every pull request that fails only condition 3. If it shows no use of AI (for example, the word is a person's name, such as Devin or Claude), it goes back into the developer group. If it shows use of another AI tool, it is left out of both groups. We report both numbers. Two of us check a random sample of 50 developer pull requests by hand for any sign of an agent.
- **The person behind a pull request:** for a developer pull request, its author. For an agent pull request opened from a person's account (for example with Codex, Cursor or Claude Code), that person. For an agent pull request opened by the agent's own account (for example GitHub Copilot coding agent or Devin), the person who gave the agent the task, as GitHub records it: the person who assigned the issue to the agent, or who started the agent in the pull request. [how each agent records this person: to verify in the measurement plan, from the AIDev documentation and 20 pull requests per agent] Agent pull requests where this person cannot be found are left out of the main test and counted.
- **Experience in the project:** the number of pull requests by the person behind the pull request that were merged in the same project before this pull request was opened, counted from GitHub's history. So it describes the person at that time, not today. Three experience bands: **newcomer** (0 merged pull requests before), **occasional contributor** (1 to 9), **regular contributor** (10 or more; maintainers are usually here). Every developer counts, from a first-time contributor to a maintainer; the band says who they are in relation to the project.
- **Bug-fix pull request:** a pull request that meets both conditions. (1) Its description, as it was when the pull request was opened, contains one or more of GitHub's closing keywords (close, closes, closed, fix, fixes, fixed, resolve, resolves, resolved) followed by the number of an issue in the same project, for example "fixes #123". This is only the link; it does not matter whether the issue was later closed, so pull requests that were never merged count too. A number that points to a pull request, not an issue, is ignored, and so is a link to another project ("owner/repo#123"). [the keyword list is from GitHub's documentation; to verify in the measurement floor] (2) At least one of the linked issues has, on the reading date, a bug label. A label is a bug label if, after splitting its name into words at spaces and punctuation, one of the words is "bug", "bugs" or "bugfix" (upper or lower case), and none of the words is "not", "no" or "non". So "bug", "type: bug", "kind/bug", "bugfix" and "bug-fix" count; "debug", "not a bug" and "non-bug" do not. This is the only rule, and it is the same for both groups. Two of us check a random sample of 50 pull requests from each group by hand, and we report how often we agree that they fix a bug.
- **Project:** one GitHub repository (owner and name, for example "owner/repo"). Forks are separate repositories and are not included. A pull request belongs to the project it was opened against.
- **Same projects:** only projects that have at least one agent and at least one developer bug-fix pull request in the period are included, so both groups face the same maintainers and rules.
- **Period:** pull requests opened from 1 February 2025 to 31 July 2025. The AIDev dataset ends on 1 August 2025 (stated in the AIDev paper, arXiv 2602.09185).

## 4. How we will analyze the data

### What we count

For each group we count the bug-fix pull requests that were merged and those that were closed without merging on the reading date. Open pull requests are left out and their number is reported.

- a = agent pull requests merged; b = agent pull requests closed, not merged.
- c = developer pull requests merged; d = developer pull requests closed, not merged.

### The formula

- Share merged for agent pull requests = a ÷ (a + b).
- Share merged for developer pull requests = c ÷ (c + d).
- H1 says the first share is lower than the second.

### The main test

- **Cochran–Mantel–Haenszel test, one-sided.** We count a, b, c and d separately for every project and experience band (for example: project X, regular contributors), and the test combines all of them into one answer. So agent and developer pull requests are always compared inside the same project and among people with the same experience in it, and a project, or a group of maintainers, with many agent pull requests cannot decide the result by itself. [source to verify: Agresti, Categorical Data Analysis]
- **Significance level:** 0.05, one-sided, because H1 names a direction (lower).
- **We reject H0** if the combined odds ratio (agent ÷ developer) is below 1 and the one-sided p-value is below 0.05.
- **What H1 is about:** the comparison inside the same projects and the same experience bands, as the words "in the same GitHub projects" say. So the main test decides. The overall shares merged, over all projects together, are described but not tested. If they point the other way from the main test (this can happen when one group is concentrated in a few projects or bands), we report both and explain why.

### How big the difference is

A p-value alone does not say how big the difference is. We report:
- the two shares merged and the difference between them, in percentage points;
- the combined (Mantel–Haenszel) odds ratio, with its 95% confidence interval.

### Extra checks

- **Simple comparison:** the two-proportion z-test, one-sided, over all projects together, without the split by project. If its answer differs from the main test, the projects explain part of the difference, and we say so. [source to verify: NIST/SEMATECH e-Handbook of Statistical Methods]
- **Other explanations:** a logistic regression, with merged (yes or no) as the result and these inputs: agent or developer, the project, the experience in the project (the number of merged pull requests before, not only the band), the size of the pull request (lines changed) and the age of the project. If agent pull requests are still merged less often with these inputs, experience, size and age do not explain the difference.
- **Who is behind each group:** we report how many pull requests of each group fall in each experience band. If almost all agent pull requests come from regular contributors, we say so: the result then holds mainly for them.

### An invented example (not data)

Agents: 300 merged of 500, so 60%. Developers: 1,400 merged of 2,000, so 70%. The difference is 10 percentage points. In the simple z-test, z = (0.60 − 0.70) ÷ √(0.68 × 0.32 × (1/500 + 1/2000)) ≈ −4.3, so p < 0.001 (0.68 is the share merged of both groups together). The main test would then check that the same gap appears inside the projects.

### Sample size

Calculated before data collection, for the smallest difference we care about: 5 percentage points, one-sided, significance level 0.05, power 0.80. Five points is smaller than the gap in the earlier study (91.0% − 83.8% = 7.2 points), so a real gap of that size would not be missed. We also check that enough projects have both kinds of bug-fix pull requests.

## 5. Reasons for our choices

### Pull requests on GitHub

- Reason: public, and GitHub records the maintainers' decision (merged or not) for every pull request. Agent pull requests can be identified, because the earlier studies and the AIDev dataset already did it.
- Price: only open-source projects on GitHub; company projects may decide differently.

### Merged or not as the measure

- Reason: it is the project's own decision, recorded by GitHub, and it is a simple yes/no.
- Price: merged does not mean good code, and closed does not mean bad code. Maintainers close pull requests for many reasons (another fix came first, the project changed direction).

### Bug fixes only

- Reason: the task type changes the merge rate a lot, so comparing one type is fairer. A bug fix has a clear goal (the bug is gone or not), so the two groups do comparable work.
- Price: the result holds for bug fixes only, not for new features or documentation.

### The "bug" label rule

- Reason: the label is put on the issue by the maintainers, not by the author of the pull request. So the rule does not depend on how agents or people write their titles.
- Reason for reading the link from the description: GitHub closes the issue only when the pull request is merged. If we used "the issue was closed", only merged pull requests could be bug fixes, and the share merged would be 100% by construction. The keyword in the description exists whether the pull request was merged or not.
- Price: bug fixes without a closing keyword are left out. Projects that do not label bugs, or use another word (for example "defect"), drop out of the bug-fix group. We report how many pull requests were left out in each group.

### The reading date

- Reason: one date for both groups gives every pull request at least six months to be decided, so neither group has less time. GitHub's merge and close times let us read the status on that date even if we download later.
- Price: a pull request decided after the reading date counts as open and is left out.

### The developer rule

- Reason: the three conditions can be checked automatically on GitHub data, and they leave out every pull request with a visible sign of AI, from the five agents or from any other tool.
- Price: a person who used AI and left no sign stays in the developer group, which makes a real difference look smaller. A person who only mentions a word like "GPT" is left out; we report how many.

### The person behind the pull request and their experience

- Reason: a first-time contributor and a maintainer are different people, and maintainers merge their own colleagues' pull requests more easily. Agent pull requests are often started by people close to the project, who give the agent a task, while developer pull requests also come from outsiders. Comparing inside the same experience band keeps the comparison fair. Merged pull requests before are counted from GitHub's history, so the measure is the same for both groups and describes the person at the time of the pull request.
- Price: experience outside the project (other projects, years of work) is not measured. The bands are a choice (0, 1–9, 10 or more); the regression uses the exact number as a check. Agent pull requests whose person cannot be found are left out.

### The same projects

- Reason: projects differ in their rules and how strict they are. Comparing inside the same projects removes this difference.
- Price: only projects that already accept agent pull requests are studied; they may be friendlier to AI than other projects.

### Comparing inside each project in the test

- Reason: we chose the same projects so that both groups face the same maintainers. The test must keep this: the Cochran–Mantel–Haenszel test compares the groups inside each project and only then combines.
- Price: projects with very few pull requests add little to the answer.

### The AIDev dataset

- Reason: public, large, and already marks which pull requests come from which agent.
- Price: we depend on how it identifies agent pull requests, and it ends on 1 August 2025.

## 6. Our constraints

- **Scope:** this is a research proposal. We plan the study but do not run it in this course. The constraints below describe the study as if it were run.
- **Data:** only public data: pull requests on GitHub and the public AIDev dataset. No company code.
- **Participants:** none. We recruit no people.
- **Time:** one semester. About 5 weeks to collect data.
- **Ethics:** there are no participants, but the developers and maintainers are people. We do not keep usernames or other details that identify them, and we report only totals.
- **Known limits:** a developer may have used AI without saying so; then the developer group contains some AI code, which makes a real difference look smaller. Merged is not the same as good. The result holds for bug fixes in open-source projects that accept agent pull requests. Agents are often given an issue to work on, so agent pull requests may link an issue more often than developer pull requests; the bug-fix rule may then keep a larger part of the agent group. We report the share of pull requests with a linked issue in each group.
- **Floor 2:** the question and hypothesis passed floor 2 on 2026-11-29 (questions v28, after five rounds of fixes). After the first control meeting (2026-11-30), floor 2 v1.3 found two more gaps in v29 (run 14): the developer group defined only by what it is not (Q6), and no decision named for the answer (Q10). Fixed in v30.
- **Floor 2 again:** v30 valid on 2026-11-30 (run 16, skill v1.3). From its note, v31 says which result H1 is about (section 4 only).
- **Analysis plan:** added on 2026-11-30 (questions v29): section 4.
- **Most important goal:** A, generalization over many projects, agents and developers (group decision, 2026-11-29). Strategy: a sample study (mining pull requests).
