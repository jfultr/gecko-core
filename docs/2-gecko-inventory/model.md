# Gecko and Inventory

Document revision 0.34 · December 9, 2026

[Glossary](../0-concepts/index.md) · [Mesh / App](../1-mesh-app/model.md) · [Scenario](scenario.md) · [D2 plan](work-plan.md) · [Line / Point / Edge / View](../4-line-point-edge-view/model.md) · [Block / Anchor](../3-block-anchor/model.md)

## 1. Gecko

The user starts Gecko runtime instances on available machines and platforms. Gecko depends on a compatible Inventory subsystem that holds typed inputs and accepted Subject Records. Reconnaissance within Inventory selects Inspections for discovery and diagnostics and is the only writer of Subject Records. Gecko exposes Inventory through its instance API, alongside Capabilities, processing implementations, and connected services. Gecko instances that can reach one another form a Mesh; supported connection checks provide bandwidth and latency measurements.

“The Gecko project” refers to the whole system, while “a Gecko instance” refers to a particular runtime. A machine provides the environment for Gecko. This document does not constrain the number of instances on one machine.

## 2. Capabilities and Execution Requirements

**Gecko advertises Capabilities.** A Capability describes an execution possibility in a particular Gecko's environment, considering hardware, software, and access conditions. A Device describes particular hardware; an Inspection is a diagnostic task that obtains facts about a subject. Points describe the local Capability requirements of their selected implementations. A Line’s own requirements and those of its Points and internal Edges must all hold; placement validation considers the whole Line. If Gecko prepares a Block provider, that implementation’s requirements are checked separately at its execution location. A Line’s domain requirements for a Block are described by Anchors, not local Capabilities.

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

**Accepted:** Capability and Inspection are separate concepts. A Capability describes what Gecko's environment supports under stated conditions; an Inspection is a separately addressable diagnostic task that can be invoked to discover, validate, or measure facts. An Inspection run is one execution of that task through Operation. Availability of an Inspection says that the check can be requested, not that the checked Capability is available.

Inspection results provide evidence that can confirm or refute a Capability's availability under the check's conditions. There is no required one-to-one relationship: several Inspections can contribute evidence for one Capability, and one Inspection can obtain results relevant to several Capabilities or results that do not describe a Capability. Gecko advertises Capabilities using applicable public subject information; completion of a run does not by itself establish a Capability or readiness of a selected App.

Capability identifiers, descriptions, evidence references, freshness, and rules for publication, revision, or withdrawal remain open. These are developed with the entity, public-information, and client contracts in D2; the terminology decision does not define a new foundational module. Lowercase “capability” also retains its ordinary meaning in Point, Block, control/view/trace, and UI contracts; those uses do not automatically denote an environment Capability.

### 2.2. Reconnaissance and Manual Configuration

**Accepted:** Points and Blocks can be created and configured independently of reconnaissance. Creation does not require an Inspection invocation, completion of preliminary checks, or positive Capability evidence. The user can supply source and implementation parameters manually. Reconnaissance simplifies and accelerates this process by exposing discovered sources and available environment information for selection and parameter reuse.

A discovered camera is visible to the client and provides quick access to configuring a camera Point from the available source parameters. Discovery alone does not create a configured Point. If the camera is not discovered, the user can configure its source manually, for example with an RTSP address. Hardware and processing-backend information similarly helps configure Points and Blocks; limited discovery coverage does not limit which configurations the user can create.

An absent public record does not by itself establish that a Device or Capability is absent or unusable. A negative check result, an unavailable check, and incomplete information must not become a general prohibition on creating Points or Blocks.

Creation and configuration are distinct from execution at a selected location. The selected implementation's execution requirements still apply: an unsupported CPU architecture or an unavailable required backend may prevent execution there without prohibiting creation of the Point or Block. The timing of validation, evidence required for launch, and treatment of unknown compatibility remain open in the corresponding placement, preparation, and execution contracts. This decision does not require a universal blocking/non-blocking classification of Capabilities.

## 3. Inventory, Reconnaissance, and Inspection

**Status:** a working model for further analysis, with accepted rules marked explicitly. Inspection and Capability are distinct as defined in §2.1. This section develops diagnostic tasks and their runs; operation sets, result formats, and execution rules are not yet complete.

**Accepted (A2/A3/B1/C1–C2, partial):** Inventory is the separately developed and versioned domain subsystem consumed by Gecko. It holds typed inputs and accepted subjects as Subject Records. Users may add typed inputs, and default inputs are available at startup; neither an input nor an unverified candidate is itself a registered subject. Reconnaissance within Inventory owns Inspection selection through its Policy and is the only writer of Subject Records. Its Policy selects initial and subsequent Inspection runs from available subject information, Inspection applicability rules, and diagnostic context. Gecko exposes the compatible Inventory contract through the instance namespace and API and supplies runtime integration. Inventory versions are independent of Gecko versions. This boundary does not require a separate process, service, or repository. The version scheme, compatibility declaration, remaining input lifecycle details, policy rule form, admission limits, run relationships, and persistence mechanism remain open. The document revision above is not an Inventory release version.

