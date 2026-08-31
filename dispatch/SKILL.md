---
name: dispatch
description: Dispatch a prompt to a background subagent and return control immediately. Use when the user says "/dispatch <prompt>", "run this in the background", "hand this off to a subagent", or wants to keep working while a task runs. Supports context-inheriting forks, fresh agents, worktree isolation, and model overrides.
---

# Dispatch

Fire-and-forget: run the given prompt in a background subagent via the Agent tool, confirm launch in one line, and return control to the user. Results arrive later as a task notification.

## Arguments

Everything after `/dispatch` is the prompt, minus leading flags:

| Flag | Effect |
|------|--------|
| `--fork` | `subagent_type: "fork"` — subagent inherits this conversation's full context. Use when the task refers to "this", "the PR we discussed", or anything established in-session. |
| `--worktree` | `isolation: "worktree"` — force worktree isolation (default for code tasks, see below). |
| `--no-worktree` | Opt out of worktree isolation; agent works directly in the current tree. |
| `--model <m>` | Model override (`sonnet`, `opus`, `haiku`). Ignored with `--fork`. |
| `--type <t>` | Explicit `subagent_type` (e.g. `general-purpose`, `Explore`, `Plan`). |

No flags: pick sensibly — `--fork` if the prompt depends on session context, otherwise a fresh `general-purpose` agent.

## Worktree default for code tasks

A **code task** is any prompt that will create, edit, delete, or commit files in a git repository (fix, implement, refactor, migrate, write tests, apply review findings). For code tasks, pass `isolation: "worktree"` by default so the agent works on an isolated copy of the pertaining repo and never races the user's working tree. The worktree is created from the repo the task targets — if the prompt names a path in a different repo than the cwd, note that repo in the agent's prompt so it works there.

Skip worktree isolation (no flag needed) when:

- The task is read-only: review, explore, research, summarize, answer a question.
- The target is not inside a git repository.
- The user passed `--no-worktree`.

`--worktree` still forces it on for anything else.

## Procedure

1. Parse flags off the front of the args; the rest is the task prompt.
2. If the prompt depends on session context but `--fork` was not given, use fork anyway (a fresh agent can't see the conversation).
3. For a fresh (non-fork) agent, expand the prompt so it is self-contained: include file paths, PR numbers, branch names, and acceptance criteria the agent can't otherwise know. Tell it what to return, not what to display — its report comes back to you, not the user.
4. Call the Agent tool once with `description` (3–5 words), the expanded `prompt`, and any flag-derived options. Do not wait on it or poll.
5. Reply to the user with one line: what was dispatched and that results will arrive when it finishes. Then end the turn — do not block.

## When results arrive

Relay the agent's findings to the user in your own words — the raw report is not shown to them. If the agent produced files or a branch, name the paths.

## Constraints

- One dispatch per invocation. Multiple tasks = multiple `/dispatch` calls (they run concurrently).
- Never dispatch destructive or outward-facing actions (push, publish, delete, send) — those need the user watching.
- If already running as a subagent, refuse: execute inline instead of nesting.
