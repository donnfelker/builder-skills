---
name: hc
description: "Run programs and coding agents in persistent herdr-core terminals with `hc`. Use when running inside herdr-core ($HC_TERMINAL_ID is set) and you need to delegate work to another agent (Claude, Codex, OpenCode, omp, pi) or run agents in parallel; run anything slow (builds, test suites, CI watches, deploys, dev servers) without blocking yourself; ssh sessions; wait on, read, message, or clean up terminals; answer an <hc from=...> message; or run commands and edit files on another machine. Also use when the user mentions hc, herdr core, or herdr-core. For the older `herdr` multiplexer (HERDR_ENV=1), use the herdr skill instead."
allowed-tools: Bash(hc --skill)
---

# hc (herdr-core)

The manual below comes from the installed `hc` binary, so it matches the version on this machine. If it is missing or shows an error, run `hc --skill` and read it before you use any `hc` command.

To change what the person sees in the Herdr window (spaces, tabs, panes), run `herdr-app --skill` first. `hc` does not arrange windows.

!`hc --skill`
