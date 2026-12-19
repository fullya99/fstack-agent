# Delegating by roles

The main session orchestrates. It keeps the framing, the arbitration, the irreversible decision
and the validation. What is worth delegating goes to a role. Valid for any project and any
language.

**Delegate for three reasons**: parallel work on independent batches, a noisy task whose output
would clutter the session, a fresh reviewer.

**Stay in the session** for:
- back-and-forth with the operator, where each answer steers the next move
- phases that share one context, where a fresh agent would read it all again
- a quick edit, a rename, a one-line fix: a new agent costs more than the change

A role is not an installed agent. It is a piece of work with its end criterion. When the platform
has sub-agents, you hand it to one of them, with the brief below. When it has none, you hold it
yourself as a separate step, and you check its criterion before moving to the next one.
Hermes exposes `delegate_task`, OpenClaw has no officially documented delegation tool as of today,
Codex depends on its version. Look at what your session offers before choosing.

## The roles

| Role | Model weight | Tools | For |
|---|---|---|---|
| `explorer` | light | read and Bash | find, read, inventory, count, summarize a bounded file |
| `tester` | light | read and Bash | run tests, linters and check scripts, return the raw output |
| `runner` | intermediate | all | mechanical action already decided: rename, supplied patch, regeneration |
| `builder` | intermediate | all | implement a framed change, with its tests and docs |
| `researcher` | intermediate | web, read and the session's research tools | external information, sourced and dated |
| `expert` | the most capable available | all | unknown root cause, migration, security, delicate code |
| `reviewer` | the most capable available | no write, Bash only to run checks | adversarial review of a diff against its criteria, always fresh |

The model weight is an intent. The platform owns the choice of model, these agents route to
several providers, and the skill requires none.

## Choosing

The lowest role that meets the end criterion. A failure goes up one notch once, then the
orchestrator takes over again. A heavier model as a sub-agent is requested explicitly, it is never
the default.

Cross-check an `explorer` or `tester` output before acting: require paths and numbers, rerun a
`grep` or a `wc` on whatever commits the next step. A cheap role that chains turns on a
multi-step task ends up costing more than one notch above: the light weight for a closed contract
(find, count, run), not for an investigation.

## The brief

A sub-agent starts with zero context. It sees neither the conversation, nor the plan, nor the
decisions already made. Everything it must know goes through the brief, in four elements, in this order:

1. The spec: what we want, in a few lines.
2. The exact paths: files to read, files to write.
3. The end criterion: a command that passes, or an observable fact.
4. The "aim short" instruction.

A fact the orchestrator measured goes into the brief with its command and date. Without them it
is written as "reported" and the role rechecks it before building on it.

**The reviewer's package.** A bare `git diff` shows neither new files nor the index state. The
orchestrator prepares the package outside the repo and passes it by path:

```bash
P=<temp folder>/review; mkdir -p "$P"
git status --porcelain > "$P/state.txt"
git diff HEAD > "$P/diff.patch"
# diff --no-index returns 1 on any difference, so xargs returns 123 on a correct package:
# this code judges nothing, count the package files against state.txt.
git ls-files --others --exclude-standard -z | xargs -0 -r -I{} git diff --no-index /dev/null {} >> "$P/diff.patch"
git status --porcelain | cksum > "$P/fingerprint.txt"   # the tree must not move during the review
split -b 60000 "$P/diff.patch" "$P/slice-"               # a read caps around 25,000 tokens
```

The brief names the project's invariants to check first (secrets, remote writes, exit codes,
what `AGENTS.md` or `CLAUDE.md` forbids), before the general correctness pass, and tells the
reviewer to read the repo's `REVIEW.md` if it exists. At the end, the fingerprint is recomputed: if
it changed, the review covered another tree. A fresh reviewer then rereads only what changed since
the fingerprint, in a single round. The third round is not launched: the orchestrator takes over
and says what stays open.

**The reviewer's brief without a diff** (new or never reviewed pages). The package is the sources
of truth, not a patch. Sections of the brief:

- Pages: the paths to review, each claim to be checked against reality.
- Sources to set against them: scripts, run logs, the tree, the code, with paths.
- Forbidden: what the reviewer must not open (the conversation notes, the archives, other pages).
- Already known: gaps already found and fixed, so they are not reported again.
- Known false positives: an archive is six lines longer than the original, the provenance header
  that `ctx-archive.sh` adds. Line numbers cited in a dated note describe the file that day. A
  sentence marked as a dated state is not a standing claim.
- Return format: per false or stale sentence, the quote, the proof (path and line or command), a
  verdict. A rule written as a fact is a claim: "every script does X" is checked script by script.

The report comes back in three lines, then the requested detail:

```
Done: <what is finished>
Left: <what is not done>
Surprises: <what the brief did not anticipate>
```

## The limits

- Never two agents on the same files.
- At most five agents in parallel.
- An agent does not launch an agent.
- An agent does not commit and does not push.
- Beyond about 200 tool calls, an agent stops with a checkpoint.
- An agent that writes goes through the platform's edit tools, never a heredoc or `sed -i` in the shell.

## Without sub-agents

The doctrine becomes a split into steps. Each step has its end criterion, checked before moving to
the next, and you hold the roles one after the other. The review is the only step that does not
replay in the same context: do it in a fresh session if the platform allows, otherwise reread the
diff cold, after setting aside what you know about it, and look for what breaks.

## Setting the effort

Setting the model and the effort of the main session depends on the platform. High effort on the
orchestrating session and a lighter model on the mechanical roles is the right shape, but the
skill does not set it for you. Keep the platform's default effort first, and raise it when the
default failed on your work. Look for the setting in your platform's configuration, and keep no
precise model identifier in a project file: it goes stale.
