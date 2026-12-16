# Gecko Runtime

Gecko runtime model revision 0.35 · December 16, 2026

[Glossary](../0-concepts/index.md) · [Mesh / App](../1-mesh-app/model.md) · [Inventory](../../docs-modules/inventory/README.md) · [D2 plan](../../docs-modules/inventory/spec/status.md) · [Line / Point / Edge / View](../4-line-point-edge-view/model.md) · [Block / Anchor](../3-block-anchor/model.md)

## 1. Gecko

The user starts Gecko runtime instances on available machines and platforms. Gecko exposes Inventory, Capabilities, processing implementations, and connected services through its instance API. Gecko instances that can reach one another form a Mesh. Supported connection checks provide bandwidth and latency measurements.

“The Gecko project” refers to the whole system, while “a Gecko instance” refers to a particular runtime. A machine provides the environment for Gecko. This document does not constrain the number of instances on one machine.

### 1.1. Lightweight Gecko Core

**Accepted at the model level.** Gecko Core is the minimal management part of a Gecko instance. It must install, start, and serve the instance management API on a supported host even when the host cannot run any App. Its installation and startup must be independent of processing frameworks and libraries such as GStreamer, CUDA, TensorRT, DeepStream, and OpenVINO.

Each implementation of a Line, Block provider, or [Inspection](../../docs-modules/inventory/spec/model.md#3-purpose-and-invocation-form) requires its processing dependencies in its own execution environment. When a dependency is missing, Gecko Core must remain available, report the limitation for the affected work, and continue to support unrelated work.

**Open questions.** Which components ship with Gecko Core? How are execution environments supplied, prepared, shared, and isolated? Where are the process boundaries, how does Gecko Core communicate with the components it manages, and what role, if any, should Docker play in running those components or Gecko Core itself?

## 2. Capabilities and Execution Requirements

**Gecko advertises Capabilities.** A Capability describes an execution possibility in a particular Gecko's environment, considering hardware, software, and access conditions. Points describe the local Capability requirements of their selected implementations. Placement validation considers the Line's requirements together with those of its Points and internal Edges. When Gecko prepares a Block provider, it checks the provider's implementation requirements at its execution location. Anchors describe a Line's domain requirements for a Block.

```text
Gecko jetson-01 advertises Capabilities: camera, gstreamer, tensorrt
Gecko desktop-01 advertises Capabilities: ui.slider, ui.video_view
Gecko jetson-01 exposes Inspections: device discovery, camera check, inference test

Inference Point requires: a supported inference backend
Line camera_front requires: Capabilities for all its Points
```

Requirements belong to a particular implementation. An Inference Point with a local model and an Inference Point using a Block through an Anchor may have different local requirements. A remote Block does not turn its GPU into a local Capability of another Gecko instance.

Capability and current resource availability are distinct: having TensorRT does not confirm free GPU memory, and having a camera does not confirm access at launch. Resources, Anchor conditions, and Edge support are checked separately.

Hardware is described in the [Devices section](../0-concepts/index.md#4-devices).

### 2.1. Capability and Inspection

**Accepted:** Gecko advertises Capabilities using applicable public subject information. An available [Inspection](../../docs-modules/inventory/spec/model.md#3-purpose-and-invocation-form) indicates that the check can be requested. Its results can confirm or refute Capability availability under the check's conditions. Several Inspections can contribute evidence for one Capability, and one Inspection can return results relevant to several Capabilities or other diagnostic results. A run's completion alone provides no Capability or App readiness guarantee.

Capability identifiers, descriptions, evidence references, freshness, and rules for publication, revision, or withdrawal remain open. These are developed with the entity, public-information, and client contracts in D2; the terminology decision does not define a new foundational module. Lowercase “capability” also retains its ordinary meaning in Point, Block, control/view/trace, and UI contracts; those uses do not automatically denote an environment Capability.

### 2.2. Reconnaissance and Manual Configuration

**Accepted:** Points and Blocks can be created and configured independently of reconnaissance. Creation does not require an Inspection invocation, completion of preliminary checks, or positive Capability evidence. The user can supply source and implementation parameters manually. Reconnaissance simplifies and accelerates this process by exposing discovered sources and available environment information for selection and parameter reuse.

A discovered camera is visible to the client and provides quick access to configuring a camera Point from the available source parameters. Discovery alone does not create a configured Point. If the camera is not discovered, the user can configure its source manually, for example with an RTSP address. Hardware and processing-backend information similarly helps configure Points and Blocks; limited discovery coverage does not limit which configurations the user can create.

An absent public record does not by itself establish that a Device or Capability is absent or unusable. A negative check result, an unavailable check, and incomplete information must not become a general prohibition on creating Points or Blocks.

Creation and configuration are distinct from execution at a selected location. The selected implementation's execution requirements still apply: an unsupported CPU architecture or an unavailable required backend may prevent execution there without prohibiting creation of the Point or Block. The timing of validation, evidence required for launch, and treatment of unknown compatibility remain open in the corresponding placement, preparation, and execution contracts. This decision does not require a universal blocking/non-blocking classification of Capabilities.

## 3. Inventory, Reconnaissance, and Inspection

Gecko depends on a compatible Inventory contract. It exposes Inventory through the instance API and supplies the execution environment, resource access, and technical adapters.

- [Inventory subsystem and execution responsibilities](../../docs-modules/inventory/spec/model.md#1-inventory-reconnaissance-and-inspection)
- [Public Inventory actions and state](../../docs-modules/inventory/spec/model.md#2-public-inventory-contract)
- [Current Inspection work and late client observation](../../docs-modules/inventory/spec/model.md#6-preliminary-inspections-and-check-chains)
- [Inspection addressing and observation in Gecko's Zenoh API](../../docs-modules/inventory/spec/model.md#8-inspection-in-geckos-zenoh-api)
- [Scenario, D2 decision status, history, and research](../../docs-modules/inventory/README.md)
