# Cold-audit workflow

Run this once a batch of tickets exists, before declaring them ready for independent implementation. Tracker-agnostic — works whether tickets live in Linear, GitHub Issues, or plain markdown files (see TICKET-FORMAT.md).

If your environment supports multi-agent orchestration (parallel/background agent execution), use it here — only with the user's explicit go-ahead, since spawning many reviewer agents has a real cost. If it doesn't, do the audit sequentially yourself, one ticket at a time, applying the same fresh-eyes discipline.

## Shape

1. **Fetch phase** — read every ticket's full text verbatim (whichever tracker holds them) — don't summarize or truncate before auditing; a summary can hide exactly the ambiguity you're trying to catch.
2. **Audit phase** — for each ticket, review it with a *fresh* pass: as if you have zero memory of the conversation that produced it. Read (or re-read) the project's `CONTEXT.md`, the actual current codebase state, and the other tickets' titles/scope in the batch for cross-referencing. If using parallel agents, give each reviewer only the ticket text + these three references — nothing else from the conversation.
3. For each ticket, produce: a `readyForIndependentCoding` boolean, and a list of findings, each with:
   - **severity** — `blocking` / `should-fix` / `minor`
   - **category** — `ambiguous-decision` / `missing-acceptance-criteria` / `cross-ticket-conflict` / `unticketed-dependency` / `other`
   - **issue** — what's wrong, concretely
   - **recommendation** — what to change
4. `readyForIndependentCoding` is `false` if any `blocking` finding exists.
5. **Do not flag anything explicitly marked out-of-scope** in a ticket — that's intentional, not a gap. Don't let a reviewer invent scope creep either.

## What "blocking" looks like in practice

- A schema/data change with no migration plan for existing data.
- An acceptance criterion that can't actually be validated by the layer the ticket claims to touch (e.g. a business rule that needs mutation/application code, in a ticket scoped as "schema only").
- Two tickets modifying the same entity/table inconsistently (different field names, contradictory assumptions about who owns what).
- A UI/user-facing flow change that's a prerequisite for the ticket's acceptance criteria, but isn't itself covered by any ticket in the batch.

## Minimal orchestration sketch (if using background agents)

1. One pass: fetch every ticket's full id/title/description verbatim.
2. A parallel pass: one reviewer per ticket, each given the ticket's full text, an instruction to read `CONTEXT.md` and the current codebase fresh, and the sibling tickets' titles for cross-referencing. Zero other context.
3. Collect results; report to the user as a table of ticket → ready/not-ready, then blocking findings grouped by ticket.
4. Amend flagged tickets (per TICKET-FORMAT.md's "amend in place" rule) before implementation starts on them.
