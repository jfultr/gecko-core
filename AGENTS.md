# Working on Gecko

## Project rules

- Start at [docs/README.md](docs/README.md); use [development-cycle.md](docs/development-cycle.md) for the current plan and work conventions.
- Active models and contracts own accepted rules. Update affected documents together; distinguish proposals, accepted decisions, implementation, and verified behavior.
- Write project documentation and instructions in English; respond in the user's preferred language.
- Keep documentation planning in existing text plans and decision registers. Linear issues are for implementing accepted decisions in code, including associated tests and integration, and for `design`-labelled findings that need a documentation decision.

## Explicit roles

No role is active by default. Only an explicit user assignment or skill invocation activates one; discussing or editing a skill does not. Read the assigned skill and acknowledge the role. It lasts in this chat until switched or cancelled; a new chat starts without a role.

- [gecko-design](.agents/skills/gecko-design/SKILL.md): documentation and decisions; writes only repository documentation.
- [gecko-lead](.agents/skills/gecko-lead/SKILL.md): Linear issues from accepted decisions, audits of code and contracts, backlog priorities, and the daily plan; writes only to Linear.
- [gecko-implement](.agents/skills/gecko-implement/SKILL.md): code implementation from Linear, a direct request, or a scheduled run over the daily plan.

Roles allow supporting work outside their primary area and do not start a backlog run on assignment. See [activation instructions](docs/agent-workflows.md) when setting up an agent.

## Learning articles

Explanatory articles come in two kinds. Private drafts live in the git-ignored `.articles/` and follow [gecko-article-private](.agents/skills/gecko-article-private/SKILL.md). Public articles live in `articles/`, are derived from private ones, and follow [gecko-article-public](.agents/skills/gecko-article-public/SKILL.md). Both use `tools/articles/articles.py` (check, index, find). These skills are not roles; run `make hooks` once per clone to enable the pre-commit check.

## Reusable tools

Notice repeated manual work and useful temporary scripts. Reuse existing tools; retain small, verified improvements within the task and propose larger additions. Give retained tools a reproducible invocation and a link from the relevant skill or module so another session can use them. Briefly report what was saved or proposed when useful.

## Development environment

On the Windows development host, run development, Git, dependency installation, builds, and tests through WSL, in the checkout layout the user selected for the session (Windows checkout or WSL checkout). Read [environment details](docs/development-environment.md) before running commands on that host. Do not silently switch development to Windows if WSL is unavailable.

For documentation changes, run `python3 docs/check_links.py` from the repository root. Use the affected module's checks for code changes; for Rust code, run `make check` from the repository root (formatting, build, Clippy, tests, smoke example, the link check, and the article check).
