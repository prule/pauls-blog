---
title: "Agentic Development: What I Think Works"
date: 2026-12-20T13:30:00+11:00
publishDate: 2026-12-20
draft: false
layout: "post"
tags: ["agents", "claude-code", "ai-assisted-coding", "evals", "static-analysis", "code-review", "claude.md", "process"]
categories: ["coding"]
description: "My current approach to building software with coding agents: a short PRD and domain model, scripts for what's repeatable, short rules for what the model won't do unprompted, agents for judgement, and evals to check the split, with an example of each."
author: "Paul"
---

**Write down what you're building, then put each job in the cheapest place that does it reliably.** Scripts do what's repeatable. Rules cover what the model won't do unprompted. Agents do the work that needs judgement. Evals tell you whether you split it correctly.

| Job | Where it goes | Example |
|---|---|---|
| What we're building, and why | A short PRD and domain model | "BR-2: division by zero is rejected" |
| Same answer every time | A script | Formatting, version bumps, the secret scan |
| A choice the model can't guess | A rule, one line | "Every error is `application/problem+json`" |
| Needs judgement | An agent | Designing how DIVIDE rounds and rejects zero |
| Is this worth having at all? | An eval | 1,000 words of rules against 22,000 |

This is where I've landed after building [the same API many times]( {{< ref "post/coding/2026/math-api-experiments-summary/" >}} ) with different processes, and doing [42 eval runs on my own rules]( {{< ref "post/coding/2026/does-my-engineering-constitution-work/" >}} ).

## 1. Write down what you know

An agent starts every session knowing nothing about your project. Whatever isn't written down gets guessed, and guessed differently next time. Across [six builds of the same API]( {{< ref "post/coding/2026/math-api-experiments-summary/" >}} ), the docs decided the design and the process barely changed it.

So before building, I want a PRD, a domain model and a shared language. Each document gets one job, so each can stay short:

| Document | Holds | Example | Changes |
|---|---|---|---|
| **PRD** | Business need, users, scope, non-goals. No technology. | "Clients get exact, predictable arithmetic. No public-internet audience in v1." | Rarely |
| **Domain model** | Terms and business rules, each with an ID | "BR-2: division by zero is rejected, including `0.00` and `-0`" | Slowly |
| **Spec** | Observable behaviour, API contract included | "WHEN `b` is `0.00` THEN the response is 422" | With every feature |
| **Design** | How this change is built | "Two comparisons, not `Math.abs`" | Archived with the change |

The last two are what [OpenSpec]( {{< ref "post/coding/2026/open-spec/" >}} ) produces for each change. I got this split wrong in those builds. Their PRD held the JSON contract, status codes and character limits, so the specs mostly repeated it. With that detail only in the specs, the PRD stays short and the specs have a reason to exist. Keep class names out of the specs too, or a refactor makes them wrong when the behaviour hasn't changed.

**Use one word for one thing.** If the PRD says "customer", the spec says "user" and the code says `Account`, an agent may well build three things. A glossary that maps each term to code prevents that:

| Term | Definition | Code |
|---|---|---|
| **Operand** | A decimal number within the limits of BR-1 | `BigDecimal` (validated) |
| **Calculation** | One Operation applied to its Operands | `record Calculation` |

Mine also names the synonyms to avoid: "operator", "argument", "answer".

**Start thin and let it change.** You have enough to start when you can write done-when checks for the first two or three items. Anything past that is a guess, and building will teach you more cheaply. After each item, ask what you learned and update the docs in the same commit as the behaviour.

Be clear about who may change what, because an agent will happily edit the goal to match the code. The PRD is yours. The agent can propose a new rule or term, and you approve it. The specs it keeps up to date as part of the work.

