# Qwen3.6 expert pruning: from masking to model surgery

**Scope:** this materialization and runtime-integration overview describes the same investigation as [MoE expert pruning and execution-width reduction](moe-expert-pruning-and-width-reduction.md), which focuses on weighting semantics and evidence boundaries.

The starting observation was that a constrained workload appeared not to depend strongly on every routed expert. The engineering question was whether that observation could become a smaller inference artifact or less executed work.

The donor already ran on the target. This was an efficiency investigation, not a demonstration that pruning was required to make it runnable.

## Transformation and materialization

The donor's 40 primary layers contained 10,240 routed experts. The materialized derivative removed 2,642 and retained **7,598**, with **167-231 per layer**. Surviving experts were renumbered, and router rows followed the same mapping. Shared experts and attention structure were retained.

The principal reduced path selected eight experts, normalized their weights over eight, retained five contributions, and physically dispatched five. It did not renormalize those five. The [model note](../models/qwen3.6-35b-a3b.md) and [width vocabulary](../00-foundations/moe-widths.md) explain why each number matters.

The BF16 checkpoint fell from approximately **71.90 GB to 55.27 GB**, using decimal GB. That is artifact size, not a measurement of runtime memory.

## Runtime work

Both vLLM and llama.cpp were adapted to the modified architecture. The vLLM work was in a few Python-side changes; its fused MoE kernel source was unchanged. llama.cpp required changes spanning conversion, hyperparameters, loading, and graph construction.

A later GGUF graft restored the publisher's original MTP head. The primary network still executed five experts per layer; the original MTP path retained 256 residents and width-eight execution. These were experimental adaptations, not capabilities assumed of unmodified upstream runtimes.

## What validation answered

Physical materialization was compared with the appropriate logical references: physical eight-way execution against the resident-masked eight-way reference, and physical five-way execution against a reference with five nonzero contributions but eight dispatched experts.

Shapes and mappings were checked; the original BF16 verifier sampled tensor values rather than exhaustively comparing every value. Deterministic probes and bounded evaluations supported close behavior to the corresponding masked references, with some divergences. This is evidence about materialization fidelity, not a finding that five experts equal eight in general.

The later MTP graft had a different integrity check: recorded hashes matched all 733 quantized trunk tensors and 20 head tensors to their respective pre-graft sources. That does not upgrade the earlier BF16 sampling into a full donor-byte audit.

Conversion, quantization, and enabling MTP introduce further seams. Hash equality, finite graph probes, and completed timing runs are not substitutes for task-quality checks. A paired stock-on versus reduced-on MTP quality evaluation remains open.

## Representative serving evidence

In one serial BF16 vLLM comparison on a large GPU (model and VRAM size not specified here), zeroing three selected experts' contributions barely changed throughput, while the physically reduced five-dispatch configuration was about **19% faster** than that logical reference. Reduced weight residency also left about **15.45 GiB more allocation for KV** in the measured vLLM startup configuration. That allocated KV space is not measured serving capacity. [Logical and physical savings](../01-field-notes/logical-and-physical-savings.md) keeps the execution and memory mechanisms separate.

On the constrained hybrid llama.cpp target (Ryzen 7 9700X, 64 GB RAM, GTX 1660 Super 6 GB), campaign-local reduced-versus-stock decode gains were approximately **17-24%** across the relevant MTP-off and MTP-on comparisons. Experts were host-backed with a GPU expert cache. Additional usable serving capacity on this target was not measured.

A separate large-GPU Q8 comparison instead measured the reduced model at about **0.94x stock decode throughput**. Structure can help in one resource regime without helping in another. The target comparisons also used different stock and reduced quantization recipes. [Measurement provenance](../01-field-notes/measurement-provenance.md) records the campaign and metric distinctions rather than pooling these results.

## What survived abstraction

- [MoE widths](../00-foundations/moe-widths.md): resident, selected, normalized, contributing, executed, and accounted-for experts are not interchangeable.
- [Logical and physical savings](../01-field-notes/logical-and-physical-savings.md): skipped contributions are not necessarily skipped work; smaller residency is another mechanism.
- [Architecture becomes runtime contract](../01-field-notes/architecture-becomes-runtime-contract.md): flexible execution can coexist with assumptions elsewhere.
- [Measurement provenance](../01-field-notes/measurement-provenance.md): campaign identity and resource regime constrain comparisons.
- [Labels and representation](../01-field-notes/labels-and-physical-representation.md): similarly named quantized artifacts need not be matched controls.

## What remains uncertain

The attribution of gains among execution width, resident footprint, cache behavior, quantization, and runtime is unresolved. So are allocation-width consequences, normalize-five routing, and the MTP interaction with a structurally changed primary network. The [open questions](../open-questions.md) name evidence that could reduce those uncertainties.

## Source basis

This account distills the author's retained model, runtime, validation, deployment, and MTP records and their December 2026 synthesis. Those records are the basis for the numerical and implementation observations here. Protected evaluation material and private selection details are not reproduced.

The public article, [Can Expert Pruning Buy Back Serving Capacity and Decode Speed?](../references.md#expert-pruning-investigation), supplies the narrative. It is not a replacement for the more specific campaign and validation distinctions retained in these notes.
