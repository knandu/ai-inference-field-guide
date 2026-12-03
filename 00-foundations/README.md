# Working vocabulary

This is enough background to read the initial notes, not an introduction to AI. The concrete execution model below is an autoregressive transformer language model. Other inference architectures need their own qualifications; the guide's scope is broader than this example.

## Model, tokens, and context

A trained model combines an architecture with learned parameter values. **Weights** are those learned values; a checkpoint stores them alongside, or separately from, configuration needed to reconstruct the model. The executable system also needs compatible preprocessing and runtime support.

For text generation, a **tokenizer** maps text to token IDs and generated IDs back to text. A token is not necessarily a word. Token counts and representations depend on the tokenizer, so equal text does not imply equal token counts across models.

**Context** is the input available to a particular inference step, including applicable instructions, conversation, retrieved material, and prior generated tokens. A supported context length is a capacity limit, not a guarantee of useful behavior at that length. External files and application state are not in context merely because they exist.

An autoregressive language model produces scores for the next token; a decoding policy selects a token, and generation continues until a stopping condition. Tokenizer and generation configuration are part of the behavior being investigated. See [Transformers text generation](../references.md#text-generation).

## Prefill, decode, and memory

**Inference** evaluates a trained model on inputs. In a typical cached autoregressive generation path, **prefill** processes the prompt and produces the state and scores needed to begin generation; **decode** advances generation with subsequent token steps. The first output token can be selected from prefill's scores. These terms describe different work, not necessarily separate server phases: a runtime may chunk or interleave it.

**Activations** are intermediate values computed during execution. They are distinct from the learned weights. The **KV cache** retains attention keys and values from processed tokens so later steps can reuse them rather than recomputing them.

Weights, temporary activations and workspace, and retained request state are different demands on memory. Weight size alone is not a request-capacity estimate. For a conventional full-attention cache, retained KV data grows with sequence length and concurrent sequences; allocation, sharing, cache precision, and sliding-window policies can change the physical footprint. See [how caching works](../references.md#kv-cache).

## Dense, MoE, and representation

In a conventional **dense** transformer, tokens use the same dense blocks. In a **Mixture-of-Experts (MoE)** model, a router selects a subset of expert blocks for a token, alongside shared computation. Total parameters and parameters active for a token are different quantities.

Selection is not eviction: an expert unused for one token need not be absent from memory. Routing, placement, communication, and kernel implementation belong in the execution account. [Switch Transformers](../references.md#mixture-of-experts) is a concrete sparsely activated architecture, not a specification for all MoE models.

The [MoE width distinctions](moe-widths.md) separate resident, selected, normalized, contributing, executed, and allocated experts using the Qwen model-surgery example.

**Representation** includes tensor shapes, data types, packing, and metadata, not just the abstract parameter count. **Quantization** represents values with fewer bits; it can apply to weights, activations, or cache data, depending on the method. A weight format does not by itself specify the arithmetic precision of every operation.

Memory, speed, and output quality must be checked for the chosen method and implementation. Lower nominal bit width is not an end-to-end speed guarantee. See the [quantization overview](../references.md#quantization) and [logical and physical savings](../01-field-notes/logical-and-physical-savings.md).

## Runtime, serving, and useful work

Here, **runtime** means the implementation that loads or materializes an artifact and executes its operations using available kernels and hardware. **Materialization** turns a saved representation into loaded tensors and runtime state. **Serving** adds request handling, queues, scheduling, batching, admission limits, and lifecycle management. One implementation can do both; this distinction assigns responsibilities, not product categories.

**Latency** describes a duration with a specified start and end. **Throughput** describes completed work per unit time. Time to first token, intervals between tokens, and end-to-end request time answer different questions. Queueing and concurrency make the measurement boundary important. See [measurement provenance](../01-field-notes/measurement-provenance.md).

For this guide, **useful work** means an application result with an explicit acceptance criterion, not merely generated tokens. An **agent** is a system that uses inference to select or coordinate actions toward such a result. A **tool** exposes an external capability; **external computation** includes deterministic operations performed outside neural inference. These are working terms, not a claim that there is one settled agent architecture.

The [agents area](../agents/README.md) keeps context, external state, orchestration, and verification distinct without prescribing where each belongs.
