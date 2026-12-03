# Open questions

An engineering uncertainty backlog, not a task list or promised research program. These questions follow from the current working principles; no experiment is claimed to be in progress.

## What part of the gain comes from execution width versus residency?

The [Qwen investigation](case-studies/qwen3.6-expert-pruning.md) now records both a faster five-dispatch configuration and lower weight residency with more KV allocation. It does not isolate how much speed came from execution width versus footprint, cache behavior, quantization, or runtime changes.

A comparison that varies dispatched width while holding the resident artifact fixed, followed by a matched physical-compaction comparison, could separate some effects. Keep runtime, workload, precision, and placement controls aligned, and measure memory as well as throughput. The [field note](01-field-notes/logical-and-physical-savings.md) identifies the two mechanisms without assigning the whole gain to either.

## Why did corresponding target runs differ by about 7.5%?

The reduced MTP-off configuration measured about 48.38 tok/s in the earlier target campaign and the grafted MTP-off configuration about 52.02 in the later one. Runtime commit, executable, and model artifact differed; thermal and background-load state were insufficiently captured. The cause is unknown.

Interleaved runs of the corresponding artifacts on each runtime, with captured power, thermal, and background-load state, could narrow the explanation. Until then, retain the [campaign-local comparisons](01-field-notes/measurement-provenance.md) rather than explaining or averaging away the discrepancy.

## Does allocation width materially affect serving capacity?

The adapted llama.cpp expert cache retained a reserve based on selected width eight while the primary network executed five. The rule was observed; its effect on memory headroom, cache slots, speed, or usable concurrency was not measured. The investigation did not establish equivalent width-eight accounting in vLLM.

A controlled reserve-accounting variant could measure those consequences without changing routing semantics. Each runtime needs its own allocation audit and load test; a bookkeeping difference is not itself a demonstrated optimization.

## What changes with select-five and normalize-five routing?

The reduced path selected and normalized eight, then retained five weights without renormalization. Selecting and normalizing five would change the combine weights, not merely remove three dispatch slots.

That arm was not evaluated. Paired routing checks and bounded task evaluations against the existing path could establish what changes before comparing speed. There is no basis yet for calling normalize-five better, worse, or equivalent.

## Do these width distinctions transfer to another MoE design?

The [resident/selected/normalization/contribution/execution/allocation vocabulary](00-foundations/moe-widths.md) clarified this Qwen deployment. It has not been tested as a general description of other MoE architectures.

Trace another model's routing and dispatch through its implementation and measurements. Group-limited selection, different weighting functions, token dropping, or shared-expert arrangements may require different distinctions rather than another forced fit to six columns.

## How does MTP interact with the modified primary network?

The graft retained the original width-eight MTP head alongside a five-execution primary network. Campaign-local MTP-on speed gains were measured, but a paired stock-on versus reduced-on quality evaluation was not completed. Tensor hashes and draft-acceptance counters establish integrity and activity, not task quality.

A same-campaign comparison with and without MTP on both models, including task outcomes, acceptance counts, and end-to-end timings, could show what composes and what changes. The reason for the observed MTP-on performance difference remains open.

## Where should agent state and computation live?

**Status:** framing only; no agent implementation or preferred allocation is established.

The working vocabulary distinguishes context, external state, neural inference, retrieval, and deterministic computation. It does not tell us when to reason, retrieve, calculate, invoke a tool, or delegate.

A bounded task with an acceptance criterion, explicit state placement, and alternative implementations could make the question testable. Trace calls, context transfers, task success, latency, and resource use across the whole execution graph, not just a single model response. See [agents](agents/README.md).

## What makes an agent action recoverable and verifiable?

**Status:** framing only. Tool contracts, authority, supervision, and failure domains need examination in a concrete system; they are not settled by naming them.

What remains unknown is how a chosen system behaves after a timeout, retry, partial completion, or incorrect tool result, and how verification affects both correctness and cost.

A bounded, non-destructive test environment with explicit permissions, observable side effects, injected failures, and recorded recovery paths could distinguish model-decision failures from orchestration and tool-contract failures. Check duplicate effects and idempotence explicitly. Apply the narrow conclusions described in [failure boundaries](01-field-notes/failure-boundaries.md).
