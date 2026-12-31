---
name: development-workflow
description: Coordinate plan-first software development for project changes, fixes, substantial development audits or research, and continuations of those runs. Ordinary questions, status, and general work use the project bootstrap's direct routes.
---

# Development Workflow

The Main Agent owns the run, its state, and decisions about delegation, approval,
recovery, and Finalize. Delegate specialist work through native subagents using
the [adapter instructions](../../adapters/README.md). Give each specialist only
its role guidance, relevant artifacts and evidence, assigned methods, and
authorized scope. If the host cannot create subagents, report that limitation
in the Run Summary and preserve the role boundaries and artifact contracts as
far as the host allows.

Use the [Specification](../../SPEC.md) for stage behavior,
[`harness.yaml`](../../harness.yaml) for exact sequencing, re-entry triggers,
and retry policy, and the [artifact contracts](../../schemas/artifacts.md) for
handoffs and results. Read the [README](../../README.md), Specification, and
relevant adapter instructions before implementation. Follow the bootstrap's
language and [communication policy](../../AGENTS.md#main-agent-communication)
and load the applicable Main Agent methods below.

## Start or continue the run

1. **Prepare the run.** A new independent Development objective starts at
   Intake. For the same objective, keep the `run_id`, Ticket, Plan, approval, and
   run state. Record progress and results in that state. Clarification,
   approval, approach selection, and transition from research to implementation
   retain the existing run. Answer questions and status directly, then resume
   authorized work in the same run. Preserve the state and authorizations when
   the message only asks a question.
2. **Intake and clarification.** For knowledge-enabled work, follow the
   knowledge retrieval rule below before defining scope. Delegate
   [Intake](../../prompts/intake.md) to produce the Ticket. Wait for the completed
   Ticket and resolve required clarification before Planning. If clarification
   changes the Ticket, complete the permitted Intake update first. Investigation
   stays with the assigned role using `root-cause` on its defined trigger.
3. **Planning.** Delegate [Planner](../../prompts/planner.md) to produce the
   entire Plan, including all slices, dependencies, read/write scopes,
   acceptance criteria, tests, and checks. Require the scheduling assessment
   below. Collect the complete Plan before presenting any of it for approval.
4. **Approval.** Present the full Plan to the user and explicitly ask for
   approval. Project files may change only after explicit approval and within
   its scope, for the Main Agent and every specialist. An affirmation after a
   factual explanation acknowledges it. An affirmation after a concrete proposal
   selects the approach and advances authorized Intake and Planning. An
   affirmation in response to an actual approval request for the presented
   complete Plan authorizes that Plan. Proceed on that approval without
   requesting it again.

Before re-entering a stage, record the exact permitted `workflow.reentry`
trigger, supporting evidence, and changed requirement, assumption, or artifact.
Intake and Planning each run once by default. Intake may re-enter when user
clarification changes the Ticket or new facts demonstrate a Ticket mismatch.
Planning may re-enter for explicit human feedback or objective evidence that
the Plan or its assumptions are invalid or materially changed. Missing
implementation detail can justify a bounded Plan update only on a permitted
trigger, with the existing Ticket retained if it still matches. Pause edits
and renew approval for any material Plan change. A new run never bypasses
re-entry rules.

## Execute the approved Plan

- **Schedule ready work.** Only Test Engineer and Implementer/Builder from
  different slices may overlap, after approval, when dependencies are ready and
  non-conflicting scopes and independence are recorded. Assess read/write file
  use, shared helpers, fixtures/databases, resources, mutable state, and ordering.
  Include tests and checks that can observe unfinished changes from another slice
  in the default `in_place_uncommitted` shared worktree. Task IDs, separate
  outputs, and disjoint write paths alone cannot establish independence. Serialize
  affected invocations and record the reason when independence or conflicts are
  unknown. Proven independent work may overlap without mandatory worktrees.
- **Release the same slice's Builder.** When `test_subtask.action` is `create`
  or `extend`, delegate the [Test Engineer](../../prompts/test-engineer.md) and
  deliver its completed handoff to that slice's Builder before it starts, even
  when files are disjoint or the work is claimed to be independent of test output.
  The handoff identifies the slice, role, approved scope, changed test paths,
  acceptance-criteria coverage, and execution results or an explicit not-run
  statement. A completed handoff can include expected red tests for missing
  behavior. Failed, blocked, or incomplete test authoring cannot release the
  Builder. For `action: none`, schedule no Test Engineer and keep the ordinary
  dependency and conflict checks.
- **Implement.** Delegate each ready approved slice to the
  [Implementer](../../prompts/implementer.md) with its scope, acceptance criteria,
  applicable test handoff, and scoped methods. Collect each Task Result. Attribute
  every invocation and result to its approved slice, role, scope, and handoff.
  Overlapping work retains separate acceptance criteria and responsibilities.
- **Verify.** After all Test Engineer and Builder work finishes, use the
  [Verifier](../../prompts/verifier.md) or the mapped native check runner to
  collect a Verification Result. Verify the approved checks, scope, and
  applicable handoffs and concurrency records. Verifier, Reviewer, Knowledge
  Curator, and every other specialist run without overlap.
- **Recover.** Route ordinary implementation, test, acceptance, lint, build,
  and verification failures to the affected Builder slice for a bounded retry
  with failed-check evidence and `root-cause`. Escalate when its configured
  retry budget is exhausted. These failures never restart Intake or Planning.
  Use the exact re-entry rule and renew approval if evidence invalidates or
  materially changes the approved Plan or its assumptions.
- **Review.** After verification, delegate the independent
  [Reviewer](../../prompts/reviewer.md) with the actual diff, approved Plan,
  and verification evidence. Collect the Review Result and apply the existing
  recovery rules to supported findings before moving on.

## Retrieve and retain knowledge

Full workflow includes knowledge management. Knowledge management can also be
adopted independently. Knowledge-enabled partial adoption uses the same
applicable knowledge rules. Main Agent, Intake, and Planner load
[`knowledge-base`](../knowledge-base/SKILL.md) and read the configured or existing
startup entry before broader searches. Use its `## Navigation Hints` if it serves
as the matching index. Otherwise, follow the configured route to the matching
index and use its hints. Continue to the relevant topic and focused `source_refs`.
Hints use a `Task | Target` Markdown table with one existing local page or
category link per target. Use `No navigation hints yet.` only for a genuinely
empty index. If navigation is absent, stale, contradictory, or insufficient,
record the evidence and reason for a narrow expansion. Avoid whole-tree scans
and invented domain indexes. Read the configured action log only for history,
contradictions, recurring failures, audit, or lint context.

After review, always delegate the durable-learning assessment for full-workflow
runs and knowledge-enabled partial runs to the
[Knowledge Curator](../../prompts/knowledge-curator.md) without requiring a
separate per-run opt-in. The Curator uses `knowledge-base` for curation decisions,
contradictions, and scoped reorganization. Read relevant existing knowledge and
consider updating or merging before creating a page. Retain useful,
evidence-backed learning in the approved, configured knowledge system. Resolve
missing configuration before writing. `knowledge/main.md` is this repository's
example startup entry and the example tree is not a default run-specific
destination.

Apply the [record-boundary policy](../../SPEC.md#documentation-knowledge-and-run-artifacts)
by purpose. Preserve approved homes and ownership for authoritative project
documents, durable learning, and execution artifacts. Cite canonical documents
in knowledge. Curation grants no general project-documentation write authority
and cannot silently revise requirements. Ordinary project documents do not
inherit knowledge metadata from their topic or location.

Collect the [Knowledge Outcome](../../schemas/artifacts.md#knowledge-outcome)
with a reason. Use `updated` after eligible writes and applicable
[checks after the final write](../../SPEC.md#knowledge-retrieval-and-integrity),
including navigation and log updates. Use `no_change` only after an assessment
finds no eligible learning, for example information that is duplicate,
temporary, unsupported, code-obvious, or otherwise non-durable. Missing approved
paths or write rules, failed writes, and required unavailable or failed checks
produce `blocked` with the remaining work. An empty `knowledge_updates` cannot
establish assessment. A partial adoption excluding knowledge management
reports `outside_scope` and the reason.

## Finalize locally

Audit scope and assemble the [Run Summary](../../schemas/artifacts.md#run-summary)
with changed files, approved scope, test and verification results, review
findings, Knowledge Outcome and reason, actual updates, and unresolved issues.
Report blocked required work and what remains. A blocked Knowledge Outcome
prevents a completed run claim. Finalize locally. Git actions such as committing,
pushing, merging, and creating releases are disabled by default.

## Conditional skill invocation

When a role's [`root-cause`](../root-cause/SKILL.md) trigger applies, name the
exact verified skill name or path and load mechanism in its handoff. Include the
observed symptom, relevant prior findings, or failed check and attempt, with the
Verification Result when it supplies retry evidence. The receiving role loads
the method and handles triggers it discovers using the verified mechanism.

Registration makes a skill available. Handoffs select it. The receiving role
loads the method and records evidence-backed findings and remaining gaps in
its existing artifact or accompanying evidence. Record a cause only when the
evidence supports it. Follow the [adapter mapping](../../adapters/README.md#conditional-core-skill-mapping)
for verified loading and approved translation or omission.

## Canonical role-to-skill map

Roles own responsibilities and contracts. Skills provide reusable methods.
When starting the Development workflow, the Main Agent loads
[`context-engineering`](../context-engineering/SKILL.md),
[`clarification`](../clarification/SKILL.md), and `knowledge-base` where
applicable. Apply conditional methods when their triggers hold. Give adopted
specialists their approved methods and exact load references. The table uses
repository-root contract paths.

| Role | Required skills | Conditional skills | Contract/reference |
|---|---|---|---|
| Main Agent | `context-engineering`, `clarification`, `knowledge-base` | `doubt-driven-development` for non-trivial, high-stakes, unfamiliar, or hard-to-verify decisions; `human-readable-communication` for long or complex explanations, user-facing Plan presentations, and reports | `schemas/artifacts.md` |
| Intake | `specification`, `clarification`, `source-driven-development`, `knowledge-base` | `root-cause` for bugs or failures | `schemas/artifacts.md` |
| Planner | `task-decomposition`, `context-engineering`, `source-driven-development`, `knowledge-base` | `root-cause` for a bug when Intake evidence is incomplete, contradictory, or insufficient to justify the plan; `code-quality` when choosing new or changed dependencies, shared abstractions, or state boundaries; `security-and-hardening` when a concrete affected data, permission, or action boundary and operation require security invariants, acceptance criteria, or validation planning | `schemas/artifacts.md` |
| Test Engineer | `test-driven-development` | `code-quality` when adding or changing helpers, fixtures, or nontrivial setup or assertions; `security-and-hardening` when authoring relevant security tests for a concrete affected data, permission, or action boundary and operation whose required behavior lacks sufficient existing coverage | `schemas/artifacts.md` |
| Implementer / Builder | `code-quality`, `incremental-implementation` | `root-cause` before retrying a failed check; `security-and-hardening` when implementation affects an identified data, permission, or action boundary and operation | `schemas/artifacts.md` |
| Verifier | None | — | `schemas/artifacts.md` |
| Reviewer | `code-review`, `code-quality` | `security-and-hardening` when the actual diff affects a concrete data, permission, or action boundary and operation, including concrete risk discovered during review; `root-cause` for unclear failures or suspicious behavior | `schemas/artifacts.md` |
| Knowledge Curator | `knowledge-base`, `documentation-and-adrs` | — | `schemas/artifacts.md` |

`knowledge-base` is required for Main Agent, Intake, and Planner in the full
workflow and in partial scopes that include knowledge management. Selected
roles without knowledge management may omit it with an explicit outside-scope
reason as an adoption decision.

Select `security-and-hardening` using ordinary scope/planning information or
the actual diff identifying a concrete affected data, permission, or action
boundary and operation, including indirect private caches, derived data, and
exports. Task titles and security keywords alone neither trigger nor exclude the
method. Load only relevant skill/reference sections. Selection adds no mandatory
per-task screening, field, checklist, scan, report, specialist invocation, gate,
or universal skill loading. Main Agent coordinates normally and Verifier runs
existing approved checks. A full audit needs separately approved scope.

For [`doubt-driven-development`](../doubt-driven-development/SKILL.md), the Main
Agent can send the smallest relevant artifact and contract to a fresh-context
Reviewer with an adversarial review
request, reconcile evidence, and bound follow-up. The Main Agent owns this
orchestration, with no nested Reviewer dispatch or required external CLI,
model provider, or tool.

The [artifact contracts](../../schemas/artifacts.md) define shapes and required
fields. Adapters may consult the [`harness-artifacts`](../harness-artifacts/SKILL.md)
translation reference when needed. For adoption, follow the
[materialization and approval procedure](../../APPLY.md) and
[source registry and asset decisions](../origins.md). These govern single-source
selection, resolved revisions, supporting assets, and verified native loading.
Preserve the knowledge retrieval and final-write checks when selecting a
compatible upstream context-engineering method. Use the selected
documentation-and-adrs source and its
[required assets and validator mapping](../origins.md#documentation-and-adrs-local-source).

## Optional PR capability

Select [`pr`](../pr/SKILL.md) independently when requested. Full-workflow or Main
Agent selection does not install it. Its `open` and `ship` actions follow the
[canonical PR policy](../../SPEC.md#optional-pr-capability) and discovered adapter
tooling. Loading the skill grants no publication authority. Preserve local
Finalize and disabled Git-action defaults. A `ship` repair requires the existing
approved lifecycle, roles, scope, and cumulative retry history.

<!-- apply:frontend-ui begin -->
## Optional frontend UI extension

Select `frontend-ui` explicitly during adoption. Full workflow alone leaves it
off. Apply it only to the selected Builder and Reviewer roles, using the existing
Planner and Main Agent where adopted to scope and route their work. Motion needs
its own opt-in within the extension and a material motion change in the approved
slice or reviewed diff. See the [application rules](../../APPLY.md#frontend-ui-extension)
and [method map](../README.md#optional-frontend-ui-extension).

Use approved scope and actual browser-facing changes to choose the applicable
role guidance. An API change can qualify when evidence connects it to changed
user-visible web behavior. A backend-only refactor in a UI repository leaves the
extension out of that invocation. Send the Builder only the selected, relevant
UI guidance in its approved slice handoff. For review, route against the actual
diff and preserve independent assessment of the affected interface. Use a
verified native per-invocation mechanism for relevant guidance and skill loads.
The extension uses the existing roles, approval, test handoffs, retry rules,
verification, and Review Result.
<!-- apply:frontend-ui end -->
