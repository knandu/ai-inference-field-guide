# Case studies

A case study records what happened in a particular investigation: the question, system and protocol, observations, evidence, failed attempts, and unresolved explanations.

Keep the account specific enough that another engineer can understand what the evidence does and does not establish. Link implementation, raw measurements, and relevant revisions in experiment repositories. Link an external article for the narrative rather than reproducing it here.

A case study can support a reusable [field note](../README.md#finding-material), but it is not itself a general rule. Preserve important negative results as carefully as positive ones.

- [Qwen3.6 expert pruning](qwen3.6-expert-pruning.md): turning logical masking into a physically smaller artifact and five-way expert execution across two adapted runtimes.
- [MoE expert pruning and execution-width reduction](moe-expert-pruning-and-width-reduction.md): weighting versus dispatch, the failed unconstrained cut, and evidence boundaries across BF16 and quantized deployments.
- [Qwen4 MTP placement on a 6 GB GPU](qwen4-mtp-placement-on-a-6gb-gpu.md): paired CPU/hybrid measurements, draft placement, memory headroom, and decode versus end-to-end results.
