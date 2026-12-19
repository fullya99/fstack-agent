# MODE-SETUP: install the convention without overwriting anything

> **The contract**: at the end, the project carries the three pillars, a `contexte:convention`
> block at version 5 that tells the truth about its paths, a "Done means" block and three
> orchestration lines in its `CLAUDE.md`. Nothing existing has been overwritten or dissolved.

Order: 1 recognize the profile, 2 read before writing, 3 fill the pillars, 4 wire the project,
5 finish.

The script detects the terrain and announces it before writing. The first move depends on what it
finds. An empty template helps nobody, the real work is filling it from the actual code.

```bash
bash "$SKILL/scripts/ctx-init.sh" --dry-run   # shows what would be created, writes nothing
bash "$SKILL/scripts/ctx-init.sh"             # creates what is missing, never overwrites
```

Options: `--root <path>`, `--profile <profile>` to force the profile, `--with-claude` to also
install a zone `CLAUDE.md`, `--zone <directory>` for a zone map alone.

**Observable**: `--dry-run` lists the files to create and the detected profile. After the real
run, `bash "$SKILL/scripts/ctx-audit.sh"` reports no blocker.

## 1. Recognize the profile

The detail of each profile (what counts as a module, what gets checked) is in
`references/PROJECT-PROFILES.md`. Here, only the opening move.

| Situation | First move |
|---|---|
| New project | The kit goes in, you fill it from the code that exists. |
| Existing, documented elsewhere (`doc/`, `documentation/`, `adr/`) | Graft. The script adopts the docs and declares their real paths in the block, with no empty template next to them. Each document gets an owner, what is false leaves through `ctx-archive.sh`. Nothing is dissolved. |
| `AGENTS.md` without `CLAUDE.md` | The script writes into `AGENTS.md`. If a `CLAUDE.md` appears later, an `@AGENTS.md` line at the top links it. |
| Competing convention (`memory-bank/`, `.clinerules`, `.cursor/rules`, `GEMINI.md`) | One question to the operator, whose answer rules. The loser is archived with its reason. |
| `MEMORY.md` from an old version | Its content is split among the owners, `MEMORY.md` is never deleted silently. See `references/MODE-UPGRADE.md`. |
| Unknown project, taken over without docs | Map it from the code and `git log`. You write only what you verified, the rest says "to verify" or gets asked. |
| Small (under 150 files) | The three pillars, no zone, a few pages at most. |
| Medium (150 to 600) | A zone only where the root `CODEMAP.md` overflows. |
| Large (over 600) | The root `CODEMAP.md` is born as an index, each directory that matters gets its map (step 3). |
| Monorepo | Each standalone unit carries its three pillars, the root points. See `references/ZONES.md`. |
| Parent with submodules | Each submodule is debriefed in its own repo, the parent reads it in `.gitmodules` and points. |
| Several instances sharing knowledge | Shared knowledge lives in `kb/core/`, what belongs to one instance in `kb/contrib/`. Each instance points to both. See `references/MULTI-REPO.md`. |
| English-language project | The block declares `langue: en`, the pillars' prose follows. The convention's file names do not change. |
| Non-code project | Profile `non-technique`, the `CODEMAP.md` maps the documents and the procedures. |
| Project already bloated | The graft is a debrief. Install the kit, measure, then go to phase 5 of `references/MODE-DEBRIEF.md`. |

Pillars already laid by hand, with or without a block: this mode does not overwrite them. Run
mode UPGRADE, which adopts them and writes the block, and mode CHECK for `CLAUDE.md`.

## 2. Read before writing

`package.json` or `pyproject.toml` or `Makefile`, the CI, the README, the last ten commits. Also
what the project already has of a check: `scripts/check.sh`, `.github/workflows/`, `CODEOWNERS`,
`REVIEW.md`.

```bash
git log --oneline -10 && ls -a
```

If the project is not a git repository, say so now, offer `git init` and a first commit, else the
debrief marker and the restart prompt stay limited. Also offer the heavy-artifact patterns of the
profile (`references/PROJECT-PROFILES.md`) for a `.gitignore`. An existing `.gitignore` is never
overwritten: add only the patterns it lacks, after the operator agrees.

**Observable**: you opened every module you are about to put in the map. Otherwise it stays out.

## 3. Fill the pillars

1. `CODEMAP.md`: the flows between modules (what the code cannot say by itself), external
   dependencies, commands that really work. No tree and no module list, the code says those. Check the `contexte:convention` block at the top, `ctx-init.sh`
   fills it. The keys are in `references/PROJECT-CONFIG.md`, it must carry `version: 5`.
2. `TODOS.md`: the real state, what is in progress, what is broken, the visible debt.
3. `CHANGELOG.md`: one bootstrap entry. You do not rewrite past history.
4. `docs/`: one page per module that deserves one, an ADR for a decision already made that
   commits what follows. Criterion in `references/DOCS-SYSTEM.md`. What you cannot infer gets
   asked, never invented.
5. Large project, the zones:

   ```bash
   bash "$SKILL/scripts/ctx-audit.sh" --budget            # lists candidate zones
   bash "$SKILL/scripts/ctx-init.sh" --zone src/<dir>     # creates the map, --with-claude for the rules
   ```

**Observable**: `bash "$SKILL/scripts/ctx-truth.sh"` reports no false claim in what you just wrote.

## 4. Wire the project to the convention

Paste `templates/CLAUDE-snippet.md` into the project's `CLAUDE.md`, create it if it does not
exist. The block carries the reading convention, a "Done means" block and the three orchestration
lines, which `ctx-init.sh` already adds and does not duplicate on a second run. Replace the
placeholder of "Done means" with the project's verification command, ask the operator for it if no
script or CI names it. If the project's rule allows the commit, "Done means" still does not talk
about it. In substance the orchestration lines say:

- the main session keeps framing, arbitration and validation, and delegates the rest
  (`references/DELEGATION.md`)
- each task goes to the cheapest profile that meets its done criterion
- a subagent report fits in three lines: Done, Left, Surprises

In the project's `CLAUDE.md` or `AGENTS.md`, they point to the platform's sub-agents when it has
any, and otherwise to a split into steps you verify yourself.

**Observable**: `grep -c 'fstack:orchestration' CLAUDE.md` returns 1, even after a second run.

## 5. Finish

```bash
bash "$SKILL/scripts/ctx-audit.sh" --strict
```

No blocker remains. A warning you decide to keep is declared in `ecarts:` or `exceptions:` of the
block, with its reason. If you were asked for a debrief, continue with
`references/MODE-DEBRIEF.md` without asking again.

End with "What is left for you", a short list the operator does alone: the owners of `CODEOWNERS`,
the review rules of the forge, anything you could not fill.
