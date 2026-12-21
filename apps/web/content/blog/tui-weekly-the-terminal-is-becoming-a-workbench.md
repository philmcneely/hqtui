---
title: "TUI Weekly: The Terminal Is Becoming a Workbench"
date: "2026-12-21"
description: "This week’s releases put agent tools, notebooks, and system utilities in the terminal. The interesting question is whether each interface makes a real task easier to follow."
canonical: "https://tuiweekly.bl0ggers.com/blog/2026-11-19-terminal-roundup-qwen3"
author: Anthony Ettinger
---

A terminal interface earns its place when it helps someone finish a task without losing the thread. That’s the community-first lens for this week’s release list: start with the work people might bring to these tools, then look at the surfaces they’re building. These records describe releases and packages; they don’t tell us how many people use them or what changed between versions.

## Start with the job

For people managing agent tooling, `arsenal-tui` is described as a terminal UI for cataloging, searching, and editing skills, agents, commands, and rules. The records list versions 0.6.5 and 0.6.6 on Nov. 19, but provide no change details, so the version sequence alone can’t tell us what changed. Still, the stated scope is useful: these are the working parts around an agent, not the agent’s conversation. Sources: https://www.npmjs.com/package/arsenal-tui/v/0.6.5 and https://www.npmjs.com/package/arsenal-tui/v/0.6.6

The same task-first framing applies to data and infrastructure work. `jotter-tui` is described as a Jupyter notebook TUI, while `flashkraft-tui` is an OS image writer terminal application built with Ratatui. Those are concrete, different jobs: working with notebooks and writing OS images. The records don’t establish how either tool handles particular workflows, so the useful question for a prospective user is whether the described terminal workflow matches their own. Sources: https://crates.io/crates/jotter-tui and https://crates.io/crates/flashkraft-tui

For teams living in Atlassian, `@shinick/atlassian` 0.2.0 is described as a unified Jira and Confluence native terminal client and AI agent toolkit, with CLI, TUI, HTTP API, and MCP interfaces. That is a broad set of entry points in one package description. Broad can be convenient, but it also makes permission boundaries worth asking about: which interface accesses what, and how does a user know what an agent can do? The supplied record doesn’t answer those questions. Source: https://www.npmjs.com/package/@shinick/atlassian/v/0.2.0

## Agent work needs context

Several releases focus on making agent activity easier to see or manage. `atm-tui` 0.5.2 is described as a TUI client library for ATM, a coding-agent management tool. `@deepseek-harness-tui/dsh-tui` 0.20.2 is described as an interactive terminal interface for DeepSeek Harness agents, sessions, and tools. `@easbot/agent-tui` has records for 0.3.39 and 0.3.40; its description says the subsystem supports both a standalone CLI and an `easbot tui` entry point. These descriptions point toward interaction and management surfaces, but they don’t document implementation details or changes between versions. Sources: https://crates.io/crates/atm-tui, https://www.npmjs.com/package/@deepseek-harness-tui/dsh-tui/v/0.20.2, https://www.npmjs.com/package/@easbot/agent-tui/v/0.3.39, and https://www.npmjs.com/package/@easbot/agent-tui/v/0.3.40

A pair of small tools takes aim at status and navigation. `terminal-tab-status` 2.0.0 is described as syncing tab titles for AI CLI tools, showing an animated spinner while an AI process runs, a checkmark when it’s done, and clearing the status when the tab is focused. The OpenCode terminal pet package is described as reporting session state to a desktop overlay, so users can see which agent is waiting and jump back to it. Those descriptions make the value legible: fewer missed state changes and less hunting through tabs. Whether that’s worth adding another tool depends on a person’s setup. Sources: https://www.npmjs.com/package/terminal-tab-status/v/2.0.0 and https://www.npmjs.com/package/opencode-ai-terminal-pet/v/1.0.24

The agent-adjacent add-ons are more specialized. `@te-river/opencode-alibabatokenplan` is described as an OpenCode v2 TUI plugin that puts Aliyun Bailian personal quota and discount windows in one panel. The records list 0.2.13, 0.2.14, 0.2.16, and 0.2.17 on Nov. 19; they don’t say why those versions appeared or what changed. A separate Windows bundle, `dsh-ai-terminal-pet` 1.2.37, is described as mirroring DeepSeek Harness Cordis session state into the AI Terminal Pet overlay. Sources: https://www.npmjs.com/package/@te-river/opencode-alibabatokenplan/v/0.2.13, https://www.npmjs.com/package/@te-river/opencode-alibabatokenplan/v/0.2.14, https://www.npmjs.com/package/@te-river/opencode-alibabatokenplan/v/0.2.16, https://www.npmjs.com/package/@te-river/opencode-alibabatokenplan/v/0.2.17, and https://www.npmjs.com/package/dsh-ai-terminal-pet/v/1.2.37

## Interfaces and their boundaries

`@aiwayds/dsh-opentui` 0.23.0 describes itself as a new TUI platform for dsh, built on OpenTUI and Solid and running on Bun. `strata_tui` 0.1.0 is described as a TUI target backend for Strata. A `dsh-tui-workspace-sidebar` release describes a right-side inbox sidebar grouping running, unread, and recent conversations by workspace. These records raise a practical design question: what should stay in the main interface, and what deserves its own backend or sidebar? The descriptions give a direction, not enough evidence to judge the implementations. Sources: https://www.npmjs.com/package/@aiwayds/dsh-opentui/v/0.23.0, https://crates.io/crates/strata_tui, and https://www.npmjs.com/package/dsh-tui-workspace-sidebar/v/0.1.6

One more package, `pi-asterisk-tui` 1.0.0, is described as offering transcript collapse modes, a dashboard, telemetry, and bilingual settings for the Pi coding agent. Those details suggest a focus on controlling how much conversation and status information occupies the screen. Source: https://www.npmjs.com/package/pi-asterisk-tui/v/1.0.0

No Reddit discussions or promotions were included in this batch, so there are no community claims to present as independently verified. The release records give us a map of stated purposes, not proof of adoption, quality, or performance. My take: the most compelling ideas here are the small ones that reduce a specific bit of terminal friction, finding the waiting session, organizing agent instructions, or keeping a notebook workflow close at hand. The follow-up question for every package is simple: does it make the next action clearer, and can the user understand what it can access?

## Sponsors

HQTerm keeps SSH sessions alive across disconnects and preserves terminal escape sequences and images. HQTUI is a TypeScript library for building terminal interfaces.

## Sponsors

This episode is supported by [HQTerm](https://hqterm.sh), which keeps SSH sessions alive across disconnects and preserves terminal escape sequences and images, and HQTUI, a TypeScript library for building terminal interfaces ([HQTUI](https://hqtui.com/?utm_source=gitblog&utm_medium=blog&utm_campaign=launch-announcement)). Sponsor messages are separate from the editorial coverage.

This is from [TUI Weekly](https://tuiweekly.bl0ggers.com/blog/2026-11-19-terminal-roundup-qwen3), the weekly terminal roundup with a podcast episode.
