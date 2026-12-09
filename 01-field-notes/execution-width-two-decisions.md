# Reducing MoE execution width is two decisions

**Design rationale:** separate the weighting rule from the execution plan. "Run five experts" does not specify the model's math.

1. **Weight semantics:** keep the weights assigned over the selected eight and drop the tail, renormalize the retained experts, or choose another weighting. This changes the routed output.
2. **Execution:** dispatch zero-weight experts anyway, or skip them. This changes work while preserving the intended retained-weight formula, subject to numerical differences.

Zeroing is a weight-semantics operation. Skipping is an execution operation. The [MoE vocabulary](../00-foundations/moe-widths.md) also distinguishes candidate-pool masking from post-routing masking, and resident width from both.

## Execution evidence

**Measured, vLLM BF16:** the [December 3 account](../references.md#expert-pruning-investigation) reports less than 1% speed change from zeroing three selected experts' weights, versus about 19% for the physically reduced five-dispatch configuration. Zero weights had not removed their dispatch slots. The [savings note](logical-and-physical-savings.md) retains the arm identities and timing boundaries; the gain is not a pruning-only causal estimate.

## A weighting experiment that did not skip experts

**Measured, vLLM BF16:** a rank-eight lever scaled combine weights after top-eight selection. Selected IDs were unchanged and all eight experts still executed. With the hook off, the scale was exactly 1.0 and output was bit-identical to the unpatched path in the recorded check.

**Observed rules and measured mean mass:** `S` is the original selected-weight sum, one here; `w8` is the eighth-ranked weight.

| Arm | Weight rule | Effective routed mass |
| --- | --- | ---: |
| OFF | Keep all eight normalized weights | 1.0000 |
| NO_RENORM | Zero rank eight; leave ranks one through seven unchanged | 0.9249 |
| PRESERVE_ROUTED_SUM | Zero rank eight; multiply the rest by `S / (S - w8)` | 1.0000 |

**Measured:** at the reported retained mass, preservation rescales the surviving contributions by about 1.081. The run order on one instance, without restart, was OFF, NO_RENORM, PRESERVE, then an OFF sentinel. The evaluations contained 420 records and 54 long items. Comparisons were paired per item against hooked OFF, with bootstrap 95% confidence intervals and gates fixed beforehand for accuracy, reasoning length, truncation, and tokens per correct answer.

**Measured, differences from OFF, one instance and one run order without repeats:** token columns below are mean generated-token differences; brackets are 95% confidence intervals.

| Arm | 420-record correct | 420-record tokens | Long-item tokens | Long truncations | Recorded class |
| --- | ---: | ---: | ---: | --- | --- |
| NO_RENORM | +6 (+1.4 percentage points) | -123 [-268, -6] | -102 [-388, +172] | No change | GREEN |
| PRESERVE_ROUTED_SUM | +1 | +15 [-137, +143] | +446 [+40, +907] | +3 | AMBER-type |

**Measured:** PRESERVE exceeded the pre-set token-cost and truncation gates in this run, without accuracy loss. **Inferred:** its recorded AMBER-type classification is a run-specific cost result, not a general judgment about renormalization. The conservative accuracy conclusion is **no loss in either arm**, not an accuracy gain for NO_RENORM.

**Measured, separate six-prompt smoke check:** reported log-probability shifts were 0.17-0.28 for NO_RENORM and up to 1.97 for PRESERVE, with token divergence in the latter. Measured restart-to-restart drift was about 0.11: NO_RENORM was roughly 1.5-2.5 times that floor, small but not zero; PRESERVE was about 18 times it.

**Hypothesis, untested:** increasing routed magnitude may interact with long context to lengthen reasoning. This experiment does not identify that mechanism.

**Boundary:** one instance, one arm order, no repeated weighting campaign, and only 54 long items. An OFF sentinel is a check on drift, not a substitute for replication.

## The top-five contract is a larger dose

**Observed:** the reduced primary network selected eight, normalized over eight, retained ranks one through five with those weights, and physically executed five, with no further renormalization. It had about 190 resident experts per layer on average, down from 256. The shared expert was untouched.

**Design rationale:** normalizing over eight was intended to preserve the router's trained selection/normalization convention. This is the reason for the design, not proof that another weighting is worse.

**Measured:** early routing telemetry reported retained mass about 0.805; later top-five validation reported a mean of 0.755. Thus the reported range is roughly 75.5-80.5%, consistent with the article's rounded "about 80%." These are different measurement contexts, not two interchangeable estimates from a matched campaign.

**Inferred arithmetic:** the following factors were recomputed as `1 / retained_mass`. They illustrate rescaling at the reported mean masses, not the mean of per-token rescaling factors.

| Dropped | Mass dropped | Renormalization factor |
| --- | ---: | ---: |
| Rank eight only, retained mass 0.9249 | About 7.5% | 1.081x |
| Ranks six through eight, telemetry retained mass 0.805 | About 19.5% | 1.242x |
| Ranks six through eight, later validation retained mass 0.755 | About 24.5% | 1.325x |

**Inferred:** a weighting result at the first dose cannot establish the effect at the other two. Keeping weights leaves each retained expert's contribution unchanged, but the total routed sum shrinks while the shared expert's contribution does not. It does not preserve the overall routed/shared balance.

**Measured and inferred, implementation check:** physical-versus-logical probe log-probability deltas of 0.005-0.06 were consistent with the intended drop-the-tail formula in those captures and suggest that an additional approximately 1.24x rescale was not applied. These limited probes concern the implemented formula, not which weighting would perform better.

**Documented and measured, validation boundary:** the article describes the physical model as "statistically tied" with the runtime-masked reference on the long evaluation. After the recorded longer-budget recovery pass, the selected logical reference passed 54/54; the physical five-way model passed 51/54, then 53/54 on a fresh boot. The eight-way physical and logical arms both passed 54/54; pass outcomes are not identical token streams. **Inferred:** these small, unevenly repeated comparisons are consistent with the article's exploratory framing and leave a directional quality comparison unresolved.

**Observed omission:** renormalize-over-five was never run. The rank-eight result is not evidence that renormalization hurts top-five quality.

## Ties make a rank cutoff less semantic than it looks

**Measured:** 18% of captured rows had exactly equal seventh and eighth weights. The descending-order check found zero violations; this was an empirical check, not a source-level guarantee of ordering.

**Inferred:** at an exact tie in the captured rows, list position rather than weight magnitude appears to decide which expert is dropped. Frequent exact ties suggest low-precision router weights or arithmetic, but do not isolate their cause. A similar issue may occur at the fifth/sixth cutoff. The December article describes the two nonmatching materialization probe streams out of eight as appearing consistent with near-ties at that cutoff, not as a verified cause.

## Working principle and boundary

**Design rationale:** specify both the weighting formula and the dispatch width before comparing cost or quality. Check useful answers and their cost separately.

These observations concern Qwen3.6-35B-A3B, one constrained workload, and the investigated vLLM runtime family for the weighting experiment. They do not establish the better weighting in general or transfer to another architecture. The [case study](../case-studies/moe-expert-pruning-and-width-reduction.md) separates the BF16 evidence from quantization-confounded deployment measurements.
