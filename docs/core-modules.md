# Gecko Foundational Modules

Updated December 18, 2026 · dependency and work catalog for foundational modules

[Documentation](README.md) · [Development cycle](development-cycle.md) · [Mesh / App](1-mesh-app/model.md) · [Gecko / Inventory](2-gecko-inventory/model.md)

This catalog lists modules with their own contracts used by several domain areas of the project. It shows dependency direction and work status. Each module owns its contract and can evolve independently of process, service and repository boundaries. A module is added after its boundary has been agreed.

| ID | Module | Responsibility and active contract | Dependencies on other foundational modules | Consumers | Status and next outcome |
|---|---|---|---|---|---|
| CORE-OP | **Operation** | Request acceptance, execution identity, reports and progress, safe retries, cancellation, preservation of operation records, and resuming observation. [Module contract](../docs-modules/operation/spec/model.md) | No agreed dependencies | Gecko runtime; [Inventory](../docs-modules/inventory/spec/model.md#1-inventory-reconnaissance-and-inspection) Inspection runs; App operations | Boundary and first experiment accepted at the model level; Start, Get, and Observe are implemented in memory in [`crates/operations`](../crates/operations/README.md), and a minimal Zenoh adapter is in [`crates/operations-zenoh`](../crates/operations-zenoh/README.md) (merged with PR #3). Durable storage and Cancel are not built. Next outcome: the manual Zenoh experiment (GKO-68) on the interactive [lab stand](../tools/operations-lab/README.md) |
| CORE-SEM | **Semantic** | Shared language for observations, relations and derived claims over time. [Module model](../docs-modules/semantic/spec/model.md) | No agreed dependencies | Points producing or consuming semantic streams, Apps exposing them, Gecko discovery and applicable Block contracts | Boundary accepted at the model level. Next step is to review the [first scenario](../docs-modules/semantic/scenario.md) and select a minimum vocabulary. No implementation yet. |

Dependencies point **from the consumer to the foundational module**. The Gecko runtime depends on [Inventory](../docs-modules/inventory/README.md), and Inventory and Mesh / App depend on Operation. Inventory's contract is owned by the domain subsystem.

## CORE-OP: Boundary and Work

**Accepted:** implement the Operation module within this project. [ROS 2 Actions](https://design.ros2.org/articles/actions.html) and [Google Long-running Operations](https://google.aip.dev/151) are direct architectural references; ROS 2 does not become a project dependency. Similar interfaces do not replace Gecko's agreed rules for retries, preserving operation records, and unknown outcomes.

The module provides a common execution lifecycle and access to reports. Domain executors define inputs, results, blockers, and actual actions. See the [Inventory execution boundary](../docs-modules/inventory/spec/model.md#1-inventory-reconnaissance-and-inspection) and [Mesh / App's Operation profile](1-mesh-app/model.md#82-requirements-on-operation-and-app-specific-use).

Operation owns its [common contract](../docs-modules/operation/spec/model.md) and [decision register](../docs-modules/operation/spec/status.md). Mesh / App and Gecko / Inventory supply consumer requirements and domain integrations. Their documents reference the module instead of defining its internal design. The ownership correction was recorded on November 1, 2026.

Work on the module can begin independently of completing D2. The [first experiment](../docs-modules/operation/spec/model.md#31-agreed-first-experiment-010) validates Start/Get/Observe through minimal Zenoh with a test executor, including late observation, safe retry, and uncertainty. Cancellation follows in `0.2.0`; preserved records and recovery after restart follow in `0.3.0`. Integration with Inspection, App, and domain storage is validated as their contracts become available. Separate CORE-OP work does not declare the entire upward pass of the [cycle](development-cycle.md) complete.

## CORE-SEM: Boundary and Work

[Semantic](../docs-modules/semantic/README.md) owns the language of claims about the observed world. Its [consumer requirements](1-mesh-app/lower-level-requirements.md#semantic) apply where an App selects semantic results. Points and Edges retain processing and transfer responsibilities.

The [parallel plan](../docs-modules/semantic/spec/status.md) starts with a symbolic scenario and an independent experiment. It tracks integration separately from the first contract and reserves hybrid representations and JEPA for research. The current D2 Inventory work continues independently.

## Other candidates

Further foundational modules, their dependencies, and development order are added here after their boundaries are agreed. Candidates from the [Gecko / Inventory plan](../docs-modules/inventory/spec/status.md#6-documents-and-future-delegation) are not yet approved modules.
