# Measurements have provenance

**Support:** a measurement discipline illustrated by a documented benchmark interface. No benchmark campaign or numerical result is reported here.

The [vLLM serving benchmark documentation](../references.md#serving-benchmarks) exposes workload length, request rate, maximum concurrency, warmups, result capture, and several latency metrics as separate controls or outputs. A benchmark number without those choices is an incomplete account of what was measured.

## Working principle

Keep a result attached to the environment, artifact, workload, protocol, and metric definition that produced it. At minimum, preserve:

- Model and tokenizer revisions; transformations, quantization, and generation settings.
- Runtime revision and configuration; hardware, device count, drivers, and relevant resource limits.
- Input/output length distributions, request count, arrival pattern, concurrency, batching, and cache state.
- Commands and timing boundaries; warmup policy, repetitions, variability, errors, timeouts, and raw results.

Do not silently exclude failed requests from a claim about service performance. Say which requests and tokens count, and distinguish offered load from completed work. Throughput alone does not establish output quality or useful task completion.

Within one campaign, controls can make a particular comparison defensible; shared campaign membership alone does not make it fair. Across campaigns, environments or protocols may differ in ways that explain the result. List those differences and remeasure under aligned conditions when a causal comparison matters.

## Boundary

This is not a universal benchmark protocol. An exploratory probe can be useful with an incomplete record if its limits are explicit. Repeated measurements describe variability under the tested conditions; they do not establish portability to other workloads or implementations.

See the [comparison question](../open-questions.md#when-can-results-from-different-campaigns-be-compared) before treating unrelated numbers as a ranking.
