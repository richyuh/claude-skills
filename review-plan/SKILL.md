---
name: review-plan
description: Iteratively harden a plan/design document via subagent review loop. Launches a fresh reviewer subagent to find gaps, assumptions, mistakes, and ambiguities; assesses the review; applies only high-quality suggestions; repeats until the reviewer explicitly approves or the iteration cap is reached. Use when the user says "/review-plan <file>", "review this plan until it's ready", or "harden this plan".
---

# Review Plan

Adversarial review loop for a plan document. Each round: a fresh subagent reviews the file, you triage its findings, apply only the ones that hold up, and repeat. Stop on explicit approval or after the iteration cap.

## Arguments

`/review-plan [flags] <path-to-plan.md> [extra focus notes]`

| Flag | Effect |
|------|--------|
| `--rounds <n>` | Max review iterations (default: the document's profile, else 3). |
| `--model <m>` | Reviewer model override (`fable`, `opus`, `sonnet`, `haiku`). Default: fork of the current model via `subagent_type: "fork"` when the plan depends on session context, otherwise a fresh agent inheriting the session model. |
| `--focus <topic>` | Extra emphasis for the reviewer (e.g. `--focus security`, `--focus rollout`). |

No path given: infer the plan file from conversation context (the doc just written or discussed). If genuinely ambiguous, ask.

## Profiles

The file name picks a profile: `ROADMAP.md`, `SPEC.md` for a milestone spec, or `NN-<feature>.md` (two digits, hyphen) for a feature plan. A `SPEC.md` with a `ROADMAP.md` beside it in the same directory is the central spec and gets the generic review, as does any other file. A profile sets the default rounds, and its kind of review and questions go into the reviewer prompt: for ROADMAP they replace the **Identify** list and the reviewer reports a result per milestone per check; for SPEC and feature plan they are added to it.

- **ROADMAP** — 2 rounds; run the second only if the first changed milestone order or boundaries. Systematic, not precise: walk every milestone row against the same checks and report a result per milestone per check, so nothing is skipped or sampled. Review only milestone order, boundaries and dependencies. Does each milestone name a capability that is demonstrable on its own? Any milestone that cannot be shown to someone? Any milestone that depends on a later one? Any long-lead dependency missing from the table? Does every capability in the source doc land in exactly one milestone? Is each milestone boundary a point where work could stop and still be useful? Exit criteria of milestones without a SPEC are provisional: do not review them for precision — each SPEC firms its own. Do not review wording or anything at feature level.
- **SPEC** — 3 rounds. Precise on contracts: every plan under it inherits them. Are the contracts complete enough to build against without guessing? Does anything conflict with the central spec (the central spec wins)? Are the exit criteria checkable by someone who did not write them? Is each exit criterion traced to the central spec section it comes from? Does any claim lack support in the source doc — and should it be an open question instead?
- **Feature plan** — 2 rounds. Granular and precise: check every claim about existing code against the code and cite file:line. Is this one landable PR chain, or two? Does it depend on a later-numbered plan? Does the `Depends on` line match what the plan actually consumes? Does every build item have a test that locks the behavior? Does every acceptance criterion name how it is verified? Are the decisions it pins for downstream work stated explicitly?

## Procedure

Repeat up to N rounds:

### 1. Launch reviewer subagent

Fresh agent per round — never reuse the previous reviewer, so each round reads the document cold, the way a new implementer would. Pass the plan path plus, when the plan's header links them (e.g. a `Spec:` line), the paths of the milestone spec and central spec it derives from. Prompt template (adapt paths/focus/profile):

> Review `<plan-path>` as a skeptical senior engineer who must implement it tomorrow. It derives from `<milestone-spec-path>` and `<central-spec-path>`. Identify:
> - **Gaps** — missing steps, unhandled cases, undefined interfaces, absent success criteria
> - **Assumptions** — anything taken as true but unverified (APIs, data shapes, perf, team capacity)
> - **Limitations** — scope constraints or trade-offs the plan doesn't acknowledge
> - **Mistakes** — factual/technical errors, contradictions, infeasible steps
> - **Ambiguities** — anything two implementers would interpret differently
> - **Simpler route** — whether a simpler route meets the plan's goal, and text that can be deleted. A finding may be a removal.
>
> For each finding: severity (blocker / major / minor), the exact section/line, a concrete suggested fix, and for any finding about code or a contract, the file:line or doc section it rests on. Verify claims against the actual codebase where the plan references real files or APIs — do not take the plan's word for it.
>
> End with an explicit verdict on its own line: `VERDICT: APPROVED` (ready to implement as written) or `VERDICT: NOT APPROVED` (blockers or majors remain). Approve only if you would start implementing without further questions.
>
> **Already considered, do not raise again unless you have new evidence:**
> - <one line per finding rejected in earlier rounds>

If a designated reviewer agent type exists in this session (e.g. a reviewer subagent), it may be used; otherwise `general-purpose` (or `fork` when session context matters).

### 2. Triage the review

You are the editor, not a stenographer. Triage blockers and majors only; minor findings go in the final report, not the plan. For each blocker or major, judge:

- **Apply**: real gap/error/ambiguity a fresh implementer would hit. Concrete, correct, actionable.
- **Reject**: reviewer misread the doc, invented a requirement, restated a deliberate scope decision as a flaw, nitpicked style, proposed scope creep, or made a claim about code or a contract without citing the file:line or doc section. Low-value or wrong findings get dropped — do not pad the plan to appease the reviewer.

When rejecting a blocker/major, note the reason in one line (for the final report and every later round's reviewer), since ignoring a blocker is a judgment call the user should see.

### 3. Address accepted findings

Edit the plan file directly. Keep the document's voice and structure; strengthen, don't bloat. Apply a removal by deleting the text. If a finding requires information you can get (read code, check an API), get it and resolve the point rather than adding a "TBD".

### 4. Check exit condition

- Reviewer said `VERDICT: APPROVED` — stop, report.
- Review has no blockers or majors — stop, report.
- Round cap reached — stop, report remaining open items.
- Otherwise — next round with a fresh reviewer.

## Final report

Short summary to the user:

- Rounds run, final verdict.
- Per round: findings applied vs rejected (counts + the notable ones, one line each).
- Rejected blockers/majors with the one-line reason.
- Minor findings, one line each.
- If not approved at cap: what's still open and your own judgment on whether it's ready to implement anyway.

## Notes

- Reviewer reads the file fresh each round; never paste the plan into the prompt if the agent can read it from disk.
- Each round reviews the *current* on-disk version, including your edits from prior rounds.
- Don't let rounds converge on churn: if round N's review only surfaces restyled versions of already-rejected findings, stop early and report — more rounds won't help.
- This skill runs synchronously in the session (not a /loop or cron); each round's triage is your judgment call in-context.
