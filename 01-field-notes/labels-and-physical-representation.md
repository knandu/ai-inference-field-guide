# Compare the representation, not just the label

Artifact labels are useful summaries, not complete physical descriptions.

In the [Qwen deployment investigation](../case-studies/qwen3.6-expert-pruning.md), the stock publisher artifact was labeled `UD-Q4_K_M` and the reduced artifact `Q4_K_M`. Both belonged to a familiar Q4 family, but their recorded per-tensor representations differed.

The stock expert tensors included Q5_K, Q4_K, and Q6_K; the reduced expert tensors included Q4_K and Q6_K in different proportions. Non-expert tensor mixes differed too. The stock file retained importance-matrix metadata keys; the reduced file did not. Missing keys alone do not establish how the reduced quantizer was invoked.

Consequently, these were configuration-level deployment comparisons, not quantization-matched controls. Their speed or quality differences cannot be assigned solely to expert pruning.

## Working principle

**Compare the representation, not merely the label describing it.**

When a comparison depends on precision or storage, inspect tensor types, shapes, calibration metadata, and the runtime's treatment of the artifact. Keep file identity separate from its basename or advertised family.

This is not a claim that Q4_K_M behaves inconsistently. A high-level label can legitimately summarize a mixed representation while omitting details that matter to an experiment. See [measurement provenance](measurement-provenance.md) before treating similarly named artifacts as controlled equivalents.
