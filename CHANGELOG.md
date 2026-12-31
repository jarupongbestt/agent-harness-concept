# Changelog

## [Unreleased]

## [0.7.4] - 2026-12-31

- Route repository-link apply requests from Quick start to the application guide.
- Require an approved knowledge startup route and placement, then verify that
  agents can follow that route after adoption, including read-only reuse.
- Replace the bundled domain scaffold with a flat `knowledge/main.md` example.
  Keep worked examples separate and support target projects with justified domains.

## [0.7.3] - 2026-12-27

- Have the Planner check whether a direct approach using existing capabilities
  meets the requirements and safeguards. Ask for a concrete reason when adding
  significant complexity.
- Have the Main Agent answer the user's question first in plain language and
  add detail when requested or needed to understand the answer or make a decision.

## [0.7.2] - 2026-12-16

- Clarify that agents keep their assigned roles and permissions when they
  share startup instructions. Only the designated Main Agent owns the run.
- Explain how to resume the same run after an interruption or context
  compaction. Use available approval and handoff evidence to continue at
  the next authorized step.
- Require adapters to map and verify startup instructions by role. For
  full adoption, check the coordinator's lifecycle reminder, workflow
  loading, and ability to resume the same run.

## [0.7.0] - 2026-12-03

- Move Development orchestration into the required `development-workflow`
  Skill. A short bootstrap routes plain-language Development requests and
  continuations to the Skill before work begins. Questions, status, and
  general work keep their direct routes.
- Preserve the Plan approval gate, run continuity, phase ordering, and
  specialist Skill assignments. Explicit standalone `open` and `ship`
  requests still load the `pr` Skill directly. Code repair during `ship`
  follows Development and the existing approval rules.
- Document how adapters map the workflow to a verified native load mechanism
  for full adoption and scope the coordinator for selected-role setups.
  Shorten the README and add a quick start.

## [0.6.0] - 2026-11-26

- Add `frontend-ui` as an opt-in extension for existing Builder and Reviewer
  roles. Use Impeccable for scoped visual design or critique and Vercel Web
  Interface Guidelines for browser-facing changes. Projects can separately
  select Emil Kowalski's motion guidance for work that changes animation.
- Project UI instructions only into matching invocations. Keep the disabled
  projection identical to the same-revision core and exclude UI guidance from
  backend-only work in opted-in projects. Record source revisions, required
  assets, and evidence for the selected host's loading mechanism.
- Make existing `root-cause` handoffs explicit by naming the skill and passing
  the triggering evidence. Load or reuse `human-readable-communication` before
  drafting user-facing Plans, reports, and long or complex explanations.

## [0.5.0] - 2026-11-26

- Define a bounded, repository-aware `ship` loop for the Main Agent to observe
  host CI. Choose observation cadence and limits from repository timing, retain
  cumulative wait and retry history, and distinguish pending, blocked, and
  explicitly stopped operations. Foreground observation and manual resume are
  the portable baseline.
- Resume the same operation from its checkpoint with current PR and revision
  evidence, authority, counters, and publication state. Guard against duplicate
  repair or publication and stale-revision actions. Route supported failures
  through the approved repair lifecycle, then refresh checks and independent
  full-diff review for the resulting revision.
- Specify target-native discovery and acceptance for `open`, `ship`, and selected
  repair, rerun, and wake-up capabilities. Verify bounded status observation in
  a live session or authorized delivery to an existing post-exit receiver backed
  by the same durable checkpoint. Require single continuation across competing
  triggers. Preserve the full workflow and knowledge obligations in full adoption
  and record dependencies and omissions in partial adoption.
- Adopt one local `security-and-hardening` adaptation, retiring the former direct
  upstream candidate. Trigger it by role when scope or diff evidence identifies a
  concrete affected boundary and operation, including private caches, derived
  data, and exports. Retain the required boundary reference, pinned Cloudflare
  provenance, and upstream MIT notice.

## [0.4.0] - 2026-11-25

- Add optional, independently selected `pr` actions: `open` audits and publishes
  selected changes, creates or reuses the exact open PR, and returns its URL;
  `ship` adds independent full-diff review, current revision CI evidence, and
  bounded repair through the existing approved lifecycle, scope, and retry history.
- Distinguish raw check conclusions, repository gate acceptance, and actual
  execution coverage. Require evidence-backed review findings, disclose coverage
  limits, and reassess affected evidence when head or base revisions change.
- Add evidence-backed candidate native mappings for Codex, Claude Code, Pi, and
  Hermes, with target discovery and native verification still required. Preserve
  OpenCode support, local Finalize, disabled Git-action defaults, and
  user-controlled merge; the portable sources install no runtime commands.
- Replace the local `karpathy-guidelines` name with shared `code-quality` guidance
  for suitable reuse, traceable state and flow, useful abstractions, domain names,
  rationale comments, and readable tests, retaining the four original principles
  and required safeguards. Align role mappings and retain provenance and licenses.
- Expand scoped code review to assess cohesion, consequential duplication, and
  code made unused by the change, proportionate to risk and available evidence,
  without mandatory file-size rules, patterns, or broad cleanup. Separate required
  fixes from preferences; zero findings is valid.

## [0.3.2] - 2026-10-20

