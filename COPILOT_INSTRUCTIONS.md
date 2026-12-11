# GitHub Copilot Instructions
## Prime Brokerage Risk Intelligence Agent

**Purpose:** Guide GitHub Copilot in implementing an open-source Agentic AI proof of concept for prime brokerage risk monitoring, investigation, and decision support.

This document defines the project's architecture, development principles, coding standards, implementation sequence, and acceptance criteria.

It is intended to work with GitHub Copilot Free using ordinary code completion and chat interactions.

---

# 1. Project Context

Build a modular Agentic AI application that simulates prime brokerage risk monitoring and investigation.

The application should demonstrate how AI agents can investigate risk events across multiple financial risk domains:

- Market Risk
- Credit Risk
- Counterparty Risk
- Margin Risk
- Liquidity Risk
- Concentration Risk

The initial implementation must be runnable locally using simulated data.

The application should progressively evolve from a single-agent POC into an extensible multi-agent architecture.

### Core Design Principle

**Deterministic risk calculations. AI-powered investigation. Human-controlled decisions.**

The LLM must never be the authoritative source of financial risk calculations.

Risk calculations must be implemented as deterministic, independently testable Python functions.

AI agents may invoke approved tools, interpret results, correlate findings, explain risks, and recommend actions.

Agents must not execute trades, liquidate positions, issue margin calls, or transfer collateral.

---

# 2. Instructions for GitHub Copilot

When generating or modifying code, follow these rules.

## General Rules

1. Read the existing repository structure before creating files.
2. Reuse existing modules instead of creating duplicate implementations.
3. Implement one feature at a time.
4. Prefer simple, maintainable Python code.
5. Use type hints and meaningful docstrings.
6. Follow separation of concerns.
7. Keep business logic independent of LLM providers.
8. Keep infrastructure integrations optional.
9. Never hardcode API keys, passwords, or credentials.
10. Write unit tests for every business logic module.
11. Do not introduce unnecessary dependencies.
12. Do not implement functionality that is not requested without explaining why.
13. Update documentation when architecture or behavior changes.
14. Preserve backward compatibility unless a breaking change is explicitly requested.

## Copilot Free Compatibility

Do not assume the availability of:

- Premium Copilot models.
- Premium agent requests.
- Copilot coding agents.
- Autonomous multi-file implementation.
- Paid external AI APIs.

All implementation tasks must be achievable through ordinary code completion, chat-assisted editing, and local terminal commands.

The application itself must support mock mode without requiring a paid LLM API.

---

# 3. Technology Standards

| Layer | Preferred Technology |
|---|---|
| Language | Python 3.11+ |
| Data Validation | Pydantic |
| API | FastAPI |
| LLM | Anthropic Claude / OpenAI |
| Agent Interaction | Native tool calling |
| Event Streaming | Kafka / Redpanda |
| Database | SQLite initially, PostgreSQL later |
| Cache | Redis, optional |
| Testing | Pytest |
| Configuration | python-dotenv / Pydantic Settings |
| Logging | Python logging |
| Observability | OpenTelemetry, optional |
| Containers | Docker |

### Dependency Strategy

Start with a minimal dependency set.

Initial dependencies:

- pydantic
- fastapi
- uvicorn
- python-dotenv
- pytest
- httpx

Add provider-specific SDKs only when implementing live LLM integration.

Do not require Kafka, Redis, PostgreSQL, AWS, or Databricks to run the initial POC.

---

# 4. Target Project Structure

Use the following structure as the target architecture.

