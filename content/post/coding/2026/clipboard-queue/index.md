---
title: "Clipboard Queue: Stop Typing in Your Demos"
date: 2026-12-10T20:56:00+11:00
publishDate: 2026-12-10
draft: false
layout: "post"
tags: ["macos", "swift", "swiftui", "tooling", "demos", "screen-recording"]
categories: ["coding"]
description: "A macOS menu-bar app that feeds a prepared list to the clipboard one item at a time, so live demos and screen recordings show every command arriving whole and correct."
author: "Paul"
---

Don't type in demos. Prepare the commands beforehand, then paste them one at a time. Clipboard Queue is a small macOS menu-bar app that makes that painless: it holds an ordered list of text, puts the current item on the clipboard, and `⌃⌥→` loads the next one. Paste, hot key, paste, hot key. Every command arrives whole, correct and in order.

{{< notice type="info" title="GitHub" >}}
https://github.com/prule/clipboard-queue — native SwiftUI, macOS 14+, no dependencies. Build it with one script, no Xcode project needed.
{{< /notice >}}

![Clipboard Queue main window](main-window.webp "The eight-command Git demo list, with the first command on the clipboard and the next one shown below it")

## Why

Typing live is slow and fragile. One typo and the room is watching you debug a missing quote instead of hearing the point you came to make. Screen recordings are worse: viewers sit through you typing, mistyping, backspacing and trying again, and you either re-record or spend an evening cutting it out.

The usual workaround — a notes file in another window, copy, switch, paste, switch back — is barely better. It's all context switching, and on a shared screen everyone watches you do it.

With a queue, the prep happens once, before you're on. During the demo your hands do two things: `⌘V` and `⌃⌥→`.

## How it works

- **The queue owns the clipboard.** Whenever the cursor moves, the current item is written to the system clipboard. An ordinary paste in any app inserts it.
- **You advance it.** `⌃⌥→` next, `⌃⌥←` back, or the controls in the menu-bar popover and main window. Clicking a row jumps straight to it.
- **Nothing runs by accident.** A pasted item carries no trailing newline. The command sits at the prompt until you press Return, which leaves you a beat to explain what it's about to do.
- **It steps aside when you copy.** Copy a URL mid-demo and the queue parks rather than fighting you for the clipboard. `⌃⌥→` resumes on the same step, so the one you hadn't pasted yet isn't skipped.
- **End of list.** Stop on the last item, or loop back to the first. Your choice in Settings.

The menu bar shows your position (`3/8`), so you know how far through the demo you are without opening anything.

## Example: a Git demo

Create a list, open **Edit items**, and paste one command per line:

```bash
git init demo && cd demo
echo "# Demo" > README.md
git add README.md
git commit -m "First commit"
git switch -c feature/greeting
echo "Hello" >> README.md
git commit -am "Add greeting"
git log --oneline --graph --all
```

On stage: focus the terminal, then `⌘V`, Return, `⌃⌥→` — eight times. If you lose your place, `⌃⌥←` steps back.

{{< notice type="tip" >}}
Items are single lines. Join a multi-line snippet with `&&` or `;`, or split it into several items.
{{< /notice >}}

## What it deliberately doesn't do

The original design had every `⌘V` paste the current item *and* advance the queue on its own. That needs a system-wide event tap and Accessibility permission — a scary prompt for a clipboard helper, and an app watching every keystroke. I dropped it. You paste, then advance yourself. One extra key press buys an app that needs no special permissions at all; the global hot keys use Carbon's `RegisterEventHotKey`, which doesn't require any.

It also doesn't sync, doesn't keep clipboard history and doesn't phone home. Lists live in `~/.clipboardqueue/lists.json`.

## Getting it

```bash
git clone https://github.com/prule/clipboard-queue.git
cd clipboard-queue/ClipboardQueue
./build.sh
open "build/Clipboard Queue.app"
```

You need macOS 14 or later and the Command Line Tools (`xcode-select --install`). The first launch creates the Git demo list from the screenshot, so you can try it straight away. Note that it puts that list's first item on your clipboard as soon as it starts.
