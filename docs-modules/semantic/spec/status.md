# Semantic decision register and parallel development plan

## Progress

Updated December 18, 2026. **Next step (S1)** — review the [zone entry scenario](../scenario.md) and select the smallest vocabulary and expected results that two independent consumers can check.

| ID | Area or question | Status | Completed work and remaining work |
|---|---|---|---|
| S0 | Subsystem boundary | Accepted at the model level | [Model §§1–3](model.md#1-accepted-boundary) assigns the common language to Semantic and integration to its consumers. |
| S1 | First scenario and vocabulary | Under discussion | A candidate uses a track, a zone and an entry. Decide which observations, relations, events and negative cases belong in the first experiment. |
| S2 | Identity, time and evidence | Open | Define reference scope across sources and restarts, scene time versus publication time, interval boundaries and links to supporting observations. |
| S3 | Uncertainty and change | Open | Select how to express gaps, hypotheses, scores, late arrivals, duplicates and corrections. Define consequences for derived claims or explicitly limit the first contract. |
| S4 | Language and compatibility | Open | Define well-formed assertions and their interpretation, vocabulary extension, version compatibility, unknown types and invalid input. Choose a minimal test representation and decide how to version the subsystem. |
| S5 | Independent experiment | Open | After S1–S4, test production, interpretation and reuse of derived results. Record inputs, outputs, failures and limitations. No implementation or results yet. |
| S6 | Gecko integration | Open | Consumer boundaries are recorded. Agree the required subset with D1–D4 and validate applicable interfaces on the upward pass. |
| S7 | Hybrid representations and prediction | Deferred until S5 review | Establish a symbolic baseline first. Then assess the value of embeddings, JEPA and explicit predictions against a concrete task. |

## Decision record

**December 18, 2026 · S0.** The D0–D4 design discussion established Semantic as an independent foundational subsystem. A mandatory combined log per Gecko would mix unrelated Apps and tie a task's result to placement. A mandatory semantic output per Line would constrain simple decoders. Instead, Points publish or consume streams, Lines expose selected interfaces, and Apps choose their results. The [consumer requirements](../../../docs/1-mesh-app/lower-level-requirements.md#semantic) and [catalog](../../../docs/core-modules.md#core-sem-boundary-and-work) record the consequences. The decision covers responsibilities and permits parallel development. It selects no implementation.

## Work order and completion criteria

1. **Specify a small contract (S1–S4).** Work alongside D2. Once S1 selects a case, develop S2 and S3 together using concrete sequences. Resolve S4 against those decisions. Finish when independent readers can determine which expressions are valid, what each means and which results are expected for every supported case.
2. **Test the contract in isolation (S5).** Use a producer, a rule and a second consumer with fixed inputs. Compare expected and actual results, including ambiguous input. Record the tested revision, reproduction steps and limitations. A discrepancy returns to the owning decision. This work can proceed before runtime integration is available.
3. **Validate selected uses (S6).** During D2–D4, collect requirements from consumers as they become available. At U4 check provider compatibility when a Block is involved. At U3 check typed transfer and reuse across Lines. At U2 check discovery and access. At U1 verify the selected App result with a client and record evidence or unresolved gaps against [R2 and R8](../../../docs/development-cycle.md#2-remaining-decisions-needed-to-make-100-specific-enough-to-implement). If the local scenario omits Semantic, keep integration open for a suitable scenario.

The first independent milestone ends with a reviewed contract and reproducible S5 evidence. Integration has its own evidence under S6. Neither the research track nor completion of the entire Semantic plan is a prerequisite for the [current Inventory work](../../inventory/spec/status.md#d2-progress).
