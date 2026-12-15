# Inventory

Inventory is a separately versioned Gecko domain subsystem for typed Inputs, accepted Subject Records, and diagnostic work. Reconnaissance selects Inspections and updates Subject Records. Inspections use [Operation](../operation/README.md) for their common run lifecycle.

## Contents

- [Model and contract](spec/model.md) covers domain responsibilities, public actions, data lifecycle, Inspection execution, and the interface Gecko exposes.
- [D2 decision status and work plan](spec/status.md) tracks accepted decisions, open questions, and validation work.
- [Decision history](spec/history.md) records alternatives, reasons, and changes to the model and vocabulary.
- [Automatic reconnaissance scenario](scenario.md) follows one Gecko from startup through a late client's observation and includes explicit Inspection and manual configuration variants.
- [Operations and reconnaissance research](research/operations-and-reconnaissance.md) records the comparison of existing approaches that informed the design.

## Documentation ownership

The Inventory model owns the subsystem's domain rules. The [Gecko runtime model](../../docs/2-gecko-inventory/model.md) owns runtime responsibilities, Capability semantics, and the use of Inventory in configuration and execution. The [Mesh / App requirements](../../docs/1-mesh-app/lower-level-requirements.md#gecko--inventory) describe what that consumer needs. The [Operation contract](../operation/spec/model.md) defines the shared execution and reporting mechanics.

The Inventory model comes from the Inventory sections of D2 model revision 0.34. The [decision status](spec/status.md#d2-progress) tracks this design work. The Inventory release and compatibility scheme remains open.