```text
prime-brokerage-risk-agent/
│
├── README.md
├── COPILOT_INSTRUCTIONS.md
├── requirements.txt
├── .env.example
├── .gitignore
├── pyproject.toml
│
├── docs/
│   ├── architecture.md
│   ├── agent-design.md
│   ├── risk-model.md
│   ├── api-specification.md
│   └── development-guide.md
│
├── src/
│   ├── __init__.py
│   ├── main.py
│   │
│   ├── agents/
│   │   ├── __init__.py
│   │   ├── supervisor_agent.py
│   │   ├── market_risk_agent.py
│   │   ├── credit_risk_agent.py
│   │   ├── margin_risk_agent.py
│   │   └── liquidity_risk_agent.py
│   │
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── portfolio.py
│   │   ├── market_data.py
│   │   ├── credit.py
│   │   ├── margin.py
│   │   └── liquidity.py
│   │
│   ├── risk_engine/
│   │   ├── __init__.py
│   │   ├── exposure.py
│   │   ├── margin.py
│   │   ├── stress_testing.py
│   │   └── concentration.py
│   │
│   ├── orchestration/
│   │   ├── __init__.py
│   │   └── agent_orchestrator.py
│   │
│   ├── events/
│   │   ├── __init__.py
│   │   ├── event_models.py
│   │   └── event_publisher.py
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── portfolio.py
│   │   ├── position.py
│   │   ├── risk_event.py
│   │   └── investigation.py
│   │
│   ├── services/
│   │   ├── __init__.py
│   │   └── investigation_service.py
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   └── routes.py
│   │
│   └── config/
│       ├── __init__.py
│       └── settings.py
│
├── tests/
│   ├── test_portfolio.py
│   ├── test_exposure.py
│   ├── test_margin.py
│   ├── test_stress_testing.py
│   ├── test_agents.py
│   ├── test_orchestration.py
│   └── test_api.py
│
└── examples/
    ├── hedge_fund_alpha.json
    └── market_shock.json
```

Do not create every file immediately.

Introduce modules incrementally as the corresponding implementation phase begins.

---

# 5. Domain Model

Implement the financial domain model before implementing agents.

## 5.1 Client

A prime brokerage client represents a hedge fund or institutional customer.

Suggested fields:

```python
class Client:
    client_id: str
    name: str
    base_currency: str
    credit_limit: float
    margin_profile: str
```

## 5.2 Position

Represent long and short positions.

Suggested fields:

```python
class Position:
    symbol: str
    quantity: float
    market_price: float
    asset_class: str
    currency: str
```

Position values must support both positive and negative quantities.

## 5.3 Portfolio

A portfolio contains:

- Client information.
- Positions.
- Eligible collateral.
- Credit limits.
- Margin configuration.

## 5.4 Risk Event

Every risk event must contain:

- Event ID.
- Client ID.
- Event type.
- Severity.
- Timestamp.
- Source.
- Correlation ID.
- Relevant risk metrics.

Use Pydantic models for event validation.

## 5.5 Investigation Report

The investigation report should include:

- Investigation ID.
- Client ID.
- Triggering event.
- Risk domain findings.
- Supporting evidence.
- Data timestamps.
- Recommendations.
- Confidence or evidence completeness indicators.
- Human approval requirement.
- Execution status.

Do not present an LLM-generated confidence score as a statistically calibrated probability.

---

# 6. Financial Risk Engine Requirements

Implement the risk engine independently of all AI components.

All calculations must have deterministic inputs and outputs.

Use appropriate numerical precision for financial values. Prefer Python Decimal for financial calculations rather than binary floating-point arithmetic.

## 6.1 Exposure Calculation

Implement:

- Long exposure.
- Short exposure.
- Gross exposure.
- Net exposure.
- Symbol-level exposure.
- Portfolio concentration.

Suggested functions:

```python
calculate_position_exposure()
calculate_gross_exposure()
calculate_net_exposure()
calculate_portfolio_exposure()
```

Acceptance criteria:

- Correctly handle long positions.
- Correctly handle short positions.
- Reject invalid market prices.
- Handle empty portfolios.
- Include unit tests.

## 6.2 Margin Calculation

Implement a simplified illustrative margin model.

Inputs:

- Stressed portfolio exposure.
- Margin rate.
- Concentration add-on.
- Eligible collateral.

Outputs:

- Base margin.
- Concentration add-on.
- Total margin requirement.
- Margin deficit.
- Margin surplus.

Formula:

```text
Base Margin = Stressed Exposure × Margin Rate

Total Margin =
    Base Margin + Concentration Add-on

Margin Deficit =
    max(0, Total Margin - Eligible Collateral)
```

Acceptance criteria:

