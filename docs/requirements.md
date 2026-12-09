# RepoPilot — Requirements

## 1. Project Overview

RepoPilot is an Agentic AI-powered software engineering platform
that investigates GitHub issues, identifies root causes, generates
implementation plans, applies code fixes, validates changes through
automated testing, and prepares patches or draft pull requests
for human approval.

## 2. Functional Requirements

### 2.1 Repository Management
- Connect and fetch GitHub repositories.
- Fetch and display open GitHub issues.
- Track the repository branch and commit SHA.
- Exclude sensitive, generated and unnecessary files from indexing.

### 2.2 Repository Intelligence
- Understand repository structure and code dependencies.
- Support semantic, keyword and symbol-based code retrieval.
- Retrieve relevant source code, documentation and tests.
- Provide file paths and line references as supporting evidence.

### 2.3 Issue Investigation
- Allow users to select an existing GitHub issue.
- Identify relevant files, functions and dependencies.
- Investigate and identify potential root causes.
- Generate evidence-backed investigation reports.
- Report uncertainties when a root cause cannot be established.

### 2.4 Implementation Planning
- Generate a structured implementation plan.
- Identify files and components requiring modification.
- Analyze dependencies, side effects and potential regressions.
- Define a testing strategy for proposed changes.

### 2.5 Code Generation
- Generate and apply code patches based on the implementation plan.
- Follow existing repository conventions.
- Avoid unnecessary or unrelated code modifications.
- Preserve the original repository until human approval.
- Generate a reviewable code diff.

### 2.6 Testing and Self-Correction
- Execute repository code in an isolated sandbox.
- Run existing tests before and after modifications.
- Generate relevant unit, integration and regression tests.
- Analyze test failures and review code changes.
- Iteratively repair unsuccessful implementations.
- Enforce maximum iteration, execution time and cost limits.
- Mark unresolved issues when validation cannot be completed.

### 2.7 Human-in-the-Loop
- Display investigation reports, implementation plans, code diffs,
  test results and reasoning summaries.
- Allow users to approve, reject or request changes.
- Incorporate human feedback into subsequent iterations.
- Allow users to cancel ongoing investigations.
- Require explicit approval before publishing repository changes.

### 2.8 Patch Delivery
- Allow users to export approved patches.
- Create draft GitHub pull requests after approval.
- Link pull requests to their corresponding issues.
- Include a summary of changes, root cause and test results.

### 2.9 Dashboard
- Display connected repositories and their issues.
- Track investigation and execution progress.
- Display agent execution history and errors.
- Manage pending human approvals.
- Display token usage, execution time and estimated cost.

### 2.10 Evaluation
- Measure code retrieval relevance.
- Evaluate root cause identification accuracy.
- Measure patch correctness and task completion rate.
- Track test results, execution latency and token consumption.
- Support reproducible evaluation using known repository issues.

## 3. Non-Functional Requirements

### 3.1 Security
- Execute untrusted code in isolated environments.
- Enforce CPU, memory, network and execution time restrictions.
- Protect repository credentials and API keys.
- Prevent unauthorized repository modifications.
- Treat repository contents and issue descriptions as untrusted input.
- Prevent prompt injection from triggering unauthorized actions.

### 3.2 Reliability
- Persist workflow state and intermediate results.
- Support recovery from interrupted executions.
- Handle model, tool and infrastructure failures gracefully.
- Prevent duplicate execution of repository write operations.

### 3.3 Scalability
- Support multiple repositories and concurrent investigations.
- Execute long-running tasks asynchronously.
- Support independent scaling of resource-intensive components.

### 3.4 Maintainability
- Maintain modular and extensible components.
- Support configurable LLM providers.
- Version prompts and agent configurations.
- Maintain automated tests for core functionality.

### 3.5 Observability
- Track agent execution and workflow transitions.
- Record tool calls, errors, retries and model usage.
- Maintain audit logs for approvals and repository modifications.
- Redact sensitive information from logs.

## 4. MVP Scope

- Public GitHub repositories.
- Python support.
- Repository ingestion and RAG.
- Issue investigation and implementation planning.
- Automated patch generation.
- Sandboxed testing and bounded self-correction.
- Human review dashboard.
- Patch export and draft pull request creation.
- Basic evaluation and observability.

## 5. Out of Scope

- Autonomous merging of pull requests.
- Production deployments.
- Direct modification of production infrastructure.
- Training custom foundation models.
- Support for every programming language.
- Guaranteed resolution of every GitHub issue.