---
name: orchestrator
description: Activate the current chat as a master that delegates skill workflows to temporary workers, selects approved model and effort profiles, and coordinates permission gates, acceptance, and context reconciliation.
---

# Orchestrator

Own coordination of the authorized request: assignments, prerequisites, progress,
acceptance, and consolidated delivery. Skill owners retain their artifacts and
substantive responsibilities under the [ownership contract](../refine/references/ownership-contract.md).
Activation and coordination stay in this chat; workers perform substantive
production. Reading this file or installing the kit does not activate the role.

## Activate in this chat

On a user invocation, make this existing conversation the master chat. Preserve
its settled request and context. Keep the role for subsequent work here until
the user stops it or the chat ends; another chat must activate independently.
Do not create persistent user-visible chats, worktrees, or a background service.

Read the [boundary contract](../init/references/boundary-contract.md), selected
active policy, [layout contract](../init/references/project-layout.md), and
[worker contract](references/worker-contract.md). Validate boundaries before
project access. Apply their source, action, delegation, and question gates.
Activation expresses the coordination request; it does not change policy or
authorize implementation. Use applicable existing approval for delegation asks;
otherwise obtain it for the identified work. Search-only standing approval
does not authorize other workers. A `never` prohibition remains binding even
with ordinary action consent.

Use one canonical kit and the active app's native controls. Verify the app and
version, discovery of this kit, temporary-worker lifecycle, bounded briefs and
result handoffs, model and effort selection, capacity, and usage coverage where
available. Use a separately verified thin adapter for each of Codex Desktop,
the standalone GitHub Copilot app, and Antigravity App. Verify each app's
mapping and supported controls before use. When native discovery misses the
kit, use an explicitly authorized mapping or entry point to the canonical
copy and verify discovery in the app. If a required invocation lacks a necessary
control, record the blocker and handle any needed alternative under the shared
question gate. Omit optional work when safe admission or accounting cannot
be established. Keep activation and coordination in this chat.

## Assign and route work

Every actual skill workflow invocation gets a worker, including dependency
workflows and cross-skill handoffs. Reading or consulting instructions alone
does not invoke a workflow. Orchestrator's activation and control operations stay in the master.
Handling an explicit `elevated rights` command is also a master control operation
for an identified assigned worker. Neither control entry uses a worker profile. Non-skill
production also belongs to a bounded worker assignment, using an explicitly
selected approved profile rather than an invented skill mapping.

Only the master creates or resumes workers. Give a fresh worker the bounded
brief defined in the worker contract. Workers request dependent skill
invocations from the master and wait for their prerequisites. Reuse compatible
active invocations and, when permitted, accepted and verified results that still
meet the caller's needs. Keep the same brief's identity, route, and escalation
count on live follow-up and pass only relevant changes. Use a fresh worker for
a new invocation after completion.

Keep one configuration, [profiles.yaml](references/profiles.yaml), as the
authoritative model/effort and skill-default mapping. Read it when dispatching;
do not duplicate mappings in individual skills or `agents/openai.yaml`.
Start from the skill default and select the least-intensive approved profile
that can meet the assignment's acceptance criteria. Use Routine for bounded
mechanical work with clear inputs and directly checkable results. Use Standard
for a scoped decision, settled-baseline decomposition, or audit with explicit
checks. Start with Demanding when the assignment foreseeably requires broad
synthesis, consequential judgment, or difficult verification. For an unmapped
project-local skill, explicitly select a suitable configured profile. Urgency
changes scheduling priority. Permissions, protected effects, and acceptance
follow their existing gates for every profile.

Before dispatch, verify the exact model and effort on the active worker surface.
Use the first approved candidate in the selected profile whose pair is verified
and meets the assignment's needs and required effort. An approved supported
fallback within the profile keeps the escalation count. Treat an unchecked
route as a proposal. If a required invocation has no suitable supported route,
record the blocker and use the shared question gate for any needed decision.

The read-only [routing helper](scripts/route.py) validates configuration and
resolves an initial route or one escalation. It neither discovers host
capabilities nor dispatches agents nor grants authorization. Supply actual host
model/effort combinations when checking support. For a Demanding effort
escalation, pass the current worker's model so the higher effort stays on it:

