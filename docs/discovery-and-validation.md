# Discovery and validation

## Purpose

This document records questions and proposed validation expectations that remain open for the AgentFlowMesh product concept. It is not an approved execution plan, implementation specification, architecture, or release gate.

## Product and user questions

- Who builds workflows that combine typed steps, agents, and tools?
- Who is accountable for operating and recovering those workflows?
- Which workflow patterns and failure scenarios are sufficiently common to justify a reusable product?
- Which user problem is most important: retry handling, interruption recovery, approval coordination, replay, or execution visibility?
- What observable evidence would demonstrate that the product improves execution reliability or operator understanding?

## Execution semantics

- Which failures are retryable, and which must stop immediately?
- How should retry limits, delays, cancellation, timeouts, and exhausted attempts be described?
- What is the scope of an idempotency key, and how are repeated requests identified?
- Which duplicate-effect guarantees can be made, and where do external side effects limit those guarantees?
- What does recovery mean for a partially completed workflow?
- Under which conditions is replay safe, meaningful, or prohibited?
- What execution state and failure context do operators need to see?

## Approvals and consumer boundaries

- Which decisions should wait for human approval in the initial validated use cases?
- Who may approve, reject, or delegate an approval?
- What happens when an approval expires or becomes invalid?
- How are consumer-owned business rules and domain policies kept outside the shared execution capability?
- Which security, authorization, audit, and tenant-boundary expectations apply to representative consumer scenarios?
- Are any regulated, financial, clinical, safety, employment, or other consequential-use obligations relevant to the selected workflows?

## Compatibility and delivery

- What workflow and step contract is useful to more than one real consumer?
- What compatibility and deprecation expectations would consumers need?
- Which execution guarantees can be tested independently of a specific implementation?
- What distribution form is appropriate for the validated use cases?
- What supported environments and operational support expectations follow from that choice?

These are discovery questions. They do not select a package, SDK, service, API, runtime, persistence technology, worker topology, queue, or deployment platform.

## Proposed validation expectations

The product research suggested the following categories as possible checks. They are retained as proposed validation expectations, not approved requirements or evidence of existing implementation.

1. With authorized representative inputs, a workflow should exhibit the intended step-execution behavior and expose relevant assumptions.
2. Execution outcomes should be traceable to input context and the applicable versions of the workflow or contract definitions, once those concepts are defined.
3. Missing, malformed, unauthorized, or stale inputs should fail explicitly rather than producing fabricated execution results.
4. Access boundaries should prevent cross-customer data exposure, and sensitive actions should be auditable where relevant.
5. Human approval should remain available for consequential decisions when required by the consuming product's context and obligations.
6. Recovery, retry, and replay scenarios should be evaluated against explicit expected outcomes, including partial completion and external side-effect cases.

## Evidence required before claims are made

Do not claim exactly-once execution, zero duplicate effects, lossless recovery, deterministic replay, production reliability, tenant isolation, or regulatory compliance without evidence that supports the exact scope of the claim.

Useful evidence may eventually include representative workflow fixtures, expected state transitions, retry and interruption cases, approval scenarios, repeated-request tests, replay constraints, security tests, and feedback from intended users. The exact evidence set and pass criteria have not been selected.

## Decisions intentionally left open

No architecture or implementation decision is established by this document. In particular, it does not choose a technology stack, service topology, database, persistence mechanism, scheduler, queue, worker model, API, event contract, programming language, execution algorithm, deployment platform, distribution form, or release process.

Those decisions should follow validated user needs, representative workflow behavior, consumer boundaries, and measurable requirements rather than being inferred from this discovery note.
