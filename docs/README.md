# Gecko Documentation

[Agent working instructions and explicit roles](../AGENTS.md) describe repository workflows, Linear handoffs, and reusable tools. No role is active by default.

Start with the [goal and concepts](0-concepts/index.md). The [development cycle](development-cycle.md) records the current work route and return questions for the upward pass. The [module catalog](core-modules.md) lists accepted foundational modules and their dependencies.

English is the single documentation language. Documents use filenames without a language suffix; update related pages together when a rule or contract changes.

| Topic | Active document | Supporting documents |
|---|---|---|
| Concepts and goal | [Concept map](0-concepts/index.md) | [Development cycle and progress](development-cycle.md) |
| Mesh / App | [Model](1-mesh-app/model.md) | [Requirements on lower levels](1-mesh-app/lower-level-requirements.md), [revision history](1-mesh-app/history.md) |
| Gecko / Inventory (D2) | [Gecko runtime model](2-gecko-inventory/model.md), [Inventory contract](../docs-modules/inventory/spec/model.md) | [Inventory documentation](../docs-modules/inventory/README.md), [D2 decision status](../docs-modules/inventory/spec/status.md) |
| Block / Anchor / Director | [Model](3-block-anchor/model.md) | — |
| Line / Point / Edge / View | [Model](4-line-point-edge-view/model.md) | — |
| Foundational modules | [Catalog](core-modules.md) | [Operation module](../docs-modules/operation/README.md), [Operation code](../crates/operations/README.md), [Semantic subsystem](../docs-modules/semantic/README.md) |
| Semantic streams | [Semantic model](../docs-modules/semantic/spec/model.md) | [Parallel plan and decision register](../docs-modules/semantic/spec/status.md), [proposed zone entry experiment](../docs-modules/semantic/scenario.md) |

Each topic's `model.md` contains its active rules. The Gecko runtime model describes how Gecko uses the separately versioned Inventory subsystem. Inventory, Operation and Semantic each maintain their own model and decision register. Consumer documents link to the relevant contracts and record their own requirements. The [development cycle](development-cycle.md) tracks work across the project.

The [temporary Mesh / App plan](1-mesh-app/archive/work-plan.md) and [October 22, 2026 review](1-mesh-app/archive/review-2026-10-22.md) are historical materials from an earlier stage. Their status does not imply completion of the current cycle.

To validate local Markdown links and section anchors in both `docs/` and `docs-modules/`, run `python3 docs/check_links.py` from the repository root.
