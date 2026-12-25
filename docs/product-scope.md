# Product scope

## Product boundary

AgentFlowMesh is intended to provide reusable execution behavior for typed workflows and agent/tool steps. Its focus is the execution lifecycle: retries, idempotency, approvals, recovery, replay, and observable execution state.

The consuming product retains its domain model, business rules, policy choices, and interpretation of workflow outcomes. AgentFlowMesh is not intended to become the owner of consumer-specific business policy.

## Capability areas in the product concept

| Capability area | Intended purpose | Documentation status |
|---|---|---|
| Typed workflow and step execution | Express execution in terms of typed workflows and agent/tool steps. | Part of the stated concept; contract and supported forms remain open. |
| Retry handling | Handle eligible failed or interrupted attempts. | Intended capability; retry conditions and guarantees are undecided. |
| Idempotency | Reduce unintended duplicate effects when requests or steps repeat. | Intended capability; identity and guarantee boundaries are undecided. |
| Human approvals | Represent workflow points that require human authorization or judgment. | Intended capability; approval policy belongs to the consumer and details remain open. |
| Recovery | Inspect and continue appropriate workflows after interruption or failure. | Intended capability; recovery semantics are undecided. |
| Replay | Inspect or replay past execution where meaningful and safe. | Intended capability; determinism and side-effect rules are undecided. |
| Observable execution state | Expose progress, outcomes, and relevant failure context. | Intended capability; observability and retention requirements remain open. |

## Product-level expectations

The concept points toward execution behavior that is:

- understandable to the people operating a workflow;
- explicit about retries, approvals, and interrupted execution;
- careful about repeated requests and possible duplicate effects;
- recoverable under defined conditions; and
- reviewable through observable execution state.

These are product expectations to validate, not measured properties or existing implementation guarantees.

## Consumer-owned responsibilities

The following remain with each consuming product:

- business and domain rules;
- the meaning and validity of workflow outcomes;
- authorization policy for domain-specific actions;
- decisions about which activities require human approval;
- obligations specific to a consuming domain or jurisdiction; and
- customer-facing workflows and product experience.

## Non-goals and boundaries

- **Not a consumer business-policy engine.** The product concept does not transfer domain decisions or commercial rules from consuming products.
- **Not an assertion of exactly-once behavior.** No delivery, processing, or side-effect guarantee has been selected.
- **Not a universal approval policy.** Approval needs depend on the consumer's context.
- **Not a proven deployed product.** This documentation does not establish software implementation, customer adoption, production operation, or measured reliability.
- **Not a selected infrastructure design.** No runtime, persistence technology, queue, scheduler, worker topology, or hosting arrangement is prescribed.

## Scope still to be resolved

- initial workflow patterns and representative use cases;
- expected retry, cancellation, timeout, and failure semantics;
- idempotency identity and duplicate-effect boundaries;
- approval, delegation, expiry, and rejection behavior;
- recovery and replay guarantees and limitations;
- observable execution information and retention expectations;
- security, authorization, tenant isolation, and audit needs;
- compatibility, versioning, and deprecation expectations; and
- appropriate delivery and support model.

## Relationship to implementation

This document describes only the product-level scope currently supported by the concept. It intentionally does not prescribe components, services, databases, message brokers, programming languages, APIs, or deployment topology.
