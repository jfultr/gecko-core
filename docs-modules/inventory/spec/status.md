# Gecko / Inventory: Architectural Development Plan

December 17, 2026 · step D2 · status: A1 accepted; parts of A2, A3, B1, B2, C1, C2, C3, C4, D1, D2, D3, E1, E2, and F3 accepted; other decisions open

[Inventory model](model.md) · [Gecko runtime model](../../../docs/2-gecko-inventory/model.md) · [Scenario](../scenario.md) · [Mesh / App requirements](../../../docs/1-mesh-app/lower-level-requirements.md) · [Development cycle](../../../docs/development-cycle.md)

## D2 Progress

Updated December 17, 2026. Of 21 plan items, **1 is accepted at the model level, 14 are partially accepted, and 6 are open**. This tracks architectural development; implementation and experimental validation are recorded on the upward pass.

“Partially accepted” means part of a decision is already established in the model and remaining questions are listed in [§4.1](#41-accepted-parts-of-decisions). “Open” means the item is not yet fully developed and no separate decision for it is recorded in this plan; previously accepted model rules and Mesh / App requirements still apply.

| ID | Area | Status | Completed work and next work |
|---|---|---|---|
| A1 | Inspection and Capability | Accepted at the model level | Separate diagnostic tasks from environment possibilities; definitions, examples, and references reconciled. Detailed Capability contracts remain in A2, C1–C2, and D1 |
| A2 | Entities and their lifecycle | Partially accepted | Inventory is the separately versioned subsystem holding typed default and user inputs and accepted Subject Records; Reconnaissance selects Inspections and writes records. Fact is a concrete Primitive result, with no separate Observation or Finding entity; Inspection is the addressable contract, Strategy its internal implementation for an input form, and Primitive a diagnostic step; an Inspection run uses `operation.id`. Strategy selection from normalized Check Input is unambiguous; one Camera Inspection covers general search, scoped search, and a source address. Input identity is distinct from subject identity. User Inputs can change live with stable identity and increasing revision; Reconnaissance re-evaluates them. Specify the proposed Subject Identity Resolution responsibility, type-specific matching evidence and uncertain-match behavior; complete acceptance, remaining input lifecycle and version details, bindings, and entity lifecycles |
| A3 | Component responsibility | Partially accepted | Gecko runtime depends on a compatible Inventory contract and supplies integration; Inventory owns current inputs and records, accepts validated user Input changes, and exposes a fixed Inspection catalog. Its Inspection executor owns Strategy and Primitive orchestration; Reconnaissance selects checks and alone writes Subject Records. Operation owns common run mechanics; Gecko provides the environment, resource grants, and adapters; adapters perform technical actions and release resources they acquire. Optional Zenoh Storage may persist publications but does not own domain decisions. Define compatibility declaration, access policy, and detailed failure and cancellation handoff |
| B1 | Run selection and relationships | Partially accepted | Reconnaissance Policy uses applicability rules to select Inspection runs; automatic selection is the lens for the main scenario, not a restriction on explicit requests. A Strategy describes unmet subject-information requirements without naming producer Inspections; Policy may obtain prerequisites before a dependent run or select producers after a blocked run. Initial checks, condition form, run relationships, limits, and protection against cycles and repeats remain |
| B2 | Common execution contract | Partially accepted | Automatic and explicitly requested runs have equal standing. An accepted run blocked by an unmet information requirement reports partial results and ends; any later attempt is a new run. Refine terminal outcome mapping and combinations of results, errors, blockers, and cancellation |
| B3 | Concurrency and resources | Open | Define permitted concurrency, waiting or rejection, and load limits |
| B4 | Gecko shutdown and restart | Open | Specify cessation, resuming observation, and establishing actual run and resource state |
| C1 | Facts and public environment picture | Partially accepted | Primitive Facts may have subjects different from the run's Check Target or Search Scope; Strategy interprets them and Reconnaissance alone writes typed Subject Records after type-specific acceptance. Inputs and transient candidates are not subjects. One input can yield several subjects, and several inputs may refer to one subject; uncertain identities are not merged. Provenance distinguishes supporting Input revisions; an old run result does not automatically apply to a new Input revision. A candidate timeout need not create a record. Define type-specific identity and acceptance, record schema, provenance details, and Capability evidence references |
| C2 | Public-information applicability and staleness | Partially accepted | A known negative result, stale information, and absent information remain distinct. Subject acceptance `ACTIVE`/`INACTIVE` and information freshness `FRESH`/`STALE` are independent; TTL alone cannot establish inactivity, and deletion is separate. Define type-specific transitions, comparison, replacement, conflicts, and effects on Capability availability |
| C3 | Gecko state | Partially accepted | Reflects all current Inspection work. Refine waiting, child work, and uncertainty |
| C4 | Result retention | Partially accepted | A candidate timeout Fact may be transient without an individual historical record; the search may publish bounded aggregate diagnostics. A directly invoked focused check retains an Operation run and minimum accepted-request record. Subject deletion does not automatically follow staleness or inactivity. Inventory acknowledges application of user Input changes to current state without per-change durability; optional Zenoh Storage may persist published Inputs and Subject Records. Define restore and Storage-unavailable behavior, explicit or policy cleanup, detailed report retention, diagnostic size limits, and artifact and cache responsibilities |
| D1 | Inspection catalog and Capability descriptions | Partially accepted | A caller can supply a Check Target without prior discovery or registration to a supporting Inspection; the Camera Inspection supports three invocation forms. Clients can read the fixed Inspection catalog; dynamic registration and change observation are outside the initial contract. Define descriptions of supported inputs and parameters, applicability, validation, and the distinction from advertised Capabilities |
| D2 | Run invocation and management | Partially accepted | The main client scenario observes automatic work without a direct call; explicit invocation and management use the same Inspection/run contract and are not developer-only; `operation.id` identifies each Inspection run. Complete the acceptance, reading, observation, cancellation, retry, and access policy profile |
| D3 | Late connection and reconnection | Partially accepted | Clients can read and observe stored Inputs, Subject Records, Inspection runs, and current work; the fixed catalog needs only reading. Define reconciliation of reading and subscribing, snapshot order, and disclosure of gaps |
| E1 | Minimum check set | Partially accepted | One Camera Inspection covers general discovery, scoped discovery, and a specific source address; search and focused Strategies can reuse an address-check Primitive, whose timeout Fact need not create a public Camera record or individual historical entry. Select remaining domain profiles for discovery, access or environment, and load; define results and criteria |
| E2 | Lower-level contracts | Partially accepted | Inventory owns the Inspection executor and domain work. Gecko provides the environment and controls resource grants. Adapters perform concrete actions and release what they acquire. Identify the processing components covered by [Gecko's Docker rule](../../../docs/2-gecko-inventory/model.md#12-docker-for-processing-components) and define adapter interfaces, resource admission and sharing, cancellation and shutdown propagation, and failure mapping |
| E3 | Information for planning and readiness | Open | Refine the boundary between Inspection measurements and composition readiness conclusions |
| F1 | Near-term scope and 1.x horizon | Open | Consider §5 candidates and define obligations and directions |
| F2 | End-to-end architecture review | Open | Walk through the scenario and variants using agreed A–E contracts |
| F3 | Future implementation tasks | Partially accepted | Operation is in the [foundational module catalog](../../../docs/core-modules.md); Inventory has its own development and version line, with Reconnaissance and Inspections inside it and Gecko integration as a dependent task. Concrete packages and validation criteria remain to be defined |
| F4 | Passing requirements down | Open | Consolidate active rules and prepare D3–D4 requirements |

After every accepted decision, update the corresponding row and §4.1 details. Preserve reasons and alternatives in [history](history.md); active rules belong in the model or contract. The next planned block is **A2–A3: remaining data lifecycles and responsibility map**, using the accepted public contract surface.

## 1. Goal and Depth of Work

D2 produces an agreed Gecko / Inventory architecture: entities, responsibility, interaction boundaries, required behavior, and extension directions. It must make clear the versioned Inventory contract consumed by Gecko, which contracts to pass to lower levels, which assumptions to test on the upward pass, and how to divide future implementation into small agent tasks.

Develop the entire layer in terms of responsibilities and relationships. For the nearest local scenario, define inputs, results, states, errors, and retries in enough detail that independent implementations agree on contract meaning. For subsequent 1.x, record the need, possible extension, and affected boundaries. Assign future release numbers after selecting scope; Mesh / App 2.0.0 and 3.0.0 directions remain the project's broader horizon.

At this pass, evidence consists of scenario and contract consistency. Performance, transport guarantees, and recovery guarantees are validated by experiments after descending. Each significant assumption receives a validation method and return step. Language, SDK, storage, exact keys, numeric limits, and the full message set need selection now only if they change an architectural boundary.

Common lifecycle, API, and accounting design questions are owned by the [Operation register](../../operation/spec/status.md). B2, B4, C4, and D2–D3 here refine Inspection use of that contract, domain facts/resources, and integration requirements; they do not maintain a second common design.

This file tracks Inventory decisions and the D2 work order, including Gecko integration. Active rules reside in the [Inventory contract](model.md) and the [Gecko runtime model](../../../docs/2-gecko-inventory/model.md).

## 2. Basis and Scenarios

The basis is already selected: [Gecko starts → Reconnaissance starts Inspections → Inspections report results → Reconnaissance derives public subject information and selects subsequent checks → a client connects and observes](../scenario.md). The main scenario needs no direct Inspection call; this is a design lens, not a restriction on callers or the Inspection API. Explicit invocation and management are scenario variants, illustrated with developer tooling. Gecko's state exposes current Inspection work; absence of work does not imply complete information. This plan introduces no mandatory Init/Postinit boundary.

One main scenario is sufficient to begin. Review it with short variants touching different boundaries:

| Variant | Question tested | Branches |
|---|---|---|
| A client connects during work or after completion | How to obtain available public subject information and continue observing | C, D |
| An Inspection ends with a blocker and partial results | How to distinguish execution, check outcome, and Gecko state | B, C |
| A developer's acceptance response is lost; the request is retried | How to find the previous run without a second execution | B, D |
| Conditions change; a new check is performed | How to distinguish old and new public subject information and its applicability | C, D |
| Preliminary and explicitly requested checks compete for one resource | How run admissibility is determined and conflicts exposed | B, E |
| A developer requests cancellation or Gecko restarts | What is known about actual execution, results, and resources | B, C, D, E |

Add variants to the scenario as corresponding rules are accepted. A new independent scenario is needed when a different responsibility or interaction boundary cannot be tested by these variants. A list of devices or error combinations alone does not require separate scenarios.

## 3. Branches and Decision Blocks

A–F denote architectural development branches. They define work and possible delegation areas without creating Git branches at this step. The following tables define the full question scope; accepted parts appear in §4.1. Other parts remain open, with existing accepted rules as constraints.

### A. Entities and Responsibility

**Goal:** obtain a common vocabulary and responsibility map for other branches.

| ID | Decision needed | Outcome |
|---|---|---|
| A1 | Accepted: Inspection is a diagnostic task; Capability is an environment execution possibility; Inspection runs obtain supporting or refuting facts without a required one-to-one mapping | Distinct definitions and corrected model and glossary examples. See [Gecko runtime §2.1](../../../docs/2-gecko-inventory/model.md#21-capability-and-inspection) |
| A2 | Boundaries of Gecko, Inventory, its typed inputs and Subject Records, Reconnaissance, an available Inspection, its Strategy and Primitives, an individual run, and an advertised Capability | Entity map, identifier ownership, and lifecycle responsibility |
| A3 | Which responsibilities belong to Gecko, Inventory and its Reconnaissance Policy, Inspection, or lower-level executors and adapters | Logical component and interaction map; future task boundaries |

**Dependency:** initial Mesh / App requirements. **Done when:** every scenario participant has clear responsibility and the same words do not denote incompatible entities. Concrete process and package division can be refined later.

**Subject Identity Resolution — working name and mechanism sketch, not yet an accepted contract.** Reconnaissance needs a type-specific decision after an Inspection supplies evidence for a candidate: does the candidate describe an existing accepted subject, a distinct subject, or an unresolved identity? This is distinct from deciding whether the candidate meets the type's admission criteria. A possible sequence is: interpret the Inspection result, assess type-specific acceptance, compare the accepted candidate and its evidence with existing Subject Records, then update a matched record or create a separate record where justified. An unresolved match must not silently merge records. Input IDs, Input revisions, a shared search area, and a failed address attempt alone are not proof of subject identity. The comparison may use type-specific stable references, observed properties, and conditions; the initial Camera subject is an accessible source, not an assumed physical camera. The exact evidence, treatment of an accepted but unresolved candidate, stable Subject Record ID assignment, and cross-run reconciliation remain A2/C1 decisions. Naming this responsibility does not require a separate service, public API, or universal matching algorithm.

### B. Inspection Runs and Execution

**Goal:** define how work starts and ends, including preliminary check chains.

| ID | Decision needed | Outcome |
|---|---|---|
| B1 | How Reconnaissance Policy selects initial and subsequent Inspections from available results and diagnostic context | Run, context transfer, and run relationship rules; protection against infinite chains and unintended repeats |
| B2 | How automatic and explicitly requested runs share a contract; how results, errors, blockers, and cancellation combine | Execution contract applying Operation Report; a negative domain answer is distinct from an execution error |
| B3 | Which concurrent runs are allowed; how busy resources and heavy checks are handled; what current work means during waiting or a child run | Admission and observable state rules; queue or rejection choice where it changes client behavior |
| B4 | What happens to runs and their resources during Gecko shutdown and normal restart | Cessation and recovery boundary, unknown outcome, and responsibilities for establishing actual state |

**Dependency:** A. **Done when:** each scenario variant clearly identifies who accepts the request, executes the work, and establishes its outcome. Mesh / App already requires protection against repeating accepted requests after normal restart; the persistence mechanism remains to be validated.

### C. Public Subject Information and Gecko State

**Goal:** define what a client knows about the environment and current work, including after an Inspection completes.

| ID | Decision needed | Outcome |
|---|---|---|
| C1 | How individual run results form typed public Subject Records and provide evidence for advertised Capabilities; who publishes and updates these | Subject Record contract: type, subject, source, run association, conditions, limitations, and Capability evidence references |
| C2 | How results of different checks on one subject compare; what happens with changed conditions, conflicts, or staleness, including effects on Capability availability | Public-information applicability and replacement rules; unknown, negative, and stale results distinguished; Capability revision or withdrawal rules |
| C3 | How Gecko state reflects current Inspection work and uncertainty without becoming a discovery completeness assessment | Gecko state semantics and relation to run reports; consistency with B3–B4 |
| C4 | What a client can obtain after run completion, report deletion, or restart; how transient Primitive Facts, Subject Records, reports, artifacts, and cache differ | Retention and explicit unavailability obligations; storage-subscriber and artifact ownership boundaries |

**Dependency:** A; C3–C4 require B decisions. **Done when:** a late client can interpret available public subject information and its origin and limitations. An explicit new check request executes again under the active model rule; useful cache does not substitute for that run.

### D. Client API and Observation

**Goal:** connect discovery of available actions, invocation, and result retrieval into an understandable client contract.

| ID | Decision needed | Outcome |
|---|---|---|
| D1 | How clients and developer tooling discover available Inspections, applicable subjects, accepted parameters, and advertised Capabilities as distinct descriptions | Inspection catalog and explicit invocation semantics; Capability descriptions and their evidence references |
| D2 | How explicit request and management, run identity, report reading, and automatic result observation relate | A domain profile of the common operation protocol, including `request_id` conflict, unavailable reports, and eventual access policy |
| D3 | How a client obtains current state and continues observation on late connection and reconnection | Requirements for read/subscription reconciliation, snapshot order, and gap disclosure |

**Dependency:** A, B, C. **Done when:** client actions and the meaning of each response can be described without selecting concrete Zenoh keys. Use the [Operation module contract](../../operation/spec/model.md); transport guarantees are passed to U2/U1 for validation.

### E. Domain Checks and Lower-Level Boundaries

**Goal:** connect the model to a small real check set and prepare the next downward step.

| ID | Decision needed | Outcome |
|---|---|---|
| E1 | Which minimum check set demonstrates discovery, access or environment validation, and concrete load | A small set of domain profiles with inputs, results, and criteria; diagnostic load and operational execution boundaries |
| E2 | Which operations Inspection obtains from runtime, adapters, Line / Point / Edge / View, and [Block / Anchor / Director](../../../docs/3-block-anchor/model.md); who owns temporary resources | Requirements down: execution, observation, errors, cancellation, release, and sharing |
| E3 | What Inspection information goes to planning and readiness checks, and which conclusions remain theirs | Explicit boundary between measurement, result applicability, and readiness of the selected composition |

**Dependency:** A; domain profiles are refined with B and C, final handoff follows D. **Done when:** lower levels have concrete requirements and future experiment criteria. The full Point, Block, and end-to-end App set is selected at D3–D4; D2 need not settle their architecture in advance.

### F. Reconciliation, Evolution, and Implementation Tasks

**Goal:** combine branch results into a consistent architecture with a clear continuation.

| ID | Work needed | Outcome |
|---|---|---|
| F1 | Reconcile near-term and future 1.x scope under §5 | Obligations, directions, and extension points |
| F2 | Walk through the main scenario and §2 variants; check neighboring documents | Corrected contradictions and return questions with assigned steps |
| F3 | Divide future implementation along agreed boundaries | Work packages with input contracts, dependencies, outcomes, and validation methods |
| F4 | Consolidate active rules and pass requirements down | Updated model, necessary contracts, D3–D4 requirements, and a development cycle entry |

**Dependency:** A–E. **Done when:** §7 criteria are met. Prepared implementation tasks are refined on the upward pass after lower-level experiments.

## 4. Order and Decision Recording

1. Continue A2–A3 using accepted A1: distinguish Inventory input, accepted Subject Record, Inspection, Inspection run, Capability, and Primitive Fact, then define type-specific identity, admission, entity lifecycles, and responsibility.
2. Develop B and C, reconciling Gecko state and run lifecycle. E1 domain check candidates can be prepared alongside this work; the final set depends on accepted boundaries.
3. Use B and C to define D client interactions and complete E requirements.
4. Perform F: review the scenario and 1.x perspective, and obtain tasks for further descent and the upward pass.

The plan permits starting without answering every question in advance. A dependent block is not complete while a decision material to it remains open. For a new question, first determine whether it changes responsibility or observable behavior; direct mechanism details to the relevant experiment.

A short decision record is sufficient: **ID → question → significant alternatives → accepted rule → reason → affected documents → open hypothesis and validation step**. Keep alternatives and reasons in history, active rules in the model or contract. Work statuses: `open`, `under discussion`, `partially accepted`, `accepted at the model level`, `deferred until a specified step`. `partially accepted` requires the accepted part and remaining questions. All items' current state appears in the [progress table](#d2-progress). Code validation is recorded separately on the upward pass.

### 4.1. Accepted Parts of Decisions

The October–December decisions established the diagnostic task, its run identity, input forms, internal Strategy and Primitive, Reconnaissance Policy, and Primitive Fact meaning. At the time the task was called Inspection, and Reconnaissance was treated as the versioned subsystem. On December 7, [Inventory and Inspection](history.md#2026-12-07-inventory-and-inspection-boundaries) replaced that boundary and vocabulary: Inventory is the versioned subsystem, Reconnaissance is its active selector and Subject Record writer, and Inspection is the addressable task. The [current model](model.md#1-inventory-reconnaissance-and-inspection) owns the active rules; [decision history](history.md) preserves the earlier terms and alternatives. A partial decision does not close its entire block.

| ID | Accepted at the model level | Remaining open questions |
|---|---|---|
| A1 | Inspection is a diagnostic task, Capability is an environment execution possibility, and Inspection run is an execution through Operation; results can support or refute availability without a required one-to-one mapping; vocabulary is reconciled | None within the terminology decision. Identifiers and lifecycles remain in A2, evidence and publication/freshness rules in C1–C2, and client descriptions in D1 |
| A2 | Inventory is the separately versioned domain subsystem containing typed inputs, Reconnaissance, Inspections, and accepted Subject Records; Fact is a Primitive result and no Observation or Finding layer is required; Inspection is the addressable task with a Check Input selected Strategy and concrete Primitives; an Inspection run uses `operation.id`; a caller can supply an unregistered Check Target; one Camera Inspection supports general search, scoped search, and a source address; input identity does not establish subject identity; a user Input changes live with stable identity and increasing revision | Inventory version scheme; typed-input schema, default Input behavior, and remaining lifecycle details; the proposed Subject Identity Resolution responsibility, type-specific matching evidence, uncertain-match handling, and admission; Strategy binding, Primitive result shape and reuse; record provenance, applicability, storage, and retention in C1–C4 |
| A3 | Gecko runtime depends on a compatible Inventory public contract and supplies integration; Inventory owns current typed Inputs and Subject Records, accepts validated user Input changes, and publishes public state; Reconnaissance Policy selects and starts Inspections, and Reconnaissance alone writes Subject Records; Inventory's Inspection executor owns Strategy and Primitive orchestration; Operation supplies common run mechanics; Gecko supplies the host, resource grants, and adapters; optional Zenoh Storage may persist publications without owning domain decisions or gating each change; the Inspection catalog is fixed by the running Inventory implementation | Compatibility declaration; access policy and default Input ownership; detailed executor/adapter interface and failure and cancellation handoff |
| B1 | Reconnaissance may initiate ordinary Inspection chains after Gecko startup; available Inspections describe necessary subject information and applicability conditions; as results appear, Reconnaissance Policy selects subsequent checks considering these conditions and diagnostic context; automatic selection is the main scenario lens; unmet information requirements identify needed kind, subject, and applicability rather than a named predecessor Inspection; Policy may obtain prerequisites before a dependent run or select producers after a blocked run; Inspections do not invoke each other directly; run origin is preserved | Initial Inspection selection, concrete requirement and applicability forms, producer selection, run relationships, diagnostic depth and load, protection against cycles and unintended repeats; validate the accepted behavior at U2 |
| B2 | Automatic and explicitly requested runs share an execution, observation, results, and cancellation contract; a caller can request cancellation of a preliminary check and start additional chains; a run blocked by a discovered unmet information requirement reports partial results and ends, with any later attempt receiving a new `operation.id` | Complete contract for terminal outcome mapping, results, errors, blockers, and cancellation together, cancellation propagation to child runs, and partial results after cancellation |
| C1 | A Primitive Fact's subject need not equal the run's Check Target or Search Scope; a discovery run can produce Facts about several targets; Strategy interprets them and only Reconnaissance writes Subject Records after type-specific acceptance; a candidate timeout need not create a record; multiple inputs can refer to one verified subject without automatic uncertain merges; provenance distinguishes supporting Input revisions and an old run result is not automatically evidence for a new revision | Type-specific identity and acceptance, record schema, provenance detail, conditions and limitations, and Capability evidence references |
| C2 | A known negative result, stale information, and absent information remain distinct; Subject Record acceptance `ACTIVE`/`INACTIVE` is independent of freshness `FRESH`/`STALE`; TTL alone cannot establish inactivity; an Input change can stale information based on its old revision but cannot itself prove inactivity | Type-specific transition and freshness criteria, result comparison and replacement, conflicts, and Capability revision or withdrawal |
| C3 | Gecko state reflects current Inspection work regardless of initiator; cancelling and adding checks change current work without a separate preliminary-check completion stage | Exact waiting, child work, and uncertainty semantics; consistency with B3–B4 |
| C4 | Candidate address timeout Facts may remain transient; aggregate diagnostics may be bounded; direct focused runs retain Operation's minimum accepted-request record; deletion is explicit or controlled by a separate cleanup policy; Inventory current state does not require persistent Storage, and a client acknowledgment means applied in that state, not saved durably; an optional Zenoh Storage subscriber may persist published Inputs and Subject Records | Saved-revision visibility, restoration and restart freshness, Storage-unavailable behavior, cleanup, diagnostic limits, report retention, artifact and cache lifetimes, and direct-run accounting growth |
| D1 | A supported Inspection may accept an externally supplied subject without prior discovery or registration; the Camera Inspection has three invocation forms; the catalog is readable and fixed for a running Inventory implementation, without dynamic registration or change observation in the initial contract | Catalog descriptions of supported subjects and parameters, applicability and validation, and Capability descriptions and evidence references |
| D2 | The main scenario observes automatic work without a direct call; callers can explicitly invoke and manage runs through the common interface, subject to the eventual access policy; `operation.id` is the Inspection run ID in Gecko and Inspection context | Full acceptance, addressing, reading, observation, and cancellation profile, `request_id` conflict, and unavailable reports |
| D3 | Clients can read and observe stored Inputs, Subject Records, Inspection runs, and current Inventory work; Inventory version, supported Input types, and the fixed Inspection catalog are readable without live catalog observation | Read/subscription reconciliation, snapshot order, gap disclosure, and observation after restart |
| E1 | Camera discovery and an addressed camera check share one Inspection with no input, Search Scope, or a specific source address; search and focused Strategies can reuse an address-check Primitive; a candidate timeout Fact may remain transient without a public Camera record or individual historical entry | Remaining minimum check profiles; Camera Inspection results, supported search areas, applicability, and success criteria |
| E2 | Inventory's Inspection executor owns domain orchestration; Gecko controls resource grants and provides adapters; adapters perform technical actions and release resources they acquire | Concrete adapter operations, busy-resource admission and sharing, cancellation and shutdown propagation, and failure mapping |

Scenario review: [a public Device update satisfies the next check's conditions, a Strategy needs subject information, and an explicit caller changes current work](../scenario.md). At U2, validate in code that Reconnaissance can start an applicable check from a partial Inspection result, a client can observe without direct invocation, a blocked accepted run ends with partial results, any later attempt has a new identity, and explicitly requested chains appear in Gecko state under the same rules. This is a model decision without an experiment so far.

## 5. The 1.x Horizon

This table provides design perspective without approving future features or release order. During F1, each candidate receives a decision: include in near-term scope, retain as a direction, or exclude with a reason.

| Scope | Under consideration | Boundaries to consider now |
|---|---|---|
| Near-term core | One Gecko, automatic preliminary chains, current Inspection work, partial public subject information, late observing client, explicit invocation, and minimum domain checks | Inspection/run/Capability distinction, record/source association, common protocol, resource conflicts, and normal restart |
| Subsequent 1.x: new checks | New Devices, environments, adapters, and load methods; Inspections with new parameters and results | Catalog, domain profiles, and client compatibility. Loading external code and plugins requires a separate decision |
| Subsequent 1.x: subject-record updates | More convenient addressed rechecks, staleness handling, and changed environment conditions | Record origin and result applicability. Automatic triggers and periodic checks are separate candidates |
| Subsequent 1.x: diagnostic work management | Richer priorities, load limits, composite check observation, and artifact handling | Admission contract, resource ownership, and independence of domain reports from execution mechanisms |
| Longer-term Mesh horizon | Multiple Gecko instances and dynamically changing environments under Mesh / App | Addresses and public subject records belong to a particular Gecko; the local model does not promise distributed Inspection execution |

Mandatory current protocol properties, including safe retries and behavior after normal restart, remain in the near-term core. 1.x extensions do not justify deferring already accepted obligations. Persistent Observer and automatic App restructuring retain Mesh / App version boundaries.

## 6. Documents and Future Delegation

After development, the model contains an entity and responsibility map, concise accepted rules, and links. Move a detailed contract to a separate file when its size justifies it. Expected contract areas: Inspection execution, public subject information and Gecko state, and client interactions. Create files as content develops; format requirements down and return questions under the [cycle rules](../../../docs/development-cycle.md#32-level-file-format).

The first approved foundational module is [Operation](../../../docs/core-modules.md), shared by Inventory Inspection runs and App operations. Inventory is an independently developed and versioned domain subsystem, with Gecko runtime integration depending on its compatible public contract. Its design and prototyping can proceed before D2 is complete; integration validation remains part of U2/U1. Possible implementation packages follow the branches but are refined after A3: typed inputs and Subject Records; Reconnaissance Policy and Inspection catalog; Inspection integration with Operation and run relationships; Gecko state, API, and observation; domain Inspections and adapters; integration checks. These are responsibility-area candidates rather than approved code packages.

Each coding-agent task must contain:

- a link to the agreed contract and dependent decisions;
- a concrete outcome and change scope;
- inputs and outputs connecting it to other tasks;
- dependencies and integration order;
- an observable acceptance criterion and significant failure checks;
- hypotheses the agent must test and feed back into the architecture.

Independent areas can be delegated after their interfaces are agreed. If several tasks must still invent their shared interface independently, the delegation boundary is not ready. Actual agent assignment and branch creation occur when moving to those tasks.

## 7. D2 Completion Criterion

- Gecko / Inventory entities, responsibility, and boundaries are unambiguous.
- Accepted contracts explain the main scenario and significant variants, including partial results, retries, cancellation, and normal restart.
- Every A–E decision has an accepted rule or justified deferral with a validation step. An open question changing the next level's contract is not hidden as an implementation detail.
- Near-term scope is defined and 1.x directions considered; future capabilities do not implicitly expand current obligations.
- Concrete requirements are passed to lower levels, with testable hypotheses and implementation packages prepared for the upward pass.
- The model, scenario, and Mesh / App requirements agree; D2 is marked complete at the design level. Experiments and code continue through the common cycle after descent.

**Current next step: A2–A3 — Gecko/Inventory compatibility declaration and remaining Input/Subject identity details; B/E execution mechanics remain within D2.**
