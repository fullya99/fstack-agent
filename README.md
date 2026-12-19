# fstack-agent

**Your repo remembers, so your agent does not have to.**

A skill that keeps a project's context docs true and short from one session to the next. It works
on **Hermes Agent**, **OpenClaw** and **Codex**, following the
[agentskills.io](https://agentskills.io/specification) standard. On Claude Code, the same thing
exists as a plugin, `fstack`.

One rule: **if a piece of information only lives in the conversation, it does not exist.**

Seven modes. The scripts are Bash and git, with no network call and no MCP server. Only `feedback`
talks to GitHub, after your yes, and `plan` uses the platform's web search. It replaces three
packages, `cloture-agent`, `deep-plan-agent` and `clawd-audit-md-agent`.

## Why

Context docs go false when nobody updates them, or long when everybody appends. The skill gives
each piece of knowledge one owner, checks the docs against the code, and moves overflow to
`archives/` or `docs/`. Nothing true is lost, it just stops costing context.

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

In Hermes, `/fstack-agent <mode>`. In Codex, `$fstack-agent` followed by the mode. In OpenClaw, by
name in the request. Without a mode, the intent decides.
Run `setup` once, `debrief` at the end of a session, `brief` at the start of the next.

## What the convention sets up

Three pillars at the root: `CODEMAP.md` (where is it), `TODOS.md` (what am I doing now) and
`CHANGELOG.md` (what changed, and how to roll back). Plus `docs/`, which only holds what is true, and `archives/`, which absorbs the rest with a header.
A `contexte:convention` block in `CODEMAP.md` declares paths, thresholds and language. The
"Resume state" block of `TODOS.md` is what `brief` reads to resume.

On the agent side, it also tidies what you carry yourself: `MEMORY.md` reread in full at each
debrief, `USER.md` updated with the user's corrections, your auto-created skills with no
duplicates or secrets. `SOUL.md` only moves on explicit request.

## Installation

The skill is a folder, cloned where your platform reads skills and updated with `git pull`.

```bash
# Hermes Agent (the category folder is just filing, the scan is recursive)
git clone https://github.com/fullya99/fstack-agent.git ~/.hermes/skills/housekeeping/fstack-agent
# OpenClaw (workspace elsewhere? see agents.defaults.workspace in ~/.openclaw/openclaw.json)
git clone https://github.com/fullya99/fstack-agent.git ~/.openclaw/workspace/skills/fstack-agent
# Codex, for one project
git clone https://github.com/fullya99/fstack-agent.git .agents/skills/fstack-agent
```

For all your Codex repos, clone into `~/.agents/skills/fstack-agent` instead. Codex also reads
`~/.codex/skills/`, and walks up the tree to find `.agents/skills/`.

### Why clone and not `hermes skills install`

The Hermes scanner (`skills_guard`) rates an instruction to modify `CLAUDE.md` or `AGENTS.md` as
critical (`agent_config_mod`), and a bare mention as low. This skill asks the agent to edit those
files, and `--force` does not lift a `dangerous` verdict from a community source. The old
`cloture-agent` package was refused on 2026-08-13: "BLOCKED (community source +
dangerous verdict, 27 findings). --force does not override a dangerous verdict."

This package gives the same kind of instruction, so the hub installer may refuse it. Not verified, there is no Hermes on the machine where it was built. The scanner is guarding against
memory poisoning, and disguising the names would be scanner evasion, so we do not. Install it
through a clone and read it first. OpenClaw has no content scanner like Hermes's. In Codex, the clone is
the normal route.

## The size budget

Every surface has a target, most have a warning and a blocker. `ctx-audit.sh --budget` measures the
thresholds, the target is a goal. A debrief moves overflow to its owner.

| Surface | Target | Warning | Blocker |
|---|---|---|---|
| root `CLAUDE.md` | 100 lines | 150 | 200 lines or 40,000 chars |
| `TODOS.md` | 150 | 200 lines or 20,000 chars | 300 lines or 30,000 chars |
| resume block of `TODOS.md` | 40 | 50 | 80 |
| `CHANGELOG.md` | 30 entries | 40 entries or 1,000 lines | 60 entries or 1,500 lines |
| **total resume cost** | **450 lines** | 600 | 900 lines or 90,000 chars |

The other surfaces are in `references/BUDGET.md`. A warning that comes back at the next debrief
becomes a blocker. The number only says where to look, what you find there decides the move.

## Configuration

Everything that varies per project lives in one block at the top of `CODEMAP.md`. You set a line,
you never fork a script. Only `version` is required.

```
<!-- contexte:convention
version: 5
profil: app
langue: en
seuils: CODEMAP.md=600, CLAUDE.md=250
exceptions: secret=tests/fixtures/fake_key.txt
-->
```

The marker and the keys stay in French in every project. `seuils` raises a threshold,
`ajourne` freezes a known overshoot, `exceptions` records a judgment already made.
Every key is in `references/PROJECT-CONFIG.md`.

## The scripts, usable on their own

```bash
bash scripts/ctx-init.sh --dry-run      # see what would be created
bash scripts/ctx-audit.sh --strict      # non-zero exit on any warning, not only a blocker, for CI
bash scripts/ctx-truth.sh               # check the docs against the code
```

## Troubleshooting

**"skill not found, do the steps by hand".** The skill could not locate its own scripts. Clone it
under `~/.hermes/skills/`, the OpenClaw workspace `skills/`, or a `.agents/skills/` folder.
`references/RESOLUTION.md` lists every candidate.

**It resolves an old version.** An older copy comes first. Run `git pull` in the folder found.

**The audit flags something you want to keep.** Declare it in the block: `exceptions:` for a
judgment already made, `ajourne:` for an accepted overshoot, `ecarts:` for a departure.

## What it does not do

It has no startup hook and no brief queue, resuming relies on the "Resume state" block of
`TODOS.md`. It does not commit or push on its own, only when your project's rule allows it or you
ask. It does not delete anything on the quiet, and asks when it cannot verify. It has not yet been proven in real conditions on Hermes or OpenClaw.

## License

MIT.
