# MODE-BRIEF: restart cold without paying much

> **The contract**: at the start of a session or after a handover, you give the right next step
> by reading only the resume block, the map and the last three log entries. Nothing more without a
> reason. An expensive resume cancels the benefit of starting fresh.

The operator's intent, if given, comes before deduction. Otherwise the logical follow-up is the
"Next step" of the block. Steps: 1 locate the last debrief, 2 read in order, 3 check the terrain,
4 report.

## 1. Locate the last debrief

Nothing runs by itself at session start, it is up to you to look. The last commit and the date of
today's entry at the top of the CHANGELOG say when the debrief took place:

```bash
git log --oneline -3 && awk '/^## /{n++} n<=1' CHANGELOG.md | head -3
```

- the debrief commit is the latest: the repo is in the state the debrief described
- work happened after: the resume block may be behind, step 3 will tell
- no debrief visible: the resume block rules

If the tree carries five or more uncommitted files (`git status -s | wc -l`) and the CHANGELOG has
no entry from yesterday or today, the debrief may have been forgotten. Say so before anything
else: the resume then starts from a block that does not describe the repo.

**The pasted prompt.** If the operator pastes the prompt a debrief returned, its first line says
when and at which commit it was produced. Count the commits that arrived since
(`git log --oneline <commit>..HEAD`). Zero: it holds, follow its start. Commits: read them before
following the prompt, they may have done or undone its next step.

With no prompt to follow (fresh clone, other machine), the resume starts from the `TODOS.md` block
and the plan it names, which sits in the repo.

## 2. Read in this order, and no more

Never a whole pillar.

```bash
awk '/^## /{n++} n<=1' TODOS.md      # the resume block, nothing else from TODOS.md
grep -n '^## ' CODEMAP.md            # the map's outline, then the one useful section
awk '/^## /{n++} n<=3' CHANGELOG.md  # the last three entries
```

`CLAUDE.md` is already loaded in Claude Code, elsewhere read it. If the task touches a zone, read
that zone's map. Read the `docs/` pages only for the modules the coming task concerns, and the
matching ADR if you are about to revisit a settled choice.

If the log is not in `## YYYY-MM-DD` form, the `contexte:convention` block declares its format in
`journal:`, see `references/PROJECT-CONFIG.md`.

**Never read `archives/`.** It is false or cold by construction. To find why something is done a
given way:

```bash
bash "$SKILL/scripts/ctx-archaeology.sh" <pattern>     # provenance before excerpt, bounded output
```

Never a bare `grep`: it returns a line without its header and you take cold for current.

**Observable**: you can quote the block's next step, and you read fewer than three whole files.

## 3. Check the terrain

The resume block carries a `Check the terrain` line with a copyable command. Run it as is, then
compare the repo to the docs:

```bash
git log --oneline -10 && git status -s
```

Without that line, these two commands are the minimum. A divergence gets flagged right away: a
block that no longer matches the repo is the symptom of a sloppy debrief, and it gets fixed before
coding. If `bash "$SKILL/scripts/ctx-audit.sh" --budget` is available, a pillar that overflows
gets flagged too.

**Observable**: the command ran, its output matches the block or the gap is named.

## 4. Report back

Ten lines at most: where we stand, what is in progress, the next step, the pitfalls from the "To
know before touching" heading, the inconsistencies found. Then ask whether to go with the next
step, only when no intent was given. With an intent, say what you start and start it.

## The restart prompt

When the operator wants to prepare the next session ("prepare the restart", "prompt for after
`/clear`"), and at the end of every debrief, your only deliverable is a prompt to paste into the
new session. You modify no file. If the resume block is stale, say so and propose a debrief first,
since the prompt is worth only what the repo is worth.

The prompt fits in a single `text` block, nothing after it. Four sections, each fact coming from
the real state read, never invented:

1. **Mission**: 1 to 3 lines, what and why, with the real paths concerned.
2. **Orientation**: the reading order of step 2, with the zone concerned named.
3. **Rules**: a pointer to `CLAUDE.md` and the project's rules, not a copy. Constraints specific
   to the task (access, fragile external resource) are added, one line each.
4. **Start**: the block's `Check the terrain` line, then the next step, then "if an assumption
   is ambiguous, ask before acting".

Three rules apply to the whole prompt:

- Its first line says when it was produced (`Produced on YYYY-MM-DD at HH:MM, commit <sha>`). A
  prompt played too early or too late is recognized by this line.
- A dated goal carries its condition: "if you read this before DD/MM, start with...". Otherwise a
  prompt played too early launches the session on a goal still out of reach.
- A copied fact carries its source and read date, `(read: TODOS.md, 2026-11-02)`. A fact that
  drives a decision gets measured in the new session instead of being believed.

Above the block, one line: the target level and the instruction "paste what follows into the
new session".

**Observable**: every path and command in the prompt exists in the repo.
