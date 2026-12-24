# Gecko — Concept Map

Version 0.16 · December 24, 2026

This document establishes a shared vocabulary for designing the first versions of Gecko. An App defines a shared experience for working on a task, from available capabilities to a verifiable result. The other concepts describe processing, its execution, supported connections, and dependencies on shared services. API formats, configuration formats, and concrete implementation mechanisms will be chosen separately.

The sources are the conversations [“Gecko and Kubernetes Comparison”](https://chatgpt.com/g/g-p-6a1ac79a34548191ac02427895e5a00f/c/6ac20d5b-1eb4-83eb-8543-d13148c2f8e1), [“Pipeline Architecture”](https://chatgpt.com/c/6ac273bd-a1c0-83eb-8759-4d3000c859d8), and subsequent vocabulary refinements in this chat. A Line defines a concrete execution unit; a Point denotes a logical group within a Line; a Block is defined by a domain contract, and an Anchor explicitly describes a Line’s dependency on its provider. A Device denotes the hardware on which selected implementations execute.

**Status:** an agreed working framework for design. It does not describe implemented capabilities. Capability discovery, automatic connection checks, proposed App compositions, and preparation of known services are part of the target UX. Version 1.0.0 targets a complete local workflow on one Gecko; 2.0.0 outlines cooperation across multiple Gecko instances; 3.0.0 outlines a dynamic Mesh and product operation, including a persistent Observer. Migration, load balancing, and seamless failover remain future design directions rather than current guarantees.

The Mesh exchanges facts and capabilities without centralized management and exposes available facts during discovery. Pub/sub is an architectural foundation; the broker's role and minimum requirements are defined at Mesh level. Init and Postinit describe discovery without a mandatory complete-collection boundary; Build prepares a selected revision, and Activation separately permits operational execution. App denotes the composition, not a stage. Placement options, responsibility distribution, and open questions are defined in [Mesh / App](../1-mesh-app/model.md). The Planner is an external App construction system; in the first version, the Gecko that created an App performs App Authority and Coordinator responsibilities for operations requiring coordination. Update and message delivery mechanisms belong to the broker; domain contracts belong to the relevant Gecko layers.

Gecko exposes [Inventory](../../docs-modules/inventory/README.md) and advertises Capabilities from applicable information. An App defines a shared experience for evaluating a task using Mesh capabilities regardless of interaction mechanism. Lines define execution boundaries. Points declare data, control, view and trace interfaces. Edges define supported connections. Blocks have domain contracts, and Anchors describe Line dependencies on their providers. Provider preparation is a separate optional capability that leaves the Block contract unchanged. Views present an App to users.

**Related documents:**

1. [Mesh / App](../1-mesh-app/model.md)
2. [Gecko runtime](../2-gecko-inventory/model.md) / [Inventory](../../docs-modules/inventory/README.md)
3. [Line / Point / Edge / View](../4-line-point-edge-view/model.md)
4. [Block / Anchor / Director](../3-block-anchor/model.md)
5. [Semantic](../../docs-modules/semantic/README.md)

## 1. Core Idea

Gecko aims to continuously translate video, audio and other sensor streams into a [formal language describing the observed world](#14-semantic-streams). An agent can explain an event and an algorithm can detect it using the same evidence. The development goal in [§1.2](#12-development-cycle) measures how quickly a user can turn such a task into verified functionality.

The user starts [Gecko runtime](../2-gecko-inventory/model.md) instances on available machines and platforms. Gecko exposes Inventory, Capabilities, known processing implementations, and connected services. Gecko instances and Blocks participate independently in the Mesh. Supported connection checks provide bandwidth and latency measurements.

For a task, an external Planner builds processing compositions and placements using Mesh facts and Gecko APIs. An App combines a composition description with the interaction available to its user: discover capabilities, assemble or select an option, validate it, start it, observe results, and change processing. The selected option has an explicit configuration of Lines, supported connections, dependencies on Blocks, and Views that can be saved. A Line consists of Points and executes in one dedicated process with the Gecko runtime. A Block is defined by a domain contract understood by Gecko; a service satisfying that contract is connected as a Block. An Anchor defines a particular Line’s dependency on that provider. A View presents selected App data, controls, and diagnostics to the user.

```text
App: two-camera monitoring

Camera front → Source Point in Line front_camera
Camera back  → Source Point in Line back_camera

Line front_camera ── Anchor detector ──→ Block inference
Line back_camera  ── Anchor detector ──→ Block inference

Inside front_camera (connections use supported Edges):
Source Point → Inference Point → Tracking Point → Output Point
```

**Lines prioritize efficiency. Blocks prioritize flexibility.** A Line groups Points for efficient stream processing on one Gecko. Blocks can serve multiple Gecko instances and interact directly with one another. A Processing Block performs computation such as inference. A System Block provides infrastructure such as rolling video storage. Either type can have an external or Gecko-managed provider.

A [Director](../3-block-anchor/model.md#14-director) supplies application logic. For example, it can respond to a detection by choosing which footage to retrieve, requesting a closer analysis and deciding whether to alert an operator.

### 1.1. App as a Shared Interaction Experience

**Lowering the threshold for testing an idea is Gecko’s responsibility.** An App defines a shared experience for working on a task regardless of the interaction mechanism. Its user may be an engineer, an agent, or a programmatic consumer. Available capabilities, their usage conditions, actions, and results must have the same meaning for all users; the particular presentation is chosen separately.

Gecko immediately exposes known Devices, Cameras, environment Capabilities, available Inspections, Point, Edge, and Block descriptions, Anchor conditions, and available data representations. An external Planner uses these facts to construct App options; Gecko explains what is ready now, what can be prepared, and what is missing. The presence of a device alone does not promise working processing: compatibility, resources, and dependency readiness are considered.

The user specifies a task, input data, and constraints, receives available options, and evaluates the result. Gecko performs capability discovery and domain checks; the external Planner selects execution options. Technical details remain available for diagnostics and manual control; learning the entire execution structure should not be a prerequisite for the first experiment.

The target cycle is **task and input data → App option → first observable result → change → repeat evaluation → deployment to the operational environment**. Time and the number of required actions from intent to the first verifiable result on real data measure an early part of this experience; feature delivery latency covers the path to verified readiness in the target environment (§1.2). Available models and data limit which hypotheses can be tested; the App makes these limitations explicit.

### 1.2. Development Cycle

**Feature delivery latency** is the elapsed time from a stated need for functionality to that functionality being verified and ready for use in its target environment. It covers discovering capabilities, composing and preparing an App, validating results, iterating on changes, and making the result operational. Time to the first verifiable result is an intermediate measure; the number of required user actions helps explain friction. Frame-processing latency and network latency measure different properties. Concrete measurement boundaries and acceptance criteria are selected for the scenario when implementation evidence is available.

| Implementation version | Scope of the goal |
|---|---|
| **1.0.0** | Reduce feature delivery latency within one Gecko, with a minimal but usable Mesh/App layer. Multiple local Lines and Devices and supported external inputs/services are possible. |
| **2.0.0** | Extend the delivery workflow across multiple cooperating Gecko instances and their devices, with explicitly chosen composition and placement. |
| **3.0.0** | Develop dynamic Mesh participation, App restructuring and product operation, including persistent observation. Detailed mechanisms and guarantees remain open. |

Development follows a **downward requirements pass, then an upward experimental implementation pass**:

1. Start at Mesh / App with the task, version scope, observable behavior and requirements on lower levels. Distinguish current obligations from future directions.
2. Descend through Gecko / Inventory, Line / Point / Edge / View, and Block / Anchor / Director and the supporting mechanisms required by the selected scenario. Each step makes its own responsibilities and requirements more specific, down to concrete contracts: inputs, outputs, lifecycle, errors, dependencies and evidence of success. This is a working route through related concerns, not a claim that every document is a strictly nested execution layer.
3. At the lowest required level, define executable experiments and success criteria, then turn upward. Run real experiments and write real code. Use observed behavior to refine and validate that level's contracts before relying on them at the next level.
4. Ascend through the levels, integrating working parts and updating descriptions, guarantees and limitations from experimental evidence. If an experiment contradicts an assumption, revise the affected contract and requirements and record the resulting return to a lower level.
5. On returning to Mesh / App, resolve its implementation details using the validated lower-level behavior, implement and test the complete local workflow, and evaluate the delivery goal. Further passes address remaining limitations or a later version.

The initial Mesh / App pass fixes scope and required behavior. It does not require every format, storage mechanism, timeout or transport setting to be settled before descending. Those questions are kept in a **separate return list**, refined when development comes back to Mesh / App. Lower levels still define the concrete contracts needed for their own experiments. A design decision, an experiment and an implemented capability have distinct statuses; completion is supported by evidence rather than inferred from a document being written.

The [development progress document](../development-cycle.md) records the current position, downward and upward milestones, evidence, and the separate Mesh / App return list. It is the current plan; earlier architecture discussion plans remain historical context.

### 1.3. Efficient Access to Observations

**Design proposal.** An App can use three complementary mechanisms to answer a question about a video stream. These are design choices within an App. They introduce no new runtime entities or requirements for 1.0.0.

A camera link limits how much video can travel. A vision-language model (VLM) has a separate limit on how much footage it can examine within a time, compute, and context budget. A compact representation can help with both when it also points back to the observations it describes.

| Mechanism | Question | Example |
|---|---|---|
| Semantic compression | What information is worth storing or transmitting for this task? | Send tracks and clip embeddings over a constrained link while retaining recent video locally. |
| Semantic indexing | Where should the consumer look more closely? | Map a query to candidate sources, time ranges, and regions of interest using those tracks and embeddings. |
| Instrumentation | Which available tool can obtain the missing evidence? | Let an agent invoke a detector, tracker, or pose estimator on selected frames and request a clip when the result is ambiguous. |

The index acts as a map of the video. An agent can navigate it through search results without interpreting the encoder’s vectors directly. Keeping both the index and the full archive can increase storage while reducing the amount of video the VLM examines.

**Example.** An engineer asks when a worker dropped a part during a lift. Tracking and embedding Points in a Line produce records linked to the source and time interval. A search returns candidate lifts. The agent requests a closer look at hand and part motion around each candidate, then retrieves short clips for ambiguous cases. A View can show the same intervals and supporting frames to the engineer. If a Line depends on an inference provider, an Anchor describes that dependency under the relevant Block contract.

A missed track can hide a drop. When coverage is poor, the consumer can widen the time range or inspect the source directly. If the footage has expired, the result should distinguish insufficient evidence from a confirmed absence of events.

**Evaluation.** Compare against uniform video sampling on the same labeled recordings. At comparable event recall, measure bytes transferred and stored, video seconds sent to the VLM, and end-to-end latency. Account for the cost of building the index separately from the cost of each query so that one-off and repeated searches can be compared.

### 1.4. Semantic Streams

For example, a camera observes a person outside a zone and later inside it. A tracking Point relates observations over time. A rule Point can consume those observations and emit an entry event. The App can offer the event to a program and the supporting observations to an agent investigating it. A log is one way to record this stream.

The [Semantic subsystem](../../docs-modules/semantic/spec/model.md) defines the shared language for these claims. Its design allows semantic results to feed further processing alongside video, audio and other typed data. Each App selects the results relevant to its task. The first vocabulary and the role of learned representations remain [open design questions](../../docs-modules/semantic/spec/status.md).

## 2. Core Terms

| Term | Definition | Practical Boundary |
|---|---|---|
| **[Gecko](../2-gecko-inventory/model.md)** | A running runtime instance on a particular machine or platform. | Exposes Inventory and Capabilities, manages local Lines, and connects Blocks through contracts. It may support preparation of known services. |
| **[Cell](../2-gecko-inventory/model.md#122-cell)** | A processing environment that can start without an assignment and later specialize. | Can test hardware and Point implementations before an App exists, then host a Line or a supported Block provider. |
| **[Mesh](../1-mesh-app/model.md)** | A decentralized system in which Gecko instances and Blocks exchange facts and capabilities. | Exposes partial discovery results and potential execution locations; supports connection checks and App options without a required main Gecko. A new participant does not change a running composition by itself. |
| **[App](../1-mesh-app/model.md)** | A composition for a task and a shared experience for interacting with its capabilities, actions, and results. | An external Planner constructs options; Gecko provides validation, startup, observation, and modification regardless of interaction mechanism. The selected option records Lines, Edges, Anchors, Blocks, Views, implementations, and placement. |
| **[Line](../4-line-point-edge-view/model.md)** | A named processing chain of Points with shared configuration, lifecycle, and diagnostics. | A concrete execution unit: one dedicated process with the Gecko runtime on one Gecko instance. |
| **[Point](../4-line-point-edge-view/model.md)** | An addressable logical processing group within a Line. | Declares data, control, view and trace interfaces. The Line owns the process and restart. |
| **[Semantic](../../docs-modules/semantic/README.md)** | A foundational subsystem defining a shared language for observations and derived claims over time. | Points can consume and produce semantic streams. An App chooses which streams form its results. |
| **[View](../4-line-point-edge-view/model.md)** | A user-facing representation of an App combining data and state displays with available user actions. | Consists of UI elements explicitly bound to declared App capabilities; a visual representation is not required to access App capabilities and does not define a separate process. |
| **[Block](../3-block-anchor/model.md)** | An independent Mesh participant providing a Processing or System service under a domain contract. | Blocks can interact directly. Provider implementation determines hardware requirements and startup. |
| **[Director](../3-block-anchor/model.md#14-director)** | The role responsible for application behavior and domain decisions. | Coordinates work involving Lines and Blocks. Its contract, execution model and relationship to Blocks remain open at D4. |
| **[Anchor](../3-block-anchor/model.md)** | A Line’s dependency on a shared service, specifying the required contract and the conditions under which the Line can operate. | References a particular Block; records required capabilities, readiness conditions, and behavior when unavailable. |
| **[Edge](../4-line-point-edge-view/model.md)** | A supported way to connect one Point’s output to another Point’s input, with defined rules and constraints. | Applied to particular Point interfaces during assembly; the Points may belong to the same Line or different Lines. An exposed Line interface refers to a Point interface. |
| **[Capability](../2-gecko-inventory/model.md#2-capabilities-and-execution-requirements)** | An execution possibility in a particular Gecko's environment, considering hardware, software, and access conditions. | Matched against local requirements of selected implementations; supporting facts have conditions and freshness. It does not guarantee free resources or App readiness; Block availability is checked through Anchors. |
| **[Inventory](../../docs-modules/inventory/README.md)** | Gecko's separately versioned subsystem for environment information and diagnostic work. | [Inputs, Subject Records, and other public data](../../docs-modules/inventory/spec/model.md#2-public-inventory-contract) |
| **[Reconnaissance](../../docs-modules/inventory/spec/model.md#6-preliminary-inspections-and-check-chains)** | Discovery and diagnostic work within Inventory. | [Selection and record ownership](../../docs-modules/inventory/spec/model.md#1-inventory-reconnaissance-and-inspection) |
| **[Inspection](../../docs-modules/inventory/spec/model.md#3-purpose-and-invocation-form)** | An addressable diagnostic task. | [Inspection reports](../../docs-modules/inventory/spec/model.md#4-data-blockers-and-reports) and [Capability evidence](../2-gecko-inventory/model.md#21-capability-and-inspection) |
| **[Device](#4-devices)** | An addressable hardware execution unit accessible to a particular Gecko instance. | A CPU, GPU, or other accelerator with characteristics, internal structure, resources, and state; it is distinct from a Block, Capability, or Inspection. |
| **[Camera](#5-cameras)** | An addressable image source accepted into Inventory after a type-specific check. | Exposes known streams or image acquisition modes and access conditions. A Source Point may also use a manually supplied address without a Camera Subject Record. A Camera is distinct from a compute Device, Point, Capability, or Inspection. |

“The Gecko project” refers to the whole system, while “a Gecko instance” refers to a particular runtime. A machine provides the environment for Gecko. This document does not constrain the number of instances on one machine.

The geometric names reflect structure: a Point is a functional point within a Line; a Line is a processing chain; a Block is a service capability defined by a contract; an Edge is a supported way to connect; an Anchor is a Line’s support from a service; a View is a projection of an App for the user. Hardware keeps the familiar name Device without a geometric renaming. The vocabulary uses Point. Dot is not introduced as a separate entity.

## 3. Structure and Execution Boundaries

### 3.1. App Composition

This diagram describes application composition and relationships between concepts. A Line contains Points. Every processing connection through an Edge joins a Point output to a Point input, whether the Points belong to the same Line or different Lines. A Line declares internal connections; the App declares connections across Line boundaries. Anchors describe dependencies on Blocks. Cameras and Devices belong to the execution environment shown in section 3.2.

```mermaid
flowchart TB
    App[App] -->|includes| Line[Lines]
    App -->|uses| Block[Blocks]
    App -->|declares cross-Line connections through| Edge[Edges]
    App -->|includes| View[Views]
    View -->|contains| UI[UI elements]
    View -.->|uses control/view/trace| Point[Points]
    Line -->|contains| Point
    Line -->|declares internal connections through| Edge
    Edge -->|connects outputs and inputs of| Point
    Line -->|declares| Anchor[Anchors]
    Anchor -->|requires a contract from| Block
```

UI elements belong to the App’s Views. Slider, Button, and VideoView are not processing Points within a Line. They bind to declared capabilities of Lines, their Points, and Blocks. The dedicated-process rule for a Line does not apply to a View or each UI element.

### 3.2. Environment and Execution Boundaries

This diagram illustrates placement and execution with a Processing Block that retrieves clips from a System Block. In 1.0.0 all App Lines run on one Gecko. In the distributed model an App can span several Gecko instances, with each Line running entirely on one of them. Gecko exposes discovered or connected Cameras; a Source Point within a Line acquires their images. A Camera may be local or networked. Connecting a Block through a contract does not imply placing its process on that Gecko instance. See the [Inventory model](../../docs-modules/inventory/spec/model.md) for the diagnostic work behind Subject Records.

```mermaid
flowchart TB
    Mesh[Mesh] -->|includes| Gecko[Gecko instances]
    Mesh -->|includes| Block[Processing Block]
    Mesh -->|includes| Storage[System Block]
    Block -.->|can request a clip directly from| Storage
    Gecko -->|advertises| Capability[Capabilities]
    Gecko -->|depends on and exposes| Inventory[Inventory]
    Inventory -->|exposes| Records[Subject Records]
    Records -.->|evidence for availability of| Capability
    Gecko -->|exposes| Device
    Gecko -->|exposes discovered or connected| Camera[Cameras]
    Gecko -->|manages local| Line[Lines]
    Gecko -->|manages| Cell[Cells]
    Line -->|runs in its own| Cell
    Cell -->|when assigned to a Line, hosts| Process[Dedicated Line process]
    Process -->|contains| Runtime[Gecko runtime for the Line]
    Runtime -->|executes| Point[Points of this Line]
    Point -.->|Source Point acquires images from| Camera
    Gecko -.->|connects through a contract| Block
    Line -->|declares a dependency| Anchor[Anchors]
    Anchor -->|requires a contract from| Block
    Point -.->|requires local| Capability
    Point -.->|implementation uses| Device
```

The name **Cell** has two meanings. A geometric cell marks a bounded region. A living cell can specialize. In Gecko, a Cell provides a boundary for testing before it takes on a specific role. The diagram shows the case where a Cell hosts a Line.

Each running Line occupies one Cell on one Gecko instance and executes in a dedicated process. Placement applies to the whole Line. Its Points cannot independently move to other machines without changing the execution structure.

**One source → one Line is the default policy.** A source can be a camera, file, or another supported source. Multiple inputs within one Line are possible when that scenario is explicitly supported; this is not a commitment for the first version.

A Block participates in the Mesh independently of the Gecko instances that use it. Its implementation defines its service boundary. Sharing a Block does not merge Lines or change their restart boundaries. Gecko may manage service startup where supported, but does not impose a “one dedicated process” rule on every Block.

### 3.3. Vocabulary Changes

#### From Version 0.15 to 0.16

Cell names the execution environment that can carry a tested configuration into operation. It can exist before any App composition.

#### From Version 0.14 to 0.15

Blocks participate in the Mesh alongside Gecko instances. The [D4 model](../3-block-anchor/model.md) distinguishes Processing and System Blocks and introduces the Director role. Its [open questions](../3-block-anchor/model.md#3-open-questions) include Anchor scope and the Artifact concept.

#### From Version 0.10 to 0.11

At version 0.11, the former Axis term was split into Capability for an environment execution possibility and a separately named diagnostic task. Task runs produced facts that could support Capability availability. That task is now called Inspection; Capability still does not imply free resources or App readiness.

#### From Version 0.3 to 0.4

| Previously | Now |
|---|---|
| App composition and the execution environment are mixed in one diagram | App composition is shown separately from placement and execution |

## 4. Devices

A Device is a CPU, discrete or integrated GPU, NPU, or other hardware accelerator that Gecko identifies and selects individually for execution. ARM/x86 are CPU architecture characteristics, while Jetson or an embedded board is a platform containing accessible Devices. For the first version, a CPU can be represented as one Device per machine, describing cores and logical CPUs within it; socket and NUMA detail can be added when needed.

```text
Gecko jetson-01
├── platform: Jetson
├── Device cpu-0: arm64 architecture, cores, and logical CPUs
├── Device gpu-0: characteristics, memory, state
├── Camera entrance: connection, streams and modes, access state
├── Capabilities: available execution possibilities under stated conditions
└── Inspections: available discovery, access, and load checks
```

Each CPU core is not a separate Device. Cores, threads, memory, and other internal resources are considered during placement and execution. Affinity, quota, and exclusive reservation are different conditions; binding to logical CPUs does not itself mean exclusive allocation. Concrete resource allocation mechanisms will be chosen separately.

One Line may use several Devices, such as a CPU for data preparation and a GPU for inference, while remaining one process on one Gecko instance. Physical presence of a Device does not guarantee an available Capability: compatible software and actual access are required. Several Gecko instances on one machine may share hardware; node advertisements do not imply independent resource inventories.

### 4.1. Vocabulary Changes

#### From Version 0.4 to 0.5

| Previously | Now |
|---|---|
| Hardware is mentioned without an addressable entity | Device describes CPUs, GPUs, and accelerators; cores and threads remain internal resources |

### 4.2. Open Questions

- Device, topology, requirement, and binding formats; shared resource accounting and reservation rules.

## 5. Cameras

A Camera denotes a particular image source, such as a locally connected or network camera. Gecko exposes its stable name, known streams and modes (format, resolution, frame rate), access state, and supported actions. Discovery and control depend on the connection implementation; information that cannot be obtained is marked unknown.

A Source Point selects a Camera and a supported stream or mode, acquires images, and exposes them through its processing interface. The Camera binding is saved in the App configuration. Subsequent connections through Edges join Point interfaces. Restarting a Line does not change the Camera’s identity and does not by itself restart the camera.

```text
Camera entrance → Source Point in Line entrance → Edge → Inference Point
```

A Camera describes a particular source; a Capability describes Gecko’s ability to work with a supported source type; an Inspection can check discovery or access to a Camera; a Device is hardware for executing processing. A recorded file can be a Source Point input for an experiment, but does not itself become a Camera. The “one source → one Line” policy does not imply exclusive ownership of a Camera: use by multiple Lines requires connection support or shared acquisition, along with validation of access and load constraints.

### 5.1. Vocabulary Changes

#### From Version 0.6 to 0.7

A Camera denotes a particular image source with stable identity, streams or modes, and access conditions. A Source Point acquires its data for a Line. A Camera is distinct from a compute Device, an environment Capability (then called Axis), and a recorded file; discovered or connected Cameras are available during App selection.

### 5.2. Open Questions

- Camera identity, supported connections, stream and mode descriptions, control, and shared access rules.
