---
title: "What I've Learnt About Building Software With AI"
date: 2026-12-29T22:34:00+11:00
publishDate: 2026-12-29
draft: false
layout: "post"
tags: ["agents", "claude-code", "ai-assisted-coding", "openspec", "static-analysis", "code-review", "retrospectives", "process"]
categories: ["coding"]
description: "Eight lessons from building apps and running experiments with coding agents: good existing code steers an agent better than instructions, short rules beat long ones, and a check that fails beats both."
author: "Paul"
---

**The code you already have steers an agent more than anything you write in a prompt.** After that, what works is a few specific rules, a build that fails when something's wrong, and a short process that ends in a review. Most of the longer instructions I wrote made no difference I could measure.

This is the short version of several months of building apps with Claude Code and running experiments on how I do it. [Agentic Development: What I Think Works]( {{< ref "post/coding/2026/agentic-development-what-works/" >}} ) is the how-to. This post is what I'd tell someone who's about to start.

## 1. Existing code is the best guide

I gave agents the same two changes to an existing API, some with my full engineering constitution (22,000 words) and some with none. The results were almost identical. For one of the changes, all six runs ended with 216 or 217 lines of main code. The constitution [added 17–23% to the cost]( {{< ref "post/coding/2026/does-my-engineering-constitution-work/" >}} ) and changed nothing the checks could see.

The agent reads the code around the change and does the same again: the layers, the naming, the error handling, the style of test. That has consequences:

- **The first feature matters most.** Everything after it copies it, so that's where to spend your review time.
- **Bad patterns get copied too.** Clean up the example before asking for five more like it.
- **Point at code instead of describing it.** "Do it the way `DivideTest` does" is shorter than a page on testing, and it doesn't go stale.
- **Say which one wins.** Docs drift. One of my projects tells the agent that the code is the truth about what exists, and to fix the doc in the same change. Rules are the exception: if the code breaks one, report it, don't copy it.

On an empty repo there's nothing to copy, and that's where written rules earn their place.

## 2. A few specific rules beat a long constitution

About 1,000 words of rules did everything the 22,000 words measurably did on new projects, for 15–16% less.

Short isn't enough by itself, though. The first short version was a set of summaries, and the agent ignored several of them. What worked was naming the thing to create:

| Ignored, 0 of 3 runs | Followed, 3 of 3 runs |
|---|---|
| "Quality gates: format, lint, types, coverage, SonarQube, Renovate" | "`renovate.json` with `config:recommended`, exact pins" |

So I keep a rule only if the agent wouldn't do it unprompted, and I write it so that two agents would read it the same way. The current set is in [engineering-rules](https://github.com/prule/engineering-rules). Each project loads only the files for its stack.

## 3. Ask for outcomes, not steps

Too much detail in the task is the same mistake as too much in the rules. My early backlog items named the classes, status codes and tests. By then I'd done the design, and the agent was typing it up.

Now an item says who gets what, how we'll know, and what's out:

```text
### 3. Clients can divide

- Outcome: A client can divide two operands and gets a result rounded the one documented
  way, or a clear rejection when dividing by zero.
- We know it's done when:
  - 1 ÷ 3 returns 34 significant digits, rounded per BR-3; 1 ÷ 4 returns "0.25".
  - Dividing by any representation of zero (0, 0.00, -0) returns 422 per BR-2.
  - Adding DIVIDE changed nothing in how the other operations behave.
- Not in this item: client-chosen precision.
```

The design is open. The behaviour isn't. Business rules are the one place to be exact: [five builds of this API wrote the same bug]( {{< ref "post/coding/2026/math-api-experiments-summary/" >}} ), and the ones that caught it had restated the rule in that change's design or proved that their tests could fail.

## 4. If it matters, make it fail the build

An agent can miss an instruction. It can't miss a non-zero exit code.

