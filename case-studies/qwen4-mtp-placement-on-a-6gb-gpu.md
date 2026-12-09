# Qwen4 MTP placement on a 6 GB GPU

Does the speculative drafter save more target work than it adds when a hybrid CPU/GPU deployment is already short of resources?

**Observed provenance:** this entry uses the supplied personal experiment summary; the full report and raw logs were not available, and the experiments were not rerun. The [model note](../models/qwen4-35b-a3b.md) separates primary-source architecture facts from the reported deployment observations and records the public artifact hashes.

## System and protocol

**Observed configuration:** Ryzen 7 9700X, 8 cores/16 threads, 64 GB RAM; GTX 1660 SUPER 6 GB, compute capability 7.5; Windows 11 Pro; NVIDIA driver 610.88. The CUDA 12.8 build targeted architecture 75; a separate CPU-only build used the same llama.cpp commit, `a274a3948fa5c917d54a3f28fe8af74bca513688`.

**Observed artifacts:** the pinned three-shard Q4_K_M trunk, IQ4_NL PLE table, and Q8_0 MTP sidecar listed in the [artifact inventory](../models/qwen4-35b-a3b.md#artifacts-used).

**Observed protocol:**

| Control | Setting |
| --- | --- |
| Workload | One fixed synthetic prompt, described as public in the supplied record; 388 input tokens, 128 output tokens |
| Generation | Temperature 0; seed 12345; `ignore_eos`; reasoning off |
| Request state | No prompt cache; context 20480; one slot; flash attention; Q8_0 K and V; mmap |
| Hybrid placement | `-ngl 99`; experts on CPU with `--override-tensor exps=CPU`; GPU expert cache with `--moe-cache-mib N` |
| Speculation | `--spec-type draft-mtp`; maximum three draft tokens |
| CPU draft | Whole 1903 MiB sidecar on CPU |
| CUDA-assisted draft | 572 MiB on CUDA; sidecar experts and a 515 MiB embedding on CPU |
| Per arm | One warmup, three native requests, then six AIPerf 0.13.0 requests at concurrency 1 |
| Pairing | MTP off, then on, in a fixed order within one server instance for each pair |

**Observed placement detail:** the hybrid CPU drafter and CPU-resident target experts shared eight threads and the same affinity mask.

## Results

**Measured:** native decode values are medians of three requests. AIPerf measures end-to-end output tok/s; its column reports the supplied percentage change, not the native decode metric. Session B contains both CPU-draft comparisons; C, D, E, and F identify the other captures.

| Setup/session | Draft placement | Native decode off -> on, tok/s | Decode change, derived | AIPerf change, reported | Min free VRAM off -> on, MiB | MTP-on accepted/drafted tokens |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| CPU only (B) | CPU | 14.88 -> 17.85 | +20.0% | +1.4% | 5765 -> 5767 | 48.1% (225/468) |
| Hybrid 2 GiB (B) | CPU | 34.49 -> 24.91 | -27.8% | -21.4% | 548 -> 541 | 40.9% (208/508) |
| Hybrid 1 GiB (C) | CUDA-assisted | 32.41 -> 33.50 | +3.4% | -1.1% | 1577 -> 861 | 43.5% (214/492) |
| Hybrid 1 GiB (F) | CUDA-assisted | 32.84 -> 33.68 | +2.6% | +1.2% | 1493 -> 777 | 43.5% (214/492) |
| Hybrid 2 GiB (D) | CUDA-assisted | 34.65 -> 15.13 | -56.3% | -45.9% | 190 -> 50 | 41.8% (211/505) |
| Hybrid 2 GiB (E) | CUDA-assisted | 31.46 -> 19.45 | -38.2% | -27.1% | 411 -> 35 | 41.8% (211/505) |

**Limits:** concurrency 1; one fixed short prompt; three native requests per arm; fixed off-to-on order; desktop not idle; GPU without tensor cores; sysmem fallback policy, paging, and PCIe traffic not recorded.

**Derived arithmetic:** decode changes use `(on / off - 1) * 100` on the displayed two-decimal medians, not unrounded request timings. Acceptance percentages use `accepted / drafted * 100`: they count draft tokens, not drafting iterations. Absolute AIPerf rates were not supplied, so its deltas could not be independently recomputed.

**Measured, reported:** accepted tokens per drafting iteration were about 1.44 for the CPU-only on-arm (B2) and 1.22-1.30 for the other on-arms. **Observed discrepancy:** the summary also gives an overall 1.24-1.44 range; its lower bound does not match those per-arm values. Iteration counters were not supplied to reconcile it.

**Observed:** D and E were separate sessions. Initial device use was 715 MiB in D, 338 MiB in E, and 279 MiB in F. **Derived:** E's MTP-off median was 9.2% below D's (`31.46 / 34.65 - 1`); the two sessions are not pooled into one result range.

**Measured:** Windows shared GPU memory, sampled between requests outside timing, rose from 100 to 394 MiB in E and from 100 to 138 MiB in F. Spillover was observed in the slow E setup; its time cost was not measured.

**Measured:** the D2/E2 on-arms peaked at 5917/5932 MiB device use, above the pre-set 5800 MiB limit. Requests completed without OOM or a crash.

**Measured:** MTP lowered prompt-processing speed in every on-arm; one example was about 182 -> 167 tok/s. On CPU only, native decode rose about 20%, while AIPerf reported only +1.4% end-to-end.

## Packaging context, not a cross-model speed comparison

**Observed:** the earlier [Qwen3.6 investigation](../models/qwen3.6-35b-a3b.md#mtp-is-a-separate-path) used an MTP head built into the target artifact and shared CPU-placed experts: about 845M parameters and 504 MiB payload, adding about 40 MiB on CUDA. This Qwen4 artifact set used a separate sidecar.

**Observed comparison differences:** build, quantization, prompt length (512 versus 388 tokens), maximum draft length (two versus three), loading mode, and repetitions differed. **Derived:** this context motivates recording packaging and placement; it is not a matched Qwen3.6-versus-Qwen4 throughput comparison.

The [field note](../01-field-notes/speculative-decoding-net-effect.md) separates the observations from the VRAM-oversubscription and CPU-contention hypotheses.

## Raw evidence and omissions

Raw evidence: data held privately, not released. The entry reports aggregate results, configurations and content hashes only.

**Observed omissions:** the literal prompt, its source/hash, unrounded per-request timings, absolute AIPerf rates, and drafting-iteration counters were not supplied. Task quality was not reported. Public LFS metadata checks do not replace hashes of the actual experiment copies.

**Observed abandoned profile:** AIPerf with 16 CPU threads exceeded the 20-minute bound; the cause remains unresolved.
