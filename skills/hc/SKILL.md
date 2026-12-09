---
name: hc
description: 'Runs coding agents and programs in herdr-core terminals with `hc`, and lets them talk to each other. Spaces, tabs, and panes can be named, and agents in any of them can message back and forth. Use when the user wants to talk to, message, ask, or hand work to an agent in another pane, tab, or space (by name or by number); run agents (Claude, Codex, OpenCode, omp, pi) in parallel; run something slow (builds, tests, deploys, dev servers, ssh) without blocking; wait on, read, or close a terminal; reply to an <hc from=...> message; or work on another machine. Phrases: "tell the other pane", "ask the agent in space 2", "message the api pane", "send this to the frontend tab", "check on the other agent", "run this in another terminal", "hc", "herdr core". For the older `herdr` multiplexer (HERDR_ENV=1), use the herdr skill instead.'
allowed-tools: Bash(hc --skill)
---

# hc (herdr-core)

The manual below comes from the installed `hc` binary, so it matches this machine's version. If it is missing or shows an error, run `hc --skill` before using any `hc` command.

Talking to an agent in another pane, tab, or space is an `hc` job. When the user names one ("the api pane", "the research space"), use that name to find its terminal, then message it. Replies come back as `<hc from=...>` messages; answer them with `hc` too. Run `herdr-app --skill` first only to create, move, or rearrange spaces, tabs, or panes.

!`hc --skill`
