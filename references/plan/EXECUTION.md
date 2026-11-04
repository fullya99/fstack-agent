# Executing the plan

There is no fresh session to open and no block to paste after a context reset. The plan runs
directly, right after it is written or in a later brief, by a team of agents or by one agent alone
depending on what the platform allows.

## The plan's Restart notes section

The plan carries a "Restart notes" section, in place of the execution prompt of the Claude Code
variant. It holds what an executor must know without having followed the earlier phases: the path
of the plan itself named as the source of truth, the locked decisions restated in plain words, what
is not touched, the invariants, the team's makeup and each member's role, and the step where things
stand.

This section is not frozen at writing. It is updated as execution goes: the current step advances,
a surprising state is noted in it, a decision that moved is corrected in it. An executor who picks
up the plan three days later reads it first and knows where to resume without rereading the whole
history.

## The team

Roles and their grading are in `references/DELEGATION.md`. Three to five agents, no more. Beyond
that, the pilot spends more time coordinating than moving forward.

- **The pilot.** Sequences the batches, opens the verification gates, does not code the big batches
  itself so as to keep its attention on scheduling.
- **The implementers.** One per independent batch, each starts knowing nothing of the rest.
- **The reviewer.** Fresh context, it sees only the diff produced and the criteria of the task
  concerned. Its mandate stops at what breaks the code's correctness or a requirement written in
  the plan. Style and personal preference stay outside its mandate, otherwise it always finds some
  and execution drifts into over-engineering to satisfy remarks that did not matter.

## In Hermes, delegation

The team is requested through `delegate_task`, with `goal`, `context`, `max_iterations` (50 by
default), `role` (`leaf` or `orchestrator`) and `background`. Three sub-agents run in parallel by
default, adjustable in the configuration.

The number one trap of this platform: **the sub-agent starts with zero context.** It sees neither
the conversation that spawned it, nor the plan by default, nor the decisions already made.
Everything it must know goes through `goal` and `context`, without exception: the path of the plan,
the locked decisions that apply to its batch, what it must not touch and the criterion that says
its batch is done. A `delegate_task` that settles for a short `goal` and leaves the rest implicit
sends an agent to work blind.

## In OpenClaw, falling back to sequential

No official delegation tool is documented as of today. That is the state of the docs at the date of
this research, not a property that will stay true forever. As long as nothing official exists,
execution is sequential: one task after the other, in the plan's order, with the same verification
gates at each step. A single agent then holds the pilot and implementer roles, the reviewer stays a
distinct pass, in a fresh context if the platform allows.

## No model required

These agents are multi-provider, the model routing belongs to the platform, not to the plan. The
instruction "before concluding, check that [criterion]" benefits most models before they return a
result. A model that already checks itself does not need it, so it is written once per step, not
repeated on every line of the plan.

## The parallelism rule

Two batches that touch the same files never go out in the same turn, whether execution is parallel
in Hermes or sequential elsewhere. The split settled in the plan already says which ones,
execution respects it without rediscussing it.

## An example

A simple case, a plan that adds an `archived` field to a model and exposes it in a route. The
migration batch goes out in Hermes as a `delegate_task`:

```
goal: Add the archived field to the Task model, migration and model only. The route that
  exposes it is another batch, do not touch it.

context: Read plans/add-archived-field.md in full before starting, it is the source of
  truth. Locked decision: the field is called `archived`, boolean, default false, no
  archivedAt field. Do not touch the users table or the authentication route. The existing
  test tests/models/task.test.js must keep passing. Before concluding, check that the
  migration applies on an empty database and that this test passes. End with three lines: what
  is done, what is left, what surprised you.

max_iterations: 50
role: leaf
```

The route batch, which consumes the added field, waits for the end of this first batch before
starting, since it depends on it.
