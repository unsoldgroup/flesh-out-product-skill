# Interview method

Adapted from Matt Pocock's `grill-with-docs` skill.

## What to do

Interview the user relentlessly about every aspect of the current flow until you reach a shared understanding. Walk down each branch, resolving dependencies one at a time. For each question, offer your recommended answer.

Ask questions **one at a time**, waiting for feedback before continuing. If a question can be answered by exploring the codebase instead, do that.

## During the session

**Challenge against the glossary.** When the user uses a term that conflicts with `CONTEXT.md`, call it out immediately: "Your glossary defines X as A, but you seem to mean B — which is it?"

**Sharpen fuzzy language.** When the user uses a vague or overloaded term, propose a precise canonical one: "You're saying 'account' — do you mean the Customer or the User? Those are different things."

**Discuss concrete scenarios.** Stress-test domain relationships with specific scenarios. Invent edge cases that force precision about boundaries between concepts.

**Cross-reference with code.** If the user states how something works, check whether the code agrees. Surface contradictions: "Your code cancels entire Orders, but you just said partial cancellation is possible — which is right?"

**Update CONTEXT.md inline, never batched.** The moment a term resolves, write it. Use the format in [CONTEXT-FORMAT.md](CONTEXT-FORMAT.md). Don't couple `CONTEXT.md` to implementation details — only terms meaningful to a domain expert belong there.

**Offer ADRs sparingly.** Only when all three are true: hard to reverse, surprising without context, the result of a real trade-off. Template in [ADR-FORMAT.md](ADR-FORMAT.md).

## Never answer the human's side

This is a human-in-the-loop session and it only resolves through the live exchange. A recommended answer is a **proposal**, not a resolution — the user's reply is what resolves it. An agent that recommends an answer, accepts its own recommendation, writes it into `CONTEXT.md` and moves to the next question has broken the method: it has produced a plausible spec nobody agreed to, which is worse than no spec because it reads as settled.

Concretely: never batch questions and self-answer the ones you're confident about. Never treat silence, "sounds good", or a reply to a *different* question as agreement to this one. What you *may* resolve alone is anything the codebase, the docs, or the existing `CONTEXT.md` answers — that's not the human's side, that's research you should have done before asking.

## The one rule that matters most: stay inside the current flow

Anchor every question to *where it sits in the flow you're currently walking* (see SKILL.md step 3 — the agreed flow list). If you catch yourself asking about scheduling, then jumping to material ingestion, then a data-model question unrelated to either, stop — you've lost flow order. A session that jumps topically reads as random to the person being interviewed even when each question is individually sound. Finish the current flow's open questions before moving to the next one on the list.

## Single vs. multi-context products

**Single context (most products):** one `CONTEXT.md` at the repo/project root.

**Multiple contexts:** a `CONTEXT-MAP.md` at the root lists each context and where it lives:

```md
# Context Map

## Contexts
- [Ordering](./src/ordering/CONTEXT.md) — receives and tracks customer orders
- [Billing](./src/billing/CONTEXT.md) — generates invoices and processes payments

## Relationships
- **Ordering → Billing**: Ordering emits `OrderPlaced` events; Billing consumes them to generate invoices
```

Create files lazily — only when you have something to write. Infer which structure applies: if `CONTEXT-MAP.md` exists, multi-context; if only a root `CONTEXT.md` exists, single context; if neither exists, create a root `CONTEXT.md` when the first term resolves.