To test this, the [quality gates project]( {{< ref "post/coding/2026/ai-code-quality-gates-java-kotlin/" >}} ) has 11 planted defects of the kind agents write: a `BigDecimal` compared with `equals`, a `null` returned from a parser, a test that covers every line and checks nothing. With tests, layer rules and a formatter, all 11 passed the build. With Error Prone, NullAway, stricter architecture tests, dependency rules and mutation testing, all 11 failed it.

Two things make this work with an agent:

- **The output says where.** File, line, rule, reason. The agent can fix that without asking me.
- **The gate is protected.** The quickest way to green is to suppress the warning or lower the threshold. My rules forbid it, and in that project a hook blocks edits to the gates.

When a check can enforce a rule, use the check and delete the rule.

## 5. Keep the feedback fast

The sooner an agent finds its mistake, the less it builds on top of it. So the checks run cheapest first, and each one is a single command:

{{< mermaid >}}
flowchart LR
  A["Format + lint + types<br/>seconds"] --> B["Unit tests<br/>seconds"]
  B --> C["./run verify<br/>minutes"]
  C --> D["SonarQube<br/>minutes"]
  D --> E["Review<br/>several minutes"]
  E -. findings .-> A
{{< /mermaid >}}

- **Every repo has the same `./run`**, with `setup`, `dev`, `build`, `test` and `verify`. The agent, the pre-push hook and CI all use it.
- **Fix what a tool can fix.** `./run test` formats before it checks, so nobody spends a turn on whitespace.
- **Don't review code that fails its checks.** On my latest project, the review command runs the checks itself and refuses to start until they pass.
- **Give the loop an end.** After five failed tries, the agent stops and says what it tried. Without a limit, it can keep going on a wrong idea.

## 6. A simple process, written down

I tried a five-agent pipeline with an architect, developers, QA and approval gates. One agent with reviews [recorded more findings at about 40% of the cost]( {{< ref "post/coding/2026/reviews-without-the-pipeline/" >}} ).

So now it's one agent and eight steps in the project's `AGENTS.md`, which `CLAUDE.md` imports. [OpenSpec]( {{< ref "post/coding/2026/open-spec/" >}} ) does the planning. Shortened:

```markdown
One backlog item at a time, on its own branch. Run all eight steps without pausing.
Stop only for a real trade-off, an ambiguous outcome, or a failure you can't explain.

1. Propose: write the OpenSpec change. Every "done when" check maps to a spec scenario.
2. Apply: work the tasks. Every scenario has a passing test, and Verify passes.
3. Review: against the spec, for correctness and simplicity, and against the rules.
4. Fix: fix every finding, or record why not. Rerun Verify.
5. Draft PR: push, so CI runs.
6. Archive: merge the change into the living specs.
7. Retro: write what the reviews caught, the surprises and the lessons.
8. PR: mark the item done, and merge on green.
```

My prompt is little more than `start item 3`, and I come back to a finished change. The line about when to stop matters as much as the steps. Without it, the agent waits for a nudge between them.

OpenSpec isn't free. In [my comparison]( {{< ref "post/coding/2026/outcome-backlog-vibe-vs-openspec/" >}} ) it took 16% longer and wrote about 40% more output. What I get is a written statement of what this change should do, for the reviewer to check the code against. A small fix that changes no behaviour skips it.

## 7. Review everything that changes behaviour

Passing tests aren't enough. Two builds of a harder project both passed all 95 hidden tests. [Code review then found 7 serious faults]( {{< ref "post/coding/2026/what-code-review-says-about-process/" >}} ) in the one with no process, and 2 in the one with a short process.

What I've learnt about reviews:

- **Use a fresh context.** The session that wrote the code shares its own assumptions.
- **Use two different reviewers.** Mine barely overlapped. One mostly found bugs, the other found where the code and the documents disagreed.
- **Run it, don't just read it.** Send the bad input. Stop the database. Start ten requests at once.
- **Know when to stop.** On that project a change went through up to four rounds of review. Four rounds on some database indexes cost about $8.80, and the last found nothing that mattered. Now only changes to behaviour get reviewed, and a second round is skipped when the first led to small fixes.

I still make the product decisions, and I still look at the app. No reviewer can tell me whether I wanted the feature.

