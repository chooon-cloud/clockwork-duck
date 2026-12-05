<img src="logo.png" alt="Clockwork Duck logo" width="160">

# Clockwork Duck

*Business rules in motion.*

Clockwork Duck is an AI-native framework in design for translating business policies into structured, maintainable Salesforce implementations. Human-readable policies are the source of truth for how the system should behave.

## Problem

Salesforce developers often translate business requirements into Apex and configuration by hand. As policies and code evolve, it can become difficult to tell which rule an implementation enforces or which code and tests need to change when a policy changes.

## Proposed solution

Clockwork Duck will provide a structured way to document business rules, along with Salesforce architectural conventions and instructions for AI coding agents. Agents will use those inputs and relevant Salesforce metadata to generate, update, and validate proposed changes. Developers and administrators will review the implementation against the policies and test it before deployment.

```mermaid
flowchart LR
    Policies["Business policies"] --> Agent["AI coding agent"]
    Architecture["Salesforce architecture conventions"] --> Agent
    Agent --> Changes["Proposed Salesforce changes"]
    Changes --> Review["Human review and testing"]
    Review -->|Approved| Deploy["Salesforce deployment"]
```

## Intended workflow

1. Business users and management define or update business rules and policies.
2. A Salesforce developer or administrator retrieves the relevant Salesforce metadata.
3. The developer or administrator invokes an AI coding agent using Clockwork Duck's instructions and skills.
4. The agent translates the policies into implementation changes using the framework's architectural standards.
5. The team reviews, tests, and deploys approved changes through its standard Salesforce development process.

## Core design principles

- **Business rules as the source of truth.** Implement explicitly documented policies.
- **AI-native by design.** Treat AI coding agents as first-class development tools.
- **Convention over configuration.** Establish consistent naming, class responsibilities, and implementation patterns.
- **Deterministic architecture.** Give agents prescribed patterns for each type of Salesforce work.
- **Traceability.** Link implementations and tests to the business rules they support.
- **Human oversight.** Keep AI-generated changes reviewable, testable, and subject to human approval.
- **Portability.** Avoid unnecessary dependencies on specific AI providers or coding agents.
- **Maintainability.** Favor readable, modular, bulk-safe, secure, and testable Salesforce code.

## Anticipated framework components

- Apex conventions for triggers, trigger handlers, business logic and service classes, and test classes.
- Patterns for scheduled jobs, Batch Apex, and Queueable Apex.
- Business policy documentation and rule traceability.
- Salesforce metadata management.
- AI agent skills and development instructions.
- Validation and deployment workflows.

## Project status

Clockwork Duck is in the early conceptual and design phase. The components above describe planned capabilities. This repository currently documents the project vision.
