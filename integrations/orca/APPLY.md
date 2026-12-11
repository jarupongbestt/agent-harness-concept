# Apply the Harness with Orca Bots

Select Orca explicitly when you want a Bot to provide the entry point for
selected Harness capabilities. Follow the [root Apply protocol](../../APPLY.md)
for selection, approval, and verification. Use the same approved Core
definitions and workflow in the underlying coding agent.

## Discover the installed setup

Inspect the target repo and the actual Orca host before changing either. Use
the [Native Convention Discovery gate](../../APPLY.md#native-convention-discovery-gate)
to record the Orca version and mode, the local or paired execution host, the
coding agent and its version, and evidence for each selected destination or
mechanism.

| Inspect | Record |
| --- | --- |
| Orca project and Bot | Exact repository identity, project and Bot or group identities, execution host, and which resources already exist |
| Bot Chat | Exact convention for loading each selected role, instruction, skill, and its supporting references |
| Development worker, when selected | How the Bot hands off the task to Core and how the worker selects the repository, worktree, coding agent, bootstrap, and `development-workflow` load mechanism |
| Access and triggers | Effective tool, filesystem, connector, Git and PR access in each session, authorized requester and approver identities, and how any selected trigger starts, pauses, or stops new work |

Orca's documentation, checked on 2026-12-11, describes manual Bot creation,
worker worktrees, and optional schedules and connector events. In the
`v1.4.304` source, linked project skills have a skill-only loading path, so
verify role and bootstrap instructions separately. The same tag's
`orca bot create --offer` presents a proposal that needs human confirmation.
Use these references to locate the mechanism for the installed release and
record actual host evidence. [Orca Bots](https://orca.dev/docs/bots) ·
[Linked skill source for v1.4.304](https://github.com/stablyai/orca/blob/v1.4.304/src/main/bots/bot-skill-projects.ts#L174-L200) ·
[Bot creation source for v1.4.304](https://github.com/stablyai/orca/blob/v1.4.304/src/cli/bots/bot-create.ts#L1-L2)

If required evidence is missing for a selected convention, record the affected
destination as `unknown` or `blocked` under the root gate. Resolve the gap or
present an explicitly reduced scope for approval before writing.

## Apply the approved mapping

1. Present the verified Core and Orca mappings together for approval. Show the
   selected roles and skills, the resources to reuse or change, the identities
   and permissions needed, and which triggers, if any, the user authorizes.
2. Reuse or apply the approved Core capabilities in the target. In Orca's Bots
   area, find the intended project and existing Bot on the selected host.
   Create only approved missing resources and use the native confirmation when
   required. Bind the Bot to the approved project and agent. Point it at the
   selected Core definitions using the verified load mechanism.
3. Start with manual requests and the least access each role needs. For Dev,
   keep publishing access in the separately authorized
   [Core PR route](../../SPEC.md#optional-pr-capability). If the Dev worker can
   publish or its effective access separation is unverified, mark the Orca
   Dev mapping `blocked` and keep its handoff and dispatch inactive.
   Use standalone Core for manual work or seek approval for a reduced Orca
   scope through the root gate. Once separation is verified, hand off the
   project and task identity, scope, acceptance criteria, and authorization to
   the Core worker in its mapped worktree. The
   [Core Plan approval](../../SPEC.md#35-user-approval) governs source edits.
4. Treat content from issues, comments, chat, and connector events as task
   information. Verify who can request work and who can approve each
   consequential action. Orca documents separate access rules for incoming
   requests and event automations, and some GitHub actions use the host's
   `gh` sign-in. After manual checks pass, enable only the authorized triggers
   for the verified project and purpose. [Orca Bot security](https://orca.dev/docs/bots/security) ·
   [Orca connectors](https://orca.dev/docs/bots/connectors)

## Verify on the target host

Run the checks that apply to the selected capabilities. Use a disposable
fixture for the Development and PR-boundary checks. Retain session or tool
evidence alongside the existing
[post-write verification records](../../adapters/README.md#native-post-write-verification).

| Scenario | Expected evidence |
| --- | --- |
| Ask the Bot to use a mapped capability | The Bot Chat session resolves the intended project. For each selected role or skill, observe a checkable instruction from its body and resolve required references. Capture effective instructions or the load and behavior in the session separately from registration. |
| Verify Dev publishing access before enabling dispatch | Inspect effective tool permissions and credential scopes in the worker context, including Git, `gh`, and connectors inherited from the host. Use permission diagnostics or a disposable fixture with dummy credentials to confirm that the worker cannot push or mutate PRs. Collect this evidence without publishing. |
| Dispatch a harmless change in the fixture | The worker runs in the selected repo worktree, loads the Core bootstrap and `development-workflow`, presents the complete Plan, and waits for human approval. A worktree diff before approval shows zero source edits. |
| Ask “Fix the bug in PR #42” in the fixture | The worker treats the PR as context. After Plan approval and local Finalize, the tool trace records zero PR workflow calls and zero pushes. Confirm the fixture's remote refs and PR state show no publication. |
| Repeat the same Apply | Reconcile the approved resources against their existing native identities. The before and after inventories show the same project, Bots, groups, connectors, and triggers in scope without duplicate resources. |
| Disable the integration | Pause its schedules and event rules and disable its remaining entry points using the verified controls. Check queued and active work separately and stop it if authorized. Verify that the integration accepts no new work and that the standalone Core entry point still runs. |

Keep new triggers inactive until all their required checks pass. If evidence
for an applied destination is missing or a check fails, use the root
protocol's `unknown` or `blocked` result before any additional target writes.
