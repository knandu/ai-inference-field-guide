# Agents, tools, and external computation

This area is a home for future investigations, not an agent guide. The initial [working vocabulary](../00-foundations/README.md) treats an agent as a system that uses inference to select or coordinate actions toward an application result.

For discussing such systems, keep several things distinct. **Context** is what is supplied to inference; **external state** persists outside it. A **tool interface** exposes a capability with inputs, outputs, and an execution contract. **Orchestration** coordinates steps; **verification** checks a result against a criterion; **supervision** governs what may proceed. These terms describe responsibilities without assigning them to a particular component.

Questions worth carrying into an investigation include:

- Which work belongs in neural inference versus retrieval or deterministic calculation? When should a model reason, invoke a tool, or delegate?
- What belongs in context versus external state, and what must be retrieved or reconstructed?
- What is the systems cost of an agentic decision across the resulting graph of inference, computation, retrieval, and tool execution?
- How should capabilities and authority be exposed? What do verification and supervision require of retries, timeouts, idempotence, recovery, and failure domains?

No answers or preferred architecture are implied. The [uncertainty backlog](../open-questions.md#where-should-agent-state-and-computation-live) identifies initial evidence that could make these questions concrete. Add notes when an investigation supplies something to say.
