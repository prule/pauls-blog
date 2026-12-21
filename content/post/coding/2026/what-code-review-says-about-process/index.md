---
title: "Tests Couldn't Tell My Processes Apart. Code Review Could"
date: 2026-12-21T22:20:00+11:00
publishDate: 2026-12-21
draft: false
layout: "post"
tags: ["agents", "claude-code", "evals", "code-review", "claude.md", "process", "ai-assisted-coding"]
categories: ["coding"]
description: "Two agent builds of a star schema library both passed all 95 hidden tests. Code review found 7 serious faults in the one with no process and 2 in the one with a six-step CLAUDE.md process, and neither passed review first time."
author: "Paul"
---

**A six-step process in `CLAUDE.md` cut the serious faults from 7 to 2, at twice the time and cost. Neither build passed code review first time.** Both passed every one of 95 hidden tests, so the tests couldn't tell them apart. Code review could.

| | No process | Short process |
|---|---|---|
| Hidden tests passed, after every item | 95 of 95 | 95 of 95 |
| Time / cost to build | 49 min / $17.30 | 99 min / $29.76 |
| Serious faults found by the two reviewers | **7** | **2** |
| The first build's 9 serious faults still there | 9 | 3 |
| Lines of main code / test code | 2,900 / 2,534 | 3,712 / 3,909 |
| Commits | 7 | 32 |
| Passed review first time | No | No |

That's one build of each. It's a signal, not a result. The caveats are at the end, and they matter.

## Why a new project

My earlier experiments built [math-api]( {{< ref "post/coding/2026/math-api-experiments-summary/" >}} ), a small calculator API, many times. Every build passed 100% of its hidden tests, whatever the process. You can't rank processes with a test that everything passes.

So I started something harder: a configurable star schema library in Kotlin, with a REST service on top. You describe Dimensions, Facts and Measures in YAML or JSON. You import folders of CSV files into PostgreSQL. Then you ask questions like "revenue by month by store", including stock balances and calculated Metrics. Claude drafted the documents and I made the decisions. Before any code, it had:

- a short PRD, with no technology in it;
- a domain model with 27 numbered business rules, most with a worked answer;
- exact file formats and an OpenAPI contract;
- seven design decisions (ADRs);
- a backlog of seven items, each with done-when checks.

## How it's run

