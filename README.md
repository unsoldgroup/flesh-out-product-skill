# flesh-out-product

A Claude Code skill that turns a product idea — plus whatever research you've already done — into a domain model, a roadmap, and a batch of tickets someone could pick up cold and implement correctly.

Fully self-contained: every technique it needs (the interview discipline, document formats, research methodology, ticket template, audit workflow) is inlined in this repo. No other skill has to be installed for it to work.

## Install

Drop this repo into your skills directory so the loader picks up `SKILL.md`:

```bash
git clone https://github.com/unsoldgroup/flesh-out-product-skill.git ~/.agents/skills/flesh-out-product
ln -s ~/.agents/skills/flesh-out-product ~/.claude/skills/flesh-out-product
```

(Adjust paths to wherever your setup expects skills — this repo just needs to land somewhere your agent's skill loader scans, with `SKILL.md` present.)

## What it does

Runs a loop, described in full in [`SKILL.md`](SKILL.md):

1. **Intake, then name the destination** — the idea, plus any existing research or codebase, read before anything is asked; then one or two lines on what "done" looks like, agreed before any other question. The destination fixes the scope.
2. **Force foundational decisions, sparingly** — 2-3 sharp multiple-choice questions, each with a recommended answer, only for genuine business/product forks nobody else can decide.
3. **Map the flows in breadth before deepening any one** — an ordered walkthrough, agreed as a whole, before going deep on a single flow. Flows you can't yet state sharply are parked as "not yet specified" rather than invented.
4. **Grill flow-by-flow, one open question at a time** — never jump between disconnected topics mid-flow. See [`INTERVIEW-METHOD.md`](INTERVIEW-METHOD.md).
5. **Ground decisions in real data** when domain reasoning alone isn't enough. See [`RESEARCH-GROUNDING.md`](RESEARCH-GROUNDING.md).
6. **Ticket resolved epics as you go**, in whichever tracker fits the user's stack (Linear, GitHub Issues, or plain files) — sized for a cold implementer. See [`TICKET-FORMAT.md`](TICKET-FORMAT.md).
7. **Cold-audit the full batch** before calling it ready — independent reviewers with zero conversation context re-check every ticket. See [`COLD-AUDIT-WORKFLOW.md`](COLD-AUDIT-WORKFLOW.md).

Every resolved decision gets written immediately into living docs — a `CONTEXT.md` glossary ([format](CONTEXT-FORMAT.md)), a roadmap, and ADRs for decisions that are hard-to-reverse, surprising, and a real trade-off ([format](ADR-FORMAT.md)) — never left to live only in chat.

## How it extends `grill-me`

Matt Pocock's [`grill-me`](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) is a focused interview for sharpening a plan or design. `flesh-out-product` builds on that one-question-at-a-time discipline and carries it through a complete product-definition workflow:

- **Names the destination first.** One or two lines on what reaching the end looks like, agreed before any other question — so every later scope call is decided against it rather than re-argued.
- **Maps the product in breadth before drilling down.** The user flows are inventoried and agreed as a whole before any one journey is explored in depth, preventing scope from expanding invisibly. Flows that can't yet be stated sharply are parked as "not yet specified" and graduate later, so the map is never padded with invented ones.
- **Separates foundational product decisions from domain questions.** It asks only 2-3 sharp business questions up front, then resolves detailed behavior flow-by-flow.
- **Keeps the interview anchored to the current journey.** Questions follow the user flow in order instead of jumping between unrelated product, data, and implementation topics.
- **Creates a durable domain model.** Resolved terminology is written into `CONTEXT.md` immediately, with ADRs reserved for consequential, hard-to-reverse decisions.
- **Grounds uncertain decisions in evidence.** When reasoning alone is insufficient, it adds focused research with cited sources and explicit confidence.
- **Turns decisions into implementation-ready work.** Resolved epics become tracker-agnostic tickets with context, objective acceptance criteria, dependencies, and explicit exclusions.
- **Keeps the specification current.** Existing tickets are amended when later decisions expand their scope instead of leaving stale or duplicate work behind.
- **Cold-audits the result.** Fresh-context reviewers check the complete ticket batch for ambiguity, missing acceptance criteria, conflicting assumptions, and unticketed dependencies.
- **Works as a self-contained workflow.** The research, documentation, ticketing, and audit methods are included without requiring a particular tracker or the upstream skills to be installed.

> `grill-me` sharpens your thinking. `flesh-out-product` carries that discipline from idea to domain model, roadmap, and audited implementation-ready tickets.

`flesh-out-product` is an independent adaptation, not an official Matt Pocock skill. See [Credits](#credits) and [`UPSTREAM-CREDITS.md`](UPSTREAM-CREDITS.md) for its full lineage.

## Files

| File | Purpose |
|---|---|
| [`SKILL.md`](SKILL.md) | The loop itself — start here |
| [`INTERVIEW-METHOD.md`](INTERVIEW-METHOD.md) | One-question-at-a-time domain-modeling discipline |
| [`CONTEXT-FORMAT.md`](CONTEXT-FORMAT.md) | The living glossary document format |
| [`ADR-FORMAT.md`](ADR-FORMAT.md) | When and how to write an ADR |
| [`TICKET-FORMAT.md`](TICKET-FORMAT.md) | Tracker selection + the ticket template |
| [`RESEARCH-GROUNDING.md`](RESEARCH-GROUNDING.md) | Standalone fan-out/verify/synthesize research method |
| [`COLD-AUDIT-WORKFLOW.md`](COLD-AUDIT-WORKFLOW.md) | Fresh-eyes ticket audit before implementation starts |
| [`UPSTREAM-CREDITS.md`](UPSTREAM-CREDITS.md) | Attribution + how to refresh from upstream sources |

## Credits

- Interview discipline + `CONTEXT.md`/ADR format adapted from **Matt Pocock**'s `grill-with-docs` skill ([mattpocock/skills](https://github.com/mattpocock/skills), MIT).
- The destination, the "not yet specified" fog, and the human-in-the-loop guardrail adapted from **Matt Pocock**'s `wayfinder` skill (same repo, MIT). Wayfinder is the stage upstream of this one — it resolves *decision* tickets, this skill emits *implementation* tickets.
- Visual-artifact review loop referenced from **Kun Chen (kunchenguid)**'s `lavish` skill ([kunchenguid/lavish](https://github.com/kunchenguid/lavish), MIT).
- Ticket-scoping discipline adapted from a `linear-ops` ticket-writing pattern, generalized beyond Linear.

Full attribution and a refresh procedure for pulling in upstream improvements: [`UPSTREAM-CREDITS.md`](UPSTREAM-CREDITS.md).

## License

MIT — see [`LICENSE`](LICENSE).

## If this was useful

⭐ Star the repo — it's the easiest way to signal it's worth maintaining.

## Other public repos

- [**bug-reporter**](https://github.com/unsoldgroup/bug-reporter) — adapter-first bug reporter with optional voice, element capture, PostHog replay links, and Linear filing
- [**mail-index**](https://github.com/unsoldgroup/mail-index) — a local, agent-queryable mail intelligence layer: progressive mailbox index + MCP server giving AI agents recall over your email without handing them the keys

## About

Built by **Al Ste-Marie**, founder at [Unsold Group](https://unsold.group). If you're a penguin fanatic, check out [Unsold Antarctica](https://unsoldantarctica.com); if you're planning the trip of a lifetime, get it covered at [Expedition Insure](https://expedition.insure).
