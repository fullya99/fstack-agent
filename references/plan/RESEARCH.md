# Research, when and how

## When to search, when not to

The external surface decides. A pure internal refactor, a fix in code we own, a rename: no
research, and the plan says so plainly rather than filling up with off-topic notes.

An external lib, a provider's API, a recent version, a behavior that may have moved, a technology
choice to settle: research.

## Order of sources

1. The official documentation of the tool or service, at the targeted version. It is the source of
   truth and it prevents invented APIs.
2. The platform's native web search, for dated facts, field reports and pages to read in full.
3. MCP search connectors, if the session has any. Nothing is installed by default. Observe the
   tool's real name in the list of available tools and use it as is, never hardcode it.

### In Hermes

`web_search` and `web_extract` are native, in the `web` toolset, available with nothing to install.
The MCP client is native too, over stdio and HTTP/SSE, with a catalog of servers disabled by
default. `hermes mcp install <name>` installs a missing one, when the task really justifies it.

The prefix of an MCP tool differs between two pages of the official docs: one page gives
`mcp__<server>__<tool>`, another `mcp_<server>_<tool>`. Do not assume which one is true on the
current machine.

### In OpenClaw

Native web search only exists when the underlying model is Claude. On another model, nothing is
guaranteed by default. MCP is supported, a server can be added if the need justifies it.

## Degradation

No connector is a prerequisite. An agent with no MCP server follows this skill with its native web
search alone, `web_search`, WebSearch or another depending on the platform. The plan writes "native
search" in that case and notes what was searched, with which tool. It never blocks because a
connector is missing.

## Splitting into axes

One axis per researcher. Three to five axes are enough, rarely more. Typical axes:

- the targeted tool or lib and its current version
- the state of the art of the practice
- pitfalls and field reports
- the regulatory or platform constraint, when there is one

In Hermes, an axis goes out through `delegate_task`, three axes in parallel by default, adjustable in
the config under `delegation.max_concurrent_children`. Elsewhere, with no documented equivalent, the
axes run in series.

Never give two axes to the same researcher. A researcher who must cover two subjects covers one well
and the other badly, and nothing says which.

## A researcher's output contract

Raw notes, not a formatted report. Every claim comes with its link and date. A source older than
six months is marked as possibly stale. What is disputed between two sources is flagged as such
rather than settled in the operator's place. Nothing found on a point is written "not found", never
a guess dressed up as fact, and never bare: it carries the queries run, the sources consulted and
the date, otherwise nobody knows whether the point was searched.

Two traps recur. A procedure reconstructed from two general pages misses the page that names both
technologies together, hence a first query that cites both, in the vendor's terms. And an extracted
page is judged by its status code before its content: behind a 401 or a login page, extraction
still returns text, and a model draws an invented procedure from it.

No introduction, no conclusion. A researcher who synthesizes before returning loses the traceability
these notes exist to provide.

## What goes into the plan

Only what shaped a decision. A research note the plan does not use is not copied into it, it stays
in the researcher's notes. A plan cluttered with unused research is harder to review than one that
goes straight to the decisions it produced.
