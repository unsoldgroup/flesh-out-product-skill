# Ticket format and tracker selection

Adapted from alunsoldantarctica's `linear-ops` ticket-writing pattern, generalized beyond Linear.

## Pick the tracker first, don't assume one

Before writing the first ticket, ask the user (a single quick question is enough) which tracker their stack actually uses:

- **Linear** — via whatever Linear CLI/MCP/API access is available in the environment. Never call a raw Linear CLI directly from a main conversation thread if a dedicated ticket-writing subagent/tool exists in the environment — delegate to it (keeps verbose CLI output out of the main thread; see SKILL.md's "keeping main context lean").
- **GitHub Issues** — via `gh issue create --title "..." --body "..." --label "..."` (and `gh issue edit` to amend). Check for a repo's issue template first (`.github/ISSUE_TEMPLATE/`) and follow its required fields if one exists, layering the sections below into it rather than ignoring it.
- **Something else, or nothing yet** — fall back to plain markdown files, one per ticket, in an `issues/` or `tickets/` folder at the repo root, named `NNN-slug.md` (sequential numbering, same convention as ADRs). Fine for solo projects or before a tracker is chosen.

Whichever is picked, use it consistently for the rest of the session — don't mix trackers mid-batch.

## Ticket template (same shape regardless of tracker)

```md
## Context

{What this ticket depends on. What the reader needs to have read first (CONTEXT.md, relevant ADRs, sibling tickets). Why this exists — the pain point/flow it serves.}

## Decision

{The concrete thing being built. Specific enough that an implementer isn't guessing:
data shapes, field names and types, which files/modules are touched, what's reused
vs. new. If multiple sub-decisions were made during the interview, list them as
bullets in the order they were resolved.}

## Acceptance criteria

- [ ] {Objectively verifiable — "the thing exists and does X," not "works well"}
- [ ] {...}

## Out of scope

- {Things a reader might assume are included but aren't — explicit no's, not
  just omissions. Anything flagged here should never be treated as a gap by
  a later cold-audit (see COLD-AUDIT-WORKFLOW.md).}
```

## Sizing for independent implementation

A ticket is ready when an implementer with **zero other briefing** — no memory of the conversation that produced it — could read it plus the linked CONTEXT.md/ADRs and build the right thing without asking a clarifying question. If writing the ticket surfaces a question you can't answer confidently, that's a sign the interview (step 4 in SKILL.md) isn't actually done for that flow yet — go back and resolve it before ticketing.

## Amend in place when scope grows

When a later part of the session expands a flow's scope (a simple 1:1 idea grows into a full system with alternatives, say), **update the existing ticket's Decision/Acceptance Criteria/Out-of-scope sections in place** — don't leave the old ticket stale and don't create a duplicate. Note in the ticket that its scope grew and why, so a reader isn't confused by a ticket that reads more complex than its title suggests.

## Dependencies between tickets

State dependencies in the ticket text explicitly ("Depends on TICKET-ID: ...") even if the tracker also supports a formal blocking-relation field — text survives being read outside the tracker's UI (e.g. by a cold-audit reviewer who's just given the raw ticket body).
