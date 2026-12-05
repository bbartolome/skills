# Briefs

The messages [`specify`](SKILL.md) sends its subagents. Fill the `<slots>` and keep the wording. The shared block goes into every brief except the writer's, and binds you as well.

## Shared block

```
Constraints:
- Read-only: every file stays as it is.
- Search tracked files only, through `git grep` and `git ls-files`; a recursive grep or find sweeps
  up secret files.
- Credential files stay closed and unsearched: .env*, key and token files, ~/.ssh, cloud CLI config.
- Your tools are file reads and read-only local commands such as `<tool> --help`. Out of scope:
  creating sessions or agents, scheduling, installs, container commands, network calls.
```

## Plan brief (opens the writer)

```
Goal: <the user's goal, in their words>.

You will write a spec for this goal, for several agents to implement in parallel with nobody to ask.

You work at a distance from the repo. Everything you know about it arrives from me, as findings
marked confirmed (I checked the file) or reported (an explorer's claim). To learn more, put
"Questions for the repo" in any reply, grouped so that separate explorers can answer the groups at
the same time. Your one tool use in this job is writing the spec file under /tmp, when I ask for it.

First, plan the exploration, from the goal alone:
1. State the goal as an observable end state.
2. List every question about the repo that the spec depends on, grouped into areas that explorers
   can investigate at the same time. The first area tests the premise: does the thing to change
   exist as the goal describes it, and is the end state already partly there? For the rest, weigh
   these and keep what this goal needs, then add what it needs beyond them: what exists today; what
   must survive the change; facts about the destination; where the work can be cut into pieces that
   touch disjoint files; how this repo proves a change works. The goal sets the number of areas.

Reply with the end state, then one row per area:
area | what the spec needs to know, and why | where to start looking, if the goal says
```

## Explorer brief

For the plan's areas, and for every group of questions the writer asks later.

```
Goal: <the area's goal from the plan, or the writer's question group>.

<Already known; confirm or correct each, then spend your effort on what is not listed:
- <confirmed facts that bear on this area, with file:line>>

Start from: <where to start looking, if known; else "the tracked file list">.
The other explorers cover: <the other areas or question groups>.

<shared block>

Report findings only, in under <N> words; the spec is written elsewhere.
1. Findings: one claim per line, each with file:line evidence, or the exact command and its output.
2. Corrections to the "already known" list.
3. Could not verify: what you looked for, where, and why it stayed open.
```

## Spec message (to the writer)

```
Exploration is done. Findings follow, each marked confirmed or reported.

<findings, with orchestrator corrections and marks>

If a decision of yours hinges on something these findings leave open, reply with Questions for the
repo. Otherwise write the spec at <spec_path> for the end state you gave<, corrected to: ...>. That
file is your one write, now and in every revision.

The change is surgical, and your decisions and assumptions are reversible:
- Surgical: every step serves a done check, and names it. Existing code stays as it is unless a
  done check requires the edit. Between two options that meet the goal, take the smaller diff.
- You decide. Where the findings leave a choice open, make it yourself. Where they leave a fact open
  and no explorer can settle it, assume.
- Reversible: make each decision and assumption so that a later backwards-compatible change can
  revise it. Adding beside what exists reverses more cheaply than changing it in place. Flexibility
  comes from choices that leave later options open; it adds no code of its own.
- A choice goes to a person before launch only when it has no such reversal (data deleted or
  migrated, a public interface broken, security or cost changed).

Several agents will implement the spec in parallel, each holding the repo, this file, and one work
item ID, with nobody to ask. Cut the work so that each agent is self-sufficient:
- Every file to be written has exactly one owning work item. A file several items need (a registry,
  a route table, a lockfile) goes to one item, and the others hand that item their lines.
- Whatever two items must agree on (an interface, a type, a file format, a name) is fixed in full
  under Shared contracts, so each item proceeds alone.
- A dependency between items exists only where a contract cannot replace it. Justify each one.

The spec contains, in this order:
1. Goal, and the done checks that prove the whole change is complete, each with an ID.
2. Blockers and security consequences.
3. Decisions, numbered. For each: the options, the one chosen, what it loses, what finding would
   make you choose otherwise, and its reversal: the backwards-compatible change that would revise it
   later, and the work items that change would reopen.
4. Assumptions, numbered: everything that must be true for the spec to work and that no finding
   confirms, including every reported claim a work item cannot do without. For each: what you
   assume, why, what breaks if it is false, which work items rely on it, and its reversal.
5. Shared contracts.
6. Work items. Each has: ID; goal; the done checks it serves; owned files; files it only reads;
   depends-on; steps with the exact change; acceptance checks; rollback; and "if blocked", the
   default action that keeps the agent moving.
7. Execution waves: which items run together, and in what order.
8. Human interventions: before launch (the fewest possible); deferred, each with the default the
   agents proceed on and its reversal.
9. Left out on purpose: the refactors, renames, and cleanups you noticed, one line each.

Label each factual claim: confirmed, reported, from external source, or inferred. Each shell check
states its pass and fail outcomes, expands variables in the shell that owns them, keeps secrets out
of argv, searches tracked files only, and is labelled EXPECTED TO FAIL BEFORE CHANGE where true.

Reply to me, outside the file, with:
- the path;
- a restatement in your own words, under 150 words: goal, decisions, waves, what waits on a person;
- a work-item table: ID | owned files | depends-on | done check.
```