## 8. Retros only work if something changes

The pipeline wrote a retrospective after every run, and they were good. Then I had Claude read 15 of them together. They held about 120 recommendations. Five had become rules, all from the first run. The same problem with the test setup came up in 13 of the 15.

Nothing read the retros, so nothing improved. What I do now:

- **Keep it short.** Five headings: caught by review, surprises, spec drift, shortcuts taken, lessons.
- **Put the lesson where the next run will read it.** That's a check if possible, then a rule, then the OpenSpec config. A retro is a record, not a memory.
- **Treat a repeat as a fault in the system.** If a lesson comes back, fix the instruction or the check, not only the code.

After that review, the recurring recommendations went into the standards, the config and the pipeline itself. I haven't measured how much less they come back.

That one-off is now [a skill](https://github.com/prule/project-setup/blob/main/skills/vssw-improve-process/SKILL.md). Claude reads the retros and reviews, groups the findings by cause, and checks whether a rule already covers each one. Then it proposes exact edits to the rules, the checks or the process, and I choose which to adopt.

The first trial read 24 retros from my strength training app and suggested four changes. I adopted all of them. Two stood out:

- **Remove a step.** One of the three review steps had found nothing in the 15 items where it ran, so it's gone from that project. In another project the same step finds real problems, so it stays there.
- **Move a rule that was being ignored.** Review found a missing test in 14 of 17 items, although a rule already said to cover the edge cases. A second rule wouldn't have helped. Now the plan has to list the cases before any code is written.

It's too early to say whether they work. Each change is recorded with what to look for, and the next review checks.

## Audit the project, not just the code

Everything above depends on the project being set up properly, and setup drifts. So I have [a skill that audits a repo](https://github.com/prule/project-setup/blob/main/skills/vssw-audit-project-compliance/SKILL.md) against the engineering rules. It reads each rule, checks it, and writes a report: met, deliberately different, or missing, with the worst gaps first and a fix for each.

On my strength training app it found:

- **A critical hole in the dev server.** The Vite version allowed remote code execution, and the server was open to the network at the time.
- **Renovate had never opened a PR.** The config file was correct. The updates weren't arriving, which is why nobody noticed the first one.

On another project, the health check said `UP` with the database stopped. That one was found by stopping the database.

A checklist that asks "is there a `renovate.json`?" would have passed. **Ask whether it works, not whether it's there.** And have the audit list what it couldn't check, because a skipped check isn't a pass.

## A few smaller ones

- **Give the agent a safe place to work.** Mine run in [a VM that can't see my Mac's files]( {{< ref "post/coding/2026/one-vm-instead-of-seven-devcontainers/" >}} ), so there's less I have to approve.
- **One session, one worktree.** Two of mine running side by side fought over the same test port.
- **Ask what wasn't checked.** "Done" means the checks passed and I can see the output, plus a list of what wasn't verified.
- **Match the effort to the job.** A throwaway tool needs none of this.
- **Test your own advice.** The long constitution looked useful until it was measured.

## How sure am I?

Not equally. The rules experiment is 42 runs, three per version, on small projects with one model. The OpenSpec, pipeline and review comparisons are one build each, so they're signals, not proof. In the existing-code test, the code was already clean and consistent. I haven't measured a messy codebase, where I'd expect the agent to follow the mess just as faithfully.

## Where to start

1. **Get one feature right**, by hand if you have to. It's the example for all the others.
2. **Make one command check everything**, and make it fail.
3. **Write a page of rules**: only what the agent can't guess.
4. **Write the next task as an outcome** with done-when checks.
5. **Review it in a fresh session.**
6. **When something goes wrong twice, change the system.**

None of this is new. Clean code, fast tests, small changes, reviews and retros were good practice long before agents. The difference is that an agent works quickly and copies what it finds, so good habits and bad ones both spread faster.

So don't jump straight into a big, complex process. Start small, with one check or one rule that fixes a problem you actually have, and grow it from there. Keep checking that it's working for you and not against you. If a step slows you down and catches nothing, take it out. Then go round again.
