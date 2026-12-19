---
name: fstack-agent
description: "Keeps a project's context docs true and short from one session to the next, whatever its type or size, for Hermes Agent, OpenClaw and Codex. Seven modes: setup installs the convention, plan writes a sourced plan that carries its own resume, debrief wraps up the session before a context reset, brief says where we left off, check tests AGENTS.md and CLAUDE.md against the code, upgrade brings an old convention up to date, feedback drafts an issue for the maintainer. Three pillars CODEMAP.md, TODOS.md and CHANGELOG.md, plus docs/ and archives/, set by the contexte:convention block, and the agent's own memory tidied at each debrief. Triggers on: wrap up, end of session, debrief, resume, where were we, brief me, make a plan, plan this, check the AGENTS.md, the docs are bloating, TODOS is too long, archive what is stale, living docs, upgrade the convention, feedback, report a bug in fstack, session feedback, open an issue on fstack. Not for writing or editing prose, that is style-redaction."
license: MIT
platforms: [linux, macos, windows]
version: 1.0.0-rc.8
author: fullya99
metadata:
  hermes:
    tags: [memory, skills, documentation, session, housekeeping, context-budget, planning, audit]
---

# fstack-agent

> The repo alone must be enough to resume work. What only lives in the conversation does not exist.

You run continuously, but your session resets. What is not written before that moment does not
exist after it. Load the style skill before writing, `style-redaction-agent` or `style-redaction`.
If it is missing: direct tone, no em dash, no semicolon, the project's prose language.

## The base

- Three pillars at the root: `CODEMAP.md` (where), `TODOS.md` (now), `CHANGELOG.md` (what changed).
- `CLAUDE.md` or `AGENTS.md` holds what is always true, short, with no state and no narrative.
- `docs/` only holds what is true. `archives/` absorbs the rest, with a header, and is never read as a source of truth.
- The `contexte:convention` block (`version: 5`), in `CODEMAP.md`, declares the real paths, the profile and the thresholds.
- In front of every line, ask: who owns this sentence?
- A state that matters is written in the repo when it is decided, not at the end of the session.

## Choose the mode

In Hermes, the skill is invoked with `/fstack-agent <mode>`. In Codex, with `$fstack-agent`
followed by the mode. In OpenClaw, by name in the request. Without a given mode, the intent decides.
Read the mode's file in full, that file only, before the mode's first move: without it, you play
the procedure from memory, and a pass measured on 2026-11-02 ran the debrief check before having opened it.

| Mode | Intent | Read |
|---|---|---|
| setup | install the convention, the kit is missing | `references/MODE-SETUP.md` |
| debrief | end of a task, handover to a fresh session, the docs are bloating | `references/MODE-DEBRIEF.md` |
| brief | start of session, where we left off, generic restart prompt | `references/MODE-BRIEF.md` |
| plan | make a plan, frame an idea | `references/MODE-PLAN.md` |
| check | `CLAUDE.md` or `AGENTS.md` too long or wrong | `references/MODE-CHECK.md` |
| upgrade | bring an old convention up to date | `references/MODE-UPGRADE.md` |
| feedback | report a bug or a snag in fstack-agent, session feedback | `references/MODE-FEEDBACK.md` |

Not this skill: writing or fixing a text, that is the style skill. Adding a feature or fixing a
bug needs no mode. A `CLAUDE.md` to rewrite from scratch without a check goes through `references/BUDGET.md`.

## Resolve `$SKILL`, once per session

The scripts live in the skill, not in the project. You work from the project, so a relative path
does not resolve. Resolve the path before the first call:

```bash
ANCESTORS="$(d="$PWD"; while [ "$d" != "/" ]; do echo "$d/.agents/skills/fstack-agent"; d="$(dirname "$d")"; done)"

SKILL="$(IFS='
'; for d in \
  $(find "$HOME/.hermes/skills" "$HOME/.openclaw" -maxdepth 4 -type d -name fstack-agent 2>/dev/null) \
  $(find skills -maxdepth 2 -type d -name fstack-agent 2>/dev/null) \
  $ANCESTORS \
  "$HOME/.codex/skills/fstack-agent" "$HOME/.agents/skills/fstack-agent" \
  "$HOME/.claude/skills/fstack-agent"; do
  [ -f "$d/scripts/ctx-audit.sh" ] && echo "$d" && break
done)"
[ -n "$SKILL" ] || echo "skill not found, do the steps by hand without the script"
```

Observable: `$SKILL` points to a folder that contains `scripts/ctx-audit.sh`. The first `find` covers
Hermes and OpenClaw, the second a moved workspace, `$ANCESTORS` Codex. The order: `references/RESOLUTION.md`.

## After a compaction

A mode file that was read is now just a summary once the context is compacted. A mode in progress
continues by rereading its `references/MODE-*.md` file, never from memory.

## Your agent memory

