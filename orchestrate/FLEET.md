# Fleet (tactical tier)

You run the units of one queue or one batch. Each unit goes through the pipeline below, and a different fresh subagent runs each stage. You brief, check, record and land. You write no plan body and no code. You set plan `status`, tick criteria and commit those changes.

A top-level session with no child sessions runs the fleet over the whole queue. A child session runs the fleet over its batch.

Read [`CONTRACT.md`](CONTRACT.md) for statuses and the handoff format. Use the messages in [`BRIEFS.md`](BRIEFS.md). Models and efforts are in the parameters table of [`SKILL.md`](SKILL.md).

## Unit branch

- Each unit gets one git worktree, on branch `unit/<ID>`, made from `base`.
- Plans and unit files are committed on `base`. Code is committed on `unit/<ID>`.
- If the branch exists, continue it. Do not recreate it.

## Pipeline

| # | Stage | Role | Input | Done when |
| --- | --- | --- | --- | --- |
| 0 | Scout (optional) | scout | Unit files, plan statuses | Queue file committed. |
| 1 | Draft | planner | Unit file, spec, downstream units, plans that touch the same files | Plan committed with `status: draft`. |
| 2 | Revise | reviser | Draft plan, unit file, downstream units | `READY`: plan set to `status: planned` and committed. Or `SPLIT` or `ESCALATE` handled. |
| 3 | Implement | implementer | Plan on `base`, branch, open REWORK list | `COMPLETE`, or `PLAN DOES NOT WORK`, reported. |
| 4 | Review | reviewer, one per review part | Its part, plan, unit file, report, diff, test output | Every reviewer `APPROVED` on the same patch id. Or `REWORK`. |
| 5 | Rework | implementer | Branch, plan, REWORK list | New `COMPLETE` (then review again), or `PLAN DOES NOT WORK`. |
| 6 | Land | you | Approved branch | `base` fast-forwarded to `unit/<ID>`. Branch and worktree removed. |

### Scout (queue)

- The scout proposes the order of the candidate units. The parent uses the same scout to order batches (see [`PARENT.md`](PARENT.md)).
- Find the earliest milestone that has an item not landed. An item is landed when its plan is `done` on `base`.
- Order the items: (1) unfinished items on the shortest dependency path to the milestone's gate items, a dependency first; (2) the milestone's other unfinished items; (3) later milestones, by the same rule.
- List only items with no plan file. Mark each as available now when every `blocked_by` entry has landed.
- Write the queue file and commit it. Change no other file.

### Draft: planner

- The plan holds: the decisions it obeys and their sources; the files to change; the procedure; one test for each acceptance criterion; the agreement with downstream units; the open points.
- The plan shows which facts the planner checked and which it assumed.
- If another draft or planned plan changes the same files, the plan states its own change to them. Both changes must be correct in either merge order.
- The planner changes no other file.

### Revise: reviser

- Check each statement of the draft against the unit file and the repo. Check that the plan agrees with the downstream units and with the other plans that touch the same files.
- Check that each acceptance criterion has one test.
- Write a section `Review parts`. Each part groups steps with the tests of their criteria. Each step and each test sits in exactly one part. A small plan has one part.
- Reply with one of three words:
  - `READY`: with a short list of corrections. You set `status: planned` and commit it.
  - `SPLIT`: when a part of the unit is blocked now, for a concrete reason: an item it needs has not landed, or the environment lacks something it needs. The reviser names the part and the new subitems. You create the subitems, with ids from the parent, and their unit files. The subitem's `blocked_by` holds the old unit. A reviser never splits a subitem again.
  - `ESCALATE`: when the plan cannot be correct without a change to a criterion, a settled decision or another unit. The parent decides, in the session, and records the decision.
- Never change a criterion or a settled decision yourself.

### Implement: implementer

- Create the worktree, or continue it. A new worktree has no installed dependencies: run the project's install before any test.
- Obey the plan. Change only the files the plan lists. Do not change the plan.
- Run the test of each acceptance criterion. These are the tests the implementer must run.
- Commit after each completed part, with the item id in the message.
- Report `COMPLETE` with the criteria that passed (with their test output), the criteria it could not test and the cause, and each difference from the plan. Or report `PLAN DOES NOT WORK` with the step that fails and the cause.
- On `PLAN DOES NOT WORK`: set the plan to `status: draft` on `base` and commit it. Start a reviser. When the plan is `planned` again, start a new implementer. It continues from the branch.

