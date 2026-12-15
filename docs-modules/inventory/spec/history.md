# Gecko / Inventory: Decision History

See the [Inventory contract](model.md) and [Gecko runtime model](../../../docs/2-gecko-inventory/model.md) for active rules and the [D2 plan](status.md) for decision scope and status. This history records the alternatives and reasons.

Earlier entries use the current term Inspection for readability. The task was called Axis / Axes initially and Probe from October 28 through December 6, 2026. Dates, decision scope, and the original naming choice below are preserved.

## 2026-12-09: Inspection Execution Ownership

**ID:** parts of A3 and E2. **Status:** execution ownership accepted at the model level; concrete resource and adapter contracts remain open.

**Question:** does Gecko implement each Inspection's Strategy, or does Inventory own its domain executor while Gecko supplies the execution environment?

**Significant alternatives:** place Strategy execution in Gecko; make Operation choose and interpret diagnostic steps; or let Inventory implement the Inspection executor and obtain technical services through Gecko-provided adapters.

**Choice:** Inventory owns the Inspection executor, including Strategy selection and Primitive orchestration for an accepted run. Reconnaissance selects automatic Inspections and alone writes Subject Records from applicable results. Explicit and automatic invocations use the same Inspection/Operation run contract. Operation owns common acceptance, identity, retry, cancellation-request, report, and observation mechanics without domain interpretation. Gecko composes the components, exposes the instance API, provides environment services and adapters, controls access to resources it supplies, and advertises Capabilities from applicable public information. Adapters perform technical actions, return their outcomes, and release resources they acquire; they do not decide Subject Record acceptance. This defines logical responsibility, not a process or package structure.

**Reason:** Inventory can evolve its Inspections independently when Gecko does not implement each Strategy. Operation remains reusable across domains, while Gecko retains control of its environment and resource access.

**Open questions:** Inventory/Gecko compatibility declaration, detailed executor and adapter interfaces, admission and sharing for busy resources, cancellation and shutdown propagation, and error and resource-release reporting.

**Validation:** at U2, execute the focused Camera Inspection through Operation and a Gecko-provided technical adapter; verify that the Inventory executor composes the domain result, Operation reports the run, and Reconnaissance alone updates an accepted camera Subject Record. Exercise cancellation and resource release in the lower-level experiment.

## 2026-12-08: Optional Inventory Persistence Boundary

**ID:** parts of A3 and C4. **Status:** current-state authority and optional persistence accepted at the model level; recovery and durability details remain open.

**Question:** is Zenoh Storage a required authority for each Inventory update, or an optional way to retain published state across restarts?

**Significant alternatives:** wait for a Storage confirmation before acknowledging every user Input change; write directly to a database from Inventory; or let Inventory own its current state and optionally persist its publications through Zenoh Storage.

**Choice:** Inventory applies accepted user Input changes to its current state and acknowledges that application. Reconnaissance remains the only writer of Subject Records. Inventory publishes public state; an optional Zenoh Storage subscriber may persist Inputs and Subject Records for later restoration. Inventory does not require Storage to operate or synchronously wait for it on each change. A client acknowledgment does not claim that the new revision has been durably stored. Without persistence, user Inputs and Subject Records have no restart-survival promise. Operation's independent run/accounting durability requirements remain in force.

**Reason:** persistence is a deployment option for reusable Inventory state, not the purpose or authority of Inventory. A pub/sub publication alone provides no per-change Storage acknowledgment; requiring one would couple ordinary updates to a separate persistence service. A direct database dependency is unnecessary for the accepted current-state contract.

**Open questions:** how persistence availability is described to clients, how the saved revision becomes observable if needed, restoration order and freshness after restart, behavior when Storage is unavailable, and cleanup of persisted data.

**Validation:** at U2, apply Input revisions and publish Subject Records with and without Storage; verify the live client contract in both cases, restoration from the configured persistent backend, and explicit handling of a missing or lagging subscriber.

## 2026-12-08: Public Inventory Actions and Live Input Revision

**ID:** parts of A2, A3, C1–C4, and D1–D3. **Status:** public action surface and live user Input revision accepted at the model level; detailed schemas, access, persistence, and observation semantics remain open.

**Question:** which Inventory data can clients read, change, or observe, and does editing a user Input replace its identity or require restarting Gecko?

**Significant alternatives:** expose direct create/update/delete on every public object; treat user Input edits as new Inputs; require restart to apply Input changes; dynamically register Inspections; or separate client-writable Inputs from Reconnaissance-owned Subject Records and a fixed Inspection catalog.

