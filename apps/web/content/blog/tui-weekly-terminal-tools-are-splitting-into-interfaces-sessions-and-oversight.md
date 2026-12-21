---
title: "TUI Weekly: Terminal Tools Are Splitting Into Interfaces, Sessions, and Oversight"
date: "2026-12-21"
description: "This week’s releases span remote terminal continuity, richer coding-agent TUIs, framework wrappers, and tools for watching or coordinating agent runs. The useful question is how they fit into a real terminal workflow, and what you need to trust before installing them."
canonical: "https://tuiweekly.bl0ggers.com/blog/2026-11-11-terminal-roundup-e"
author: Anthony Ettinger
---

## The releases, first

The Nov. 11 release list has a clear cluster: tools are changing how people interact with command-line work, how that work survives a disconnect, and how teams keep track of it.

[dsh-ssh-tui 0.8.5](https://www.npmjs.com/package/dsh-ssh-tui/v/0.8.5) is described as a remote-first terminal UI for DeepSeek Harness, with SSH reconnect, Windows/ConPTY support, and incremental ANSI rendering. That’s a practical combination for someone working through a remote shell: a dropped connection and terminal output that updates in pieces are ordinary workflow conditions, not exotic edge cases. The package summary tells us what it aims to support; it doesn’t tell us how reconnect behaves in every session.

[pi-claude-code 1.6.1](https://www.npmjs.com/package/pi-claude-code/v/1.6.1) takes a different route. It’s a Claude Code-style TUI for Pi, with tool cards, rich diffs, compact mode, a statusline, and themes. That puts the interface itself in the foreground: how tool activity and proposed edits are presented while you work. A diff in a terminal can be useful, but it still has to fit into the review habits people already have.

The [Qodalis React](https://www.npmjs.com/package/@qodalis/react-cli/v/2.4.2), [Angular](https://www.npmjs.com/package/@qodalis/angular-cli/v/2.4.2), [Vue](https://www.npmjs.com/package/@qodalis/vue-cli/v/2.4.2), and [Electron](https://www.npmjs.com/package/@qodalis/electron-cli/v/2.4.2) packages all appear at version 2.4.2. The first three are framework wrappers for the Qodalis CLI terminal engine. The Electron integration is described as adding native file dialogs, clipboard, and shell integration. That’s a different product question from a remote-first TUI: how do you bring a terminal experience into an app people already use?

There are also releases around the work that happens beside the interface. [agentic-coding-harness 0.28.3](https://www.npmjs.com/package/agentic-coding-harness/v/0.28.3) is described as running and watching several coding agents, with normalized events, cost accounting, experiment and variant comparison, external run sources, and replayable artifacts. [@sayknow-cli/tui 0.7.21](https://www.npmjs.com/package/@sayknow-cli/tui/v/0.7.21) is described as a TUI library with differential rendering. These are different layers: one follows runs, another provides a way to render terminal interfaces.

One release deserves a supply-chain pause. The [agmsg 1.7.2 npm package](https://www.npmjs.com/package/agmsg/v/1.7.2) is described as a thin bootstrapper that fetches and runs a canonical Bash installer. The tool’s stated purpose is cross-agent messaging through SQLite. That may be handy, but a bootstrapper that retrieves an installer gives you another trust boundary to inspect. Before running it, check what the installer does, what it downloads, and which local data it can reach. The package summary alone doesn’t answer those questions.

## What fits into a real workflow?

Imagine a developer attached to a remote coding session, switching between reviewing a diff and checking what an agent did. A reconnect-oriented TUI, a coding-agent interface, and a run-monitoring tool might all help, but they solve separate problems. One aims to preserve access to the session, one shapes the interaction, and one provides a record of runs and their costs. Treating them as interchangeable because they all say terminal or agent would make tool selection harder.

There are tradeoffs here. A purpose-built interface can put the useful details close at hand; a wrapper can fit into a framework or desktop application; a plain shell keeps the workflow familiar and leaves interface choices to the user. None of the release summaries establish which approach feels best in use. That depends on the task, the environment, and how much you want a tool to mediate your interaction with a process.

The adjacent releases underline that variety. [mercury-tech-cli 1.0.9](https://www.npmjs.com/package/mercury-tech-cli/v/1.0.9) is described as running multiple AI coding sessions in one terminal, with model and agent choices plus debugging, screen control, and voice dictation. [devin-cli-adapter 1.0.3](https://www.npmjs.com/package/devin-cli-adapter/v/1.0.3) is described as a Paperclip agent adapter that runs the Devin CLI as a local process. And [@shopify-cli-tool/core 1.0.32](https://www.npmjs.com/package/@shopify-cli-tool/core/v/1.0.32) is described as shared headless logic for CLI and desktop applications, with no terminal dependency. The terminal remains one useful surface, not a requirement for every part of command-line tooling.

### Sponsor section

HQTerm keeps SSH sessions alive across disconnects and preserves terminal escape sequences and images. HQTUI is a TypeScript library for building terminal interfaces. These are sponsors, separate from the releases discussed above.

## Sponsors

This episode is supported by [HQTerm](https://hqterm.sh), which keeps SSH sessions alive across disconnects and preserves terminal escape sequences and images, and HQTUI, a TypeScript library for building terminal interfaces ([HQTUI](https://hqtui.com/?utm_source=gitblog&utm_medium=blog&utm_campaign=launch-announcement)). Sponsor messages are separate from the editorial coverage.

This is from [TUI Weekly](https://tuiweekly.bl0ggers.com/blog/2026-11-11-terminal-roundup-e), the weekly terminal roundup with a podcast episode.
