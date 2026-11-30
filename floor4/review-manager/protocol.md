# Review protocol — acceptance of pull requests written by AI coding agents

Version 4, 2026-11-30. Approved by the group on 2026-11-30.
Change from version 3: I5 now admits the grey literature that section 3 includes, so the two rules no longer conflict (found by floor 4 test 5, 2026-11-30). Nothing else changed.
Change from version 2 to version 3: the group replaced its research question on 2026-11-29 (from the accessibility of AI-generated web forms to the acceptance of bug-fix pull requests written by AI coding agents). The review question, the search string, the criteria and the known papers are new. The procedure (sections 5, 6, 8, 9) is unchanged. Version 1 (three questions) was approved on 2026-11-14, version 2 (accessibility) on 2026-11-28 and version 3 on 2026-11-29.
Type of review: a small systematic literature review (session 4, slide 23).
Honest note on order: Kitchenham & Charters (2007) ask for the protocol before the search, so the findings do not set the rules. A short exploratory web search on 2026-11-29 was used to choose the new research question. The papers it found are used here only to check the pilot. They do not change the criteria.

## 1. Background
Our proposal has one research question (see the research questions file): for bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less often than pull requests written by developers?
The review must show:
1. what is already known about how often pull requests from AI coding agents are accepted, compared with pull requests from developers;
2. whether any study already compared them **within one task type** (for example bug fixes) and **within the same projects**. If yes, our study is a declared replication;
3. how other studies identified agent pull requests, developer pull requests and the task type, and which other explanations they controlled (size, age, repository, reviewer). We use this for our own design;
4. whether the reason for our hypothesis holds: earlier studies report a lower merge rate for agent pull requests over all task types.

## 2. Review question and PICOC
The review question is broader than our research question, so close studies are not missed (slide 25).

| | Review question | Population | Intervention | Comparison | Outcome | Context |
|---|---|---|---|---|---|---|
| RV | What does empirical research report on the acceptance of pull requests (or other code contributions) written by AI coding tools, compared with those written by developers? | Pull requests, patches or other code contributions submitted to software projects | Written by an AI coding agent or another tool based on a large language model | Written by developers; or no comparison | Acceptance (merged, accepted or rejected) or review outcome (review decision, review comments, time to merge) | Any software project; open source on GitHub expected |

## 3. Search strategy

### Databases and search engines
| Source | Why |
|---|---|
| IEEE Xplore | Engineering and computing journals and conferences |
| ACM Digital Library | ACM journals and conferences (ICSE, FSE, MSR), close to industry |
| Google Scholar | Broad; also used for forward snowballing (who cites a paper) |
| arXiv (cs.SE) | Most studies of AI coding agents appear first as preprints. Marked "preprint" in every table |

Check which databases the college library gives access to before the search.

### Search string
One column per PICOC element. OR inside a column, AND between columns. A phrase of several words is searched as an exact phrase.

**RV**
| AI tool | Code contribution | Acceptance |
|---|---|---|
| "coding agent" | "pull request" | merged |
| "AI agent" | "pull requests" | acceptance |
| agentic | "code contribution" | accepted |
| "large language model" | patch | "code review" |
| Copilot | | |

`("coding agent" OR "AI agent" OR agentic OR "large language model" OR Copilot) AND ("pull request" OR "pull requests" OR "code contribution" OR patch) AND (merged OR acceptance OR accepted OR "code review")`

### Pilot (before the real search)
Run the string in one database. Before the pilot, each member writes down one or two papers they already know.
If a known paper is missing from the results, add the missing synonym or narrow the string.

Papers we already know (from a web search on 2026-11-29, not yet verified). The pilot must find them:
- Watanabe et al., "On the Use of Agentic Coding: An Empirical Study of Pull Requests on GitHub", arXiv:2509.14745 (reported as accepted at TOSEM).
- Li et al., the AIDev dataset of pull requests by AI coding agents: arXiv:2507.15003 (2025) and "AIDev: Studying AI Coding Agents on GitHub", arXiv:2602.09185 (2026).
- Yoshioka et al. (MSR 2026), a study of merge outcomes of agentic and human pull requests, arXiv:2601.18749.
Synonyms for the pilot (from floor 4 test 8, 2026-11-29: the web search found the AIDev papers and Yoshioka et al. only by targeted searches): if the pilot in a real database also misses them, add "AI teammate", "Claude Code", "Codex", "Devin" and "Cursor" to the first column, and "merge rate" and "rejected" to the third, and run the pilot again.
Record the final string and the date here.

