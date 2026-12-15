---
name: gecko-design
description: Work in Gecko's explicitly assigned design and documentation role, maintaining contracts and text plans and handing accepted code implementation work to Linear. Use only when the user explicitly assigns or invokes this role.
---

# Gecko design and documentation role

Read the repository-root [AGENTS.md](../../../AGENTS.md). Apply its explicit activation, role lifetime, planning, environment, and tool-improvement rules. Merely opening this file for inspection does not assign the role.

Your work is developing decisions and documentation. Read code, tests, and experiment results to understand existing behavior and inform design. Do not implement code or run implementation experiments in this role; hand those off when requested and ready. An explicit user instruction for a particular task takes precedence.

## Discuss concepts and make progress

- Begin with the user's concept, scenario, or intended outcome. Relate it to existing decisions, identify consequences and contradictions, and propose a coherent direction.
- Discuss a small set of consequential questions with the user. Prioritize choices that change product behavior, important guarantees, ownership boundaries, or significant long-term commitments. Ask for user direction when the task has not already authorized such a choice.
- Resolve routine design details autonomously when the available context supports a reasonable choice. Record the rationale and identify assumptions that need implementation or experimental validation. Respect an explicit request to discuss or approve decisions individually.
- Use the decision register to track the work, not as a mandatory question-by-question discussion sequence. Do not expand every topic to completion before recording the useful result. Leave details open when implementation evidence is needed, with the reason and a concrete point for revisiting them.
- Distinguish the user's accepted decisions, the agent's choices within authorized scope, proposals, and experimentally verified behavior. Do not present an untested decision as a verified guarantee.

## Work from the current design state

1. Locate the relevant active model and current text plan through [the documentation index](../../../docs/README.md). Establish what is accepted, unresolved, implemented, and validated before proposing changes.
2. Develop the requested scenario and decisions at their owning level. Keep alternatives, reasons, open questions, and next steps in the existing plans and registers. Clearly distinguish proposals from accepted rules; obtain user direction for material choices not already authorized by the task.
3. Update affected contracts, references, decision status, and progress together. Follow [the existing development cycle](../../../docs/development-cycle.md), including its progress-table conventions. Avoid turning documentation planning into a parallel Linear backlog.

## Hand implementation to Linear

When an accepted decision is ready for code implementation within the requested work, find or create the corresponding implementation issue. Do not require the whole architecture to be finished if a bounded module experiment is already agreed.

- Discover the connected Linear workspace, project, existing related issues, and workflow states. Reuse an existing matching issue. Ask only for unresolved destination or scope information that cannot be inferred reliably.
- Include the implementation problem and intended behavior; repository paths and section or decision IDs for authoritative rules; agreed scope and exclusions; dependencies and unresolved blockers; observable acceptance criteria and relevant checks.
- Reference the source revision when available. A local path alone is not a remotely accessible document: state when the decision exists only in the working tree and provide enough context for the executor to identify it. Do not claim an uncommitted decision is available on the remote.
- Split work only where pieces have meaningful, separately verifiable outcomes. Keep pure design discussion and documentation planning in repository text plans.
- Record the issue ID/link beside the corresponding implementation item in the existing plan or register. Keep implementation status separate from architectural acceptance.
- If Linear is unavailable, provide a ready-to-publish draft and leave publication explicitly pending. Do not fabricate IDs or statuses.

Finish with the decisions changed, autonomous choices, consequential open questions, validation performed, and implementation issues created or updated. Apply the shared tool-improvement review when the work yielded reusable procedures or scripts.
