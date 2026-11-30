# **ProofLayer — Zero-to-Hero Execution Roadmap**

You will manage ProofLayer as **two separate projects that share one central idea**:

1. **Research project:** You personally investigate the literature, identify the research gap, formulate hypotheses, design experiments, analyze results, and write the paper. AI helps with reading and analysis, but you own the research decisions.
2. **Practical project:** AI coding agents help you build the commercial MVP, tests, benchmark environments, SDK, API, and dashboard.

Do not mix research notes with application source code. Keep them in separate folders and connect them through a shared specification.

**Your first objective is not to code. It is to establish exactly what existing research has already solved and what remains unsolved.**

# **1. Final project definition**

# **ProofLayer**

**Research title**

*Evidence-Based Partial Completion Verification for Multi-Step Workflows Executed by Tool-Using AI Agents*

**Product purpose**

Independently verify individual workflow steps and identify exactly which steps succeeded, failed, partially completed, remain pending, or were blocked.

**First customers**

AI automation and SaaS startups.

**Core research contribution to investigate**

Dependency-aware partial-completion verification using independently collected application-state evidence.

## **Research questions**

Use these as your initial research questions. Refine them after reviewing the literature.

- **RQ1:** How accurately can an evidence-based verification system identify the completion state of individual steps in multi-step AI-agent workflows?
- **RQ2:** Does dependency-aware verification improve the identification of failed, blocked, and incomplete workflow steps compared with independent step-level verification?
- **RQ3:** How effectively can independent application-state evidence distinguish genuine success from misleading agent reports and tool/API responses?
- **RQ4:** How does partial-completion verification perform when workflows contain retries, delayed state updates, missing evidence, or contradictory evidence?
- **RQ5:** What verification latency and computational overhead are introduced by the proposed approach?

## **Research hypotheses**

- **H1:** Independent state verification reduces false-completion reports compared with trusting agent self-reports.
- **H2:** Dependency-aware verification improves step-state classification compared with verification that treats each step independently.
- **H3:** The proposed method identifies partial workflow completion more accurately than binary success/failure reporting.
- **H4:** Independent application-state evidence is more reliable than tool/API responses alone.
- **H5:** Verification can improve outcome reliability while maintaining acceptable latency and computational cost.

# **2. Create your project workspace first**

Create one main folder called `ProofLayer`.

I recommend keeping the top-level structure simple and separating research from development.

```

ProofLayer/
│
├── README.md
├── PROJECT_ROADMAP.md
├── PROJECT_DECISIONS.md
│
├── RESEARCH/
│   ├── research_questions.md
│   ├── literature_review.md
│   ├── paper_comparison.xlsx
│   ├── research_gap.md
│   ├── research_proposal.md
│   ├── methodology.md
│   ├── hypotheses.md
│   └── research_paper.md
│
├── PRODUCT/
│   ├── requirements.md
│   ├── architecture.md
│   ├── database_design.md
│   ├── api_specification.md
│   ├── implementation_plan.md
│   ├── src/
│   ├── tests/
│   └── README.md
│
├── BENCHMARK/
│   ├── benchmark_design.md
│   ├── scenarios.json
│   ├── ground_truth.json
│   ├── baseline_definitions.md
│   └── README.md
│
├── EXPERIMENTS/
│   ├── experiment_protocol.md
│   ├── raw_results.csv
│   ├── analysis.ipynb
│   ├── charts/
│   └── final_results.md
│
├── CUSTOMER_DISCOVERY/
│   ├── interview_questions.md
│   ├── interview_notes.md
│   └── validation_results.md
│
└── AI_AGENT_TASKS/
    ├── research_agent.md
    ├── coding_agent.md
    ├── testing_agent.md
    └── review_agent.md

```

This gives you clear separation:

- `RESEARCH`: Your academic work.
- `PRODUCT`: The commercial application.
- `BENCHMARK`: The test environments and test cases.
- `EXPERIMENTS`: Research results and statistical analysis.
- `CUSTOMER_DISCOVERY`: Market validation.
- `AI_AGENT_TASKS`: Instructions for your AI agents.

Keep the structure flat. Only `PRODUCT/src` and `PRODUCT/tests` need source-code organization initially. Let the coding agent propose additional folders only when there is a real technical reason.

# **3. Research roadmap — what you personally need to do**

