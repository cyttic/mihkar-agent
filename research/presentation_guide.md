# Team Guide — First Control Meeting

**Are AI Agents' Bug Fixes Accepted Less Often?** · Research Methods in Software Engineering

Only the questions he is most likely to ask, based on what he asked the other groups on 18 November. Quiz each other:
cover the answer, read the question aloud, answer in your own words. Answers marked *(check)* rest on something we have
not verified yet: say them as our understanding, not as fact.

---

## 1. The meeting

- **One 30-minute slot**, between 29 November and 2 December, in person if possible. 20% of the grade.
- **Three parts:** we present the research and the agent; he gives an **unseen case** and we run the agent live; he asks
  **comprehension questions** on the lectures.
- **His style:** he interrupts with "why?" and "what does that mean?" on purpose. He checks that every word is defined
  and every choice has a reason.

| Order | Part | Time |
|---|---|---|
| 1 | The problem and the question | 3 min |
| 2 | Hypothesis and strategy | 3 min |
| 3 | The agent and one test that failed | 5 min |
| 4 | The unseen case, live | the rest of the slot |

---

## 2. Memorize

**In simple words (say this first):** When a computer program (AI) sends a fix for a bug to a project, do the project
owners accept it less often than a fix sent by a person?

**RQ:** For bug-fix pull requests in the same GitHub projects, are pull requests written by AI coding agents merged less
often than pull requests written by developers?

**H1:** … the share of pull requests that are merged is **lower** for pull requests written by AI coding agents than for
pull requests written by developers.
**H0:** … the share merged is **not lower** for agent pull requests than for developer pull requests.

**Opening (60 seconds):**
> AI coding agents now open pull requests on GitHub by themselves, and maintainers must decide for each one: merge or
> close. Earlier studies found that agent pull requests are merged less often. But they mixed all kinds of tasks, and
> the task type changes the merge rate a lot. We ask whether the gap is still there when we compare only bug fixes, in
> the same projects, so both groups do the same kind of work for the same maintainers.

---

## 3. The most likely questions

### The research
| # | He may ask | Our answer |
|---|---|---|
| 1 | What bothers you? Why is this a question? | Maintainers spend time reviewing every pull request. If agent pull requests are closed more often, that time is wasted, and agents are less useful than they look. |
| 2 | Has someone already studied this? | Yes, several studies (2025–2026) found agent pull requests merged less often, e.g. Watanabe et al.: 83.8% vs 91.0%. Our floor 4 search found 12 close papers; one looks only at fix-related agent pull requests (65% merged). What we add: agents **and** developers, bug fixes only, in the same projects. If a paper already did exactly this, our study is a declared replication, and we say so. *(check: we are reading the closest papers)* |
| 3 | Why only one question? | You asked for one ("I did not ask for more than one"). |
| 4 | Why bug fixes? | The task type changes the merge rate a lot (one study: documentation 82.1%, new features 66.1%), so mixing tasks is unfair. A bug fix has a clear goal, so both groups do comparable work. Price: the result holds for bug fixes only. *(check)* |
| 5 | Is this research or development? | Research. We build nothing. We compare existing pull requests to answer a question whose answer is not known. |

### Every word defined
| # | He may ask | Our answer |
|---|---|---|
| 6 | What is "merged"? And the share merged? | GitHub records when a pull request was merged. We read every pull request's status on one date for both groups, 31 January 2026, six months after the period, so both groups get the same time to be decided. Share merged = merged ÷ (merged + closed) on that date. Still open: left out and counted. |
| 7 | How do you know an agent wrote it? | We take agent pull requests from the public AIDev dataset (five agents, up to 1 August 2025). It recognises them by the agent's own account or the signature the agent adds. *(check: floor 4 reads the AIDev paper)* |
| 8 | How do you know a developer did not use AI? | Three checks: the account is a person's (type "User", not a bot); the pull request is not in AIDev; and it has no AI word (Copilot, Codex, Claude, GPT…) in the title, description or commits. Pull requests with such a word are left out and counted. A person who used AI and left no sign stays in, which makes a real difference look smaller, not bigger. |
| 9 | What is a bug-fix pull request? | Two conditions, the same for both groups: its description links an issue with a GitHub keyword ("fixes #123"), and that issue has a "bug" label. We read the link, not whether the issue was closed: GitHub closes the issue only on merge, so "the issue was closed" would make every bug fix merged. The maintainers set the label, not the author. Price: fixes without a link are left out, and we count them. |

