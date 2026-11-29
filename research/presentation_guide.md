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

| Part | Who | Time |
|---|---|---|
| The problem and the question | ______ | 3 min |
| Hypothesis and strategy | ______ | 3 min |
| The agent and one test that failed | ______ | 5 min |
| The unseen case, live | ______ | — |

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
| 2 | Has someone already studied this? | Yes, several studies (2025–2026) found agent pull requests merged less often, e.g. Watanabe et al.: 83.8% vs 91.0%. What we add: the same task type (bug fixes) and the same projects. So our study is partly a replication, and we say so. *(check: floor 4 reads the full papers)* |
| 3 | Why only one question? | You asked for one ("I did not ask for more than one"). |
| 4 | Why bug fixes? | The task type changes the merge rate a lot (one study: documentation 82.1%, new features 66.1%), so mixing tasks is unfair. A bug fix has a clear goal, so both groups do comparable work. Price: the result holds for bug fixes only. *(check)* |
| 5 | Is this research or development? | Research. We build nothing. We compare existing pull requests to answer a question whose answer is not known. |

### Every word defined
| # | He may ask | Our answer |
|---|---|---|
| 6 | What is "merged"? And the share merged? | GitHub shows the pull request as "merged": its changes were added to the project. Share merged = merged ÷ (merged + closed). Open pull requests are not counted. |
| 7 | How do you know an agent wrote it? | We take agent pull requests from the public AIDev dataset, which marks them by the agent's account or signature. We check how it does this in the measurement floor. |
| 8 | How do you know a developer did not use AI? | We cannot be sure. If some did, the developer group contains AI code, so a real difference looks smaller, not bigger. We say this as a limitation. |
| 9 | What is a bug-fix pull request? | By a rule written before we collect data: linked to an issue labelled "bug", or a title starting with "fix". Two of us check a random sample by hand and report how often we agree. |

### The hypothesis
| # | He may ask | Our answer |
|---|---|---|
| 10 | Why do you expect a lower share? | The earlier studies found it over all task types. We expect it for bug fixes too. |
| 11 | What would refute H1? | The same share merged, or a higher one, for agent pull requests. That would mean the earlier gap came from the task mix, which is also a result. |
| 12 | Does "merged" mean "good code"? | No. Maintainers close pull requests for many reasons (another fix came first, the project changed direction). We measure acceptance, not quality, and say so. |
| 13 | Can you say AI causes it? | No. Nothing is assigned at random, so we claim a difference, not a cause. We say "merged less often", never "agents write worse code". |

### Strategy
| # | He may ask | Our answer |
|---|---|---|
| 14 | Which strategy, and what is its price? | A sample study: mining pull requests from many GitHub projects. Gain: many projects and real decisions (goal A). Price: no control, so no cause (goal B low). |
| 15 | What else could explain a difference? | Size of the change, how hard the bug is, who gives the agent its task, how friendly the project is to AI. We remove project differences by comparing inside the same projects, and task differences by taking bug fixes only. |

### The agent
| # | He may ask | Our answer |
|---|---|---|
| 16 | Who is your agent? | A research agent that helps plan empirical research in software engineering. It does the technical work; the researcher chooses and is responsible for every claim, number and source. |
| 17 | When rules conflict, which wins? | Integrity, then accuracy, then transparency, then usefulness, then style. Like your secret agent: without an order, when it fails we do not know why. |
| 18 | How did you test the constitution? | Like acceptance testing in software engineering. Each test tries to make the agent **fail on one rule**, and says in advance what failure looks like. If it fails, our rule was unclear: we test ourselves, not the agent. 29 tests cover every rule. |
| 19 | Show me a test that failed and what you fixed. | Floor 2 rejected our own question: the population and context were only in the definitions, not in the question. We put them in the question, and the next check passed. **[add our floor 1 example: which test failed, which rule we sharpened]** |
| 20 | Is the agent general or only for your study? | General. The constitution and skills never mention our topic. Our study is in one file that we paste into a chat. |

---

## 4. Comprehension questions (the topics he named)

| # | Topic | Short answer |
|---|---|---|
| 21 | Induction vs deduction | Deduction: theory → hypotheses → data (preferred in the course). Induction: observations → a general pattern. |
| 22 | A good research question | About a relationship between two or more variables; unambiguous; empirically testable; states population and context. |
| 23 | A good hypothesis and H0 | A statement with the nature and direction of the relationship, falsifiable, one line. H0: no relationship or no difference. Research tries to reject H0. |
| 24 | Associative vs causal hypothesis | Associative: the variables go together. Causal: needs manipulation, a comparison group and random assignment. |
| 25 | Whetten's building blocks of theory | What, how, why, and who/where/when. |
| 26 | The ABC framework | Three goals that cannot all be maximized: A generalizability, B precision, C realism. Eight strategies; each gains on one goal and pays on the others. |
| 27 | Built-in vs accidental limitation | Built-in: the price of the strategy itself. Accidental: a fixable flaw in how it is done. Never criticize a strategy for what it does not promise. |

---

## 5. The unseen case

New chat in the `agent` project → paste his case with one line naming the floor ("Floor 2: check this question") →
point out aloud the floor name, problem first, source tags, no flattery → **then judge the answer ourselves**. If the
agent makes a mistake, name the rule it broke and how we would sharpen it.

---

## 6. Never say
- "Everyone knows what X is." → Define it.
- "We just chose it." → Give the reason and the price.
- "AI causes / improves / harms." → "Has more / fewer problems."
- A number or a paper we have not checked.
