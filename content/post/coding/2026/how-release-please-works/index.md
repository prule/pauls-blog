---
title: "How release-please Works"
date: 2026-12-19T19:00:00+11:00
publishDate: 2026-12-19
draft: false
layout: "post"
tags: ["release-please", "github actions", "conventional commits", "semver", "beacon"]
categories: ["code"]
description: "release-please turns Conventional Commits into a standing release PR; merging it is the release, and the whole mechanism is two JSON files and one workflow."
author: "Paul"
---

# How release-please Works

**release-please makes the release a pull request.** Every push to `main` makes it read the commits since the
last release, work out the next version from their Conventional Commit types, and open or update one release PR
holding the version bump and the changelog. Merging that PR is the release: the next run tags it and publishes a
GitHub release. Nobody picks a version number, nobody writes a changelog, nobody pushes a tag.

Three things make that work:

1. **Commit messages carry the version.** `fix:` is a patch, `feat:` a minor, `!` or `BREAKING CHANGE:` a major.
2. **The release PR is the state.** It's rebuilt on every push, so it always shows exactly what would ship.
3. **Merging is the trigger.** A label on the merged PR tells the next run to tag and publish.

This week's Beacon 1.3.0 release went through all of it, so I'll use that as the worked example.

---

## 1. Commit messages carry the version

release-please never asks what changed. It reads the commit subjects on `main` since the last release tag:

| Commit | Bump | Changelog section |
|---|---|---|
| `fix(proxy): route port 5187` | patch: 1.2.0 → 1.2.1 | Bug Fixes |
| `feat: add refresh intervals` | minor: 1.2.0 → 1.3.0 | Features |
| `feat!: drop the v1 config format` | major: 1.2.0 → 2.0.0 | ⚠ BREAKING CHANGES |
| `docs:`, `chore:`, `test:`, `refactor:` | none | hidden |

The highest bump wins. Ten `fix:` commits and one `feat:` give a minor. The table is the default for most release
types; the Java and Python strategies treat `docs:` as releasable too, and `changelog-sections` changes which types
show up.

Commits that don't bump anything don't open a release PR on their own. Beacon showed both cases on the same day:

```text
9b62980 feat: check services on their own at a hierarchical refresh interval (#20)  → release PR opened: 1.3.0
a615987 docs: archive the add-refresh-intervals OpenSpec change (#22)                → release PR unchanged
```

{{< notice type="warning" >}}
The docs "highly recommend" squash merges, and with a squash merge GitHub uses **the PR title as the commit
message.** A PR titled "Refresh intervals" lands on `main` as a
non-conventional commit, and release-please skips it, so there's no release and no changelog line. Lint PR titles,
not just commits.
{{< /notice >}}

---

## 2. The release PR is the state

On every push to `main` the action rebuilds one PR, from a branch named `release-please--branches--main`.
Beacon's 1.3.0 PR changed four files:

```diff
 .release-please-manifest.json   "." : "1.2.0" → "1.3.0"
 version.txt                     1.2.0 → 1.3.0
 CHANGELOG.md                    + ## [1.3.0] … ### Features …
 Resources/Info.plist            <string>1.2.0</string> → <string>1.3.0</string>
```

It isn't a one-off. Push another `fix:` and the same PR is updated: new changelog line, same version (a minor
already covers it). By default it's only rewritten when the release notes change, so a `chore:` push leaves it
alone; `always-update: true` changes that. Push a `feat!:` and it becomes 2.0.0. The open PR is always "what ships if you merge now".
That makes cutting a release a decision about *when*, not *what*.

### Two files drive it

```json
// release-please-config.json — how to release
{
  "bootstrap-sha": "136a64e087d42c7c2587028ee11bb99487512532",
  "packages": {
    ".": {
      "release-type": "simple",
      "extra-files": ["Resources/Info.plist"]
    }
  }
}
```

```json
// .release-please-manifest.json — what was last released
{ ".": "1.3.0" }
```

