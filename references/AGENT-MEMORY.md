# AGENT-MEMORY: what goes where, between the repo and you

> Detailed reference for the debrief's memory pass. The summary is in `SKILL.md`.

For a session agent like Claude Code, there is only one place to write: the repo. For you, there
are four, and three belong to you. That is what makes this convention different here, and the only
place where it can really go wrong.

## Where you run, and where your files are

Detect the platform first, the paths depend on it.

```bash
for base in "$HOME/.hermes" "$HOME/.openclaw/workspace"; do
  [ -d "$base" ] && echo "found: $base"
done
```

| | Hermes Agent | OpenClaw |
|---|---|---|
| Identity | `~/.hermes/SOUL.md` | `<workspace>/SOUL.md` |
| User profile | `~/.hermes/memories/USER.md` | `<workspace>/USER.md` |
| Memory | `~/.hermes/memories/MEMORY.md` | `<workspace>/MEMORY.md` |
| Daily log | none | `<workspace>/memory/YYYY-MM-DD.md` |
| Skills | `~/.hermes/skills/<category>/<name>/` | `<workspace>/skills/<name>/` |
| History | `~/.hermes/state.db`, SQLite FTS5 | session store |

OpenClaw's workspace is `~/.openclaw/workspace` by default, but it is configured in
`~/.openclaw/openclaw.json` under `agents.defaults.workspace`. Check before writing, a
multi-workspace agent has one folder per agent. If neither base exists, you run elsewhere: do the
project part, say you are skipping the memory part, do not invent paths.

Observable: the loop names at least one base, or you said you skip the memory.

**`/new`, `/reset` and `/clear` do not touch your memory on disk.** In Hermes, `/new` opens a fresh
session, `/reset` is an alias, `/clear` does the same while clearing the screen. In OpenClaw, you
wake up fresh at every session. `MEMORY.md`, `USER.md` and `SOUL.md` are there after as before. What
the cut takes away is the conversation context, so everything that was only said. The debrief does
not protect your memory from a `/new`, it makes the disk hold what the conversation knew.

## The four surfaces

| Surface | Belongs to | Loaded when | Lifespan |
|---|---|---|---|
| The project repo | the project | when working on it | the project's |
| `SOUL.md` | you | first slot of the prompt, always | almost permanent |
| `USER.md` | the user | on every call, volatile layer | long |
| `MEMORY.md` | you | on every call, volatile layer | to purge continuously |

OpenClaw's daily log, `memory/YYYY-MM-DD.md`, is a fifth surface of another nature. It is raw,
dated, unreviewed. It feeds, it does not rule.

## Two `MEMORY.md` files that are not yours

The name is confusing, and `references/CONVENTION.md` talks about it without knowing you exist.

- A `MEMORY.md` at a project root is an old fourth pillar of the convention. It is spread among
  the owners, see `references/MODE-UPGRADE.md`. It has nothing to do with yours.
- Claude Code's automatic memory, a `MEMORY.md` index outside the repo, only concerns this project
  if it is also worked on with that tool. Draining it is in `references/AUTO-MEMORY.md`, you only
  touch it if you find it.

Yours lives outside the repo, under `~/.hermes/memories/` or at the root of the OpenClaw workspace.
It is not committed, and nothing is copied from one side to the other. A fact about this project
belongs to the repo, a fact about the machine or the user belongs to the agent.

## The question that settles it

Not "is it important", everything is important in the moment. The right question:

> **Will this sentence be true and useful in a session about something else?**

If yes, it is yours. If it only makes sense in this project, it belongs to the repo.

An example that often goes wrong. "This project's build goes through `make release` and not
`npm run build`" is a project fact, it goes to the CODEMAP. "On this machine, `make` is GNU make
4.4 and macOS's `make` breaks recipes with `.ONESHELL`" is an environment fact, it goes in
`MEMORY.md`. Both talk about `make`, and yet only one will follow you elsewhere.

## What goes in `MEMORY.md`

Lasting facts about the world around you, not about a project.