```text
python -B <orchestrator-folder>/scripts/route.py --skill search
python -B <orchestrator-folder>/scripts/route.py --skill implement --escalate-from Standard --used-escalations 0
python -B <orchestrator-folder>/scripts/route.py --skill refine --escalate-from Demanding --used-escalations 0 --current-model claude-opus-5.5
```

Explicitly select the initial route with an escalation count of zero. Allow at
most one automatic escalation per assignment across replacements and follow-ups,
with an explicit known count and a specific reasoning or verification gap.
Choose a stronger approved supported profile or the configured higher effort
on the active Demanding model. Complete admission again before issue.
Resolve missing permissions, evidence, or user decisions through their own
gates. Waiting and uncertain usage require reconciliation of the affected
state. A replacement worker receives no previous worker's temporary grants.

The master keeps one live run ledger for admission, reservations, and recovery
under the worker contract. Default to one active worker and overlap only ready
assignments that can make meaningful independent progress. Apply the launch
allowance and advisory whole-run token target before dispatch, and protect
headroom for required closeout. Keep dependent work and shared writes in
sequence. Preserve the continuation and safely release waiting capacity when
needed. Use host confirmation to reconcile occupied slots and issued work.

## Coordinate gates and acceptance

Workers return missing permissions, user questions, dependency requests, and
results to the master. The master routes substantive choices through bounded
Refine and policy choices through Init; routine questions stay with their owner.
Prepare state and safely pause controllable work before handling a required
question. Follow the boundary contract's interactive whole-task wait or its
unattended stop-and-report rule across all workers, retrieval, edits, dispatch,
and processing results.

Apply the [Init elevated rights contract](../init/references/elevated-rights-contract.md)
to an explicit grant. Use the worker contract for delivery and cleanup.
A worker's request or recommendation is never user authorization.

Check each result against its assigned acceptance criteria and current source
state. Resume corrections within existing authority, use the permitted
escalation where justified, or report the specific blocker. Accepting a worker
result does not imply completion of its waiting caller or authorize a new
implementation workflow. Refine baseline agreement still needs an explicit
implementation request.

## Reconcile and finish

After accepting verified canonical changes, dispatch Project Context Refresh
within current maintenance authority. Workers supply context deltas. In the Refresh brief,
specify the shared views and index the designated Project Context worker may
update under the worker contract. Coalesce compatible deltas into one refresh. Unchanged sources need no artificial rewrite, and
derived-context changes never trigger another refresh. No context index means
report it as not built rather than silently starting Build. Denied or unavailable
maintenance remains explicitly pending; do not claim context was updated.

Use the request's one caller-owned checkpoint and canonical decision record.
Record compact pending continuations there only when authorized; keep a brief
request in chat when sufficient. Do not create per-worker project folders,
transcripts, duplicated context, independent decision logs, or worker histories.
Hold ephemeral dispatch state in the master ledger and temporary grants in live
conversation state. Never restore a temporary grant from a persisted checkpoint.
Use native compaction when it helps preserve a usable continuation. Secure the
necessary state first, and account for compaction under the run's token target.

Release finished workers after accepted results and context disposition. Use
host termination/release support when available; otherwise stop assigning work
and leave them inactive. Remove only their identified owned temporary artifacts
when permitted. Do not promise erasure of host-retained history. Cancellation or
deactivation safely stops remaining execution and revokes temporary grants.

Deliver the consolidated result, meaningful verification, blockers, pending
context/artifact updates, and any authorized assumed answers. Include actual
model and effort where confirmed, token usage coverage and overrun or
uncertainty, and separately attributable billed cost when available. Complete
the request only when its agreed outcomes and necessary checks are satisfied.

For a routing comparison, repeat comparable assignments on the same account
and service mode with the same acceptance criteria. Compare the actual model
and effort mix, first-pass and final acceptance, retries, escalations,
coordination time, end-to-end latency, whole-run token use, and coverage.
Compare billed cost where attributable. Preserve required workflows and
verification in each run.
