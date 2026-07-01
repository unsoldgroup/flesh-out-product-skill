---
name: flesh-out-product-skill
description: Take a product idea (plus any existing research) from a loose idea to a fully-scoped set of implementation-ready tickets — list every user flow, interview flow-by-flow to resolve the domain model, ground decisions in real research, write everything into living docs (glossary, roadmap, ADRs), ticket epics as you go, then cold-audit the batch before calling it ready. Fully self-contained. Use when the user wants to flesh out a product idea, define how a new feature/product will actually work, turn user journeys into a data model, or produce a batch of tickets sized for independent implementation.
---

# Flesh Out Product

Turns "I have an idea" (plus maybe some research you've already done) into a domain model, a roadmap, and tickets someone could pick up cold and implement correctly. Works with zero other skills installed — every technique it needs is inlined in this directory.

## The loop

1. **Intake.** Get the idea in the user's own words, plus anything they already have (research notes, a rough sketch, an existing codebase to check against). If there's an existing codebase, read it before asking anything — never open with a question the code already answers.
2. **Force foundational decisions — sparingly.** Ask 2-3 sharp, multiple-choice questions (each with a recommended answer) for genuine forks nobody but the user can decide (e.g. "who is this for," "what's explicitly out of scope," "what's the business model"). Everything else is a domain-modeling question for step 4, not a business one — don't turn the whole session into Q&A.
3. **List every user flow before deepening any one.** Write an ordered list: pain point → step 1 → N → resolution status (`todo`/`in progress`/`resolved`), covering every flow you can think of plus whatever the user names. Present it as one artifact (an interactive HTML page if the environment supports building/opening one — see "Visual review artifact" below — otherwise a clean numbered markdown list) and get it **agreed as a whole** before going deep on any single flow. This is the checkpoint that stops scope from sprawling invisibly, and stops the session from feeling like random disconnected questions.
4. **Grill flow-by-flow, one open question at a time.** See [INTERVIEW-METHOD.md](INTERVIEW-METHOD.md) for the full discipline (adapted from Matt Pocock's `grill-with-docs`) — the short version: one question, one recommended answer, wait for feedback, never jump to an unrelated topic mid-flow. Write resolved terms into `CONTEXT.md` immediately (format in [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md)) and write an ADR when a decision is hard-to-reverse + surprising + a real tradeoff (bar and template in [ADR-FORMAT.md](ADR-FORMAT.md)).
5. **Ground decisions in real data when domain reasoning alone isn't enough.** If the environment has a dedicated `deep-research` skill installed, prefer it — it's a fuller fan-out/verify/synthesize research harness. Otherwise (or if it's not available), see [RESEARCH-GROUNDING.md](RESEARCH-GROUNDING.md) for this skill's own self-contained version of the same discipline: fan out focused research, cite sources, label confidence (sourced vs. reasoned estimate), write findings to a `research/` folder, fold back into the live decision.
6. **Ask which tracker the user's stack actually uses** (Linear, GitHub Issues, or plain markdown files if nothing's set up yet) before writing the first ticket, then **ticket resolved epics as you go**, sized for a cold implementer — template and per-tracker guidance in [TICKET-FORMAT.md](TICKET-FORMAT.md). Amend a ticket in place when its scope grows mid-session — never leave it stale or duplicate it.
7. **Cold-audit the full batch before calling it ready.** See [COLD-AUDIT-WORKFLOW.md](COLD-AUDIT-WORKFLOW.md) — independent reviewers with zero conversation context re-check every ticket against the glossary, the actual codebase, and sibling tickets, flagging ambiguity, missing acceptance criteria, cross-ticket conflicts, and unticketed dependencies.

## Visual review artifact (optional but recommended for step 3)

If the environment has an HTML-artifact review tool available (e.g. Kun Chen's `lavish`/`lavish-axi`), use it to present the flow list and take live annotations instead of retyping the list every turn. If not available, a well-formatted numbered markdown list in chat works fine — the discipline (agree on the full list before going deep) matters more than the tool.

## Keeping main context lean

Steps 5, 6, and 7 are naturally expensive (research, ticket CRUD, multi-ticket audits). If your environment supports background/parallel agent execution, delegate this work there and only bring back the folded-in decision or a short structured summary — never paste raw research output or a subagent's full reasoning into the main conversation. If it doesn't, do the work sequentially but still keep the main thread to decisions and summaries, not working notes.

## Credits and staying current

Interview discipline + CONTEXT.md/ADR format adapted from **Matt Pocock**'s `grill-with-docs` skill. Ticket-scoping discipline adapted from **alunsoldantarctica**'s `linear-ops` ticket-writing pattern, generalized to any tracker. Visual-artifact review loop referenced from **Kun Chen (kunchenguid)**'s `lavish` skill. Full attribution, upstream repo links, and a refresh procedure for pulling in upstream improvements are in [UPSTREAM-CREDITS.md](UPSTREAM-CREDITS.md) — worth re-running periodically since both authors actively improve their skills.