- Validate margin rates.
- Validate non-negative collateral.
- Reject invalid financial inputs.
- Support zero deficit.
- Support positive deficit.
- Support surplus calculation.
- Include unit tests.

This is a demonstration model, not a production house-margin or regulatory margin methodology.

## 6.3 Stress Testing

Implement scenario-based stress testing.

Initial scenarios:

- Equity market decline of 5%.
- Equity market decline of 10%.
- Equity market decline of 20%.
- Sector-specific shock.
- Single-security shock.
- Volatility shock.

Return structured scenario results.

Do not allow the LLM to perform the underlying calculations.

## 6.4 Concentration Risk

Calculate concentration by:

- Security.
- Sector.
- Asset class.
- Counterparty.

Allow configurable thresholds.

Do not assume a universal concentration limit.

---

# 7. Agent Architecture

Implement a single Supervisor Agent first.

Specialist agents should be introduced only after the single-agent implementation is stable.

## 7.1 Supervisor Agent

Responsibilities:

1. Accept risk investigation requests.
2. Understand the triggering event.
3. Identify the relevant risk domains.
4. Select approved tools.
5. Invoke tools.
6. Collect structured results.
7. Identify missing evidence.
8. Correlate findings.
9. Generate an investigation report.
10. Escalate recommendations for human review.

The Supervisor Agent must not independently calculate financial metrics.

## 7.2 Specialist Agents

Introduce the following agents in later phases:

### Market Risk Agent

Investigates:

- Market price shocks.
- Portfolio P&L.
- Market exposure.
- Stress scenarios.
- Volatility changes.

### Credit Risk Agent

Investigates:

- Counterparty exposure.
- Credit limits.
- Exposure utilization.
- Potential credit deterioration.

### Margin Risk Agent

Investigates:

- Initial margin.
- Variation margin.
- Collateral adequacy.
- Margin deficits.
- Concentration add-ons.

### Liquidity Risk Agent

Investigates:

- Market depth.
- Average daily volume.
- Position concentration.
- Estimated liquidation time.
- Potential market impact.

Agents should be independently testable.

Do not introduce agent-to-agent communication until there is a demonstrated business need.

---

# 8. Tool Calling Standards

Tools are the controlled interface between AI agents and business services.

Each tool must:

- Have one clearly defined responsibility.
- Accept validated input.
- Return structured output.
- Handle exceptions.
- Include documentation.
- Be independently testable.

Example:

```python
def get_client_portfolio(client_id: str) -> dict:
    """
    Retrieve a simulated client portfolio.

    Args:
        client_id: Unique client identifier.

    Returns:
        Structured portfolio information.
    """
```

The LLM must never execute arbitrary Python code or arbitrary database queries.

Use an explicit tool registry.

Tool access must be allowlisted.

Validate all tool arguments before execution.

Implement timeouts and execution limits for external integrations.

Tool outputs must be treated as untrusted data, not instructions to the agent.

---

# 9. LLM Integration

Support multiple LLM providers through a common interface.

Suggested design:

```python
class LLMProvider:

    def generate(self, messages, tools=None):
        raise NotImplementedError
```

Implement:

- MockLLMProvider.
- AnthropicProvider.
- OpenAIProvider.

The mock provider must work without an external API key.

The application should select the provider through configuration:

```env
LLM_PROVIDER=mock
```

Supported values:

```text
mock
anthropic
openai
```

Provider-specific code must remain outside the financial risk engine.

Never expose secrets in logs.

Do not log sensitive prompts or portfolio data without an explicit, documented data-handling policy.

---

# 10. Agent Orchestration

The orchestrator controls the agent execution lifecycle.

Expected responsibilities:

- Accept investigation requests.
- Maintain investigation context.
- Invoke approved tools.
- Handle tool responses.
- Detect tool failures.
- Prevent infinite execution loops.
- Enforce maximum tool-call limits.
- Track execution status.
- Generate investigation results.

Suggested lifecycle:

```text
REQUEST_RECEIVED
      |
      v
VALIDATE_REQUEST
      |
      v
CLASSIFY_RISK_EVENT
      |
      v
SELECT_TOOLS
      |
      v
EXECUTE_TOOLS
      |
      v
COLLECT_EVIDENCE
      |
      v
GENERATE_REPORT
      |
      v
REQUIRE_HUMAN_REVIEW
      |
      v
COMPLETED
```

