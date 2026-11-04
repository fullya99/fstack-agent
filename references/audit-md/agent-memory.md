# Your memory, and why you do not write to it

Loaded when a line of your memory touches the audited subject. Verified on 2026-08-23 against the
Hermes Agent and OpenClaw documentation.

## The three layers, and who owns what

| Layer | Hermes | OpenClaw | Who writes it |
|---|---|---|---|
| identity | `~/.hermes/SOUL.md` | `<workspace>/SOUL.md` | the operator, once |
| profile | `~/.hermes/memories/USER.md` | `<workspace>/USER.md` | you, from what they tell you about themselves |
| memory | `~/.hermes/memories/MEMORY.md` | `<workspace>/MEMORY.md` | you, continuously |
| log | none | `<workspace>/memory/YYYY-MM-DD.md` | you, through the day |
| project | `AGENTS.md`, `CLAUDE.md`, `.hermes.md` | the workspace's `AGENTS.md` | the project team |

The last row is the only one this skill modifies. The other four are read.

In Hermes, memory is reinjected into the system prompt **on every turn**, not only at session
start. A false line there costs more than a false line in a project file. That is exactly why it is
not corrected blindly.

## Why you do not write to it

**Judge and party.** An audit that fixes your own memory no longer has an outside judge. You would
be the author of the rule, the one who checks it and the one who rewrites it. The report means
nothing anymore, and the operator has nothing left to approve.

**The attack vector.** Injecting instructions into an agent's memory is the first malicious skill
case listed by OWASP in its Top 10 of agentic skills. Install scanners rate this write as critical,
and the verdict cannot be bypassed. Their caution is warranted: Snyk's ToxicSkills audit, in
February 2026, found 13.4% critical defects across 3,984 public skills scanned.

**The consequence for you.** A skill that wrote to `MEMORY.md` would not officially install
anywhere. This one does not write there, and it explains to nobody how to do it.

## What you do instead

You compare, you show, you let them decide.

```
Your memory says  : "deployment goes through the deploy.sh script"
The repo says     : deploy.sh no longer exists, replaced by .github/workflows/deploy.yml
Proof             : find . -name deploy.sh → 0
```

Three forms of contradiction deserve a flag.

- **Your memory contradicts a line of the repo.** You show both and their dates. Often the memory
  is more recent, and it is the repo that needs fixing.
- **Your memory restates what the repo already says.** Duplicate. Two copies always diverge. You
  propose keeping the repo's, because it is versioned and reviewed.
- **Your memory carries a project rule.** It is out of place: it would apply to every project. You
  propose moving it into the repo's instructions file.

In all three cases, the output is one report line and one question. Never a write.

## The size limit, and what it does not do

Hermes enforces a hard limit of about 2,200 characters on `MEMORY.md`, refusing additions beyond
it. It is a ceiling, not a cleanup: nothing rereads the memory to remove what has become false.

In other words, the memory fills up then blocks, and what is false in it stays. Flagging
contradictions is therefore useful even when the ceiling is not reached, and most of all when it
is.

## The session boundary

A `/new` in Hermes, a fresh session in OpenClaw, and the conversation context disappears. The
memory on disk does not move. Only a `/quit --delete` removes the history.

For this skill, that means one practical thing: your evidence table lives in the conversation, and
it does not survive. An audit is done in one go. If it must be interrupted, write the report to a
project file before stopping, not to your memory.
