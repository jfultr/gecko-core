# Semantic

Semantic (CORE-SEM) is Gecko's foundational subsystem for a shared language of observations and derived claims about the world. A Point can publish a typed semantic stream, and another Point can consume it to infer events. Agents and programs can read the same results through an App.

**December 18, 2026.** The subsystem boundary and parallel design work are accepted at the model level. The first contract, encoding and experiment remain open. There is no implementation or validation evidence yet.

| Document | Use |
|---|---|
| [Model](spec/model.md) | Accepted scope, meaning of a stream and ownership across D0–D4 |
| [Decision register and parallel plan](spec/status.md) | Decisions, dependencies, next step and completion criteria |
| [Proposed first scenario](scenario.md) | Follow one track across a zone boundary and test what a consumer can conclude |

The [foundational module catalog](../../docs/core-modules.md) records dependencies. The [development cycle](../../docs/development-cycle.md) tracks integration with Gecko. Semantic can progress alongside Inventory without changing the current D2 milestone.