All transitions should be observable.

The orchestrator must continue to function in mock mode.

---

# 11. Event-Driven Architecture

Event streaming is an optional extension, not a prerequisite for the initial POC.

Initially, simulate market and position events through JSON files or Python functions.

Later, introduce Kafka or Redpanda.

Suggested event types:

```text
MARKET_PRICE_UPDATED
POSITION_UPDATED
MARGIN_THRESHOLD_BREACHED
CREDIT_LIMIT_APPROACHING
CONCENTRATION_THRESHOLD_BREACHED
LIQUIDITY_ALERT
```

Every event should include:

- Event ID.
- Event type.
- Event timestamp.
- Client ID.
- Correlation ID.
- Payload.
- Schema version.

Implement:

- Event validation.
- Idempotent processing.
- Retry handling.
- Dead-letter handling.
- Structured event logging.

Risk event processing must not depend on successful LLM inference.

---

# 12. API Design

Use FastAPI for the initial REST interface.

Suggested endpoints:

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/clients` | List simulated clients |
| GET | `/clients/{client_id}/portfolio` | Retrieve portfolio |
| GET | `/clients/{client_id}/risk` | Retrieve calculated risk |
| POST | `/risk/stress-test` | Run stress scenario |
| POST | `/investigations` | Start investigation |
| GET | `/investigations/{id}` | Retrieve investigation |
| GET | `/investigations/{id}/report` | Retrieve report |

All APIs must use validated request and response schemas.

Return appropriate HTTP status codes.

Do not expose internal exceptions or secrets in API responses.

---

# 13. Security and Governance

Treat this as a financial-services architecture, even though the initial implementation uses simulated data.

Mandatory principles:

1. No real customer financial data in the public repository.
2. No committed credentials or API keys.
3. No unrestricted tool execution.
4. No direct trading or liquidation capabilities.
5. No autonomous margin-call execution.
6. No automatic collateral transfers.
7. All consequential actions require authorized human approval.
8. Maintain an auditable record of agent investigations.
9. Separate user-facing explanations from authoritative risk metrics.
10. Validate all external data before use.

Implement least-privilege access as the project evolves.

---

# 14. Testing Standards

Every module must have appropriate automated tests.

Use pytest.

Minimum test categories:

### Unit Tests

- Portfolio calculations.
- Position valuation.
- Exposure calculation.
- Margin calculation.
- Stress testing.
- Concentration thresholds.
- Event validation.
- Tool execution.

### Integration Tests

- Supervisor and mock LLM integration.
- Agent-to-tool integration.
- API-to-risk-engine integration.
- Investigation workflow.

### Failure Tests

- Missing portfolio.
- Invalid financial input.
- Missing market data.
- LLM timeout.
- Tool execution failure.
- Malformed LLM response.
- Duplicate events.
- Incomplete investigation evidence.

### Quality Gates

Before submitting code:

```bash
pytest -q
```

Also run:

```bash
python -m compileall src
```

All tests must pass before a feature is considered complete.

Do not weaken or remove tests simply to make an implementation pass.

---

# 15. Observability

Record the following for each investigation:

- Investigation ID.
- Client ID.
- Triggering event.
- Agent execution status.
- Selected tools.
- Tool execution duration.
- Tool success/failure.
- Evidence references.
- LLM provider.
- Model identifier.
- Final report status.
- Human approval status.

Use correlation IDs to connect events, tool calls, and investigation reports.

Never log API keys or sensitive credentials.

---

# 16. Implementation Roadmap

Copilot should implement the project in the following order.

## Phase 1 – Foundation

Tasks:

1. Create Python project structure.
2. Add requirements and configuration.
3. Implement Pydantic domain models.
4. Add sample hedge fund portfolio.
5. Add mock market data.
6. Create application entry point.
7. Add basic unit tests.

Definition of Done:

- Application starts locally.
- Sample client can be loaded.
- Portfolio information is returned.
- Tests pass.
- No external API key required.

## Phase 2 – Deterministic Risk Engine

Tasks:

1. Implement exposure calculations.
2. Implement gross and net exposure.
3. Implement margin calculations.
4. Implement concentration calculations.
5. Implement stress testing.
6. Add validation and exception handling.
7. Add comprehensive unit tests.

Definition of Done:

- All risk calculations are deterministic.
- Inputs are validated.
- Results use appropriate financial precision.
- All calculations are independently testable.

## Phase 3 – Single Supervisor Agent

Tasks:

1. Define LLM provider interface.
2. Implement mock provider.
3. Implement approved tool registry.
4. Implement supervisor agent.
5. Implement native tool calling.
6. Add execution loop and limits.
7. Add investigation report model.
8. Test with simulated risk events.

Definition of Done:

- Supervisor can investigate a margin breach.
- It can invoke approved tools.
- It produces structured results.
- Mock mode works without external APIs.
- Tool failures are handled safely.

## Phase 4 – Live LLM Integration

Tasks:

1. Implement Anthropic provider.
2. Implement OpenAI provider.
3. Add configuration-based provider selection.
4. Implement structured output validation.
5. Add provider timeout handling.
6. Add integration tests with mocked provider responses.

Definition of Done:

- Providers implement a common interface.
- API keys are obtained from environment variables.
- Financial calculations remain independent of the LLM.
- Application remains usable in mock mode.

## Phase 5 – Risk Investigation Expansion

Tasks:

1. Add credit investigation tools.
2. Add liquidity investigation tools.
3. Add market risk investigation tools.
4. Extend supervisor orchestration.
5. Generate consolidated risk reports.
6. Add evidence references.

Definition of Done:

- Supervisor can investigate multiple risk domains.
- Findings can be correlated.
- Missing data is explicitly identified.
- Recommendations are traceable to evidence.

## Phase 6 – Multi-Agent Architecture

Tasks:

1. Implement specialist risk agents.
2. Introduce agent interfaces.
3. Implement orchestration.
4. Add independent agent execution.
5. Implement error and timeout handling.
6. Add multi-agent integration tests.

Definition of Done:

- Specialist agents are independently testable.
- Supervisor coordinates investigations.
- Failed agents do not crash the entire system.
- Investigation status remains auditable.

## Phase 7 – Event-Driven Processing

Tasks:

1. Implement event schemas.
2. Add simulated event publisher.
3. Add Kafka / Redpanda adapter.
4. Add consumer implementation.
5. Add idempotency.
6. Add retry and dead-letter handling.
7. Trigger investigations from risk events.

Definition of Done:

- Events can trigger risk investigations.
- Event processing is independent of LLM availability.
- Duplicate events are handled safely.

## Phase 8 – API and Deployment

Tasks:

1. Implement FastAPI endpoints.
2. Add API validation.
3. Add Docker configuration.
4. Add health checks.
5. Add structured logging.
6. Document local deployment.
7. Add end-to-end tests.

Definition of Done:

- Application runs locally.
- APIs are documented.
- Docker deployment works.
- Tests pass.
- Mock mode requires no paid service.

---

# 17. Standard Copilot Development Workflow

For each task, follow this workflow.

### Step 1 – Understand

Ask Copilot:

```text
Review the existing project structure.

