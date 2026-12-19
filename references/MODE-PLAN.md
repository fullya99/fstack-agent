# Mode PLAN

> **The contract**: a plan anchored in the real terrain, sourced on recent material, validated by
> the operator before being written, put through a counter-review, and that carries its own restart
> notes section so it can be executed without further exchange. This mode plans, it does not execute.

Before writing, load the `style-redaction-agent` skill, or `style-redaction` if it is there. If it is missing, apply the language declared by
the project's `contexte:convention` block, a direct tone, no phrasing that smells of generated
text.

Order: 0 triage, 1 research, 2 exploration, 3 questions, 4 the plan, 5 execution and restart.

## When this mode applies

| Situation | What you do |
|---|---|
| Idea to turn into a plan, subject with a real surface (code, infra, docs, migration, investigation) | The six phases, in order |
| Task of two steps and three files | You say so, propose adding them to `TODOS.md`, no plan |
| Simple change, question answered by reading a file | You answer directly |
| End of session, tidying the repo | Mode DEBRIEF, not this one |

If the request fits no row, say so rather than forcing a plan.

## The six phases

### Phase 0. Triage

Two minutes, without reading code.

- **The type**: feature, fix, migration, overhaul, infrastructure, documentation, investigation,
  non-code. Two possible types, take the more constraining. Sections and pitfalls in
  `references/plan/PLAN-TYPES.md`.
- **The environment**: git repo or not, stack from the manifests (`package.json`,
  `pyproject.toml`, `go.mod`, `Cargo.toml`, `pom.xml`, `*.csproj`...), test, lint and build
  commands actually present, context convention in place (`CLAUDE.md`, `AGENTS.md`, `CODEMAP.md`,
  `TODOS.md`, `docs/`). Blank terrain, you note it and move on.
- **The external surface**: lib, API, provider, behavior that may have moved. With no surface,
  phase 1 is skipped and the plan says so in black and white.

**End of phase**: you state the type, the stack and the external surface in three lines.

### Phase 1. Research

Only if the external surface is real. A fan of researcher sub-agents if the
platform has any (`researcher` role, see `references/DELEGATION.md`), one axis each, all launched in
the same turn, three to five axes. Never one agent searching everything. Without sub-agents, you
search one axis after the other, with the same output contract.

Each claim comes back with its link and date. Past six months, it is flagged as possibly stale. An
agent that finds nothing writes "not found", never a guess.

**Source order.** Official documentation first, then native web search, then MCP search connectors
if the session has any. An MCP server is never a prerequisite. A subagent does not always see the
parent's tools: without them, it uses native search. The agent writes in its report which tool it
actually used, and the plan notes "native search" when that is the case. Order of sources, tools by platform
and output contract in `references/plan/RESEARCH.md`.

**End of phase**: each axis returned facts with link and date, or "not found".

### Phase 2. Exploration

Explorer sub-agents (`explorer` role) on the zones that triage and research pointed to. They return paths,
symbols and facts, not impressions. You cross-check by command (`ls`, `grep -n`, `wc -l`) every
path and number that will enter the plan. Without subagents, you explore yourself. Blank terrain,
you read only the language's conventions.

**End of phase**: every cited path and symbol was seen in the real repo.

### Phase 3. Questions

The phase the operator lives through, it stays light.

- Five questions at most, in one pass, each with its default answer stated. "ok for all" is
  enough.
- Plain language, no implementation jargon.
- A question is asked only if the answer changes the plan. Otherwise you decide and write the
  assumption.
- A decision that changes the plan but that nobody can make now, because information is missing,
  is neither invented nor silently postponed. It is written
  `DECISION NEEDED: <question> | options | what depends on it` at the place in the plan it
  blocks. The counter-review closes it with the operator.
- You propose, the operator decides, you never widen the scope alone.
- You end with five lines of restatement. **Nothing is written before the yes.**

**End of phase**: an explicit yes, or corrections that you integrate and resubmit.

### Phase 4. The plan

**Location.** The folder declared by the `contexte:convention` block (key `plans:` if present).
Otherwise, if `.hermes/plans/` exists, the plan goes there, Hermes uses it as the native folder for its
`/plan`. Otherwise `plans/<slug>.md` at the project root, slug in lowercase and hyphens. Never outside the
project. On a small task, propose adding the steps to the existing tracker.

A task is its result and its end criterion, its steps are optional. For a Feature, Migration or
Refactor, task 0 writes the acceptance tests first, shows them failing, and stops for a human
reread (`references/plan/PLAN-TYPES.md`).

Write from `templates/plan.md`. Skeleton, task format and prohibitions ("TBD", invented path,
step without verification) in `references/plan/PLAN.md`, type-specific sections in
`references/plan/PLAN-TYPES.md`.

