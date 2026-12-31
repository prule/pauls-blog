---
title: "One Process, Eleven Repos: Taking the Copies Out of My Agent Context"
date: 2027-01-01T10:50:00+11:00
publishDate: 2027-01-01
draft: false
layout: "post"
tags: ["claude-code", "agents", "agents.md", "context", "git-subtree", "openspec", "process"]
categories: ["coding"]
description: "Eleven repos each carried their own 500-word copy of the same agent process; now one file defines it, each repo vendors it with git subtree and lists only its differences, and every repo's history still shows which version it used."
author: "Paul"
---

**Define the process once, vendor it into each repo, and keep only the differences in `AGENTS.md`.** Eleven of my repos each carried their own copy of the steps an agent follows to deliver a backlog item. Now there's one file. The process sections in those eleven `AGENTS.md` files went from 5,567 words to 770.

It's still versioned. Each repo has the file committed at a known version, changes it only when I pull, and can tell me which version any past commit was built with.

## What the copies looked like

In November I put [the whole process in one `CLAUDE.md`]( {{< ref "post/coding/2026/claude-md-lightweight-process/" >}} ). It worked, so it spread from project to project, changing as it went. By the end of December there were eleven copies of about 500 words each: propose, apply, review, fix, draft PR, archive, retro, PR.

Only two of the eleven were still identical. Some of the differences were deliberate:

- Some projects let the agent merge. In others I merge, because merging publishes the site.
- Some have no test runner, so scenarios are tried by hand.
- One runs two reviews instead of three.

Others were drift. One copy ran `openspec validate` without `--strict`. Some spelled out the retro's sections, others linked to them. The same problem, CI that doesn't test the PR, was worded differently from repo to repo.

The real cost was that **I couldn't tell the two kinds apart** without comparing the files. An improvement to one copy also reached the others only if I remembered to paste it.

## What replaced them

The process is now [`process/backlog-item.md`](https://github.com/prule/engineering-rules/blob/main/process/backlog-item.md) in [engineering-rules](https://github.com/prule/engineering-rules), the repo my projects already vendor their coding rules from. A project's `AGENTS.md` points to it and lists what's different:

```markdown
## Process

Before you start a backlog item, read `docs/rules/process/backlog-item.md` and follow it.
This project differs in these ways:

- **Design** (step 1): also stay within `docs/PRD.md` and `docs/domain-model.md`.
- **Review** (step 3): skip `/openspec-verify-change`. `/code-review` also checks that
  the change matches its specs.
- **Merge** (step 8): merge the PR yourself, on the terms given there.
```

That's a whole process section. Every line in it is a decision about this project.

The shared file says how the two fit together: where they disagree, the project wins. It also avoids naming project commands. It says "Verify", and each `AGENTS.md` says what that means there.

{{< mermaid >}}
flowchart LR
  E["engineering-rules<br/>process/backlog-item.md"] -->|git subtree pull| A["Repo A<br/>vendored copy + differences"]
  E -->|git subtree pull| B["Repo B<br/>vendored copy + differences"]
  E -->|git subtree pull| C["Repo C<br/>vendored copy, no differences"]
{{< /mermaid >}}

### Loaded only when it's needed

In Claude Code, `@path` in `AGENTS.md` loads that file into every session. The coding rules use it, because they always apply. The process doesn't, because it matters only when the agent starts a backlog item. So the pointer is a plain path with an instruction to read it. A question or a one-line fix never loads the steps.

## Still versioned

The obvious way to remove copies is to put the file somewhere shared, such as `~/.claude/CLAUDE.md`, and let every project read it. But then the process changes under every project at once, a fresh clone on another machine doesn't have it, and no repo records what the agent was told.

`git subtree` avoids that. The file is still in every repo, as ordinary committed files, but nobody edits it there:

```bash
git subtree pull --prefix docs/rules https://github.com/prule/engineering-rules.git main --squash
```

**Each repo pins a version.** The pull records the upstream commit in the repo's history, as a `git-subtree-split` line. That commit hash is the version number.

**Updates are deliberate.** A change to the process arrives as a commit I can review, when I choose to pull it.

**The history answers "which process was this built with?"** The shared file changed about an hour after I created it: private repos had run out of GitHub Actions credits, and the process got stuck waiting for CI that would never start. I fixed that once, upstream. Most of the repos picked it up straight away. [leave-planner](https://github.com/prule/leave-planner) had already pulled the first version and stayed on it until that afternoon:

```text
$ git log --date=format:'%d %b %H:%M' --format='%h %ad %s' -- docs/rules/process
5a2f450 31 Dec 15:33 chore(rules): pull write-version.sh
dc00373 31 Dec 10:45 chore(rules): update the engineering rules, with the shared process
```

It delivered two backlog items between those two commits. To see the process as it stood for the first:

```bash
git show 1575027:docs/rules/process/backlog-item.md
```

So when a retro says a step didn't work, I can check which wording it was judging.

## Updating every repo

Pinning means every repo needs its own pull, and by hand that's how copies fall behind again. So a script does it: [`update-rules.sh`](https://github.com/prule/devvm/blob/main/update-rules.sh), in the repo that sets up my dev VM.

```bash
./update-rules.sh --dry-run        # which repos are behind, and from which version
./update-rules.sh                  # pull the latest rules into each one
./update-rules.sh --filter beacon  # only repos whose path matches
./update-rules.sh --push           # pull, then push
```

It finds each repo with a `docs/rules/`, reads the version from its last `git-subtree-split` line and compares that with the latest upstream commit. If the repo is behind, it runs `git subtree pull`.

It leaves a repo alone if it has uncommitted changes or isn't on its default branch, and lists what it skipped. One failure doesn't stop the rest. Without `--push`, the updates stay as local commits, so I can look before anything leaves the machine.

Updating is one command, but each repo still gets its own commit and its own pinned version.

## What it costs

- **Updates don't arrive by themselves.** Someone has to run the script, and a repo it skips stays on the old version until the next run. It also only looks in `docs/rules/`, so it misses the one repo that vendors the rules somewhere else.
- **Pulls need a merge commit.** Squash-merging a PR that contains a subtree pull drops the `git-subtree-split` line, and the next pull needs it.
- **A backlog item reads slightly more.** The shared file is 765 words, against about 500 for an old copy, because it covers cases that only some repos had. The saving is in every other session.
- **An agent can skip a pointer.** Text in `AGENTS.md` is always in context. A file it's told to read might not be. I haven't measured how often that happens.

{{< notice type="info" >}}
**The numbers.** The eleven `AGENTS.md` files went from 12,720 words to 7,923, down 38%. That isn't a 38% cut in context, because the coding rules load on top of them. I counted words before and after each repo's commit, and haven't measured tokens, cost or quality.
{{< /notice >}}

## If you want to do the same

1. **Compare your copies.** Sort each difference into "this project needs it" or "drift".
2. **Merge them into one file** in its own repo. Use neutral words where projects differ, such as "Verify".
3. **Vendor it at a pinned version.** Subtree, submodule or package all work, as long as the repo records which version it has.
4. **Replace each copy with a pointer and the differences.** Say which one wins when they disagree.
5. **Never edit the vendored file.** Fix it upstream and pull.
6. **Script the pull across repos**, with a dry run that shows which ones are behind.

It's what we already do with code: take out the duplicate, give it one home, and depend on a version of it. Instructions for agents drift the same way, only no compiler tells you.
