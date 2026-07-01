# Research grounding

A lightweight fan-out → verify → synthesize methodology for grounding a specific decision in real external data, rather than domain reasoning alone. Not a full research-report generator — the goal is a tightly-scoped answer to one open question, folded straight back into the live decision.

## When to reach for this

Trigger it whenever a decision in the interview (INTERVIEW-METHOD.md) hinges on something you can't confidently know from reasoning alone: real-world search intent, competitor behavior, industry benchmarks, regulatory timelines, typical costs, or "what do people actually do here." Don't reach for it on decisions that are genuinely just product taste/preference — those are the user's call, not a research question.

## How to run it

1. **Write a tight brief**, not an open-ended topic. State exactly what's already known/decided, exactly what question needs answering, and what would make an answer "good enough" to fold back into the decision. A vague brief produces a vague, hard-to-use report.
2. **Fan out**, if your environment supports background/parallel agent execution — one focused research task per sub-question, run concurrently rather than sequentially. If it doesn't, do the searches yourself, one at a time, but keep them just as tightly scoped.
3. **Cite sources.** Every concrete number or claim should trace to something checkable (a named source, article, dataset) — or be explicitly labeled a reasoned estimate when no good source exists. Never blend the two without marking which is which.
4. **Write findings to a durable file**, not just chat. Use the project's existing `research/` structure when present; otherwise create one with the shape below. This is what makes the grounding reusable later (by a ticket, an ADR, or a future session) instead of evaporating at the end of the conversation.
5. **Fold back into the decision immediately** — once the research lands, return to the interview at the exact point it was paused and resolve the open question with the new data in hand, rather than treating the research as a side quest that ends the session's momentum.

## Research folder shape

Keep Markdown as the primary format. Optimize context weight with routing and summaries, not by merging everything into one file.

```text
research/
  README.md
  00-synthesis/
  10-competitive-landscape/
  20-product-taxonomy/
  30-source-studies/
```

- `README.md`: required index. One-line purpose per file, plus "read only relevant files" guidance.
- `00-synthesis/`: distilled conclusions, market framing, positioning, monetization, integration fit.
- `10-competitive-landscape/`: competitors, adjacent tools, served markets, market maps.
- `20-product-taxonomy/`: schemas, decision trees, heuristics, onboarding checklists, product logic.
- `30-source-studies/`: raw studies, PDFs, charts, screenshots, transcripts, and extracted source notes.

For a new report, pick the narrowest folder that matches its use. Put a short "Key takeaways" section at the top of any long file. Keep raw evidence under `30-source-studies/` and fold only the conclusion into `00-synthesis/` or the live decision doc.

## Confidence labeling

Every non-obvious number or claim in the output should be tagged as one of:

- **Sourced** — traceable to a specific, named source.
- **Reasoned estimate** — no clean source, but a defensible domain-reasoning derivation; say so explicitly rather than presenting it with false precision.

A report that's honest about which numbers are which is more useful than one that reads confidently but blurs the line.

## Scope discipline

If a research question turns out to be much bigger than the original brief (e.g. "just check permit timelines for our home market" becomes "compile permit timelines for 12 countries"), don't let scope silently balloon — either narrow the brief back down, or explicitly split it into "in scope now" and "deferred, follow-up research" sections, and say so plainly in both the report and the ticket that consumes it.
