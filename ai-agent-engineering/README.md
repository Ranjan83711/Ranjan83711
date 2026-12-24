# AI Agent Engineering — Zero to Production

An independent, open learning program for building production-oriented artificial intelligence (AI) agents and preparing for technical interviews. Readers with working knowledge of Python, machine learning, and large language models (LLMs) can follow the course using the notes and fictional fixtures in this repository. The chapters use standalone labs and draw on several domains. The reference architecture shows how the techniques fit together in a fictional customer support workflow.

## 1. Table of contents

- Module 1 — Task Framing
- Module 2 — Planning
- Module 3 — Tool Design
- Module 4 — Memory Design
- Module 5 — Context Engineering
- Module 6 — Orchestration
- Module 7 — Evaluation and Testing
- Module 8 — Observability
- Module 9 — Guardrails
- Module 10 — Cost and Latency Optimization
- Module 11 — Human-in-the-Loop (HITL)

The [chapter index and progress tracker](#7-chapter-index-and-progress-tracker) lists all 77 subtopics.

## 2. Prerequisite checklist

- [ ] Python 3.11 or newer for these labs. Review types, exceptions, virtual environments, dictionaries, and asynchronous input/output.
- [ ] Git and GitHub. Practice viewing a diff, creating a branch, and opening a pull request.
- [ ] Web services. Review Hypertext Transfer Protocol (HTTP), JavaScript Object Notation (JSON), request validation, and status codes.
- [ ] Data storage. Refresh Structured Query Language (SQL), transactions, indexes, and migration basics before Module 4.
- [ ] Model integration. Review structured outputs, embeddings, tokenization, and context windows before Module 5.
- [ ] Quality and operations. Review Pytest fixtures, percentiles, authentication, authorization, and protected configuration before Modules 7–9.
- [ ] Test data. Use fictional customers, transactions, policies, and case identifiers throughout the course.

## 3. Twelve-week roadmap

| Week | Topics | Practice milestone | Study | Build |
| --- | --- | --- | ---: | ---: |
| 1 | Module 1, Task Framing | Define goals, boundaries, success criteria, and failure cases | 5 h | 5 h |
| 2 | Module 2, Planning | Implement bounded plans, fallback, and termination | 5 h | 6 h |
| 3 | Module 3, Tool Design | Add synthetic case and policy tools, error handling, and MCP | 5 h | 7 h |
| 4 | Module 4, Memory Design | Add session state, user memory, retention, and deletion | 5 h | 7 h |
| 5 | Module 5, Context Engineering | Ingest synthetic policies, build hybrid retrieval and reranking | 6 h | 9 h |
| 6 | Module 6, Orchestration | Route issues, persist graph state, and add background work | 5 h | 8 h |
| 7 | Module 7, Evaluation and Testing | Build labeled cases, trajectory checks, and release gates | 5 h | 8 h |
| 8 | Module 8, Observability | Add structured traces, replay fixtures, and dashboards | 4 h | 7 h |
| 9 | Module 9, Guardrails | Enforce tenant access, validate outputs, and test defensive controls | 6 h | 8 h |
| 10 | Module 10, Cost and Latency | Benchmark routing, caching, streaming, and budgets | 5 h | 7 h |
| 11 | Module 11, Human Review | Implement interrupt, resume, review queues, and feedback | 5 h | 8 h |
| 12 | Capstone and interview practice | Run the end-to-end demo, review incidents, and explain design trade-offs | 4 h | 10 h |

## 4. Estimated effort

Budget **60 hours for study and 90 hours for implementation**, or **150 hours total**. These are planning estimates for one pass through the material and main labs. Allow extra time for every interview question and optional exercise. The weekly schedule assumes roughly 10–15 hours each week.

## 5. Windows development setup

1. Install Python from [Python for Windows](https://www.python.org/downloads/windows/) and Git from [Git for Windows](https://git-scm.com/install/windows). Install both before opening a new PowerShell session.
2. From the folder containing these notes, create a virtual environment. Use its interpreter directly so activation is optional. [Python virtual environments](https://docs.python.org/3/library/venv.html)

```powershell
python --version
git --version
python -m venv .venv
.\.venv\Scripts\python.exe --version
.\.venv\Scripts\python.exe -m pip --version
```

3. Follow the [Goal Definition lab](module-01-task-framing.md#8-implementation-from-scratch). Its first example uses the standard library. Install the chapter's LangGraph pin for the second example. Save code blocks using the filenames in the chapter. Keep credentials and the local virtual environment outside version control.
4. From Module 4 onward, use Windows Subsystem for Linux 2 (WSL 2) or Linux containers for PostgreSQL, Redis, and Celery workers. If needed, run `wsl --install` in elevated PowerShell, restart, and check `wsl -l -v`. With Docker Desktop's WSL 2 backend running, verify `docker version` and `docker compose version`. Compose files and service pins belong to the modules that introduce them. [Microsoft WSL installation](https://learn.microsoft.com/en-us/windows/wsl/install) · [Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
5. Begin with deterministic fixtures for free. For later model labs, install Ollama and run `ollama run gemma4:e2b` using the local model. Compare structured-output validity and latency against the same labeled cases before adopting it. Local inference uses your own hardware and incurs no hosted inference charges for the local run. A hosted model is optional. [Ollama quickstart](https://docs.ollama.com/quickstart)

## 6. Reference architecture for an AI support workflow

```mermaid
flowchart TD
    U[Customer] --> API[FastAPI intake and request validation]
    API --> G[LangGraph grievance workflow]
    G --> X[Language intent entity and multi-issue extraction]
    X --> R[Hybrid policy retrieval and reranking]
    R <--> C[Redis retrieval cache]
    R <--> P[PostgreSQL full-text search and pgvector]
    R --> D[Draft cited response and derive timelines]
    D --> V[Evidence and permission checks]
    V -->|Eligible| O[Customer response]
    V -->|Ambiguous or higher risk| H[Human review queue]
    H --> A[Approve edit or reject]
    A --> G
    G <--> S[Case history consented memory and checkpoints]
    G --> T[Authorized external tool adapters]
    API --> B[Celery background jobs]
    B --> P
    G --> Q[Redacted telemetry and offline evaluation]
```

FastAPI validates intake and resolves authenticated identity. The workflow extracts language, intent, entities, and multiple issues. A deterministic router can dispatch supported categories to specialist workflows when they add measurable value. Policy search combines keyword and vector candidates, reranks the best matches, and records document versions for citations. A versioned Redis key scopes retrieval reuse to the tenant, normalized query, filters, and retrieval configuration. Timeline claims require applicable evidence. External application programming interfaces (APIs) receive authorized typed requests through adapters.

PostgreSQL stores case history, versioned policies, and durable review state. Remembered user preferences require an explicit retention policy and ownership scope. Celery handles asynchronous ingestion and other retryable jobs. Human decisions, edits, and feedback are linked to the case and version used for the draft. LangSmith or Langfuse collects filtered execution events. DeepEval, RAGAS, Pytest, and GitHub Actions support evaluation and continuous integration and delivery (CI/CD). Track accuracy, latency, and cost per successful case. This diagram is a reference for later chapters. The labs introduce the underlying techniques independently, starting with the goal contract in Chapter 1.1.

**Policy examples** are synthetic. A production regulation catalog needs verified primary sources, jurisdiction, applicability, revision dates, and approval from the responsible policy owner.

## 7. Chapter index and progress tracker

**56 of 77 chapters complete.** Each module closes with a revision sheet, mini-project, and assessment after its seventh chapter.

### 1. Task Framing

- [x] 1.1 [Goal Definition](module-01-task-framing.md#11-goal-definition)
- [x] 1.2 [Success Criteria](module-01-task-framing.md#12-success-criteria)
- [x] 1.3 [Scope Limits](module-01-task-framing.md#13-scope-limits)
- [x] 1.4 [Done Conditions](module-01-task-framing.md#14-done-conditions)
- [x] 1.5 [Edge Cases](module-01-task-framing.md#15-edge-cases)
- [x] 1.6 [User Intent](module-01-task-framing.md#16-user-intent)
- [x] 1.7 [Failure Modes](module-01-task-framing.md#17-failure-modes)

### 2. Planning

- [x] 2.1 [Task Breakdown](module-02-planning.md#21-task-breakdown)
- [x] 2.2 [ReAct Loops](module-02-planning.md#22-react-loops)
- [x] 2.3 [Plan and Execute](module-02-planning.md#23-plan-and-execute)
- [x] 2.4 [Reflection](module-02-planning.md#24-reflection)
- [x] 2.5 [Backtracking](module-02-planning.md#25-backtracking)
- [x] 2.6 [Step Budgets](module-02-planning.md#26-step-budgets)
- [x] 2.7 [Stop Rules](module-02-planning.md#27-stop-rules)

### 3. Tool Design

- [x] 3.1 [Clear Tool Schemas](module-03-tool-design.md#31-clear-tool-schemas)
- [x] 3.2 [Idempotent Tools](module-03-tool-design.md#32-idempotent-tools)
- [x] 3.3 [Error Messages](module-03-tool-design.md#33-error-messages)
- [x] 3.4 [Timeouts](module-03-tool-design.md#34-timeouts)
- [x] 3.5 [Retries](module-03-tool-design.md#35-retries)
- [x] 3.6 [Tool Choice](module-03-tool-design.md#36-tool-choice)
- [x] 3.7 [Model Context Protocol (MCP) Servers](module-03-tool-design.md#37-model-context-protocol-mcp-servers)

### 4. Memory Design

- [x] 4.1 [Short-Term Memory](module-04-memory-design.md#41-short-term-memory)
- [x] 4.2 [Long-Term Memory](module-04-memory-design.md#42-long-term-memory)
- [x] 4.3 [Episodic Memory](module-04-memory-design.md#43-episodic-memory)
- [x] 4.4 [Semantic Memory](module-04-memory-design.md#44-semantic-memory)
- [x] 4.5 [Memory Summarization](module-04-memory-design.md#45-memory-summarization)
- [x] 4.6 [Forgetting Mechanisms](module-04-memory-design.md#46-forgetting-mechanisms)
- [x] 4.7 [User Profiles](module-04-memory-design.md#47-user-profiles)

### 5. Context Engineering

- [x] 5.1 [Retrieval-Augmented Generation (RAG)](module-05-context-engineering.md#51-retrieval-augmented-generation-rag)
- [x] 5.2 [Ranking and Reranking](module-05-context-engineering.md#52-ranking-and-reranking)
- [x] 5.3 [Context Trimming](module-05-context-engineering.md#53-context-trimming)
- [x] 5.4 [Context Compaction](module-05-context-engineering.md#54-context-compaction)
- [x] 5.5 [Token Budget Management](module-05-context-engineering.md#55-token-budget-management)
- [x] 5.6 [Prompt Templates](module-05-context-engineering.md#56-prompt-templates)
- [x] 5.7 [Few-Shot Learning](module-05-context-engineering.md#57-few-shot-learning)

### 6. Orchestration

- [x] 6.1 [Workflows](module-06-orchestration.md#61-workflows)
- [x] 6.2 [Routers](module-06-orchestration.md#62-routers)
- [x] 6.3 [Handoffs](module-06-orchestration.md#63-handoffs)
- [x] 6.4 [Sub-agents](module-06-orchestration.md#64-sub-agents)
- [x] 6.5 [Agent-to-Agent Communication (A2A)](module-06-orchestration.md#65-agent-to-agent-communication-a2a)
- [x] 6.6 [State Management](module-06-orchestration.md#66-state-management)
- [x] 6.7 [Parallel Execution](module-06-orchestration.md#67-parallel-execution)

### 7. Evaluation and Testing

- [x] 7.1 [Golden Datasets](module-07-evaluation-and-testing.md#71-golden-datasets)
- [x] 7.2 [Large Language Model (LLM) as a Judge](module-07-evaluation-and-testing.md#72-large-language-model-llm-as-a-judge)
- [x] 7.3 [Agent Trajectory Evaluation](module-07-evaluation-and-testing.md#73-agent-trajectory-evaluation)
- [x] 7.4 [Regression Testing](module-07-evaluation-and-testing.md#74-regression-testing)
- [x] 7.5 [Simulation Testing](module-07-evaluation-and-testing.md#75-simulation-testing)
- [x] 7.6 [Task Success Rate](module-07-evaluation-and-testing.md#76-task-success-rate)
- [x] 7.7 [Red Teaming](module-07-evaluation-and-testing.md#77-red-teaming)

### 8. Observability

- [x] 8.1 [Traces](module-08-observability.md#81-traces)
- [x] 8.2 [Spans](module-08-observability.md#82-spans)
- [x] 8.3 [Token Usage](module-08-observability.md#83-token-usage)
- [x] 8.4 [Latency](module-08-observability.md#84-latency)
- [x] 8.5 [Tool Logs](module-08-observability.md#85-tool-logs)
- [x] 8.6 [Execution Replays](module-08-observability.md#86-execution-replays)
- [x] 8.7 [Monitoring Dashboards](module-08-observability.md#87-monitoring-dashboards)

### 9. Guardrails

- [ ] 9.1 Permissions
- [ ] 9.2 Sandboxing
- [ ] 9.3 Rate Limits
- [ ] 9.4 Input Filters
- [ ] 9.5 Output Validation
- [ ] 9.6 Prompt Injection Defense
- [ ] 9.7 Audit Logs

### 10. Cost and Latency Optimization

- [ ] 10.1 Model Routing
- [ ] 10.2 Prompt Caching
- [ ] 10.3 Batching
- [ ] 10.4 Small Language Models (SLMs)
- [ ] 10.5 Streaming
- [ ] 10.6 Early Exit
- [ ] 10.7 Budget Caps

### 11. Human-in-the-Loop (HITL)

- [ ] 11.1 Human Approvals
- [ ] 11.2 Escalation
- [ ] 11.3 Feedback Loops
- [ ] 11.4 Human Overrides
- [ ] 11.5 Confidence Thresholds
- [ ] 11.6 Review Queues
- [ ] 11.7 Handover Notes

### Study commands

| Command | What it requests |
| --- | --- |
| NEXT | Start the next chapter |
| CONTINUE | Finish an unfinished current chapter |
| DEEP DIVE | Explore the current concept further |
| IMPLEMENT | Develop the current implementation |
| PRODUCTION | Expand production design and trade-offs |
| INTERVIEW | Practice an interview on completed topics |
| QUIZ | Take a quiz before seeing the answers |
| REVISE | Review concise notes |
| PROJECT | Inspect the cumulative project |
| CHEAT SHEET | Get a one-page revision sheet |
| PROGRESS | See completed and pending chapters |
