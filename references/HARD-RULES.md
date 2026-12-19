# HARD-RULES: who applies a rule that must hold

> Question for every hard rule: if the agent gets it wrong once, can you undo it? If not, a
> sentence in the instructions file is not enough. "A never or always in your CLAUDE.md is still up
> to the model" ([blog post, section 1](https://claude.dev/blog/rethinking-claude-code-best-practices/)).

Loaded by the check mode (phase 3, label `ENFORCE`) and by setup. fstack proposes, the operator
applies. It writes no permission or hook setting of any platform.

## The four exits

| Exit | Who applies it | Use it for | Example |
|---|---|---|---|
| deny | the platform's permission system, if it has one | a file or an action the agent never needs | reading `.env` |
| hook | the platform, on an event, if it has hooks | something that must happen every time | run the checks before the session ends |
| CI | the forge, after the push | what must hold before merge, whoever wrote it | a job running `ctx-audit.sh` and failing on a blocker |
| judgment | the agent | a rule with exceptions | "Prefer named exports" |

A hook or a deny is for a rule with zero exceptions. "Prefer named exports" has plenty, so it stays
in the instructions file ([best-practices](https://code.claude.com/docs/en/best-practices.md)).
Stacked capitals on a line (`NEVER`, `IMPORTANT`) are the sign that the rule wants a hard exit.

Even a rule with an exit keeps one plain sentence and its reason in the root instructions file.
Readers that load nothing else, such as an automatic classifier or a project thread, only see that
file ([auto-mode-config](https://code.claude.com/docs/en/auto-mode-config.md)).

## fstack's own hard rules

| Rule | Mechanism | Limit |
|---|---|---|
| No commit or push without the operator | judgment, plus an `ask` rule the operator sets on a platform that has one | prose only elsewhere |
| No secret in a tracked file | CI: section 9 of `ctx-audit.sh` gives file and line, the CI job fails on a blocker | the value is never printed |
| Check settings not loosened to go green | CI: `exceptions: secret=**` is a blocker, owners cover `CODEMAP.md` | `exceptions:` lives in a file the agent edits |
| `archives/` read only through `ctx-archaeology.sh` | judgment | none |
| Nothing written before the report is validated | judgment, clean git tree checked first | none |
