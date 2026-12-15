# Gecko / Inventory: Automatic Reconnaissance and a Late Client

[Inventory model](spec/model.md) · [Gecko runtime model](../../docs/2-gecko-inventory/model.md) · [Mesh / App requirements](../../docs/1-mesh-app/lower-level-requirements.md) · [Development cycle](../../docs/development-cycle.md)

**Status:** an end-to-end scenario for developing 1.0.0 D2 contracts. The execution flow illustrates the [Operation contract](../operation/spec/model.md), the [Mesh / App requirements](../../docs/1-mesh-app/lower-level-requirements.md#gecko--inventory), and the [Inventory contract](spec/model.md). The domain cases illustrate the agreed direction for limited 1.0.0 reconnaissance and independent manual configuration. Their remaining contract details are tracked in the [D2 plan](spec/status.md). Check names are illustrative.

## Scenario Flow

1. The user starts one Gecko. Inventory has typed default inputs; users can add their own inputs without registering subjects. Reconnaissance begins a preliminary Device discovery check as an ordinary Inspection run under the [shared execution and management rules](spec/model.md#6-preliminary-inspections-and-check-chains). The run has its own identity and Operation Report; its context records automatic initiation at Gecko startup. Gecko's state shows that Inspection work is currently in progress.
2. The check finds and verifies a Device under its type-specific acceptance rule. Reconnaissance writes its Subject Record to Inventory as soon as sufficient evidence is available, even if the Inspection continues. Reconnaissance Policy matches this information against applicability conditions of available Inspections and starts a check of the Device's properties or accessibility. A client can see the accepted Device while the next check is still running; discovery alone does not confirm suitability for particular processing.
3. A client connects after Gecko has started work. It receives public subject information already available and the latest available Inspection run reports, then observes new results. The absence of current Inspection work is not evidence of complete information.
4. During its check, the subsequent Inspection reports progress and partial results. If it finds a blocker requiring an external fix, the run ends with `state: failed`, retaining the blocker and results already obtained. In this scenario, the client observes the outcome and available subject information without invoking or managing Inspection runs. Completion of this run does not mean Gecko is still executing an Inspection. A later automatic recheck depends on Reconnaissance Policy and a relevant change in conditions; its trigger remains open.

In step 2, the discovery run examines a Search Scope, while Primitive Facts can concern individual Devices found there. The Strategy interprets those Facts in the discovery context; Reconnaissance checks type-specific acceptance and writes records for verified subjects. Check Input, Fact Subject, and Subject Record identity have different roles; their concrete reference formats remain open.

## Variant: Strategy Needs Subject Information

An accelerator backend check selects its Strategy from the Check Input for a particular GPU. The Strategy needs applicable public GPU identity and driver information. If Reconnaissance knows this before starting the check, its Policy may obtain the information through discovery first. If the missing requirement becomes known only after the backend check starts, that accepted run reports the requirement as a blocker, retains partial results, and ends. Policy may then start an Inspection that can supply the information and, when suitable public records are available, start a new backend-check run. The earlier run is not resumed. A direct request follows the same run semantics. A known negative driver result and an unavailable implementation Primitive are reported as different conditions from missing GPU information.

## 1.0.0 Domain Cases: Limited Reconnaissance

The [Inventory model defines the 1.0.0 check coverage and its limits](spec/model.md#9-limited-reconnaissance-in-100). In a Camera search, suppose the address-check Primitive times out at `127.0.0.1:554` and verifies a different source. The client can see the verified Camera while the search is still running. If the user later requests a focused check of the first address, that run has its own report. The example exercises [Subject Record acceptance](spec/model.md#4-data-blockers-and-reports) and [the Camera Inspection's supported input forms](spec/model.md#9-limited-reconnaissance-in-100).

## Variant: Create Points and Blocks with or without Reconnaissance

1. The client displays a discovered Camera. The user selects its record to reuse the source parameters when creating a Camera Point.
2. On a Gecko without that subject record, the user creates the Point by entering the RTSP address. They can also request a [focused Camera Inspection](spec/model.md#9-limited-reconnaissance-in-100) for that address.
3. The user configures a processing Block manually when information about the required backend is missing. At the chosen location, launch still depends on the applicable execution requirements.

This variant exercises Gecko's [manual configuration and execution rules](../../docs/2-gecko-inventory/model.md#22-reconnaissance-and-manual-configuration).

## What Must Be Observable

- When connecting late or reconnecting, check that the client can read the Device already found and observe the ongoing check and current work. See [late-client observation](spec/model.md#6-preliminary-inspections-and-check-chains).
- Check that the blocker and earlier results remain visible on the concluded run. See [Inspection reports](spec/model.md#4-data-blockers-and-reports).
- Compare the available check with the Capability advertised under the tested conditions. See [Gecko's Capability rules](../../docs/2-gecko-inventory/model.md#21-capability-and-inspection).
- Compare the run identifier returned on a request retry with the identifier of a new check after conditions change. See [Inspection run identity](spec/model.md#8-inspection-in-geckos-zenoh-api).

## Variant: Explicit Inspection Control

A developer illustrates explicit invocation of an individual Inspection through Gecko's API with a specific Check Target and parameters, without creating an App. The same invocation mechanism is available to other callers subject to the eventual access policy; the main automatic scenario does not impose a developer-only API. Gecko accepts a valid request and returns the run's `operation.id` and observation address, or rejects it with a reason. If the acceptance response is lost, the caller repeats the same request with the same `request_id` and receives the previous run without a second execution. After an external fix, a new request with a new `request_id` creates a distinguishable run.

The caller can also connect during preliminary checks, request cancellation of one run, and start an additional chain through the shared Inspection run management interface. Reports reflect the actual state of the corresponding runs, while Gecko's state reflects current work after the changes. No special preliminary-check completion stage appears. Each run's initiator remains identifiable in its context.

The variant does not assume instant cancellation: propagation to child runs, handling partial results, and resource conflicts require further decisions.

Specific preliminary checks, Reconnaissance Policy rules for selecting subsequent Inspections, Gecko's state format, Zenoh keys, and retention policy are defined by domain contracts and validated on the upward pass. A blocker does not become a general prohibition on the client using subject information already known or a caller requesting another check.
