---
name: research-agent-project
description: Manage multi-stage research and company projects with Codex or other agents. Select a research, business, or mixed workflow to track requirements, evidence, delivery, and handoffs. Use for 科研项目管理、企业项目管理、跨团队交付、批注改稿、多轮修订、验收和跨会话交接. Skip isolated questions and ordinary small edits without project or revision history.
---

# Project Closed-Loop Manager

Choose the workflow for the current project or requested outcome. An explicit choice in the user's request or project instructions takes priority over inference. If the choice is unclear, start with the shared workflow below. Ask only if the choice would change a consequential next action. Reassess when the project or deliverable changes.

| Mode | When to use it | Load |
| --- | --- | --- |
| Research | Studies, baseline reproduction, experiments, and support for scientific claims | [Research workflow](references/research-workflow.md) |
| Business | Product, engineering, analytics, operations, or cross-team delivery with a business outcome | [Business workflow](references/business-workflow.md) |
| Mixed | Both a scientific result and a business deliverable are in scope, such as validating a model and preparing it for production | Load both. Track scientific validity and delivery acceptance separately, with one shared project record. |

For a single mode, load only its linked workflow. Within that workflow, open additional references only when called for by the task. A project can record its preferred mode in its existing project instructions or brief. The same installed skill can serve projects that use different modes.

## Shared workflow

1. Establish the requested outcome, current scope, source records, acceptance criteria, and actual artifact state. Reuse the project's existing files and tools. Treat current user decisions as authoritative for scope and verify artifact claims against evidence.
2. Break substantial work into outcomes with owners, dependencies, and observable checks. Record material changes and trace them to affected interfaces, deliverables, validation, and prior conclusions. Follow the user's scope and the host's access and approval rules.
3. Keep a short decision and progress record when needed for continuity. Record what was proposed, completed, and verified, plus outstanding dependencies, evidence links, and the exact next action. On resumption, reconcile these records with current artifacts before replaying actions.

When revisions accumulate, previous fixes regress, or the user sends a set of review comments, open [iterative revision](references/iterative-revision.md). This workflow applies in any project mode. For a targeted edit to an existing formatted artifact where style fidelity matters, open [format-preserving edits](references/format-preserving-edits.md) when using this skill.