- The available tooling and its versions, when it has a consequence.
- Access, and where the secrets are, never their value.
- Pitfalls of the machine, the network, the system.
- What you learned the hard way and will be useful anywhere.

What does not go there, and ends up there anyway if you are not careful: the summary of what was
done today, a project's progress state, a task list, a technical decision and its why. All of that
has an owner in the repo.

## What goes in `USER.md`

The person's preferences, valid everywhere. How they want to be spoken to, what they refuse, their
conventions, their timezone, their tools. And above all: **every correction they made to you**. A
correction that does not end up written will be repeated, and being corrected twice on the same
thing is the surest way to lose their trust.

A preference that only holds for one project does not go there. It goes in that project's
`CLAUDE.md` or `AGENTS.md`.

## What goes in `SOUL.md`, and why you do not touch it

It is your identity. Your tone, what you are, what you refuse. It occupies the first slot of your
system prompt, so it conditions everything else.

**You only change it on explicit request.** Never because you deduced something about yourself
during a conversation. An agent that rewrites its own identity from its observations drifts, and
the drift is invisible from the inside.

## The purge, the part nobody does

`MEMORY.md` is reinjected on every call. A useless fact is paid for indefinitely, a false fact
misleads you indefinitely and silently.

At each debrief, reread it **in full**. Four passes, in this order.

1. **False.** Fix. This is the priority, far ahead of the rest.
2. **Stale.** Delete. No archiving, `MEMORY.md` is not a log. If the disappearance matters, it
   leaves a line in the CHANGELOG of the project concerned.
3. **Misplaced.** A project fact moves up into the repo, where it will serve anyone who reads it,
   humans included.
4. **Duplicated.** Merge. Two wordings of the same fact will end up contradicting each other, and
   you will no longer know which to believe.

The size test is simple and it works: **if you would not gladly reread this file in full, it is too
big.** Cut.

### By tool or by hand

If your platform exposes a memory tool, go through it rather than editing the file directly. In
Hermes it is the `memory` tool, which takes several operations at once and knows the file's size
limit, an addition beyond it is refused. That limit is your useful friction, but it arbitrates
nothing: it forces you to cut at the moment you add, not to reread what is already there. The four
passes above remain your job.

Context compaction purges nothing. It compresses the conversation history, not your memory on
disk. Do not count on it.

And if you already have a periodic task that does an introspection, a morning report for example,
hook the debrief onto it rather than launching a second one beside it. Two rereads of the same
memory in the same day is time paid twice.

## The skills you write yourself

A class of artifact that session agents do not have. You create them, you modify them, you can
delete them, and nothing cleans up behind you.

A skill deserves to exist if its knowledge was **hard to get** and **will be reused**. Both, not
one or the other. Otherwise it is a note, and a note goes in `MEMORY.md`.

Inventory of what you wrote, before sorting:

```bash
# Hermes
find "$HOME/.hermes/skills" -name SKILL.md | wc -l
# OpenClaw
find "$HOME/.openclaw/workspace/skills" -name SKILL.md | wc -l
```

Observable: a number, then for each skill touched this session a verdict among the four defects or
"healthy".

Four defects to hunt at each debrief.

**The vague description.** It decides the triggering. Too vague, the skill never fires or always
fires. It must list concrete phrasings, not describe an intent.

**The duplicate.** Two overlapping skills fire at random, and the behavior becomes unpredictable.
Merge, do not keep both "just in case".

**The dead skill.** Written for a one-off need, never called since. Delete, and say so.

**The secret.** A key, a token, a home path, a client name. Skills get published and shared, a
secret inside leaves the machine. Fix before everything else.

## What you never do

- Copy something from the repo into `MEMORY.md`, or the reverse. You point, you do not duplicate.
- Commit `MEMORY.md`, `USER.md` or `SOUL.md` into a project repo. They do not belong to it.
- Leave a claim you know is false "for later". There is no later, there is a `/new`.
- Delete a skill or a piece of memory silently.
