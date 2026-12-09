# Qwen4-35B-A3B as an inference artifact

**Documented status, as of 2026-12-09:** released 2026-12-04, according to the [Qwen announcement](../references.md#qwen4-35b-a3b-and-mtp-placement). **Observed runtime:** the experiments used llama.cpp commit `a274a3948fa5c917d54a3f28fe8af74bca513688`.

**Derived scope:** llama.cpp support for this release is very new; performance here describes that implementation and deployment, not an architectural speed limit. The [MTP-placement case study](../case-studies/qwen4-mtp-placement-on-a-6gb-gpu.md) records the supplied personal measurements and their provenance.

## Architecture that matters to this investigation

**Documented:** the [official model card and configuration](../references.md#qwen4-35b-a3b-and-mtp-placement), pinned at `c93e56b88723044caa5fb44d752795e41f7a0cc8`, describe:

| Property | Card or configuration |
| --- | --- |
| Parameter breakdown | 35B with 3B activated, plus 20B n-gram embedding and 2B MTP |
| Primary layers | 40; ten repetitions of three Gated DeltaNet layers followed by one Qwen Sparse Attention layer |
| MoE | 256 routed experts; top-eight routed activation plus one shared expert |
| N-gram Embedding | Bigram/trigram lookup; vocabulary base 10,000,000; attached at layer 2 (`ple_layer_ids: [2]`) |
| Residual mechanism | Gated Residual: four residual branches, bottleneck rank 256 |
| MTP | One prediction layer, trained with multiple steps |
| Native context | 1,048,576 tokens |

**Documented terminology:** the card calls the lookup mechanism **N-gram Embedding**, not "Engram." Gated Residual mixes residual streams; it is not expert routing.

**Derived:** the configuration's nominal `10,000,000 * 2048` embedding dimensions correspond to about 20.5B parameters; the card rounds this component to 20B. Its parameter breakdown above is retained rather than inventing an exact combined total from rounded components. "A3B" is part of the model name, not an independent measurement of active work.

## A large table is not the same kind of work as a large matrix

**Documented:** Qwen describes n-gram embeddings as lookup-based capacity that can be offloaded to host memory. **Derived:** active-parameter count alone is therefore a weak guide to this artifact's memory footprint or speed: table access, matrix computation, expert placement, and drafting consume resources differently.

**Observed, supplied record:** the IQ4_NL n-gram table's reported size was about 10,987 MiB; it was mmap'd and read lazily. The reported logs do not show it fully RAM-resident.

**Measured, hybrid placement with MTP off:** the expert-cache comparison recorded:

| GPU expert cache | Median decode tok/s | Change from preceding row, derived |
| --- | ---: | ---: |
| 0 MiB | 29.03 | - |
| 1 GiB | 32.54 | +12.1% |
| 2 GiB | 34.40 | +5.7% |

**Derived arithmetic:** changes use `(current / previous - 1) * 100`; the second gain is relative to 1 GiB, not to zero cache. These are the cache-comparison medians, not the separate MTP-pair medians in the case study.

**Limits:** one artifact set and CPU/6 GB GPU system; short-prompt measurements; PLE and QSA costs were not isolated, so neither is ranked as the dominant cost.

## Artifacts used

**Observed artifact configuration:** `ggml-org/Qwen4-35B-A3B-GGUF` at revision `06c1bf24df22f0045948928730f4ac8169a81f30`; Q4_K_M trunk in three shards, with the PLE table at IQ4_NL. The supplied metadata record has no imatrix keys; that is not proof of how the quantizer was invoked. The MTP drafter in this artifact set was the separate Q8_0 sidecar below.

**Observed identity check:** all four supplied SHA-256 values match the [pinned public LFS metadata](../references.md#qwen4-35b-a3b-and-mtp-placement). This checks published artifact identities, not the bytes of unavailable experiment copies.

| Public artifact | SHA-256 |
| --- | --- |
| `Qwen4-35B-A3B-Q4_K_M-00001-of-00003.gguf` | `3541f3a49fa532033534566924d059f408365636fb0bb7e43743e3a1868e972c` |
| `Qwen4-35B-A3B-Q4_K_M-00002-of-00003.gguf` | `5adee87dac6970b651dae0221d822f8ffbe99f3dbd49b9f654c750ae091a0634` |
| `Qwen4-35B-A3B-Q4_K_M-00003-of-00003.gguf` | `70d8ede707bb6c36bdd91c3d728b76378e61a991177cdcc7b65bee70dde5f5e7` |
| `mtp-Qwen4-35B-A3B-Q8_0.gguf` | `665a2bdff3350c3fece326cb27c93d181ef1a24eeaf7490cc07b9127714ab0e4` |

## Implementation watch list

**Documented, checked 2026-12-09:** these are upstream work and issue reports, not changes claimed to be present in the measured commit:

- [PR #33007](https://github.com/ggml-org/llama.cpp/pull/33007): QSA attention through selected K/V row lists.
- [PR #33976](https://github.com/ggml-org/llama.cpp/pull/33976): caching hot PLE rows in RAM and uploading dequantized embeddings.
- [Issue #33673](https://github.com/ggml-org/llama.cpp/issues/33673): a Qwen4 draft-mtp replay failure report involving mixed builds and multiple slots, not a failure reproduced in this investigation.
- [Issue #34117](https://github.com/ggml-org/llama.cpp/issues/34117): recognition of embedded Qwen4 MTP tensors in other artifacts/builds; the separate sidecar here is not a universal packaging rule.

The [field note](../01-field-notes/speculative-decoding-net-effect.md) distills the placement lesson without treating draft acceptance as the net speedup.
