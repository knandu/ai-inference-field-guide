# Draft acceptance is not the net speedup

**Measured:** in the [Qwen4 placement experiment](../case-studies/qwen4-mtp-placement-on-a-6gb-gpu.md), draft-token acceptance stayed around 41-48%, yet MTP's effect on native decode ranged from about +20% to -56%. **Derived:** acceptance alone did not summarize the net result across these placements and cache budgets.

**Limits:** one model, one GPU class, one fixed short prompt, concurrency 1; this is an implementation snapshot, not a claim about MTP in general or Qwen4's MTP design.

## What might explain the different outcomes?

**Derived interpretation, CUDA-assisted draft with 2 GiB expert cache:** the slowdown was consistent with VRAM oversubscription. The on-arms had near-zero free VRAM and exceeded the pre-set device-memory limit; E also had observed shared-memory growth. Paging was not traced, so this is not a measured attribution of the time cost.

**Measured, CPU draft with hybrid placement:** decode fell 27.8% while minimum free VRAM changed only from 548 to 541 MiB. **Hypothesis:** drafting was no longer cheap relative to a target step and competed with CPU-resident experts.

**Measured and derived context:** the CPU-only target decoded at about 15 tok/s; the hybrid target was about 2.3 times faster. **Observed:** the hybrid CPU drafter shared eight threads and the target experts' affinity mask. **Hypothesis:** CPU compute or memory-bandwidth competition could explain the slowdown. Verification of up to four tokens may also touch more experts than the GPU cache holds; expert touches were not measured.

**Measured, CUDA-assisted draft with 1 GiB cache:** native decode improved slightly, while AIPerf changed -1.1% in C and +1.2% in F. **Derived:** the end-to-end result was roughly neutral at this scale, not a demonstrated no-loss result.

## Working principle

**Derived:** before turning on speculation, ask what the draft consumes: CPU threads, memory bandwidth, or the last few hundred MiB of VRAM. Ask whether that resource is already constrained. Measure off/on in the same session, and measure end-to-end output rate as well as native decode.

**Measured reminder:** CPU-only decode improved about 20%, but end-to-end AIPerf improved only 1.4%. **Derived:** decode alone can overstate the short-output serving gain; see [measurement provenance](measurement-provenance.md).

## Discriminating checks, not yet run

- **Hypothesis/check:** record the current NVIDIA "CUDA Sysmem Fallback Policy," then select "Prefer No Sysmem Fallback." If fallback caused the slowdown, allocation failure/OOM rather than that fallback slowdown is the predicted outcome, not an observed result.
- **Hypothesis/check:** give the CPU drafter separate threads/affinity and repeat the paired comparison to test competition with target experts.
- **Hypothesis/check:** sample shared GPU memory continuously during timed requests, rather than only between requests, to test whether its growth coincides with the slow path.

These checks belong to the [open question](../open-questions.md#what-decides-whether-a-speculative-draft-pays-for-itself-on-hybrid-cpugpu-moe-serving), not to the evidence already collected.
