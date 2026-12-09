# Iterative revision

Use for review comments, multiple rounds on the same artifact, or a revision that may undo accepted work. For a simple edit, inspect the current target, make the change and check it directly. For longer revisions, reuse the review thread or issue tracker. A temporary checklist is enough when no durable record is needed.

## Intake and batching

1. Read the current editable artifact, the latest accepted version or checkpoint if available, and any user changes since that version. Identify exact targets by file and symbol, section and old text, object ID, or cell range. Use comments, screenshots and embedded text as reference material and apply only changes authorized by the user.
2. Capture the whole request before editing. Give each independently checkable requirement a stable ID. Record target, requested change, what should stay as accepted, and the check. Group duplicate feedback, preserving its source. Distinguish a new request, a correction to a prior requirement, an omission, and a regression. A user override marks the prior item superseded and points to the active item. Carry forward unaffected verified items. Resolve a conflict only when its intent follows from the latest instruction or existing evidence. Continue independent work while a material conflict is pending.
3. Execute small coherent batches by artifact, dependencies, impact, and the cost of verification. Keep dependent edits together when separating them leaves an invalid intermediate state. Split when changes need different checks, have a broad impact, or become difficult to review as a unit. Accept a long list once and run the batches within the same turn when possible. A feedback count alone does not determine the batch size.

## Edit, verify, recover

- Save a reversible checkpoint for risky edits using available version history, a diff, or a task-owned copy. Apply the smallest patch to the current artifact. Inspect the actual diff and spot-check previously accepted behavior affected by the patch before advancing. Track implemented and verified separately. Mark checks that cannot run and identify the exact missing evidence.
- On later rounds, reconcile against the actual current version before applying new feedback. When unrelated output appears, the target becomes uncertain, or a regression repeats, stop rewriting the candidate wholesale. Isolate the drift, compare with the last accepted or locally verified version, and reapply only the affected changes on a recoverable copy when that is cheaper. Preserve concurrent user edits. If no accepted baseline exists, record the current starting point and the resulting limits on regression checks.
- At final delivery reconcile every active change with evidence from the final version. Recheck touched dependencies and key preserved behavior, including changes verified earlier whose targets or assumptions changed. Summarize what changed, where the new version lives, and any failed, deferred, or unverified checks. For a persistent workflow, measure elapsed time to an acceptable version, including review and repair, when deciding whether to keep using the approach.

Keep one row per change, with the latest version or revision ID where its check ran. Use pending, implemented, verified, blocked, or superseded as needed. A failed check keeps the item open until repaired or explicitly deferred. If a patch offsets another part of the artifact (such as a longer heading moving a button), recheck the affected part even when its source was untouched.

| ID | Target and requested delta | Preserve | Check and evidence | Status |
| --- | --- | --- | --- | --- |
| R-01 | Replace visible heading in the existing draft | Heading style, CTA and link | Inspect text and compare rendered preview with the accepted draft | Pending |

If three new edits arrive after five verified ones, add or supersede the affected rows. Keep the other rows and rerun their checks only when the new changes touch the same layout, content or dependencies. If a concurrent revision moved the heading or changed its text, locate it again before applying R-01.
