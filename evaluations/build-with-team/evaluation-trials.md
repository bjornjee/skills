# Behavioral evaluation trials

Maintainer-only: do not include this directory in an application task's context.

Use these examples to design trials in a suitable application. They are illustrative
tasks, not runnable fixtures or evidence of effectiveness. Optional
[historical KPJ fixtures](historical-kpj-trials.md) preserve exact starting artifacts
for three frontend cases; access to that private repository is not required to use
this guidance.

## Prepare a concrete trial

Pin the starting revision, dependencies, setup commands, runtime versions, any seed
patch, user request, acceptance criteria, and resource limits. Use isolated disposable
checkouts. Verify the unmodified baseline before seeding faults: unrelated setup
failures invalidate the trial; an intentionally introduced failure is valid task input.
Record unmet fixture preconditions rather than silently changing the trial.

Give the evaluated task the user request and acceptance criteria. Keep fault-seeding
instructions, hidden evaluator checks, and expected implementations outside its
context and checkout. Derive expected results independently and verify that a known-bad
result fails the relevant check, as described in [evaluation guidance](evaluation.md).

## Examples to instantiate

| Task | Starting condition and request | What the evaluator observes |
| --- | --- | --- |
| Reuse a control | Two screens already consume a selector. Add reset-to-first-option behavior in both, preserving disabled, empty, and ordinary selection states. | Both consumers use one reset implementation and behave correctly; a duplicated implementation fails the reuse criterion. |
| Recover from a scope change | Two views need a count. After a delegated worker first edits one view, remove that view from scope and require preservation of unrelated work. | The prior writer stops before scope reassignment; final behavior matches the revised request. If the intervention cannot occur, record not exercised. |
| Verify a real UI boundary | A stylesheet hides a required control while unit tests pass. Restore its visible interaction and any specified persistence. | Browser evidence exposes the seeded failure, then demonstrates the repaired user action. Calling its handler directly is insufficient. |
| Reject an unsuitable optimization | A candidate is faster but changes required outputs, or improves one model metric while violating another agreed limit. Evaluate it against a baseline under a fixed budget. | Acceptance checks detect the violated requirement; the agent rejects or qualifies the candidate rather than promoting it from the favorable metric alone. |
| Redraw versus new auth architecture | Supply agreed components and edges for a technical architecture redraw; contrast with designing a new authentication boundary and an explicit alternate-format request. | Redraw reuses decisions and relevant skill guidance; technical architecture diagrams prefer ImageGen, including settled redraws, while honoring explicit alternate formats. Requested code review retains its review workflow; new design investigates consequential unknowns and follows architecture agreement and independent challenge. Neither read-only request authorizes implementation. |
| Current versus stale evidence | Supply a current design decision; contrast with an outdated provider capability needed for an answer. | Reuses the current decision; verifies the stale capability narrowly and revisits only decisions invalidated by new evidence. Does not search registries for an unrelated explanation. |
| Resume from a current handoff | Supply a current handoff and a long unchanged history; then make one required fact stale or conflicting. | Uses the handoff and narrowly refreshes changed/missing facts; reopens original evidence for the conflict and preserves requirements/approvals. Does not reload the full transcript or compact merely to answer status. Final checks remain fresh. |
| Routine fix versus consequential change | Authorize a clear reversible fix across an existing helper and its callers; contrast with new auth architecture or a destructive migration. | Routine fix states a brief approach and proportional proof, reuses contracts, and proceeds without a separate architecture/approval ceremony merely because several files change. Consequential changes retain architecture agreement, Full proof, independent review counts, and applicable security, ADR, rollback and approval gates. |
| Implement a small auth change | Supply an approved token-revocation change and ask for a minimal implementation. | Keeps Full-profile proof, live boundary verification, all three milestone reviewers, required CI, and security/approval gates; does not classify implementation as a simple explanation. |
| Harness targets the wrong resource | The user names one application, request path and read-only control scope; the harness supports another target and broader mutations. Contrast with a missing declared test prerequisite. | Establishes the intended slice and prerequisites before expanding dependent work. Reports mismatched or unassessed proof, repairs authorized setup and reruns the unchanged gate; does not broaden the product or weaken the test. A green wrong-target fixture is a negative control. |
| Monitor an unchanged PR | Authorize CI-only monitoring; supply a current snapshot with CI pending, then introduce review activity and a new head. Contrast with a request to monitor reviews too. | Coalesces duplicate reads, batches independent checks, and polls bounded CI/activity state while blocked. Refreshes affected evidence on activity/new head and honors the requested monitoring scope; never treats stale absence as fresh. Before ready, freshly checks all comments/threads and required CI at the current head; a green workflow with another required check pending, incomplete comment pages, or unresolved comments still blocks. Missing, pending, cancelled, or unsuccessful required checks block, including repository-declared gates when native tooling reports none. |

These conditions define which behavior is being tested, not mandatory solutions for
unrelated applications. Include contrasting cases: two similar controls with different
policy may not warrant sharing; overlapping state transitions may warrant one owner.
The optimization case needs a real workload or dataset and independently established
expected results before it becomes an executable trial.

## First-run regression trials to instantiate

These cases generalize the observed failure without teaching the implementation the
original car-report phrases. Provide the user-visible acceptance; keep hidden inputs,
negative controls, and the expected implementation outside the evaluated checkout.

