# Patterns & design decisions

## Capability assessment

Before extending the runtime, inspect the framework API and its behavior in the target SDK version. Classify each requirement as native, adapted or application-owned. Flag overlapping custom implementations for review.

| Requirement | Strategy | Rationale |
| --- | --- | --- |
| Executor scheduling | Native | Avoid maintaining a second execution engine |
| Published graph translation | Adapted | Preserve an engine-independent authoring contract |
| Typed business routing | Adapted | Use native edges with validated application semantics |
| Tenant isolation and authorization | Application-owned | Product security and business policies |
| Checkpointing and human approval | Native where verified | Prefer framework lifecycle primitives |
| Durable external side effects | Application-owned integration policy | Requires idempotency and delivery guarantees |

## Engineering trade-offs

A native-first strategy reduces duplicated mechanics but introduces dependency on framework contracts and version evolution. Keep adapters narrow, version dependencies explicitly and test semantic parity during upgrades.

Avoid moving product configuration into engine-specific structures. Conversely, avoid rebuilding framework scheduling, event models or executor lifecycles merely to preserve an application abstraction.

## Proposed validation scenarios

| Scenario | Expected evidence |
| --- | --- |
| Sequential and conditional execution | Correct typed outputs and selected transitions |
| Concurrent execution | Explicit aggregation and failure behavior |
| Tool invocation | Schema validation and independent authorization |
| Stateful interaction | Correct session correlation and state isolation |
| Checkpoint and recovery | Verified resume behavior and safe side effects |
| Human approval | Authorized response and controlled continuation |
| SDK upgrade | Contract and execution regression checks |

These are proposed engineering checks, not reported test results or deployment certifications.

## References

- [Microsoft Agent Framework documentation](https://learn.microsoft.com/en-us/agent-framework/)
- [Microsoft Agent Framework source](https://github.com/microsoft/agent-framework)
- [Microsoft.Extensions.AI](https://learn.microsoft.com/en-us/dotnet/ai/microsoft-extensions-ai)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [n8n documentation](https://docs.n8n.io/)
