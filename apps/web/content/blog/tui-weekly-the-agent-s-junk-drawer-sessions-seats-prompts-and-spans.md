---
title: "TUI Weekly: The Agent's Junk Drawer: Sessions, Seats, Prompts and Spans"
date: "2026-12-21"
description: "This week's quieter releases are about everything around the coding agent: finding old sessions, switching accounts, writing better prompts, collecting telemetry and adding hooks that can stop an edit. Here's what shipped and what we'd check before installing any of it."
canonical: "https://tuiweekly.bl0ggers.com/blog/2026-11-11-terminal-roundup-d"
author: Anthony Ettinger
---

Earlier this week we covered where agents run and what a terminal should be. Today's batch is smaller and less flashy. It's the tooling that builds up around an agent once you use one every day.

## The releases

- **[opencode-sesh 2.4.1](https://www.npmjs.com/package/opencode-sesh/v/2.4.1)** (npm, Nov 8): a session browser for OpenCode. It lets you search, preview and resume every session across every project, from the terminal or a TUI.
- **[clausona 0.14.1-beta](https://www.npmjs.com/package/clausona/v/0.14.1-beta)** (npm): switches between multiple Claude Code and OpenAI Codex CLI accounts on one machine. The version number says beta, so treat it as one.
- **[editprompt 2.0.0](https://www.npmjs.com/package/editprompt/v/2.0.0)** (npm): write prompts for CLI tools in your favorite text editor.
- **[saymd](https://github.com/kondasviktor/saymd)** (GitHub): turns voice into Markdown prompts for AI coding agents. It's a free, MIT-licensed CLI, and you bring your own key.
- **[ai-otel-setup 1.1.13](https://www.npmjs.com/package/ai-otel-setup/v/1.1.13)** (npm): a one-shot installer that writes OpenTelemetry forwarding config for Claude Code, Codex CLI and Gemini CLI with a single npx command.
- **[egui-pop-editors 0.8.0](https://crates.io/crates/egui-pop-editors)** (crates.io): text and code editors plus a terminal for egui-pop. The terminal runs over a PTY or as a log console, and every edit and session moment is a step the application can veto, rewrite or follow.
- **[reliant-labs/forge](https://github.com/reliant-labs/forge)** (GitHub): a Go + React framework and CLI that includes linters for agent-written code. It also runs as an MCP server.
- **[alterlab-cli 1.0.1](https://www.npmjs.com/package/alterlab-cli/v/1.0.1)** (npm): an npx shim that runs the PyPI `alterlab` package through uvx or pipx.

Also in the feed: [noname](https://github.com/silvertree2010/noname), described as a quiet terminal front end for Claude Code; [utim-cli 2.6.6](https://pypi.org/project/utim-cli/2.6.6/), an agentic coding assistant for the terminal; and [native-agent-api](https://github.com/emreuyguc/native-agent-api), a self-hosted HTTP API for Claude Code and Codex CLI. We covered that remote-agent angle earlier this week. And yes, our 'tui' search also returned a [German business story](https://www.waz.de/wirtschaft/article413581078/air-berlin-comeback-tui-chef-zweifelt-und-attackiert-luftverkehrspolitik.html) about the CEO of TUI, the travel company, doubting an Air Berlin comeback. That one's not a terminal tool.

## Sessions are the new shell history

opencode-sesh is the one we keep coming back to. Shell users already search history with Ctrl-R and keep long-running work in tmux sessions. Agent sessions need the same treatment, because a session holds more than commands. It holds the reasoning, the dead ends and the context you'd have to rebuild if you lost it. Being able to search and resume across projects treats a session as something worth keeping, not something to throw away.

The catch: a searchable archive of every session also includes everything you ever pasted into one. That might be an API key, a stack trace with a hostname in it, or a customer's email. Search makes old sessions useful, and it also makes them easy to dig through.

## The prompt box is the worst editor on your machine

editprompt and saymd both fix the same problem from different directions. editprompt sends you to your real editor, the way `git commit` does. saymd lets you talk and get Markdown back. Our take: long prompts deserve a real editor, and voice works best for the brain-dump first draft. Neither makes a prompt better on its own. They just remove the friction that makes people write lazy ones.

## Identity and telemetry need a second look

clausona addresses a real situation: one laptop, several agent accounts (personal, client, team). The records don't say how it stores or swaps credentials, so that's the first question to answer before trusting a beta with them.

ai-otel-setup is a good idea for team leads who want to see what their agents are doing. Still, read the config it writes before you point it at a collector. Telemetry from coding agents can include more than timings, and you should know what leaves the machine and where it goes.

## Hooks beat code review after the fact

The most interesting architecture this week is in egui-pop-editors. When every edit and session moment is a step the app can veto, rewrite or follow, you have a control point before anything happens, not a diff to review afterward. forge comes at the same goal from the build side with linters aimed at agent-written code. We like both directions. One note of caution: a hook that can rewrite an edit is also a place where an edit can be tampered with, so whoever writes that hook needs the same trust you'd give the agent.

## Shims: two registries, one command

alterlab-cli is an npm package whose job is to run a PyPI package through uvx or pipx. That's convenient, and it also means one install command now depends on two package ecosystems. Know which publisher you're trusting on each side.

## Sponsors

*This episode is supported by our sponsors. Neither made any of the tools above.*

- **HQTerm** keeps SSH sessions alive across disconnects and preserves terminal escape sequences and images.
- **HQTUI** is a TypeScript library for building terminal interfaces.

## Sponsors

This episode is supported by [HQTerm](https://hqterm.sh), which keeps SSH sessions alive across disconnects and preserves terminal escape sequences and images, and HQTUI, a TypeScript library for building terminal interfaces ([HQTUI](https://hqtui.com/?utm_source=gitblog&utm_medium=blog&utm_campaign=launch-announcement)). Sponsor messages are separate from the editorial coverage.

This is from [TUI Weekly](https://tuiweekly.bl0ggers.com/blog/2026-11-11-terminal-roundup-d), the weekly terminal roundup with a podcast episode.
