# Business project workflow

Use this for product, engineering, analytics, and operations projects that span teams, systems, or sessions. Match the amount of process to the decision and the impact. Use the team's existing tickets, briefs, design docs, dashboards, and runbooks as the sources of record.

For role-specific failure modes and acceptance checks, use the matching section of [business scenarios](business-scenarios.md). Pick by deliverable. A task that spans roles only needs the sections that change its checks.

## Define the outcome and ownership

- Identify the affected users or internal teams, their current problem, the requested deliverable, scope and exclusions, and any committed dates. Name one accountable owner for each deliverable and identify who can accept it or decide a tradeoff. Mark unconfirmed owners, dates, and decisions as pending.
- Translate material requirements into observable acceptance criteria. For business outcomes, record the metric definition, source, time window, baseline and target when known. Keep business impact, delivery status, and validation results distinct.
- For cross-team dependencies, capture the providing team, consuming team, required input or decision, needed-by date, current state, and consequence of delay. Keep working on unaffected items. Escalate a blocked decision with the evidence, options, impact, and decision owner.

## Make changes traceable

- Tie each material requirement to its acceptance check and evidence. For a scope change, record the authorized decision, rationale, affected teams and artifacts, and effect on dates, metrics, or commitments. Update the owning records and reopen affected acceptance checks.
- Document cross-system changes at the interfaces that matter. Include ownership, relevant fields and semantics, compatibility, failure behavior, and downstream consumers. For a data change, check metric definitions, keys, grain, missing values, and reconciliation with the source. For a user workflow, validate a prototype or a small pilot when that would resolve uncertainty cheaply.
- Use the organization's approved tools and data locations. Keep references to internal artifacts in their authorized locations and limit copied material to what the task needs. Scope and evidence records do not grant permission to send messages, grant access, publish, or change production.

## Validate delivery and close the loop

- Product: check the critical user journey and edge cases with evidence, and distinguish acceptance from adoption or impact.
- Engineering: check integration and compatibility against the agreed contract. For a rollout, use the team's release process and define the affected cohort, signals, observation window, rollback trigger, and responsible owner. Take release actions only within the user's authorization and the applicable process.
- Analytics: check a small, representative reconciliation against a trusted source before distributing conclusions. Record definition and version changes so readers can compare like with like.
- Operations: pilot the procedure where appropriate. Check that the receiving team can run it, handle exceptions, and find escalation contacts. Record ownership and the next review or decision if applicable.

Before marking an item complete, link the acceptance evidence and the actual delivery state. A merge, deploy, pilot, acceptance decision, and sustained business outcome can occur at different times. Report the current status and outstanding work. On transition, carry the current version, owners, decisions, unresolved dependencies, relevant monitoring or runbook links, and next action.

For a ready-to-use record or a worked example, open [business-record.md](business-record.md).

For software changes where staged rollout is appropriate, see [Google's SRE Workbook chapter on canarying releases](https://sre.google/workbook/canarying-releases/).