- Require completed Test Engineering and an attributed handoff before the same
  slice's Builder starts for `test_subtask.action: create` or `extend`, including
  when test and production paths are disjoint or independence from test output
  is claimed. `action: none` adds no Test Engineer stage.
- Define the handoff's slice, role, approved scope, changed test paths,
  acceptance-criteria coverage, and execution results or explicit not-run
  statement. Completed authoring may include expected red tests for missing
  behavior; passing tests are not required, while failed, blocked, or incomplete
  authoring does not release the Builder.
- Require approval, readiness, and recorded independence before overlapping
  different slices, covering scopes, read/write files, shared helpers,
  fixtures/databases, resources, mutable state, ordering, and tests observing
  unfinished changes in the shared `in_place_uncommitted` worktree. Separate
  task IDs, outputs, or disjoint writes do not prove independence; serialize
  uncertain or conflicting invocations with a recorded reason.
- Align Plan, conflict-check, role, and Task Result contracts with these rules.
  This portable workflow clarification requires neither mandatory worktrees nor
  an executable scheduler and preserves approval, later-stage serialization,
  bounded retries, stage re-entry rules, and disabled Git-action defaults.

## [0.3.1] - 2026-10-15

- Distinguish authoritative project documentation, evidence-backed reusable
  knowledge, and execution-specific run artifacts by purpose and authority.
- Keep one authoritative home per substantive record; cite canonical documents
  and decisions instead of copying them into knowledge. Preserve distinct supported
  learning, related topic overlap, and unresolved contradictions.
- Bound Curator permissions: curation cannot silently establish or revise
  requirements or grant general project-documentation write access. Ordinary
  project documents do not inherit knowledge metadata from their topic or location.
- Limit application mapping to the selected scope and reuse approved existing
  homes only when purpose and ownership fit, without guessed destinations or
  mandatory layouts.
- Align bootstrap, role instructions, artifact guidance, and documentation methods
  while preserving lifecycle, knowledge integrity, and ADR safeguards.

## [0.3.0] - 2026-10-15

- Route messages by intent before Intake: answer ordinary conversation directly,
  preserve active execution during follow-up questions, and interpret affirmatives
  in context while retaining complete Plan approval before project edits.
- Preserve the same run and its artifacts for continuing objectives, with recorded
  evidence and permitted triggers before stage re-entry; renew approval for
  material Plan changes.
- Add a language-aware, meaning-preserving Main Agent communication policy and
  `human-readable-communication` skill, with recorded upstream provenance and
  the retained MIT license.
- Include knowledge management in the full workflow automatically, with configured
  navigation and skill loading for Main Agent, Intake, and Planner, plus a
  post-review Curator assessment and retention of eligible durable learning.
- Require a reasoned Knowledge Outcome for finalization: completed updates,
  assessed no-change, blocked retention with remaining work, or an explicit
  outside-scope result for partial adoption without knowledge. Preserve independent
  knowledge-only adoption and approved target-native paths and protection rules.
- Define ordered knowledge retrieval through startup navigation, domain Navigation
  Hints, relevant topics, and focused `source_refs`; require recorded reasons for
  bounded expansion when navigation is absent, stale, contradictory, or insufficient.
- Strengthen topic metadata, typed references, dates, status transitions, category
  protection, action logs, and checks after the final knowledge write. Add an ADR
  template with preserved history and `Proposed`, `Accepted`, `Superseded`, and
  `Deprecated` states; acceptance requires retained human decision evidence.
- Provide an optional read-only knowledge validator with explicit classification
  layout and maintainer regression tests. It uses Python 3.10+ standard library
  only and a documented bounded YAML subset, with no third-party packages or
  installation step. Its mechanical checks do not prove claims or authenticate
  human decisions.
- Use the single local `documentation-and-adrs` definition as a `local_adaptation`
  with historical knowledge-base attribution; retain the four direct upstream
  candidates and their compatibility-based source selection.
- Clarify downstream materialization of required ADR and knowledge assets, native
  destinations, rewritten links, and compatible final-write checks. Only selecting
  the optional checker requires its runtime and target-specific layout; adoption
  does not copy the whole example tree or automatically create, run, or copy the
  checker's maintainer tests.

## [0.2.0] - 2026-09-27

- Make the lifecycle plan-first: Intake completes, Planner produces the full
  Plan, and the user approves it before implementation. Ordinary implementation,
  test, lint, build, or verification failures retry the affected Builder slice
  within a bounded budget and do not loop back to Intake or Planner.
- Restrict overlapping specialist work to dependency-ready, non-conflicting
  Test Engineer and Builder invocations. Verifier, Reviewer, Knowledge Curator,
  and other specialists run after active test/build work and without specialist
  overlap.
- Make knowledge curation and durable knowledge writes opt-in. The example
  knowledge tree is not a default target-project path.
- Clarify partial adoption and native mapping: adopters can select capabilities
  or roles, discover host-native destinations, and materialize only the selected
  scope rather than copying the example repository layout.
- Rename Test Designer to Test Engineer and publish a canonical role-to-skill
  map, including the required Karpathy Guidelines skill and orchestration-only,
  conditional doubt-driven development skill.
- Define per-application skill source selection and provenance: compatibility
  review, resolved upstream commit SHA and access date, recursive supporting
  asset inspection, one definition per method, recorded local fallbacks, and
  approved translation or explicit omission when native skill support is absent.
