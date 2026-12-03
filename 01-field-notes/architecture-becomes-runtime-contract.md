# Architecture Becomes Runtime Contract

Runtimes naturally encode regularities of the models they support. Model surgery can turn those regularities into visible integration requirements.

In the [Qwen expert-pruning investigation](../case-studies/qwen3.6-expert-pruning.md), every donor layer had 256 routed experts. The derivative instead had 167-231 per primary layer. It also separated selecting eight experts from executing five.

Those changes reached beyond tensor arithmetic:

- A global expert count could no longer describe every layer's router and expert shapes.
- Metadata, conversion, and loading had to preserve the same per-layer structure and expert-ID mapping.
- Graph construction had to preserve eight-way normalization while dispatching five.
- Diagnostics could not assume a hard-coded resident count or treat selection width as execution width.
- Cache and resource accounting could continue using a width different from the one doing primary expert work.

## The kernel was not the whole contract

The vLLM 0.32.0 adaptation changed three Python-side files around model construction, routing, and diagnostics. No fused MoE kernel source change was needed for this experiment. The existing execution machinery could consume the changed per-layer shapes and five-wide dispatch lists.

The llama.cpp adaptation reached conversion, hyperparameters, loading, and graph behavior. Its auxiliary MTP path also needed to retain its original execution width rather than inherit the primary network's five. The vLLM result is not evidence that kernel or graph work is unnecessary in other runtimes.

The adapted llama.cpp expert cache supplied a further example: some reserve accounting used selected width eight, not primary execution width five. Its performance or capacity consequence was not measured, and the same mechanism was not established for vLLM.

## Working principle

**Flexible execution machinery does not necessarily imply flexible architectural bookkeeping.**

When changing structure, follow the contract through representation, metadata, conversion, loading, execution, diagnostics, and allocation. A successfully changed tensor shape is only one part of that path.

An architectural assumption is not automatically a runtime bug. One scalar expert count is a reasonable simplification when every supported layer has the same count. Surgery exposes where that simplification lives. Router IDs indexing real expert tensors is a correctness requirement; representing every layer with one global count is a design choice.

These observations describe adapted experimental runtimes, not claims that unmodified upstream releases support this derivative.
