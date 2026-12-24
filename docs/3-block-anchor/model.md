# Block / Anchor / Director

Version 0.10 · December 24, 2026

[Glossary](../0-concepts/index.md) · [Mesh / App](../1-mesh-app/model.md) · [Gecko / Inventory](../2-gecko-inventory/model.md) · [Line / Point / Edge / View](../4-line-point-edge-view/model.md)

## 1. Blocks in the Mesh

**Accepted at the model level.** A Block is an independent [Mesh participant](../1-mesh-app/model.md#21-mesh-model) that provides a service under a domain contract. [Lines](../4-line-point-edge-view/model.md#1-a-line-and-its-points) prioritize efficient stream processing. Blocks prioritize flexible composition. Several Gecko instances can use the same Block, and Blocks can call each other directly without routing the work through a Line or a Gecko instance.

| Block type | Responsibility | Examples |
|---|---|---|
| **Processing Block** | Perform a computation on supplied inputs. | Object detection, embedding generation, LLM or VLM inference |
| **System Block** | Provide infrastructure used by other components. | Rolling video storage, semantic storage, a cache |

For example, a Processing Block can request a video segment by camera and time directly from a System Block and analyze it after the source Line has stopped. The storage contract determines which segments are still available. Both types use the common Mesh communication foundation, Zenoh. A provider may expose its own protocol through an adapter.

Block type and Mesh membership leave provider startup, ownership, and cleanup unchanged. A System Block can be an externally managed service. A Gecko instance can run Lines with no Block dependencies. The [1.0.0 App scope](../1-mesh-app/model.md#33-dependency-graph) remains local to one Gecko.

**Line dependencies.** An Anchor describes a Line’s dependency on a provider of a Block contract. A running service, container, or Gecko-native implementation becomes a connected provider once Gecko validates the contract. An open port alone is insufficient.

A Block’s contract describes available operations, inputs and results, request/response correlation, errors, and available diagnostics. For inference, it must expose models and versions, their inputs and outputs, invocation rules, and handling of overload or timeout. The exact contract format will be selected separately.

```text
Line front_camera ── Anchor detector ──→ Block inference
Line back_camera  ── Anchor detector ──→ Block inference

Anchor detector:
  required contract: inference
  required capability: selected model and version
  readiness: service reachable, contract compatible, model ready
  behavior when unavailable: explicitly selected Line policy
```

Each Line has its own Inference Point that prepares requests and receives responses. A Point uses a Block through the Line’s declared Anchor; configuration shows which Points use that dependency. The Anchor itself is not a transport: calls are implemented by a contract client or adapter. A Line can have several Anchors, and several Lines can have Anchors referencing one Block.

A Block provider binding is saved explicitly: service name, contract and version, address or built-in binding, and a supported connection implementation. The App composition mechanism may propose it, or the user may specify it. For a third-party service such as Triton, an adapter translates its interface into a Gecko contract, checks compatibility, and discovers available capabilities. A service built for Gecko can implement the contract directly. A process, container, or open port does not replace this validation.

A supported way to fulfill the contract is mandatory. An external service can use its own protocol through an adapter. Discovered service declarations participate in proposed App compositions; Anchor bindings are recorded in the selected composition rather than created merely by discovery.

Restarting a Line does not by itself restart a shared Block. A Block failure can affect all dependent Lines; each Line’s reaction is defined by its Anchors. Declared Blocks and Anchors remain in the App when a service is unavailable. Contract compatibility, service availability, and readiness of the required capability are displayed separately. An Anchor does not imply exclusive ownership of a Block.

### 1.1. An Available Provider and the Ability to Prepare One

A Block contract does not require a particular CPU, GPU, or container. Those requirements belong to the provider implementation. A node distinguishes a running contract provider from a known implementation it can prepare. Suitable hardware alone implies neither a ready Block nor the ability to start one automatically.

| State | Condition | Representation in an App Option |
|---|---|---|
| Available now | The provider is connected, the contract is compatible, and the required capability is ready | Can be used after Anchor validation |
| Can be prepared | The implementation, its requirements, and a supported preparation mechanism are known | Requires preparation with visible steps and results |
| Requires external preparation | A provider is needed, but Gecko cannot prepare it | The dependency is unsatisfied; the missing condition is explained |

An implementation can report its backend, Devices in use, location, and reasons for not being ready. This information exposes the provider’s hardware dependency without making it part of the Block contract. Unknown hardware information about an external service is marked unknown; Gecko does not infer it from a service name or a local GPU.

### 1.2. Optional Preparation and Startup Management

Service preparation is an optional Gecko capability, separate from a Block’s contract and App composition. Connecting an existing service does not require it. App composition must account for any preparation a known provider needs. The table describes general execution options. For 1.0.0 the [Gecko packaging rules](../2-gecko-inventory/model.md#12-docker-for-processing-components) require Docker for processing components Gecko manages and leave the packaging of external services to their owners.

Gecko can dedicate a [Cell](../2-gecko-inventory/model.md#122-cell) to a supported managed provider. For example, a Cell used to benchmark inference can host the provider for an inference Block. Gecko still validates the service contract and model readiness. External providers need no Cell.

| Provider Execution Mechanism | Gecko’s Responsibility |
|---|---|
| An already running external service | Connect and validate the contract and readiness; process management is not assumed |
| A separate program or script | Use a known preparation and startup mechanism, then validate the result |
| A container | Call a supported container runtime or external manager, then validate the service |
| Gecko-native | Create a built-in service through the same contract; execution inside the Gecko process or in a separate process is implementation-defined |

A supported implementation describes requirements, installation, parameters and artifacts (including models), startup, readiness checks, logs, shutdown, and cleanup of created resources. Calling a script is not itself confirmation that a Block is ready. Gecko reports preparation steps, errors, and required actions in service terms. A limited set of known implementations with described lifecycles is preferred for the first version; arbitrary scripts and containers are not automatically supported.

An App saves the selected provider and, where needed, its preparation parameters. Deployment does not become part of the domain contract. Gecko does not have to implement its own container runtime, universal orchestrator, migration, or load balancing. A built-in provider shares resources and the failure risk of the Gecko process; that execution mechanism does not provide process isolation for the Block.

A created provider records its lifecycle owner and dependent consumers. Stopping an App does not automatically stop a shared Block. Reuse, shutdown, and cleanup rules must account for other Apps and Lines; a preparation failure must not delete an external service Gecko does not own.

### 1.3. Semantic Results from Providers

When a Line depends on a Block to produce or interpret [semantic results](../../docs-modules/semantic/spec/model.md), the Block contract describes the result type, its meaning and its correlation with the input. The Anchor states which capabilities and compatible versions the Line requires. A reachable provider may still lack the required result type.

For example, a provider might return boxes in resized image coordinates. The consuming Point needs the coordinate convention and source frame reference to publish observations in the original frame. The contract must make clear who performs that conversion. A provider can also return a semantic result directly. In both cases the [Point](../4-line-point-edge-view/model.md#11-point-contract-data-control-view-and-trace) declares what it publishes.

This boundary allows a local rule Point to derive events without a Block. Specific provider profiles, compatibility checks and error mappings remain open. The [research directions](../../docs-modules/semantic/spec/model.md#4-scope-and-research) introduce no required inference backend.

### 1.4. Director

**Accepted role.** A Director implements application behavior. It reacts to events, makes domain decisions and coordinates work involving Lines and Blocks. For example, after a Line reports a possible incident, a Director can select a time interval, request footage from a System Block, ask a Processing Block to analyze it and decide whether to raise an alert.

The Director determines what the application should do in response to the incident. The [Planner and App Coordinator](../1-mesh-app/model.md#41-app-responsibilities) retain their responsibilities for composition and lifecycle operations. The role alone grants no management permissions. D4 will determine the Director contract, execution model and relationship to Blocks.

## 2. Vocabulary Changes

### From Version 0.9 to 0.10

A Cell can host a managed provider. The Block contract and provider ownership rules remain unchanged.

### From Version 0.8 to 0.9

The model now covers direct interaction between independent Blocks in addition to Line dependencies. Processing and System classify the service provided. Director names the role that applies domain logic. The existing provider lifecycle and Line Anchor rules still apply.

### From Version 0.4 to 0.5

| Previously | Now |
|---|---|
| Block contract, provider, and startup are insufficiently separated | The contract defines a service capability; hardware requirements and preparation belong to the provider implementation |
| Service connection and startup are described generally | Available Blocks, providers that can be prepared, and external preparation are distinguished; external, program, container, and Gecko-native execution options are described |

### From Version 0.2 to 0.3

| Previously | Now |
|---|---|
| A managed Block must have one dedicated process | Block execution is implementation-defined; startup management is separate from the contract |
| Service dependencies have no term of their own | An Anchor explicitly describes a Line’s dependency on a Block, its requirements, and operating conditions |
| External service connection has no explicit contract validation | A Block is connected explicitly through a direct contract implementation or adapter |

## 3. Open Questions

**Deferred to D4**

- **Anchor scope.** How should a Block or Director declare a dependency on a Block? Decide whether to generalize Anchor beyond Lines. Direct interaction between Blocks is already accepted.
- **Artifact (concept only).** A selected frame, clip or other result could remain available for later analysis after the Line releases its streaming buffers. Decide whether this needs a distinct entity, how a consumer references it, who retains and releases the data, and what happens when it expires.
- **Director.** Define its inputs, actions, execution and failure handling. Decide whether a Director runs as a Block or takes another form.

**Provider and Line contracts**

- The first Block domain contract (inference), its direct implementations, and the Triton adapter.
- Anchor format, binding of Points that use Anchors, and concrete policies for service unavailability or lack of readiness.
- Shared Block ownership, access by multiple Apps, control permissions, and supported service startup mechanisms.
- Known service preparation mechanisms, model and artifact acquisition, progress, cleanup after failures, and process selection for Gecko-native providers.
