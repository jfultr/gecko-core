# Semantic model

Document revision 0.1 · December 18, 2026

[Overview](../README.md) · [Decisions and plan](status.md) · [Example scenario](../scenario.md)

## 1. Accepted boundary

Semantic owns the formal language for expressing and interpreting claims about the observed world. Its goal is to let an algorithm evaluate a condition and an agent inspect the evidence using the same stream. This boundary is accepted at the model level. The [decision register](status.md) tracks the rules still needed for an executable contract.

A **semantic stream** carries typed assertions over time. An assertion expresses what a producer reports about a subject, such as an observation, a relation between entities or a derived event. The language must allow a consumer to distinguish what was observed from what was inferred. A model's proposed identity for a track can change as evidence arrives.

Semantic streams can serve as both processing inputs and outputs. For example, a Point can consume track observations and emit zone entries. Another Point can consume those entries without decoding video. A log can record these streams. Consumers may also build a graph or a current state from them. Storage, a global ordering of all streams and a shared world database are outside the accepted boundary.

## 2. What the language must describe

The language needs rules for constructing valid expressions, checking their types and interpreting them over time. These rules must be independent of text or binary encoding. Domain vocabularies supply terms such as track, door or sound. The following questions guide the first contract and leave field names and syntax open.

| Area | Question a consumer should be able to answer |
|---|---|
| Types, entities and references | Does track 17 identify the same subject across two cameras or two runs? |
| Time and correlation | Which frame or interval does a late identification describe? When did the producer report it? |
| Observations, relations and events | Did a detector report a box, a tracker associate it with a track, or a rule infer an entry? |
| Provenance and uncertainty | Which observations support the conclusion? What does the producer's score mean? |
| Changes to prior claims | If an identity match changes, which earlier claim and which derived results are affected? |
| Extension and compatibility | Can a reader interpret a new predicate or a changed definition of an existing one? |

The distinction between missing evidence and evidence of absence matters across these areas. A gap in camera observations alone cannot establish that a person left a room. The treatment of gaps, corrections and incomplete knowledge is open under [S2–S4](status.md#progress).

## 3. Responsibilities across Gecko

| Owner | Responsibility |
|---|---|
| [D0 · Concepts](../../../docs/0-concepts/index.md#14-semantic-streams) | State the goal of continuously translating sensor input into machine-interpretable results. |
| [D1 · App](../../../docs/1-mesh-app/model.md#65-using-and-changing-a-composition) | Select the results of a task and compose processing when several streams must be combined. |
| [D2 · Gecko runtime](../../../docs/2-gecko-inventory/model.md#4-processing-stream-discovery-and-access) | Make exposed stream descriptions and access conditions discoverable and provide access through participant contracts. |
| [D3 · Point, Line and Edge](../../../docs/4-line-point-edge-view/model.md#11-point-contract-data-control-view-and-trace) | Declare typed processing interfaces, expose selected ones across a Line boundary and connect compatible endpoints. |
| [D4 · Block / Anchor / Director](../../../docs/3-block-anchor/model.md#13-semantic-results-from-providers) | Describe provider results and the conditions a Line needs to interpret them. |

Semantic owns the common language. A producer owns the algorithm and its domain claims. Edge contracts govern transfer. [Operation](../../operation/README.md) reports execution progress and outcomes. [Inventory](../../inventory/README.md) describes the environment and inspections. For example, camera availability, completion of inference and a person's entry into a zone answer three different questions. Only the last is a claim about the scene.

## 4. Scope and research

The local Gecko 1.0.0 scenario can use a limited vocabulary if selected during the [development cycle](../../../docs/development-cycle.md). Acceptance of this boundary leaves the first product scenario, module release scheme, transport, serialization, storage and rule or query languages open. The subsystem requires no dedicated process or model backend.

**Research direction.** A hybrid representation could associate a symbolic claim with a learned embedding. A future experiment could compare episodes whose actions have no agreed label, or use a JEPA predictor to propose a future event. It would need to specify model and version, compatible representation spaces, comparison operations and how a prediction is distinguished from later evidence. Prediction error alone does not identify an event. [S7](status.md#progress) keeps these questions separate from the first symbolic experiment.
