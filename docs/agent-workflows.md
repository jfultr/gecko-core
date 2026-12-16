# Agent role activation

The shared project instructions are in [AGENTS.md](../AGENTS.md). The role bodies live in `.agents/skills/`; application-specific entry points refer to those canonical files.

| Role | Codex | Claude Code |
|---|---|---|
| Design and documentation | `$gecko-design` | `/gecko-design` |
| Lead: issues, audits, and daily plan | `$gecko-lead` | `/gecko-lead` |
| Implementation | `$gecko-implement` | `/gecko-implement` |

Invoke the role with a task, for example `$gecko-implement` followed by an implementation issue ID. An assignment without a task selects the role but does not start executing the backlog.

Codex's `agents/openai.yaml` disables implicit invocation for the role skills. Claude Code's `.claude/skills/` entry points set `disable-model-invocation: true`; the root `CLAUDE.md` imports `AGENTS.md`.

For another agent, explicitly ask it to read `AGENTS.md` and `.agents/skills/gecko-design/SKILL.md` (or `gecko-lead/SKILL.md`, `gecko-implement/SKILL.md`) and work in that role in this chat. Tools that do not automatically read `AGENTS.md` need this explicit direction.

The role persists until the user switches or cancels it, including across context summaries in the same chat. A switch replaces the earlier role. New chats start without a role. This lifetime is an instruction convention, not an application permission setting.

Linear access must be configured in the agent's environment. Role assignment does not install a connector or grant additional permissions.

## Division of work

Each role writes to one place. `gecko-design` writes repository documentation and marks accepted decisions that need code in the remaining-work column of their progress rows. `gecko-lead` reads documentation, code, git history, and Linear, and writes only to Linear: it creates implementation issues for those decisions, issues for contract violations, and `design`-labelled issues for contradictions that need a documentation decision. `gecko-implement` delivers code for issues and updates documentation with actual behavior.

Issues reference the decisions they implement by path and ID; documentation does not link back to issues. Earlier issue IDs in documentation remain as history.

## Scheduled runs

A daily schedule runs `gecko-lead` first and `gecko-implement` after it. The lead run reviews the development context, module boundaries, and backlog, labels the day's issues `agent-today`, and posts the plan with the development context as a Linear project status update; the implementation run takes only those issues, opens pull requests, and never merges. Each run starts in a new chat, so its prompt must assign the role explicitly. The schedule's environment needs the repository and the Linear connector.

