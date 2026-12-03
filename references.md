# References

Sources used by the current text, not a general AI bibliography. The linked pages were accessed and checked for the cited subject on 2026-12-03. Checking documentation is not reproducing its examples or validating its performance claims. Unversioned documentation can change; empirical entries should also record the versions actually used.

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
