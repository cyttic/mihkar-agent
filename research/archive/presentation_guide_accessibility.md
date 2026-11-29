# Team Guide — First Control Meeting

**Accessibility of AI-Generated Web Forms** · Research Methods in Software Engineering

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

**RQ:** For one registration form, do versions made by AI coding tools have a different number of accessibility problems than versions made by developers before AI coding tools were available?

**In simple words (say this first, then the RQ):** When a computer program (AI) builds a registration form on a website, does it make more or fewer mistakes that stop people with disabilities from using it, than people who built the same form before these programs existed?

**H1:** For this registration form, versions made by AI coding tools have more accessibility problems on average than versions made by developers before AI coding tools were available.
**H0:** … versions made by AI coding tools **do not have more** accessibility problems on average than versions made by
developers before AI coding tools were available.

Details are in the definitions, not in the question: "one registration form" = the Frontend Mentor task "Intro component with
sign up form"; "before AI coding tools were available" = before 21 June 2022 (GitHub Copilot open to all).

**Opening (60 seconds):**
> AI tools now write a large part of web code. Web forms are where people with disabilities are blocked
> most often: a field without a label, or an error a screen reader cannot announce, stops the whole task, and the team
> may not notice. One recent study compared AI and human web code and found mixed results. We ask whether, for one
> registration form, the versions made by AI tools have more accessibility problems than the versions many developers built from
> the same task before AI tools existed.

---

## 3. The most likely questions

### The research
| # | He may ask | Our answer |
|---|---|---|
| 1 | What bothers you? Why is this a question? | Inaccessible forms block people with disabilities from signing up or paying. If AI makes forms less accessible, the harm spreads with every generated form, and nobody in the team sees it. |
| 2 | Has someone already studied this? | Partly. Suh et al. (2025, arXiv preprint) compared AI and human web code: AI was better on simple features (contrast, alternative text) and weaker on ARIA. What is new in ours is the comparison group: many developers who built exactly the same form from the same task, before AI. If a study already did exactly this, ours is a declared replication. |
| 3 | Why only one question? | The floor 2 assignment asked for three, to build and test the checker, and all three passed. For the project you said "one, I did not ask for more than one". |
| 4 | Why web? | We study accessibility, so we need user-interface code. The web has one agreed, numbered set of rules (WCAG) and automatic checkers that turn "accessible" into a number. It also has public solutions to one identical task from before AI. Price: our result does not cover mobile or desktop apps. |
| 5 | Is this research or development? | Research. We build nothing. We compare two groups of code to answer a question whose answer is not known. |

### Every word defined
| # | He may ask | Our answer |
|---|---|---|
| 6 | What is an accessibility problem? | A place where a version breaks a WCAG 2.1 rule of level A or AA, as found by the axe-core checker (fixed version and rule set; axe-core calls it a "violation"). Each broken rule on each element counts once. We check each version twice: when it first opens, and after pressing "submit" with empty fields, so the error messages appear. |
| 7 | Who is a "developer"? | Anyone who published a solution to the challenge on GitHub. This includes learners, and we say so. We do not claim "professional developers". |
| 8 | Why 21 June 2022? | GitHub Copilot became available to all developers that day. The date we use is the repository creation date recorded by GitHub, because authors can change commit dates. A stricter check uses only solutions from before June 2021. |
| 9 | Why axe-core? Why WCAG 2.1? | axe-core: open source, widely used, its rules are tagged by WCAG criterion, and it is repeatable *(check)*. Price: it finds only part of the problems. WCAG 2.1: the developer forms were written before WCAG 2.2 existed, so a later standard would be unfair to them. |
| 9a | Your question does not say which form or which date. | On purpose, to keep it short and readable. Every term in it is defined: "one registration form" is one named Frontend Mentor task; "before AI coding tools were available" is before 21 June 2022. |

### The hypothesis
| # | He may ask | Our answer |
|---|---|---|
| 10 | Why do you expect more problems? | The closest study found AI weaker on ARIA, and forms use ARIA for error messages that a screen reader reads aloud and for fields marked "required" or "wrong". It is our inference from one study, and our review checks it. |
| 11 | The question says "different", H1 says "more". Why? | On purpose. The question stays neutral and does not assume its answer; the expected direction belongs in the hypothesis. |
| 12 | What would refute H1? | The same number of problems or fewer in the AI versions. |
| 13 | Can you say AI causes it? | No. The groups are not assigned at random, so we claim a difference, not a cause. We say "has more problems", never "AI causes" or "AI harms". |

### Strategy
| # | He may ask | Our answer |
|---|---|---|
| 14 | Which strategy, and what is its price? | A combination: a sample study of existing developer solutions (goal A, many real authors) plus controlled generation of the AI versions, a laboratory experiment with tools as actors (goal B, precision). Price: low realism, and the comparison is observational. |
| 15 | What else could explain a difference? | Who chooses to publish, learners among the authors, the time period, and the prompts we choose. We fix prompts and versions in advance, take one solution per author, and set the rules for dropping solutions before we collect. |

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
