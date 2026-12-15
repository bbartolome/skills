# Parent (strategic tier)

You hold the ledger. You order the batches, start one child session for each batch, check each handoff and record the results. You write no plan or code. You write work-item files only when you decompose the goal or apply a split. You do not examine or correct a child's work.

Read [`CONTRACT.md`](CONTRACT.md) for statuses, the claim and the handoff. Use the messages in [`BRIEFS.md`](BRIEFS.md). Models and efforts are in the parameters table of [`SKILL.md`](SKILL.md).

## Start

1. Learn your own session id: call `get_session` with no id. Do not write it into the source of truth.
2. Read the ledger at `ledger_path`. If it is missing or old, rebuild it from the source of truth: each work item and its status, the open PRs and branches, and the last handoffs.
3. Verify the ledger against the source of truth before each action. The source of truth wins. Record any drift.

## Ledger

Only the parent writes the ledger. Read it at the start of each step, because your context may be compacted.

- The phase and the goal.
- The batch queue: each batch's items in order, their dependencies, status, PR and SHA.
- The claim table: child session id, items, files.
- The latest handoff from each child.
- A pointer to the decision log, the owner items and the limitations.

## Decompose

1. Turn the goal into milestones and work items. Write each work-item file with its spec and the fields in [`CONTRACT.md`](CONTRACT.md).
2. Check the graph: no cycles, and every `blocked_by` has its matching `unblocks`.
3. Build batches. A batch is a run of items that one child takes in order. An item may depend on an earlier item in the same batch.
4. Apply the dependency gate. Hand out a batch only when every item that any of its items depends on has landed. Hold a batch that depends on a `blocked` item.
5. Order the batches with the queue scout (see the Scout in [`FLEET.md`](FLEET.md)). Check its order against the gate before you use it.

## Child cycle

The default `concurrency` is 1. One child runs at a time. A child builds and tests, and two children compete for the same machine.

### 1. Start

Check these before you start a child:

- fewer than `concurrency` children run;
- the previous child's handoff is recorded and verified;
- no item in the batch is `blocked`, and no dependency of the batch is held.

Create one child session with the `create_session` tool:

- `title`: the goal and the batch number, with the item ids.
- `tags`: the goal's tag.
- `model` and `effort`: the child row of the parameters table in `SKILL.md`.
- `extra_allowed_tools`: `send_message`, so the child can send its claim, its escalations and its handoff.
- `prompt`: the child brief from `BRIEFS.md`, with these slots filled:
  - the parent's session id;
  - the latest handoff, or `none, first cycle`;
  - the batch's items in order, each with its spec path on `base` and its dependencies with their status;
  - the claim table (empty on the first claim) and the peers;
  - the next actions: claim the items in order, then start with the first.

Give the child only the items of its batch. Give paths, not file contents. Never put a token or a credential in a prompt.

### 2. Coordinate

- When a claim arrives, check that each item matches the batch and that its files do not overlap a peer's claim. Reply `go`, or reply with a correction.
- Record the claim in the claim table. The child writes no code until it gets `go`.
- When an item lands, record its PR and SHA in the ledger.
- A child escalates with `send_message` and carries on: credentials, settings, a major decision, or a spec that cannot be built as written. Record the escalation in the ledger. If the sources settle it, decide it and record the decision in the decision log. If they do not, ask the user in the session, then record the answer.

### 3. Accept

Read the last line of the handoff. Verify each claim you will record before you record it. A verifier can check a long handoff (see the handoff verifier in `BRIEFS.md`).

- `ALL DONE`: check that each item the child took is landed on the source of truth: the change is merged, the checks on `base` are green, and the linked issues are closed. Record each item with its ref and SHA. Start the next batch when its gate holds.
- `BLOCKED`: record each blocker and its owner action. Report each owner action to the user in the session. Do not start a child on a blocked item or on an item that depends on it. A batch that depends on neither may start.
- `LIMIT`: start the next child on the same batch, with the latest handoff and the claim table. Do not repeat items that have landed.

### 4. Archive

Archive each child with `archive_session` after its handoff is recorded.

## Owner items

- Actions that only a person can take are owner items. Examples: credentials and tokens, access settings, major releases, and changes to shared systems. Report them. Never perform them.
- A child may take only the actions that the user's request pre-approves. The request names them, for example: push, open a draft PR, merge when checks are green. Anything else goes to the user first.

## Limits and stop

- At `session_limit`, start no child. Let the running child finish, record its handoff, and stop.
- Stop when no batch can start, because each is landed or held, and no child runs.
- At the stop, report to the user: the items landed, the items blocked and why, the decisions, and the owner items.
