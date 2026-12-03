# Open questions

An engineering uncertainty backlog, not a task list or promised research program. These questions follow from the current working principles; no experiment is claimed to be in progress.

## When does MoE specialization produce physical savings?

**Status:** open for a specified artifact and runtime. [Logical and physical savings](01-field-notes/logical-and-physical-savings.md) establishes the distinction to investigate, not an MoE result.

Routing to fewer experts does not by itself specify loaded storage or executed work. What remains unknown here is which transformations survive materialization and execution in a concrete deployment, and with what effect on useful output.

Evidence would include original and transformed artifact identities, routing and loaded-shape inspection, memory and execution traces, controlled serving measurements, and task-quality checks. Separate storage, memory, compute, and service-level conclusions.

## When can results from different campaigns be compared?

**Status:** unresolved for any pair of campaigns not yet documented here. [Measurement provenance](01-field-notes/measurement-provenance.md) identifies relevant controls; it supplies no cross-campaign ranking.

The unknown is whether differences reflect the system under study or changes in workload, environment, implementation, or metric definition. An overlapping baseline re-run under both protocols, with raw records and uncertainty, could expose some confounders. Missing provenance may leave a comparison indeterminate.

## Where should agent state and computation live?

**Status:** framing only; no agent implementation or preferred allocation is established.

The working vocabulary distinguishes context, external state, neural inference, retrieval, and deterministic computation. It does not tell us when to reason, retrieve, calculate, invoke a tool, or delegate.

A bounded task with an acceptance criterion, explicit state placement, and alternative implementations could make the question testable. Trace calls, context transfers, task success, latency, and resource use across the whole execution graph, not just a single model response. See [agents](agents/README.md).

## What makes an agent action recoverable and verifiable?

**Status:** framing only. Tool contracts, authority, supervision, and failure domains need examination in a concrete system; they are not settled by naming them.

What remains unknown is how a chosen system behaves after a timeout, retry, partial completion, or incorrect tool result, and how verification affects both correctness and cost.

A bounded, non-destructive test environment with explicit permissions, observable side effects, injected failures, and recorded recovery paths could distinguish model-decision failures from orchestration and tool-contract failures. Check duplicate effects and idempotence explicitly. Apply the narrow conclusions described in [failure boundaries](01-field-notes/failure-boundaries.md).
