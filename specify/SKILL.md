---
name: specify
description: Specify a change as a spec that parallel agents can implement unattended, dry-run against the real repo before any code changes. Use when the user asks to specify or spec out a change, or to cut work up for parallel agents. Skip changes small enough to just make.
---

# specify

Plan, explore, spec, dry-run, explain. You orchestrate: you brief subagents, check their **claims**, and report. The output is one spec for a **surgical** change, cut into **work items**, that a **fresh** reader has already tried to follow against the real repo.

- A **work item** is one agent's whole job: it owns its files exclusively, depends on as few other items as possible, and carries a default for every doubt so its agent proceeds instead of asking.
- A **fresh** subagent holds its brief and the repo, and nothing from earlier in the run. A subagent handed a conclusion returns it confirmed.
- A **claim** is anything a subagent reports. It becomes a fact when you have opened the file or run the command yourself.
- **Surgical** means every step serves the stated goal and changes only what that needs. The writer makes its own assumptions and decisions inside that bound, each one **reversible**: a later backwards-compatible change can revise it, and the spec says how.
- The writer works **at a distance**: everything it knows about the repo arrives in a message from you. What it needs to know, it asks, and fresh explorers answer.

**The working directory stays as it is.** The spec is the one file anyone writes, and it lives under `/tmp`. The explanation lives in the session.

Read [`BRIEFS.md`](BRIEFS.md) before step 1: every message you send a subagent comes from there, slots filled, wording kept.

## Parameters

Take these from the user's request; otherwise use the defaults and state them.

| Parameter | Default | Meaning |
| --- | --- | --- |
| `explorer_model` / `explorer_effort` | `haiku` / `xhigh` | Explorers and the verifier |
| `writer_model` | `sonnet` | The one long-running writer |
| `explainer_model` | `opus` | The one explainer |
| `max_rounds` | `5` | Dry-run rounds before you ask the user how to proceed |
| `spec_path` | `/tmp/specify-<repo name>-<topic>/spec.md` | The spec; create its directory first |

## Steps

### 1. Plan

Launch the writer on `writer_model` with the plan brief. From the goal alone it returns the **exploration plan**: one area per independent group of questions the spec depends on, the first of which tests the premise of the goal.

Keep the writer's agent ID. The findings and every revision go to this same agent by `SendMessage`, so the context that fixed a defect is the context that writes the next draft.

Done when the plan is back and you have told the user the cost: one explorer per area, more for each group of follow-up questions the writer asks, one verifier per round for up to `max_rounds` rounds, one explainer.

### 2. Explore

Launch exactly one fresh explorer per area in the plan, all in one message so they run in parallel, on `explorer_model` at `explorer_effort`. Fill each explorer brief from that area's row.

Then turn the claims the spec will rest on into facts: open the cited file for the premise finding, for every correction to an "already known" fact, and for each area's central finding. Where the tool is installed, one read-only run (`<tool> --help`, `--version`) settles what several readings only argue about. Correct with the true line numbers, and re-open the file to check your own correction: your off-by-one is as wrong as a subagent's.

If the premise is wrong (the thing to change is not what the user thinks, the target already exists), tell the user in one sentence and carry on with the corrected goal.

Done when every area has reported and each of those claims is confirmed or corrected.

### 3. Spec

Send the findings to the writer as the spec message, each marked confirmed (you checked it) or reported (an explorer's claim).

The writer replies with either the spec or **questions for the repo**. Answer questions the same way every time, here and in step 5: one fresh explorer per question group, all in one message; confirm the answers the writer's next decision hinges on; send them back marked confirmed or reported.

Done when `spec_path` exists and the writer has replied with its restatement and work-item table and no open question.

### 4. Dry-run

Launch one fresh verifier (`explorer_model`, `explorer_effort`) with the verifier brief. The brief with the path filled in is its whole input.

Done when the verifier has reported on every work item.

### 5. Converge

1. Compare the verifier's restatement and work-item table with the writer's, decision point by decision point: goal, decisions, each item's owned files, its dependencies, its done check, what waits on a person. A mismatch means the spec says something other than what the writer meant, even when every step passed.
2. Confirm the surprising and the high-impact defects yourself, as in step 2.
3. Send the confirmed defects to the writer as one fix-list message. When the writer disputes one, check its reasoning against the repo; the writer is sometimes right.
4. Return to step 4 with the revised spec.

**Shared understanding** holds when all five are true:

- the verifier's restatement and table match the writer's on every decision point;
- every step and check is marked EXECUTABLE or UNVERIFIABLE-HERE;
- every file to be written has exactly one owning work item;
- every point where the verifier would ask a person is already in the spec's before-launch or deferred list;
- the verifier's list of steps that are not surgical is empty, and so is its list of reversals that do not work.

On shared understanding, go to step 6, however many rounds remain.

**At `max_rounds` without it**, the user decides:

1. Explain the delay in the session, in ASD-STE100: the rounds run, which of the five conditions fail, each defect still open, and why it stays open (the writer disputes it, each fix causes a new defect, or the repo cannot answer the question).
2. Call `AskUserQuestion` and follow the answer:
   - **Run more rounds**: another `max_rounds`, then ask again.
   - **Explain the spec as it is**: go to step 6; the open defects go in the report.
   - **Stop here**: go to step 7.

### 6. Explain

Launch one fresh explainer on `explainer_model` with the explainer brief. The brief with the path filled in is its whole input.

Done when the explainer has replied. Its verdicts and risks go to the user; reopening the spec is the user's call.

### 7. Report

Show the user, in this order:

1. The corrected premise, if there was one.
2. Whether shared understanding holds, the rounds used, and the spec path, noting that `/tmp` is cleared on reboot.
3. The explainer's reply, verbatim, so that the STE survives.
4. Any explainer verdict or risk you checked and found wrong, with the evidence.
5. Defects still open in the spec, and why.
6. What was confirmed by a real run versus by reading.