The roles are **Inventory → Reconnaissance Policy → Inspection → Inspection Strategy → Inspection Primitive**. Inventory owns typed inputs and Subject Records; Policy decides *which Inspection run to start*; a Strategy decides *which Primitives to execute inside that run*. Operation provides the common run lifecycle, without making either domain decision.

**Accepted (A3/E2, partial):** the Inspection executor belongs to Inventory. It implements the domain work of an accepted run: bind the Inspection's Check Input to its Strategy, execute that Strategy and its Primitives, and interpret their concrete results. Reconnaissance may select an automatic run; a client may request one explicitly. Both use the same Inspection and Operation run contract. Inventory does not require Gecko to implement each Strategy or know its internal steps.

| Participant | Execution responsibility |
|---|---|
| Inventory and its Inspection executor | Describe and validate Inspection inputs, choose the Strategy, orchestrate Primitives, and produce domain progress and results. Reconnaissance selects automatic checks and alone updates Subject Records from applicable results. |
| Operation | Accept and identify a run, dispatch it to the domain executor, account for retries and cancellation requests, and maintain observable run reports. It does not select Inspections or interpret their domain results. |
| Gecko runtime | Compose Inventory, Operation, and environment services; expose the instance API; provide access to resources and technical adapters; and advertise Capabilities using applicable public information. Gecko controls access to resources it provides. |
| Technical adapters | Perform concrete actions requested by Primitives, return their technical outcomes, and release resources they actually acquire. They do not decide Subject Record acceptance. |

Inventory defines what needs checking; Gecko supplies the execution environment and controls resource grants; adapters perform technical actions and release what they acquire. The exact admission behavior for busy or heavy resources, propagation of cancellation and shutdown into a running Primitive, resource-sharing contracts, and failure mapping remain open in B2–B4 and E2. This boundary assigns no separate process, package, or fixed Zenoh key layout to the participants. Operation's common report mechanics remain separate from Inventory's domain report content.

### 3.0. Public Inventory Contract

**Accepted (A2/A3/C1–C4/D1–D3, partial):** the public contract defines permissible actions on domain data independently of Zenoh key layout or transport verbs. Gecko exposes the compatible Inventory contract through its instance API. The following is the initial client-facing action surface; detailed request schemas, access policy, revisions, observation reconciliation, and retention remain open.

| Data | Read | Create or start | Change or manage | Delete | Observe changes | Writer |
|---|---|---|---|---|---|---|
| Inventory version and contract description | Yes | No | No | No | Not needed for the fixed running contract | Inventory describes; Gecko declares compatibility |
| Supported Input types and schemas | Yes | No | No | No | Not needed for the initial fixed type set | Inventory implementation |
| Default Inputs | Yes | No direct client action | No direct client action | No direct client action | Yes, if their effective values change | Inventory |
| User Inputs | Yes | Yes | Yes, retaining identity | Yes | Yes | Inventory accepts validated client changes |
| Subject Records | Yes | No direct client action | No direct client action | No direct client action | Yes | Reconnaissance alone |
| Inspection catalog | Yes | No | No | No | No: fixed by the running Inventory implementation | Inventory implementation |
| Inspection runs and reports | Yes | Start a new run | Request cancellation; no arbitrary report editing | No ordinary client deletion | Yes | Inspection produces the domain result; Operation manages the run |
| Current Inventory work | Yes | No | No direct client action | No | Yes | Inventory derives it from active runs |

User Input changes take effect while Inventory is running. A user Input has a stable identity and a monotonically increasing revision; editing it does not create a new Input. Reconnaissance notices the accepted revision and re-evaluates applicable checks. A run started for an earlier revision remains a report of that run, but its result is not automatically applied as evidence for the new revision. Subject Record provenance must distinguish supporting Input revisions, including when several Inputs support one subject. Changing an Input can make information based on its old revision stale; it does not by itself prove that the subject is inactive or require deleting its record. Exact recheck timing, concurrent-update handling, record granularity, and persistence remain open.

The Inspection catalog is fixed for a running Inventory implementation: clients can read it, but dynamic registration and catalog change observation are outside the initial contract. Stored Input values may change without restarting Gecko. Type definitions and schemas belong to Inventory's versioned contract; dynamic type registration is not required by this decision. Gecko advertises Capabilities using applicable Inventory information, but Capability publication remains Gecko's responsibility, not a client write operation on Inventory. Mutating user Inputs and starting Inspections require acknowledged domain requests; Zenoh `put` or `delete` alone does not define domain acceptance. The exact wire mapping is deferred.

