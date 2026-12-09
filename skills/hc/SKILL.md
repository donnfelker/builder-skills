---
name: hc
description: 'Runs coding agents and programs in herdr-core terminals with `hc`, and sends messages between them. Use when the user wants to talk to, message, or hand work to an agent in another pane, tab, or space; run agents (Claude, Codex, OpenCode, omp, pi) in parallel; run something slow (builds, tests, deploys, dev servers, ssh) without blocking; wait on, read, or close a terminal; reply to an <hc from=...> message; or work on another machine. Phrases: "tell the other pane", "ask the agent in space 2", "send this to Codex", "check on the other agent", "run this in another terminal", "hc", "herdr core". For the older `herdr` multiplexer (HERDR_ENV=1), use the herdr skill instead.'
allowed-tools: Bash(hc --skill)
---

# hc (herdr-core)

The manual below comes from the installed `hc` binary, so it matches this machine's version. If it is missing or shows an error, run `hc --skill` before using any `hc` command.

Talking to an agent in another pane, tab, or space is an `hc` job: find its terminal and message it. Run `herdr-app --skill` first only to create, move, or rearrange spaces, tabs, or panes.

!`hc --skill`