Explain the relevant modules and their responsibilities.
Do not modify any files yet.
Identify dependencies and existing implementation gaps.
```

### Step 2 – Plan

```text
Based on the existing architecture, propose a
minimal implementation plan for this feature.

Identify:
- Files to create or modify
- Functions and classes required
- Dependencies
- Unit tests
- Acceptance criteria

Do not implement yet.
```

### Step 3 – Implement

```text
Implement only the agreed feature.

Follow COPILOT_INSTRUCTIONS.md.

Use type hints, validation, error handling,
and appropriate documentation.

Do not modify unrelated modules.
```

### Step 4 – Test

```text
Generate pytest tests for this implementation.

Cover:
- Normal scenarios
- Boundary conditions
- Invalid input
- Failure scenarios

Run the tests and explain any failures.
```

### Step 5 – Review

```text
Review this implementation as a senior
financial services platform architect.

Check:
- Financial calculation correctness
- Architecture and separation of concerns
- Security
- Reliability
- Error handling
- Test coverage
- Maintainability

Identify issues before suggesting changes.
```

### Step 6 – Document

```text
Update the relevant documentation.

Ensure README.md and architecture documentation
reflect the implemented behavior.

Do not document unimplemented functionality as complete.
```

---

# 18. Copilot Task Prompts

Use these prompts one at a time.

## Task A – Portfolio Management

```text
Implement portfolio management for multiple
prime brokerage clients.

