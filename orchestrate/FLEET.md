# Fleet (tactical tier)

You run the units of one queue or one batch. Each unit goes through the pipeline below, and a different fresh subagent runs each stage. You start the subagents with the briefs in [`BRIEFS.md`](BRIEFS.md), route their replies, and commit what they write. You write no plan body and no code. You set plan `status`, tick criteria and commit those changes.

A top-level session with no child sessions runs the fleet over the whole queue. A child session runs the fleet over its batch.

A top-level session is both tiers. It has no claim and no `go`. Every step that [`PARENT.md`](PARENT.md) gives the parent applies to it directly, and it writes the work-item files itself.

Read [`CONTRACT.md`](CONTRACT.md) for statuses and the handoff format. Models and efforts are in the parameters table of [`SKILL.md`](SKILL.md).

## Unit branch

- Each unit gets one git worktree, on branch `unit/<ID>`, made from `base`.
- Plans and unit files are committed on `base`. Code is committed on `unit/<ID>`.
- If the branch exists, continue it. Do not recreate it.

## Pipeline

| # | Stage | Role | Input | Done when |
| --- | --- | --- | --- | --- |
| 0 | Scout (optional) | scout | Unit files, plan statuses | Queue file committed. |
| 1 | Draft | planner | Unit file, spec, downstream units, plans that touch the same files | Plan committed with `status: draft`. |
| 2 | Revise | reviser | Draft plan, unit file, downstream units | `READY` committed as `status: planned`. Or `SPLIT` or `ESCALATE` routed. |
| 3 | Implement | implementer | Plan on `base`, branch, open REWORK list | `COMPLETE`, or `PLAN DOES NOT WORK`, reported. |
| 4 | Review | reviewer, one per review part | Its part, plan, unit file, report, diff, test output | Every reviewer `APPROVED` on the same patch id. Or `REWORK`. |
| 5 | Rework | implementer | Branch, plan, REWORK list | New `COMPLETE` (then review again), or `PLAN DOES NOT WORK`. |
| 6 | Land | you | Approved branch | `base` fast-forwarded to `unit/<ID>`. Branch and worktree removed. |

### Scout (queue)

- Start the scout with its brief when a run starts, and again when new units become available.
- When it writes the queue file, commit that file. The scout changes no other file.
- The parent uses the same scout to order batches (see [`PARENT.md`](PARENT.md)).

### Draft

- Start the planner with its brief.
- When it stops, commit the plan with `status: draft`, message `docs(<ID>): draft plan`.

### Revise

Start the reviser with its brief. Route its reply:

- `READY`: set the plan to `status: planned` and commit it, message `docs(<ID>): plan revised, status planned`. Then apply the scheduling rules below.
- `SPLIT`: create the subitem files from the reply, with the ids the brief gave. Set each subitem's `blocked_by` to name the old unit, so that no subitem is available before the old unit is done. Add each subitem to the old unit's `unblocks`. Commit the files in one commit. Then start a new reviser on the old unit. A reviser never splits a subitem again.
- `ESCALATE`: if the sources settle the decision, decide it, record it in the decision log, and start a new reviser with the decision. If they do not settle it, ask the user. Until you have an answer, set the unit to `blocked`, record the cause in the plan, and go on to the next unit.

### Implement

- Create the worktree, or continue it. Start the implementer with its brief.
- On `COMPLETE`: start the reviewers.
- On `PLAN DOES NOT WORK`: set the plan to `status: draft` on `base`, commit it, and start a reviser. When the plan is `planned` again, start a new implementer on the same branch.

### Review

- Start one reviewer for each part in `Review parts`, all in parallel, each with its brief. Do not divide the plan yourself.
- When every reviewer says `APPROVED` for the same patch id, record the approval and the patch id in the decision log, commit that file, and go to Land.
- If any reviewer says `REWORK`, put the lists together, unchanged, into one list. Record the list in the decision log, commit that file, and start Rework.

### Rework

- Start a new fresh implementer with the REWORK list, the branch and the plan.
- After a new `COMPLETE`, start new reviewers for all parts. The code changed.
- The loop ends when every reviewer says `APPROVED`, or when an implementer says `PLAN DOES NOT WORK`. On `PLAN DOES NOT WORK`, handle it as in Implement: set the plan to `status: draft`, commit it, and start a reviser.

### Land

For each approved unit, one unit at a time:

1. In the unit's worktree, rebase `unit/<ID>` onto `base`. If the conflict is in a generated file (for example a lock file), regenerate it with the project's tool. For any other conflict, abort the rebase, record it, and start an implementer to resolve it. Then go to step 3.
2. Run the `checks` parameter. If a check fails, record the output and start an implementer with the output, the unit file and the plan. Continue only when every check passes on the last commit.
3. Compute the patch id. If it differs from the approved one, the code changed: start new reviewers for all parts. Continue only when the approval holds.
4. If `base` has moved since step 1, rebase again. On a conflict, go to step 1.
5. On `unit/<ID>`, tick each criterion whose test passed. Set the plan to `status: done`. Commit both in one commit with the item id. These files are bookkeeping, so the patch id does not change. A plan `done` is the child's claim that the unit landed. The parent verifies it.
6. Fast-forward `base` to `unit/<ID>`. Use fast-forward only. If that is not possible, go to step 4. Never merge.
7. Delete the branch and its worktree.

A unit that cannot land keeps its branch. It does not stop the other units. When a unit lands, check whether new units became available. If so, start the scout again.

## Scheduling

Each time a subagent stops, check these rules in order:

1. A unit has a `COMPLETE` report and no review result for its patch id: start reviewers.
2. An available unit has a plan with no implementer, and no approval that holds: start an implementer. A unit with an approval that holds goes to Land.
3. An available unit has a draft plan with no reviser: start a reviser.
4. New units became available and no scout runs: start a scout.
5. No planner runs: take the first line of the queue file that is available and has no plan. Start a planner for it.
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
