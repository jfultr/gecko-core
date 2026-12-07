# Gecko / Inventory: Automatic Reconnaissance and a Late Client

[Gecko / Inventory model](model.md) · [Mesh / App requirements](../1-mesh-app/lower-level-requirements.md) · [Development cycle](../development-cycle.md)

**Status:** an end-to-end scenario for developing 1.0.0 D2 contracts. The execution flow illustrates the [Operation contract](../../docs-modules/operation/spec/model.md), requirements from [Mesh / App, §2.2–2.3](../1-mesh-app/model.md), and domain rules from [Gecko / Inventory, §3](model.md). The domain cases below record the agreed direction for limited 1.0.0 reconnaissance and independent manual configuration; their implications for the model remain to be reconciled separately. Check names are illustrative.

## Scenario Flow

1. The user starts one Gecko. Inventory has typed default inputs; users can add their own inputs without registering subjects. Reconnaissance begins a preliminary Device discovery check as an ordinary Inspection run under the [shared execution and management rules](model.md#34-preliminary-inspections-and-check-chains). The run has its own identity and Operation Report; its context records automatic initiation at Gecko startup. Gecko's state shows that Inspection work is currently in progress.
2. The check finds and verifies a Device under its type-specific acceptance rule. Reconnaissance writes its Subject Record to Inventory as soon as sufficient evidence is available, even if the Inspection continues. Reconnaissance Policy matches this information against applicability conditions of available Inspections and starts a check of the Device's properties or accessibility. A client can see the accepted Device while the next check is still running; discovery alone does not confirm suitability for particular processing.
3. A client connects after Gecko has started work. It receives public subject information already available and the latest available Inspection run reports, then observes new results. The absence of current Inspection work is not evidence of complete information.
4. During its check, the subsequent Inspection reports progress and partial results. If it finds a blocker requiring an external fix, the run ends with `state: failed`, retaining the blocker and results already obtained. In this scenario, the client observes the outcome and available subject information without invoking or managing Inspection runs. Completion of this run does not mean Gecko is still executing an Inspection. A later automatic recheck depends on Reconnaissance Policy and a relevant change in conditions; its trigger remains open.

In step 2, the discovery run examines a Search Scope, while Primitive Facts can concern individual Devices found there. The Strategy interprets those Facts in the discovery context; Reconnaissance checks type-specific acceptance and writes records for verified subjects. Check Input, Fact Subject, and Subject Record identity have different roles; their concrete reference formats remain open.

## Variant: Strategy Needs Subject Information

An accelerator backend check selects its Strategy from the Check Input for a particular GPU. The Strategy needs applicable public GPU identity and driver information. If Reconnaissance knows this before starting the check, its Policy may obtain the information through discovery first. If the missing requirement becomes known only after the backend check starts, that accepted run reports the requirement as a blocker, retains partial results, and ends. Policy may then start an Inspection that can supply the information and, when suitable public records are available, start a new backend-check run. The earlier run is not resumed. A direct request follows the same run semantics. A known negative driver result and an unavailable implementation Primitive are reported as different conditions from missing GPU information.

## 1.0.0 Domain Cases: Limited Reconnaissance

Reconnaissance is part of the intended 1.0.0 scope, with a limited set of useful checks that saves manual discovery and configuration time. This release does not require a comprehensive reconnaissance system. The cases below define the intended coverage; exact interfaces, check depth, and success criteria remain to be specified.

| Case | Scenario and useful result | Scope boundary |
|---|---|---|
| Basic machine information | Gecko obtains basic CPU information, including architecture, memory information, and disk information. A client can use the available subject information when configuring work on that Gecko. | A basic environment picture, without an exhaustive hardware assessment or performance test suite |
| Accelerator discovery | Gecko discovers and identifies GPUs and NPUs where supported by the limited discovery checks, and exposes typed records to the client. | Discovering an accelerator does not establish that Gecko can use it. NPU execution support and support for additional accelerator types are deferred beyond 1.0.0 |
| DeepStream and OpenVINO support | Gecko checks the environment for DeepStream and OpenVINO support and exposes the findings and the limits of what was checked. A client can use these results to simplify processing configuration. | The exact level of validation remains to be defined; detecting installed software does not by itself confirm successful execution of a selected workload or support for every accelerator |
| Camera check | One Camera Inspection can search through supported interfaces with no input, search within a supplied area, or check a specific source address such as an RTSP URL. A client sees discovered sources and can quickly use their public records to configure a camera Point. | Supported interfaces, search areas, address validation, and RTSP discovery methods remain to be selected. A general search does not promise to find every camera or RTSP stream |

An illustrative Camera Inspection Strategy enumerates addresses in the requested search area and applies an address-check Primitive to candidates; a focused invocation can apply the same Primitive directly. A completed address check can return the Fact that `127.0.0.1:554` timed out. The Strategy interprets that Fact in the Camera search context; it need not include the individual timeout in the Inspection report or create a public Camera record. These candidate attempts belong to one Inspection run, with no separate runs, stored Inventory inputs, or per-address historical records. The Strategy may provide useful partial subject updates and bounded aggregate diagnostics without retaining a list of every failed address. A directly invoked focused Inspection still has its own Operation report and minimum accepted-request record.

## Variant: Create Points and Blocks with or without Reconnaissance

1. A user creates and configures Points and Blocks without requiring a reconnaissance run, its completion, or a positive finding. The user can supply the necessary source and implementation parameters manually.
2. If Gecko discovers a camera, the client exposes its public record and provides quick access to configuring a Point from it, reusing the available source parameters. Discovery does not by itself create a configured Point.
3. If Gecko does not discover the camera, the user can configure its source manually, for example by supplying an RTSP address. The Camera Inspection supports a specific-address input before Gecko discovers or registers the source; Reconnaissance can use this form when applicable, and a caller can invoke it directly. An absent public record does not establish that the source is absent or unusable.
4. Available hardware and DeepStream/OpenVINO information similarly helps the user select and configure processing Points or Blocks. Incomplete or unavailable reconnaissance results do not prohibit their creation.
5. Whether the resulting configuration can execute at a selected location is a separate question. An unsupported CPU architecture or unavailable required backend may prevent that execution; it does not prohibit creating the Point or Block. The precise validation and launch rules belong to the corresponding contracts and are not settled by this scenario.

Reconnaissance simplifies and accelerates configuration. Its coverage does not define which Points and Blocks the user is allowed to create. Manual configuration remains available when discovery is incomplete or does not cover the user's environment.

## What Must Be Observable

- Gecko's state answers whether Inspection work is currently in progress; it does not assess App readiness.
- Each Inspection run exposes its subject, parameters, progress, partial and final results, blockers, and the conditions of reported information.
- A client can distinguish available Inspections from advertised environment Capabilities. An Inspection result can provide evidence about Capability availability; the check's presence alone does not establish it ([model §2.1](model.md#21-capability-and-inspection)).
- A client can access already published subject records regardless of when it connected or whether current Inspection work has completed.
- An automatic recheck after conditions change has a new run identity. Retrying an accepted direct request returns the previous run without another execution.

## Variant: Explicit Inspection Control

A developer illustrates explicit invocation of an individual Inspection through Gecko's API with a specific Check Target and parameters, without creating an App. The same invocation mechanism is available to other callers subject to the eventual access policy; the main automatic scenario does not impose a developer-only API. Gecko accepts a valid request and returns the run's `operation.id` and observation address, or rejects it with a reason. If the acceptance response is lost, the caller repeats the same request with the same `request_id` and receives the previous run without a second execution. After an external fix, a new request with a new `request_id` creates a distinguishable run.

The caller can also connect during preliminary checks, request cancellation of one run, and start an additional chain through the shared Inspection run management interface. Reports reflect the actual state of the corresponding runs, while Gecko's state reflects current work after the changes. No special preliminary-check completion stage appears. Each run's initiator remains identifiable in its context.

The variant does not assume instant cancellation: propagation to child runs, handling partial results, and resource conflicts require further decisions.

Specific preliminary checks, Reconnaissance Policy rules for selecting subsequent Inspections, Gecko's state format, Zenoh keys, and retention policy are defined by domain contracts and validated on the upward pass. A blocker does not become a general prohibition on the client using subject information already known or a caller requesting another check.
