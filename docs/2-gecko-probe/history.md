# Gecko / Probe: Decision History

The active rules are in the [model](model.md); decision scope and status are in the [D2 plan](work-plan.md). This file preserves the reasons for choices and does not define a separate contract.

Earlier entries use the current Probe terminology for diagnostic tasks; the original name was Axis / Axes. Dates and decision scope are preserved. The distinction from Capability was accepted on October 28, 2026, as recorded below.

## 2026-12-05: Primitive Facts and Public Subject Information

**ID:** parts of A2, A3, B1, C1–C4, and E1. **Status:** the Fact terminology correction and Subject Record name are accepted at the model level; the record shape is a working model with schema and persistence decisions open.

**Question:** do Primitive results, run-report findings, independently published Facts, and public environment data require distinct domain entities, or did those names describe the same data at different stages?

**Significant alternatives:** keep `Fact` as a separately published assertion promoted from a `Finding`; require a universal typed outcome with observations from every Primitive; or use `Fact` for the concrete result of a Primitive and let Strategy interpret it in the Probe context.

**Choice:** `Fact` names the concrete result of a Primitive. A completed check of an address may return the address and timeout as a Fact; the Strategy knows why it called that Primitive and assigns the domain meaning. A Primitive needs a concrete result shape adequate to distinguish completed checks from failure and cancellation, but no universal typed outcome wrapper or `Camera` type. There is no required `Observation` or `Finding` entity and no Fact-to-Finding promotion stage. Strategy composes domain results and possible typed subject updates; Probe publishes its run report. **Subject Record** is the accepted name for Reconnaissance's typed public information about a subject, derived from Probe results. A timeout Fact in a search may remain transient, with no public Camera record or individual historical entry. Operation continues to provide the Probe run/report lifecycle, not Subject Record ownership. The active rules are in [model §3.1–3.4](model.md#31-purpose-and-invocation-form).

**Reason:** the earlier use of `Fact` for an independently published entity collided with its use for a Primitive's concrete output. The extra `Observation` and `Finding` layers did not add a necessary responsibility. A run report still exists with zero Facts because it records the attempt and outcome. Public subject records can group Camera, Device, or driver information and apply type-specific freshness rules without retaining every raw Fact.

**Superseded interpretation:** the November 8 decision below treated Fact as independently accessible apart from a report; subsequent December 4 wording made Primitive observations distinct from Facts. Those entity and promotion claims are superseded. The accepted distinctions between a run's Check Input and the subject of its resulting data, between run report and public reusable information, and between missing and negative information remain.

**Affected documents:** model document revision 0.30, scenario, D2 plan, Mesh / App requirements and model, concept map, Operation domain example, and development cycle log.

**Open questions:** exact Primitive result shapes and cardinality; Strategy result and Subject Record update schemas; Subject Record identity, type set, provenance, field-level freshness, and update authority; whether a storage subscriber persists and restores records, and how restored data is marked until revalidated. The working public shape does not mandate a storage or publication mechanism.

**Validation:** at U2, return a timeout Fact from an address-check Primitive, use it transiently in a scoped Camera search without a per-address public record, and report a focused address check with zero public subject updates. Publish typed records from successful checks and verify that their subjects and provenance remain distinct from each run's Check Input.

## 2026-12-04: Primitive Outcomes and Address-Check Retention

**ID:** parts of A2, C1, C4, and E1. **Status:** accepted at the model level; concrete result schemas and retention limits remain open.

**Question:** must one Primitive invocation yield one Fact, and should unanswered candidate addresses in a search become retained negative Facts or individual historical records?

**Significant alternatives:** require one Fact per Primitive call; return a bare `null` when nothing is found; retain every unsuccessful candidate address; or return a typed internal outcome and promote observations selectively.