This is your academic workflow. Follow it in order.

## **Step 1 — Understand the existing research**

Do not start by asking AI to invent a research gap.

Start by collecting papers in these research areas:

**Research area A — AI agent verification**

Search:

- `AI agent task completion verification`
- `Verification of tool-using LLM agents`
- `Stateful AI agent evaluation`
- `Evidence-based evaluation of AI agents`
- `Agent execution correctness verification`

**Find out:** How do researchers establish whether an agent actually completed a task?

**Research area B — Partial completion and workflow verification**

Search:

- `Partial task completion detection in AI agents`
- `Multi-step workflow verification`
- `Dependency-aware workflow execution verification`
- `Subtask completion assessment LLM agents`
- `Workflow failure detection and attribution`

**Find out:** How do existing systems identify successful and unsuccessful individual steps?

**Research area C — Evidence and application-state verification**

Search:

- `External state verification for AI agents`
- `Evidence-based verification of software operations`
- `Postcondition verification in automated workflows`
- `Runtime verification of stateful systems`
- `Event-based state verification`

**Find out:** What evidence is used to establish that an operation really happened?

**Research area D — Distributed systems and workflow failures**

Search:

- `Partial failure in distributed workflows`
- `Distributed transaction failure recovery`
- `Saga pattern workflow orchestration`
- `Idempotency and duplicate execution in distributed systems`
- `Eventual consistency verification`

**Find out:** How do existing systems handle delayed operations, retries, duplicate events, and partial failures?

**Research area E — Benchmarks and evaluation**

Search:

- `Benchmark for AI agent reliability`
- `LLM agent execution evaluation benchmark`
- `Tool-use agent failure detection benchmark`
- `AI agent verification accuracy`
- `Benchmarking stateful AI agents`

**Find out:** How do researchers measure verification accuracy, and how do they establish ground truth?

Use these academic sources:

- [Google Scholar](https://scholar.google.com/?utm_source=chatgpt.com)
- [arXiv](https://arxiv.org/?utm_source=chatgpt.com)
- [Semantic Scholar](https://www.semanticscholar.org/?utm_source=chatgpt.com)
- [ACM Digital Library](https://dl.acm.org/?utm_source=chatgpt.com)
- [IEEE Xplore](https://ieeexplore.ieee.org/?utm_source=chatgpt.com)

Search each phrase separately. Download the relevant full papers, not just abstracts.

## **Step 2 — Read these three papers first**

These are mandatory starting points because they directly overlap with your proposed research.

**1. AgentEval: Evidence-Bounded Assessment of Stateful Agents (2026)**

Highest priority

It studies evidence-backed assessment of stateful agents, including identifying completed subgoals within broader failed tasks.

**Your question:** What does it already do that is similar to ProofLayer?

[Read and download the paper](https://arxiv.org/abs/2610.21177?utm_source=chatgpt.com)

**2. VerifierBench: Benchmarking the Generation of Executable Verifiers for LLM Agents (2026)**

It studies the reliability of executable verifiers, including false rejection of valid solutions.

**Your question:** How can ProofLayer avoid incorrect verification decisions?

[Read and download the paper](https://arxiv.org/abs/2610.28679?utm_source=chatgpt.com)

**3. Trial by Trace: Benchmarking AI Agent Harnesses for Reliability and Failure Attribution (2026)**

It examines agent execution reliability, evidence acquisition, and failure attribution.

**Your question:** How does its approach differ from independent workflow-step verification?

[Read and download the paper](https://arxiv.org/abs/2610.32285?utm_source=chatgpt.com)

**Important:** AgentEval already reports completed subgoals inside broader task failures. Do not assume that partial completion itself is novel. You must investigate whether your proposed dependency-aware verification method adds something beyond its approach.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://arxiv.org\&sz=32)

arXiv+2



## **Step 3 — Study commercial competitors**

You also need to understand what developers can already buy or use.

| Product                                                                 | What to investigate                           |
| ----------------------------------------------------------------------- | --------------------------------------------- |
| [LangSmith](https://www.langchain.com/langsmith?utm_source=chatgpt.com) | Tracing, evaluations, debugging               |
| [Langfuse](https://langfuse.com/?utm_source=chatgpt.com)                | Tracing, evaluation, datasets, custom scoring |
| [Braintrust](https://www.braintrust.dev/?utm_source=chatgpt.com)        | Observability, evaluation, failure discovery  |
| [Arize Phoenix](https://phoenix.arize.com/?utm_source=chatgpt.com)      | Agent tracing and evaluation                  |
| [Promptfoo](https://www.promptfoo.dev/?utm_source=chatgpt.com)          | Testing and evaluation                        |

For example, Langfuse already supports custom evaluation, datasets, online monitoring, and step-wise evaluations. Braintrust also supports trace inspection and evaluation.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://langfuse.com\&sz=32)

Langfuse+3



For every product, investigate:

- Can it identify individual workflow-step outcomes?
- Can it verify the actual external application state?
- Can it distinguish blocked steps from failed steps?
- Can it identify partial completion?
- Can developers define their own verification conditions?
- Can it return a machine-readable completion report?
- What does it require developers to implement themselves?

Do not judge a competitor only from its homepage. Read its technical documentation, SDK documentation, examples, and API references.

## **Step 4 — Extract information from every research paper**

This is extremely important.

For every paper, extract the following:

| Field              | What to find                                                     |
| ------------------ | ---------------------------------------------------------------- |
| Problem            | What exact problem does the paper solve?                         |
| Research questions | What does the paper investigate?                                 |
| Method             | What algorithm, framework, or system does it propose?            |
| Architecture       | How does its system work?                                        |
| Data               | What dataset or environment does it use?                         |
| Benchmark          | How are experiments conducted?                                   |
| Metrics            | How does it measure success?                                     |
| Results            | What did the experiments demonstrate?                            |
| Limitations        | What did the authors admit they could not solve?                 |
| Future work        | What do the authors recommend investigating?                     |
| Overlap            | Which parts are similar to ProofLayer?                           |
| Difference         | What does ProofLayer propose that this paper does not establish? |

**Pay special attention to these sections:**

1. Abstract
2. Introduction
3. Related Work
4. Methodology / Proposed Approach
5. Experimental Setup
6. Results
7. Ablation Studies
8. Limitations
9. Conclusion and Future Work

Never treat the Future Work section as proof of a research gap. You need to inspect the methods and experiments yourself.

## **Step 5 — Build the literature comparison spreadsheet**

Create `RESEARCH/paper_comparison.xlsx`.

Use these columns:

```
Paper ID
Title
Authors
Year
Research Problem
Proposed Method
Architecture
Verification Method
Step-Level Verification
Partial Completion
Dependency Awareness
External State Evidence
Failure Attribution
Benchmark
Evaluation Metrics
Main Results
Limitations
Future Work
Overlap With ProofLayer
Potential Research Opportunity
Page References
```

Your spreadsheet should eventually allow you to answer:

- Which research approaches already exist?
- Which features are already implemented?
- Which problems remain unresolved?
- Which research methods have been experimentally evaluated?
- Which claims have weak evidence?
- What exactly is your proposed difference?

## **Step 6 — Establish the research gap**

Only after completing the comparison should you write `RESEARCH/research_gap.md`.

Use this structure:

```
1. Existing Research

What have researchers already developed?

2. Existing Methods

How do current systems verify task completion?

3. Existing Limitations

What problems remain according to evidence?

4. Research Gap

What specific problem remains insufficiently addressed?

5. Proposed Research Direction

How will ProofLayer investigate that problem?

6. Difference From Existing Research

How is the proposed approach different from AgentEval,
VerifierBench, Trial by Trace, and other systems?

7. Expected Contribution

What measurable improvement could this research demonstrate?

8. Evidence

Which papers, experiments, and pages support these claims?
```

If you cannot demonstrate a meaningful difference from AgentEval, revise the contribution before writing the final proposal.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

## **Step 7 — Finalize the research methodology**

Once the gap is defensible, finalize:

- Research title.
- Research questions.
- Hypotheses.
- Formal definitions of workflow and step states.
- Proposed verification method.
- Benchmark design.
- Baselines.
- Evaluation metrics.
- Experimental procedure.
- Statistical analysis.
- Limitations.

Your research paper should be built around these decisions—not around whatever features happen to be easiest to code.

# **4. Practical project roadmap — what your coding agents should build**

This is a separate execution track. You can run it alongside the literature review, but don't let implementation assumptions determine your research conclusions.

1. **Initialize the product**

   Ask your coding agent to create:
   - Python + FastAPI backend.
   - React + TypeScript frontend.
   - PostgreSQL database.
   - Docker configuration.
   - Basic project setup and tests.

   No complex features yet.
2. **Create the workflow data model**

   Implement:
   - Workflow.
   - Workflow step.
   - Step dependency.
   - Verification contract.
   - Evidence record.
   - Step status.
   - Workflow status.

   Keep the initial workflow model as a DAG.
3. **Build one simulated application**

   Start with CRM only.

   Implement customer creation, updating, and record retrieval.

   The simulator must expose its actual state independently of the agent's claims.
4. **Build the verification engine**

   Implement:
   - Step registration.
   - Execution event ingestion.
   - Postcondition checks.
   - Evidence storage.
   - Step classification.
   - Dependency-aware completion calculation.

   This is the central product component.
5. **Create the Python SDK**

   Developers should be able to register a workflow, submit execution events, and retrieve a verification report.

   Keep the first integration simple.
6. **Build the report API**

   Return:
   - Workflow status.
   - Individual step status.
   - Evidence references.
   - Failed-step explanations.
   - Blocked-step explanations.
   - Verification timestamps.
7. **Build the dashboard**

   Display workflow history, progress, step statuses, and supporting evidence.

   Do not waste time on decorative animations or complex UI before the engine works.
8. **Expand the simulators**

   Add e-commerce and subscription-management environments.

   Use them for broader testing and integrations.
9. **Test and improve**

   Test partial completion, API failures, retries, delayed state changes, missing evidence, and contradictory evidence.

   Fix correctness issues before adding more features.
10. **Prepare the commercial MVP**

    Add authentication, API key management, developer documentation, deployment instructions, and a demonstration workflow.

    Then give it to external developers to test.

# **5. Your benchmark and experiments roadmap**

Keep benchmark development in `BENCHMARK/` and research analysis in `EXPERIMENTS/`.

The benchmark should contain:

**Application environments**

- CRM.
- E-commerce.
- Subscription management.

**Failure scenarios**

- Complete workflow.
- Middle-step failure.
- Final-step failure.
- Partial postcondition satisfaction.
- Dependency failure.
- Misleading API success response.
- Retry and duplicate execution.
- Delayed application-state update.
- Missing evidence.
- Contradictory evidence.
- Optional step failure.

**Comparison methods**

- B1: Agent self-report.
- B2: Tool/API response.
- B3: Trace-based evaluation.
- B4: ProofLayer.

**Primary metrics**

- False-completion rate.
- Step-state macro-F1.
- Partial-completion accuracy.
- Blocked-step identification accuracy.
- Verification latency.
- Verification overhead.

Your research contribution must be demonstrated through this comparison, not merely through screenshots of a working product.

# **6. How to use AI agents correctly**

You should use different instructions for different jobs. Don't give one agent your entire project and ask it to do everything.

## **A. Research agent — literature review**

Save this as `AI_AGENT_TASKS/research_agent.md`.

# ProofLayer Research Agent Instructions

You are assisting with an academic research project titled:

"Evidence-Based Partial Completion Verification for Multi-Step Workflows Executed by Tool-Using AI Agents."

## Research Objective

Investigate how existing research verifies individual steps in multi-step AI-agent workflows and determine whether a defensible research gap exists in dependency-aware partial-completion verification.

## Your responsibilities

1. Read the supplied academic papers completely.
2. Extract the problem, methodology, architecture, experiments, results, limitations, and future work.
3. Identify whether the paper already implements:
   - Step-level verification
   - Partial-completion classification
   - Dependency-aware verification
   - Independent application-state verification
   - Evidence-based failure attribution
4. Compare every relevant paper with ProofLayer.
5. Maintain a literature comparison matrix.
6. Identify overlaps and contradictions between papers.
7. Propose potential research gaps supported by evidence.
8. Recommend additional academic papers when necessary.

## Strict rules

- Never invent a paper, author, citation, result, or limitation.
- Provide page numbers and section references for important claims.
- Distinguish the authors' claims from your own interpretation.
- Do not declare a feature novel merely because one paper does not mention it.
- Explicitly investigate AgentEval and its partial-subgoal assessment.
- Identify evidence that contradicts the proposed research gap.
- Report uncertainty instead of making unsupported conclusions.

## Output for every paper

1. Bibliographic information
2. Research problem
3. Proposed method
4. System architecture
5. Experimental design
6. Results
7. Limitations
8. Future work
9. ProofLayer overlap
10. Potential distinction
11. Page-level evidence

## Final objective

Produce an evidence-supported research gap analysis. Do not write the final research proposal until the literature review and comparison are sufficiently complete.

## **B. Coding agent — commercial MVP**

Save this as `AI_AGENT_TASKS/coding_agent.md`.

# ProofLayer Coding Agent Instructions

You are the senior software engineer responsible for implementing the ProofLayer commercial MVP.

## Product Objective

Build an independent verification layer that identifies the completion state of individual steps in multi-step AI-agent workflows.

## Technology Stack

- Python
- FastAPI
- PostgreSQL
- React
- TypeScript
- Docker
- Pytest

## Core Requirements

1. Workflow registration.
2. Workflow DAG and dependencies.
3. Step execution events.
4. Verification contracts.
5. Independent application-state evidence acquisition.
6. Postcondition evaluation.
7. Six step states:
   - Success
   - Failure
   - Partial
   - Pending
   - Unknown
   - Skipped
8. Dependency-aware completion calculation.
9. Structured verification reports.
10. Python SDK.
11. REST API.
12. Developer dashboard.

## Development Rules

- Build incrementally.
- Never implement the entire system in one step.
- Write tests for every important component.
- Keep the verification engine deterministic.
- Do not trust agent self-reports as proof.
- Do not treat API acceptance as proof of business-state completion.
- Preserve unknown and pending states.
- Never silently convert missing evidence into failure.
- Keep the research code and product code separate.
- Do not introduce unnecessary frameworks or dependencies.
- Document architectural decisions.
- Do not claim features are implemented unless they are tested.

## Workflow

Before coding:

1. Inspect the project files.
2. Read PROJECT_ROADMAP.md.
3. Read PRODUCT/requirements.md.
4. Propose the smallest implementation task.
5. Explain which files will change.

After coding:

1. Run relevant tests.
2. Report changed files.
3. Report test results.
4. Identify unfinished work.
5. Update the implementation documentation.

Do not move to the next major component until the current component passes its tests.

## **C. Testing agent**

Ask it to independently inspect the implementation and test:

- Whether a false-success report is possible.
- Whether failed dependencies are handled correctly.
- Whether a missing observation is classified as unknown.
- Whether duplicate events produce incorrect results.
- Whether retries corrupt workflow state.
- Whether delayed state changes are classified correctly.

Do not let the coding agent be the only agent evaluating its own work.

## **D. Review agent**

Give it the research documents, product requirements, and experimental results. Ask it to identify:

- Unsupported novelty claims.
- Missing baselines.
- Invalid assumptions.
- Incorrect classifications.
- Weak experimental design.
- Gaps between research and implementation.

# **7. Your immediate starting checklist**

Don't attempt everything at once. Start here.

**Starting checklist**

0/14 completed

Create the ProofLayer folder structure.

Create PROJECT_ROADMAP.md and PROJECT_DECISIONS.md.

Create the three research documents: research_questions.md, literature_review\.md, and research_gap.md.

Download AgentEval.

Download VerifierBench.

Download Trial by Trace.

Read AgentEval carefully and extract its actual method.

Create the paper comparison spreadsheet.

Search the five research areas listed above.

Read the official LangSmith, Langfuse, and Braintrust documentation.

Ask your research agent to analyze the downloaded papers.

Review the findings yourself and identify the actual unresolved problem.

Only then finalize the research contribution.

Ask your coding agent to create the basic product skeleton separately.

## **8. Your most important rule**

Keep these responsibilities separate:

| You                              | AI agents                            |
| -------------------------------- | ------------------------------------ |
| Decide the research question     | Help search and organize papers      |
| Judge whether the gap is real    | Extract methods and limitations      |
| Approve research hypotheses      | Help formulate measurable hypotheses |
| Design and interpret experiments | Implement benchmark infrastructure   |
| Defend academic conclusions      | Build the product                    |
| Verify research claims           | Test and review code                 |

**Your next action is very specific: download AgentEval first. Read it, then give the PDF to your research agent with the instructions above.**