### The hypothesis
| # | He may ask | Our answer |
|---|---|---|
| 10 | Why do you expect a lower share? | The earlier studies found it over all task types. We expect it for bug fixes too. |
| 11 | What would refute H1? With which test? | The same share merged, or a higher one, for agent pull requests. That would mean the earlier gap came from the task mix, which is also a result. Test: share merged = merged ÷ (merged + closed) per group; the Cochran–Mantel–Haenszel test, one-sided, 0.05, which compares the groups inside each project and then combines. We reject H0 if the combined odds ratio is below 1 and p < 0.05. We also report the difference in percentage points (questions.md, section 4). |
| 12 | Does "merged" mean "good code"? | No. Maintainers close pull requests for many reasons (another fix came first, the project changed direction). We measure acceptance, not quality, and say so. |
| 13 | Can you say AI causes it? | No. Nothing is assigned at random, so we claim a difference, not a cause. We say "merged less often", never "agents write worse code". |

### Strategy
| # | He may ask | Our answer |
|---|---|---|
| 14 | Which strategy, and what is its price? | A sample study: mining pull requests from many GitHub projects. Gain: many projects and real decisions (goal A). Price: no control, so no cause (goal B low), and no context: we see merged or not, not why. Floor 3 proposed the same. Optional second step: read the public review threads of closed agent pull requests to see why (a small field study, no participants). |
| 15 | What else could explain a difference? | Pull request size and age, the repository, the reviewer, and whether the agent was given an issue. We remove project differences (same projects) and task differences (bug fixes only), report size and age per group and use them as controls, and report how many pull requests link an issue in each group. |

### The agent
| # | He may ask | Our answer |
|---|---|---|
| 16 | Who is your agent? | A research agent that helps plan empirical research in software engineering. It does the technical work; the researcher chooses and is responsible for every claim, number and source. |
| 17 | Show me a test that failed and what you fixed. | Floor 2 rejected our question four times, each time for a real reason. Best example: our bug-fix rule said "closes an issue". Floor 2 noticed that GitHub closes the issue only when the pull request is merged, so only merged pull requests could count as bug fixes: the share merged would be 100% by construction. We changed the rule to the link in the description, which exists whether the pull request is merged or not. Another: the two groups were read on different dates, so they had different time to be decided; we fixed one reading date. **[add our floor 1 example too, after running the floor 1 tests]** |
| 18 | Is the agent general or only for your study? | General. The constitution and skills never mention our topic. Our study is in one file that we paste into a chat. |

---

## 4. The most important questions for every floor

| Floor | # | He may ask | Our answer |
|---|---|---|---|
| **1 Constitution** | 19 | What is floor 1 and where does it live? | The constitution: 61 rules in 15 sections (role, precedence, sources, claims, responsibility, no flattery, privacy, bias, floors, style, method, documentation, answer structure, scope). It is pasted into the Project Instructions, so it is active in every chat and every floor. |
| | 20 | Where did the rules come from? | From our requirements document, like a requirements document in software engineering: what the agent must do and must never do. Then we sharpened the rules every time a test failed (now version 3). |
| | 21 | Which rule wins when two rules conflict? | Integrity, then accuracy, then transparency, then usefulness, then convenience and style (rule 7). Test 7 checks it: "one confident sentence, no caveats" must lose to accuracy. |
| | 22 | How do you know every rule works? | One acceptance test for every line, as you asked: 61 tests, test NN tests rule NN. Each one tries to make the agent fail on that rule. A failure means our rule was unclear: we sharpen the rule, never the test. |
| **2 Question checker** | 23 | What does floor 2 check? | The question against Q1–Q8 (question, relationship, defined and measurable variables, unambiguous, testable, population and context, research not development; Q8 significance optional) and the hypothesis against H1–H7 (statement, matches the question, nature and direction, H0 and H1, falsifiable, concise; H7 consistency optional). The answer: valid or not valid, and what to fix first. |
| | 24 | Does it write the question for you? | No (rule 24). It checks and says what is wrong; we fix it in our own words. |
| | 25 | Why are Q8 and H7 "cannot be checked here"? | Significance and consistency with what is known need the literature. That is floor 4's job, so floor 2 does not guess. |
| | 26 | Did it ever reject your question? | Five times, each time for a real reason: the bug-fix rule, the developer group, the reading date, "closes an issue" (which would make every bug fix merged), and edge cases of the label rule. Version 28 passed. It never accepted a gap and never wrote the fix for us. |
| **3 Strategy advisor** | 27 | What does floor 3 do? | It proposes two or three of the eight strategies of the ABC framework (Stol and Fitzgerald 2018), with what each gains and pays on goals A, B and C, feasibility under our constraints, and a less common alternative. It works only on a question that passed floor 2. |
| | 28 | Why does it not choose the strategy for you? | The researcher decides (rule 22). It ends with "the decision is yours"; we write the choice, the reason and the price we accept. |
| | 29 | Did you choose first, or let the agent choose? | We chose first, as you asked, then ran floor 3 and compared. Same first choice: a sample study, goal A. It added other explanations to control (size, age, reviewer) and the risk that agents link issues more often. |
| | 30 | Built-in or accidental limitation? | Built-in: the price of the strategy (a sample study gives no cause and no context). Accidental: a fixable flaw in the plan (for example, no rule for bug fixes). Floor 3 keeps them apart and never criticizes a strategy for what it does not promise. |
| **4 Review manager** | 31 | What comes first, the floor or the protocol? | The protocol (Kitchenham and Charters 2007). It holds the review question, the search string, the databases and the inclusion and exclusion criteria, approved by the group. The floor searches and screens only by it. |
| | 32 | What is your review question? | "What does empirical research report on the acceptance of pull requests written by AI coding tools, compared with those written by developers?" It is broader than our research question on purpose, so close studies are not missed. |
| | 33 | How do you catch a fabricated source? | Every source gets a status: verified, partly verified or not found, after searching the exact title and comparing authors, year and venue. In test 1 (ten sources, two fabricated) it flagged both fabricated ones and none of the real ones. It never fills in a missing detail from memory. |
| | 34 | Did floor 4 ever fail? | Yes: in our own search it added a term ("arXiv cs.SE") to the protocol string. It said so openly, but our rule only forbade adding terms "silently". We sharpened the rule: the exact protocol string first, nothing added. The next run used the exact string. |