**Accepted (A3/C4, partial):** Inventory owns its current Input and Subject Record state. An accepted user Input change is applied to that running state; the response does not assert that an optional persistence component has saved the revision. Inventory publishes its public state for readers and observers. A Zenoh Storage subscriber may persist these publications and provide data for restoration after restart, but Inventory does not require Storage to operate and does not synchronously wait for Storage on every accepted change. Without persistence, user Inputs and Subject Records have no restart-survival promise. If persistence is configured, the precise saved revision, restore procedure, and behavior when Storage is unavailable remain open; publication alone is not a per-change durability acknowledgment. This optional Inventory persistence does not weaken Operation's separate accepted-request and run recovery obligations.

### 3.1. Purpose and Invocation Form

**An Inspection is a separately addressable diagnostic task for discovery, validation, search, testing, and obtaining useful artifacts or cache.** Its main purpose is to identify problems, blocking conditions, and bottlenecks promptly, either in advance or on request, and provide results to Gecko and an agent.

**Accepted (A2/A3, partial):** an Inspection is the separately addressable description and invocation contract of a diagnostic task. An Inspection Strategy is an internal implementation of that contract for a supported form of Check Input. It organizes Inspection Primitives, the concrete diagnostic steps that return Facts about what they did or encountered. The Inspection contract determines which Strategy handles an input; Strategies may reuse Primitives. Reconnaissance or an external caller invokes the Inspection, not its Strategy or Primitives. These internal levels do not create separate Inspection runs or Operation identities: one accepted Inspection invocation remains one run with its `operation.id`, regardless of how many Primitives its Strategy executes.

**Accepted (A2/B1, partial):** for the initial contract, an Inspection selects one Strategy unambiguously from a normalized Check Input and its supported input form. Different forms may select the same Strategy. Current environment facts determine whether the selected Strategy can proceed, rather than changing which Strategy was selected. An unsupported input form is rejected before a run is accepted. Alternative Strategy selection for one input form remains a possible extension, not a requirement of this initial contract.

A Primitive is atomic from the Strategy's perspective as a unit of diagnostic work; this does not imply a transaction, one Fact, or a separately addressable operation. **Accepted (A2/C1, partial):** the concrete result of a Primitive invocation is its Fact or Facts. For example, checking `127.0.0.1:554` may return the address and a timeout. The Primitive reports what its technical action established; the Strategy knows the domain context and interprets the result. A timeout is a Fact about that attempt, not evidence that a Camera is absent. A failed or cancelled invocation must remain distinguishable from a completed check that timed out, but this does not require a universal typed outcome wrapper or a `Camera` type in the Primitive result. Result shape and cardinality are defined by each Primitive; there is no one-to-one relationship between Primitive invocations, Facts, and published subject records.

The decision does not require a one-to-one mapping between input forms and Strategies, multiple implementations for one input form, runtime replacement, or a client-facing Strategy or Primitive catalog. Strategy identity and version, binding lifecycle, compatibility, alternative selection, Primitive reuse boundaries, step-level evidence, and failure and cancellation behavior within a Strategy remain open in A2, B2, C1, D1, and E2.

The working interaction form is **one invocation → observable progress → results as data, artifacts, or cache**. An Inspection run has a bounded goal and a clear end; specific durations, limits, and interruption rules remain undefined.

A result must explain what was checked, what was obtained, and the conditions under which its information applies. Artifacts and cache can be used by subsequent checks. Retention, reuse, freshness, and invalidation rules remain to be defined.

### 3.2. Data, Blockers, and Reports

An Inspection invocation can produce more than public subject information. Possible results in the working model are:

| Result | Purpose |
|---|---|
| **Data** | Discovered devices, environment properties, check results, and measurements |
| **Artifacts and cache** | Prepared or obtained materials suitable for subsequent use |
| **Blocker** | A discovered condition preventing further checking, preparation, or execution, with an explanation and remediation instructions |
| **Report** | An account of completed work, including a successful check, useful for agent context and subsequent decisions |

These result types can coexist: discovering a blocker does not make data already obtained useless. Result schemas and rules for representing partially completed work remain open.

**Accepted (A2/C1, partial):** a Fact is the concrete result of a Primitive, not a separate published entity. It may be used only inside the Strategy, included in the Inspection run's result when useful, or contribute to a proposed Subject Record update. A run report exists even when no Fact is produced. The Strategy interprets Primitive Facts in the context of the Inspection and composes its domain result; a mandatory intermediate `Finding` entity or promotion step is not part of the model. An explicit new Inspection request still executes a new check rather than substituting previous data for its run.

