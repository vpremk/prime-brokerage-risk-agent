# Prime Brokerage Risk Intelligence Agent

**An Open-Source Agentic AI Proof of Concept for Real-Time Prime Brokerage Risk Monitoring, Investigation, and Decision Support.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue)](https://www.python.org/)
[![Architecture](https://img.shields.io/badge/Architecture-Event--Driven-orange)]()
[![AI](https://img.shields.io/badge/AI-Agentic%20AI-purple)]()
[![License](https://img.shields.io/badge/License-MIT-green)]()

## 1. Overview

The **Prime Brokerage Risk Intelligence Agent** is an independent, open-source proof of concept demonstrating how Agentic AI can support risk monitoring, investigation, and decision support in institutional prime brokerage environments.

Prime brokerage platforms support hedge funds and institutional clients through financing, securities lending, custody, clearing, and risk management services.

Managing risk across these activities requires continuous monitoring of multiple risk dimensions:

- Market Risk
- Credit Risk
- Counterparty Risk
- Liquidity Risk
- Margin Risk
- Concentration Risk

Traditional risk platforms calculate exposures and generate alerts when predefined thresholds are breached. However, investigating these alerts often requires risk managers to manually correlate information across multiple systems.

This project explores how AI agents can automate parts of the investigation process.

The system combines deterministic risk calculation services, event-driven processing, LLM-powered agents, and tool orchestration to investigate risk events and generate evidence-based recommendations.

**Core principle: Risk engines calculate. AI agents investigate. Humans authorize decisions.**

> This project is an educational and experimental POC. It does not represent the internal architecture, risk methodology, or production systems of any financial institution.

---

## 2. Project Objectives

Build a modular, extensible agentic AI platform capable of:

1. Monitoring simulated client portfolios and market events.
2. Detecting risk threshold breaches.
3. Invoking specialized risk investigation tools.
4. Correlating findings across multiple risk domains.
5. Explaining the underlying causes of risk events.
6. Generating evidence-backed recommendations.
7. Supporting human-in-the-loop review and approval.
8. Maintaining an auditable record of agent decisions and tool invocations.

The initial implementation focuses on a single-agent architecture, with a roadmap toward multi-agent orchestration.

---

## 3. Architecture

### High-Level Architecture

```mermaid
flowchart TB
    A[Market Data Events] --> B[Kafka / Redpanda]
    C[Trade and Position Events] --> B
    B --> D[Stream Processing]
    D --> E[Deterministic Risk Engine]

    E --> F{Risk Threshold Breach}

    F -->|Yes| G[Risk Event]
    G --> H[Agent Orchestrator]

    H --> I[LLM Supervisor Agent]

    I --> J[Market Risk Tools]
    I --> K[Credit Risk Tools]
    I --> L[Margin Risk Tools]
    I --> M[Liquidity Risk Tools]

    J --> N[Risk Investigation]
    K --> N
    L --> N
    M --> N

    N --> O[Evidence and Recommendations]
    O --> P[Human Approval]
    P --> Q[Audit Trail]
```

### Architectural Components

| Component | Responsibility |
|---|---|
| Market Data Ingestion | Ingest simulated market prices and events |
| Position Management | Maintain client portfolio positions |
| Stream Processing | Process events and identify changes |
| Risk Engine | Calculate exposure, margin, and risk metrics |
| Risk Event Publisher | Publish risk alerts |
| Agent Orchestrator | Coordinate agent execution and tools |
| LLM Supervisor | Interpret requests and coordinate investigations |
| Risk Tools | Execute deterministic risk calculations |
| Investigation Engine | Correlate risk findings |
| Human Approval | Support controlled decision-making |
| Audit Service | Record investigations and outcomes |

---

## 4. Risk Investigation Scenario

### Scenario: Hedge Fund Concentration and Margin Risk

Consider a hypothetical prime brokerage client with the following portfolio:

| Metric | Value |
|---|---:|
| Client | Hedge Fund Alpha |
| Gross Exposure | $20,000,000 |
| NVDA Exposure | $15,000,000 |
| Other Equity Exposure | $5,000,000 |
| Eligible Collateral | $5,500,000 |
| Simulated NVDA Price Shock | -20% |

The risk engine evaluates the impact of the market event.

Illustrative calculation:

- NVDA exposure reduction: $3,000,000
- Stressed gross exposure: $17,000,000
- Base margin requirement (30%): $5,100,000
- Concentration add-on: $1,000,000
- Total margin requirement: $6,100,000
- Available collateral: $5,500,000
- Margin deficit: $600,000

The system generates a margin breach event.

### Expected Agent Investigation

The Supervisor Agent coordinates the following investigations:

| Agent / Tool Domain | Investigation |
|---|---|
| Market Risk | Assess portfolio impact and market shock |
| Credit Risk | Evaluate counterparty exposure and credit limits |
| Margin Risk | Determine margin requirements and deficits |
| Liquidity Risk | Assess concentration and liquidation constraints |

The Supervisor Agent consolidates the findings and generates a risk investigation report.

### Example Output

```json
{
  "client_id": "HF_ALPHA",
  "incident_type": "MARGIN_BREACH",
  "severity": "HIGH",
  "market_risk": {
    "portfolio_loss": 3000000,
    "status": "HIGH"
  },
  "credit_risk": {
    "limit_utilization": 85,
    "status": "WARNING"
  },
  "margin_risk": {
    "margin_deficit": 600000,
    "status": "BREACH"
  },
  "liquidity_risk": {
    "concentration": "HIGH",
    "status": "REQUIRES_REVIEW"
  },
  "recommended_actions": [
    "Escalate to prime brokerage risk desk",
    "Request additional eligible collateral",
    "Run additional downside stress scenarios",
    "Review concentration limits"
  ],
  "human_approval_required": true
}
```

All portfolio values and calculations are simulated for demonstration. They do not implement an actual prime brokerage margin methodology.

---

## 5. Technology Stack

The project is designed around open-source technologies and modular integrations.

| Layer | Technology | Purpose |
|---|---|---|
| Programming | Python 3.11+ | Application development |
| LLM | Anthropic Claude / OpenAI | Agent reasoning |
| Agent Framework | Native LLM tool calling | Initial orchestration |
| API | FastAPI | REST interfaces |
| Streaming | Kafka / Redpanda | Event ingestion |
| Stream Processing | Apache Flink | Real-time event processing |
| Database | PostgreSQL | Portfolio and risk state |
| Cache | Redis | Low-latency state access |
| Storage | S3 / MinIO | Historical data |
| Analytics | DuckDB / Athena | Historical analysis |
| Testing | Pytest | Unit and integration testing |
| Observability | Python logging / OpenTelemetry | Execution monitoring |
| Containers | Docker | Local deployment |

### Design Philosophy

- Start with a lightweight Python implementation.
- Avoid unnecessary framework dependencies.
- Use native LLM tool calling to understand agent fundamentals.
- Keep risk calculations independent of the LLM.
- Make infrastructure integrations optional.
- Support local development without requiring paid cloud services.

---

## 6. Getting Started

### Prerequisites

- Python 3.11 or later
- Git
- GitHub account
- GitHub Copilot Free (optional)
- Anthropic API key or OpenAI API key for live LLM integration

An LLM API key may incur separate usage charges. GitHub Copilot Free does not provide free access to external LLM APIs.

### Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>

cd prime-brokerage-risk-agent
```

### Create a Virtual Environment

```bash
python3 -m venv .venv

source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure Environment Variables

Create a `.env` file:

```env
LLM_PROVIDER=mock
ANTHROPIC_API_KEY=
OPENAI_API_KEY=

DATABASE_URL=sqlite:///./risk_agent.db

LOG_LEVEL=INFO
```

Use mock mode for the initial implementation. This allows developers to run the POC without an external LLM API key.

Never commit API keys, credentials, or production data.

### Run the Application

```bash
python -m src.main
```

The exact entry point will be updated as the implementation evolves.

---

## 7. Proposed Project Structure

```text
prime-brokerage-risk-agent/
│
├── README.md
├── requirements.txt
├── .env.example
├── .gitignore
│
├── docs/
│   ├── architecture.md
│   ├── risk-model.md
│   ├── agent-design.md
│   └── api-specification.md
│
├── src/
│   ├── main.py
│   │
│   ├── agents/
│   │   ├── supervisor_agent.py
│   │   ├── market_risk_agent.py
│   │   ├── credit_risk_agent.py
│   │   ├── margin_risk_agent.py
│   │   └── liquidity_risk_agent.py
│   │
│   ├── tools/
│   │   ├── market_data.py
│   │   ├── portfolio.py
│   │   ├── credit.py
│   │   ├── margin.py
│   │   └── liquidity.py
│   │
│   ├── risk_engine/
│   │   ├── exposure.py
│   │   ├── margin.py
│   │   ├── stress_testing.py
│   │   └── concentration.py
│   │
│   ├── orchestration/
│   │   └── agent_orchestrator.py
│   │
│   ├── events/
│   │   ├── event_models.py
│   │   └── event_publisher.py
│   │
│   ├── api/
│   │   └── routes.py
│   │
│   ├── models/
│   │   ├── portfolio.py
│   │   └── risk_event.py
│   │
│   └── services/
│       └── investigation_service.py
│
├── tests/
│   ├── test_exposure.py
│   ├── test_margin.py
│   ├── test_agents.py
│   └── test_orchestration.py
│
└── examples/
    └── hedge_fund_alpha.json
```

This is the proposed target structure. Modules should be introduced incrementally as the POC evolves.

---

## 8. Agent Design

### Supervisor Agent

The Supervisor Agent is responsible for coordinating risk investigations.

Responsibilities:

- Receive risk events.
- Interpret investigation requests.
- Select relevant risk tools.
- Invoke approved tools.
- Collect structured results.
- Identify missing information.
- Generate investigation summaries.
- Recommend escalation.
- Require human approval for consequential actions.

### Specialist Risk Tools

The first version implements risk calculations as deterministic Python functions.

Example:

```python
def calculate_margin_requirement(
    stressed_exposure: float,
    margin_rate: float,
    concentration_addon: float
):
    base_margin = stressed_exposure * margin_rate

    return {
        "base_margin": base_margin,
        "concentration_addon": concentration_addon,
        "total_margin": (
            base_margin + concentration_addon
        )
    }
```

### Agent Execution Flow

```mermaid
sequenceDiagram
    participant M as Market Event
    participant R as Risk Engine
    participant S as Supervisor Agent
    participant T as Risk Tools
    participant H as Human Risk Manager

    M->>R: Market price shock
    R->>R: Recalculate portfolio risk
    R->>S: Publish margin breach event
    S->>T: Investigate market exposure
    T-->>S: Market risk findings
    S->>T: Investigate credit exposure
    T-->>S: Credit findings
    S->>T: Investigate margin and liquidity
    T-->>S: Risk findings
    S->>S: Correlate findings
    S->>H: Submit investigation report
    H->>H: Review and approve / reject
```

---

## 9. GitHub Copilot Free – Development Guide

This project should be approachable for developers using the free GitHub Copilot experience.

Copilot Free can assist with:

- Understanding existing code.
- Generating Python functions.
- Creating unit tests.
- Explaining architecture.
- Suggesting refactoring.
- Implementing API endpoints.
- Generating documentation.
- Debugging application errors.

The development workflow must not depend on Copilot Premium models, premium request allowances, or paid agent-mode capabilities.

### Recommended Workflow

1. Clone the repository.
2. Open it in VS Code.
3. Install the GitHub Copilot and Copilot Chat extensions.
4. Sign in using a GitHub account with Copilot Free access.
5. Open the relevant Python file.
6. Ask Copilot to implement one small feature at a time.
7. Review generated code.
8. Run tests locally.
9. Commit changes through Git.

Copilot availability and usage limits are subject to GitHub's current Free plan.

### Example Copilot Prompts

**Prompt 1 – Implement Portfolio Management**

```text
Implement a portfolio management module in Python.

Requirements:
- Support multiple hedge fund clients.
- Store equity positions and quantities.
- Calculate gross exposure.
- Calculate net exposure.
- Support long and short positions.
- Include type hints and docstrings.
- Add pytest unit tests.
- Do not introduce unnecessary dependencies.
```

**Prompt 2 – Implement Margin Risk**

```text
Implement a deterministic margin calculation module.

Requirements:
- Accept stressed portfolio exposure.
- Accept margin rates.
- Support concentration add-ons.
- Calculate total margin requirement.
- Compare against eligible collateral.
- Calculate margin deficit.
- Return structured results.
- Add boundary and negative-value validation.
- Include pytest tests.
```

**Prompt 3 – Build Supervisor Agent**

```text
Implement a Supervisor Agent using Python and
native LLM tool calling.

Requirements:
- Accept a structured risk event.
- Determine which investigation tools are required.
- Invoke approved risk tools.
- Collect tool responses.
- Handle tool errors and timeouts.
- Generate a structured investigation report.
- Never independently calculate authoritative risk metrics.
- Require human approval for consequential actions.

Keep LLM integration separate from business logic.
Support mock mode without an API key.
```

**Prompt 4 – Add Event-Driven Processing**

```text
Design an event-driven risk monitoring component.

Requirements:
- Accept market and position events.
- Validate event schemas.
- Detect configured risk threshold breaches.
- Publish structured risk events.
- Support duplicate event handling.
- Include event timestamps and correlation IDs.
- Write unit tests using mocked event producers.
```

**Prompt 5 – Add Multi-Agent Orchestration**

```text
Extend the existing Supervisor Agent architecture
to support specialist risk agents.

Create:
- Market Risk Agent
- Credit Risk Agent
- Margin Risk Agent
- Liquidity Risk Agent

Requirements:
- Use structured input and output schemas.
- Keep agents independently testable.
- Implement timeout and failure handling.
- Preserve investigation context.
- Consolidate results in the supervisor.
- Maintain a complete audit trail.
- Do not allow agents to execute financial transactions.
```

---

## 10. Development Roadmap

### Phase 1 – Single Agent POC

- [ ] Simulated hedge fund portfolio.
- [ ] Market data simulation.
- [ ] Deterministic exposure calculation.
- [ ] Margin calculation.
- [ ] Margin breach detection.
- [ ] Claude / OpenAI tool integration.
- [ ] Supervisor Agent.
- [ ] Structured investigation report.
- [ ] Unit tests.

### Phase 2 – Multi-Agent Architecture

- [ ] Market Risk Agent.
- [ ] Credit Risk Agent.
- [ ] Margin Risk Agent.
- [ ] Liquidity Risk Agent.
- [ ] Supervisor orchestration.
- [ ] Shared investigation context.
- [ ] Agent evaluation framework.

### Phase 3 – Event-Driven Architecture

- [ ] Kafka / Redpanda integration.
- [ ] Market event ingestion.
- [ ] Position event ingestion.
- [ ] Event-driven risk recalculation.
- [ ] Asynchronous agent investigation.
- [ ] Idempotency and retry mechanisms.

### Phase 4 – Enterprise Readiness

- [ ] FastAPI services.
- [ ] Authentication and authorization.
- [ ] Secrets management.
- [ ] Audit and traceability.
- [ ] Agent observability.
- [ ] Model evaluation.
- [ ] Human-in-the-loop approval.
- [ ] Containerized deployment.
- [ ] Resilience and fault-tolerance testing.

---

## 11. Non-Functional Requirements

| Area | Design Consideration |
|---|---|
| Availability | Risk engine remains operational independently of agents |
| Scalability | Horizontal scaling of event consumers and investigation workers |
| Latency | Keep LLM calls outside critical risk calculation paths |
| Reliability | Retry, timeout, idempotency, and dead-letter handling |
| Security | Least-privilege tool access |
| Auditability | Record prompts, tool calls, outputs, and approvals with appropriate controls |
| Explainability | Link recommendations to source evidence |
| Resilience | Graceful degradation when LLM providers are unavailable |
| Data Protection | Mask sensitive client information |
| Governance | Human authorization for consequential decisions |

These are architectural goals, not claims of production certification.

---

## 12. Risk, Security and Responsible AI

This project must maintain a strict separation between AI reasoning and authoritative risk computation.

Key principles:

1. LLMs must not independently calculate authoritative financial exposure.
2. Risk calculations must be deterministic, validated, and independently tested.
3. Agents must only access explicitly authorized tools.
4. Agents must not execute trades, liquidate positions, issue margin calls, or transfer collateral.
5. All recommendations must be traceable to supporting evidence.
6. Human approval is required for consequential decisions.
7. Simulated data must be clearly identified.
8. Sensitive financial and client information must not be sent to external models without appropriate authorization and controls.

---

## 13. Contribution Guidelines

Contributions are welcome.

Potential contribution areas:

- Agent orchestration.
- Financial risk models.
- Market data integrations.
- Event-driven architecture.
- LLM tool calling.
- RAG and financial document intelligence.
- Risk investigation workflows.
- Observability and evaluation.
- AWS infrastructure.
- Documentation and testing.

### Contribution Process

1. Fork the repository.
2. Create a feature branch.
3. Implement a focused change.
4. Add or update tests.
5. Run the test suite.
6. Submit a pull request with a clear description.

All contributions should preserve deterministic risk calculations and the separation between risk services and AI agents.

---

## 14. Future Direction

The longer-term vision is to evolve this project into an extensible financial risk intelligence platform.

Potential capabilities include:

- Multi-asset portfolio intelligence.
- Real-time market microstructure analytics.
- Cross-asset risk investigation.
- Prime brokerage exposure monitoring.
- AI-assisted compliance surveillance.
- Financial document intelligence.
- Agent-to-agent collaboration.
- Model Context Protocol (MCP) integrations.
- Explainable financial decision support.

---

## 15. Disclaimer

This project is intended exclusively for research, education, and software engineering experimentation.

It is not a production financial risk system and does not provide investment, trading, credit, or regulatory advice.

All portfolio data, client names, market events, and financial calculations used in the initial POC are illustrative.

No affiliation with, endorsement by, or representation of Barclays or any other financial institution is implied.

---

## License

This project is released under the MIT License, subject to the repository's applicable license terms.

**Project:** Prime Brokerage Risk Intelligence Agent  
**Focus:** Agentic AI | Prime Brokerage | Financial Risk | Event-Driven Architecture | Real-Time Intelligence