**The `Deviation log` section is mandatory.** Every prerequisite gate that was forced has its entry with its
reason. Nothing forced, the section says "no deviation" and stays in the plan.

**The new gate, verify before writing.** Any splitting assumption like "these batches share no
file" is proven by the real file list of each batch, then by the intersection:

```bash
comm -12 <(sort batch-a.txt) <(sort batch-b.txt)
```

An empty output allows parallel work. A non-empty output puts the two batches in series, or those
files move into a batch of their own. The claim "no common file" enters the plan only with this
check done.

**One role per batch.** Each batch of the split carries a role among
`explorer`, `tester`, `runner`, `builder`, `researcher`, `expert`, `reviewer`. You take the lowest
that meets the batch's done criterion and write the reason in one line if you go up. Rules for
grading, for recovery after failure and for the brief are in `references/DELEGATION.md`. At most
five agents in parallel, never two on the same files. Without subagents on the platform, the split
becomes a series of verified steps, one batch at a time.

**The counter-review, before returning the plan.** A sub-agent in the reviewer role, in a fresh context, rereads
the plan and challenges its assumptions. Without subagents, you do the pass yourself, rereading
the plan as a stranger. Method:

1. Extract the challengeable assumptions: lib versions and flags, API or service behavior,
   compatibilities, resource and cost estimates, points marked "to confirm", decisions like "X
   does not support Y". Note the source section of each.
2. Verify them by research, never from memory: primary source (official doc, issue, changelog), in
   parallel, with the phase 1 degradation. Assumptions about the repo are verified by command.
3. Rank each finding:

| Level | Criterion |
|---|---|
| Blocker | False assumption that breaks the plan as is or violates an irreversible constraint |
| Major | Unverified or partly false, redesign or bug likely |
| Moderate | Simpler alternative or precision to add, does not block |
| Validated | Confirmed by a primary source |

A finding fits in one entry: identifier `F-01`, severity, what is false, source with link,
concrete action. No finding of taste, no marginal issue to pad the list, no "Validated" without a
source.

4. Annotate the plan: a `Counter-review` section with the table of unvalidated findings. Each
   finding is **integrated** (the plan section changes, you cite it) or **rejected** (reason
   written). A finding without a written decision forbids returning the plan. The validated ones
   are listed in one line.

**End of phase**: the plan file exists at the planned location,
`grep -nE 'TBD|TODO|to check|DECISION NEEDED|DÉCISION À PRENDRE'` finds nothing in it, the
counter-review has no Blocker or Major without a written decision, the interfaces close in both
directions (`references/plan/PLAN.md`, section 2), and each batch has its role.

### Phase 5. Execution and restart

These platforms read the plan itself, there is no prompt to paste into a fresh session. The plan's
Restart notes section is enough to restart, and execution follows the writing or comes in a later
brief. The team, delegation by platform and the parallelism rule are in `references/plan/EXECUTION.md`.

If the operator still wants a block to paste into a fresh session, the anatomy, wording and example
are in `references/plan/PROMPT.md`. It is produced in the chat, never a file of its own. The plan's
`Execution prompt` section holds a copy when one was produced, otherwise it points to the Restart
notes.

**End of phase**: the plan's Restart notes section is up to date and the start is explicit.

## Restart notes, kept by the executor

The plan's Restart notes section is not frozen at writing. The executor updates it at the end of each
batch: current state, next unchecked task, what is validated and not redone, terrain status
command. The step boxes are checked at the same time. Each step handed to an
agent asks for it in plain words.

## Invariants

- Nothing is written before the operator's yes at the end of phase 3.
- Every path or symbol is verified in the real repo first, so the plan never cites what does not exist.
- Every step has a verification criterion, so the executor knows when it is done.
- Two batches are called independent only with the real file list in hand.
- A plan with a Blocker or Major finding is returned only with a written decision on it.
- No MCP tool is a prerequisite: you degrade and say so in the plan.
- The mode makes no commit and no push, and modifies no file except the plan.
- A plan lives inside the project.

## References, to load as needed

| File | When to read it |
|---|---|
| `references/plan/RESEARCH.md` | Order of sources, tools by platform (Hermes, OpenClaw), degradation, axes, output contract |
| `references/plan/PLAN-TYPES.md` | The eight types, their sections and their pitfall |
| `references/plan/PLAN.md` | Skeleton, task format, prohibitions |
| `references/plan/EXECUTION.md` | Execute the plan, team, delegation by platform |
| `references/plan/PROMPT.md` | Prompt to paste into a fresh session, if the operator wants it |
| `references/DELEGATION.md` | Roles, grading, brief and parallelism rules |
| `templates/plan.md` | Phase 4 template |
