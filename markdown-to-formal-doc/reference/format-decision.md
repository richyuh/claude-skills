# Subskill: Format-Shape Decisions — Prose vs Bullets vs Tables (Pass 2)

A formal document is not "all prose." It is the *right form per content type*. Decide deliberately, section by section. Most well-drafted sections are already in the correct form — the job is to find the few that aren't, not to rewrite everything.

## The rubric

| Use… | …for | Why |
|------|------|-----|
| **Prose paragraphs** | narrative, explanation, rationale, context | reads as authored, formal, connected |
| **Numbered lists** | ordered sequences, lifecycles, setup steps | the order is the information |
| **Bulleted lists** | discrete parallel items the reader scans — capability inventories, compliance commitments, reference lists | scanning is the point; bullets are the formal convention here |
| **Tables** | multi-dimensional data — comparison matrices, responsibility matrices, term/definition pairs, connection models | structure carries meaning across columns |

## Conversion triggers (list → prose)

Convert a list into a paragraph when **either** holds:
- It has only **1–2 items** — a two-bullet list is weak formatting; fold it into one flowing sentence/paragraph.
- Each "item" has grown into a **multi-sentence explanation** — those are paragraphs wearing bullet costumes. Make them short labeled paragraphs (bold lead-in + prose) or plain prose.

Convert prose → list only when the prose is secretly a parallel inventory the reader will want to scan item by item.

## Method: produce a decision table

Read the whole working copy, then emit a section-by-section recommendation the user can approve at a glance:

```
| Section | Current form | Recommendation | Why |
|---------|--------------|----------------|-----|
| Overview | Prose | Keep prose | Well-formed narrative |
| Capabilities | 11 bullets | Keep bullets | Scannable inventory |
| Setup steps | Numbered list | Keep numbered | Ordered lifecycle |
| Spreadsheet analysis | Intro + 2 bullets | Convert to prose | Only 2 items |
| Integration directions | 3 paragraph-bullets | Convert to prose | Each bullet is multi-sentence |
| Responsibilities | Table | Keep table | Responsibility matrix |
| Data handling | 6 labeled bullets | Borderline — lean keep | Parallel structure aids scanning |
```

Then summarize:
- **Clear wins** — the few sections to convert (call these out explicitly).
- **Borderline** — flag as the user's call; give your lean and the reason.
- Everything else **stays as is** — say so, so the user knows you reviewed it and didn't just skip it.

## Guidance
- Don't convert for its own sake. "Already correct" is the most common verdict and a valid one.
- A bold lead-in followed by 1–2 sentences ("**Term.** Explanation.") is the formal middle ground between a bullet and a full paragraph — good for labeled inventories that are too wordy for bullets but too parallel for flowing prose.
- These are editorial calls. Recommend, but let the user decide the borderline ones — don't apply silently.
