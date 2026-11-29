# Our research question

## The research problem

| | |
|---|---|
| What bothers us | AI coding agents now write code and open pull requests on GitHub by themselves. The maintainers of a project must read each pull request and decide: merge it or close it. If agent pull requests are closed more often, the maintainers spend time on code that is thrown away, and the agents are less useful than they look. |
| What is already known | Several studies found that pull requests written by AI coding agents are merged less often than pull requests written by developers. For example, Watanabe et al. (arXiv 2509.14745, accepted at TOSEM) found 83.8% merged for Claude Code pull requests and 91.0% for developer pull requests. A public dataset, AIDev (Li et al. 2025, arXiv 2507.15003), holds about 456,000 pull requests written by five agents. One study found that the type of task changes the merge rate a lot (documentation 82.1%, new features 66.1%). [found by search; only search snippets were read; floor 4 checks the full papers] |
| What is not known | Whether agent pull requests are still merged less often when the task is the same (bug fixes only) and the projects are the same. If agents mostly get easy tasks, or mostly hard ones, a comparison that mixes tasks can hide or create a difference. [our inference; floor 4 checks whether a study already compared within one task type] |
| Type of study | Partly a replication of the earlier comparisons, with two controls added: the same task type and the same projects. This is a research proposal: we plan the study, we do not run it in this course. |

## The research question and hypotheses

| | Text |
|---|---|
| Research question | For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers? |
| The question in simple words | When a computer program (AI) sends a fix for a bug to a project, do the project owners accept it less often than a fix sent by a person? |
| Hypothesis (H1) | For bug-fix pull requests in the same GitHub projects, the share of pull requests that are merged is lower for pull requests written by AI coding agents than for pull requests written by developers. |
| Null hypothesis (H0) | For bug-fix pull requests in the same GitHub projects, the share of pull requests that are merged is not lower for pull requests written by AI coding agents than for pull requests written by developers. |
| Why we expect a lower share | The earlier studies found a lower merge rate for agent pull requests, over all task types. We expect the same for bug fixes. [based on search snippets; floor 4 checks the full papers] |
| What could make us wrong | If the earlier gap came only from the task mix (for example, agents getting more new-feature tasks, which are merged less often), the gap may disappear when we compare bug fixes only. That would also be a useful result. |

## Definitions

| Term | Definition |
|---|---|
| Pull request | A request, on GitHub, to add a set of code changes to a project. The project's maintainers either merge it or close it without merging. |
| Merged | GitHub shows the pull request as "merged": its changes were added to the project. |
| Share merged | The number of merged pull requests divided by the number of pull requests that were merged or closed. Pull requests that are still open are not counted. |
| AI coding agent | A tool that gets a task in normal language, writes the code and opens the pull request by itself (for example OpenAI Codex, Devin, GitHub Copilot coding agent, Cursor, Claude Code). We list the agents and the period before we collect data. |
| Pull request written by an AI coding agent | A pull request that the AIDev dataset marks as written by one of these agents (the dataset uses the agent's account or its signature in the pull request). [how AIDev identifies them: to verify in the measurement floor] |
| Pull request written by a developer | A pull request opened by a person's account in the same projects and the same period, with no sign of an agent. A developer may still have used AI without saying so (see Known limits). |
| Bug-fix pull request | A pull request whose purpose is to fix a bug, by a rule written before we collect data (for example: it is linked to an issue labelled "bug", or its title starts with "fix"). Two of us check a random sample by hand, and we report how often we agree. |
| Same projects | Only projects that have both agent and developer bug-fix pull requests in the period are included, so both groups face the same maintainers and rules. |
| Period | Pull requests opened in one period fixed before we collect data. |

## Reasons for our choices

| Choice | Reason | Price |
|---|---|---|
| Pull requests on GitHub | Public, and GitHub records the maintainers' decision (merged or not) for every pull request. Agent pull requests can be identified, because the earlier studies and the AIDev dataset already did it. | Only open-source projects on GitHub; company projects may decide differently. |
| Merged or not as the measure | It is the project's own decision, recorded by GitHub, and it is a simple yes/no. | Merged does not mean good code, and closed does not mean bad code: maintainers close pull requests for many reasons (another fix came first, the project changed direction). |
| Bug fixes only | The task type changes the merge rate a lot, so comparing one type is fairer. A bug fix has a clear goal (the bug is gone or not), so the two groups do comparable work. | The result holds for bug fixes only, not for new features or documentation. |
| The same projects | Projects differ in their rules and how strict they are. Comparing inside the same projects removes this difference. | Only projects that already accept agent pull requests are studied; they may be friendlier to AI than other projects. |
| The AIDev dataset | Public, large, and already marks which pull requests come from which agent. | We depend on how it identifies agent pull requests, and it ends at its collection date. |

## Our constraints

| Area | Constraint |
|---|---|
| Scope | This is a research proposal. We plan the study but do not run it in this course. The constraints below describe the study as if it were run. |
| Data | Only public data: pull requests on GitHub and the public AIDev dataset. No company code. |
| Participants | None. We recruit no people. |
| Time | One semester. About 5 weeks to collect data. |
| Ethics | There are no participants, but the developers and maintainers are people. We do not keep usernames or other details that identify them, and we report only totals. |
| Known limits | A developer may have used AI without saying so; then the developer group contains some AI code, which makes a real difference look smaller. Merged is not the same as good. The result holds for bug fixes in open-source projects that accept agent pull requests. |
| Floor 2 | Not checked yet (new question, questions v23). |
| Most important goal | We have not decided. Explain what each strategy gains and pays for this question. |
