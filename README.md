# Microsoft Agent Framework Lab

**Framework-native engineering patterns for enterprise agentic systems.**

![Architecture](https://img.shields.io/badge/Architecture-Reference%20Design-334155?style=flat-square)
![Microsoft Agent Framework](https://img.shields.io/badge/Microsoft-Agent%20Framework-2563EB?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![MCP](https://img.shields.io/badge/Integration-MCP-475569?style=flat-square)

## Overview

An engineering knowledge base for evaluating and adopting Microsoft Agent Framework (MAF) as the execution foundation of configurable AI systems.

The focus is not on rebuilding an agent framework. It is on combining native execution primitives with application-owned domain models, governance, provider configuration and business integrations.

> Documentation-only architecture study. Native framework capabilities, application design choices and proposed validation scenarios are distinguished throughout. No executable samples or benchmark claims are included.

## Architecture

```mermaid
flowchart TD
    subgraph Product["Application-owned semantics"]
        A["Agent and workflow definitions"] --> B["Validation and publication"]
        B --> C["Versioned execution artifact"]
        P["Tenant policies and capability catalog"] --> B
    end
    C --> D["Runtime adapter"]
    subgraph Framework["Microsoft Agent Framework"]
        E["Workflow graph and runner"]
        E --> F["Agent and function executors"]
        E --> G["Edges and conditions"]
        E --> H["State and execution events"]
    end
    D --> E
    F --> I["Model clients"]
    F --> J["Authorized tools and MCP"]
    H --> K["Application diagnostics"]
```

## Framework-Native First

| Strategy | When to apply |
| --- | --- |
| Native | The framework already provides the required execution capability. |
| Adapted | Native mechanics are sufficient, but an application contract or policy must be translated at the boundary. |
| Application-owned | The concern is business semantics, product governance or an unsupported requirement. |
| Duplication review | A proposed custom component overlaps a native primitive and requires explicit justification. |

## Engineering focus

- Agent configuration, sessions, tools and model-client abstraction.
- Typed executors, graph composition and conditional routing.
- Sequential, concurrent and handoff orchestration patterns.
- Application-owned publication and business authorization.
- Evaluation of checkpointing, human-in-the-loop and execution telemetry.
- Version-aware adoption, contract testing and runtime integration.

## Technology positioning

| Technology | Role |
| --- | --- |
| Microsoft Agent Framework | Agent abstraction and workflow execution foundation. |
| C# / .NET | Primary integration and domain engineering environment. |
| Microsoft.Extensions.AI | Model-client abstraction for compatible .NET integrations. |
| MCP | External tool integration through authorized boundaries. |
| OpenAI / Anthropic / local inference | Model integration choices, subject to adapter and capability support. |
| n8n | Complementary reference for declarative authoring and automation product patterns, not a required execution dependency. |

## Example use case

A published customer-service workflow invokes an agent to classify a request, routes a validated structured outcome to a business operation, and returns a response. If additional information or approval is needed, the application can adopt supported request-and-response primitives after validating the chosen SDK and persistence configuration.

## Documentation

| Document | Contents |
| --- | --- |
| [Architecture & adoption](docs/architecture.md) | Framework capabilities, integration boundary and workflow lifecycle. |
| [Patterns & design decisions](docs/design-decisions.md) | Adoption matrix, orchestration selection, operational constraints and validation scenarios. |

## References

- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Agent concepts](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/)
- [Workflow concepts](https://learn.microsoft.com/en-us/agent-framework/concepts/workflows/)
- [Workflow capabilities](https://learn.microsoft.com/en-us/agent-framework/workflows/)

## Related portfolio studies

[Browse the engineering knowledge base and related architecture studies](https://github.com/dperezm92/agentic-engineering-knowledge-base).

---

*AI Engineering · Agent Orchestration · Framework Adoption · Software Architecture*
