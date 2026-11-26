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