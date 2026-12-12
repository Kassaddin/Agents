# Orchestrator Worker Contract

Apply this only in a chat with Orchestrator active and its assigned temporary
workers. The [boundary contract](../../init/references/boundary-contract.md)
and current policy still govern all effects. This contract creates no standing
delegation permission and grants no production or implementation authority.

## Admission and run accounting

The master keeps one live ledger across continuations of the same request.
Apply [assignment routing](../SKILL.md#assign-and-route-work) before dispatch.
Retain the route, rationale and any user choice for the assignment. Direct
execution consumes no worker slot or launch. Account for all its model calls
and preserve the same prerequisites, scope, acceptance and closeout checks.
Track run, invocation, and attempt references, required or supplementary status,
current route and escalation count, occupied or pending slots, launch count,
receipts, and the token target, reservations, closeout headroom, and usage
coverage. Keep the ledger in runtime state and preserve only the recovery
information needed in the caller's existing continuation. Record confirmed
host controls, route details, and applicable limits as observed. If the host
overrides a selected pair, record the actual observed pair or mark it unknown.
Mark other gaps and estimates explicitly. Use supplied launch allowances and
token targets. Otherwise derive defensible advisory values for the request
from planned required work and closeout. If evidence is insufficient, keep
only necessary work and report which estimate is unavailable.

Before any dispatch, look for a compatible active invocation with matching
scope, authority, freshness, and expected result. Attach the waiting caller
and return to its existing continuation. Reuse an accepted, verified result
only while it still satisfies those criteria and the workflow permits reuse.
Admit supplementary work only if ready and authorized and a distinct
deliverable or specific verification gap warrants it. Give the reason in one
line in the assignment brief. Reference it in the existing checkpoint or
closeout when needed for recovery or acceptance.

Default to one active worker. Overlap ready work only when each assignment
can make meaningful independent progress within verified host capacity, with
no overlapping writes or shared mutable context. Serialize conflicting work,
queue work when capacity is full, and prioritize required invocations. Count
occupied slots until the host confirms release. If a waiting caller would
block its own dependency, preserve its continuation and safely suspend or
release it when supported. A live worker that had released a slot needs
available capacity to resume.

Count each confirmed fresh or replacement launch once, including required
launches and launches that later fail. Queuing, reuse, and resuming the same
live worker add no launches. At the run's launch allowance, omit further
supplementary launches. Required invocations still run and count beyond the
allowance when permissions, readiness, and capacity permit. Keep launch
allowance separate from concurrency and token accounting.

Apply one advisory token target through closeout. Before each model call or
worker dispatch within the master's pre-issue control, including retries,
escalation, and compaction, serialize admission and commit the reservation
with the check. Compare the target against measured usage, outstanding
reservations including unresolved usage, protected closeout headroom, and the
proposed reservation. Protect headroom for merging, testing, acceptance
verification, and reporting. Draw down that headroom as closeout work is
reserved or charged so it is counted once.

Reserve the verified input count for the actual request plus enforced maximum
output including reasoning when the interface supplies both. Otherwise use a
conservative estimate from the bounded brief, evidence, and expected calls and
output when defensible. Reserve for a bounded worker as a whole when its calls
are outside the master's pre-issue control. Draw down that reservation when
its covered calls report usage and preserve the unresolved remainder on
partial reports. Use the estimate for supervisory admission and report the
resulting coverage. Where no defensible estimate exists, record usage as
unknown. A strict whole-run ceiling requires a separate user choice, verified
preflight input bounds, and enforced output bounds including reasoning on
every chargeable call, including closeout.

Keep prepared attempts separate from issued attempts awaiting host
confirmation. If issue is ambiguous, reconcile the receipt or matching live
state before retrying or freeing the hold and potential slot. Give each new
attempt its own reference and preserve previous references across retries
and resume so a launch or usage report is counted once. Confirmed release of
a slot leaves its unresolved token reservation in place, including after
cancellation.

Count each master and worker call using attributable host or provider input
and output totals once per identified call, or disjoint deltas of aggregates
with known scope. Include failed calls with reported usage. Replace the
matching estimated usage with trusted usage once, retaining unresolved
coverage and accounting for overrun. Cached input and reasoning are reported
subsets of input and output respectively. Use stable prompt material where
caching is supported and use reported usage to assess any benefit. Cached input
still counts toward the token target. Keep price estimates and attributable
billed cost separate from token use. Account-wide counters give account-wide
coverage. Use SDK telemetry only for the execution it covers.

Defer optional work while headroom or coverage is insufficient for a
defensible admission. Omit it if it cannot be admitted within the run. At the
target, proceed with only the work the agreed acceptance criteria require,
under existing approval and question rules. Let in-flight work finish within
its admitted scope or pause safely and preserve results and recovery evidence.
Report measured, estimated, and unknown coverage, overruns, and pending work.

## Assignment and continuation

The master alone dispatches. Supply the invocation/assignment identity, skill
path and operation, bounded objective and scope, prerequisite state, canonical
decision/glossary/source references, selected boundary path, permitted resources
and effects, approved profile, acceptance criteria, and expected return.
Include any applicable actual approval with its exact scope. Size the brief
for the assignment and its acceptance checks. Identify each authoritative
source by resource and precise location. Include a revision or content digest
when acceptance depends on the version examined. If the worker cannot resolve
a required reference, provide the minimum authorized excerpt or surface the
gap. Omit unrelated personal context and credentials. Fresh context does not
imply a host security sandbox or revoke instructions imposed by the host.

Narrow queries and bound tool results before adding them to the working
context. Carry findings or short excerpts with locators and flag partial
coverage or truncation. Retrieve more when omissions matter to a decision,
acceptance check, or recovery. Reload changed boundaries and recheck material
source freshness before affected work. Retrieve conflicting or unavailable
evidence within authority and leave the affected acceptance check pending
if a required gap remains. Near the token target, keep required retrieval
and verification and omit optional follow-up.

Tell the worker it is not the master and must not spawn children, expand scope,
contact the user directly, perform unapproved production, or write master-owned
coordination state. Loading a dependency's instructions is permitted within
access authority. To perform a dependency workflow, request routing by the
master. Return a compact continuation before safe suspension. Resume only after
the master provides the resolved prerequisite.

Keep brief continuations in chat. When context pressure, interruption, or a
replacement puts recovery at risk, preserve the objective and scope, current
step and handoff, decision and evidence references, blockers, owner update
states, and next action in the existing caller-owned checkpoint if authorized,
or in chat. Before resuming, confirm the continuation matches the active
request and reconcile any ambiguous issue and delayed usage. Recheck material
source freshness, prerequisites, and live permissions. Send only relevant
changes to a continuing live worker and preserve its route. Give replacements
the minimum complete brief with current prerequisites and references. Existing
temporary grants expire under their own rules.

For shared context maintenance, only the designated Project Context executor
assigned an authorized Build or Refresh may write the views and index specified
in its brief and the [Project Context instructions](../../project-context/SKILL.md).
The brief must identify the permitted output paths in the selected agent area or
established legacy layout. Project Context Load is read-only. Search, Smokes,
and other workers have no shared-context maintenance authority.

Dependency requests identify the needed skill/operation, assigned scope, settled
references, evidence, and expected result. Reuse a matching active invocation
when possible. Finishing a handoff returns to the waiting caller rather than
starting its workflow again. Reading canonical glossary entries is not a
Glossary-maintenance invocation. Search workers retrieve directly in their
assigned context instead of creating an extra Search worker.

Workers return question or permission requests to the master before affected
work. Requests do not count as user questions until the master presents them,
but the worker must stop the affected operation immediately. When the master
applies the shared question rules, pause controllable work at a safe boundary
and preserve recovery evidence for in-flight mutations. Do not pretend an issued
write can be undone by cancelling a request. Pending read-only results remain
unprocessed throughout the whole-task question gate. In unattended work,
stop safely and report the required issue and pending work under the shared
boundary contract.

## Temporary elevated rights and protected actions

Use the [Init elevated rights contract](../../init/references/elevated-rights-contract.md)
for activation, covered effects, protected actions, and expiration. Activation
is a master control operation. Include the recipient's declared scope in the
live assignment only after the master has handled the user's grant and notice.
An explicitly attached command selects the recommended route without a
routing question. Scope the grant to the selected master or worker for this
assignment under Init. Never transfer it on rerouting, replacement or handoff.
Resolve any unclear recipient or scope before activation. Automatic routing
does not answer other questions or authorize delegation.

## Return, context, and release

Return the assignment identity, result/deliverable references, actual changed
artifacts and owner update status, verification evidence and limits,
blockers and questions, pending updates, relevant canonical-source/context
delta, and the next action. Size the return for acceptance and recovery.
Keep proposals distinct from agreements and state actual application and
verification status. Preserve the owning skill's structured result, including
Search coverage or Smokes findings. Use the existing result and continuation
instead of a separate persistent worker report.

Workers edit only their authorized owned/delivered artifacts. Search and Smokes
retain source-write restrictions. No per-worker source logs or checkpoint
copies are created. Use an authorized temporary workspace only when needed,
and identify owned temporary artifacts for permitted cleanup. Shared context
reconciliation belongs to a separate Project Context invocation after master
acceptance. Its own derived output is not a new source-change event.

Return quietly to the master, honoring unavoidable host notices. A worker does
not declare itself released before its caller has a usable result. The master
records acceptance and context disposition, then ends active execution/releases
resources where supported. Pending context work is explicit when unavailable or
unauthorized. Release never claims deletion of host-retained history.