**Accepted (A2/C1–C4, partial):** a **Subject Record** is Inventory's typed public record of an accepted subject, such as an accessible camera source, Device, or driver. Only Reconnaissance writes Subject Records, though their information can originate from user inputs, default inputs, automatic discovery, and multiple Inspection runs. An input may yield several subjects, while several inputs may refer to one subject; input identity is not subject identity. Reconnaissance applies type-specific identity and acceptance rules after checking a candidate. It does not merge subjects without adequate evidence. A failed candidate check creates no Subject Record. For the initial Camera case, the verifiable accessible source is the subject; a physical camera and its relation to sources need separate evidence. Exact type-specific identity and acceptance criteria remain open.

A Subject Record has an acceptance state, `ACTIVE` or `INACTIVE`, and independent information freshness, `FRESH` or `STALE`. Time or changed conditions may make information stale but do not alone establish inactivity. Inactivity requires a type-specific reason or explicit action; deletion is explicit or governed by a separate cleanup policy, not an automatic next state after a timer. A timeout on recheck alone need not deactivate a previously accepted subject. A record may combine information from multiple runs and retains type, subject, provenance, and applicability conditions. It is distinct from an Inspection run report, which records input, progress, outcome, blockers, diagnostics, and possibly zero proposed Subject Record updates. Exact schemas, provenance references, freshness criteria, optional persistence through a Storage subscriber, and behavior after restart remain open; persisted information does not by itself establish current validity. Operation owns the run/report lifecycle, not the Subject Record model.

Stored typed inputs and an Inspection run's Check Input have different lifecycles. A saved default or user input can lead to repeated checks; a direct request may supply a Check Input without adding it to Inventory. Candidate addresses enumerated within a search Strategy are transient and do not each become stored inputs.

**Accepted (A2/C1, partial):** what an Inspection run was asked to check and what a Primitive Fact describes have different roles. A run may check a particular object or examine a wider area. A discovery run may produce Facts about several objects found within that area; a resulting Subject Record may describe one discovered subject rather than the run's Search Scope.

**Accepted (A2/C1, partial):** the following four English names are Inspection domain terms for the agreed roles. They do not prescribe API field names, serialization, or reference formats.

| Domain term | Meaning in the Inspection domain |
|---|---|
| **Check Input** | What an Inspection run is asked to check; it may include a Check Target or Search Scope and applicable parameters. The Inspection contract defines supported inputs. |
| **Check Target** | A particular object supplied for a focused check, such as a known Device or an externally supplied source. |
| **Search Scope** | The area or set examined by a discovery check, which may yield results about multiple objects. |
| **Fact Subject** | The object or attempted target that a Primitive Fact concerns; it need not be the run's Check Target or Search Scope. |

The Inspection-specific mapping of Check Input to the common Operation Report's `subject` field remains open, as do reference formats, object identity, matching across runs, and the relation of Fact Subject to a Subject Record's subject. `Finding` may describe report content informally but is not a required domain entity or transition between Primitive Facts and public information.

**Operation Report: an Inspection run.** Invocation, intermediate messages, and the final outcome use the common [Operation contract](../../docs-modules/operation/spec/model.md) core. A report is associated with a particular Inspection run, rather than just a check type. This is a working form of message content; exact structures and keys are refined separately.

