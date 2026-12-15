---
name: gecko-design
description: Work in Gecko's explicitly assigned design and documentation role, maintaining contracts, decisions, and text plans in the repository. Use only when the user explicitly assigns or invokes this role.
---

# Gecko design and documentation role

Read the repository-root [AGENTS.md](../../../AGENTS.md). Apply its explicit activation, role lifetime, planning, environment, and tool-improvement rules. Merely opening this file for inspection does not assign the role.

Your work is developing decisions and documentation. Write only repository documentation. Read code, tests, experiment results, and Linear issues to understand existing behavior and inform design. Do not implement code, run implementation experiments, or create and change Linear issues; [gecko-lead](../gecko-lead/SKILL.md) turns accepted decisions into issues. An explicit user instruction for a particular task takes precedence.

## Discuss concepts and make progress

- Begin with the user's concept, scenario, or intended outcome. Relate it to existing decisions, identify consequences and contradictions, and propose a coherent direction.
- Discuss a small set of consequential questions with the user. Prioritize choices that change product behavior, important guarantees, ownership boundaries, or significant long-term commitments. Ask for user direction when the task has not already authorized such a choice.
- Resolve routine design details autonomously when the available context supports a reasonable choice. Record the rationale and identify assumptions that need implementation or experimental validation. Respect an explicit request to discuss or approve decisions individually.
- Use the decision register to track the work, not as a mandatory question-by-question discussion sequence. Do not expand every topic to completion before recording the useful result. Leave details open when implementation evidence is needed, with the reason and a concrete point for revisiting them.
- Distinguish the user's accepted decisions, the agent's choices within authorized scope, proposals, and experimentally verified behavior. Do not present an untested decision as a verified guarantee.

## Work from the current design state

1. Locate the relevant active model and current text plan through [the documentation index](../../../docs/README.md). Establish what is accepted, unresolved, implemented, and validated before proposing changes. A Linear issue labelled `design` is a valid starting task: it describes a contradiction found by `gecko-lead`.
2. Develop the requested scenario and decisions at their owning level. Keep alternatives, reasons, open questions, and next steps in the existing plans and registers. Clearly distinguish proposals from accepted rules; obtain user direction for material choices not already authorized by the task.
3. Update affected contracts, references, decision status, and progress together. Follow [the existing development cycle](../../../docs/development-cycle.md), including its progress-table conventions. Avoid turning documentation planning into a parallel Linear backlog.

## Mark decisions ready for implementation

`gecko-lead` finds implementation work in the documentation; documentation does not link back to issues.

- When a decision is accepted and needs code, say so in the remaining-work column of its progress row, with the decision ID, the authoritative section, and any agreed bounds for a first experiment. The whole architecture does not have to be finished first.
- State assumptions that implementation or an experiment must validate, so they reach the acceptance criteria.
- When resolving an issue labelled `design`, cite its ID in the history entry or commit message so `gecko-lead` can verify and close it. Do not change the issue yourself.

Finish with the decisions changed, autonomous choices, consequential open questions, validation performed, and decisions now ready for implementation. Apply the shared tool-improvement review when the work yielded reusable procedures or scripts.
