# Subskill: Prose Cleanup & De-AI Symbol Triage (Pass 3)

Two goals: tighten the prose (concision), and remove the symbols that signal machine-generation. For deeper sentence-level editing, invoke the `writing-clearly-and-concisely` skill. This file covers the symbol triage that makes a doc sound human.

## The governing rule: vary the replacement
The tell isn't only the symbol — it's *uniformity*. Replacing every `—` with the same character still reads as machine output. Triage each instance and choose the fix that fits **that** sentence: comma, period, colon, parentheses, or deletion. Variety is what reads as human.

## Em-dashes (the primary AI tell)
1. **Find and count** them all:
   ```bash
   grep -nE '—|--' working.md
   ```
2. **Triage by role** — not every dash is an AI tell:
   - **Prose em-dashes** (mid-sentence asides, appositives): the real tell. Rewrite with varied punctuation.
   - **Table "N/A" / range markers** (`—` alone in a cell, or `5–10`): legitimate convention. **Leave intact.**
3. **Rewrite the prose ones with variety:**
   | Pattern | Fix | Example |
   |---------|-----|---------|
   | dash adds a throwaway clause | **delete it** | `overview — to help X` → `overview to help X` |
   | dash wraps a parenthetical list | **parentheses** | `output — A, B, C — through` → `output (A, B, C) through` |
   | dash joins two full clauses | **period (split)** | `is enough — no Y needed` → `is enough. No Y is needed.` |
   | dash introduces a short tail | **comma** | `imported — each reversible` → `imported, each reversible` |
   | dash precedes a definition/expansion | **colon** | `one rule — never block` → `one rule: never block` |

## Arrow symbols (`→`, `->`, `⟶`)
Arrows are shorthand; formal prose uses words.
```bash
grep -nE '→|->|⟶|=>' working.md
```
Rewrite as full sentences: `Data flows from A into B.` not `A → B`. While you're in those lines, break any run-on semicolon / "e.g." punctuation into plain sentences.

## Section symbols (`§`)
```bash
grep -nE '§' working.md
```
Replace `§` with the word "Section" (`§4.2` → `Section 4.2`), and pluralize cleanly (`§§3.5, 3.6` → `Sections 3.5 and 3.6`). **Better**, if the user finds section refs distracting: remove them and refer by name ("see the Integration section"). Coordinate with Pass 1's numbering decision — if you dropped manual numbers, you must drop or reword the refs too.

## Horizontal-rule borders (`---`)
Decorative `---` separators between sections read as draft/markdown scaffolding and become stray lines on export.
```bash
grep -nE '^---+$' working.md
```
Remove them; headings already delimit sections.

## Other common AI tells to sweep
- **"Not only X but also Y"**, **"It's worth noting that"**, **"In today's …"**, **"delve"**, **"leverage"** as a verb, **"robust/seamless/comprehensive"** stacked as filler.
- **Tripled parallelism** ("fast, reliable, and scalable") on everything — vary or cut.
- **Bold lead-ins on every bullet** when only some carry a real label.
See `writing-clearly-and-concisely/signs-of-ai-writing.md` if present for the fuller list.

## Verify
After the sweep, confirm the prose symbols are gone (table markers may remain by design):
```bash
grep -nE '→|->|§|^---+$' working.md && echo "WARN: symbols remain" || echo "clean"
grep -nE '—' working.md   # review remaining: should only be table N/A markers
```
Report counts ("removed 15 prose em-dashes, kept 6 table markers; 3 arrows, 8 § refs gone").
