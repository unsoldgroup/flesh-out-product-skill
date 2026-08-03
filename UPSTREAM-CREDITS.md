# Upstream credits and refresh

Unlike a plugin that vendors verbatim copies, `flesh-out-product` **adapts** techniques from two upstream skills into its own generalized, self-contained form — the files here are rewrites, not copies. Refreshing means re-reading the upstream source and manually reconciling changes into these files, not blindly overwriting them.

## Sources

| File(s) here | Adapted from | Upstream repo | License |
|---|---|---|---|
| `INTERVIEW-METHOD.md`, `CONTEXT-FORMAT.md`, `ADR-FORMAT.md` | Matt Pocock's `grill-with-docs` | `https://github.com/mattpocock/skills` — path `skills/engineering/grill-with-docs/` | MIT (Copyright © Matt Pocock) |
| SKILL.md's destination (step 1), "not yet specified" fog (step 3), "Too big for one session"; `INTERVIEW-METHOD.md`'s "Never answer the human's side" | Matt Pocock's `wayfinder` | `https://github.com/mattpocock/skills` — path `skills/engineering/wayfinder/` | MIT (Copyright © Matt Pocock) |
| SKILL.md's "Visual review artifact" section | Kun Chen (kunchenguid)'s `lavish` / `lavish-axi` | `https://github.com/kunchenguid/lavish` | MIT (Copyright © Kun Chen) |
| `TICKET-FORMAT.md`, `COLD-AUDIT-WORKFLOW.md` | alunsoldantarctica's `linear-ops` ticket-writing pattern, generalized beyond Linear | (private/local pattern, no public repo) | — |

`context-mode` (a separate plugin) vendors Matt Pocock's skills verbatim under its own `UPSTREAM-CREDITS.md` — worth checking there too if you want the unmodified originals rather than this skill's generalized adaptation.

## Refreshing from upstream

Run this periodically (or when you notice Matt's or Kun's skills have moved on) to check for upstream changes worth pulling in:

```bash
# Matt Pocock's grill-with-docs
git clone --depth 1 https://github.com/mattpocock/skills /tmp/mattpocock-skills-refresh
diff -u /tmp/mattpocock-skills-refresh/skills/engineering/grill-with-docs/SKILL.md \
        ~/.agents/skills/flesh-out-product/INTERVIEW-METHOD.md || true
diff -u /tmp/mattpocock-skills-refresh/skills/engineering/grill-with-docs/CONTEXT-FORMAT.md \
        ~/.agents/skills/flesh-out-product/CONTEXT-FORMAT.md || true
diff -u /tmp/mattpocock-skills-refresh/skills/engineering/grill-with-docs/ADR-FORMAT.md \
        ~/.agents/skills/flesh-out-product/ADR-FORMAT.md || true

# Kun Chen's lavish (check the repo directly — SKILL.md path may move; search for it)
git clone --depth 1 https://github.com/kunchenguid/lavish /tmp/lavish-refresh
find /tmp/lavish-refresh -iname "SKILL.md"
# diff whatever's found against the "Visual review artifact" section of SKILL.md here

rm -rf /tmp/mattpocock-skills-refresh /tmp/lavish-refresh
```

Reconcile manually — don't auto-overwrite. This skill's versions are deliberately generalized (tracker-agnostic tickets, standalone research methodology, no hard dependency on either upstream skill being installed), so a straight copy would reintroduce dependencies this skill was rewritten to avoid. Pull in genuinely new *techniques*, not upstream's specific tool integrations, unless you're happy taking on that dependency.

After reconciling, update this file's source commit/date reference so the next refresh knows the baseline.

**Last reconciled:** 2026-08-03 — pulled four techniques from Matt Pocock's newly-graduated `wayfinder` (destination, fog of war, HITL guardrail, the too-big-for-one-session handoff). `grill-with-docs` and `lavish` not re-diffed this round. Note that `wayfinder` is the stage *upstream* of this skill: it resolves **decision** tickets, this skill emits **implementation** tickets.

## License preservation

Both upstream sources are MIT. The adapted content here remains freely reusable under the same terms; this file exists so the lineage and copyright holders stay traceable even though the content itself has been rewritten rather than copied verbatim.