**Choice:** one Primitive invocation has one typed internal outcome with zero or more observations. A no-observation outcome, such as an address timeout, remains distinguishable from execution error or cancellation. A Primitive does not publish Facts directly. An unanswered candidate address within a search produces no Fact, separate Probe/Operation run, or individual historical record. A search Strategy may expose bounded aggregate diagnostics. A directly invoked focused Camera Probe still has its own Operation run and report; detailed report retention remains separate from the minimum accepted-request record. The active rules are in [model §3.1](model.md#31-purpose-and-invocation-form), [§3.2](model.md#32-data-blockers-and-reports), and [§3.7](model.md#37-limited-reconnaissance-in-100).

**Reason:** atomicity of a diagnostic step does not prescribe how many observations it returns. A typed no-observation outcome preserves the reason without asserting that a camera is absent. Avoiding per-candidate Facts and records prevents address scans from filling the fact store and history with transient failures. The accepted Operation retry record for an explicitly invoked run remains a separate contract.

**Affected documents:** model document revision 0.29, scenario, D2 plan, and development cycle log. This decision does not settle promotion of other findings to Facts or detailed report retention periods.

**Open questions:** concrete Primitive outcome schema and reason codes, aggregation and diagnostic size limits, promotion criteria for positive or informative negative observations, detailed report retention, and accounting growth for repeated direct Probe runs.

**Validation:** at U2, run a scoped camera search over many unanswered addresses and a few responsive ones; confirm bounded diagnostics, no per-candidate Fact or Operation run, and partial findings where useful. Invoke a focused address check directly and confirm its report and minimum request record remain distinct.

## 2026-12-04: Strategy Selection and Unmet Requirements

**ID:** parts of A2, B1, B2, and C2. **Status:** accepted at the model level, with contract details and validation open.

**Question:** how is a Strategy selected, and how does it communicate missing Facts or Primitives without turning cross-Probe relationships into hard dependencies on named predecessor runs?

**Significant alternatives:** select a Strategy according to currently available Facts; make each Strategy depend on completion of named Probes; or select by Check Input and describe unmet data requirements independently of their producers. An accepted run could wait for another Probe or end and allow a later new run.

**Choice:** the initial Probe contract selects one Strategy unambiguously from a normalized Check Input; several input forms may select the same Strategy. The Strategy distinguishes readiness, missing or unusable Facts, and unavailable Primitives. A Fact requirement names the needed information, subject, and applicability or freshness conditions, not a predecessor Probe. A negative Fact and a stale Fact remain distinguishable from a missing Fact. Reconnaissance Policy may obtain known prerequisites before starting the dependent Probe. If an accepted run cannot complete because it discovers an unmet Fact requirement, it reports a blocker and partial results, then ends. Policy may start a producer and later create a new dependent run. An explicit caller uses the same mechanism. The active rules are in [model §3.1](model.md#31-purpose-and-invocation-form) and [§3.4](model.md#34-preliminary-probes-and-check-chains).

**Reason:** input-based selection keeps the Probe contract predictable; data requirements let Policy find a suitable producer without coupling one Probe to another's identity. Ending an accepted run avoids an implicit waiting state or resumption of an old Operation. A missing Primitive requires an implementation response rather than another discovery chain.

**Affected documents:** model document revision 0.28, [scenario variant](scenario.md#variant-strategy-needs-subject-information), D2 plan, and development cycle log. The working hypothesis in the entry below is refined by this decision.

**Open questions:** normalized input and requirement schemas, declaration versus runtime discovery of prerequisites, exact report and terminal outcome mapping, producer selection, causal links, admission and cycle limits, unavailable Primitive handling, and future alternative Strategy selection.

**Validation:** at U2, select a Strategy for each Camera input form and a backend check for a GPU; exercise a prerequisite known before Start, one discovered during a run, a negative or stale Fact, and an unavailable Primitive. Confirm that a blocked accepted run ends, preserves partial findings, and any later attempt has a new `operation.id`; repeat with an explicit caller.

## 2026-12-04: Automatic Reconnaissance as the Main Scenario

**ID:** parts of B1, B2, and D2. **Status:** partially accepted at the model level; the missing-data hypothesis recorded here was refined by the decision above.

**Question:** should the main scenario require the client to orchestrate Probes, and does choosing automatic Reconnaissance for that scenario restrict who may request a Probe explicitly?

**Significant alternatives:** require direct Probe invocation in the main client flow; restrict direct calls to developer tooling when the main flow is automatic; or use automatic work as the design lens while keeping a general addressable Probe contract.

**Choice:** the [main scenario](scenario.md#scenario-flow) shows a client obtaining useful facts and Probe results by observation while Reconnaissance selects and starts work. This is a design lens and usability goal, not a client restriction. Explicit invocation and management remain part of Gecko's public Probe contract under the same run semantics; [the variant](scenario.md#variant-explicit-probe-control) uses developer tooling as an example rather than a separate class of operation. The active wording is in [model §3.4](model.md#34-preliminary-probes-and-check-chains).

**Reason:** automatic reconnaissance should reduce discovery and configuration work without coupling the Probe mechanism to one caller type or requiring every use to pass through Reconnaissance Policy. Explicit checks are useful for diagnostics, focused inputs, and repeatable tests.

**Working hypothesis:** a Strategy can report missing fact requirements to Reconnaissance Policy, which may choose a Probe able to supply them and re-evaluate applicability. Missing Primitives are a different implementation limitation. Requirements refer to data rather than mandatory completion of named Probe runs. The response form and automatic selection limits are not accepted yet.

**Affected documents:** model document revision 0.27, scenario, D2 plan, Mesh / App model and requirements on lower levels, and development cycle log. Earlier records of direct client invocation remain compatible with the addressable Probe contract; direct invocation is simply outside the chosen main scenario.

**Open questions:** initial and later automatic triggers, safe selection and load limits, missing-data responses, how an explicit request interacts with automatic work, the eventual access policy, and Operation acceptance or report representation for unmet requirements.

**Hypothesis and validation:** at U2, start preliminary and subsequent runs without a client Probe call, connect a late client to observe their partial and final results, and use the same Probe/run contract for an explicit request, lost-response retry, cancellation, and a new request after changed conditions.

## 2026-12-04: Reconnaissance Owns Cross-Probe Policy

**ID:** parts of A2, A3, and B1. **Status:** partially accepted at the model level.

**Question:** does the policy that selects and starts Probe runs belong to Gecko itself or to a separately developed and versioned domain subsystem above Probes?

**Significant alternatives:** keep Probe selection and its versioning inside the Gecko runtime; recognize a logical grouping without an independent contract; or establish separately developed and versioned Reconnaissance above Probes with its own Reconnaissance Policy.

**Choice:** Reconnaissance is the separately developed and versioned domain subsystem above Probes. Reconnaissance Policy is its decision logic for selecting initial and subsequent Probe runs; Reconnaissance initiates the selected runs. The Gecko runtime depends on a compatible Reconnaissance contract, exposes it through its instance namespace and API, and provides runtime integration. Probe Strategy remains inside an individual Probe run and selects Primitives, not other Probes. The active rule is in [model §3](model.md#3-reconnaissance-and-probe-model).

**Reason:** selecting work across Probes is reconnaissance behavior, distinct from Gecko's runtime and API responsibilities and from the steps inside a Probe. Its contract can evolve and be released independently while Gecko declares compatibility. This gives the hierarchy Reconnaissance → Probe → Strategy → Primitive without requiring another process or changing the common Operation lifecycle.

**Affected documents:** model document revision 0.26, scenario, D2 plan, Mesh / App model, concept map, Operation references, and development cycle log. Earlier references to “Gecko policy” retain the terminology used at their original decision date; this choice refines ownership without changing the rule that Probes do not invoke each other.

**Open questions:** Reconnaissance version scheme and Gecko compatibility declaration; Policy rule form, initial selection, applicability, limits, run relationships, and cycle protection (B1); fact publication and retention (C1–C4); Gecko integration, executor and adapter responsibilities (A3/E2); deployment and package layout. Independent versioning does not require a separate process, service, or repository, and Reconnaissance remains a domain subsystem rather than a foundational module.

**Hypothesis and validation:** at U2, integrate a compatible Reconnaissance version with the Gecko runtime, start an initial Probe after Gecko startup, use a partial finding to select and initiate a subsequent Probe through Reconnaissance Policy, and verify that Gecko exposes both runs and their results through its instance API. This is a model decision without implementation evidence.

## 2026-12-03: Probe Strategy and Primitive

**ID:** parts of A2 and A3; the Camera Probe supplies an E1 example. **Status:** partially accepted at the model level.

**Question:** how does one client-addressable Probe implement different input forms and compose concrete diagnostic work without exposing each small check as another Probe?

**Significant alternatives:** make each small check a separate Probe; treat a Probe as one opaque implementation for every input; or distinguish the public Probe contract from input-selected Strategies and their Primitives.

**Choice:** Probe is the top-level client-addressable contract. Probe Strategy is its internal implementation for a supported form of Check Input and organizes Probe Primitives. Probe Primitive is a concrete diagnostic step, atomic from the Strategy's perspective, that can contribute findings and be reused by Strategies. The Strategy's steps remain within one Probe run and do not receive separate Probe or Operation run identities. The active rule is in [model §3.1](model.md#31-purpose-and-invocation-form).

**Reason:** general camera search, scoped search, and an address check remain forms of one Probe, while their execution can share a concrete address-check step. Separating contract, Strategy, and Primitive explains this reuse and preserves the existing boundary: Gecko policy starts other Probes; a Strategy organizes its own steps.

**Affected documents:** model 0.24, Camera scenario, D2 plan, and development cycle log.

**Open questions:** exact mapping from input forms to Strategies; Strategy identity, version, binding, and compatibility; Primitive reuse and evidence references; internal failure, cancellation, progress, and resource handling; which Primitive findings become independently available Facts. A Primitive need not be transactional or produce exactly one finding.

**Hypothesis and validation:** at U2, run the Camera Probe with no input, a Search Scope, and a specific address; verify that search and focused Strategies can reuse an address-check Primitive while the client observes one Probe run per invocation, including partial findings and one `operation.id`. No implementation or experiment confirms this yet.

## 2026-11-28: One Camera Probe With Three Input Forms

**ID:** parts of A2, D1, and E1. **Status:** partially accepted at the model level.

**Question:** are camera discovery and a check of a supplied camera address separate client-addressable Probes, or forms of one Camera Probe?

**Significant alternatives:** expose separate discovery and address-check Probes; or expose one Camera Probe with general search, scoped search, and specific-address invocation forms.

**Choice:** one Camera Probe supports all three forms. No input requests general search through supported discovery interfaces; a Search Scope limits the area; a specific source address requests a focused check even before Gecko discovers or registers it. The active rule is in [model §3.7](model.md#37-limited-reconnaissance-in-100).

**Reason:** the requested diagnostic concerns camera sources in each form. The optional Check Input changes the reach of one Probe; separate discovery and address-check identities are unnecessary for this initial domain contract. The three forms also exercise the distinction between a run's Check Input and the Fact Subject of each result.

**Affected documents:** model 0.23, scenario, D2 plan, and development cycle log.

**Open questions:** exact input representation and validation; supported search areas and interfaces, including default general-search reach; result criteria and limits; source identity and matching an addressed source to a discovered Camera (A2/C1–C2); and mapping Check Input to the common Operation Report `subject` (B2). This decision does not promise exhaustive discovery or choose a concrete Zenoh key.

**Hypothesis and validation:** at U2, invoke the same Probe in all three forms, including a client-supplied RTSP address before discovery. Verify that each run retains its own `operation.id`, reports the requested input, and associates each independently available Fact with the object it describes. This is a model decision without an experiment.

## 2026-11-23: Names for Check and Fact Roles

**ID:** parts of A2 and C1. **Status:** partially accepted at the model level.

**Question:** should the working English labels for what a run checks and what a Fact describes become the Probe domain terms?

**Significant alternatives:** leave the labels provisional or accept the four names for the agreed roles.

**Choice:** **Check Input**, **Check Target**, **Search Scope**, and **Fact Subject** are accepted English domain terms with the meanings in [model §3.2](model.md#32-data-blockers-and-reports). This names the concepts; it does not select API field names or reference encodings.

**Reason:** the four names make the accepted distinction usable in subsequent contracts without using `subject` ambiguously for a run's scope and each resulting Fact.

**Affected documents:** model 0.22, scenario, D2 plan, and development cycle log.

**Open questions:** mapping Check Input to the common Operation Report `subject` field (B2), concrete references and identity for Check Targets and Fact Subjects (A2/C1), and comparison across runs (C2).

**Hypothesis and validation:** at U2, review a discovery run and a focused check for consistent use of the terms in requests, reports, and independently available Facts. Naming itself does not claim implementation evidence.

## 2026-11-23: Distinguish Run Check From Fact Description

**ID:** parts of A2 and C1. **Status:** partially accepted at the model level.

**Question:** does one `subject` term describe both what a Probe run checks and what each resulting Fact is about?

**Significant alternatives:** use one subject reference for a run and all of its Facts; or distinguish the run's check input from each Fact's subject.

**Choice:** what a run is asked to check and what each resulting Fact describes have different roles. A run may check a particular object or examine a wider area and produce Facts about multiple objects found there. The [model §3.2](model.md#32-data-blockers-and-reports) uses working English labels to explain these roles; their exact names are not accepted by this decision.

**Reason:** a discovery run can examine one scope and find several Devices. Reusing one `subject` term for the scope and every discovered object obscures the relationship between the run, its findings, and the independently available Facts.

**Affected documents:** model 0.21, scenario, D2 plan, and development cycle log.

**Open questions:** final domain terms and concrete reference formats and identity (A2/C1), the Probe mapping to Operation Report's common `subject` field (B2), matching the same object across runs and restarts (C2), and which findings become Facts (C1). The working labels select no wire field names.

**Hypothesis and validation:** at U2, run discovery over a scope that yields multiple objects, expose each Fact with its own subject and a link to the supporting run, and verify that a late client can distinguish those objects from the check scope. This decision has no implementation evidence.

## 2026-11-21: Check a Client-Supplied Subject

**ID:** parts of A2 and D1. **Status:** partially accepted at the model level.

**Question:** must Gecko discover or register a subject before a client can invoke a Probe for it?

**Significant alternatives:** require prior discovery or registration; or let a Probe that supports client-supplied subjects check one directly.

**Choice:** a client may invoke a supported Probe for a supplied subject that Gecko has not yet discovered or registered, such as a manually provided RTSP source. Prior discovery or registration is not a general prerequisite. The active rule is in [model §3.6](model.md#36-probe-in-geckos-zenoh-api).

**Reason:** a client should be able to check a source it knows about even when limited reconnaissance has not found it. This is consistent with the independent manual-configuration path.

**Affected documents:** model 0.20, scenario, D2 plan, and development cycle log.

**Open questions:** whether subject is a typed reference, a common entity, or a Probe-specific description (A2); representation and validation of supplied subjects (D1); subject identity after discovery and comparison across checks or restarts (A2/C2). This decision does not make every Probe accept arbitrary input or identify an RTSP URL with a persistent camera identity.

**Hypothesis and validation:** at U2, invoke a supported Probe for a manually supplied source before discovery or registration and observe an associated report. This is a model decision without an experiment.

## 2026-11-08: Probe Run Uses Operation Identity

**ID:** parts of A2 and D2. **Status:** partially accepted at the model level.

**Question:** does a Probe run reuse its Operation identity or receive a separate domain identifier?

**Significant alternatives:** use `operation.id` as the run ID with explicit Gecko and Probe context; or add a distinct `probe_run_id` and maintain a mapping to `operation.id`. A compound run reference containing Gecko, Probe, and `operation.id` does not introduce another ID.

**Choice:** `operation.id` is the Probe run identifier. A run reference includes its Gecko and Probe context; no separate `probe_run_id` is defined. `request_id` remains the caller's retry identity, not a run ID. The active rule is in [model §3.6](model.md#36-probe-in-geckos-zenoh-api).

**Reason:** the accepted model defines a Probe run as one execution through Operation. Reusing its identity keeps the request, report, and run associated without a second identifier mapping.

**Affected documents:** model 0.19, scenario, D2 plan, and development cycle log.

**Open questions:** concrete request and observation addressing (D2), `operation.id` uniqueness scope and representation under the common Operation contract, Probe and Gecko identifier rules (A2), concurrency (B3), and report/fact retention (C4). This choice does not select Zenoh keys or address encoding.

**Hypothesis and validation:** at U2, check that a direct Probe invocation, retry after a lost response, report retrieval, and partial-result observation all refer to the same `operation.id` in the correct Gecko and Probe context. This is a model decision without an experiment.

## 2026-11-08: Probe Separate from Its Implementation

**ID:** part of A2. **Status:** partially accepted at the model level.

**Question:** does a client-addressable Probe denote the check contract or a particular implementation, and should clients select implementations directly?

**Significant alternatives:** treat Probe and implementation as one entity; separate the client-addressable Probe contract from its internal implementation; or expose multiple selectable implementations to clients.

**Choice:** Probe is the client-addressable description and invocation contract. Its implementation is a separate internal concept bound to the Probe to perform the check; clients invoke the Probe. This does not require multiple implementations, runtime replacement, or a client-facing implementation catalog. The active rule is in [model §3.1](model.md#31-purpose-and-invocation-form).

**Reason:** the task a client requests remains conceptually separate from the code that performs it. The distinction permits implementation provenance and future variants to be considered without making them part of the current client interaction.

**Affected documents:** model 0.18, D2 plan, and development cycle log.

**Open questions:** implementation identity and version, how a Probe binds to an implementation and whether that binding can change (A2); catalog descriptions (D1); executor and adapter responsibilities (A3, E2); how implementation details appear in run evidence (C1). No implementation selection or compatibility rule is accepted.

**Hypothesis and validation:** at U2, check that a client can invoke a Probe through its address while the bound internal implementation performs the check and the report remains associated with the requested Probe. This is a model decision without implementation evidence.

## 2026-11-08: Fact Separate from a Run Finding

**ID:** part of A2. **Status:** partially accepted at the model level.

**Question:** are facts available to other flows only as content inside a particular Probe run's Operation Report, or are they separate logical entities linked to run evidence?

**Significant alternatives:** keep findings only within reports and have consumers inspect those reports; or expose Facts independently while preserving their connection to the supporting run evidence.

**Choice:** a Fact is a separate logical entity. A finding remains part of the particular run's report; an available Fact can be accessed and referenced independently by clients and other checks, with a link to supporting run evidence. The active rule is in [model §3.2](model.md#32-data-blockers-and-reports). This does not allow a Fact to replace an explicitly requested new check.

**Reason:** clients and subsequent checks need to use available environment knowledge without treating a run report as the only access path. The evidence link retains the context of what was checked. Separating the concepts allows applicability and retention to be specified independently later.

**Affected documents:** model 0.17, D2 plan, and development cycle log.

**Open questions:** the complete entity map, Fact identity and lifecycle (A2); which findings become Facts, publication responsibility, and the fact contract (C1); applicability, freshness, replacement, and conflicts (C2); storage and retention relative to reports (C4). No storage mechanism, update model, or indefinite validity is selected.

**Hypothesis and validation:** at U2, check that a client connecting after a finding is published and a subsequent Probe can access the available Fact and trace it to its supporting run evidence under the eventual C1–C2 contract. This decision has no implementation or experimental evidence yet.

## 2026-10-27: Shared Rules for Preliminary and Client Runs

**ID:** parts of B1, B2, C3, and D2. **Status:** accepted at the model level.

**Question:** are chains at Gecko startup a special execution phase, or ordinary Probe runs initiated automatically at startup?

**Significant alternatives:** separate preliminary-phase rules, or a shared execution and management contract for preliminary and client runs.

**Choice:** a shared contract. A user can request cancellation of a preliminary check and start additional chains; Gecko reflects the changed current work. The run's origin is preserved in its context. The active rule is in [model §3.4](model.md#34-preliminary-probes-and-check-chains).

**Reason:** the initiator explains why work began but does not change the meaning of execution, observation, results, or cancellation. User intervention does not require transitions between special Gecko phases.

**Affected documents:** model 0.11, the scenario variant for managing preliminary checks, the D2 plan, and the development cycle log.

**Questions open at the time:** selection of initial chains and responsibility for subsequent invocations, cancellation propagation to child runs, resource contention, and the fate of partial results after cancellation. Responsibility for subsequent invocations was defined on October 28, 2026, below; the other parts require further D2 work.

**Hypothesis and validation:** at U2, confirm shared management of preliminary and client runs and a unified account of Gecko's current work using the scenario variant. This record contains no experiments or implementation.

## 2026-10-28: Gecko Policy Selects Subsequent Checks

**ID:** parts of A3 and B1. **Status:** accepted at the model level.

**Question:** does an individual Probe invoke the next check based on its own findings, or only publish results from which Gecko's reconnaissance policy selects subsequent runs?

**Significant alternatives:** direct invocations between Probes, or centralized selection by Gecko policy based on Probe results.

**Choice:** a Probe performs its check and publishes findings; Gecko policy selects and initiates subsequent checks using the results and diagnostic context. Individual Probes do not invoke each other directly. Applicability rules were selected to implement the policy: an available Probe describes the necessary facts and conditions, and the policy matches results against them as they appear. The active rule is in [model §3.4](model.md#34-preliminary-probes-and-check-chains).

**Policy implementation approaches considered:**

| Option | Meaning | Decision |
|---|---|---|
| Fixed scenarios | Chains predefined in code for typical diagnostic tasks | Not selected: new reconnaissance conditions and options would require scenario changes |
| Applicability rules | The Probe description states required facts and conditions; policy selects subsequent checks as results appear | Selected: adaptive selection remains in one policy, and checks do not manage each other |
| Full task graph | Dependencies, branches, result merging, and management of the entire chain are specified in advance | Not selected for the current scope: this would require defining a graph before enough domain checks exist |

**Reason:** the goal is maximally useful diagnostics without decentralized chain management inside individual checks. One policy is sufficient to select further work from findings.

**Affected documents:** model 0.12, the scenario, the D2 plan, and the development cycle log.

**Open questions:** initial check selection, the concrete form of applicability conditions, diagnostic depth, load limits, run relationships, and protection against cycles and unintended repeats. Selecting applicability rules does not prescribe a particular description language or policy execution mechanism.

**Hypothesis and validation:** at U2, check that a finding published before a Probe finishes allows Gecko policy to start an applicable subsequent check and preserve the link between that run and its originating finding. This remains a model decision without an experiment.

## 2026-10-28: Axis Split into Probe and Capability

**ID:** A1. **Status:** accepted at the model level.

**Question:** should the same term describe both an advertised environment possibility and the diagnostic task that obtains facts about it?

**Significant alternatives:** retain Axis for both roles, rename diagnostic tasks while leaving environment capabilities implicit, or define separate Probe and Capability concepts.

**Choice:** diagnostic tasks are Probe / Probes, and environment execution possibilities are Capability / Capabilities. A Probe run is an individual execution through Operation. Results can support or refute Capability availability under stated conditions; there is no required one-to-one relationship. An available Probe does not imply that the checked Capability is available. The active rule is in [model §2.1](model.md#21-capability-and-probe).

**Reason:** Axis no longer explained the diagnostic role, and using one term for both a check and an environment possibility made requirements and invocation ambiguous. Separate terms make “requires a Capability” and “invokes a Probe” explicit.

**Affected documents:** model 0.14, concept map 0.11, Mesh / App 0.47 and requirements down, D2 plan, related models and diagrams, Operation documents, links, and development cycle. The directory is renamed from `2-gecko-axis` to `2-gecko-probe`. Earlier terminology is normalized where its meaning is clear, with the original name retained in migration notes.

**Open questions:** Capability identifiers and lifecycle (A2), evidence and publication rules (C1), freshness, revision and withdrawal (C2), and client descriptions (D1). These do not reopen the terminology choice or establish a separate foundational module.

**Hypothesis and validation:** at U2, check that a client can distinguish the available check catalog from advertised Capabilities and trace availability evidence to the corresponding run and conditions. A negative check or an expired observation must not be mistaken for absence of the Probe itself. Concrete freshness behavior remains for C2. No implementation or experiment is claimed by this change.
