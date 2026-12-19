# RESOLUTION: why the `$SKILL` loop looks there, in that order

Read this page when the loop returns empty although the skill is installed on the machine, or
when it resolves the wrong version.

## The candidate order

The order is deliberate. Permanent-agent installs first, Hermes in `~/.hermes/skills/` with or
without a category folder, then OpenClaw, then the project scope of Codex and OpenClaw, then the
user scope of Codex.

## Hermes

The scan of `~/.hermes/skills/` is recursive, the category folder is just filing. A `find` capped
at four levels covers `~/.hermes/skills/<name>/` and `~/.hermes/skills/<category>/<name>/`.

## OpenClaw

The workspace is `~/.openclaw/workspace` by default, but it is configured through
`agents.defaults.workspace` in `~/.openclaw/openclaw.json`. It is the agent's working directory, so
`skills/<name>/` resolves from the current directory wherever its real location is. It is the
relative candidate of the loop. A `find` on `~/.openclaw` covers installs at the default location.

## Codex's two user directories

Codex has two user-scope directories, `~/.codex/skills/` where its installer drops files, and
`~/.agents/skills/` from the open standard. Both are scanned, verified on 2026-08-14. Measured
again on 2026-12-19 with Codex 0.179.0 (`codex debug prompt-input`, no model call): the roots read
are `~/.codex/skills`, `~/.agents/skills`, `~/.codex/skills/.system` and the repo's
`.agents/skills`. The official documentation no longer names `~/.codex/skills`, the binary still
reads it. The first
comes first because it holds the version the user actually installed, while the other may keep a
hand-placed copy that has gone stale.

## Climbing the ancestors

Codex has no equivalent of a variable pointing to the skill folder, this loop is its only
resolution mechanism. It climbs the tree to find `.agents/skills/`, and `$ANCESTORS` does the same
before the loop, testing each ancestor of the current directory. A skill placed at a repo root
while you work in a subfolder is therefore found.

The test looks for `scripts/ctx-audit.sh`, which also rules out same-named directories.

## Symptom, cause, action

| Symptom | Likely cause | What to do |
|---|---|---|
| Empty loop in Hermes | the skill sits somewhere other than under `~/.hermes/skills/` | move it or clone it there |
| Empty loop in OpenClaw | the workspace was moved and the current directory is not the workspace | go into the workspace, or check `agents.defaults.workspace` |
| Old version resolved | an older copy comes first | update with `git pull` in the folder found, or remove the copy |
| Codex finds nothing | the skill is in `~/.claude/skills` and not in `~/.agents/skills` | copy it |