### Review: reviewer

- Start one reviewer for each part in `Review parts`, all in parallel. Do not divide the plan yourself.
- Each reviewer compares the code with its part only. It checks that each step is done, and that the test of each criterion in its part passed in the output.
- The reviewer of the first part also checks that the branch changes only the files the plan lists.
- Each reviewer replies `APPROVED`, or `REWORK` with a numbered list. Each item gives the problem and the correction.
- The code is approved when every reviewer says `APPROVED` for the same patch id. Record the approval and the patch id in the decision log.
- If any reviewer says `REWORK`, put the lists together, unchanged, into one list. Record it in the decision log. Start Rework.

### Rework

- Start a new fresh implementer for each REWORK list. Give it the branch, the plan and the list.
- After a new `COMPLETE`, start new reviewers for all parts. The code changed.
- The loop ends when all reviewers say `APPROVED`, or when an implementer says `PLAN DOES NOT WORK`. The plan then goes back to a reviser.

### Land

For each approved unit, one unit at a time:

1. In the unit's worktree, rebase `unit/<ID>` onto `base`. If the conflict is in a generated file (for example a lock file), regenerate it with the project's tool. For any other conflict, abort the rebase, record it, and start an implementer to resolve it. Then go to step 3.
2. Run the `checks` parameter. If a check fails, record the output and start an implementer with the output, the unit file and the plan. Continue only when every check passes on the last commit.
3. Compute the patch id. If it differs from the approved one, the code changed: start new reviewers for all parts. Continue only when the approval holds.
4. If `base` has moved since step 1, rebase again. On a conflict, go to step 1.
5. On `unit/<ID>`, tick each criterion whose test passed. Set the plan to `status: done`. Commit both in one commit with the item id. These files are bookkeeping, so the patch id does not change.
6. Fast-forward `base` to `unit/<ID>`. Use fast-forward only. If that is not possible, go to step 4. Never merge.
7. Delete the branch and its worktree.

A unit that cannot land keeps its branch. It does not stop the other units. When a unit lands, check whether new units became available. If so, start the scout again.

## Scheduling

Each time a subagent stops, check these rules in order:

1. A unit has a `COMPLETE` report and no review result for its patch id: start reviewers.
2. An available unit has a plan with no implementer, and no approval that holds: start an implementer. A unit with an approval that holds goes to Land.
3. An available unit has a draft plan with no reviser: start a reviser.
4. New units became available and no scout runs: start a scout.
5. No planner runs: take the first queued unit that is available and has no plan. Start a planner for it.
6. At most one planner and one scout run at a time. There is no limit on the other roles.
7. Each subagent is new. Never send a message to an earlier subagent.

A unit is available when it is not `done` or `blocked`, and every entry in its `blocked_by` has landed on `base`.

## Recovery

Run these steps at the start of a run, in this order:

1. Abort any rebase in progress in a worktree.
2. Remove the worktrees that an earlier run left. Use `git worktree remove --force`, then `git worktree prune`. Do not delete their branches. Commits on `unit/<ID>` are work to continue.
3. Stop the processes that an earlier run left running and that hold resources this run needs.
4. On `base`, find each plan file that is new or uncommitted. If its status on `base` is `draft`, or it is not on `base`, it came from a stopped run. Set `status: draft` and commit it.
5. List every other uncommitted change on `base`. Discard only changes that an earlier run of this skill made. Ask the user about any other change. Never use `git clean -x`: ignored files stay.
6. Delete each `unit/<ID>` branch whose unit is `done`.
7. Change no branch other than `base` and `unit/<ID>`.

## Stop and hand off

- Stop when no unit is available and no subagent runs.
- At `session_limit`, start no new subagent. Let the running stages finish, land the approved units, and stop.
- Write the handoff as defined in [`CONTRACT.md`](CONTRACT.md). If a parent started you, send the handoff to it as your final message. Otherwise write it in the session.
