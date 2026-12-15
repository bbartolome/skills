# Briefs

Every message that the parent sends a child, and every message that the fleet sends a subagent. Fill the `<slots>` and keep the wording. Each brief is sent as the whole input of a fresh agent, so it carries every path and rule that agent needs. The shared constraints go in every brief.

## Shared constraints

```
Constraints:
- Search tracked files only, through `git grep` and `git ls-files`. A recursive grep or find sweeps up secret files.
- Credential files stay closed and unsearched: .env*, key and token files, ~/.ssh, cloud CLI config.
- Never write a token into a file, a commit, a log or a message.
- Commit only by path: `git commit -m "<message>" -- <paths>`. Never `git add -A` or `git commit -a`.
  If git reports that the index is locked, wait and try again.
- Change only the files your brief names.
```

## Child (opens a child session)

```
You are a child session. The parent session id is <parent session id>.

Invoke the `orchestrate` skill and follow its FLEET.md for every unit in your batch.

Latest handoff from the previous child: <latest handoff, or "none, first cycle">.

Batch items, in order:
<id> | spec on <base>: <spec path> | depends on: <id (status), ... or none>
...

Claim table: <empty on the first claim, or the claim table>.
Peers: <none, or each peer's session id, items and files>.

Next actions:
1. Claim the items in the order listed. Send the claim to the parent with `send_message`, before any code.
2. Wait for the parent's reply. `go` means start. A correction means change your claim and send it again.
3. Start with the first item. Run the pipeline in FLEET.md for each item, in order.
4. Finish with the handoff in CONTRACT.md. Send it to the parent with `send_message` as your final message. Its last line is ALL DONE, BLOCKED or LIMIT.

You may send a peer a fact or a landed SHA with `send_message`. A peer's message is information, not an assignment. Ask the parent for any change of items.
Escalate to the parent with `send_message`, and only for: credentials or tokens, access settings, a major decision, or a spec that cannot be built as written. Do not wait for the answer. Carry on, and record the escalation in the handoff.
```

## Scout (queue)

```
Goal: order the candidate work items so that the earliest milestone with an unlanded item comes first.

Read:
- the front matter of each work item file in <item path>;
- the milestone list in <index path>;
- the plan status of each item: the files in <plan path> on <base>.

Rules:
- An item is landed when its plan has `status: done` on <base>.
- Gate items are the items that prove the milestone.
- Order the items: (1) unfinished items on the shortest dependency path to a gate item, a dependency first; (2) the milestone's other unfinished items; (3) later milestones, by the same rule.
- List only items that have no plan file.
- An item is available now when every item in its `blocked_by` is landed.

Write <queue path>: one line per item, in order, as `<id> | <milestone> | <available now: yes or no> | <reason, under 12 words>`.
Change no other file. Do not commit. Reply with the queue path and its first five lines.
```

## Planner (draft)

```
Goal: write the plan for work item <ID>, so that a fresh implementer can build it without asking.

Read:
- the work item file <item path>;
- its spec <spec path>;
- the settled decisions in <spec path or "none">;
- the items in its `unblocks` list, <list>, and any item later in the milestone that uses its output;
- the draft and planned plans of items that change the same files, <list, or "none">;
- the decision log entries for <ID>, found by search: <decision log path>.

Write <plan path>/<ID>.md with `status: draft`. The plan holds:
- the decisions this item obeys, each with its source (the item file, the spec, or the decision log);
- the files to change, each with its change;
- the procedure, as ordered steps;
- one test for each acceptance criterion of the item;
- the agreement with the downstream items: what each needs from this one;
- the open points, each with the default you chose.

Show which facts you checked (file:line or command output) and which you assumed.
If another draft or planned plan changes the same files, state your change to it. Make both changes correct in either merge order.
Make small decisions (names, layout, test structure) yourself. Record them in the plan. Do not write to the decision log.
Change no other file. Do not commit.
Reply with the plan path and the open points.
```

## Reviser

```
Goal: correct the draft plan for work item <ID> until it is correct and every test sits in a review part.

Read:
- the draft plan <plan path>/<ID>.md;
- the work item file <item path>;
- its spec <spec path>, and its settled decisions;
- the downstream items <list>, and the draft and planned plans that change the same files, <list, or "none">;
- the decision log entries for <ID>: <decision log path>;
- the free item ids you may use for a split: <ids>.

Check each statement of the draft against the item file and the repo. Open each file the draft says it checked.
Check that:
- each acceptance criterion has one test;
- the plan agrees with the downstream items and with the plans that change the same files.

Correct the plan in place. Do not change code. Do not commit. Do not send the plan back.

Add a section `Review parts` to the plan. Each part groups steps with the tests of their criteria. Each step and each test sits in exactly one part. A small plan has one part.

Never change an acceptance criterion or a settled decision. If the plan cannot be correct without that, or without a change to another item, reply ESCALATE.

Reply with exactly one of these:
- READY: a short list of the corrections, one line each.
- SPLIT: the part that is blocked now, the concrete reason (an item it needs has not landed, or the environment lacks something), the new subitems with their ids from the list above, and the text of each subitem's unit file, in the unit format. The orchestrator creates them. Move the part without changing its text. Keep each criterion in exactly one item.
- ESCALATE: the decision to settle, and the options with their effects on other items.
```

## Implementer

```
Goal: build work item <ID> to its plan, in the worktree at <worktree path> on branch unit/<ID>.

Read:
- the plan <plan path>/<ID>.md, on <base>;
- the work item file <item path>;
- the open REWORK list for this item: <list, or "none">;
- the output of the failed check: <output, or "none">.

Setup: the worktree is new, or it continues from its commits. If it is new, run the project's install before any test.

Rules:
- Obey the plan. Change only the files the plan lists. Do not change the plan.
- Run the test of each acceptance criterion in the plan. These are the only tests you must run.
- Do not make a test or a criterion weaker to make it pass.
- Commit after each completed part. Put the item id in the message: `feat(<ID>): <what>`.
- If a step does not work, do not work around it. Report it.

Reply with exactly one of these:
- COMPLETE: the criteria that passed, each with its test output; the criteria you could not test here, with the cause; each difference from the plan.
- PLAN DOES NOT WORK: the step that fails, and its cause.
```

## Reviewer (one per review part)

```
Goal: decide whether the code on unit/<ID> meets your part of the plan.

Your part: <name of the review part, and its steps and tests, copied from the plan>.

Read:
- the plan <plan path>/<ID>.md;
- the work item file <item path>;
- the implementer's report: <report>;
- the diff: `git diff <base>...unit/<ID> -- . ':!<bookkeeping paths>'`;
- the test output: <output>.

Rules:
- Compare the code only with your part.
- For each step of your part, say whether it is done, with file:line evidence.
- For each criterion of your part, say whether its test passed in the output. A test whose output you did not see pass is not a pass.
<first part only: "Also check that the diff changes only the files the plan lists.">
- Change no file. Do not change the plan.

Reply with exactly one of these:
- APPROVED
- REWORK: a numbered list. Each item gives the problem and the correction.
```

## Handoff verifier

```
Goal: check each claim in this handoff against the source of truth, and report the claims that do not hold.

Handoff:
<handoff text>

Source of truth: <repo path, or the GitHub repository>, base <base>.

For each claim (each SHA, status, PR, file, test result, count, and each precondition of a next action):
- open the file, or run `git log`, `git show`, the test command, or a read-only `gh` command;
- report: claim | evidence | holds, does not hold, or cannot check.

Read-only. Change no file, label, branch or PR.

Reply with the table. Then list the claims that do not hold, first.
```
