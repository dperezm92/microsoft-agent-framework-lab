# Architecture & adoption

## Responsibility boundaries

Microsoft Agent Framework (MAF) is the preferred execution foundation. The application retains authority over business semantics and configuration.

| Concern | Preferred owner |
| --- | --- |
| Agent roles, instructions and capability access | Application configuration |
| Canonical workflow model and publication | Application domain |
| Agent invocation and executor lifecycle | MAF |
| Workflow composition, scheduling and transitions | MAF, using application-defined rules |
| Model selection and credential policy | Application integration boundary |
| Execution state and checkpoints | Native framework primitives where supported |
| Session identity, audit and business outcomes | Application |

## From definition to execution

```mermaid
sequenceDiagram
    participant P as Publisher
    participant A as Runtime adapter
    participant F as MAF runner
    participant E as Executor
    participant T as Authorized tool
    P->>A: Validated versioned definition
    A->>F: Build native workflow
    F->>E: Invoke executor
    opt Tool required
        E->>T: Authorized operation
        T-->>E: Structured result
    end
    E-->>F: Typed output
    F->>F: Evaluate configured transition
    F-->>A: Outcome and execution events
```

The adapter resolves published node and edge definitions into supported native constructs. Unsupported definitions fail explicitly rather than silently changing behavior.

## Orchestration patterns

| Pattern | Appropriate use |
| --- | --- |
| Sequential | Ordered processing with explicit dependencies |
| Conditional | Business routing based on validated outputs |
| Concurrent | Independent tasks with defined aggregation |
| Handoff | Transfer responsibility between specialized agents |
| Human approval | Suspend an eligible operation until an authorized response arrives |

Select the simplest pattern that meets the requirement. Verify support and behavior against the selected SDK version before adopting a pattern.

## State and integration

Separate conversation context, workflow execution state and durable business records. Evaluate native checkpointing and request-response mechanisms before introducing custom persistence or approval orchestration. A checkpoint is not a substitute for idempotent external operations.

Use model-client abstractions and registered tools where supported. Resolve permissions and credentials outside model instructions. Project native execution events into application diagnostics without redefining the runner lifecycle.
