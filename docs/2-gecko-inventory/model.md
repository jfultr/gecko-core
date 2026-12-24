# Gecko Runtime

Gecko runtime model revision 0.42 · December 24, 2026

[Glossary](../0-concepts/index.md) · [Mesh / App](../1-mesh-app/model.md) · [Inventory](../../docs-modules/inventory/README.md) · [D2 plan](../../docs-modules/inventory/spec/status.md) · [Line / Point / Edge / View](../4-line-point-edge-view/model.md) · [Block / Anchor / Director](../3-block-anchor/model.md)

## 1. Gecko

The user starts Gecko runtime instances on available machines and platforms. Gecko exposes Inventory, Capabilities, processing implementations, and connected services through its instance API. Gecko manages its local Lines and can run without any Blocks. [Blocks participate independently in the Mesh](../1-mesh-app/model.md#21-mesh-model). Multiple Gecko instances can use the same Block, and Blocks can interact directly. Connecting to a provider leaves its lifecycle owner unchanged. Supported connection checks provide bandwidth and latency measurements.

“The Gecko project” refers to the whole system, while “a Gecko instance” refers to a particular runtime. A machine provides the environment for Gecko. This document does not constrain the number of instances on one machine.

### 1.1. Lightweight Gecko Core

**Accepted at the model level.** Gecko Core is the minimal management part of a Gecko instance. It must install, start, and serve the instance management API on a supported host even when the host cannot run any App. Its installation and startup must be independent of processing frameworks and libraries such as GStreamer, CUDA, TensorRT, DeepStream, and OpenVINO.

Each implementation of a Line, Block provider, or [Inspection](../../docs-modules/inventory/spec/model.md#3-purpose-and-invocation-form) requires its processing dependencies in its own execution environment. When a dependency is missing, Gecko Core must remain available, report the limitation for the affected work, and continue to support unrelated work.

**Open questions.** Which [proposed responsibilities](#13-preliminary-gecko-core-composition) belong in Core? Which components ship together? How does Core communicate with the components it manages?

### 1.2. Docker for Processing Components

**Accepted at the model level for 1.0.0.** Gecko delivers the processing components it manages exclusively as Docker images and runs them only in Docker containers. This applies to processing code used by Lines, managed Block providers, and Inspections. Gecko Core may run natively. Gecko places no packaging requirements on [external services it only consumes](../1-mesh-app/model.md#34-execution-boundaries).

Each implementation supplies its processing libraries in its image and declares its host requirements. Gecko checks host compatibility, including architecture, hardware, and drivers where applicable. For example, a host installation of TensorRT neither replaces the image's TensorRT nor forms a prerequisite for it. A single execution path avoids maintaining a second set of dependency checks for native installations.

Gecko prepares images on request. Discovering a GPU alone never triggers an image download. If Docker is unavailable, Core reports the limitation for affected work and keeps the management API available.

**Open questions.** Image distribution, versioning and cleanup remain open.

#### 1.2.1. Line Image and Container

**Accepted at the model level for 1.0.0.** Start with one prebuilt Docker image for Lines. Each running Line has its own [Cell](#122-cell) created from that image. All Points of the Line run together in its [dedicated process](../4-line-point-edge-view/model.md#4-process-and-concrete-line-execution). Two running Lines therefore use the same image and two containers.

Each Point implementation specifies its library dependencies during development. The image maintainers select the Point and Edge implementations and check their dependencies together when building and testing the image. The image includes the Line runtime and the libraries for all bundled implementations. Each Line configuration selects which implementations to use. Gecko neither builds a custom image for a Line nor resolves library versions at startup.

A manifest published alongside the image lists the bundled Point and Edge implementations and their host requirements. The Planner and Gecko can check the selected implementations before downloading the image. Gecko reports any missing implementation as a blocker for that composition. Even when all implementations are present, [connection compatibility](../4-line-point-edge-view/model.md#2-edges-supported-processing-connections), host support, resources and Anchor readiness require separate checks. The manifest format remains open.

#### 1.2.2. Cell

**Accepted at the model level for 1.0.0.** A Cell is a processing environment that Gecko Core can start on request before an App, Line or Block exists. Each Cell runs in one Docker container. Core manages the container and grants access to resources. The Cell loads processing libraries, exercises the devices it can access and reports results. Core can report a container startup failure even if the Cell never responds.

**Before assignment.** A Cell can check GPU access, run a Point implementation on sample inputs, measure its performance and test a candidate Line configuration. A Point test exercises the implementation without creating an independently managed Point. When a Cell performs technical work for an Inspection, [Inventory](../../docs-modules/inventory/spec/model.md#1-inventory-reconnaissance-and-inspection) still owns the Inspection strategy and interprets the results.

**Specialization.** Gecko can dedicate the Cell to one Line or to one supported managed [Block provider](../3-block-anchor/model.md#12-optional-preparation-and-startup-management). The Cell keeps that assignment for the rest of its lifetime. A Line and its Block provider use separate environments. The Cell supplies the execution environment while the Line or provider retains its own identity and contract.

**From test to operation.** Gecko must support running the tested Line configuration in the very same Cell without recreating its container. For example, a user can benchmark a detector, tune the pipeline and select that configuration for an App. Before operational execution, Gecko still requires [fresh readiness checks](../1-mesh-app/model.md#63-app-readiness-readiness-profile-in-the-operation-protocol) and [Activation](../1-mesh-app/model.md#64-activation-permission-for-operational-execution). The implementation may retain a prepared pipeline, loaded models and GPU allocations when their resource contracts allow it. Container continuity alone guarantees none of these.

**Open questions.** Define the Core–Cell control protocol, resource retention and cleanup, and supported provider and Inspection implementations. Whether a [Director](../3-block-anchor/model.md#14-director) needs a separate execution environment remains open at D4.

### 1.3. Preliminary Gecko Core Composition

**Proposal for discussion.** The following nine areas describe what Gecko Core could provide. Their final scope, module boundaries, and packaging remain open.

| Area | Proposed responsibility |
|---|---|
| Identity | Identify the Gecko instance. |
| Communication | Connect the instance to the Mesh through Zenoh. |
| API | Expose the instance management interface. |
| Inventory | Provide environment information and coordinate checks through the [Inventory subsystem](#3-inventory-reconnaissance-and-inspection). |
| Configuration | Store instance settings and state. |
| Process Management | Manage executors and containers. |
| Resource Management | Control access to resources. |
| App Management | Manage the [local App lifecycle](../1-mesh-app/model.md#41-app-responsibilities). |
| Diagnostics | Report Core's own status, errors, and logs. |

[Inventory](../../docs-modules/inventory/spec/model.md#1-inventory-reconnaissance-and-inspection) retains its own contract and versioning. [Operation](../core-modules.md#core-op-boundary-and-work) remains a separate foundational dependency.

### 1.4. Gecko Restart and Node Presence

**Accepted at the model level for 1.0.0.**

- Docker handles Gecko restarts through the restart policy of the Gecko container.
- Each Gecko node (one runtime instance) uses a single Zenoh session and declares a Zenoh liveliness token for the node on that session.

All other startup and shutdown decisions remain open.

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

## 4. Processing Stream Discovery and Access

Gecko exposes descriptions of the processing interfaces that Lines make available. For a selected [App result](../1-mesh-app/model.md#65-using-and-changing-a-composition), a client must be able to identify its source, declared type, supported representations and access conditions. For a semantic stream this includes the applicable [Semantic contract](../../docs-modules/semantic/spec/model.md). Gecko provides access through participant contracts and reports unsupported connections or unavailable dependencies.

Inventory can describe a camera and its acquisition modes. Observations of people produced from that camera belong to the App's processing streams. They do not become Inventory Subject Records. A declared output alone gives no assurance that a running producer is delivering data.

This responsibility leaves stream processing with Points. Gecko Core need not carry every payload or combine results across Apps. Addressing, schema discovery, runtime availability reporting and reconnection behavior remain open for the [processing interfaces](../4-line-point-edge-view/model.md) and [Semantic integration](../../docs-modules/semantic/spec/status.md#progress).