Your memory is reinjected on every call, and nothing purges it by itself. A false fact misleads you
on every session, silently. The debrief makes you reread all of it. Each sentence has one owner,
and only one:

| What you just learned | Where it goes |
|---|---|
| a fact about this project, a decision, a project rule | the repo: map, page, ADR, `CLAUDE.md` or `AGENTS.md` |
| a lasting user preference, valid everywhere | `USER.md` |
| a lasting fact about the machine, access, pitfalls | `MEMORY.md` |
| who you are, your tone, your refusals | `SOUL.md`, on explicit request only |

`MEMORY.md`, `USER.md` and `SOUL.md` live outside the repo and are never committed there. No
project fact is written in `MEMORY.md`. Details, purge passes and tidying of your skills in
`references/AGENT-MEMORY.md`. With none of these files on the machine, do the project part, say
you are skipping the memory part and do not invent paths.

## Orchestrate

The main session frames, arbitrates and validates. It delegates to isolate noise, to run in
parallel or to get a fresh reviewer, and stays in the session for back-and-forth and quick edits.
What it delegates goes to the cheapest role that meets its done criterion: `explorer`, `tester`, `runner`, `builder`,
`researcher`, `expert`, `reviewer`. Hand it to the platform's sub-agents if there are any,
otherwise split into steps checked one by one. Roles, criteria and brief in `references/DELEGATION.md`.

## Invariants

- Nothing true is lost. What leaves a surface goes to `archives/` with its reason, never a silent deletion.
- No commit or push without the operator, no secret in a tracked file.
- `archives/` is only read through `ctx-archaeology.sh`.
- An external search tool speeds things up, it is never a prerequisite.
- No doc written from an assumption, no known false claim left for later.
- Do not touch `SOUL.md` on your own initiative, do not delete a skill or a piece of memory without saying so.
- The language follows the style skill, otherwise the one declared by the `contexte:convention` block.

## References

| File | When to read it |
|---|---|
| `references/MODE-*.md` | one file per mode, the one in the table above |
| `references/AGENT-MEMORY.md` | debrief: what goes where between the repo and your memory, tidying your skills |
| `references/DELEGATION.md` | delegate to a role, or split into steps without sub-agents |
| `references/MULTI-REPO.md` | parent with submodules, several repos |
| `references/AUTO-MEMORY.md` | the project is also worked on with Claude Code, drain its automatic memory |
| `references/HARD-RULES.md` | a rule that must hold: deny, hook, CI or judgment |
| `references/CONVENTION.md` | specification of the three pillars and the owner of each piece of knowledge |
| `references/PROJECT-CONFIG.md` | each key of the `contexte:convention` block, default and example |
| `references/BUDGET.md` | thresholds, the move for each file that overflows, `CLAUDE.md` without a check |
| `references/ZONES.md` | when a directory deserves its map |
| `references/DOCS-SYSTEM.md` | organization of `docs/`, ADRs, index |
| `references/ARCHIVING.md` | archive, correct or delete, log rotation |
| `references/PROJECT-PROFILES.md` | adapt the convention to the project type |
| `references/HANDOFF.md` | the "ready for a fresh context" test |
| `references/RESOLUTION.md` | the `$SKILL` loop returns empty or the wrong version |
| `references/plan/PLAN.md` | write a plan, skeleton and task format |
| `references/plan/EXECUTION.md` | execute a plan, team and delegation by platform |
| `references/plan/PROMPT.md` | a block to paste into a fresh session, if asked |
| `references/plan/RESEARCH.md` | research phase of a plan |
| `references/plan/PLAN-TYPES.md` | triage, sections specific to each type |
| `references/audit-md/four-layers.md` | choose where a `CLAUDE.md` block goes |
| `references/audit-md/ranking-criteria.md` | settle a borderline ranking case |
| `references/audit-md/anti-patterns.md` | justify a deletion |
| `references/audit-md/templates.md` | template for a root file and a page |
| `references/audit-md/agent-files.md` | the repo declares sub-agents |
| `references/audit-md/agent-memory.md` | a line of your memory touches the audited subject |
| `templates/` | templates for the pillars, zones, ADRs and the plan |

## Scripts

All are called with `bash "$SKILL/scripts/<name>"`.

| Script | Role |
|---|---|
| `ctx-init.sh` | detects the terrain, creates what is missing without overwriting anything |
| `ctx-audit.sh` | measures the surfaces and checks the convention |
| `ctx-rotation.sh` | rotates the logs |
| `ctx-archive.sh` | moves a file to `archives/` with its header |
| `ctx-archaeology.sh` | the only door for reading `archives/` |
| `ctx-upgrade.sh` | simulates then applies the move to version 5 |
| `ctx-truth.sh` | checks the docs against the code |
| `ctx-feedback.sh` | privacy filter and context facts for a feedback issue |
| `ctx-common.sh` | shared functions, not called on its own |
| `check-refs.sh`, `check-agents.sh` | dead references, agent declarations |
