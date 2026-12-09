# MoE expert pruning and execution-width reduction

**Scope:** this weighting-and-evidence account describes the same investigation as [Qwen3.6 expert pruning: from masking to model surgery](qwen3.6-expert-pruning.md), the materialization and runtime-integration overview.

## Question

**Design rationale:** ask two questions separately: can workload-constrained expert removal reduce weight residency, and can executing fewer selected experts save work without unacceptable behavior?

The [November 24 article](../references.md#expert-pruning-investigation) describes the candidate-pool experiment; the December 3 article follows materialization and deployment.

## System

**Documented:** Qwen3.6-35B-A3B has 40 primary layers, each with 256 routed experts and one shared expert, with top-eight routed selection. See the [existing model note](../models/qwen3.6-35b-a3b.md) and its upstream references.

**Observed:** experiments used vLLM BF16 on a large GPU (model and VRAM size not specified here) and adapted llama.cpp GGUF artifacts on a Ryzen 7 9700X with 64 GB RAM and a GTX 1660 Super 6 GB. These were different evidence paths, not one interchangeable model/runtime pair.

## What was done

**Observed:** a constrained candidate-pool cut was physically materialized: 2,642 of 10,240 routed experts were removed, leaving 7,598, with heterogeneous counts of 167-231 per layer. Surviving expert indices and router rows were renumbered together. The BF16 checkpoint shrank from about 71.90 GB to 55.27 GB, approximately 23%.

**Observed:** the reduced primary path selected eight, normalized over eight, kept the original weights of ranks one through five, and executed five without renormalizing. Separately, a rank-eight weighting lever tested dropping versus rescaling without skipping any expert. The [field note](../01-field-notes/execution-width-two-decisions.md) records those two decisions and the larger dose implied by dropping three experts.

**Observed:** a later GGUF graft copied the publisher's 20 MTP tensors unchanged. Recorded hash checks matched all 733 reduced-trunk tensors byte-for-byte before and after the graft. The primary network executed five experts; the grafted MTP path retained eight. The hash checks compared tensors before and after the graft, not answer quality.

## Evidence by artifact

**Observed provenance:** "No" below means no quantization difference between the compared arms; it does not mean every other variable was controlled.

| Evidence | Artifact | Quantization confound? |
| --- | --- | --- |
| Rank-eight weighting test | vLLM BF16 | No |
| Physical versus masked top-five materialization | vLLM BF16 | No |
| Zero versus skip: less than 1% versus about 19% | vLLM BF16 | No |
| Decode +17.2% / +21.7%, prompt processing +30.1%, GPU model buffers | llama.cpp GGUF Q4-family deployment | Yes: different recipes; imatrix metadata only in stock |

**Measured, recorded identities:** these are full SHA-256 values from the retained evidence, not fresh hashes of unavailable model files.

| Object identified | SHA-256 |
| --- | --- |
| Canonical materialization manifest | `3fbca4af17c1444c053c5e89d0f0a497c713052c44bc3112dad6897ead7fb14f` |
| Frozen 54-item long evaluation | `392CE9D585FE43058E295D526E801C60C30AECD7B7062198533B2E310CE67157` |
| Reduced Q4_K_M GGUF, before graft | `32bd0b8bd9eadc63b5cac718e683446be24d9126fe41e9468d23aa94be5c8737` |
| Reduced Q4_K_M GGUF, after MTP graft | `f89c9e01193554b251e22d3dfc0c45ef7aea473d843ae6a1f41579bbcfa4f7b9` |

**Observed boundary:** the materialization identity hashes its canonical manifest, not every checkpoint weight byte. A full content hash for the 420-record evaluation was not supplied. Frozen means fixed bytes before the comparison, not an untouched holdout: the long instrument had already been used during width exploration.

**Observed, calibration:** BF16 was unquantized. No calibration pass is recorded for the reduced artifacts; reduced Q4_K_M and MXFP4_MOE were reported as default-setting quantizations. The available reduced Q4 metadata has no imatrix keys, but the quantizer invocation was not retained, so absence of an imatrix pass is not established by that metadata. Expert-saliency measurement selected experts; it was not quantization calibration.

**Design rationale:** a future imatrix pass should exercise the reduced model at execution width five, rather than silently calibrating a different execution path.

## Results

**Limits:** rank-eight weighting used one instance and one run order, without repeats; evaluation sets were small, materialization checks were unevenly repeated, and the random control had too few repeats to support a general pruning method.

**Measured, rank-eight weighting:** neither arm lost accuracy against hooked OFF. Keeping the surviving weights passed the recorded gates; preserving routed mass increased long-answer tokens by 446 [40, 907] and added three truncations, exceeding the pre-set token-cost and truncation gates. The [weighting note](../01-field-notes/execution-width-two-decisions.md) retains the paired intervals.

**Documented and measured, materialization:** the article describes the physical model as "statistically tied" with the runtime-masked reference and the probe comparisons as "near-identical." In the retained probe captures, physical-versus-logical log-probability deltas were 0.005-0.06, and six of eight top-five continuations matched exactly. After the recorded longer-budget recovery pass, the selected five-contribution logical reference passed 54/54 long items; physical five-way runs passed 51/54 and 53/54. Eight-way physical and logical arms both passed 54/54. This checks physical versus masked, not five versus eight; the article's evidence for five being enough comes from day-to-day use on the target workload. Renormalize-over-five was never run.

**Observed, evaluation caveats:** the Tamil evaluation items were model-authored, with native-speaker review pending. The retained materialization summary does not establish the long instrument's original construction or independence; do not relabel it as a public benchmark.

**Measured, execution and deployment:** zeroing three contributions changed serial vLLM throughput by less than 1%, while the physical five-dispatch configuration gained about 19%. The consumer deployment's campaign-local gains were +17.2% decode without MTP, +21.7% with the original MTP head, and +30.1% prompt processing in the MTP campaign. Stock and reduced GGUF quantization recipes differed. These are configuration-level gains, not pruning-only effects.

**Observed capacity boundary:** the [vLLM startup KV figures](../01-field-notes/logical-and-physical-savings.md#smaller-residency-made-room-for-kv) on the large-GPU system report allocated space, not measured serving capacity.

**Measured and inferred:** in adapted llama.cpp on the Ryzen 7 9700X with 64 GB RAM and GTX 1660 Super 6 GB, GPU model buffers fell from 1,921 to 1,282 MiB, but routed experts were host-resident and quantization differed. As the article suggests, that reduction likely reflects the differing quantization recipes as much as pruning. Additional usable serving capacity in this hybrid CPU/GPU configuration remains unmeasured; memory headroom is not a concurrency benchmark. See [savings](../01-field-notes/logical-and-physical-savings.md) and [measurement provenance](../01-field-notes/measurement-provenance.md).

## Failed attempts

**Measured, earlier candidate-pool experiment:** at about 20% unconstrained removal, Tamil comprehension dropped roughly 35%; output-format failures were about 29%. **Inferred:** routing frequency alone appeared insufficient for that attempted cut.

**Observed response:** subsequent cuts used per-layer caps, protection of instruction/format behavior, predictions frozen before evaluation, and a random same-size control. These are the publicly described guardrails, not a disclosure of the private selection procedure.

## Unresolved

**Hypotheses and open questions:** routed-magnitude effects on long reasoning, the weighting choice at execution width five, tie-boundary behavior, allocation-width consequences, and why the apparent width-reduction gain is larger with MTP remain open. So do causal attribution among footprint, execution, quantization and cache effects, and task quality beyond the recorded evaluations. See [open questions](../open-questions.md); neither graft integrity nor draft acceptance establishes stock-versus-reduced MTP quality.

## Raw evidence and omissions

Raw evidence: data held privately, not released. Prompts, model responses,
token-ID streams, the Tamil evaluation items, model weights and executables are
held privately and are not published. The case study reports aggregate results,
configurations and content hashes only.

1. Quantizer invocation not retained; "no imatrix" rests on metadata absence, not command-line proof.
2. No quantization-matched stock-versus-reduced control for the Q4 deployment.
3. Limited repetitions and evaluation size; see [Results](#results).
4. Renormalize-over-five was never run.
5. Raw prompts, outputs, and Tamil items are withheld.
6. Exact-revision upstream Transformers/vLLM normalization-flag behavior is unverified and omitted. The frozen 420-record evaluation's full content hash was not supplied.
