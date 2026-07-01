# flesh-out-product

A Claude Code skill that turns a product idea — plus whatever research you've already done — into a domain model, a roadmap, and a batch of tickets someone could pick up cold and implement correctly.

Fully self-contained: every technique it needs (the interview discipline, document formats, research methodology, ticket template, audit workflow) is inlined in this repo. No other skill has to be installed for it to work.

## Install

Drop this repo into your skills directory so the loader picks up `SKILL.md`:

```bash
git clone https://github.com/alunsoldantarctica/flesh-out-product-skill.git ~/.agents/skills/flesh-out-product
ln -s ~/.agents/skills/flesh-out-product ~/.claude/skills/flesh-out-product
```

(Adjust paths to wherever your setup expects skills — this repo just needs to land somewhere your agent's skill loader scans, with `SKILL.md` present.)

## What it does

Runs a loop, described in full in [`SKILL.md`](SKILL.md):

1. **Intake** — the idea, plus any existing research or codebase, read before anything is asked.
2. **Force foundational decisions, sparingly** — 2-3 sharp multiple-choice questions, each with a recommended answer, only for genuine business/product forks nobody else can decide.
3. **List every user flow before deepening any one** — an ordered walkthrough, agreed as a whole, before going deep on a single flow.
4. **Grill flow-by-flow, one open question at a time** — never jump between disconnected topics mid-flow. See [`INTERVIEW-METHOD.md`](INTERVIEW-METHOD.md).
5. **Ground decisions in real data** when domain reasoning alone isn't enough. See [`RESEARCH-GROUNDING.md`](RESEARCH-GROUNDING.md).
6. **Ticket resolved epics as you go**, in whichever tracker fits the user's stack (Linear, GitHub Issues, or plain files) — sized for a cold implementer. See [`TICKET-FORMAT.md`](TICKET-FORMAT.md).
7. **Cold-audit the full batch** before calling it ready — independent reviewers with zero conversation context re-check every ticket. See [`COLD-AUDIT-WORKFLOW.md`](COLD-AUDIT-WORKFLOW.md).

Every resolved decision gets written immediately into living docs — a `CONTEXT.md` glossary ([format](CONTEXT-FORMAT.md)), a roadmap, and ADRs for decisions that are hard-to-reverse, surprising, and a real trade-off ([format](ADR-FORMAT.md)) — never left to live only in chat.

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
- Visual-artifact review loop referenced from **Kun Chen (kunchenguid)**'s `lavish` skill ([kunchenguid/lavish](https://github.com/kunchenguid/lavish), MIT).
- Ticket-scoping discipline adapted from a `linear-ops` ticket-writing pattern, generalized beyond Linear.

Full attribution and a refresh procedure for pulling in upstream improvements: [`UPSTREAM-CREDITS.md`](UPSTREAM-CREDITS.md).

## License

MIT — see [`LICENSE`](LICENSE).

## If this was useful

⭐ Star the repo — it's the easiest way to signal it's worth maintaining.

## Other public repos

- [**bug-reporter**](https://github.com/alunsoldantarctica/bug-reporter) — adapter-first bug reporter with optional voice, element capture, PostHog replay links, and Linear filing
- [**mail-index**](https://github.com/alunsoldantarctica/mail-index) — a local, agent-queryable mail intelligence layer: progressive mailbox index + MCP server giving AI agents recall over your email without handing them the keys
- [**expedition-insure-embed**](https://github.com/alunsoldantarctica/expedition-insure-embed) — embedded insurance widget, integration examples and LLM instructions
- [**telegram-mini-apps-maps**](https://github.com/alunsoldantarctica/telegram-mini-apps-maps) — Telegram Mini Apps for interactive map recommendations, Cloudflare-hosted
- [**eagle-cloudinary-uploader**](https://github.com/alunsoldantarctica/eagle-cloudinary-uploader) — Eagle plugin for batch-uploading images to Cloudinary with metadata preservation
- [**social-pipeline**](https://github.com/alunsoldantarctica/social-pipeline)
