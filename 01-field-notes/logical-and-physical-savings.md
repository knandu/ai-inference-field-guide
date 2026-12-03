# Logical savings are not necessarily physical savings

**Support:** a documented implementation example and a working principle, not a local benchmark or an account of a particular MoE specialization experiment.

## Documented example

The [PyTorch pruning tutorial](../references.md#pruning-and-materialization) shows unstructured pruning implemented with an original weight tensor and an additional mask. The effective weight has zeros, but the original tensor retains its shape. Fewer nonzero weights therefore do not, by themselves, establish smaller resident storage or less executed work.

This is a specific implementation example, not a statement that all pruning uses masks or that sparse execution cannot save resources.

## Working principle

Follow intended savings through three boundaries: the logical change, the materialized tensors, and actual execution.

For an MoE specialization, for example, distinguish restricting routing from physically removing experts, then check what the runtime loads and executes. Treat any expected reduction as a hypothesis until evidence reaches the resource being claimed: serialized bytes, resident memory, transferred data, executed operations, latency, or energy.

Inspect the resulting artifact and loaded shapes, then measure the relevant resource under a stated workload. Also verify that the transformed model still meets the intended task criterion. A resource saving without acceptable behavior is not the same engineering result.

## Boundary

No proportionality between removed parameters and end-to-end savings is asserted here. Compaction, sparse kernels, offloading, quantization, communication, and scheduling can change the outcome. A smaller artifact, lower resident memory, and a faster service are separate claims.

The unresolved MoE question is recorded in [open questions](../open-questions.md#when-does-moe-specialization-produce-physical-savings).
