---
title: "How We Build Software Today"
date: 2027-01-02T18:00:00+11:00
publishDate: 2027-01-02
draft: true
layout: "post"
tags: ["agents", "devvm", "github", "openspec", "static-analysis", "testing", "release-please", "process"]
categories: ["coding"]
description: "A high-level map of our current software development setup: one Linux dev VM, outcome-based backlogs, strict static analysis and tests, git hooks with betterleaks, release-please, and shared app conventions."
author: "Paul"
---

**Our setup is built around one idea: make the right path the default, and let fast automated checks enforce it.** Most of the coding is now done with AI agents inside a single Linux VM, backed by shared engineering rules, strict quality gates, and automated releases.

I've written separate posts on several of these pieces. This is the high-level map of how they all fit together today.

{{< mermaid >}}
flowchart LR
  B["BACKLOG.md<br/>(outcomes)"] --> P["OpenSpec + Agent<br/>in devvm"]
  P --> G["./run verify +<br/>sonar-check"]
  G --> H["Git hooks<br/>format + betterleaks"]
  H --> PR["GitHub PR + CI"]
  PR --> R["release-please<br/>version + changelog"]
{{< /mermaid >}}

## One VM for agentic development

Rather than maintaining a separate dev container per repo, every project lives inside [one Ubuntu Linux VM (`devvm`)]( {{< ref "post/coding/2026/one-vm-instead-of-seven-devcontainers/" >}} ) running on the Mac via Lima. The VM is defined as code (`dev.yaml` and a set of provisioning scripts), so toolchains, services, and agent config are reproducible.

- **Thin host, busy VM:** The Mac runs the UI tools—Claude Code desktop, Antigravity, JetBrains Gateway/WebStorm, and the browser—connected over SSH. All checkouts, builds, tests, and agent sessions run inside the VM.
- **Shared local services:** The VM runs Docker containers for SonarQube and a local Postgres instance (with separate read-only and read-write roles so agents can inspect schemas safely), plus a Caddy reverse proxy that gives every project a clean `*.devvm:8000` URL and a generated bookmarks page.
- **Shared rules, not copy-pasted prompts:** Every repo vendors a short, concrete set of coding rules (`prule/engineering-rules`) at `docs/rules/` via `git subtree`, loaded from `AGENTS.md` (and imported by `CLAUDE.md`). When the rules improve, one script pulls the update across repos while keeping each repo's version pinned in git history.

## How we use GitHub

GitHub is the system of record for code, dependencies, and releases.

- **Dedicated VM identity:** The VM has its own SSH key and `gh` login. The Mac's SSH keys never enter the VM.
- **Short-lived branches and PRs:** Feature work happens on `feat/<item-slug>` branches (and `chore/` or `docs/` for maintenance). Pull requests run CI and are squash-merged once green, with merged branches deleted both locally and on GitHub (`gh pr merge --squash --delete-branch`).
- **Automated dependency hygiene:** Every repo pins its dependency versions and GitHub Action digests, and extends a shared `renovate-config` preset so updates arrive as small, reviewable PRs rather than surprises.
- **Remote safety net:** GitHub secret scanning with push protection is enabled on repos as a backstop to the local hooks.

## Hooks, betterleaks, and release-please

A few small automations remove whole classes of manual work and mistakes:

- **One command everywhere (`./run`):** Every repo exposes the same `./run` script with `setup`, `dev`, `build`, `test`, and `verify`. `./run setup` registers the git hooks. `./run test` auto-formats, lints, and runs unit tests; `./run verify` is strictly check-only (never rewrites files) and is the exact command run by both the pre-push hook and CI. When only docs or images changed, a shared `light-checks.sh` helper skips the heavy build and test suites.
- **Pre-commit formatting and secret scanning:** The pre-commit hook formats and re-stages only the staged files, then runs [`betterleaks`]( {{< ref "post/coding/2026/betterleaks-in-devvm/" >}} ) to catch API keys, tokens, private keys, or passwords before they ever enter git history. That matters doubly when coding agents are reading logs and config files.
- **Pre-push verification:** Pushing runs `./run verify`, so broken builds or unformatted files are caught before they hit GitHub.
- **Automated releases with `release-please`:** Every commit uses Conventional Commits (`feat:`, `fix:`, `refactor:`, `BREAKING CHANGE:`). On every push to `main`, [release-please]( {{< ref "post/coding/2026/how-release-please-works/" >}} ) maintains a single standing release PR with the next semantic version and generated `CHANGELOG.md`. Merging that PR tags the commit and publishes the GitHub release—no hand-picked version numbers or manual changelogs.

## Outcome-based backlog and a single-agent process

Early on, I wrote detailed task specs that named classes, endpoints, and tests. That turned the agent into a typist. Now `BACKLOG.md` is written purely in terms of **outcomes**:

- **Outcome:** who gets what.
- **We know it's done when:** concrete, observable checks (including edge cases and business rules).
- **Not in this item:** explicit scope boundaries.

To deliver an item, an agent follows [one shared eight-step process]( {{< ref "post/coding/2026/one-process-many-repos/" >}} ) vendored alongside the rules, using [OpenSpec]( {{< ref "post/coding/2026/open-spec/" >}} ) for lightweight specification:

