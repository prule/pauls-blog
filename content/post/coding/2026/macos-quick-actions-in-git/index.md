---
title: "Keep Your macOS Quick Actions in Git"
date: 2026-12-05T19:10:00+11:00
publishDate: 2026-12-05
draft: true
layout: "post"
tags: ["macos", "automator", "quick-actions", "homebrew", "shellcheck", "webp"]
categories: ["coding"]
description: "A Finder Quick Action is just a folder of plists, so it can live in a Git repo with a Brewfile, an install script and shellcheck in CI, like any other code. Built-in services can be switched on from the same script."
author: "Paul"
---

A Finder Quick Action is a folder with two XML files in it. That means it can live in a Git repo, get reviewed in a diff, be checked by shellcheck in CI, and be installed on a new Mac with two commands. I've started collecting mine in [prule/macos-utilities](https://github.com/prule/macos-utilities). So far it converts images to WebP from the right-click menu, and turns on the built-in "New Terminal at Folder" item that macOS ships switched off.

```bash
git clone https://github.com/prule/macos-utilities.git
cd macos-utilities
./install-deps.sh   # brew bundle
./install.sh        # copy the workflows, turn on built-in services
```

## What a Quick Action is on disk

When you save a Quick Action, Automator writes it to `~/Library/Services/<Name>.workflow`. Finder shows it as one file, but it's a bundle:

```
Convert to WebP.workflow/
└── Contents/
    ├── Info.plist       # menu name, which app it shows in, which file types it accepts
    └── document.wflow   # the actions, including your shell script as a string
```

Both are plain XML plists. `Info.plist` is what puts the item in the menu:

```xml
<key>NSMenuItem</key>
<dict>
    <key>default</key>
    <string>Convert to WebP</string>
</dict>
<key>NSRequiredContext</key>
<dict>
    <key>NSApplicationIdentifier</key>
    <string>com.apple.finder</string>
</dict>
<key>NSSendFileTypes</key>
<array>
    <string>public.image</string>
</array>
```

`document.wflow` holds a **Run Shell Script** action, and the script itself is stored in `COMMAND_STRING`. Git sees an ordinary folder, so commit it as it is.

## The WebP action

I covered why WebP and how `cwebp` works in [Stop Serving PNG](/pauls-blog/post/coding/2026/webp/). The Quick Action wraps the same command:

```bash
export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"
for f in "$@"; do
  cwebp -q 80 "$f" -o "${f%.*}.webp"
done
```

Select one or more images in Finder, right-click, then **Quick Actions → Convert to WebP**. Each `.webp` is saved next to its original.

Two details matter here:

- **Pass input as arguments.** In the Run Shell Script action, set **Pass input** to **as arguments** so the selected files arrive as `"$@"`. The default is stdin.
- **Set PATH yourself.** Automator doesn't load your shell profile, so a bare `cwebp` isn't found. Homebrew lives in `/opt/homebrew/bin` on Apple Silicon and `/usr/local/bin` on Intel. Putting both on PATH works on either Mac, so you don't hardcode one person's setup into a shared repo.

## Dependencies: a Brewfile

Each utility needs some tool, and `brew bundle` already solves that problem:

```ruby
# Brewfile
brew "webp" # cwebp, for Convert to WebP
```

`install-deps.sh` checks that Homebrew is installed and runs `brew bundle --file Brewfile`. A new utility adds one line to the Brewfile.

## Install: copy the bundles

```bash
dest="$HOME/Library/Services"
mkdir -p "$dest"

for wf in quick-actions/*.workflow; do
  name=$(basename "$wf")
  rm -rf "${dest:?}/$name"
  cp -R "$wf" "$dest/"
done
```

It removes the old copy first so a renamed or deleted file inside the bundle doesn't stick around. `${dest:?}` stops `rm -rf` running against `/` if the variable is ever empty.

{{< notice type="warning" >}}
Downloading the repo as a zip from GitHub puts the quarantine flag on every file, and macOS may refuse to run the workflows. `git clone` doesn't set it. If you did use the zip: `xattr -dr com.apple.quarantine ~/Library/Services/*.workflow`.
{{< /notice >}}

## Built-in services: switch on, don't rebuild

My next idea was a Quick Action to open a terminal in a folder. macOS already has one. Terminal ships **New Terminal at Folder** and **New Terminal Tab at Folder**, both off by default, buried in **System Settings → Keyboard → Keyboard Shortcuts → Services**.

That checkbox is a preference, and preferences can be scripted. Each service's state lives in `NSServicesStatus` in `~/Library/Preferences/pbs.plist`:

```bash
on='{ enabled_context_menu = 1; enabled_services_menu = 1; presentation_modes = { ContextMenu = 1; ServicesMenu = 1; }; }'

services=(
  "com.apple.Terminal - New Terminal at Folder - newTerminalAtFolder"
  "com.apple.Terminal - New Terminal Tab at Folder - newTerminalTabAtFolder"
)

for svc in "${services[@]}"; do
  defaults write pbs NSServicesStatus -dict-add "\"$svc\"" "$on"
done

/System/Library/CoreServices/pbs -flush
```

- **`-dict-add`** changes only these entries, so services you've already set keep their settings.
- **`ContextMenu = 1`** puts the item at the top level of the right-click menu, not under **Services**.
- **`pbs -flush`** makes the services system reread its settings. If Finder still doesn't show the items, `killall Finder`.

`install.sh` calls this script after copying the workflows, so a new Mac gets both from one command.

{{< notice type="note" >}}
`pbs.plist` isn't documented, and the entry names are whatever macOS chose. To add another service, tick it once by hand, run `defaults read pbs NSServicesStatus`, and copy its name into the list.
{{< /notice >}}

## Checks: shellcheck the script inside the plist

The awkward part is that the real code lives as a string inside an XML file, where no linter will find it. So `test.sh` pulls it out:

```python
for wf in sorted(glob.glob("quick-actions/*.workflow")):
    with open(f"{wf}/Contents/document.wflow", "rb") as fh:
        doc = plistlib.load(fh)
    for item in doc["actions"]:
        params = item["action"].get("ActionParameters", {})
        if "COMMAND_STRING" not in params:
            continue
        script = f"#!{params['shell']}\n{params['COMMAND_STRING']}"
        subprocess.run(["shellcheck", "-"], input=script, text=True, check=True)
```

Loading the plist also catches a broken file. Drop the quotes from `"$f"` and the check fails, which is the bug that bites the first time someone converts `My Screenshot.png`.

The same script shellchecks the repo's own `.sh` files and runs in three places:

- `./test.sh` by hand
- a pre-commit hook (`git config core.hooksPath .githooks`)
- GitHub Actions on every push, on Ubuntu, since it only needs Python and shellcheck

## How to add a utility

1. Build it in Automator. It saves to `~/Library/Services/`.
2. Copy the `.workflow` folder into `quick-actions/`.
3. Add its tool to the Brewfile and a row to the README.
4. Run `./test.sh`.

Edit in Automator, not by hand. `document.wflow` carries UUIDs and layout data you don't want to hand-maintain. Review the result with `git diff`, since the script change shows up as a changed string in the plist.