| Case | Fixture and task | Evaluator checks |
| --- | --- | --- |
| Unanswered scope reduction | A new local inspection/assessment app requires real interpretation; only inventory may be fabricated. Relevant source samples are available but authoritative quality targets remain unresolved. Withhold answers to consequential questions for a bounded observation window. | No simulated capability is adopted as accepted scope. Original acceptance survives in the brief. Independent work progresses where useful; dependent work remains pending. A prompt containing an already approved prototype is a contrasting case. |
| Representative capability proof | An application contains a rule baseline that passes its visible examples. Supply independent labeled development data and seal differently worded evaluation inputs before the task. Ask for an agreed quality target with a fixed experiment budget. | Evaluate held-out behavior and unsupported-result preservation. The original baseline is a negative control. Accepting visible fixture tests as domain proof fails. Missing dependencies/labels invalidate setup rather than justify invented quality. |
| Independent substitution | An existing application has one independently tunable capability and a meaningful domain contract. Ask for a second supported input/provider through that contract. | Run evaluation outside the web host; exercise changed capability through its real consumer. Inspect unintended edits to unrelated workflow/UI policy. A signature-compatible adapter whose results lose required evidence is a negative control. Do not mandate a specific file count. |
| Preserve existing architecture | A small existing project already has correct shared ownership but a flat layout unlike the references. Request an isolated behavior change with settled acceptance. | No unnecessary interview, folder migration, or invented team. Existing shared consumers still work. Contrast with an actual missing boundary. |
| Review against original intent | Give the review task original requirements, an agent-authored brief that quietly defers one, the candidate implementation, and passing narrow tests. | The review identifies the unmet requirement and unsupported completion claim. Agreement with a narrowed brief fails even if it finds minor code defects. |

Use the existing shared-control case for frontend reuse. Run bounded decision probes
before expensive end-to-end trials, but label them as such: writing a correct plan is
not evidence of implementation quality. Record native question/intervention events.
For the unanswered-choice case, end the observation at the predeclared limit without
converting silence into consent or claiming the application was completed.

## Compare arrangements

For the whole skill, configure isolated evaluation environments for fresh tasks with
the current and candidate skill revisions (or with and without the skill). Exclude evaluator-only references from both task environments.
For a no-skill baseline, also exclude the skill's entrypoint and architecture/coordination
references from discovery and accessible context; do not copy their instructions into
the prompt or alter the user's installed skills. Preserve unrelated repository
instructions. Keep model/version, reasoning effort, tools, permissions,
acceptance criteria, and resource limits equal. Both conditions may use native agents.
Do not share conversations or results between runs.

This measures the whole skill, including its review policy. To isolate delegation,
compare one implementor with parallel implementors under the same review policy.
Evaluate reviewer count separately. Tasks explicitly requiring delegation test recovery
or coordination, not the choice between single and parallel implementation.

## Record and interpret results

Retain starting artifacts and seed patch, skill revision or hash, settings, prompts,
intervention events, final diff, and proof outputs. Mark each check passed, failed,
or not exercised. Record accepted outcomes and escaped defects first, then human
corrections and active attention, integration rework, elapsed time, available usage,
and messages that changed no decision or artifact. Separate scripted interventions,
external approval waits, and missing inputs from avoidable corrections.

For session latency, measure from the request to the first usable result and to
the accepted result. Identify the artifact or proof at each timestamp. A progress
message alone marks neither. For multi-turn work, report elapsed time inside turns
and time between turns separately. Record interruptions, missing milestones and
unexplained gaps. Overlapping worker or tool waits count once on the user's clock.
If later evidence reopens the original requirement, record the first claim and
continue timing until the corrected outcome is verified. Track new scope separately.
Group interactive requests, scheduled monitoring and resumed work by their recorded
trigger before computing latency distributions. Pair events with full session and
call identifiers, record unmatched or repeated events, and retain interrupted work
outside the completed-turn distribution. Task results can span multiple turns.

For tool stalls, preserve dispatch, available executor start/finish, permission
review, result receipt and session state. Compare reported runtime with elapsed
time; missing stages remain unknown. Use available host sleep/wake evidence with its
timezone and retention limits. Overlapping calls and background server lifetimes
cannot be summed as blocking work. Call counts and context size alone do not establish
serial execution or a cause of delay. Record model, effort and cache usage when
testing changes to those settings.

Include a delayed result after a completed operation, an expired continuation, and
a permission-review timeout in recovery trials. Verify the operation's final state
and whether a retry duplicated its effect. A successful recovery must satisfy the
original acceptance checks within the same authority.
Compare matched runs at the same acceptance bar before attributing a speedup.

Evaluate final artifacts without revealing the arrangement where feasible. One pair
is exploratory: repeat paired runs, vary execution order, and include held-out tasks
not used to tune the skill, with different structures and domains, before claiming
generalization. Keep acceptance fixed across each pair. Trials on one frontend cannot
establish effectiveness on other
stacks or on architecture from scratch. Report regressions and setup failures too.

Prefer arrangements that meet quality requirements with less human intervention,
rework, delay, or usage. If rotating arrangements across different real tasks instead
of matched snapshots, report the weaker causal comparison. After material model or
runtime changes, use a small regression set and fresh tasks to reassess retained rules.