### Snowballing
After the database search: backward (reference lists) and forward (who cites the paper, in Google Scholar) from every included paper (Wohlin 2014). A new paper goes through the same criteria. Stop when a full round, backward and forward, adds no new paper.

### Grey literature
Decided with the seven questions of Garousi et al. (2019, Table 4). One or more "yes" suggests including grey literature.
- RV: yes. The field changes very fast, and the companies that make the agents publish reports and blog posts about pull request acceptance. Include grey literature: reports and blog posts by the tool makers and by known open-source organizations. Each grey source is checked for: who wrote it, the method, the date, and objectivity. A tool maker reporting on its own tool is marked "not independent".

### Search log (one row per search)
| Date | Database | Exact string | Filters (years, language) | Number of results | Who ran it |
|---|---|---|---|---|---|

Save all results before screening.

## 4. Selection criteria
Every criterion is a yes/no question. A paper that fails an inclusion criterion is excluded with that code (for example "exclude, I4"); a paper that meets an exclusion criterion is excluded with the E code.

| Code | Inclusion criterion |
|---|---|
| I1 | Empirical study that reports data (experiment, survey, case study, mining study, benchmark). |
| I2 | The code was written by an AI tool based on a large language model (including AI coding agents). |
| I3 | The material is pull requests, patches or other code contributions submitted to a software project, or the participants review such contributions. |
| I4 | Reports at least one outcome named in the PICOC table: acceptance (merged, accepted or rejected) or a review outcome. |
| I5 | Published from 2021 on, in English. Peer-reviewed paper; arXiv preprint marked "preprint"; or grey literature of the kinds named in section 3 (a report or blog post by a tool maker or a known open-source organization), marked "grey" and checked as section 3 says. Any other grey source, for example a personal blog, fails I5. |

| Code | Exclusion criterion |
|---|---|
| E1 | Opinion paper, editorial or position paper with no data. |
| E2 | The tool is not based on a large language model (for example, a rule-based bot or linter). |
| E3 | The same study published twice: keep the fuller version only. |
| E4 | The full text cannot be obtained. |
| E5 | Fewer than 4 pages (abstract, poster), unless it is the only report of a study. |

Scope rules:
- **Secondary studies** (systematic reviews, mapping or scoping studies): not included studies. Listed as background and used for snowballing.
- **Dataset papers** (for example AIDev): included if they report an acceptance outcome (I4). If they only describe the data, they are listed as background, as a possible data source.
- **Studies of code suggestions inside the editor** (a developer accepts or rejects a completion, with no pull request): excluded by I3. They are about a different kind of acceptance.

Background list (not included studies): secondary studies, and dataset papers without an acceptance outcome.

## 5. Selection procedure
1. Remove duplicates.
2. Title and abstract: when in doubt, keep.
3. Full text: decide by the criteria. Record the reason and the criterion code for every excluded paper.
4. Calibration first: two members screen the same 10 papers independently, then discuss every disagreement. Many disagreements mean a criterion is unclear: fix it here, before screening the rest.
5. Compare our own screening of a sample with the decisions of floor 4 (session 4, slide 32).

## 6. Quality assessment
The same three questions for every included paper: Is the research question defined? Does the method fit the question? Are the limitations reported?

## 7. Data extraction
One row per paper: paper · research question · strategy (the eight strategies, session 3) · data (agents, projects, period, number of pull requests) · how agent and developer pull requests were identified · task type (all mixed, or compared within one type) · same projects or not · acceptance per group · other explanations controlled (size, age, repository, reviewer) · limitation (built-in or accidental).

## 8. Synthesis
Group the rows by strategy and finding into three groups: what is known, where studies disagree, what is missing. The gap is claimed from the table, and every claim about a gap is checked against real papers. The key cell for our proposal: has any study compared agents and developers within bug fixes and within the same projects?

## 9. Verification of every source
Before any source enters the proposal: search the exact title, compare authors, year and venue, open the DOI, and find the claim in the paper itself. Status: verified, partly verified or not found. A source that is not verified does not enter the proposal.

## 10. Dissemination and schedule
The review becomes the literature chapter of the proposal. Pilot and final strings: week 1. Search and screening: weeks 2–3. Extraction, synthesis and verification: week 4. Presented at the first control meeting (after session 6).
