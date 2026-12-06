---
name: how-cooked
description: Read-only security check of your own Hermes setup. Reads only config.yaml, places the setup on a 2x2 (Contained → Still spreading, Recoverable → Cooked), and gives the 3 smallest `hermes config set` changes that help most. Never opens .env, auth.json or token files, and never changes anything. Use when someone asks "how cooked is my Hermes setup?", "is my Hermes safe?", or wants a quick security check of their config.
version: 1.0.0
author: BkashJEE
license: MIT
metadata:
  hermes:
    tags: [security, config, audit, read-only]
    category: security
---

# how-cooked

One question: **how cooked is my Hermes setup?**

This skill reads your Hermes `config.yaml`, compares it with the official Hermes security docs, and puts your setup on a 2x2. Then it gives you the 3 smallest changes that move you the most toward safe. It changes nothing.

## When to Use
- The user asks "how cooked is my setup?", "is my Hermes safe?", "check my Hermes security", or `/how-cooked`.
- After installing a new plugin, MCP server, gateway or terminal backend, to see what changed.

## Hard rules (never break)
1. **Read only one file: `config.yaml`.** Find it with `hermes config path` (it respects the active profile). Do not open any other file in the Hermes home folder.
2. **Never open, print, cat, grep or summarise secrets**: `.env`, `auth.json`, anything with `token`, `key`, `secret`, `credential` or `password` in its name, or any OAuth/session file. If a config value looks like a secret (long random string, `sk-…`, `ghp_…`, `xox…`), write `[redacted]` instead of the value.
3. **Change nothing.** No `hermes config set`, no edits, no installs, no restarts. Only print the commands for the user to run.
4. If you cannot read `config.yaml` (for example the terminal runs inside Docker and can't see the host file), say so and ask the user to paste a redacted copy. Do not guess.

## Steps
1. Run `hermes config path` and read that one file.
2. Check it against the Hermes security docs: https://hermes-agent.nousresearch.com/docs/user-guide/security (fetch the page if web tools are on; otherwise use what you know and say so).
3. Look at what decides how far damage can spread and how easy it is to undo, for example:
   - terminal backend (local vs docker/ssh/modal sandbox) and command approval mode
   - which toolsets are on (terminal, file, browser, code execution, delegation)
   - MCP servers and plugins, and what each can reach
   - messaging gateways and who is allowed to talk to Hermes (allowlists)
   - checkpoints / rollback, and anything that writes outside the working folder
   - secret redaction and logging settings
4. Score the setup on two axes, 0 to 10:
   - **x: Contained (0) → Still spreading (10)**: how far a bad command or a poisoned web page could reach.
   - **y: Recoverable (0) → Cooked (10)**: how hard it would be to undo the damage.

## Output (keep this exact shape)
```
HOW COOKED: x <n>/10 · y <n>/10 → <Contained & Recoverable | Spreading but Recoverable | Contained but Cooked | Cooked>

x (spread): <one line why, naming the setting>
y (undo):   <one line why, naming the setting>

3 smallest fixes (run them yourself, back up config.yaml first):
1. hermes config set <key> <value>   # <what it changes>
2. hermes config set <key> <value>   # <what it changes>
3. hermes config set <key> <value>   # <what it changes>

What config can't show you: <one thing, e.g. what your MCP servers or plugins really do at runtime>
```

- Only suggest keys that exist in the user's `config.yaml` or in the official docs. If you are not sure a key exists, say "check the docs" instead of inventing one.
- Scores are a judgment, not a measurement. They can move a point between runs.

## Gotchas
- Profiles: each profile has its own `config.yaml`. `hermes -p <profile> config path` shows which one you are checking.
- Docker terminal backend: the sandbox may not see the host's `config.yaml`. Use a profile with the local backend for the check, or paste a redacted copy.

## Changelog
- 1.0.0 (2026-12-06): first public version.
