---
title: "Keep Your macOS Quick Actions in Git"
date: 2026-12-13T19:10:00+11:00
publishDate: 2026-12-13
draft: false
layout: "post"
tags: ["macos", "automator", "quick-actions", "homebrew", "shellcheck", "bash"]
categories: ["coding"]
description: "A Finder Quick Action is just a folder of plists wrapped around a shell script, so keep the script in Git, generate the bundle, and test it like any other code."
author: "Paul"
---

A Finder Quick Action is a folder with two XML plists in it, wrapped around a shell script. So don't keep the folder as your source. Keep the script, generate the bundle from it, and shellcheck, test and review it like any other code. That's how [prule/macos-utilities](https://github.com/prule/macos-utilities) works: each right-click action is a short script, and a new Mac gets all of them from a clone and two install scripts.

```bash
git clone https://github.com/prule/macos-utilities.git
cd macos-utilities
./install-deps.sh   # brew bundle
./install.sh        # copy the workflows, turn on built-in services
```

![Finder's right-click menu on two PNG screenshots, with Quick Actions → Convert to WebP highlighted](convert-to-webp.webp)

## What's in it

| Right-click | Action |
|---|---|
| images | Convert to WebP, Convert to WebP (800px wide), Round Corners, Strip Metadata |
| videos | Convert to GIF |
| PDFs | Shrink PDF |
| files | Copy Contents, Copy SHA-256 |
| anything | Open in VS Code, Clean Zip, Clean Zip (Timestamped), Remove Quarantine |
| folders | New Terminal at Folder (built into macOS, switched on by the installer) |

Each one shows a notification with its result. There's also a separate `finder-defaults.sh` for path bar, status bar, file extensions and screenshot location. It's opinionated, so the installer leaves it for you to run.

## What a Quick Action is on disk

When you save a Quick Action, Automator writes it to `~/Library/Services/<Name>.workflow`. Finder shows it as one file, but it's a bundle:

```
Convert to WebP.workflow/
└── Contents/
    ├── Info.plist       # menu name, which app it shows in, which file types it accepts
    └── document.wflow   # the actions, including your shell script as a string
```

`Info.plist` puts the item in the menu and says what it's offered for:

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

`document.wflow` holds a **Run Shell Script** action, and the script is stored as a string in `COMMAND_STRING`. Everything else in it is boilerplate: action versions, UUIDs, the window position Automator last drew it at.

## Write the script, generate the bundle

My first version kept the `.workflow` folders in the repo and edited them in Automator. It works for one action. By the tenth, the real code is hidden in XML strings, every edit means a round trip through Automator, and the diffs are mostly noise.

So now each action is a plain script in `scripts/`, with two header lines:

```bash
#!/usr/bin/env bash
# name: Convert to WebP
# accepts: image
for f in "$@"; do
  cwebp -quiet -q 80 "$f" -o "${f%.*}.webp"
done
notify "Converted $# image(s)"
```

`./build.py` reads every script and writes `quick-actions/<name>.workflow`. `name` becomes the menu item. `accepts` maps to the Automator input type and the file types Finder offers it for:

```python
ACCEPTS = {
    "image": (f"{FILES}.image", "public.image"),
    "movie": (f"{FILES}.movie", "public.movie"),
    "pdf": (f"{FILES}.PDF", "com.adobe.pdf"),
    "file": (FILES, "public.data"),
    "folder": (FILES, "public.folder"),
    "any": (FILES, "public.item"),
}
```

The rest is Python's `plistlib` writing the same two dictionaries Automator would. Two details make the output worth committing:

- **Fixed UUIDs.** Automator gives every action random UUIDs. The generator derives them from the action name with `uuid5`, so rebuilding an unchanged script produces identical bytes and an empty diff.
- **Selected files as arguments.** The script action gets `inputMethod: 1`, Automator's **Pass input: as arguments**, so the selection arrives as `"$@"`. The default is stdin.

The generated bundles are committed too, so installing needs nothing but `cp`.

### A shared prelude

Every script gets `scripts/lib/prelude.sh` put in front of it:

```bash
set -euo pipefail
export PATH="/opt/homebrew/bin:/usr/local/bin:$PATH"

notify() {
  osascript -e 'on run argv' -e 'display notification (item 2 of argv) with title (item 1 of argv)' -e 'end run' "$title" "$1" >/dev/null
}
```

- **PATH.** Automator doesn't load your shell profile, so Homebrew tools aren't found. Homebrew lives in `/opt/homebrew/bin` on Apple Silicon and `/usr/local/bin` on Intel, and listing both works on either.
- **`set -e`.** When a command fails, Automator shows an alert with the error, which is the feedback you want.
- **`notify` passes text as arguments.** Building the AppleScript as a string breaks the first time a file name contains a quote. With `on run argv`, the file name is never parsed as code. The generator sets `$title` to the action's name.

Shared code that isn't for every action goes in with `# include: lib/<file>.sh`. Clean Zip and Clean Zip (Timestamped) are the same script, and the timestamped one sets `STAMPED=1` before the include.

{{< notice type="warning" >}}
Automator runs `/bin/bash`, which on macOS is still bash 3.2 from 2007. No associative arrays, no `mapfile`, no `${var,,}`, and under `set -u` an empty `"${array[@]}"` is an unbound-variable error. Write for 3.2, or set the shell to `/opt/homebrew/bin/bash` and add bash to the Brewfile.
{{< /notice >}}

## Dependencies: a Brewfile

```ruby
brew "webp"        # cwebp: Convert to WebP, Convert to WebP (800px wide)
brew "exiftool"    # Strip Metadata
brew "ffmpeg"      # Convert to GIF
brew "ghostscript" # Shrink PDF
brew "imagemagick" # Round Corners
```

`install-deps.sh` checks that Homebrew is installed and runs `brew bundle --file Brewfile`. Everything else uses tools macOS ships: `sips`, `pbcopy`, `shasum`, `zip`, `xattr`.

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

It removes the old copy first so a file deleted from the bundle doesn't stick around. `${dest:?}` stops `rm -rf` running against `/` if the variable is ever empty.

{{< notice type="warning" >}}
Downloading the repo as a zip from GitHub puts the quarantine flag on every file, and macOS may refuse to run the workflows. `git clone` doesn't set it. If you did use the zip: `xattr -dr com.apple.quarantine ~/Library/Services/*.workflow`. Once installed, the Remove Quarantine action does the same from the right-click menu.
{{< /notice >}}

## Built-in services: switch on, don't rebuild

One idea was a Quick Action to open a terminal in a folder. macOS already has one. Terminal ships **New Terminal at Folder** and **New Terminal Tab at Folder**, both off by default, buried in **System Settings → Keyboard → Keyboard Shortcuts → Services**.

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

`install.sh` runs this after copying the workflows.

{{< notice type="note" >}}
`pbs.plist` isn't documented, and the entry names are whatever macOS chose. To add another service, tick it once by hand, run `defaults read pbs NSServicesStatus`, and copy its name into the list.
{{< /notice >}}

## Checks

`test.sh` runs by hand, from a pre-commit hook, and in GitHub Actions on Ubuntu. Three checks:

**Shellcheck the script that ships, not just the source.** The test pulls `COMMAND_STRING` out of each built bundle and shellchecks it. That's the prelude, the includes and the action together, the exact text Automator will run:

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

**The bundles match the scripts.** `./build.py --check` builds into a temp folder and compares it with `quick-actions/`. Edit a script and forget to rebuild, and the check fails. This is what the fixed UUIDs buy you.

**Run what can run on Linux.** The zip actions use nothing Mac-only except the notification, so the test stubs `osascript` with an empty script on PATH and runs the real embedded scripts against test files:

```bash
run "Clean Zip" "$tmp/work/My Folder"
listing=$(unzip -Z1 "$tmp/work/My Folder.zip")
[[ $listing == *"My Folder/keep.txt"* ]] || fail "zip is missing keep.txt"
[[ $listing != *.DS_Store* && $listing != *._keep* ]] || fail "zip has Finder junk: $listing"

run "Clean Zip" "$tmp/work/My Folder"
[[ -f "$tmp/work/My Folder 2.zip" ]] || fail "second Clean Zip did not create 'My Folder 2.zip'"
```

It covers the space in the name, the Finder junk, not overwriting, `Archive.zip` for several items and the timestamp format. The actions that call `sips`, `exiftool`, `ffmpeg`, `gs` or `magick` get shellcheck only. Those you try on a Mac.

## How to add an action

1. Write `scripts/<name>.sh` with `# name:` and `# accepts:` headers.
2. Add any tool it needs to the Brewfile and a row to the README.
3. Run `./build.py`, then `./install.sh`, and try it in Finder.
4. Run `./test.sh`, and commit the script and the built bundle together.

No Automator, and the diff shows the script change, not a changed string in a plist.
