# Skills

Personal agent skills for Claude Code.

## Reference

These split on one axis: who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/to-opencode`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits.

**Model-invoked**

- **[specify](./specify/SKILL.md)**: Plan, explore, spec, dry-run, explain. Plans any change without touching the working directory: one long-running Sonnet writer decides what needs exploring, parallel read-only Haiku explorers (one per planned area) gather evidence, the writer cuts a single spec under `/tmp` into work items that parallel agents can implement unattended, and a fresh Haiku verifier per round dry-runs it against the real repo until writer and verifier share one understanding. At the round cap it explains the delay and asks how to proceed. A fresh Opus explainer then restates the spec in the session in ASD-STE100, judging the writer's listed assumptions and finding the risks on its own.
- **[to-opencode](./to-opencode/SKILL.md)**: Ultra-lean architect/orchestrator for large coding tasks. Explores the codebase via subagents, designs the solution, then generates a single queued batch bash script of stateless `claude -p` and `opencode run` calls, launched in the background, instead of writing specs/tests/implementation code inline.
- **[orchestrate](./orchestrate/SKILL.md)**: Two-tier work queue. A parent session keeps a ledger and hands batches of work items to child sessions; each child runs fresh subagents through draft, revise, implement, review and land per unit, with claims, handoffs and patch-id approvals. Shared vocabulary in `CONTRACT.md`, subagent messages in `BRIEFS.md`.
