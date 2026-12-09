# A Systems Engineer's Field Guide to AI Inference

This is a systems engineer's working notebook on AI inference: a place to turn hands-on investigations into knowledge that remains useful after an experiment ends.

Once a trained model has to do useful work, the model is only one part of the system. Its useful behavior depends on interactions among architecture, representation, quantization, memory, context, KV cache, runtime implementation, hardware, scheduling, serving, concurrency, and measurement. Tools and agents extend those interactions beyond a single inference request. Many useful lessons appear at the boundaries.

I use this progression as a starting mental model:

**Model -> Representation -> Runtime -> Hardware -> Serving -> Measurement -> Agents -> Useful Work**

These are not rigid layers or a complete architecture. Measurement cuts across the system; agents may invoke it repeatedly. The point is to follow a change far enough to understand its consequences, rather than assuming a property of the model determines the behavior of the whole system.

## Why inference

The scope is **AI inference**, interpreted broadly enough to include the systems that make trained models perform useful work. Training, datasets, fine-tuning, and specialization belong here when they explain a property of the resulting inference artifact. They are not independent subjects to cover exhaustively.

Agents belong at this scope's edge as systems that consume, orchestrate, supervise, or extend inference. A request may become a graph of inference, retrieval, deterministic computation, and tool execution. Where to put state, computation, verification, and authority is worth investigating. The [agents area](agents/README.md) establishes vocabulary and questions, not an agent guide.

This is not a general guide to artificial intelligence, a textbook, a product with releases, a model catalog, or a collection of disconnected experiment reports. It concentrates on systems there has been reason to investigate, without treating that selection as representative of every inference system.

## How to read the notes

Some entries explain documented concepts. Others will record observations, measured results, interpretations, reusable working principles, hypotheses, limitations, or open questions. These are different kinds of claims. A reader should be able to tell which is being made and what supports it.

Documentation establishes what a source says; it does not prove that a particular deployment behaves that way. A measurement establishes something about the system and protocol that produced it; it does not automatically generalize. A working principle is a useful guide to investigation, not a universal law.

The [Qwen expert-pruning case study](case-studies/qwen3.6-expert-pruning.md) connects one investigation to the model notes and reusable lessons. Measurements stay attached to their configuration and campaign; interpretations and unresolved mechanisms remain distinguishable from the results.

## Finding material

| Area | Question it serves |
| --- | --- |
| [Foundations](00-foundations/README.md) | What must I understand to read the notes? |
| [Logical and physical savings](01-field-notes/logical-and-physical-savings.md) | Did a logical change survive materialization and execution? |
| [Architecture becomes runtime contract](01-field-notes/architecture-becomes-runtime-contract.md) | Where did model regularities become implementation assumptions? |
| [Measurement provenance](01-field-notes/measurement-provenance.md) | Under what conditions does a comparison mean something? |
| [Speculative-decoding net effect](01-field-notes/speculative-decoding-net-effect.md) | Does the draft save more work than it adds to the system? |
| [Labels and representation](01-field-notes/labels-and-physical-representation.md) | What does an artifact label leave unspecified? |
| [Failure boundaries](01-field-notes/failure-boundaries.md) | What can a controlled negative result establish? |
| [Model and runtime notes](models/README.md) | What has been learned about a particular engineering object? |
| [Agents](agents/README.md) | How might inference interact with tools, state, and supervision? |
| [Case studies](case-studies/README.md) | What happened in a particular investigation? |
| [Tools](tools/README.md) | How can something be calculated, inspected, reproduced, or validated? |
| [Open questions](open-questions.md) | What remains uncertain, and what evidence would help? |
| [References](references.md) | Which external sources support the current material? |

Foundations are intentionally small. Include a concept when a systems engineer needs it to understand something else in the guide, and prefer a strong external explanation to duplicating one.

A frequently investigated model or runtime may earn dedicated notes when accumulated direct investigation adds something beyond its model card or documentation. That does not justify creating a page for every model. The same evidence distinctions apply inside those notes.

Articles, experiment repositories, and this guide have different jobs. Articles supply the narrative of an investigation. Experiment repositories hold implementation and technical evidence. This guide distills reusable knowledge and mental models, linking outward rather than copying the other two.

## A living field guide

The repository has a current state, not a software version or a predefined complete state. Git commits are its historical record. Corrections are expected when evidence changes; useful history includes what was learned, clarified, corrected, or no longer appears supported.

The organization is provisional. Pages can split, merge, move, or disappear when accumulated material suggests a better structure. Sparse areas are intentional, not gaps to fill for appearance.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the lightweight evidence and editing discipline.
