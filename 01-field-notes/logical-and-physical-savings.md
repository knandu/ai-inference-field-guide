# Logical savings are not necessarily physical savings

## Zero contribution was not skipped execution

In the [Qwen model-surgery investigation](../case-studies/qwen3.6-expert-pruning.md), one serial vLLM 0.32.0 BF16 comparison measured:

| Configuration | Nonzero contributions | Dispatched experts | Decode tok/s |
| --- | ---: | ---: | ---: |
| Resident-masked eight-way reference | 8 | 8 | 126.7 |
| Same resident mask, five contributions | 5 | 8 | 127.4 |
| Physically reduced five-dispatch path | 5 | 5 | 151.8 |

Zeroing three combine weights changed throughput by less than 1%. The five-dispatch configuration was about 19% faster than the five-contribution logical reference. The 126.7 tok/s arm was already resident-masked, not the unmodified donor.

These were MTP-off measurements on one large GPU and a 40-item serial subset. The logical and physical arms used different runtime builds and boots, generated different token counts, and differed in residency too. The result demonstrates a useful configuration-level gain, not an isolated attribution of all 19% to dispatch width.

## Smaller residency made room for KV

The recorded vLLM startup allocation also changed:

| Resource | Original residency | Physical derivative |
| --- | ---: | ---: |
| Model weight residency | 65.45 GiB | 50.0 GiB |
| KV allocation | 17.92 GiB | 33.37 GiB |
| Reported KV-token capacity | 913,905 | 1,702,393 |

About 15.45 GiB moved from weight residency to KV allocation in this configuration. This is a different mechanism from dispatching fewer experts:

**Reducing execution width removes expert work. Reducing resident width can save weight memory.**

More reported KV-token capacity does not imply the same proportional increase in real user concurrency. Request lengths, scheduling, other state, and latency targets still constrain the service. See [MoE widths](../00-foundations/moe-widths.md) for the quantities being separated.

## Working principle

Follow intended savings through three boundaries: the logical change, the materialized tensors, and actual execution.

For an MoE specialization, distinguish restricting routing from physically removing experts, then check what the runtime loads and executes. Evidence must reach the resource being claimed: serialized bytes, resident memory, transferred data, executed operations, latency, or energy.

Inspect the resulting artifact and loaded shapes, then measure the relevant resource under a stated workload. Also verify that the transformed model still meets the intended task criterion. A resource saving without acceptable behavior is not the same engineering result.

The [PyTorch pruning tutorial](../references.md#pruning-and-materialization) gives a simpler documented example: unstructured pruning retains an original weight tensor and adds a mask. Fewer nonzero weights alone do not establish smaller storage or less executed work. That implementation is not a description of all pruning or sparse execution.

## Boundary

No proportionality between removed parameters and end-to-end savings is asserted here. Compaction, sparse kernels, offloading, quantization, communication, and scheduling can change the outcome. A smaller artifact, lower resident memory, and a faster service are separate claims.

Separating execution-width gains from footprint and cache effects remains an [open question](../open-questions.md#what-part-of-the-gain-comes-from-execution-width-versus-residency).
