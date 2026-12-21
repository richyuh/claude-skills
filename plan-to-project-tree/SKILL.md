---
name: plan-to-project-tree
description: Expand a single plan or design document into a structured specs/ tree — central SPEC.md, ROADMAP.md, one MNN-<capability> directory per milestone with a durable milestone SPEC.md, and numbered feature plans in build order. Use when the user says "/plan-to-project-tree <file>", "expand this plan into milestones", "turn this design doc into a roadmap + specs", "break this plan into build steps", or has one big plan file and wants the specs directory structure built from it.
---

# Plan to project tree

Turn one plan/design file into the planning tree:

```
specs/
  SPEC.md                      central spec (spans all milestones) — the source doc, moved here
  ROADMAP.md                   milestone numbering, statuses, milestone -> directory map
  MNN-<capability>/            one directory per milestone, numbered and named by capability
    SPEC.md                    milestone spec: durable "what and contracts" for that milestone
    NN-<feature>.md            feature-level plans, numbered in build order
```

## Rules that govern every file you write

1. **Milestone directories are named `MNN-<capability>`:** capital M, the two-digit milestone number, a hyphen, the capability name. Reference milestones as "Milestone 3" spelled out.
2. **The milestone spec outlives the build; feature plans are disposable.** Milestone spec = what and contracts. Feature plan = how, one PR chain each, retired to `[DONE]` when merged.
3. **Status tag at the top of every milestone spec and feature plan:** `[PLANNED]`, `[IN PROGRESS]`, `[DONE]`, `[SUPERSEDED by <link>]`.
4. **Conflicts resolve upward:** the central spec is authoritative and revisioned; a milestone spec or plan defers to it.
5. **Name by what it delivers, not how it works.** The label must stand alone with the description covered. Write the boring literal name first.
6. **Invent nothing.** Every claim traces to the source doc. Where the source is silent, write an explicit `## Open questions` entry — never a plausible-sounding guess.
7. **Every milestone and SPEC states exit criteria** — an observable condition, not "done". A milestone without a SPEC states one provisional line; its SPEC firms it.

## Procedure

1. **Read the source doc in full.** If it has a build-sequence / phases / steps section, that informs milestone order and boundaries; it is not a level in the tree, and its numbering is carried into no file you write. Note invariants, numbered requirements, and open decisions — they get referenced, not restated.
2. **Draft the milestone list.** Derive milestones from the source doc as *deliverable capabilities* — each milestone is one sentence of the form "when this lands, X exists and is demonstrable". Mark which milestone is first externally showable. Propose an `MNN-<capability>` directory name per milestone.
3. **Confirm before writing.** Show the user the milestone table (number, capability name, one-line meaning) and the proposed build order. Ask about any ordering deviation from the source doc. Do not create files until they confirm — renaming a tree later is expensive.
4. **Write ROADMAP.md** — one milestone table with exit criterion, status and Plans link, long-lead external dependencies, open decisions keyed by milestone. Statuses start `not started` except work already done. **Run its review gate before writing anything under it.**
5. **Write the active milestone's `MNN-<capability>/SPEC.md`.** Later milestones live as ROADMAP rows until reached — a SPEC written years ahead of its build is fiction. **Run its review gate before writing feature plans**, which inherit every contract it gets wrong. Then update the milestone's ROADMAP row: exit criterion abridged from the SPEC, Plans linked to it.
6. **Write the feature plans, split by PR chain.** Each `NN-` plan is one landable chain: 4-8 build items, its own tests, an entry in the SPEC. If a plan needs more than ~8 items, split it. A plan states decisions and contracts, not code or SQL. Number in build order; earlier plans must not depend on later ones. **Every plan gets its own review gate.**
7. **Move the source doc to `specs/SPEC.md`** if not already there, and link it from every milestone spec's "Central spec references" line.
8. **Reread only the headings and labels.** Any that needs its body to make sense gets renamed. Then report the tree.

## When a milestone closes

If the source doc is `specs/SPEC.md` and `specs/ROADMAP.md` exists, the tree exists: write only the newly active milestone's SPEC.md and feature plans (steps 5–6, with their review gates), update the milestone's ROADMAP row from the SPEC (exit criterion, status, Plans link), and regenerate nothing that exists.

## Review gates

Every doc this skill writes gets reviewed before the docs that depend on it are written. Order matters: ROADMAP, then milestone spec, then each feature plan; the central spec is the input and is not reviewed here. A flaw in the ROADMAP's milestone split propagates into every SPEC; a wrong contract in the SPEC propagates into every plan. Reviewing at the end means rewriting the tree.

For each doc, in that order:

1. Run `/review-plan <path>` (the reviewer-subagent loop); it applies the review profile for each doc type.
2. Apply the findings you judge correct; for each one you reject, say why in one line to the user rather than silently dropping it.
3. Record what changed: bump the doc's `rev` in its status line (`rev 2 after review round 1 (…)`), so a later reader sees the doc was hardened and against what.
4. Re-run only if the round produced structural changes — a round that yields wording nits is the stopping signal.

Cost note: this is one reviewer loop per doc. On a milestone with six feature plans that is eight loops. Say so before starting, and offer to gate reviews to ROADMAP + SPEC + plan 01 when the user wants it cheap.

## After writing

- If the repo has a CLAUDE.md, add or verify the documentation-organization section so the rules survive the session.
- Report the tree, and the review round count per doc.

Templates for ROADMAP.md, SPEC.md, and `NN-<feature>.md`: `references/templates.md`.
