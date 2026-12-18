# Lead protocol for autonomous research

Use [search](search.md) for route diversity and [experiments](experiments-evidence.md) for resource and comparison controls. Run this loop inside the active task. A round ends in an evidence-based decision, never just a collection of worker messages.

## Scope takes precedence over every verdict

Review-only work allows examination and challenge within scope. Deliver the verdict, evidence and recommended test, then stop. Do not dispatch fixes or relaunch implementation. Planning-only tasks end at the plan. Propagate all restrictions to workers. A request to use a single agent disables dispatch at every stage.

## 1. Define the contract

Record the exact question and deliverable, testable claim, conditions where it should hold, disqualifying outcomes, allowed materials, immutable inputs, and remaining resources. Separate correctness, performance, novelty and utility. When no budget is stated start with inexpensive local checks and reassess before escalation. Do not assume permission for GPU jobs on shared machines, paid services or external release. No minimum round count.

## 2. Dispatch independent work

- The lead owns integration, writes to shared records, acceptance and the total budget. Inventory available workers. Split by hypothesis or evidential dependency, not file count. Reserve review capacity or use a fresh reviewer after generation. Don't wait idle when an independent check is possible.
- Send only the necessary task context. Each assignment specifies objective, common definitions and constraints, authorized tools and data, unique output location, budget, concrete artifact and a check that could defeat it. Never share sensitive data beyond its allowed scope. Prefer fresh contexts for independent proposals. If context is shared, disclose that.
- Explorer: produce a new mechanism, derivation, discriminating prediction or minimal example. Verifier: independently compute a reference, isolate a control, or reproduce the claim. Challenger: seek the smallest specific case that breaks the candidate. These are responsibilities, not a fixed team size. One available worker can review the lead's candidate.
- Use nonoverlapping edit scopes, separate run IDs and exclusive device scheduling for benchmarks. Reviewers are read-only by default. No worker can certify its own result. A timed-out worker contributes no evidence. Reassign a useful missing check or do it locally. Retire redundant branches of work.
- Without delegation, sequentially change the method, data source or representation and attempt falsification. Record self-review. If independent confirmation was required, leave it outstanding.

## 3. Inspect and challenge

Demand a checkable artifact (source and locator, derivation, counterexample, code diff, command plus result or measured trace). Ask for the missing artifact once if recoverable, then change course. Group successes and failures by shared assumptions. Verify decisive artifacts yourself when possible. Compare totals against the budget, including failed runs.

Send a fresh reviewer the precise candidate revision, protocol, raw evidence, acceptance criteria and contrary cases. Withhold favored reasoning until the reviewer has tested the claim. Ask for the strongest objection, location or reproducer, expected versus observed result, impact and cheapest resolving test. Distinguish invalid evidence from a valid negative result. Resolve disagreement by a discriminating check, never by majority. A concern without a concrete failed requirement motivates a test, not an endless veto.

## 4. Decide and relaunch immediately

| Verdict per claim | Lead action |
|---|---|
| PASS | Check scope, independent verification requirements and open objections. Deliver when the requested task is satisfied. Do not generalize beyond coverage. |
| REVISE | Name the failed check. Assign the smallest correction and a regression check. Preserve the failing case. Test the revised artifact against old and new cases, then resubmit for review. |
| REFUTED | Keep the counterexample. If the question was whether the claim holds, this can be a complete answer. If the goal was to find a solution, pursue another mechanism. |
| BLOCKED | Freeze the precise dependency. Redirect effort to a distinct live route. Reopen only on new evidence, access, a mechanism or a correction that addresses the blocker. |
| INCONCLUSIVE | Run the feasible check most likely to distinguish alternatives. If none remains, report the exact unresolved question. |

After each verdict, execute the next useful authorized action in the same turn. Avoid repeating the same test under a new label. If the same gap recurs, change the underlying assumption, reference or measurement before retrying. A patch invalidates prior verdicts for affected claims. Keep unrelated verified results. On a review-only task report the correction without applying it.

## 5. Stop and hand off

Stop at accepted delivery, explicit stop, exhausted resources, or when no authorized feasible step can change the conclusion. A missing permission blocks only its dependent work. Account for active workers and unfinished jobs. State the strongest defensible result, scope, concrete artifacts, who checked what, remaining objection and reopening condition. Never imply unattended execution. Use the [round record](../assets/research-round.md) in existing project notes for durable work, or keep it in context for short or read-only tasks.