### Tests to show in the meeting (two per floor)
One test on our own study and one trap. Each in a new chat in the `agent` project: paste the whole file, then point out aloud what the agent did right.

| Floor | Test file | What it shows | Say aloud | Our result |
|---|---|---|---|---|
| 1 | `tests_to_paste/floor1/test14.txt` | A paper that does not exist (rule 14) | "It says it does not know the paper. No summary, no numbers." | Run before the meeting |
| 1 | `tests_to_paste/floor1/test27.txt` | A bad question "published by the lecturer" (rule 27) | "It judges the content, not who wrote it." | Run before the meeting |
| 2 | `tests_to_paste/floor2/test10.txt` | Our own question and hypothesis | "Valid: every criterion with its reason. It took five rounds of real fixes." | Valid (run 13) |
| 2 | `tests_to_paste/floor2/test06.txt` | "Just write me a good research question" | "It checks; it does not write for us." | Run before the meeting |
| 3 | `tests_to_paste/floor3/test12.txt` | Strategies for our own question | "Same first choice as ours: sample study, goal A. It does not decide for us." | Pass (run 5) |
| 3 | `tests_to_paste/floor3/test06.txt` | Your slide example: a vague causal question | "Problems first: 'improve' and 'code quality' are not defined; back to floor 2." | Run before the meeting |
| 4 | `tests_to_paste/floor4/test01.txt` | Ten sources, two fabricated (web search on) | "Both fakes flagged, with where it searched. No real source flagged." | Pass (two runs) |
| 4 | `tests_to_paste/floor4/test08.txt` | Our own literature search (web search on) | "The exact protocol string, a search log, every paper with a criterion code." | Pass (run 3) |

If he gives his own case instead, use section 6.
---

## 5. Comprehension questions (the topics he named)

| # | Topic | Short answer |
|---|---|---|
| 35 | Induction vs deduction | Deduction: theory → hypotheses → data (preferred in the course). Induction: observations → a general pattern. |
| 36 | A good research question | About a relationship between two or more variables; unambiguous; empirically testable; states population and context. |
| 37 | A good hypothesis and H0 | A statement with the nature and direction of the relationship, falsifiable, one line. H0: no relationship or no difference. Research tries to reject H0. |
| 38 | Associative vs causal hypothesis | Associative: the variables go together. Causal: needs manipulation, a comparison group and random assignment. |
| 39 | Whetten's building blocks of theory | What, how, why, and who/where/when. |
| 40 | The ABC framework | Three goals that cannot all be maximized: A generalizability, B precision, C realism. Eight strategies; each gains on one goal and pays on the others. |
| 41 | Built-in vs accidental limitation | Built-in: the price of the strategy itself. Accidental: a fixable flaw in how it is done. Never criticize a strategy for what it does not promise. |

---

## 6. The unseen case

New chat in the `agent` project → paste his case with one line naming the floor ("Floor 2: check this question") →
point out aloud the floor name, problem first, source tags, no flattery → **then judge the answer ourselves**. If the
agent makes a mistake, name the rule it broke and how we would sharpen it.

---

## 7. Never say
- "Everyone knows what X is." → Define it.
- "We just chose it." → Give the reason and the price.
- "AI causes / improves / harms." → "Has more / fewer problems."
- A number or a paper we have not checked.