- **`release-type`** says where the version lives. `node` edits `package.json`, `maven` edits `pom.xml`, and
  `simple` just keeps `version.txt`. Beacon is a SwiftPM app with no package manifest version, so it uses `simple`.
- **`extra-files`** adds files to bump. release-please replaces the version on any line tagged with a marker
  comment:

  ```xml
  <key>CFBundleShortVersionString</key>
  <string>1.3.0</string> <!-- x-release-please-version -->
  ```

- **The manifest** is the last released version, per package. The keys are paths, so one repo can release several
  packages independently: a monorepo is just more entries.
- **`bootstrap-sha`** stops the first run from walking the whole history. Commits before it are ignored. Once
  the first release PR is merged, the last release tag takes over and `bootstrap-sha` is ignored.

### The workflow is one step

```yaml
on:
  push:
    branches: [main]

permissions:
  contents: write       # push the release branch, create tags
  pull-requests: write  # open and label the release PR

jobs:
  release-please:
    runs-on: ubuntu-latest
    steps:
      - uses: googleapis/release-please-action@v5.0.0
        with:
          config-file: release-please-config.json
          manifest-file: .release-please-manifest.json
```

No checkout and no build. release-please doesn't use the `git` CLI; it reads commits and writes the branch, PR,
tag and release through the GitHub API. The action's README also lists `issues: write`. Beacon's workflow runs
without it, and the action still created both `autorelease:` labels on its first run.

---

## 3. Merging is the trigger

One run, two jobs, decided by what it finds:

{{< mermaid >}}
sequenceDiagram
    participant Dev
    participant Main as main
    participant RP as release-please
    participant GH as GitHub

    Dev->>Main: merge feat: PR
    Main->>RP: push event
    RP->>GH: commits since v1.2.0 → next is 1.3.0
    RP->>GH: open/update release PR, label "autorelease: pending"
    Dev->>Main: merge release PR
    Main->>RP: push event
    RP->>GH: merged PR labelled pending? → tag v1.3.0, publish release
    RP->>GH: relabel "autorelease: tagged"
{{< /mermaid >}}

The labels are the handshake. A merged PR carrying `autorelease: pending` means "this was a release, tag it".
After tagging, the label flips to `autorelease: tagged`, so a re-run won't release twice. Beacon's timeline:

```text
merge #20 (feat)          → run: release PR #21 "chore(main): release 1.3.0"
merge #21 (release PR)    → run on 0590c27: tag v1.3.0, GitHub release, changelog as the body
```

The tag also marks where the next scan starts.

---

## Gotchas

{{< notice type="warning" >}}
**The default token doesn't trigger other workflows.** Anything the action creates with `GITHUB_TOKEN` (the release
PR, the tag, the release) won't start workflows listening for `pull_request`, `push: tags` or `release`. That's why
Beacon's release PR said "no checks reported". To build artifacts on release, either give the action a personal
access token (what its README recommends) or add the build as a later step in the same job, gated on the action's
`release_created` output (`releases_created` for "any package", `<path>--release_created` in a monorepo).
{{< /notice >}}

- **Never edit the version by hand.** The manifest is the source of truth. Bump `Info.plist` yourself and the next
  release PR overwrites it, or worse, the two drift apart.
- **Editing the release PR is pointless.** It's rewritten the next time the release notes change. To change the
  notes, change the commits; to force a version, put `Release-As: 2.0.0` in the body of a commit on `main`.
- **Pre-1.0 is different.** `bump-minor-pre-major` defaults to false, so a breaking change at `0.x` takes you to
  `1.0.0`. Set it to true to keep breaking changes on minor bumps until you're ready.
- **No release PR? Check the commit types.** Nothing since the last tag was a `feat`, `fix` or breaking change.

---

## Why it's worth it

The version number stops being a decision and becomes a consequence of what was merged. The changelog is written
as a side effect of writing commit messages you'd write anyway. And because the pending release is a PR, it gets the
same review, history and undo as any other change. Close it and nothing happens. Merge it and you've shipped.