**Feed it outcomes.** The backlog can be a list of one-liners until an item is next. Then write it as an outcome with done-when checks (there's a real one in section 6):

- **Outcomes** say what and leave the how to the agent. [With detailed task prompts]( {{< ref "post/coding/2026/outcome-backlog-vibe-vs-openspec/" >}} ), OpenSpec took 52% longer than going straight to code, mostly restating a design I'd already written. With outcomes it took 16% longer.
- **User stories** make good titles, but "As a client, I want to divide" has nothing to check. Add the checks and you've written an outcome.
- **Use cases** earn their length when a flow has several steps, actors or ways to fail, such as a refund.

{{< mermaid >}}
flowchart LR
  P["PRD +<br/>domain model"] --> B["Backlog<br/>one-liners"]
  B --> O["Next outcome<br/>+ done-when"]
  O --> S["OpenSpec change"]
  S --> C["Code, tests,<br/>updated specs"]
  C -. what we learned .-> P
{{< /mermaid >}}

Match the process to the change. New behaviour or a risky rule gets a full OpenSpec change. A fix or a refactor goes straight to code. A small utility may need only half a page: the goal, the non-goals and a few terms.

{{< notice type="info" >}}
The timings are one run per build, and every build had these docs, so I haven't measured building without them. I haven't tested stories or use cases on their own either. This is my default, not a proven result.
{{< /notice >}}

## 2. Give it rules, not a textbook

Everything you load costs tokens on every task and competes for attention. My engineering constitution was about 22,000 words. In the evals, about 1,000 words of rules did everything it measurably did, for 15–16% less.

The test for a line is **"would it do this without being told?"** With no rules at all, every run still wrote Conventional Commits and used constructor injection, so rules for those bought nothing I could measure.

That isn't the same as "does it know this?" The model knows `jakarta.validation` perfectly well. With no rule, 0 of 3 runs used it to validate requests. With one line in `CLAUDE.md`, 6 of 6 did.

What separates good rules from bad ones:

| Bad | Good | Why |
|---|---|---|
| "Quality gates: lint, coverage, SonarQube, Renovate" | "`renovate.json` with `config:recommended`, exact pins" | Names a file, not a category. 0/3 runs followed the first, 3/3 the second. |
| "Rules are complex and contested: DDD" | "When business rules are complex and contested, use DDD. Not for CRUD." | Says when it applies. |
| "Each task calls the stack's own tool" | "`./run` calls `pnpm run <task>` or `./gradlew <task>`" | Keeps the example. Without it, 3 of 3 runs did the opposite of what I meant. |
| "POSTs that must not repeat take a key" | "Every POST takes a key, unless a repeat is harmless" | Sets a default instead of hiding a judgement. |
| "URLs are nouns" | "`422` for a broken domain rule" | Picks between valid options instead of teaching REST. |

**Placement matters as much as wording.** "Expose the deployed version at `/actuator/info`" was followed in 0 of 3 runs as the last bullet on a page the agent had opened, and in 5 of 6 as a line in `CLAUDE.md`. Keep the rules always loaded and short, and load a stack's rules only for that stack. Keep the long explanations for people.

**Existing code is context too.** On the tasks that extended an existing codebase, the agent followed the code, with or without my constitution. All six DIVIDE runs ended at 216 or 217 lines. So one clean controller to copy may be worth more than a page on writing controllers.

## 3. Let scripts do everything they can

A script gives the same answer every time, costs almost no tokens and can't be talked out of it. If a job has one right answer, don't spend an agent on it.

Formatting is the simplest example. I used to tell the agent to run the formatter. Now [the test command formats first]( {{< ref "post/coding/2026/formatting-in-the-test-command/" >}} ):

```json
"test": "oxlint --fix && prettier --write . && jscpd . && vitest run"
```

The instruction is gone, so it can't be skipped. Releases work the same way: [release-please]( {{< ref "post/coding/2026/how-release-please-works/" >}} ) works out the version and changelog from commit messages, so no agent has to choose a version number.

Where judgement is needed once but the job repeats, **have the agent write the script**. "Check every repo for a missing `renovate.json`" is a poor thing to ask an agent every week, and a good thing to ask it to automate once.

## 4. Make the build fail

Static analysis, types, tests, formatting, coverage and duplication all belong in the build, and each one has to *fail* it. An agent doesn't read dashboards. It reacts to a non-zero exit code.

For example, [`sonar-check`]( {{< ref "post/coding/2026/sonar-check-for-agents/" >}} ) wraps SonarQube so a failed quality gate fails the command and prints this:

```text
=== sonar-check: FAILED for my-repo ===
new_violations: 3 (fails when GT 0)
src/orders/OrderService.java:42  java:S2259  A "NullPointerException" could be thrown; "order" is nullable here.
```

File, line, rule, reason. The agent can fix that without asking me anything.

**Turn rules into checks where you can.** "Domain code imports only the JDK" is a rule the agent might miss. As an ArchUnit test, breaking it fails the build:

```java
@ArchTest
static final ArchRule domainUsesOnlyTheJdk =
    classes().that().resideInAPackage("..domain..")
        .should().onlyDependOnClassesThat().resideInAnyPackage("java..", "..domain..");
```

**Guard the gates.** The shortest path to green is often `// NOSONAR`, a deleted assertion or a lower threshold. So the rules say never to weaken a check to make it pass, a suppression needs a written reason, and CI runs the same checks again. If a diff touches lint config or thresholds, a person should read it.

## 5. One script that lists what it can do

Every repo has a `./run` with the same five tasks, whatever the stack:

```text
./run setup    install the pinned tools, register the git hooks
./run dev      start the app
./run build    build what ships
./run test     format and auto-fix, lint, unit tests
./run verify   the done-check: everything, check only, never rewrites
```

The agent doesn't have to work out whether this repo is `pnpm test:coverage` or `./gradlew check`, and neither do I. The pre-push hook and CI both call `./run verify`, so "it passed for me" means the same thing to all of us.

It also makes "done" precise. Compare:

- **Vague:** "Make sure everything works before you finish."
- **Checkable:** "Done means `./run verify` passed and you show its last lines. Report what you did not verify."

Keep it thin. The commands live in `package.json` or Gradle, and `./run` is the menu.

## 6. When to use an agent, and how

Use one when the work needs judgement **and** you can check the result.

| Task | Use |
|---|---|
| Rename a method across the codebase | The IDE |
| Bump dependencies | Renovate |
| Work out why a Renovate bump broke the build | An agent |
| Add an endpoint with clear acceptance checks | An agent |
| Decide what the product should do | You, perhaps with an agent asking the questions |

If you can't say how you'd recognise a good result, the task isn't ready to hand over.

**Give it an outcome with done-when checks.** This is the real backlog item from one of the API builds:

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

It leaves the design to the agent, each check can become a test, and the last line fences off extras. "Add division to the API" would have left rounding and zero for it to guess.

**Settle vague words first.** My PRD limited a request body to "16,384 characters", but the JSON parser counts bytes. One build changed the PRD to say bytes. Another wrote 64 lines of code to count characters. Both were reasonable, and neither should have been the agent's call.

**Start with one agent.** [One agent with reviews]( {{< ref "post/coding/2026/reviews-without-the-pipeline/" >}} ) recorded 45 findings against a five-agent pipeline's 36, at about 40% of the cost. The design came out the same. Every extra agent starts cold and re-reads everything.

Add a second agent when a separate context is the point. A reviewer that didn't write the code is one example. A search through fifty files that only needs to return one answer is another.

**Limit what a mistake can reach.** The safer the box, the less you have to approve. My agents work in [a VM]( {{< ref "post/coding/2026/one-vm-instead-of-seven-devcontainers/" >}} ) that can't see my Mac's files, and explore Postgres through [a read-only role]( {{< ref "post/coding/2026/postgres-for-coding-agents/" >}} ). A bad `rm -rf` costs me a VM rebuild and anything I hadn't pushed, not my documents. Anything that leaves the box, such as publishing or force-pushing, still needs a person's yes.

## 7. Check it's what you wanted

A green build says the code is well formed. It doesn't say it's right. Check in layers, cheapest first.

{{< mermaid >}}
flowchart LR
  A["Gates<br/>./run verify"] --> B["Acceptance checks<br/>from the spec"]
  B --> C["Review<br/>fresh context"]
  C --> D["You<br/>is it the right thing?"]
{{< /mermaid >}}

**Tests that can fail.** An agent's own tests can agree with its own mistake. In one build, the tests built the expected message with the same `joining(", ")` as the production code, so a wrong separator would still have passed. The best defence I've seen is mutation: break the code on purpose and see whether a test notices.

**Exact rules, next to the change.** Five builds wrote this bug:

```java
if (Math.abs(operand.scale()) > MAX_SCALE) { ... }   // Math.abs(Integer.MIN_VALUE) is negative
```

The domain doc stated the right rule, `-1000 ≤ scale() ≤ 1000`, every time. The builds that caught it had restated the rule in that change's design, or had mutated the tests. The two that only had it in the domain doc shipped the bug.

**Reviewers that run things.** Reading found drift from the docs. Running found bugs. "Is the number handling safe?" gets an opinion. "Send `1E+2147483648` to the running app and show me the response" gets evidence.

**Then you.** Save your attention for what no gate can answer. Is this the right behaviour? Is it simple enough? Do you want to maintain it? For a UI change, open the app and use it.

## 8. Use evals to improve the system

Rules, scripts, templates and prompts are all guesses until you measure them. An eval is a small experiment: the same task, one thing changed, several runs, scored the same way.

Mine ran headless Claude Code against a real backlog item and scored each result with tests the agent never saw. Here's one guess it corrected. The guess was that one-line summaries of my constitution would be enough. They weren't: Renovate, Sonar and git hooks went from 3/3 runs to 0/3. Rewriting four of those lines to name files instead of categories, about 120 extra words, brought all of them back.

You can use the same loop on any part of the system:

| Part | Question | Change one thing |
|---|---|---|
| Rules | Does this line do anything? | Remove it |
| Scripts | Does `./run` save effort? | Same repo, with and without it |
| Gates | Does a linter catch what review was catching? | Turn it on |
| Process | Is the plan review worth it? | Skip it |

To start small:

1. Pick a finished backlog item and check out the commit before it.
2. Write acceptance checks from the spec, and keep them away from the agent.
3. Run it three times as you work now, and three times with one change.
4. Compare the pass rate, the cost and the one behaviour you care about.
5. Keep the change only if it earned its place.

**Check the eval as well.** My first run died on a login error after five seconds, and the scorer still gave the untouched repo 87%. Break a known-good solution on purpose and make sure the score drops.

{{< notice type="warning" >}}
Three runs per version finds big effects, not small ones. Mine used one model on small projects, and every run passed the hidden tests, so they say little about hard problems.
{{< /notice >}}

## 9. Feed mistakes back into the system

You don't need an eval for every improvement. When the agent gets something wrong twice, change the system instead of correcting it a third time. Use the first of these that works:

1. **A check.** The agent was testing code that the commit hook then reformatted, so now the test command formats it first.
2. **A template.** Every new repo needs the same hooks and CI config, so start from files that have them.
3. **A rule.** "Keep both bounds checks, don't use `Math.abs`" is hard to lint for, so write it down.

Where the lesson goes matters. One build wrote "check the framework's defaults before planning" in a retrospective, then made the same kind of mistake in four of its five changes. Nothing read the retrospective. Put the lesson in the file the next step loads.

Prune as well. When a check takes over a rule's job, delete the rule.

## 10. Know when not to bother

All of this costs something. On a one-screen bill splitter, the agent with no rules wrote a page of plain JavaScript for $0.82. With my full constitution it built React, Vite, Vitest and Playwright for $2.29. Both passed all 15 checks.

For a throwaway tool, the plain page is better engineering. For an app I'll maintain for years, I want the second one. Match the process to how long the code will live and what happens if it's wrong.

## Where to start

If you have none of this, I'd add it in this order:

1. **A page on what you're building**: the goal, the non-goals, the main terms and rules.
2. **A `./run verify` that fails** on lint, types and tests.
3. **A short `CLAUDE.md`**: the commands, what "done" means, where the PRD and domain model are, and the few choices the agent can't guess.
4. **Done-when checks** on every task you hand over.
5. **A review in a fresh context** that runs the code.
6. **One eval**, on the rule you're least sure about.

My current rules are in [engineering-rules](https://github.com/prule/engineering-rules). Copy the shape, not the content. Most of the value is in the lines that are specific to you.
