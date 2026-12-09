# References

Sources used by the current text, not a general AI bibliography. Unless another date is given, linked pages were accessed and checked for the cited subject on 2026-12-03. Checking documentation is not reproducing its examples or validating its performance claims. Unversioned documentation can change; empirical entries should also record the versions actually used.

## Text generation

[Hugging Face Transformers: Text generation](https://huggingface.co/docs/transformers/llm_tutorial).

Supports the foundations' tokenizer, autoregressive generation, decoding configuration, and stopping vocabulary. It describes Transformers behavior, not every inference runtime.

## KV cache

[Hugging Face Transformers: How caching works](https://huggingface.co/docs/transformers/cache_explanation).

Explains retained attention keys and values and documents growing, static, and sliding-window cache implementations. Used for the distinction between weights and request state in [foundations](00-foundations/README.md).

## Mixture of Experts

William Fedus, Barret Zoph, and Noam Shazeer, [Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity](https://arxiv.org/abs/2101.03961), arXiv:2101.03961.

The paper's abstract establishes a concrete sparsely activated model and routing distinction used in foundations. Its training performance results are not adopted here as inference measurements or generalized to other MoE architectures.

## Quantization

[Hugging Face Transformers: Quantization overview](https://huggingface.co/docs/transformers/quantization/overview).

Documents lower-bit representations, tradeoffs, and implementation-specific loading behavior. Used for the separation between representation and execution, not for a universal size or speed claim.

## Pruning and materialization

Michela Paganini, [PyTorch: Pruning Tutorial](https://docs.pytorch.org/tutorials/intermediate/pruning_tutorial.html).

The unstructured-pruning example retains `weight_orig` and adds `weight_mask`. This is the documented example behind [logical and physical savings](01-field-notes/logical-and-physical-savings.md), not evidence of a particular MoE deployment's behavior.

## Serving benchmarks

[vLLM: vllm bench serve](https://docs.vllm.ai/en/stable/cli/bench/serve/).

Documents workload, arrival-rate, concurrency, warmup, result-capture, and latency-metric controls used to illustrate [measurement provenance](01-field-notes/measurement-provenance.md). The reference does not endorse a benchmark default or supply results.

## Qwen3.6-35B-A3B

[Qwen: Qwen3.6-35B-A3B model card](https://huggingface.co/Qwen/Qwen3.6-35B-A3B) and [donor configuration at revision 345d467b117d1fd5eda9b879a5988de9ae5f47a7](https://huggingface.co/Qwen/Qwen3.6-35B-A3B/raw/345d467b117d1fd5eda9b879a5988de9ae5f47a7/config.json).

Primary sources for the donor's 40-layer structure, expert counts, dimensions, repeating hybrid-attention layout, and MTP component in the [model note](models/qwen3.6-35b-a3b.md). Properties of the reduced derivative come from the investigation, not the upstream model card.

## Gated DeltaNet

Songlin Yang, Jan Kautz, and Ali Hatamizadeh, [Gated Delta Networks: Improving Mamba2 with Delta Rule](https://arxiv.org/abs/2412.06464), arXiv:2412.06464.

Supports the model note's working picture of recurrent matrix-valued state, gating, and delta-rule updates. The Qwen configuration, not this paper, establishes where Qwen places those layers.

## Multi-token prediction and speculation

[vLLM: Speculative Decoding](https://docs.vllm.ai/en/stable/features/speculative_decoding/).

Background for proposing and verifying tokens, including MTP as a speculation method. This current documentation is not the source of the historical adapted-runtime results or a claim that upstream supports the modified model.

## Expert-pruning investigation

**Observed source scope:** the author's Qwen3.6-35B-A3B expert-pruning/model-surgery investigation, November 2026, with synthesis assembled in December 2026. Retained model-structure, vLLM, llama.cpp deployment, validation, quantization-metadata, and MTP-graft records support the [materialization overview](case-studies/qwen3.6-expert-pruning.md). The author's supplied rank-eight characterization and weighting results also support the [execution-width note](01-field-notes/execution-width-two-decisions.md) and [integrated case study](case-studies/moe-expert-pruning-and-width-reduction.md). These are author-held results, not a public reproduction package or experiments rerun for this update.

**Documented public narratives, accessed 2026-12-09:**

- [Your Model Weights Are Competing With Your KV Cache](https://www.linkedin.com/pulse/your-model-weights-competing-kv-cache-nandagopal-kirubanandan-faowe/), published November 24, 2026: candidate-pool removal, the failed unconstrained cut, public guardrails, and the original capacity question.
- [Can Expert Pruning Buy Back Serving Capacity and Decode Speed?](https://www.linkedin.com/pulse/can-expert-pruning-buy-back-serving-capacity-decode-kirubanandan-6wtte/), published December 3, 2026: materialization, weighting contract, execution savings, deployment, and MTP.

The articles provide context rather than replacing artifact- and campaign-specific evidence. Private source locations, raw evaluation content, selection details, and runtime patches are not reproduced. The exact-revision Transformers/vLLM normalization-flag claim is omitted: the evidence available for this update does not establish both upstream implementations at the revisions used.

## Qwen4-35B-A3B and MTP placement

**Documented primary sources, accessed 2026-12-09:**

- [Qwen's release announcement](https://github.com/QwenLM/Qwen4/blob/a2d8b7b6ebc9500b13725877f2cefacae5e72e25/README.md#news), revision `a2d8b7b6ebc9500b13725877f2cefacae5e72e25`: records the 2026-12-04 release. Its architecture introduction describes the family lineage; model-specific figures below come from the card.
- [Official model card](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/c93e56b88723044caa5fb44d752795e41f7a0cc8/README.md) and [configuration](https://huggingface.co/Qwen/Qwen4-35B-A3B/raw/c93e56b88723044caa5fb44d752795e41f7a0cc8/config.json), revision `c93e56b88723044caa5fb44d752795e41f7a0cc8`: parameter breakdown, GDN/QSA layout, expert counts, N-gram Embedding placement, Gated Residual, MTP, and native context.
- [GGUF artifact snapshot](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF/tree/06c1bf24df22f0045948928730f4ac8169a81f30) and [LFS metadata](https://huggingface.co/api/models/ggml-org/Qwen4-35B-A3B-GGUF/revision/06c1bf24df22f0045948928730f4ac8169a81f30?blobs=true), revision `06c1bf24df22f0045948928730f4ac8169a81f30`: public identities for the three Q4_K_M shards and Q8_0 MTP sidecar.
- [llama.cpp runtime commit](https://github.com/ggml-org/llama.cpp/commit/a274a3948fa5c917d54a3f28fe8af74bca513688), `a274a3948fa5c917d54a3f28fe8af74bca513688`: identifies the supplied CPU/CUDA builds, not a Qwen support PR or a reproduced build.
- [PR #33007](https://github.com/ggml-org/llama.cpp/pull/33007), [PR #33976](https://github.com/ggml-org/llama.cpp/pull/33976), [issue #33673](https://github.com/ggml-org/llama.cpp/issues/33673), and [issue #34117](https://github.com/ggml-org/llama.cpp/issues/34117): QSA row-list execution, PLE caching, draft-mtp replay, and embedded-MTP recognition respectively. Used only for the implementation watch list, not as evidence of this experiment's performance.

**Observed experiment source:** the supplied personal Qwen4 MTP-placement summary supports the [case study](case-studies/qwen4-mtp-placement-on-a-6gb-gpu.md), [model observations](models/qwen4-35b-a3b.md), and [net-effect field note](01-field-notes/speculative-decoding-net-effect.md). The full report was unavailable; measurements were not rerun. Derived percentages use the displayed medians and supplied token counts; AIPerf changes and drafting-iteration ratios remain reported values.