**Choice:** clients can read the Inventory contract description, Input types, Inputs, Subject Records, the fixed Inspection catalog, Inspection run reports, and current work. They can create, edit, and delete user Inputs, start Inspection runs, and request run cancellation. They can observe changing Inputs, Subject Records, runs, and current work. Subject Records have no direct client write API; Reconnaissance remains their only writer. The Inspection catalog is fixed by the running implementation and is not dynamically registered or observed in the initial contract. Gecko remains the publisher of Capabilities. The action matrix is in [model §2](model.md#2-public-inventory-contract).

An edit keeps the user Input's identity and increments its revision while Inventory is running. Reconnaissance notices the accepted change and re-evaluates relevant checks. A run for an older revision remains its own report but is not automatically evidence for the new revision. Subject provenance distinguishes supporting Input revisions; a change can stale affected information without proving the subject inactive or removing support from other Inputs. Supported Input types and schemas belong to Inventory's versioned contract; dynamic type registration is not required. Acknowledged domain requests govern user Input changes and Inspection starts; this decision does not select Zenoh keys or serialization.

**Reason:** clients need an understandable action surface, while record acceptance remains controlled by verification. Stable Input identity supports editing an existing configuration; revisions keep old runs and evidence from silently applying to new contents. Static Inspection implementations avoid a plugin-registration contract in the initial version.

**Open questions:** Input validation, access control, default Input ownership, concurrent edit rules, deletion and provenance effects, recheck timing, persistence and restart, exact contract/version compatibility, observation reconciliation, and wire mapping.

**Validation:** at U2, update a user Input during an Inspection run and confirm that the old run remains observable without automatically validating the new revision. Verify that a Subject Record supported by another Input is not deleted when the first Input changes, and that the new Input value can be checked without restarting Gecko.

## 2026-12-07: Inventory and Inspection Boundaries

**ID:** parts of A2, A3, C1–C4, D1, and E1. **Status:** names, ownership boundary, and basic lifecycle distinctions accepted at the model level; type-specific criteria and concrete contracts remain open.

**Question:** did the former task name describe an individual diagnostic task or the whole system that retains inputs and reusable subject information?

**Significant alternatives:** retain the former name despite its collision with GStreamer terminology; rename only the task while keeping Reconnaissance as the whole subsystem; or name the whole versioned subsystem Inventory and its addressable diagnostic task Inspection.

**Choice:** Inventory is the separately developed and versioned subsystem consumed by Gecko and the name of this level. It holds typed inputs supplied by users or by startup defaults and accepted subjects as Subject Records. Reconnaissance is Inventory's active selection and record-writing part; only it writes Subject Records. An Inspection is an addressable diagnostic task with a Strategy and Primitives; its runs use Operation. Input identity does not establish subject identity. Type-specific verification and acceptance precede Subject Record creation; one input may yield several subjects and several inputs may refer to one subject. The first Camera subject is the verified accessible source rather than an assumed physical-camera identity. Unverified candidates and transient addresses enumerated in a search are not registered subjects or stored inputs.

**Lifecycle choice:** acceptance (`ACTIVE`/`INACTIVE`) and information freshness (`FRESH`/`STALE`) are independent. Time can make information stale but not prove inactivity; a timeout alone need not deactivate a subject. Inactivity requires a type-specific reason or explicit action. Deletion is explicit or follows a separate cleanup policy, not an automatic transition after TTL. Exact criteria and persistence remain open.

**Reason:** the system retains reusable information beyond one discovery run, while the task name must not overlap with GStreamer's diagnostic API vocabulary. Separating input, verified subject, acceptance, and freshness avoids turning an unanswered candidate into a registered entity or treating old information as proof of absence.

**Superseded interpretation:** previous entries treated Reconnaissance itself as the independently versioned subsystem and used the former name for the addressable task. Their run behavior and Operation boundary remain unless this entry changes them.

**Affected documents:** model revision 0.31, scenario, D2 plan, concept map, Mesh / App requirements and model, Operation consumer references, development cycle, and navigation. At that revision the D2 folder was renamed, and Inventory documentation still lived in the combined D2 model.

**Open questions:** Inventory version scheme and compatibility; typed-input schemas and lifecycle; type-specific subject identity and acceptance; precise update, provenance, freshness, inactive, and deletion rules; persistence and restart behavior; Inspection catalog and run contracts.

**Validation:** at U2, store a user camera address and a default search input, verify candidates before creating Subject Records, reconcile duplicate paths to one verified source, and distinguish stale from inactive after an unsuccessful recheck.

## 2026-12-05: Primitive Facts and Public Subject Information

**ID:** parts of A2, A3, B1, C1–C4, and E1. **Status:** the Fact terminology correction and Subject Record name are accepted at the model level; the record shape is a working model with schema and persistence decisions open.

**Question:** do Primitive results, run-report findings, independently published Facts, and public environment data require distinct domain entities, or did those names describe the same data at different stages?

**Significant alternatives:** keep `Fact` as a separately published assertion promoted from a `Finding`; require a universal typed outcome with observations from every Primitive; or use `Fact` for the concrete result of a Primitive and let Strategy interpret it in the Inspection context.

**Choice:** `Fact` names the concrete result of a Primitive. A completed check of an address may return the address and timeout as a Fact; the Strategy knows why it called that Primitive and assigns the domain meaning. A Primitive needs a concrete result shape adequate to distinguish completed checks from failure and cancellation, but no universal typed outcome wrapper or `Camera` type. There is no required `Observation` or `Finding` entity and no Fact-to-Finding promotion stage. Strategy composes domain results and possible typed subject updates; Inspection publishes its run report. **Subject Record** is the accepted name for Reconnaissance's typed public information about a subject, derived from Inspection results. A timeout Fact in a search may remain transient, with no public Camera record or individual historical entry. Operation continues to provide the Inspection run/report lifecycle, not Subject Record ownership. The active rules are in [model §§3–6](model.md#3-purpose-and-invocation-form).

**Reason:** the earlier use of `Fact` for an independently published entity collided with its use for a Primitive's concrete output. The extra `Observation` and `Finding` layers did not add a necessary responsibility. A run report still exists with zero Facts because it records the attempt and outcome. Public subject records can group Camera, Device, or driver information and apply type-specific freshness rules without retaining every raw Fact.

**Superseded interpretation:** the November 8 decision below treated Fact as independently accessible apart from a report; subsequent December 4 wording made Primitive observations distinct from Facts. Those entity and promotion claims are superseded. The accepted distinctions between a run's Check Input and the subject of its resulting data, between run report and public reusable information, and between missing and negative information remain.

**Affected documents:** model document revision 0.30, scenario, D2 plan, Mesh / App requirements and model, concept map, Operation domain example, and development cycle log.

**Open questions:** exact Primitive result shapes and cardinality; Strategy result and Subject Record update schemas; Subject Record identity, type set, provenance, field-level freshness, and update authority; whether a storage subscriber persists and restores records, and how restored data is marked until revalidated. The working public shape does not mandate a storage or publication mechanism.

**Validation:** at U2, return a timeout Fact from an address-check Primitive, use it transiently in a scoped Camera search without a per-address public record, and report a focused address check with zero public subject updates. Publish typed records from successful checks and verify that their subjects and provenance remain distinct from each run's Check Input.

## 2026-12-04: Primitive Outcomes and Address-Check Retention

**ID:** parts of A2, C1, C4, and E1. **Status:** accepted at the model level; concrete result schemas and retention limits remain open.

**Question:** must one Primitive invocation yield one Fact, and should unanswered candidate addresses in a search become retained negative Facts or individual historical records?

**Significant alternatives:** require one Fact per Primitive call; return a bare `null` when nothing is found; retain every unsuccessful candidate address; or return a typed internal outcome and promote observations selectively.

**Choice:** one Primitive invocation has one typed internal outcome with zero or more observations. A no-observation outcome, such as an address timeout, remains distinguishable from execution error or cancellation. A Primitive does not publish Facts directly. An unanswered candidate address within a search produces no Fact, separate Inspection/Operation run, or individual historical record. A search Strategy may expose bounded aggregate diagnostics. A directly invoked focused Camera Inspection still has its own Operation run and report; detailed report retention remains separate from the minimum accepted-request record. The active rules are in [model §3](model.md#3-purpose-and-invocation-form), [§4](model.md#4-data-blockers-and-reports), and [§9](model.md#9-limited-reconnaissance-in-100).

**Reason:** atomicity of a diagnostic step does not prescribe how many observations it returns. A typed no-observation outcome preserves the reason without asserting that a camera is absent. Avoiding per-candidate Facts and records prevents address scans from filling the fact store and history with transient failures. The accepted Operation retry record for an explicitly invoked run remains a separate contract.

**Affected documents:** model document revision 0.29, scenario, D2 plan, and development cycle log. This decision does not settle promotion of other findings to Facts or detailed report retention periods.

**Open questions:** concrete Primitive outcome schema and reason codes, aggregation and diagnostic size limits, promotion criteria for positive or informative negative observations, detailed report retention, and accounting growth for repeated direct Inspection runs.

**Validation:** at U2, run a scoped camera search over many unanswered addresses and a few responsive ones; confirm bounded diagnostics, no per-candidate Fact or Operation run, and partial findings where useful. Invoke a focused address check directly and confirm its report and minimum request record remain distinct.

## 2026-12-04: Strategy Selection and Unmet Requirements

**ID:** parts of A2, B1, B2, and C2. **Status:** accepted at the model level, with contract details and validation open.

**Question:** how is a Strategy selected, and how does it communicate missing Facts or Primitives without turning cross-Inspection relationships into hard dependencies on named predecessor runs?

**Significant alternatives:** select a Strategy according to currently available Facts; make each Strategy depend on completion of named Inspections; or select by Check Input and describe unmet data requirements independently of their producers. An accepted run could wait for another Inspection or end and allow a later new run.

**Choice:** the initial Inspection contract selects one Strategy unambiguously from a normalized Check Input; several input forms may select the same Strategy. The Strategy distinguishes readiness, missing or unusable Facts, and unavailable Primitives. A Fact requirement names the needed information, subject, and applicability or freshness conditions, not a predecessor Inspection. A negative Fact and a stale Fact remain distinguishable from a missing Fact. Reconnaissance Policy may obtain known prerequisites before starting the dependent Inspection. If an accepted run cannot complete because it discovers an unmet Fact requirement, it reports a blocker and partial results, then ends. Policy may start a producer and later create a new dependent run. An explicit caller uses the same mechanism. The active rules are in [model §3](model.md#3-purpose-and-invocation-form) and [§6](model.md#6-preliminary-inspections-and-check-chains).

**Reason:** input-based selection keeps the Inspection contract predictable; data requirements let Policy find a suitable producer without coupling one Inspection to another's identity. Ending an accepted run avoids an implicit waiting state or resumption of an old Operation. A missing Primitive requires an implementation response rather than another discovery chain.

**Affected documents:** model document revision 0.28, [scenario variant](../scenario.md#variant-strategy-needs-subject-information), D2 plan, and development cycle log. The working hypothesis in the entry below is refined by this decision.

**Open questions:** normalized input and requirement schemas, declaration versus runtime discovery of prerequisites, exact report and terminal outcome mapping, producer selection, causal links, admission and cycle limits, unavailable Primitive handling, and future alternative Strategy selection.

**Validation:** at U2, select a Strategy for each Camera input form and a backend check for a GPU; exercise a prerequisite known before Start, one discovered during a run, a negative or stale Fact, and an unavailable Primitive. Confirm that a blocked accepted run ends, preserves partial findings, and any later attempt has a new `operation.id`; repeat with an explicit caller.

## 2026-12-04: Automatic Reconnaissance as the Main Scenario

**ID:** parts of B1, B2, and D2. **Status:** partially accepted at the model level; the missing-data hypothesis recorded here was refined by the decision above.

**Question:** should the main scenario require the client to orchestrate Inspections, and does choosing automatic Reconnaissance for that scenario restrict who may request an Inspection explicitly?

**Significant alternatives:** require direct Inspection invocation in the main client flow; restrict direct calls to developer tooling when the main flow is automatic; or use automatic work as the design lens while keeping a general addressable Inspection contract.

**Choice:** the [main scenario](../scenario.md#scenario-flow) shows a client obtaining useful facts and Inspection results by observation while Reconnaissance selects and starts work. This is a design lens and usability goal, not a client restriction. Explicit invocation and management remain part of Gecko's public Inspection contract under the same run semantics; [the variant](../scenario.md#variant-explicit-inspection-control) uses developer tooling as an example rather than a separate class of operation. The active wording is in [model §6](model.md#6-preliminary-inspections-and-check-chains).

**Reason:** automatic reconnaissance should reduce discovery and configuration work without coupling the Inspection mechanism to one caller type or requiring every use to pass through Reconnaissance Policy. Explicit checks are useful for diagnostics, focused inputs, and repeatable tests.

**Working hypothesis:** a Strategy can report missing fact requirements to Reconnaissance Policy, which may choose an Inspection able to supply them and re-evaluate applicability. Missing Primitives are a different implementation limitation. Requirements refer to data rather than mandatory completion of named Inspection runs. The response form and automatic selection limits are not accepted yet.

**Affected documents:** model document revision 0.27, scenario, D2 plan, Mesh / App model and requirements on lower levels, and development cycle log. Earlier records of direct client invocation remain compatible with the addressable Inspection contract; direct invocation is simply outside the chosen main scenario.

**Open questions:** initial and later automatic triggers, safe selection and load limits, missing-data responses, how an explicit request interacts with automatic work, the eventual access policy, and Operation acceptance or report representation for unmet requirements.

**Hypothesis and validation:** at U2, start preliminary and subsequent runs without a client Inspection call, connect a late client to observe their partial and final results, and use the same Inspection/run contract for an explicit request, lost-response retry, cancellation, and a new request after changed conditions.

## 2026-12-04: Reconnaissance Owns Cross-Inspection Policy

**ID:** parts of A2, A3, and B1. **Status:** partially accepted at the model level.

**Question:** does the policy that selects and starts Inspection runs belong to Gecko itself or to a separately developed and versioned domain subsystem above Inspections?

**Significant alternatives:** keep Inspection selection and its versioning inside the Gecko runtime; recognize a logical grouping without an independent contract; or establish separately developed and versioned Reconnaissance above Inspections with its own Reconnaissance Policy.

**Choice:** Reconnaissance is the separately developed and versioned domain subsystem above Inspections. Reconnaissance Policy is its decision logic for selecting initial and subsequent Inspection runs; Reconnaissance initiates the selected runs. The Gecko runtime depends on a compatible Reconnaissance contract, exposes it through its instance namespace and API, and provides runtime integration. Inspection Strategy remains inside an individual Inspection run and selects Primitives, not other Inspections. The active rule is in [model §3](model.md#1-inventory-reconnaissance-and-inspection).

**Reason:** selecting work across Inspections is reconnaissance behavior, distinct from Gecko's runtime and API responsibilities and from the steps inside an Inspection. Its contract can evolve and be released independently while Gecko declares compatibility. This gives the hierarchy Reconnaissance → Inspection → Strategy → Primitive without requiring another process or changing the common Operation lifecycle.

**Affected documents:** model document revision 0.26, scenario, D2 plan, Mesh / App model, concept map, Operation references, and development cycle log. Earlier references to “Gecko policy” retain the terminology used at their original decision date; this choice refines ownership without changing the rule that Inspections do not invoke each other.

**Open questions:** Reconnaissance version scheme and Gecko compatibility declaration; Policy rule form, initial selection, applicability, limits, run relationships, and cycle protection (B1); fact publication and retention (C1–C4); Gecko integration, executor and adapter responsibilities (A3/E2); deployment and package layout. Independent versioning does not require a separate process, service, or repository, and Reconnaissance remains a domain subsystem rather than a foundational module.

**Hypothesis and validation:** at U2, integrate a compatible Reconnaissance version with the Gecko runtime, start an initial Inspection after Gecko startup, use a partial finding to select and initiate a subsequent Inspection through Reconnaissance Policy, and verify that Gecko exposes both runs and their results through its instance API. This is a model decision without implementation evidence.

## 2026-12-03: Inspection Strategy and Primitive

**ID:** parts of A2 and A3; the Camera Inspection supplies an E1 example. **Status:** partially accepted at the model level.

**Question:** how does one client-addressable Inspection implement different input forms and compose concrete diagnostic work without exposing each small check as another Inspection?

**Significant alternatives:** make each small check a separate Inspection; treat an Inspection as one opaque implementation for every input; or distinguish the public Inspection contract from input-selected Strategies and their Primitives.

**Choice:** Inspection is the top-level client-addressable contract. Inspection Strategy is its internal implementation for a supported form of Check Input and organizes Inspection Primitives. Inspection Primitive is a concrete diagnostic step, atomic from the Strategy's perspective, that can contribute findings and be reused by Strategies. The Strategy's steps remain within one Inspection run and do not receive separate Inspection or Operation run identities. The active rule is in [model §3](model.md#3-purpose-and-invocation-form).

**Reason:** general camera search, scoped search, and an address check remain forms of one Inspection, while their execution can share a concrete address-check step. Separating contract, Strategy, and Primitive explains this reuse and preserves the existing boundary: Gecko policy starts other Inspections; a Strategy organizes its own steps.

**Affected documents:** model 0.24, Camera scenario, D2 plan, and development cycle log.

**Open questions:** exact mapping from input forms to Strategies; Strategy identity, version, binding, and compatibility; Primitive reuse and evidence references; internal failure, cancellation, progress, and resource handling; which Primitive findings become independently available Facts. A Primitive need not be transactional or produce exactly one finding.

**Hypothesis and validation:** at U2, run the Camera Inspection with no input, a Search Scope, and a specific address; verify that search and focused Strategies can reuse an address-check Primitive while the client observes one Inspection run per invocation, including partial findings and one `operation.id`. No implementation or experiment confirms this yet.

## 2026-11-28: One Camera Inspection With Three Input Forms

**ID:** parts of A2, D1, and E1. **Status:** partially accepted at the model level.

**Question:** are camera discovery and a check of a supplied camera address separate client-addressable Inspections, or forms of one Camera Inspection?

**Significant alternatives:** expose separate discovery and address-check Inspections; or expose one Camera Inspection with general search, scoped search, and specific-address invocation forms.

**Choice:** one Camera Inspection supports all three forms. No input requests general search through supported discovery interfaces; a Search Scope limits the area; a specific source address requests a focused check even before Gecko discovers or registers it. The active rule is in [model §9](model.md#9-limited-reconnaissance-in-100).

**Reason:** the requested diagnostic concerns camera sources in each form. The optional Check Input changes the reach of one Inspection; separate discovery and address-check identities are unnecessary for this initial domain contract. The three forms also exercise the distinction between a run's Check Input and the Fact Subject of each result.

**Affected documents:** model 0.23, scenario, D2 plan, and development cycle log.

**Open questions:** exact input representation and validation; supported search areas and interfaces, including default general-search reach; result criteria and limits; source identity and matching an addressed source to a discovered Camera (A2/C1–C2); and mapping Check Input to the common Operation Report `subject` (B2). This decision does not promise exhaustive discovery or choose a concrete Zenoh key.

**Hypothesis and validation:** at U2, invoke the same Inspection in all three forms, including a client-supplied RTSP address before discovery. Verify that each run retains its own `operation.id`, reports the requested input, and associates each independently available Fact with the object it describes. This is a model decision without an experiment.

## 2026-11-23: Names for Check and Fact Roles

**ID:** parts of A2 and C1. **Status:** partially accepted at the model level.

**Question:** should the working English labels for what a run checks and what a Fact describes become the Inspection domain terms?

**Significant alternatives:** leave the labels provisional or accept the four names for the agreed roles.

**Choice:** **Check Input**, **Check Target**, **Search Scope**, and **Fact Subject** are accepted English domain terms with the meanings in [model §4](model.md#4-data-blockers-and-reports). This names the concepts; it does not select API field names or reference encodings.

**Reason:** the four names make the accepted distinction usable in subsequent contracts without using `subject` ambiguously for a run's scope and each resulting Fact.

**Affected documents:** model 0.22, scenario, D2 plan, and development cycle log.

**Open questions:** mapping Check Input to the common Operation Report `subject` field (B2), concrete references and identity for Check Targets and Fact Subjects (A2/C1), and comparison across runs (C2).

**Hypothesis and validation:** at U2, review a discovery run and a focused check for consistent use of the terms in requests, reports, and independently available Facts. Naming itself does not claim implementation evidence.

## 2026-11-23: Distinguish Run Check From Fact Description

**ID:** parts of A2 and C1. **Status:** partially accepted at the model level.

**Question:** does one `subject` term describe both what an Inspection run checks and what each resulting Fact is about?

**Significant alternatives:** use one subject reference for a run and all of its Facts; or distinguish the run's check input from each Fact's subject.

**Choice:** what a run is asked to check and what each resulting Fact describes have different roles. A run may check a particular object or examine a wider area and produce Facts about multiple objects found there. The [model §4](model.md#4-data-blockers-and-reports) uses working English labels to explain these roles; their exact names are not accepted by this decision.

**Reason:** a discovery run can examine one scope and find several Devices. Reusing one `subject` term for the scope and every discovered object obscures the relationship between the run, its findings, and the independently available Facts.

**Affected documents:** model 0.21, scenario, D2 plan, and development cycle log.

**Open questions:** final domain terms and concrete reference formats and identity (A2/C1), the Inspection mapping to Operation Report's common `subject` field (B2), matching the same object across runs and restarts (C2), and which findings become Facts (C1). The working labels select no wire field names.

**Hypothesis and validation:** at U2, run discovery over a scope that yields multiple objects, expose each Fact with its own subject and a link to the supporting run, and verify that a late client can distinguish those objects from the check scope. This decision has no implementation evidence.

## 2026-11-21: Check a Client-Supplied Subject

**ID:** parts of A2 and D1. **Status:** partially accepted at the model level.

**Question:** must Gecko discover or register a subject before a client can invoke an Inspection for it?

**Significant alternatives:** require prior discovery or registration; or let an Inspection that supports client-supplied subjects check one directly.

**Choice:** a client may invoke a supported Inspection for a supplied subject that Gecko has not yet discovered or registered, such as a manually provided RTSP source. Prior discovery or registration is not a general prerequisite. The active rule is in [model §8](model.md#8-inspection-in-geckos-zenoh-api).

**Reason:** a client should be able to check a source it knows about even when limited reconnaissance has not found it. This is consistent with the independent manual-configuration path.

**Affected documents:** model 0.20, scenario, D2 plan, and development cycle log.

**Open questions:** whether subject is a typed reference, a common entity, or an Inspection-specific description (A2); representation and validation of supplied subjects (D1); subject identity after discovery and comparison across checks or restarts (A2/C2). This decision does not make every Inspection accept arbitrary input or identify an RTSP URL with a persistent camera identity.

**Hypothesis and validation:** at U2, invoke a supported Inspection for a manually supplied source before discovery or registration and observe an associated report. This is a model decision without an experiment.

## 2026-11-08: Inspection Run Uses Operation Identity

**ID:** parts of A2 and D2. **Status:** partially accepted at the model level.

**Question:** does an Inspection run reuse its Operation identity or receive a separate domain identifier?

**Significant alternatives:** use `operation.id` as the run ID with explicit Gecko and Inspection context; or add a distinct `inspection_run_id` and maintain a mapping to `operation.id`. A compound run reference containing Gecko, Inspection, and `operation.id` does not introduce another ID.

**Choice:** `operation.id` is the Inspection run identifier. A run reference includes its Gecko and Inspection context; no separate `inspection_run_id` is defined. `request_id` remains the caller's retry identity, not a run ID. The active rule is in [model §8](model.md#8-inspection-in-geckos-zenoh-api).

**Reason:** the accepted model defines an Inspection run as one execution through Operation. Reusing its identity keeps the request, report, and run associated without a second identifier mapping.

**Affected documents:** model 0.19, scenario, D2 plan, and development cycle log.

**Open questions:** concrete request and observation addressing (D2), `operation.id` uniqueness scope and representation under the common Operation contract, Inspection and Gecko identifier rules (A2), concurrency (B3), and report/fact retention (C4). This choice does not select Zenoh keys or address encoding.

**Hypothesis and validation:** at U2, check that a direct Inspection invocation, retry after a lost response, report retrieval, and partial-result observation all refer to the same `operation.id` in the correct Gecko and Inspection context. This is a model decision without an experiment.

## 2026-11-08: Inspection Separate from Its Implementation

**ID:** part of A2. **Status:** partially accepted at the model level.

**Question:** does a client-addressable Inspection denote the check contract or a particular implementation, and should clients select implementations directly?

**Significant alternatives:** treat Inspection and implementation as one entity; separate the client-addressable Inspection contract from its internal implementation; or expose multiple selectable implementations to clients.

**Choice:** Inspection is the client-addressable description and invocation contract. Its implementation is a separate internal concept bound to the Inspection to perform the check; clients invoke the Inspection. This does not require multiple implementations, runtime replacement, or a client-facing implementation catalog. The active rule is in [model §3](model.md#3-purpose-and-invocation-form).

**Reason:** the task a client requests remains conceptually separate from the code that performs it. The distinction permits implementation provenance and future variants to be considered without making them part of the current client interaction.

**Affected documents:** model 0.18, D2 plan, and development cycle log.

**Open questions:** implementation identity and version, how an Inspection binds to an implementation and whether that binding can change (A2); catalog descriptions (D1); executor and adapter responsibilities (A3, E2); how implementation details appear in run evidence (C1). No implementation selection or compatibility rule is accepted.

**Hypothesis and validation:** at U2, check that a client can invoke an Inspection through its address while the bound internal implementation performs the check and the report remains associated with the requested Inspection. This is a model decision without implementation evidence.

## 2026-11-08: Fact Separate from a Run Finding

**ID:** part of A2. **Status:** partially accepted at the model level.

**Question:** are facts available to other flows only as content inside a particular Inspection run's Operation Report, or are they separate logical entities linked to run evidence?

**Significant alternatives:** keep findings only within reports and have consumers inspect those reports; or expose Facts independently while preserving their connection to the supporting run evidence.

**Choice:** a Fact is a separate logical entity. A finding remains part of the particular run's report; an available Fact can be accessed and referenced independently by clients and other checks, with a link to supporting run evidence. The active rule is in [model §4](model.md#4-data-blockers-and-reports). This does not allow a Fact to replace an explicitly requested new check.

**Reason:** clients and subsequent checks need to use available environment knowledge without treating a run report as the only access path. The evidence link retains the context of what was checked. Separating the concepts allows applicability and retention to be specified independently later.

**Affected documents:** model 0.17, D2 plan, and development cycle log.

**Open questions:** the complete entity map, Fact identity and lifecycle (A2); which findings become Facts, publication responsibility, and the fact contract (C1); applicability, freshness, replacement, and conflicts (C2); storage and retention relative to reports (C4). No storage mechanism, update model, or indefinite validity is selected.

**Hypothesis and validation:** at U2, check that a client connecting after a finding is published and a subsequent Inspection can access the available Fact and trace it to its supporting run evidence under the eventual C1–C2 contract. This decision has no implementation or experimental evidence yet.

## 2026-10-27: Shared Rules for Preliminary and Client Runs

**ID:** parts of B1, B2, C3, and D2. **Status:** accepted at the model level.

**Question:** are chains at Gecko startup a special execution phase, or ordinary Inspection runs initiated automatically at startup?

**Significant alternatives:** separate preliminary-phase rules, or a shared execution and management contract for preliminary and client runs.

**Choice:** a shared contract. A user can request cancellation of a preliminary check and start additional chains; Gecko reflects the changed current work. The run's origin is preserved in its context. The active rule is in [model §6](model.md#6-preliminary-inspections-and-check-chains).

**Reason:** the initiator explains why work began but does not change the meaning of execution, observation, results, or cancellation. User intervention does not require transitions between special Gecko phases.

**Affected documents:** model 0.11, the scenario variant for managing preliminary checks, the D2 plan, and the development cycle log.

**Questions open at the time:** selection of initial chains and responsibility for subsequent invocations, cancellation propagation to child runs, resource contention, and the fate of partial results after cancellation. Responsibility for subsequent invocations was defined on October 28, 2026, below; the other parts require further D2 work.

**Hypothesis and validation:** at U2, confirm shared management of preliminary and client runs and a unified account of Gecko's current work using the scenario variant. This record contains no experiments or implementation.

## 2026-10-28: Gecko Policy Selects Subsequent Checks

**ID:** parts of A3 and B1. **Status:** accepted at the model level.

**Question:** does an individual Inspection invoke the next check based on its own findings, or only publish results from which Gecko's reconnaissance policy selects subsequent runs?

**Significant alternatives:** direct invocations between Inspections, or centralized selection by Gecko policy based on Inspection results.

**Choice:** an Inspection performs its check and publishes findings; Gecko policy selects and initiates subsequent checks using the results and diagnostic context. Individual Inspections do not invoke each other directly. Applicability rules were selected to implement the policy: an available Inspection describes the necessary facts and conditions, and the policy matches results against them as they appear. The active rule is in [model §6](model.md#6-preliminary-inspections-and-check-chains).

**Policy implementation approaches considered:**

| Option | Meaning | Decision |
|---|---|---|
| Fixed scenarios | Chains predefined in code for typical diagnostic tasks | Not selected: new reconnaissance conditions and options would require scenario changes |
| Applicability rules | The Inspection description states required facts and conditions; policy selects subsequent checks as results appear | Selected: adaptive selection remains in one policy, and checks do not manage each other |
| Full task graph | Dependencies, branches, result merging, and management of the entire chain are specified in advance | Not selected for the current scope: this would require defining a graph before enough domain checks exist |

**Reason:** the goal is maximally useful diagnostics without decentralized chain management inside individual checks. One policy is sufficient to select further work from findings.

**Affected documents:** model 0.12, the scenario, the D2 plan, and the development cycle log.

**Open questions:** initial check selection, the concrete form of applicability conditions, diagnostic depth, load limits, run relationships, and protection against cycles and unintended repeats. Selecting applicability rules does not prescribe a particular description language or policy execution mechanism.

**Hypothesis and validation:** at U2, check that a finding published before an Inspection finishes allows Gecko policy to start an applicable subsequent check and preserve the link between that run and its originating finding. This remains a model decision without an experiment.

## 2026-10-28: Axis Split into Diagnostic Task and Capability

**ID:** A1. **Status:** accepted at the model level.

**Question:** should the same term describe both an advertised environment possibility and the diagnostic task that obtains facts about it?

**Significant alternatives:** retain Axis for both roles, rename diagnostic tasks while leaving environment capabilities implicit, or define separate diagnostic-task and Capability concepts.

**Choice:** diagnostic tasks were named Probe (now Inspection), and environment execution possibilities Capability. A task run is an individual execution through Operation. Results can support or refute Capability availability under stated conditions; there is no required one-to-one relationship. An available task does not imply that the checked Capability is available. The active rule is in [model §2.1](../../../docs/2-gecko-inventory/model.md#21-capability-and-inspection).

**Reason:** Axis no longer explained the diagnostic role, and using one term for both a check and an environment possibility made requirements and invocation ambiguous. Separate terms make “requires a Capability” and “invokes an Inspection” explicit.

**Affected documents:** model 0.14, concept map 0.11, Mesh / App 0.47 and requirements down, D2 plan, related models and diagrams, Operation documents, links, and development cycle. The directory was renamed from `2-gecko-axis` to match the task's then-current name; the Gecko runtime model remains in the D2 directory. Earlier terminology is normalized where its meaning is clear, with the original naming recorded here.

**Open questions:** Capability identifiers and lifecycle (A2), evidence and publication rules (C1), freshness, revision and withdrawal (C2), and client descriptions (D1). These do not reopen the terminology choice or establish a separate foundational module.

**Hypothesis and validation:** at U2, check that a client can distinguish the available check catalog from advertised Capabilities and trace availability evidence to the corresponding run and conditions. A negative check or an expired observation must not be mistaken for absence of the Inspection itself. Concrete freshness behavior remains for C2. No implementation or experiment is claimed by this change.

## Vocabulary Changes in the D2 Model

### From Version 0.30 to 0.31

The former task name covered both the diagnostic task and, informally, the surrounding system. The addressable task is now **Inspection**; **Inventory** names the separately versioned subsystem and Gecko / Inventory names this documentation level. Reconnaissance remains the part of Inventory that selects Inspection work and writes Subject Records. Historical descriptions below use the current task name for readability; the original naming choice is recorded in [decision history](history.md#2026-10-28-axis-split-into-diagnostic-task-and-capability). See the [Inventory contract](model.md) and the [Gecko runtime model](../../../docs/2-gecko-inventory/model.md) for current rules.

### From Version 0.15 to 0.16

At version 0.16, Operation's common design moved to its module documentation. References used that contract while Mesh / App supplied consumer requirements. Inspection profiles, policy, and fact semantics remained domain responsibilities; the task is now named Inspection. Earlier entries below preserve historical contract locations and do not assign current ownership.

### From Version 0.14 to 0.15

Limited reconnaissance is included in 1.0.0: basic machine information, GPU/NPU discovery, DeepStream/OpenVINO support checks, and camera discovery including RTSP scenarios. Points and Blocks can be created and configured manually regardless of reconnaissance results; findings simplify configuration. Execution requirements remain separate, with validation and launch policy still open.

### From Version 0.13 to 0.14

The former **Axis / Axes** vocabulary was split by responsibility: diagnostic tasks received their earlier name, while advertised environment possibilities became **Capability / Capabilities**. A task run used Operation and produced facts; it was distinct from a Capability. The earlier naming and directory changes are recorded in [decision history](history.md#2026-10-28-axis-split-into-diagnostic-task-and-capability); the current task is Inspection and the current level is Gecko / Inventory.

### From Version 0.12 to 0.13

At that revision, common Operation mechanics were separated into an [independent foundational module](../../../docs/core-modules.md) used by Inspection runs and App operations, with the text still located in Mesh / App §8.2. Since November 1, 2026, the active contract is owned by [Operation](../../operation/spec/model.md).

### From Version 0.11 to 0.12

Gecko's reconnaissance policy selects subsequent checks from Inspection findings and available checks' applicability conditions. An individual Inspection publishes its check results and does not invoke other Inspections directly. Accepted parts of A3 and B1 and open questions are recorded in the [D2 plan](status.md#41-accepted-parts-of-decisions).

### From Version 0.10 to 0.11

Preliminary checks are established as ordinary Inspection runs with a shared execution and management contract. Users can request their cancellation and start additional chains; run origin is preserved in context. Resolved parts of B1, B2, C3, and D2 and remaining questions are recorded in the [D2 plan](status.md#41-accepted-parts-of-decisions).

### From Version 0.9 to 0.10

| Previously | Now |
|---|---|
| A common status declared completion of the current fact collection's necessary checks | Gecko's state exposes current Inspection work; no separate complete-collection boundary is defined |
| The scenario began with an Inspection tree during Init | The [scenario](../scenario.md) covers Gecko startup, partial facts, a late client connection, and an addressed Inspection invocation |

### From Version 0.8 to 0.9

| Previously | Now |
|---|---|
| Diagnostic message form remains a general working model | Inspection use of Operation Report, full snapshots, `sequence` and `reported_at`, execution states, and an explicit new run after an external fix are described; the common core is in Mesh / App, §8 |

### From Version 0.7 to 0.8

| Previously | Now |
|---|---|
| Axis originally describes an available environment capability (now Capability) | Diagnostic tasks (now Inspections) are added under the same former name; the relationship remained open at that revision and is resolved in [Gecko runtime §2.1](../../../docs/2-gecko-inventory/model.md#21-capability-and-inspection) |
| Diagnostic result acquisition mechanics are not exposed | Invocation with progress, data and artifacts, result freshness, blockers and agent reports, and a task tree during Init are proposed |

### From Version 0.5 to 0.6

| Previously | Now |
|---|---|
| App selection and capability presentation are assigned to Admin / Editor | Gecko provides these capabilities regardless of interaction mechanism |

### Retained Changes in Version 0.2 from 0.1

The Kubernetes comparison retains its original meaning: Gecko understands media/AI processing, supported connections, and domain dependencies. Kubernetes can provide an execution environment for part of the system. This map does not establish a direct correspondence between a Line or Block and a Pod.
