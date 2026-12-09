# Qwen3.6-35B-A3B as an inference artifact

This model became worth documenting through the [expert-pruning investigation](../case-studies/qwen3.6-expert-pruning.md). The useful distinction is between the upstream donor and the physically reduced derivative: they share much of their structure, but not their resident expert counts or primary execution width.

## The donor

The [upstream model card and pinned configuration](../references.md#qwen36-35b-a3b) describe these parts of the language model:

| Property | Donor |
| --- | --- |
| Primary language-model layers | 40 |
| Routed experts per primary layer | 256 |
| Shared experts per primary layer | 1 |
| Selected routed experts per token per layer | 8 |
| Hidden dimension | 2048 |
| Expert intermediate dimension | 512 |
| Attention layout | 30 Gated DeltaNet layers and 10 full-attention layers |
| Auxiliary MTP component | One additional prediction layer |

That is **10,240 routed experts across the primary 40 layers**. This count excludes shared experts and the auxiliary MTP component. The donor revision used in the investigation was `345d467b117d1fd5eda9b879a5988de9ae5f47a7`.

A routed expert is a feed-forward block with its own weights. A router scores the token's hidden representation against the layer's routed experts; top-k selection chooses which experts will supply outputs to combine. In the investigated donor path, eight selected weights are normalized to sum to one.

The shared expert sits alongside that selected routed set and has its own gate. It is not a ninth routed expert. Counting it separately matters when estimating active work or deciding what a pruning operation actually changes.

## Hybrid attention is two kinds of request state

The primary stack repeats three Gated DeltaNet layers followed by one full-attention layer. Full attention occurs at zero-based layers 3, 7, 11, and so on through 39.

A useful working picture of [Gated DeltaNet](../references.md#gated-deltanet) is a recurrent, matrix-valued memory: gates control forgetting, and delta-rule updates modify stored associations. During recurrent decode, that state has a fixed shape rather than retaining a growing list of past keys and values.

Full attention instead attends over retained token keys and values, with the usual context-dependent KV storage. This model combines both mechanisms. Its request-state budget therefore cannot be understood by multiplying one conventional KV-cache formula by all 40 layers. Runtime allocation and batching still determine the physical footprint.

The surgery changed expert structure, not this attention layout.

## The derivative we actually ran

The reduced primary network retained **7,598 routed experts**, with heterogeneous counts of **167-231 per layer**. Surviving expert rows and router rows were kept in corresponding order and renumbered together. Shared experts and the attention structure were retained.

Its principal execution path was:

1. Select eight routed experts from the surviving experts.
2. Normalize the selected weights over eight.
3. Keep the highest-ranked five weights without renormalizing them.
4. Dispatch only those five experts.

Thus resident width varied by layer, selected and normalization widths remained eight, and contribution and execution widths were five. This is not ordinary select-five/normalize-five routing. See [MoE widths](../00-foundations/moe-widths.md) for the distinction.

## MTP is a separate path

Multi-token prediction (MTP) trains an auxiliary component to predict ahead. At inference it can support speculative decoding: propose tokens, then have the primary network verify them. The [runtime documentation](../references.md#multi-token-prediction-and-speculation) explains that execution pattern; the model card establishes this donor's MTP training.

The vLLM measurements in this investigation ran without MTP. The initial reduced GGUF lacked the head; a later adapted llama.cpp artifact grafted back the publisher's original 20 MTP tensors. Recorded hash checks matched those tensors to their source and all 733 reduced-trunk tensors to the pre-graft quantized trunk.

The graft's MTP layer retained **256 resident experts and width-eight routing/execution**, while the primary network retained its heterogeneous residents and five-way execution. Reducing the primary network does not automatically make every auxiliary path structurally identical to it.

MTP-on performance was measured, but a stock-on versus reduced-on quality comparison remains [open](../open-questions.md#why-does-the-width-reduction-gain-appear-larger-with-mtp). Successful loading, matching tensor hashes, and accepted draft tokens answer narrower questions.
