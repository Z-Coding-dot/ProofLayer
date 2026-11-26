# ProofLayer

### Know what your AI agent actually completed.

ProofLayer is an independent verification layer for multi-step AI-agent workflows. It aims to identify exactly which steps succeeded, failed, partially completed, or remained blocked — using evidence from the actual application state rather than trusting an agent's final response.

AI agents can execute complex workflows across multiple tools and services. But a successful tool call doesn't necessarily mean the intended operation was completed.

A workflow can be partially successful while the agent reports the entire task as complete.

**ProofLayer is being developed to make those outcomes visible, verifiable, and understandable.**

---

**Project Status:** Research & Development

**Focus:** AI Agent Reliability · Workflow Verification · Partial Completion Detection

**Target Users:** AI Automation Developers · SaaS Startups · AI Engineering Teams

---

## The Problem

Consider an AI agent responsible for onboarding a new customer:

1. Create a customer record.
2. Create a subscription.
3. Generate an invoice.
4. Send a confirmation email.

What happens if the first two steps succeed, invoice generation fails, and the final step never executes?

A simple success/failure response doesn't explain what actually happened.

ProofLayer aims to provide a more precise answer:

| Workflow step | Actual outcome |
|---|---|
| Create customer | Verified success |
| Create subscription | Verified success |
| Generate invoice | Failed |
| Send confirmation | Blocked |

**Overall result: Partially completed.**

Instead of treating the workflow as one indivisible task, ProofLayer focuses on verifying the outcome of each individual step.

## What ProofLayer Aims to Do

- **Step-level verification** — Evaluate whether each required workflow step achieved its expected outcome.
- **Independent evidence** — Check application state instead of relying exclusively on agent messages or tool responses.
- **Partial completion detection** — Identify completed and incomplete portions of a workflow.
- **Dependency awareness** — Recognize when downstream steps cannot execute because an earlier step failed.
- **Evidence-backed reporting** — Provide a structured result with supporting evidence for each verification decision.

## Verification States

ProofLayer is designed around six step-level states:

| State | Description |
|---|---|
| `success` | The expected outcome is independently confirmed. |
| `failure` | Evidence confirms that the expected outcome was not achieved. |
| `partial` | Some required outcomes were achieved, but others were not. |
| `pending` | The operation is still in progress. |
| `unknown` | Available evidence is insufficient or contradictory. |
| `skipped` | The step was not executed, with a recorded reason. |

An unknown outcome should not automatically be treated as a failure. Likewise, an accepted API request should not automatically be treated as proof of successful completion.

## How It Works

The intended verification workflow:

1. Register a workflow and its expected outcomes.
2. Receive execution events from the AI agent.
3. Collect authorized evidence from the target application.
4. Verify the postconditions of individual steps.
5. Evaluate dependencies between workflow steps.
6. Generate an evidence-backed completion report.

The core idea is simple:

**Verify the outcome, not just the execution claim.**

## Research Direction

ProofLayer is also an academic research project investigating evidence-based partial-completion verification for multi-step workflows executed by tool-using AI agents.

### Research Questions

- How accurately can individual steps in multi-step AI-agent workflows be classified?
- Does dependency-aware verification improve the identification of failed, blocked, and incomplete steps?
- How effectively can independent application-state evidence distinguish actual success from misleading agent reports?
- How does verification perform under retries, delayed state updates, missing evidence, and contradictory observations?
- What latency and computational overhead does independent verification introduce?

The research will compare the proposed approach against existing verification and evaluation methods using controlled workflow environments and reproducible experiments.

## Planned Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, TypeScript |
| Database | PostgreSQL |
| SDK | Python |
| Testing | Pytest |
| Deployment | Docker |
| API | REST |

These are the planned technologies; implementation is in progress.

## Project Structure

```text
ProofLayer/
│
├── RESEARCH/
├── PRODUCT/
├── BENCHMARK/
├── EXPERIMENTS/
├── CUSTOMER_DISCOVERY/
├── AI_AGENT_TASKS/
│
├── README.md
├── PROJECT_ROADMAP.md
└── PROJECT_DECISIONS.md
```

Research, product development, benchmark construction, and experimental evaluation are maintained separately.

## Development Roadmap

- [ ] Literature review and related-work analysis
- [ ] Formal research methodology
- [ ] Workflow contract specification
- [ ] Simulated application environments
- [ ] Independent verification engine
- [ ] Dependency-aware completion analysis
- [ ] Python SDK and REST API
- [ ] Benchmark and baseline evaluation
- [ ] Developer dashboard
- [ ] Experimental validation
- [ ] Commercial MVP

## Project Philosophy

ProofLayer is being developed around three principles:

1. **Evidence over assumptions.**
2. **Partial progress over misleading binary results.**
3. **Verification over self-reported success.**

The objective is not to build another AI-agent framework or general-purpose observability platform. It is to investigate and develop a focused verification layer for real-world workflow outcomes.

## Contributing

ProofLayer is currently in its early research and development stage.

Feedback, technical discussions, research suggestions, and contributions related to AI-agent reliability and workflow verification are welcome.

If you are building AI automation systems and have encountered problems with incomplete workflows or unreliable completion reporting, your experience can help inform the direction of this project.

## License

License selection is pending. Licensing details will be added before public distribution of the implementation.

---

**ProofLayer — Verify what actually happened.**