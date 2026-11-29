# fstack-agent

A skill that keeps a project's context docs true and short from one session to the next. It works
on **Hermes Agent**, **OpenClaw** and **Codex**, following the
[agentskills.io](https://agentskills.io/specification) standard.

The idea fits in one sentence: **if a piece of information only lives in the conversation, it does
not exist.** Your session resets, and what was not written before is gone after.

It replaces three packages, `cloture-agent`, `deep-plan-agent` and `clawd-audit-md-agent`. One
folder to install, one to update. On Claude Code, the same thing exists as a plugin, `fstack`.

## The seven modes

| Mode | What it does |
|---|---|
| `setup` | installs the convention in a project, overwriting nothing |
| `plan` | writes a sourced plan, validated before it is written, that carries its own resume |
| `debrief` | wraps up the session before a context reset, and rereads your agent memory |
| `brief` | says where we left off, reading only what is strictly needed |
| `check` | shortens `CLAUDE.md` or `AGENTS.md`, proving each line against the code |
| `upgrade` | brings an old convention up to date, on a branch, losing nothing |
| `feedback` | turns a session into a privacy-filtered issue for the maintainer, sent only on your yes |

In Hermes, `/fstack-agent <mode>`. In Codex, `$fstack-agent` followed by the mode. In
OpenClaw, by name in the request. Without a mode, the intent decides.

## What the convention sets up

Three pillars at the project root.

| File | Question |
|---|---|
| `CODEMAP.md` | Where is it, and what touches what? |
| `TODOS.md` | What am I doing now? |
| `CHANGELOG.md` | What changed, and how do I roll back? |

Plus `docs/`, which only holds what is true, and `archives/`, which absorbs the rest with a header.
A `contexte:convention` block in `CODEMAP.md` declares the project's paths, thresholds and
language. Each file has a size budget measured by a script, because docs that are true but too long
are lost docs.

On the agent side, it also tidies what you carry yourself: `MEMORY.md` reread in full at each
debrief, `USER.md` updated with the user's corrections, your auto-created skills with no
duplicates or secrets. `SOUL.md` only moves on explicit request.

## Installation

The skill is a folder. It goes where your platform reads its skills, through a clone, and updates
with a `git pull`.

**Hermes Agent**

```bash
git clone https://github.com/fullya99/fstack-agent.git \
  ~/.hermes/skills/housekeeping/fstack-agent
```

The category folder is just filing, the scan is recursive. Hermes exposes the skill as a command
as soon as it is installed.

**OpenClaw**

```bash
git clone https://github.com/fullya99/fstack-agent.git \
  ~/.openclaw/workspace/skills/fstack-agent
```

If your workspace is not at the default location, check `agents.defaults.workspace` in
`~/.openclaw/openclaw.json`.

**Codex**

```bash
git clone https://github.com/fullya99/fstack-agent.git \
  .agents/skills/fstack-agent
```

For all your repos, clone into `~/.agents/skills/fstack-agent` instead. Codex walks up the
directory tree to find `.agents/skills/`. Invoke it with `$fstack-agent`.

### Why clone and not `hermes skills install`

Hermes's official installer refused the old `cloture-agent` package, and there is no way around it.
Measured on 2026-08-13 on a real installation:

```
Decision: BLOCKED - Blocked (community source + dangerous verdict, 27 findings).
--force does not override a dangerous verdict.
rules: agent_config_mod, hermes_config_mod
```

Neither `--force`, nor `--yolo`, nor adding the repo to the trusted repos lifts a `dangerous`
verdict. The scanner is not wrong on the substance: a skill that tells the agent to reread and
fix its memory, and whose scripts write context files, carries the signature of a memory
poisoning attack. This package carries the same signature, so it would probably be blocked the
same way. That is not verified, there is no Hermes on the machine where it was built. Disguising
the names would be scanner evasion, so we do not. A skill that tidies your agent memory is
installed by reading it, through a clone.

OpenClaw documents no scan of this kind, the clone is enough. In Codex, the clone is the normal
route.

## The scripts, usable on their own

Bash and git are enough. No dependency, no MCP server, no network access.

```bash
bash scripts/ctx-init.sh --dry-run      # see what would be created
bash scripts/ctx-audit.sh --budget      # measure the budget of each surface
bash scripts/ctx-audit.sh --strict      # non-zero exit if a blocker remains, for CI
bash scripts/ctx-truth.sh               # check the docs against the code
bash scripts/ctx-rotation.sh --dry-run  # see what log rotation would move
bash scripts/ctx-upgrade.sh             # simulate the move to version 5
bash scripts/check-refs.sh --format=md CLAUDE.md AGENTS.md   # dead references
```

## What it does not do

It does not summarize your session, the goal is to make the repo exact. It does not commit, does
not push, does not delete anything on the quiet. It does not guess: what it cannot verify, it asks.
It has not yet been proven in real conditions on Hermes or OpenClaw, install it by reading it.

## License

MIT.
