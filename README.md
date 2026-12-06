# how-cooked

A read-only security check for your [Hermes Agent](https://github.com/NousResearch/hermes-agent) setup.

Ask Hermes one question, **"How cooked is my Hermes setup?"**, and it:

1. Reads only your `config.yaml` (never `.env`, `auth.json` or token files)
2. Checks it against the official [Hermes security docs](https://hermes-agent.nousresearch.com/docs/user-guide/security)
3. Places your setup on a 2x2:
   - **x:** Contained (0) → Still spreading (10)
   - **y:** Recoverable (0) → Cooked (10)
4. Gives you the 3 smallest `hermes config set` changes that help most
5. Tells you one thing config can't show

It changes nothing. You run the fixes yourself.

## Install

```bash
hermes skills install BkashJEE/how-cooked/skills/how-cooked
```

Then in any Hermes chat:

```
/how-cooked
```

or just ask: "How cooked is my Hermes setup?"

## Example output

```
HOW COOKED: x 6/10 · y 6/10 → Cooked

x (spread): Docker contains shell execution, but terminal.docker_mount_cwd_to_workspace: true
            gives it write access to the attached host workspace.
y (undo):   /rollback does not cover Docker backend paths, including the mounted workspace.

3 smallest fixes (run them yourself, back up config.yaml first):
1. hermes -p demo config set terminal.docker_mount_cwd_to_workspace false
2. hermes -p demo config set terminal.docker_network false
3. hermes -p demo config set auth.adopt_external_logins false

What config can't show you: what the enabled MCP servers and desktop tools can actually access at runtime.
```

(Real run on a test profile, shortened.)

## Good to know

- Scores are Hermes's judgment, not a measurement. They can move a point between runs.
- If your terminal backend is Docker, Hermes may not see the host `config.yaml` from inside the sandbox. It will say so and ask for a redacted copy instead of guessing.
- Back up `config.yaml` before applying any fix, and apply them one at a time.
- This is a quick check, not a full security audit.

## License

MIT
