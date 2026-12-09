# Business project record

Use these fields in an existing ticket or brief, adapting them to the project. A short record is sufficient if the team can make the decision and verify the result from it.

| Field | Record |
| --- | --- |
| Outcome | Who is affected, current problem, intended change, metric or observable result, scope and exclusions |
| Ownership | Delivery owner, acceptance or decision owner, and teams supplying dependencies |
| Requirements | ID, source decision, acceptance check, linked evidence, and status |
| Dependencies | Team or owner, required input or decision, needed-by date, status, and impact on delivery |
| Decisions | Date, owner, decision, rationale, affected artifacts, and any resulting scope or date change |
| Delivery and transition | Actual stage and version, acceptance evidence, open issues, responsible owner, and next action |

For production rollouts or operations transfers, add the applicable rollout or pilot scope, monitoring or exception handling, rollback trigger and restoration steps, and who responds. Link to the team's existing release and handoff records.

## Example: changes to a shared operations dashboard

The operations team needs daily refund counts in its dashboard. The analyst owns the dashboard and the data team owns the source table. The operations lead accepts the result.

Record the requirement that the dashboard count unique completed refund transactions by completion date in the agreed reporting time zone. Link it to the event field contract, the dashboard query, and a reconciliation covering repeat events, zero-count dates, and a refund near the daily cutoff. The dashboard can be ready for review while that reconciliation is outstanding. If the source later changes its timestamp semantics, review the dependent query, historical comparisons, and acceptance check before treating the old results as comparable.
