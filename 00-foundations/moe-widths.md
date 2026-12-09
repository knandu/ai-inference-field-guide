# The widths of an MoE deployment

"How many experts?" proved too imprecise during the [Qwen model-surgery investigation](../case-studies/qwen3.6-expert-pruning.md). Here is a distinction that made the implementation and its measurements easier to reason about.

These are working terms from one investigation, not a universal MoE taxonomy:

| Width | What it describes |
| --- | --- |
| Resident | How many experts physically exist for a layer. Placement may distribute their weights across devices or host memory. |
| Selected | How many experts the router selects for a token. |
| Normalization | How many selected experts participate in the final routing-weight normalization. |
| Contribution | How many selected experts retain nonzero combine weights. |
| Execution | How many experts the runtime physically dispatches for the token. |
| Allocation/accounting | What width a particular buffer, cache reserve, or other bookkeeping path reserves or reasons about. |

Resident width is per layer, not necessarily a model-wide scalar. Allocation width is also subsystem-specific: it need not be one number shared by every allocator.

## A concrete separation

For the primary Qwen network, the recorded configurations were:

| Configuration | Resident per layer | Selected | Normalized | Contributing | Dispatched |
| --- | ---: | ---: | ---: | ---: | ---: |
| Unmodified donor | 256 | 8 | 8 | 8 | 8 |
| Logical five-contribution reference | 256, with excluded experts masked | 8 | 8 | 5 | 8 |
| Physical five-execution derivative | 167-231 | 8 | 8 | 5 | 5 |

**Observed:** all counts here concern routed experts. The shared expert is separate. The physical derivative averaged about 190 residents per layer, versus the donor's 256; selected and normalization widths remained eight while execution width became five. Runtimes can encode these as one number even when the experiment requires them to differ.

**Design rationale - two masking terms:** keep the intervention separate from whether it has been materialized:

- **Pool masking** excludes an expert from the router's candidate pool before selection. The router still selects eight, so another candidate fills the slot. Masking alone leaves its weights resident; physical removal is what reduces resident width.
- **Post-routing masking** zeroes a selected expert's combine weight after selection. No substitute fills the slot. It reduces contribution width; execution width changes only if dispatch actually skips the zero-weight experts.

**Observed:** the logical reference applied both interventions: it masked excluded candidates before selection, then zeroed ranks six through eight while still dispatching eight. The [November and December accounts](../references.md#expert-pruning-investigation) concern these different levers, not two names for the same saving.

The router still scored across each layer's resident width. "Normalize eight" describes the normalization of the selected combination weights, not a claim that only eight router scores were computed.

In the reduced path, the highest-ranked five kept the weights assigned during eight-way normalization. Their sum was therefore below one; they were not scaled back up after truncation. Selecting and normalizing five would define a different model behavior. [Reducing execution width is two decisions](../01-field-notes/execution-width-two-decisions.md) separates this weighting choice from skipped computation.

The logical reference illustrates why contribution and execution need separate names: three zero-weight outputs still occupied dispatch slots. The physical path omitted those slots. Its auxiliary MTP path remained structurally different, with 256 residents and eight selected, contributing, and executed experts.

## Bookkeeping can retain another width

In the adapted llama.cpp expert cache, a reserve used the maximum selected width of eight even though the primary network dispatched five. That is an observed allocation rule, not evidence that reducing the reserve would improve speed or serving capacity. The investigation did not establish the same rule for vLLM.

These distinctions help explain [logical versus physical savings](../01-field-notes/logical-and-physical-savings.md) and [runtime contracts](../01-field-notes/architecture-becomes-runtime-contract.md). Other routing designs, token-dropping policies, shared-expert arrangements, or execution kernels may require different distinctions. Applying this vocabulary to another architecture remains an [open question](../open-questions.md#do-these-width-distinctions-transfer-to-another-moe-design).
