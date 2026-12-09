# Open questions

An engineering uncertainty backlog, not a task list or promised research program. These questions follow from the current working principles; no experiment is claimed to be in progress.

## What part of the gain comes from execution width versus residency?

**Status - measured and observed:** one model/runtime investigation has reached materialization and deployment. The [Qwen investigation](case-studies/moe-expert-pruning-and-width-reduction.md) records a faster five-dispatch configuration and lower weight residency with more KV allocation. It does not isolate how much speed came from execution width versus footprint, cache behavior, quantization, or runtime changes.

**Open:** additional usable serving room on the consumer deployment, transfer to other runtimes/hardware, and task quality beyond the bounded evaluations and probes remain unknown.

A comparison that varies dispatched width while holding the resident artifact fixed, followed by a matched physical-compaction comparison, could separate some effects. Keep runtime, workload, precision, and placement controls aligned, and measure memory as well as throughput. The [field note](01-field-notes/logical-and-physical-savings.md) identifies the two mechanisms without assigning the whole gain to either.

## Why did corresponding target runs differ by about 7.5%?

**Status - measured:** there is now a concrete cross-campaign discrepancy, not just a prospective benchmarking concern.

The reduced MTP-off configuration measured about 48.38 tok/s in the earlier target campaign and the grafted MTP-off configuration about 52.02 in the later one. Runtime commit, executable, and model artifact differed; thermal and background-load state were insufficiently captured. The cause is unknown.

Interleaved runs of the corresponding artifacts on each runtime, with captured power, thermal, and background-load state, could narrow the explanation. Until then, retain the [campaign-local comparisons](01-field-notes/measurement-provenance.md) rather than explaining or averaging away the discrepancy.

## Does allocation width materially affect serving capacity?

The adapted llama.cpp expert cache retained a reserve based on selected width eight while the primary network executed five. The rule was observed; its effect on memory headroom, cache slots, speed, or usable concurrency was not measured. The investigation did not establish equivalent width-eight accounting in vLLM.

A controlled reserve-accounting variant could measure those consequences without changing routing semantics. Each runtime needs its own allocation audit and load test; a bookkeeping difference is not itself a demonstrated optimization.

## Does renormalizing over executed experts cost more as more experts are dropped?

**Measured:** the [rank-eight experiment](01-field-notes/execution-width-two-decisions.md) compared keeping versus rescaling the remaining seven weights. Preserving routed mass exceeded the pre-set token-cost and truncation gates, without accuracy loss. That tested one dose, not execution width five.

**Limits (rank-eight experiment):** one instance, one run order, no repeats, small evaluation sets.

**Observed omission:** the reduced path selected and normalized eight, then retained five without renormalization. The renormalize-over-five arm was never run; selecting five from the outset would be another routing intervention.

**Hypothesis and test:** compare both weightings on the same reduced artifact at execution width five, paired on one instance with the same accuracy/cost gates. Optionally compare per-layer hidden-state divergence from full width as a function of routing entropy. There is no basis yet for calling normalize-five better, worse, or equivalent.

## Do these width distinctions transfer to another MoE design?

The [resident/selected/normalization/contribution/execution/allocation vocabulary](00-foundations/moe-widths.md) clarified this Qwen deployment. It has not been tested as a general description of other MoE architectures.

Trace another model's routing and dispatch through its implementation and measurements. Group-limited selection, different weighting functions, token dropping, or shared-expert arrangements may require different distinctions rather than another forced fit to six columns.

## How does MTP interact with the modified primary network?

The graft retained the original width-eight MTP head alongside a five-execution primary network. Campaign-local MTP-on speed gains were measured, but a paired stock-on versus reduced-on quality evaluation was not completed. Tensor hash checks compared tensors before and after the graft; draft-acceptance counters recorded speculation activity, not task quality.

A same-campaign comparison with and without MTP on both models, including task outcomes, acceptance counts, and end-to-end timings, could show what composes and what changes. The reason for the observed MTP-on performance difference remains open.

## Why does the width-reduction gain appear larger with MTP?

**Measured:** the published consumer comparisons gained 17.2% decode with MTP off and 21.7% with MTP on, in different campaigns. **Observed:** the grafted MTP head still executed eight experts alongside the five-expert primary network.

**Inferred:** in this deployment, the optimization appears to compose with speculative decoding; why the relative gain appears larger remains open. The campaign difference and quantization confound prevent reading this as a controlled interaction effect. A same-campaign stock/reduced, MTP-off/on comparison, with matched representations and quality checks, would separate this question from graft integrity.

## What decides whether a speculative draft pays for itself on hybrid CPU/GPU MoE serving?

**Measured:** the [Qwen4 placement case](case-studies/qwen4-mtp-placement-on-a-6gb-gpu.md) recorded similar draft acceptance alongside both decode gains and substantial losses. **Hypotheses:** VRAM oversubscription and CPU contention may explain different slow configurations, but their time costs were not isolated.

**Hypothesis/checks, not run:** record the fallback policy and repeat with NVIDIA's "Prefer No Sysmem Fallback" selected; separate CPU draft threads/affinity; sample shared GPU memory continuously during timed requests. The [field note](01-field-notes/speculative-decoding-net-effect.md#discriminating-checks-not-yet-run) states what each check could discriminate. **Derived:** end-to-end and native decode measurements are both needed.

## Where should agent state and computation live?

**Status:** framing only; no agent implementation or preferred allocation is established.

The working vocabulary distinguishes context, external state, neural inference, retrieval, and deterministic computation. It does not tell us when to reason, retrieve, calculate, invoke a tool, or delegate.

A bounded task with an acceptance criterion, explicit state placement, and alternative implementations could make the question testable. Trace calls, context transfers, task success, latency, and resource use across the whole execution graph, not just a single model response. See [agents](agents/README.md).

## What makes an agent action recoverable and verifiable?

**Status:** framing only. Tool contracts, authority, supervision, and failure domains need examination in a concrete system; they are not settled by naming them.

What remains unknown is how a chosen system behaves after a timeout, retry, partial completion, or incorrect tool result, and how verification affects both correctness and cost.

A bounded, non-destructive test environment with explicit permissions, observable side effects, injected failures, and recorded recovery paths could distinguish model-decision failures from orchestration and tool-contract failures. Check duplicate effects and idempotence explicitly. Apply the narrow conclusions described in [failure boundaries](01-field-notes/failure-boundaries.md).