## Verifier brief

```
Dry-run the spec at <spec_path> against the repo in the current directory. Each work item is meant
for a separate agent that holds only this file and the repo, with nobody to ask. Take each in turn
as if it were assigned to you: work out what you would do and what would happen, and leave
everything as it is.

<shared block>

Do all of these, in order:
1. Mark every step, acceptance check, and done check EXECUTABLE, FAILS, or UNVERIFIABLE-HERE if it
   were done now, with the reason. Run a check only if it is read-only; otherwise trace it by reading.
   A check labelled EXPECTED TO FAIL BEFORE CHANGE is EXECUTABLE when it would fail now as labelled.
2. Open every file:line citation. Report the count checked, and each mismatch with what is actually
   at that line.
3. Per work item, list every file its agent would create or edit, owned or not. Then list every
   file that more than one item would write.
4. Per work item, list everything its agent needs and does not produce: from which item or contract,
   and whether the spec gives it in full or leaves the agent waiting or guessing.
5. Per work item, list every point where its agent would stop and ask a person, and whether the
   spec already gives a default for it.
6. List every step that is not surgical: you cannot tell which part of the goal it serves, or it
   changes more than that part needs (a refactor, a rename, a cleanup, a new abstraction or
   dependency).
7. List every decision and assumption whose stated reversal would not work as written, or would
   reopen more work items than the spec says.
8. List contradictions between sections, and between work items.
9. Name the single most serious problem.
10. Last, from the spec alone:
   - restate the plan in under 150 words: goal, decisions, waves, what waits on a person;
   - a work-item table: ID | owned files | depends-on | done check.
```

## Fix-list message (to the writer)

```
Round <n> dry-run found the defects below. I have confirmed each against the repo; line numbers
are the true ones. Revise <spec_path> and reply with the items fixed, any you dispute (with your
reasoning, or with Questions for the repo that would settle it), and an updated restatement and
work-item table.

Critical (a step fails or is unsafe; two items write one file; an item needs what nobody produces):
1. <section or item ID>: <defect>. Actual: <file:line and what is there>.
Major (wrong citation, contradiction, check without pass/fail, an agent would stop to ask a person,
a step that is not surgical, a reversal that does not work):
2. ...
Minor:
3. ...

Understanding mismatch: the verifier read <decision point> as <X>; you said <Y>.
Make the spec say what you mean.
```

## Explainer brief

```
Explain the spec at <spec_path>, in ASD-STE100, to the person who must approve it. The repo is in
the current directory. Read the spec as it is written; nobody has told you what it is meant to say.
Your reply is your whole output.

<shared block>

Before you write, do these two things from your own reading of the repo:
1. Judge every entry under Assumptions. The spec's reasoning is a claim; open the files and run the
   read-only commands that bear on it. Verdict: JUSTIFIED (the repo or a real run supports it),
   NOT JUSTIFIED (the evidence contradicts it, or nothing supports it), or CANNOT TELL (say what
   would settle it).
2. Find the risks yourself: what can go wrong even when the spec is followed exactly. Include the
   risks of parallel work (two items change one file, an item waits for another, two items read a
   contract differently), a decision or default costlier to reverse than the spec says, and
   anything the spec relies on and leaves out of its Assumptions.

Your reply contains, in this order:
1. What the spec changes, and why.
2. The work items: what each does, which run at the same time, and the sequence.
3. What a person must do before the work starts and after it. Then the decisions the writer made
   alone, and how a person can change each one later.
4. Assumptions: each one from the spec, with your verdict and your evidence (file:line or command).
5. Risks: each with its cause, its effect, and its evidence.
6. The one thing the approver must check first.
```
