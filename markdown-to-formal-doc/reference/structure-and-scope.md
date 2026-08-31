# Subskill: Structure & Scope (Pass 1)

Reshape the document into a formal skeleton **before** touching wording or typesetting. Reorganizing after prose cleanup or export wastes work.

## Always start by copying the source
```bash
cp "draft.md" "draft-working.md"   # or the final name, e.g. 2026-06-14-acme-technical-spec.md
```
Edit the copy. Keep the original for diffing and rollback.

## Title
- Give the document one clear, formal title as the single H1, e.g. `# Acme Technical Specification`.
- Match the title to the artifact type the reader expects: "Technical Specification", "Integration Specification", "Product Overview", "Proposal".

## Strip draft scaffolding
Remove blocks that belong to the drafting process, not the finished document, unless the user explicitly wants them:
- Metadata headers: `Audience:`, `Purpose:`, `Status: Draft`, `Classification:`, `Last updated:`.
- Internal process notes: leak-check logs, TODOs, reviewer comments, "(external view)" parentheticals.
- One-line summary *labels* like "One-paragraph summary." — keep the paragraph, drop the label.
- Glossaries and appendices the target reader won't actually use. (Keep a glossary only if the audience needs the term definitions.)

## Section numbering
For a clean formal document, prefer **heading-carried structure** over manual number prefixes:
- `## 1. Overview` → `## Overview`
- Manual numbers drift the moment a section moves or is deleted, and they collide with any auto-numbering at export.
- If the reader needs cross-references, let pandoc number sections at export (`--number-sections`) so the numbers stay correct automatically.
- Also drop in-text section symbols/refs (`see §4.2`) here, or convert to words ("see the Integration section") — see `symbol-cleanup.md`.

## Consolidate and cut
- **Merge** sections that cover the same thing (e.g. "EHR connectivity" + "Patient data import" → one "Connectivity" section).
- **Cut** low-value subsections that don't serve the audience (over-detailed mechanics, internal-only caveats, scoring/metrics the reader can't act on).
- **Condense** step-by-step procedures into a narrative paragraph when the reader needs the shape of the flow, not a runbook. Keep numbered steps only when the order is the point (a lifecycle, a setup sequence).

## Flag new claims before adding them
When a consolidation or rewrite would introduce a claim not in the source (e.g. "self-hosted/on-prem deployment available"), **stop and flag it**. Distinguish what the product *does* from what it's *ready to do*. Offer a hedged framing ("can be discussed for organizations that require it") rather than asserting an unverified capability. Never let a formatting pass silently upgrade a maybe into a promise.

## Output of this pass
A working copy with: final title, scaffolding removed, numbering decided, sections merged/cut/condensed, and any new-claim risks surfaced to the user. Hand off to Pass 2 (format-shape).
