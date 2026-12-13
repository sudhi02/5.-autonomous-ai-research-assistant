# Autonomous AI Research Assistant

**Portfolio project 05/10 — AI with Sudhi**

A bounded research agent that plans tasks, searches approved sources through tools, collects evidence, synthesizes findings, and produces traceable reports with human approval gates.

> This repository is an actively developed portfolio project. The capabilities below describe the target design, not shipped functionality.

## Technology direction
Python, FastAPI, React + TypeScript, typed tool adapters, LLM provider abstraction.

## Planned capabilities
- Explicit agent state machine and bounded execution steps
- Tool registry with typed input/output contracts
- Source collection and evidence provenance
- Human approval before external side effects
- Run history, tracing, retries, and execution budgets
- Evaluation scenarios and deterministic mocked tools

## Planned layout
```text
frontend/ (React + TypeScript)
backend/ (FastAPI)
  app/agents, tools, orchestration, memory, api
  tests/
docs/
```

## Safety principles
Keep the agent's tool permissions narrow, cap steps and costs, require approval for consequential actions, treat retrieved content as untrusted, and log provenance. Never store API keys in source control.

## Status
Initial project definition. Implementation will be added incrementally with tests and setup documentation.
