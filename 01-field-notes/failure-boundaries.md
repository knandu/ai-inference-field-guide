# Failure boundaries are engineering results

**Status:** a methodological working principle. This entry does not claim that a particular failure has been reproduced or its cause established.

A controlled negative result can locate a useful boundary: an unsupported representation, a runtime contract, an exhausted resource, or an assumption that did not hold. A crash or bad output alone does not identify which boundary was crossed.

## Working principle

Preserve the exact attempted configuration, expected behavior, observed symptom, and available logs. Find a nearby working control and narrow the change where practical. Separate the observation ("this configuration failed here") from the interpretation ("this may depend on this runtime assumption").

To support the interpretation, look for a discriminating check: one that would behave differently if a competing explanation were true. Keep alternative explanations and missing evidence visible. Link a minimal reproducer or a case study when there is one.

The result can be useful even when the intended optimization fails. Knowing a supported regime or an integration requirement can constrain the next design.

## Boundary

A failure in one artifact, runtime revision, or environment does not establish architectural impossibility. Conversely, a successful control does not validate every adjacent regime. An uncontrolled failure may remain only a symptom worth recording, not an explained boundary.

Case-specific evidence belongs in [case studies](../case-studies/README.md); unresolved explanations belong in [open questions](../open-questions.md).
