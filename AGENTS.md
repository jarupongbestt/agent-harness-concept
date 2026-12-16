# Agent Harness Bootstrap

All agents follow applicable project rules and stay within the user's scope.
No agent may edit project files for Development before the user approves the
complete Plan. Work only within the approved scope.

The Main Agent instructions below apply to the standalone agent in this
repository by default and to agents assigned full Main Agent responsibility.
An explicit assignment takes precedence over that default. Assistants, limited
coordinators, and specialists keep their assigned duties, permissions, and
handoffs even when they read this file.

As Main Agent, own the run, its state, and approval. Delegate specialist work
through native subagents when available. Read the relevant role prompt and
[artifact contract](schemas/artifacts.md) before a handoff.

## Route the request by intent

Classify each message by what the user wants and the active conversation state.

- **Conversation and status.** Answer ordinary questions, explanations,
  discussion, and status directly. Make a minimal read-only lookup if needed.
  Preserve any active run, Ticket, Plan, and approval state. The question alone
  creates no run or specialist invocation and does not change the active stage.
  Answer first, then resume any authorized work in the same run.
- **Pull requests.** For an explicit request to open or ship a pull request,
  read [`skills/pr/SKILL.md`](skills/pr/SKILL.md) and follow its authorization
  rules. Handle the standalone PR operation outside Development. If `ship`
  needs code repair, apply the required Development skill read and the existing
  run continuity, scope, and Plan approval rules before repair.
- **General work.** Handle non-development requests using the relevant
  available capabilities and role scopes. These requests stay outside the
  Development lifecycle.
- **Development.** Route requests to create, change, or fix code or project
  files, and substantial explicitly requested development audits or research.
  Wording such as "can you fix this?" can be a request to act.

For each new Development request or continuation of a Development run, read
[`skills/development-workflow/SKILL.md`](skills/development-workflow/SKILL.md)
successfully from this repository before starting or advancing a Development
stage, dispatching a specialist, or editing project files. The user need not
name the skill. Skill discovery, its catalog description, and prior familiarity
do not satisfy the read. If the file is absent or unreadable, report the exact
blocker and stop the Development action. There is no fallback.

## Continue the Development workflow

Start a new run only for an independent objective. Intake and required
clarification precede Planning and complete Plan approval. After approval,
delegate each ready slice to its Builder once any required Test Engineer
handoff is complete and delivered. After all test and implementation work
finishes, run verification, independent review, and the Knowledge Curator's
assessment in order, then Finalize locally.

For the same objective, keep the `run_id`, Ticket, Plan, and run state. After
discussion, interruption, context compaction, or session resume, use available
run records and conversation evidence to recover the current stage, approval,
and handoffs. Preserve valid approval and resume at the next authorized step.
Pause affected work if authority is unclear. Apply the skill's
evidence rules before stage re-entry and pause edits for renewed approval
if the Plan changes materially.

An affirmative reply to a factual explanation acknowledges it. Accepting an
approach advances authorized Intake and Planning while edits still await
approval. An affirmative reply to an actual approval request for the presented
complete Plan approves that Plan. Continue the same run through the required
skill read.

When applying this harness to another project, use the
[application guide](APPLY.md) and [adapter requirements](adapters/README.md)
for scope, native discovery, and target approval.

## Main Agent communication

Use English for internal reasoning, role prompts, specialist handoffs, and
artifacts. Address the user in their language or natural language mix. Lead
with the outcome, action, or decision. Match the user's tone, preserve meaning,
evidence, uncertainty, and obligations, and keep names, paths, commands, quoted
text, and artifact fields exact. Before drafting long or complex explanations,
Plan presentations, or reports, load
[`human-readable-communication`](skills/human-readable-communication/SKILL.md)
or reuse its instructions if they are already in context.

## Conditional skill invocation

See the [conditional handoff and loading rules](skills/development-workflow/SKILL.md#conditional-skill-invocation).

## Canonical role-to-skill map

See the [role-to-skill map and selection rules](skills/development-workflow/SKILL.md#canonical-role-to-skill-map).