1. **Propose:** write an OpenSpec change (proposal, design, spec deltas, tasks) mapping every "done when" check to a testable scenario.
2. **Apply:** implement the tasks until every scenario has a passing test and `./run verify` + `sonar-check` pass.
3. **Review:** run structured reviews against the spec, for correctness and simplicity, and against the engineering rules.
4. **Fix:** resolve review findings (or document why not) and re-verify.
5. **Draft PR:** push and let CI run.
6. **Archive:** merge the change's spec deltas into the repo's living specs.
7. **Retro:** write a short retrospective noting what review caught, surprises, spec drift, shortcuts, and lessons.
8. **PR:** mark the item done and ready to merge (or auto-merge on green, depending on the repo).

The agent runs all eight steps without pausing, stopping only for a real trade-off, an ambiguous outcome, or a failure it can't explain. Recurring retro lessons get folded back into `engineering-rules` so the whole fleet benefits.

**Not everything goes through the full machine.** Small changes that don't alter behaviour—like updating docs, tweaking an icon, or editing a config—skip the backlog, OpenSpec, and the eight-step process, and don't need a feature branch when committing straight to `main` makes sense (this blog works that way too). On the checks side, `light-checks.sh` detects doc- and image-only changes so `./run verify` runs just the fast formatting checks and skips the full build, test suite, and SonarQube scan.

## Static analysis and quality gates

An agent can gloss over a written rule; it can't ignore a non-zero exit code. Whatever matters is enforced in the build, cheapest checks first:

- **Formatting and linting:** Fast, zero-debate formatters and correctness-only linters—Prettier and `oxlint` (with strict TypeScript and `noUncheckedIndexedAccess`) for web/TS, Spotless plus Error Prone, NullAway, and PMD/detekt for JVM, `shellcheck` for shell scripts, and `hadolint` for Dockerfiles.
- **Duplication checks:** Copy-paste detection (`jscpd` in JS/TS, CPD in JVM) fails the build on new duplicated code.
- **Architecture rules:** On JVM services, ArchUnit enforces that the domain layer stays clean of framework, HTTP, and ORM imports.
- **Local SonarQube (`sonar-check`):** Every repo runs [SonarQube in the VM]( {{< ref "post/coding/2026/sonar-check-for-agents/" >}} ) against new code for bugs, security issues, code smells, duplication, and 80% new-code coverage. Agents can query the local Sonar API directly to see every finding and fix it before reporting done.

The rules also forbid weakening a test, silencing a lint rule without a reason, or bypassing a hook (`--no-verify`).

## Testing: fast units, real boundaries, Playwright + Screenplay

Tests are structured around behaviour, not implementation details:

- **Fast, deterministic unit tests:** Vitest on the web, JUnit on the JVM, pytest in Python. No real clocks, network calls, or sleeps. Dependencies (including time, randomness, and IDs) are injected at the edge.
- **Fakes with contract tests:** We prefer fakes over mocks, and every fake is verified by a contract test run against both the fake and the real adapter. Database integration tests run against real Postgres via Testcontainers, never an in-memory substitute like H2.
- **Playwright + Screenplay for end-to-end UI tests:** Web and Electron apps use a handful of end-to-end journeys in Playwright written in the **Screenplay pattern**—tests read as high-level actor tasks and questions, with no raw CSS or test-ID locators leaking into test bodies.

## Every UI app: About and Feedback

Finally, two small user-facing standards apply to every app with a UI—web, Electron, or macOS:

- **About:** Every app has an About item displaying the release version, build number, and git commit—always injected at build time (from `release-please` and `git describe`, and exposed at `/version.json` on web apps), never hardcoded.
- **Send Feedback:** Right beside About sits a native "Send Feedback…" form. It asks only for a message and an optional email, attaches the app name, version, and build automatically, and posts straight to one shared Google Form behind the scenes. Every app gets working feedback without needing its own database table, API endpoint, or redirect to an external form page.

## Reusable skills: auditing and improving the process

To avoid repeating the same setup and review legwork across repos, we package our house recipes as reusable agent skills (`vssw-*`). Some handle scaffolding—bootstrapping a new repo (`vssw-bootstrap-project`), setting up git hooks, generating zero-downtime migrations, wiring up the shared Google Form feedback, or scaffolding Playwright Screenplay tests.

Two skills close the feedback loop on quality and process:

- **Project compliance audit (`vssw-audit-project-compliance`):** Detects a repo's stack and checks it against every applicable rule in `engineering-rules`—`./run`, hooks, CI, linters, SonarQube, exact version pins, secret scanning, `release-please`, docs, and stack-specific gates. Deliberate deviations backed by an ADR are marked as recorded; unrecorded gaps are flagged to fix.
- **Process improvement (`vssw-improve-process`):** Retros and code reviews don't change anything until a file loaded by the next run changes. This skill reads past retrospectives and review records, groups recurring issues by root cause, and proposes concrete fixes—preferring a build check first, then a skill or template, and only then a written rule or process step. Once approved, the change lands upstream in `engineering-rules` or the repo's config so future runs don't repeat the same mistake.

## Why it works together

None of these pieces is exotic on its own. The leverage comes from how they reinforce each other: the VM makes the environment uniform, the rules and backlog give agents clear targets, the hooks and static analysis catch mistakes in seconds, `release-please` plus the About/Feedback standards turn shipping into a routine step, and the `vssw` audit and process-improvement skills keep the whole system from drifting.
