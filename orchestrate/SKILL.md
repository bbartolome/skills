---
name: orchestrate
description: Orchestrate a queue of work items across sessions: a parent hands batches to child sessions, and each child runs subagents through draft, revise, implement, review and land for each unit. Use to run a multi-unit goal across parent and child sessions, to resume an orchestration ledger, or when a parent assigns you a batch. For stateless one-shot batch scripts, use to-opencode; for navigator pairing, use to-llm.
---

# orchestrate

Two tiers work one queue of work items. The **parent** keeps the ledger, orders the batches and starts one **child** session per batch. Each child is a **fleet**: it runs a fresh subagent for each stage of each unit, and it hands its results back to the parent.

## Role

- **Parent**: you create or message child sessions. Read [`PARENT.md`](PARENT.md).
- **Fleet**: you are a child session, or a top-level session with no children. You run subagents over work items. Read [`FLEET.md`](FLEET.md).
- A top-level session is both tiers. It has no claim and no `go`. Every parent step applies to it directly.
- The objects and formats are in [`CONTRACT.md`](CONTRACT.md). Every message to a subagent or a child comes from [`BRIEFS.md`](BRIEFS.md). Fill its slots and keep its wording.

## Disciplines

Every role follows these five rules.

1. **State lives in files.** Record each result when it exists. Conversation is not state. Commit each result when its subagent stops.
2. **A claim is a fact only when checked** against the source of truth. A subagent's report is a claim. See [CONTRACT.md](CONTRACT.md#verification).
3. **Approvals bind to content.** Use the patch id, never a session id or a commit hash.
4. **Commit by path, keep history linear.** See [CONTRACT.md](CONTRACT.md#git).
5. **Every subagent is fresh.** Its brief holds its whole input. Never message an earlier subagent. The orchestrator briefs and checks. It does not write plans or code, and it does not fix a subagent's work.

## Parameters

Take these from the request. Otherwise use the default, and state the default in your first report.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `source_of_truth` | `repo` | `repo` (committed files) or `github` (the base branch, PRs and issues). |
| `base` | `main` | The branch that holds landed work. |
| `concurrency` | `1` | Children in flight. Raise it only when their files do not overlap and the machine can carry them. |
| `ledger_path` | `orchestrator-state.md` (git-ignored) | The parent's working memory. Never the source of truth. |
| `decision_log` | `decisions.md` | The append-only log. Only the parent writes it. |
| `plan_dir` | `plans/` | Where plan files live. |
| `item_dir` | `units/` | Where work-item files live. |
| `queue_file` | `plans/QUEUE.md` | The scout's queue file. |
| `bookkeeping_paths` | `plan_dir` and `item_dir` | Excluded from patch ids. |
| `checks` | the project's lint, test and build commands | Must all pass before landing. Find them in the repo's own config, such as `package.json` scripts. |
| `session_limit` | none | The number of child sessions and subagent runs this run may start. At the limit, start nothing new and finish what is running. A child's own `LIMIT` is separate: it is the child's context or usage limit. |

Spec paths, the index path and the worktree path come from the request or the ledger. Every brief receives them as slots.

Models and efforts per role:

| Role | Model / effort | Brief |
| --- | --- | --- |
| Child session | `haiku` / `xhigh` | Child |
| Scout | `haiku` / `medium` | Scout |
| Planner | `haiku` / `xhigh` | Planner |
| Reviser | `opus` / `medium` | Reviser |
| Implementer | `haiku` / `medium` | Implementer |
| Reviewer (one per review part) | `sonnet` / `medium` | Reviewer |
| Handoff verifier | `opus` / `medium` | Handoff verifier |

## Routes

- Parent work (order, batches, child cycle, accept): [`PARENT.md`](PARENT.md).
- Fleet work (pipeline, review, land, recovery): [`FLEET.md`](FLEET.md).
- Objects, statuses, claim, handoff, verification: [`CONTRACT.md`](CONTRACT.md).
- Messages to subagents and children: [`BRIEFS.md`](BRIEFS.md).
