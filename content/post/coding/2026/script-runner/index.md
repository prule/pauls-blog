---
title: "ScriptRunner: Your Scripts in the macOS Menu Bar"
date: 2026-12-16T19:40:00+11:00
publishDate: 2026-12-16
draft: false
layout: "post"
tags: ["macos", "swift", "swiftui", "menu-bar", "shell", "yaml"]
categories: ["coding"]
description: "A small macOS menu bar app that turns a folder of shell scripts and a YAML file into a menu, with a notification for each result and a log for every run."
author: "Paul"
---

I keep a handful of scripts I run every day: free a port a dev server left behind, pull every repo, clean up Docker, copy my IP. Opening a terminal for each one is friction, and remembering arguments is worse. [ScriptRunner](https://github.com/prule/script-runner) puts them in the menu bar. You describe the menu in one YAML file, click an item, and a notification tells you how it went.

![The ScriptRunner menu, with a Mac submenu open on "Copy local IP address"](menu.webp)

![A notification reading "✅ Copy local IP address — Copied 192.168.1.167"](notification.webp)

It's MIT licensed and builds from source with `./build.sh` (macOS 13+, Xcode).

## The menu is a YAML file

```yaml
items:
  - name: Dev
    items:                  # an item with `items` is a submenu, nested to any depth
      - name: Free port 3000
        script: kill-port.sh
        args: [3000]
      - name: Pull all repos in ~/projects
        script: git-pull-all.sh
        args: [~/projects]
  - separator
  - name: Copy local IP address
    script: local-ip.sh
```

Each item has a `name`, plus either a `script` or a nested `items` list. Script paths are relative to the scripts folder. The same script can appear several times with different `args`, which is how one `kill-port.sh` becomes "Free port 3000" and "Free port 8080".

The file is read again each time you open the menu, so an edit shows up on the next click, with no restart. If the YAML is broken, the menu says where instead of going blank, for example `⚠️ items[2] needs a 'name'`.

## The result is the last line of output

When a script finishes, the notification shows ✅ or ❌ with the exit code, plus the last line the script printed. That one convention makes scripts menu-friendly: end with a summary.

```bash
#!/usr/bin/env bash
# Copies this Mac's local network IP address to the clipboard.
set -euo pipefail
iface=$(route -n get default 2>/dev/null | awk '/interface:/ {print $2}')
ip=$(ipconfig getifaddr "${iface:-en0}" || true)
if [[ -z "$ip" ]]; then
  echo "No network connection" >&2
  exit 1
fi
printf '%s' "$ip" | pbcopy
echo "Copied $ip"
```

The full output, stdout and stderr, goes to a log file per run in `~/Library/Logs/ScriptRunner/`. **Open Logs** in the menu takes you there.

## How a script runs

Every run is:

```bash
zsh -l -c 'exec "$0" "$@"' <script> <args...>
```

- **`-l` gives you your login PATH.** Apps launched from Finder don't see what your shell profile sets up, so Homebrew tools would be missing without it.
- **Arguments are passed as written.** No shell expansion, so nothing in the YAML is reinterpreted.
- **`exec` replaces zsh with your script.** The process ScriptRunner tracks is your script, not a wrapper shell, so Stop delivers SIGTERM to the right place.

While anything runs, the menu bar icon becomes an hourglass and a **Stop &lt;name&gt;** item appears for each running script. Several can run at once. Quitting the app stops them all.

## Long-running scripts need a little care

Some scripts are meant to run until you stop them, like keeping the Mac awake, an SSH tunnel or a file watcher. SIGTERM goes to one process, so a script that starts another command and waits will die and leave that command running. Two fixes cover most cases.

Hand over with `exec` when the script ends in one long-running command:

```bash
#!/usr/bin/env bash
echo "Tunnel to db.example.com open"
exec ssh -N -L 5432:localhost:5432 db.example.com
```

Use a trap when there are several:

```bash
#!/usr/bin/env bash
trap 'kill $(jobs -p) 2>/dev/null' TERM EXIT
some-server &
some-watcher &
wait
```

{{< notice type="tip" >}}
If ScriptRunner crashes, nothing sends SIGTERM, and macOS doesn't kill orphaned children. Because of the `exec`, a script's `$PPID` is the app itself, so a script can watch it. The keep-awake recipe is one line: `exec caffeinate -di -w "$PPID"`.
{{< /notice >}}

## Recipes to start from

The repo ships a `recipes/` folder you can copy and point the app at. That's the menu in the screenshot.

| Script | What it does |
| --- | --- |
| `docker-cleanup.sh` | Removes stopped containers, unused networks and build cache. `--all` also removes unused images. Never touches volumes. |
| `git-pull-all.sh <folder>` | Fast-forwards every repo in a folder. Skips and reports any with local changes. |
| `kill-port.sh <port>` | Stops whatever is listening on a port. |
| `xcode-clean.sh` | Deletes DerivedData and simulators with no installed runtime. |
| `brew-upgrade.sh` | `brew update`, `upgrade`, `cleanup`. |
| `keep-awake.sh` | Keeps the Mac awake until stopped. |
| `local-ip.sh` | Copies your local IP to the clipboard. |
| `disk-free.sh` | Shows free space on the startup disk. |

One limit: a script can't ask for input. stdin is empty, so anything that prompts, `sudo` included, fails.

## Under the hood

It's a SwiftUI `MenuBarExtra` app of roughly 300 lines. The YAML parsing and command building live in a separate `ScriptRunnerCore` module with no macOS-only code, which is the part the tests cover.