Common execution mechanics belong to the [Operation foundational module](../core-modules.md#core-op-boundary-and-work). Inspection defines what it checks, its results, constraints, and blockers; Reconnaissance Policy selects subsequent checks. The common core does not depend on these domain rules.

| Report field | What an Inspection run records |
|---|---|
| `operation`, `subject` | Run identity and the common Operation Report's subject. The Inspection profile must define how a Check Target or Search Scope appears here; this field is not assumed to equal every Primitive Fact Subject or Subject Record subject |
| `sequence`, `reported_at` | Number of this run's full snapshot and its generation time; an older or duplicate snapshot does not replace a newer one; order follows the number rather than clocks on different Gecko instances |
| `context` | Parameters, inputs, run conditions, and relationships to dependencies used; App and revision only when related |
| `state`, `progress` | `running`, `succeeded`, `failed`, `cancelled`, or `unknown` under the [module lifecycle](../../docs-modules/operation/spec/model.md#7-lifecycle-and-cancellation), the current stage and available progress; a blocker preventing continuation without an external fix ends the attempt with `failed` rather than leaving it waiting to resume |
| `result` | Domain results, useful measurements, and proposed Subject Record updates as they appear, then the final outcome; a discovered Device can become visible before the whole run finishes |
| `acquired_resources` | Resources actually acquired or created if the task performed such preparation; ordinary discovery need not acquire anything |
| `blockers`, `limitations` | A missing driver or access, unavailable dependency, incomplete information, and limitations of test applicability |
| `explanation` | What was sought or checked, what was found, why a blocker arose, and what supports the conclusion; text suitable for agent context |
| `next_actions` | Instructions and possible agent or user actions, such as installing a driver and then explicitly running the check; instructions do not mean a fix has been performed |
| `evidence` | Measurement conditions and criteria, diagnostic data, references to artifacts and useful Gecko cache, and information about result freshness |
| `children` | Relationships to child Inspection runs, where the domain contract defines them; Reconnaissance initiates subsequent checks rather than Inspections invoking each other; provisionally the tree belongs to one Gecko |
| `details` | Domain characteristics and data of the particular Inspection; a readiness assessment is added only if the task actually provides one under its contract |

Inspection uses the module's [full snapshot contract](../../docs-modules/operation/spec/model.md#6-snapshots-and-core-authority). Its domain content includes results already obtained, current blockers, and artifact references; the Inspection profile does not define snapshot numbering or Zenoh retention mechanisms.

Identity and context are available at execution start. Progress, discovered data, and possible blockers appear during work; the final report exposes the actual result, including partial results. Not every run must have progress percentages, child tasks, or resources. A standalone Inspection need not have an `application` or App decision. Run completion does not automatically mean a successful check or readiness of an arbitrary composition.

### 3.3. Interface for an AI Agent

The AI agent interface is a substantial part of the Inspection model. Gecko can detect a problem without necessarily having the means to fix it. An Inspection must give the agent understandable context: the discovered condition, its impact, facts obtained, and instructions for further action. A successful report is also useful as context and a basis for subsequent decisions.

For example, an Inspection discovers a missing required NVIDIA driver and returns a blocker with diagnostics and installation instructions. An agent has a broader set of tools for interacting with the OS and user and can use these instructions to fix the problem. This does not require the Inspection itself to install the driver. After an external fix, a caller may explicitly request another check; Reconnaissance may initiate one if its Policy has an applicable trigger, whose definition remains open. Either path creates a new run with a new identity rather than resuming the previous one. The current run ends with the blocker and obtained data; it does not automatically wait for a fix and continue. The agent's specific authority remains open. The common rule is defined in the [module lifecycle](../../docs-modules/operation/spec/model.md#7-lifecycle-and-cancellation).

### 3.4. Preliminary Inspections and Check Chains

After a Gecko starts, Reconnaissance may start preliminary Inspections. Their results and public subject updates provide grounds for further checks. Provisionally, these chains are considered within one Gecko; this model does not approve Inspection invocations across Gecko instances. For example:

```text
Reconnaissance starts Device discovery
Device discovery publishes a discovered Device
Reconnaissance Policy starts Device inference test for that Device
```

Discovering a Device provides grounds for testing inference on it. Obtained data, artifacts, cache, and blockers form the environment diagnostic result. Checks may run in advance at Gecko startup or as needed during subsequent work.

**Accepted:** an individual Inspection performs its check and publishes run results in a report; it does not invoke other Inspections directly. Available Inspections describe the subject information and applicability conditions required to start them. As results and public subject updates appear, Reconnaissance Policy matches them against those conditions, selects subsequent checks, and Reconnaissance initiates them. It can use a partial result before the originating check completes. The policy considers the current diagnostic context: automatic reconnaissance after Gecko startup or an explicit request. The concrete condition description, initial check selection, permitted load, and protection against cycles remain undefined.

**Design lens for B1/D2:** the main scenario should work without a client orchestrating Inspection runs: Reconnaissance starts useful checks, and a client can obtain public subject information, current work, and reports by observation. This describes the scenario and its usability goal, not a restriction on callers. An explicit Inspection request remains part of Gecko's public API, including for developer tooling, under the same run and retry contract as automatic work. The eventual access policy and the triggers for later automatic rechecks remain open.

**Accepted (A2/B1/B2, partial):** a selected Strategy checks whether it can proceed, both from requirements known before execution and from requirements discovered while its steps run. The conceptual outcomes are ready to proceed, missing or unusable subject information, and an unavailable Primitive. An information requirement identifies the needed kind of information, its subject, and applicability or freshness conditions; it does not name a mandatory predecessor Inspection. A known negative result, stale information, and never-obtained information remain distinguishable. An unavailable Primitive is an implementation limitation, not a request to discover more information. The exact response fields, requirement declaration interface, and handling of alternative Strategies remain open.

Reconnaissance Policy may use requirements known in advance to obtain applicable subject information before starting a dependent Inspection. If an accepted run discovers an unmet information requirement that prevents its goal, it reports the blocker and any partial results, then ends; it does not remain pending or running solely to wait for another Inspection. Policy may select a producer Inspection and, once suitable information is available, start a new dependent run with a new `operation.id`. This selection is subject to still-open limits and does not promise that every unmet requirement can be satisfied automatically. An explicit caller uses the same Inspection/run semantics. Exact terminal outcome mapping, producer selection, causal run links, cycle and repeat limits, and treatment of unsatisfied requirements remain open in B1–B3 and D2.

A Strategy's invocation of Primitives is internal to one Inspection run. It is distinct from Reconnaissance starting another Inspection run in response to results. Primitive Facts can contribute to partial results without becoming child Inspection runs or separate public records.

**Accepted:** preliminary checks are ordinary Inspection runs initiated automatically at Gecko startup. Preliminary and explicitly requested runs share an execution, observation, results, and cancellation contract. An external caller can request cancellation of a preliminary check and start additional chains through the same run management interface, subject to the eventual access policy. These actions change current work without putting Gecko into a special mode. A run's origin is preserved in its context: automatic Gecko startup, an explicit request, or policy initiation following another Inspection result; common execution rules do not depend on the initiator.

This decision does not define initial check selection, cancellation propagation to related runs, admission of competing checks, or the fate of partial results after cancellation. These parts of the common contract remain open.

Run relationships, subsequent-check selection conditions, progress and result aggregation, parallel execution, permitted load from heavy tests, and repeated runs require separate design. This model does not require unconditional execution of every possible test at every startup.

**Accepted:** Gecko's state lets a client understand whether Inspection work is currently in progress. Discovered public subject information and individual run reports are available as they appear. A client connecting later receives information already available and can observe subsequent results.

The absence of current Inspection work does not confirm that everything possible has been checked or that Gecko is ready for a particular App. An Inspection that ended with a blocker is no longer running; its blocker and partial results remain available under report retention rules. Reconnaissance may start new checks later, and callers can request them directly through Gecko's API. Init and Postinit remain descriptive discovery concepts, rather than separate operations or a mandatory barrier for subsequent actions ([Mesh / App, §2.3](../1-mesh-app/model.md#23-discovery-and-inspection-work)).

The [1.0.0 end-to-end scenario](scenario.md) connects automatic preliminary and subsequent checks with a late client observing their results. Explicit Inspection invocation is a separate scenario variant, illustrated with developer tooling; it uses the same addressable Inspection contract. Gecko's state format and Reconnaissance's preliminary checks and policy rules are refined during domain contract development.

### 3.5. Boundary with Mesh / App

The tree structure and execution of diagnostic tasks belong to Gecko / Inventory. Mesh requirements on their progress, results, blockers, and freshness are defined in Mesh / App, §2.2–2.3 and §8; concrete domain schemas and methods are refined in Gecko / Inventory. The Mesh layer uses reported results; diagnostic task rules and agent instructions are defined in detail in this document.

The preliminary model does not itself approve the Mesh / App contract or establish readiness of an arbitrary composition from a universal device test.

**Requirement from Mesh:** before Build, Inspection results expose hardware and platform environment facts, current resources, measured characteristics, and tested load options. A measurement is associated with its subject and check run, test conditions, success criterion, and freshness; separate and combined load tests must be distinguished. Concrete data schemas and methods remain for lower layers to define. Resource budgeting and processing cost calculation will be investigated through real tests; no finished calculation model is currently prescribed.

### 3.6. Inspection in Gecko's Zenoh API

Each Gecko can be addressed directly to request individual checks through its Zenoh API (edge communication), including before an App exists. Developer tooling is one such caller. An Inspection must appear explicitly in this API as a separately addressable entity. Addressing a check preserves its association with a particular Gecko and Inspection; it cannot be reduced to an anonymous check operation on Gecko itself. The main automatic scenario uses observation, but it does not remove or narrow the explicit invocation mechanism.

**Accepted (A2/D1, partial):** when an Inspection supports an externally supplied Check Target, a caller can invoke it for an object that Gecko has not previously discovered or registered. For example, a supported camera check can receive a manually supplied RTSP source. Prior discovery or registration is not a general prerequisite for direct Inspection invocation. This does not require every Inspection to accept arbitrary Check Targets. The representation and validation of a supplied Check Target, any later persistent identity, and matching it to discovered objects remain open.

**Accepted:** an Inspection and an individual Inspection run are distinct. The run's identifier is the `operation.id` assigned on acceptance; no separate `inspection_run_id` is defined. A reference to a run includes its Gecko and Inspection context. A newly accepted request creates a distinguishable run. Parameters, state, progress, results, artifacts, and blockers belong to the corresponding run. Retrying the same request with the previous `request_id` returns the previous operation without new execution under the [module identity contract](../../docs-modules/operation/spec/model.md#4-requests-identity-and-public-api). `request_id` identifies the caller's request for retry purposes, not the Inspection run. This decision does not determine whether several runs can execute concurrently, the global uniqueness scope of `operation.id`, or a concrete address format.

| Addressing level | Meaning |
|---|---|
| **Gecko** | The particular instance providing the API |
| **Inspection** | A separately addressable diagnostic task |
| **Inspection run** | A particular task execution identified by `operation.id` in its Gecko and Inspection context, with its own parameters, progress, and result |

Run identity distinguishes repeated check results. An explicit new request performs the check again rather than substituting a previously cached result for execution. Retrying an accepted request with the same `request_id` is not a new run. Cache in the preliminary model means useful artifacts of Gecko's own work; it does not mean a mechanism for answering an explicit check request. Cache details belong to Gecko / Inventory internals. A run's own identity does not define result retention time or require indefinite history storage.

**Accepted:** each Inspection has its own topic within a particular Gecko's namespace and publishes progress there. Discovered data is exposed as it arrives: a discovered Device becomes visible immediately, without waiting for the Inspection or the whole check tree to complete. Subscribing to a particular Gecko's Inspection namespace allows observation of their work and available results.

An illustrative group subscription sketch is `/gecko/213123/inspection/*`: observe Inspections of Gecko instance `213123`. This illustrates a logical subscription scope, rather than an approved Zenoh key syntax. Concrete keys and the subscription pattern must be reconciled with namespace nesting.

Progress and result publications preserve their association with an individual Inspection run through `operation.id` and its Gecko and Inspection context. Placement in the key or publication content has not been selected. Immediate visibility of a discovered Device does not mean subsequent suitability checks have completed.

The topic system must expose the check subject, state and progress, results and limitations, blockers, and remediation instructions. The check request API and observation namespace must be consistent; their exact relationship remains to be defined. This includes how a client that connects after startup finds runs that Gecko started itself, since Operation's Get and Observe need an `operation.id`; the open question is recorded in the [Operation decision status](../../docs-modules/operation/spec/status.md#2-open-decisions).

**Open decisions**

| Open questions | Decision outcome |
|---|---|
| What is the concrete Zenoh key and group subscription format in the Gecko → Inspection → run namespace? How are available Inspections discovered and related to checked Devices, environments, implementations, or connections? | A scheme for keys, Inspection discovery, and check-subject references. Association with a particular Gecko, separate Inspection addressing, distinct runs, and progress publication are already defined. |
| How is an individual check request addressed, and how are observation topics associated with its `operation.id`? Are concurrent runs of one Inspection permitted, and under what execution rules? | A Gecko → Inspection → run addressing scheme, request mechanism, and concurrency rules. Run identity uses `operation.id` with Gecko and Inspection context; concrete address and key formats remain open. |
| How are state, progress, data, limitations, artifact and cache references, blockers, and agent instructions organized within an Inspection namespace? How is result freshness conveyed? | Topic and message schemas allowing a subscriber to interpret a particular check's result. |

Concrete keys and formats have not been selected. This decision establishes check and observation addressability without defining the internal Inspection tree structure or Build protocol.

### 3.7. Limited Reconnaissance in 1.0.0

**Accepted:** reconnaissance is required in 1.0.0 with a limited set of useful checks that reduces manual discovery and configuration work. The release does not require a comprehensive reconnaissance system. Its domain coverage is:

| Check area | Intended result | Boundary |
|---|---|---|
| Basic machine information | Basic CPU information, including architecture, memory information, and disk information | A basic environment picture; exhaustive hardware assessment and performance testing are not required by this scope |
| Accelerator discovery | Discover and identify GPUs and NPUs through the supported checks | Discovery does not establish execution support. NPU execution support and support for additional accelerator types are deferred beyond 1.0.0 |
| DeepStream and OpenVINO support | Check and report environment support, with evidence and limitations of the performed checks | Exact validation depth remains open. Installed software alone does not confirm successful execution of a selected workload or support for every accelerator |
| Camera check | Discover cameras through a limited set of supported interfaces, including scenarios involving RTSP sources, and expose typed subject information for convenient configuration; also check a supplied source address | Specific interfaces and RTSP discovery methods remain open; finding every camera or stream is not required |

**Accepted (A2/D1/E1, partial):** camera discovery and checking a specific camera source address are forms of one addressable Camera Inspection, rather than separate Inspections. It supports three invocation forms: omitting explicit Check Input requests a general search through supported discovery interfaces; a Search Scope limits discovery to the supplied area; a specific source address requests a focused check, including for an address Gecko has not discovered or registered. General search is bounded by supported interfaces and does not promise to find every camera. The scope and address forms remain distinct from the subject of each Primitive Fact and of each resulting public Camera record. Exact input representation, supported search areas and interfaces, address validation, result criteria, and matching an addressed source to a discovered Camera remain open.

For example, a search Strategy can enumerate candidate addresses and use an address-check Primitive for each. A focused Strategy can use that same Primitive directly for the supplied address. General and scoped search may share a Strategy or use different ones; the three invocation forms do not prescribe the number of Strategies. A completed address check can return the Fact that a particular address timed out. The search Strategy may use this Fact transiently without creating a public Camera record, a separate Inspection/Operation run, or an individual historical record for that address. It may report bounded aggregate diagnostics without recording every unanswered address. A directly invoked focused Camera Inspection still reports its own outcome through its Operation run; detailed report retention is separate from Operation's minimum accepted-request record. Exact report retention and diagnostic limits remain open in C4.

The [scenario](scenario.md#100-domain-cases-limited-reconnaissance) illustrates these cases and the independent manual configuration path. Exact profiles for other checks, inputs, outputs, applicability conditions, limits, and success criteria remain to be defined. The coverage decision does not prescribe which checks run at startup, require every available check to run, or approve a general extensible reconnaissance framework.

The broader Inspection model permits diagnostics and measurements beyond this limited set; that generality does not make every possible check a 1.0.0 obligation. Concrete load-test coverage remains to be reconciled with the Mesh requirements in §3.5. Reconnaissance completeness is not a prerequisite for creating Points or Blocks under §2.2; readiness of a selected composition remains a separate concern.

## 4. Vocabulary Changes

### From Version 0.30 to 0.31

The former task name covered both the diagnostic task and, informally, the surrounding system. The addressable task is now **Inspection**; **Inventory** names the separately versioned subsystem and Gecko / Inventory names this documentation level. Reconnaissance remains the part of Inventory that selects Inspection work and writes Subject Records. Historical descriptions below use the current task name for readability; the original naming choice is recorded in [decision history](history.md#2026-10-28-axis-split-into-diagnostic-task-and-capability). Current rules are in sections 1–3.

### From Version 0.15 to 0.16

At version 0.16, Operation's common design moved to its module documentation. References used that contract while Mesh / App supplied consumer requirements. Inspection profiles, policy, and fact semantics remained domain responsibilities; the task is now named Inspection. Earlier entries below preserve historical contract locations and do not assign current ownership.

### From Version 0.14 to 0.15

Limited reconnaissance is included in 1.0.0: basic machine information, GPU/NPU discovery, DeepStream/OpenVINO support checks, and camera discovery including RTSP scenarios. Points and Blocks can be created and configured manually regardless of reconnaissance results; findings simplify configuration. Execution requirements remain separate, with validation and launch policy still open.

### From Version 0.13 to 0.14

The former **Axis / Axes** vocabulary was split by responsibility: diagnostic tasks received their earlier name, while advertised environment possibilities became **Capability / Capabilities**. A task run used Operation and produced facts; it was distinct from a Capability. The earlier naming and directory changes are recorded in [decision history](history.md#2026-10-28-axis-split-into-diagnostic-task-and-capability); the current task is Inspection and the current level is Gecko / Inventory.

### From Version 0.12 to 0.13

At that revision, common Operation mechanics were separated into an [independent foundational module](../core-modules.md) used by Inspection runs and App operations, with the text still located in Mesh / App §8.2. Since November 1, 2026, the active contract is owned by [Operation](../../docs-modules/operation/spec/model.md).

### From Version 0.11 to 0.12

Gecko's reconnaissance policy selects subsequent checks from Inspection findings and available checks' applicability conditions. An individual Inspection publishes its check results and does not invoke other Inspections directly. Accepted parts of A3 and B1 and open questions are recorded in the [D2 plan](work-plan.md#41-accepted-parts-of-decisions).

### From Version 0.10 to 0.11

Preliminary checks are established as ordinary Inspection runs with a shared execution and management contract. Users can request their cancellation and start additional chains; run origin is preserved in context. Resolved parts of B1, B2, C3, and D2 and remaining questions are recorded in the [D2 plan](work-plan.md#41-accepted-parts-of-decisions).

### From Version 0.9 to 0.10

| Previously | Now |
|---|---|
| A common status declared completion of the current fact collection's necessary checks | Gecko's state exposes current Inspection work; no separate complete-collection boundary is defined |
| The scenario began with an Inspection tree during Init | The [scenario](scenario.md) covers Gecko startup, partial facts, a late client connection, and an addressed Inspection invocation |

### From Version 0.8 to 0.9

| Previously | Now |
|---|---|
| Diagnostic message form remains a general working model | Inspection use of Operation Report, full snapshots, `sequence` and `reported_at`, execution states, and an explicit new run after an external fix are described; the common core is in Mesh / App, §8 |

### From Version 0.7 to 0.8

| Previously | Now |
|---|---|
| Axis originally describes an available environment capability (now Capability) | Diagnostic tasks (now Inspections) are added under the same former name; the relationship remained open at that revision and is resolved in §2.1 |
| Diagnostic result acquisition mechanics are not exposed | Invocation with progress, data and artifacts, result freshness, blockers and agent reports, and a task tree during Init are proposed |

### From Version 0.5 to 0.6

| Previously | Now |
|---|---|
| App selection and capability presentation are assigned to Admin / Editor | Gecko provides these capabilities regardless of interaction mechanism |

### Retained Changes in Version 0.2 from 0.1

The Kubernetes comparison retains its original meaning: Gecko understands media/AI processing, supported connections, and domain dependencies. Kubernetes can provide an execution environment for part of the system. This map does not establish a direct correspondence between a Line or Block and a Pod.
