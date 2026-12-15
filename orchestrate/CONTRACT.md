# Contract

The objects and formats that both tiers share. The disciplines that bind every role are in [`SKILL.md`](SKILL.md). This file defines what they act on.

## Terms

- **Work item** (called a *unit* in the fleet): one part of the goal, with a spec, that one agent can land by itself.
- **Batch**: the work items that one child session takes, in order.
- **Ledger**: the parent's working memory, at `ledger_path`. It is never the source of truth.
- **Source of truth**: the repo, or GitHub when it is named as the source. It is durable.
- **Plan**: the file that says how one work item will be done. It has a `status`.
- **Claim**: a child's message that says which items it takes and which files it touches.
- **Handoff**: a child's final report to its parent.
- **Patch id**: the content identity of a branch's change. See Verification.

## Work-item schema

The field names are fixed. The file location is the project's choice.

- `id`: unique and stable.
- `milestone` and `track` (or `phase`): where the item sits in the goal.
- `spec`: the file or section that says what done means.
- `blocked_by`: ids that must land first.
- `unblocks`: ids that wait for this item. Each is the exact inverse of the matching `blocked_by` entry.
- `parallel_with`: ids that do not depend on this item.
- `gate`: `yes` when the item proves its milestone. A milestone's gate items decide the scout's order.
- `status`: one value from the table below.

Check the graph before you use it. It has no cycles. Every `blocked_by` entry has its matching `unblocks` entry.

## Status

The parent status and the plan status describe one item at two scales.

| Parent `status` | Plan `status` | Set by | Meaning |
| --- | --- | --- | --- |
| `not-started` | no file | — | Not in the queue. |
| `queued` | no file | queue scout | In the queue. Not yet handed out. |
| `assigned` | no file | parent | Given to a child. No claim yet. |
| `claimed` | no file | child | The child accepted the item. No plan yet. |
| `in-progress` | `draft` or `planned` | child | A plan exists. Code has not landed. |
| `landed` | `done` | parent, after verification | Verified on the source of truth. |
| `blocked` | `blocked` | child or parent | Stopped. The cause is recorded. |

- A child sets only `claimed`, `in-progress` and `blocked`.
- A child's report that it landed is a claim. The parent sets `landed` after it verifies the claim.
- A `blocked` item holds every item that lists it in `blocked_by`. The parent does not hand out a held item.
- A plan `done` is the child's claim that the item landed. The parent's `landed` is the verified state.
- In a top-level session, one session sets every status. It skips the claim step.

## Claim (child to parent)

Send the claim before any code. It states:

- the item ids the child takes, in order;
- the files each item will touch;
- the items the child leaves to peers, and why.

The parent answers `go`, or with a correction. The child writes no code before `go`. Peers may share facts with each other. Only the parent assigns items.

## Handoff (child to parent)

The child's final message. Keep it short. It has these parts, in this order:

1. The source-of-truth ref of each repo or base the run touched (SHA), and the date.
2. The status of each item, with evidence: `landed` (ref and SHA), `blocked` (the exact blocker), `in-progress` (the branch and what is left), or `not-started`.
3. Each open PR or branch, with the reason it is open.
4. `Next actions`: an ordered list, specific enough to start on item 1.
5. Decisions the spec did not give, one line each.
6. Owner actions, each with its exact action.
7. Hazards and limitations, such as a check that could not run here.
8. The last line, alone: `ALL DONE`, `BLOCKED` or `LIMIT`.

The final-line words mean:

- `ALL DONE`: nothing is left in the run's items. Each item the run took is landed, or is listed as a limitation with its owner action. Never write it while an item is in progress.
- `BLOCKED`: work remains. It needs an owner action, or a decision the sources do not give. Name each blocker and what clears it.
- `LIMIT`: the session cannot go on at its limit.

The parent's ledger is the only copy of a handoff. Do not write a handoff into the repo, into `/tmp` or into memory.

## Verification

- A claim is a fact only when you check it against the source of truth. Open the file, run the command, or have a handoff verifier check it (see [`BRIEFS.md`](BRIEFS.md)).
- An approval binds to content, never to a session or a commit hash. Compute the patch id with:

  ```
  git diff <base>...unit/<ID> -- . ':!<bookkeeping paths>' | git patch-id --stable
  ```

  The first field of the output is the patch id. A rebase with no conflict keeps it. A code change changes it.
- Mark a criterion only after you saw its test pass.
- A criterion that this environment cannot test stays unmarked. Record the cause. The parent decides whether the item can count as complete without it, and records that decision.
- Never weaken, delete or reword a criterion to make it pass. A split may move a criterion, unchanged.

## Recovery and truth

- Sessions have no memory. Rebuild state from committed files, the source of truth and the ledger. Never rebuild it from conversation history.
- The ledger is working memory. The source of truth is durable. When they differ, the source of truth wins. Record the drift in the ledger.
- When GitHub is the named source, GitHub wins over the local repo.

## Decision log

- One append-only file at `decision_log`. Only the parent writes it.
- Each entry has a date, an item id, the decision and the reason. An approval also carries the patch id. A REWORK list also goes here.
- A fork that changes another item, a criterion or a settled decision goes here, after the parent decides it.
- Small decisions (names, file layout, test structure) go in the plan or the handoff.
- Search the log by item id. Do not read all of it.

## Git

- Commit by path: `git commit -m "<message>" -- <paths>`. Never use `git add -A` or `git commit -a`. Subagents share one working tree.
- If git reports that the index is locked, wait and try again.
- History stays linear. There are no merge commits. Rebase, then fast-forward.
- Each commit message names the item id. Follow the repo's commit style. For example: `feat(<ID>): ...` for code, `docs(<ID>): ...` for plans and status.
- The orchestrator commits each result when the subagent that made it stops.
