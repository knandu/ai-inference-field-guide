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
