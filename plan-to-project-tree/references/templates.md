# Templates

Shapes, not scripts. Drop a section that has nothing real to say; never keep a heading with filler under it.

## ROADMAP.md

```markdown
# Roadmap

Living tracker for the <program> build. Source of the step definitions and exit criteria: [design §N](<design-doc>#<anchor>). Update statuses here as work lands; keep detail in per-step plan files.

Last updated: YYYY-MM-DD.

## Milestones

Milestones are written "Milestone 1" … "Milestone N" (never bare `M1` if that namespace belongs to the design invariants).

<Ordering decision (YYYY-MM-DD): state any deviation from the design doc's order and why. The design doc stays unchanged; this table governs sequencing.>

| Milestone | Made of steps | Meaning |
|---|---|---|
| **Milestone 1: <capability>** | 0–2 | <what exists and is demonstrable when this lands> |

## Steps

| # | Step | Exit criterion (abridged — full text in design §N) | Status | Plan file |
|---|---|---|---|---|
| 0 | <step> | <observable condition> | not started | [<capability>/SPEC.md](<capability>/SPEC.md) + plans 01–0N |

## Long-lead external dependencies (start now, independent of step order)

| Item | Why | Lead time | Status |
|---|---|---|---|

## Open decisions gating early steps (design §N)

- **Step 1–2 gates:** <decision id and the choice pending>
```

## `<capability>/SPEC.md`

```markdown
# <Capability> — spec

> **Status:** `[PLANNED]` — rev 1.
> **Roadmap:** step N, Milestone N ([ROADMAP](../ROADMAP.md)).
> **Design references:** [design §N](../<design-doc>#<anchor>), invariant <id>.

## Goal

One paragraph: the capability that exists when this milestone is done, in product language.

## Scope (v0)

**In:** <the concrete surface built now>

**Out (later steps):** <each deferral with the step that picks it up>

## Architecture

### Data flow

<ASCII diagram: inputs, the one place side effects happen, outputs>

### Layout

<file/module tree with a one-line role per entry>

## Contracts

<Schemas, interfaces, wire formats. The parts other code must not break.>

## <Domain rules>

<Rules that outlive the build: metric definitions, split rules, invariants this milestone upholds.>

## Dependencies

<External services, datasets, credentials, other milestones.>

## Exit criteria

<Numbered, observable. Each one a check someone else can run.>

## Non-goals

## Open questions

<Anything the source doc left unresolved. Never resolve these silently.>
```

## `NN-<feature>.md`

```markdown
# NN — <Feature>

> **Status:** `[PLANNED]`.
> **Spec:** [SPEC.md](SPEC.md) — <section>.
> **Goal:** <one line: what works after this PR chain>.
> **Why:** <why this is worth its own plan and why now — the cost of getting it wrong>.
> **Depends on:** <earlier plans by number and what each provides, or "no other Milestone N plan">. **Unblocks:** <later plans by number and what they consume>.

## Scope

**In:** <files, commands, surfaces>

**Out:** <what a neighbouring plan owns>

## Build

1. <item — one landable change, named by deliverable>
2. …

## Pins chosen in this PR

<Decisions this PR fixes for everything downstream: seeds, thresholds, schemas, naming.>

## Acceptance criteria

| Criterion | Verified by |
|---|---|
| <observable behavior; SPEC exit criterion N where it closes one> | <test / local end-to-end run / staging or measured run> |

Not verified here: <what this plan leaves unproven, and where it gets proven>.

## Escalation

The builder stops and reports for: a change to a SPEC contract; a file owned by another plan. Everything else the builder decides and records under `## Deviations from the plan text`.

## Tests

- <test — the behavior it locks, not the function it calls>

## Deferred

<Known-good ideas explicitly not in this chain, with the trigger for picking them up.>
```

Add `## Deviations from the plan text` to a feature plan only while landing it — where the build diverged from this doc and why. Then flip the status to `[DONE]` with the shipped paths.