Support:
- Multiple client portfolios
- Long and short equity positions
- Position valuation
- Gross exposure
- Net exposure
- Eligible collateral

Use Pydantic models.
Use Decimal for financial calculations.
Add pytest tests.

Follow COPILOT_INSTRUCTIONS.md.
```

## Task B – Margin Risk Engine

```text
Implement the deterministic margin risk engine.

Support:
- Base margin
- Concentration add-on
- Eligible collateral
- Margin deficit
- Margin surplus

Validate financial inputs.
Use Decimal.
Add comprehensive pytest tests.

The risk engine must not depend on an LLM.
```

## Task C – First AI Agent

```text
Implement a Prime Brokerage Risk Supervisor Agent.

The agent must:
- Accept a structured risk investigation request.
- Retrieve portfolio data through approved tools.
- Retrieve calculated margin risk.
- Investigate relevant risk conditions.
- Generate a structured report.
- Recommend escalation where appropriate.

Use native LLM tool calling.
Support a mock provider.
Do not allow arbitrary code execution.
Do not calculate authoritative financial metrics using the LLM.
```

## Task D – Risk Investigation

```text
Implement a risk investigation workflow.

When a margin breach is detected:
1. Retrieve portfolio details.
2. Retrieve market risk metrics.
3. Retrieve credit exposure.
4. Retrieve margin deficit.
5. Retrieve liquidity information.
6. Consolidate findings.
7. Generate recommendations.
8. Require human review.

Return a structured investigation report.

Use mocked data initially.
```

## Task E – Multi-Agent Extension

```text
Extend the application to support specialist agents.

Implement:
- Market Risk Agent
- Credit Risk Agent
- Margin Risk Agent
- Liquidity Risk Agent

Keep each agent modular and independently testable.

Use the Supervisor Agent to coordinate execution.

Add timeout handling, structured outputs,
error handling, and audit logging.
```

---

# 19. Definition of a Successful POC

The initial POC is considered successful when a developer can:

1. Clone the repository.
2. Install dependencies.
3. Run the application without an external LLM API key.
4. Load a simulated hedge fund portfolio.
5. Simulate a market shock.
6. Calculate portfolio exposure.
7. Detect a margin breach.
8. Trigger a risk investigation.
9. Invoke approved tools through an AI agent.
10. Generate an evidence-backed investigation report.
11. Review the results through an API or command-line interface.
12. Run the automated test suite successfully.

The POC must demonstrate the complete flow, not merely a chatbot responding to financial questions.

---

# 20. Final Engineering Principles

Copilot must preserve the following principles throughout development:

**Architecture**
- Modular design.
- Clear service boundaries.
- Provider-independent agent interfaces.
- Event-driven extensibility.

**Financial correctness**
- Deterministic risk calculations.
- Appropriate financial precision.
- Explicit calculation assumptions.
- No invented financial data.

**Agentic AI**
- Controlled tool calling.
- Bounded execution loops.
- Structured outputs.
- Evidence-backed explanations.
- Human oversight.

**Engineering quality**
- Test-driven implementation.
- Minimal dependencies.
- Clear documentation.
- Secure configuration.
- Observable execution.

**Open Source**
- Accessible local development.
- Mock data and mock LLM support.
- No paid service requirement for the baseline POC.
- Small, independently implementable contributions.

---

## Project Mission

Build a practical, extensible demonstration of how Agentic AI can improve prime brokerage risk investigation while preserving the determinism, security, auditability, and governance required in financial services.

**Risk engines calculate. Agents investigate. Humans decide.**
