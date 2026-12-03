# Contributing

Add material because it preserves useful knowledge, not because a directory looks sparse. Keep explanations short enough to expose the claim, its support, and its limits.

## Make the claim legible

Distinguish documented facts, direct observations, measured results, interpretations, working principles, hypotheses, limitations, and open questions where the distinction matters. Labels or headings can help, but every document need not use the same template.

For a substantive empirical field note, **Observation -> Interpretation -> Working Principle -> Boundary** is a useful editing check. It is not mandatory boilerplate. Do not invent an observation to fit it.

Link documented facts to primary sources, with a revision or access date where useful. Keep what a source documents separate from what was verified locally. Identify a hypothesis as such and say what evidence could change it.

For empirical claims, retain enough provenance to understand and, where practical, reproduce the result: model and tokenizer revisions, artifact or transformation, runtime revision, hardware and software environment, workload, commands, measurement definitions, repetitions, variability, and failures. Record relevant omissions rather than implying the record is complete. Link raw evidence and implementation instead of copying an entire experiment into the guide.

A controlled negative result is welcome. State the attempted regime, control, failure, and narrow conclusion; do not turn one failure into a claim of general impossibility. Correct earlier interpretations when better evidence appears, preserving the distinction between the original observation and the revised explanation.

## Put it where it helps

Foundations explain only what another entry needs. Field notes distill reusable lessons. Model/runtime notes accumulate knowledge about an engineering object. Case studies preserve a particular investigation. Tools calculate, inspect, reproduce, or validate a claim. Open questions record uncertainty, not delivery commitments.

Articles can tell the story; external experiment repositories can hold the implementation. Link to them when they provide context or evidence. Do not import unrelated projects or duplicate their contents.

## Before committing

- Read as someone who did not conduct the investigation. Remove unsupported claims, unnecessary background, repetition, and empty promises.
- Check repository-relative links and any new external citations. Do not include private data, credentials, or material you cannot share.
- Run `git diff --check` (and `git diff --cached --check` for staged changes). If a tool is changed, use its relevant validation and document any reproduction requirements.

Use commits to explain meaningful additions and corrections. No release numbering, release milestones, or duplicate changelog is needed. Change the taxonomy when the material warrants it, not to anticipate every possible topic.