{{< mermaid >}}
flowchart LR
  D[Documents] --> S1[Item 1<br/>fresh session]
  S1 -->|repo| S2[Item 2]
  S2 -->|...| S7[Item 7]
  S1 & S2 & S7 -.-> H[95 hidden tests<br/>over REST]
  S7 --> R1[Claude Code<br/>/code-review]
  S7 --> R2[Matt Pocock's<br/>code-review]
  R1 & R2 --> V[Every finding checked<br/>on the running service]
{{< /mermaid >}}

- **Headless Claude Code** (`claude -p`, Opus) in a clean environment. Only the project's own settings load. Workspaces live outside my home folder, because Claude Code also reads `CLAUDE.md` from parent folders. That was found the hard way, when a "no process" build quoted my personal instructions back.
- **One fresh session per backlog item.** Each one continues the repo the last one left.
- **A hidden black-box suite**: 95 checks over the REST API, run after every item, with a throwaway PostgreSQL each time. Claude wrote it and proved it against a reference service and 39 deliberate faults, such as averaging averages or sorting months by name. Each fault is caught.
- **Each build's code is kept on a permanent branch**, so any two builds can be compared.

## The tests passed everything

The no-process build passed all 95 checks after every item. It had only the documents and a `CLAUDE.md` listing them. The likely reason is the preparation: numbered rules with worked answers leave little to guess. That guess isn't tested yet.

Then Claude, in the session that wrote the documents and the tests, reviewed the code and tried each suspicion against the running service. It had serious faults that the suite never touched:

- 9 of 10 new Schemas saved at the same time failed with a `500`.
- A 1-million-row file (33 MB) ran out of memory with 512 MB, and the Import stayed "running" until a restart.
- A stock balance by day took 28 seconds for 730,000 rows.
- A Query could return an empty answer while its Schema was being replaced.

The suite tests one request at a time, on small, tidy files. The faults were in everything else: requests at the same time, large files, changed Schemas and unusual data.

## Code review as the measure

So the question changed. Not "does it pass the tests?" but **"does it pass review first time?"** In practice, code that needs a second round of review costs a second round of work.

Every finished build now goes to two reviewers, each in a fresh session that sees only the code and the documents:

- **Claude Code's built-in `/code-review`**, at level `high`, with all findings;
- **[Matt Pocock's `code-review` skill](https://github.com/mattpocock/skills)**, which reviews against the repo's standards and against the spec, in two separate passes.

A build **passes** when neither reviewer finds a serious fault. Serious means one of these:

- a wrong answer;
- a documented rule broken on valid input;
- data lost or exposed;
- failure at the size or use the requirements expect.

Style opinions don't count. Every finding is checked first, by running it on the service where possible. A wrong finding wouldn't count, but so far none has been wrong.

The reviews cost about $6 and take under 10 minutes for the whole build.

## No process: 7 serious faults from the reviewers

| Reviewer | Findings | Serious |
|---|---|---|
| Claude Code | 16 | 6 |
| Matt Pocock | 25, 12 of them style | 1 |
| Claude, in that session (not independent) | 13 | 7 |

The two reviewers barely overlapped. Claude Code's review mostly found bugs. Matt Pocock's compared the code with the documents, and it alone saw that a partial Import after a Schema change hides the data.

Claude Code's review also found two serious faults that the session's own review had missed. A Query that names only the date Dimension could use the wrong date Role. And a link swapped into the import folder after an Import was requested let it read files from outside the folder. In total, that build had 9 serious faults that every test missed.

## The short process

The second build got the same documents, plus this in `CLAUDE.md`:

```markdown
## How to deliver a backlog item

1. **Read.** Read the item, then every rule, format, ADR and part of `openapi.yaml` it cites.
2. **List the cases.** Before writing code, write down each behaviour the item needs as a list of tests. Include the cases the rules name, and for each input: empty, missing, at its limit, just past it, and invalid.
3. **Design.** Decide where each rule lives and what each edge does. Write an ADR for any decision that is costly to reverse.
4. **Test first.** For each case on the list, write a test that fails, then the code that makes it pass. Test through the public interface: the library's API and the REST API.
5. **Review your own change.** Read the whole diff as a stranger would, and check it against:
   - each cited rule and worked answer, one by one;
   - input at and past every limit, and input an attacker would send;
   - two requests or two processes at the same time;
   - the data sizes the PRD expects.
   Fix what you find, each with a test.
6. **Finish.** The build and every test pass. Commit in small steps, as Conventional Commits. Your final message says what you decided and what you did not check.
```

It fixed 6 of the first build's 9 serious faults. Each one was checked on the running service, the same way as before:

| Fault in the first build | With the short process |
|---|---|
| New Schemas saved at the same time fail | 10 of 10 saved |
| A 1-million-row file runs out of memory | Imported in 12 s with 512 MB |
| Balances by day are slow | 1.2 s, against 28 s |
| Empty answers while a Schema is replaced | About 127,000 right answers, 50,000 clear refusals, no empty answers |
| A swapped-in link reads outside the folder | Refused |
| Repeated rows use up the memory | Refused in 1 s, with the errors listed |

The reviewers found 2 serious faults:

- **The wrong date Role again** (Matt Pocock's review this time, not Claude Code's). Grouping by month answered March for an order that shipped in April.
- **Facts linked above the lowest Level import 32 times slower** (Claude Code's review). 320,000 rows took 135 s, against 4 s for the same rows linked by key. The time grows with the rows, so a gigabyte, which the PRD asks for, would take hours.

So it still fails review first time. But 7 to 2 is a big gap for about 20 lines of text.

## What the reviewers miss

Two of the first build's faults are still in the second, and **neither reviewer reported them**:

- After a Schema change, importing only one file, or an empty folder, makes the data "ready". Revenue then comes back empty instead of a refusal.
- A budget linked at City is refused when the store has no State, as in Singapore.

Matt Pocock's review even lists the rule behind the first one as "checked and correct". Both faults depend on decisions the documents leave open, which may be why they slip through. Either way, a build with no findings isn't proven free of faults. Two reviewers that don't overlap catch far more than either alone, and they still don't catch everything.

{{< notice type="warning" >}}
**A cut-off session looks like a finished one.** When Claude Code hits its usage limit in headless mode, the session still ends with `"subtype": "success"`. Only the result text says what happened. The harness counted a half-finished build as valid. It also published a "review" that said only "You've hit your limit". If you run evals with `claude -p`, check the result text, not just the subtype.
{{< /notice >}}

## Why this may be weaker than it looks

- **One build of each.** The gap could be luck. And nobody knows yet how much a reviewer varies on the same code. If the same build gets 7 serious faults one time and 4 the next, a small gap between processes means nothing.
- **Claude wrote the process after seeing the first review.** "Two requests at the same time" and "the data sizes the PRD expects" point straight at the first build's faults. A fair version would have been written first.
- **Whoever judges the findings knows which build is which.** Here that's Claude, in the same session that wrote the process.
- **Re-checking the first build's faults favours the second build.** Faults new to the second build are found only if a reviewer reports them.
- **"First time" here means the whole build, reviewed once at the end.** In day-to-day work it would mean after each item.

## Next

1. **Review the same builds again**, to see how much the reviewers vary.
2. **Repeat both builds**, to see how much the builds vary.
3. **Add a fresh-context reviewer to the process**: the short process plus one reviewer agent that checks each change before it's committed. It must not be either of the two marking reviewers, or the process would be marked by its own examiner.
4. **Run the five-agent pipeline** from [One Agent vs Five]( {{< ref "post/coding/2026/one-agent-vs-five/" >}} ) on the same documents.
5. **Settle the two open decisions** in the documents, so the faults that hide behind them become plain faults.

The cheapest result so far: twenty lines of process in `CLAUDE.md` removed most of the faults that matter. Whether a reviewer agent removes the rest, and at what cost, is the next experiment.
