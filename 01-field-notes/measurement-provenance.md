# Measurements have provenance

## A corresponding configuration differed by 7.5%

**Measured:** the [Qwen investigation](../case-studies/qwen3.6-expert-pruning.md) recorded about **48.38 tok/s** for the reduced MTP-off artifact in one constrained-target campaign and **52.02 tok/s** for the corresponding grafted MTP-off configuration in a later campaign.

That is about 7.5% apart. The recorded runtime commit, executable, and model artifact differed; thermal and background-load state were not sufficiently captured. The cause remains unknown. MTP being off in both runs did not make their provenance identical.

**Design rationale:** retain campaign-local comparisons, as the [December article](../references.md#expert-pruning-investigation) does; do not pool away the discrepancy or invent its cause.

The short target measurements used native server decode timings: concurrency one, 512 input tokens, 128 generated tokens, and medians of three trial means with eight measured requests per trial. Those protocol similarities do not erase the recorded differences.

## Different measurements answered different questions

- The serial vLLM comparison measured per-request decode on a 40-item subset. Its approximately 19% gain was relative to a resident-masked, five-contribution logical reference.
- A separate vLLM concurrency sweep compared the unmodified donor with the physical derivative. Concurrency-one whole-run output throughput was 148.7 versus 154.5 tok/s, about 4%; the measured gain reached about 23-25% at concurrency 16-64. Whole-run rates include prefill and ramp/tail, so these are not interchangeable with serial decode rates.
- On the hybrid CPU/GPU target, the relevant campaign-local decode gains were about 17-24%. A separate fully offloaded large-GPU Q8 llama.cpp comparison measured 233.7 tok/s stock versus 220.3 reduced, about 0.94x stock.
- **Measured and derived:** in the [Qwen4 placement case](../case-studies/qwen4-mtp-placement-on-a-6gb-gpu.md), CPU-only MTP raised native decode about 20%, but AIPerf reported only +1.4% end-to-end for the short output. A decode-only metric can overstate the serving gain. Separate D/E sessions also had MTP-off medians of 34.65 and 31.46 tok/s (E 9.2% below D), reinforcing the need for session-local pairs.

**A structural optimization can help in one resource regime and not another.** Do not pool these measurements into one pruning-speedup number.

The target comparisons themselves were:

| Campaign-local comparison | Stock decode tok/s | Reduced decode tok/s | Change |
| --- | ---: | ---: | ---: |
| Earlier campaign, MTP off, 128 output tokens | 41.28 | 48.38 | +17.2% |
| Later graft campaign, original MTP on, 128 output tokens | 58.19 | 70.81 | +21.7% |
| Later graft campaign, original MTP on, 2048 output tokens | 57.74 | 71.32 | +23.5% |

The longer-output result used two single-request repetitions rather than the short protocol's three trial means. There was no fresh stock-off arm in the later campaign; these rows are not one four-arm MTP experiment. Stock and reduced Q4-family artifacts also had [different representations](labels-and-physical-representation.md), so target gains are configuration-level results rather than pruning-only effects.

Prompt processing was another metric: the short later-campaign MTP-on comparison measured 187.44 versus 243.93 tok/s prefill. That does not establish a corresponding decode gain. Nor do timing or draft-acceptance counters establish task quality.

## An accuracy pass can hide a cost failure

**Measured:** in the [rank-eight weighting comparison](execution-width-two-decisions.md), PRESERVE_ROUTED_SUM had no accuracy loss but exceeded the pre-set token-cost and truncation gates.

**Limits (rank-eight weighting):** one instance, one run order, no repeats, small evaluation sets.

**Measured:** the paired arms ran without restart, with an OFF sentinel at the end; a separate restart-drift measurement supplied a noise floor.

**Design rationale:** this is a cheap in-session A/B pattern. Gate on cost per useful answer as well as correctness, and distinguish a small shift from zero when it is above measured drift.

## Same label, different recipe

**Observed:** retained expert-weight tensor histograms differed despite familiar Q4-family labels:

| Artifact | Expert-weight tensors | Imatrix metadata |
| --- | --- | --- |
| Stock UD-Q4_K_M | Q5_K: 38; Q4_K: 82; Q6_K: 3 (123 total) | Keys present |
| Reduced Q4_K_M, before MTP graft | Q6_K: 20; Q4_K: 100 (120 total) | No keys |

**Observed:** these are tensor counts, not expert counts. The retained tensor inventory identifies three routed expert-weight tensors in the original MTP head: one Q5_K and two Q4_K. Stock's 123 therefore includes the primary stack's `40 * 3 = 120` plus those three; the reduced histogram describes the headless, pre-graft artifact.

**Inferred:** neither recipe is uniformly higher precision. Explaining the count difference does not make the primary-network quantization recipes match.

**Observed omission:** metadata shows no imatrix keys in the reduced artifact; the quantizer invocation was not retained. Missing metadata is not proof that no imatrix was used.

**Design rationale:** retain the quantizer command line, calibration settings, and tensor identities, not only the output label. See [labels and physical representation](labels-and-physical-representation.md).

## Working principle

Keep a result attached to the environment, artifact, workload, protocol, and metric definition that produced it. At minimum, preserve:

- Model and tokenizer revisions; transformations, quantization, and generation settings.
- Runtime revision and configuration; hardware, device count, drivers, and relevant resource limits.
- Input/output length distributions, request count, arrival pattern, concurrency, batching, and cache state.
- Commands and timing boundaries; warmup policy, repetitions, variability, errors, timeouts, and raw results.

Do not silently exclude failed requests from a claim about service performance. Say which requests and tokens count, and distinguish offered load from completed work. Throughput alone does not establish output quality or useful task completion.

Within one campaign, controls can make a particular comparison defensible; shared campaign membership alone does not make it fair. Across campaigns, environments or protocols may differ in ways that explain the result. List those differences and remeasure under aligned conditions when a causal comparison matters.

The [vLLM benchmark interface](../references.md#serving-benchmarks) makes several of these choices explicit: workload length, arrival rate, concurrency, warmups, result capture, and latency metrics are separate controls or outputs.

## Boundary

This is not a universal benchmark protocol. An exploratory probe can be useful with an incomplete record if its limits are explicit. Repeated measurements describe variability under the tested conditions; they do not establish portability to other workloads or implementations.

The [cross-campaign discrepancy](../open-questions.md#why-did-corresponding-target-runs-differ-by-about-75) remains open rather than receiving a plausible but untested explanation.
