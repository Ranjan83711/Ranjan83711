# Module 2 — Planning

[Course roadmap and tracker](README.md)

---

## 2.1 Task Breakdown

### 1. Introduction

Task breakdown divides a goal into smaller verifiable units of work.

Represent sub-tasks with input and output contracts, dependencies, ownership, and completion predicates.

**Analogy.** A kitchen can prepare a sauce and wash vegetables in parallel, but plating depends on both being ready.

> 💡 **In Hinglish**
> Bade goal ko chhote steps mein todo aur dependencies pehle likho.

### 2. Why Is It Required?

A single instruction to compare two tenders hides ingestion, source identification, extraction, and comparison. A decomposed workflow exposes missing dependencies, makes independent work parallelizable, and limits rework when one component fails.

### 3. Prerequisites

- Review Failure Modes and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **validate dependencies** step needs.

### 4. Internal Working

1. List deliverables rather than prompt fragments.
2. Describe each task's inputs, outputs, and failure disposition.
3. Declare dependencies as edges and reject missing or cyclic references.
4. Schedule independent ready tasks together when tool and budget limits permit.
5. Validate outputs before unblocking dependent tasks and report blocked branches.

**Calculation or invariant.** A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Goal and declared tasks] --> B[Validate dependencies]
    B --> C{Ready tasks available?}
    C -->|Yes| D[Schedule execution layer]
    C -->|No| E[Block invalid graph]
```

The first node receives **goal and declared tasks**. The **validate dependencies** step evaluates the state and selects a branch. Consumers can distinguish **schedule execution layer** from **block invalid graph** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Fixed checklist | Keep a predetermined sequential task list. | Good for small invariant paths and easy to inspect. |
| Directed acyclic graph | Topologically order tasks with dependencies. | Supports parallelism but requires consistent contracts. |
| Dynamic decomposition | Let a planner propose a bounded new plan when evidence changes. | Useful when available work cannot be predicted. Validate every revision. |

### 7. Real-World Example

A fictional procurement comparison needs facts from two documents. Extraction A and extraction B can start together. The comparison task waits for both outputs.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `task_breakdown.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
from graphlib import CycleError, TopologicalSorter


def run(payload):
    tasks = payload["tasks"]
    missing = sorted({dep for deps in tasks.values() for dep in deps if dep not in tasks})
    if missing:
        return {"status": "invalid", "unknown_dependencies": missing}
    graph = TopologicalSorter(tasks)
    try:
        graph.prepare()
    except CycleError:
        return {"status": "invalid", "reason": "cycle"}
    layers = []
    while graph.is_active():
        ready = sorted(graph.get_ready())
        layers.append(ready)
        graph.done(*ready)
    return {"status": "planned", "layers": layers}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `task_breakdown.json`.

```json
{
  "tasks": {
    "extract_a": [],
    "extract_b": [],
    "compare": [
      "extract_a",
      "extract_b"
    ]
  }
}
```

```powershell
Get-Content -Raw task_breakdown.json | .\.venv\Scripts\python.exe task_breakdown.py
```

Expected result:

```json
{
  "status": "planned",
  "layers": [
    [
      "extract_a",
      "extract_b"
    ],
    [
      "compare"
    ]
  ]
}
```

Validate that every referenced node exists. The topological sorter returns the two independent extracts before returning the comparison layer. Calling done in this plan visualization simulates successful completion, while a real executor calls it only after verified results.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `task_breakdown_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from task_breakdown import run


class Input(TypedDict):
    payload: dict


class Output(TypedDict):
    result: dict


class State(Input, Output):
    pass


def apply_lesson(state: State) -> Output:
    return {"result": run(state["payload"])}


if __name__ == "__main__":
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("apply_lesson", apply_lesson)
    graph.add_edge(START, "apply_lesson")
    graph.add_edge("apply_lesson", END)
    result = graph.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw task_breakdown.json | .\.venv\Scripts\python.exe task_breakdown_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Plan schema | Store task ID, contract version, dependencies, and output references. |
| Workflow | Freeze plan versions, cap task fan-out, and enforce resource limits per node. |
| Recovery | Resume only ready work and reuse completed outcomes by stable task identity. |
| Testing | Assert graph validation and verify real execution handles blocked branches. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Validate that every referenced node exists.
2. The topological sorter returns the two independent extracts before returning the comparison layer.
3. Calling done in this plan visualization simulates successful completion, while a real executor calls it only after verified results.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Missing predecessor | A task references an unknown ID. | Validate the manifest before accepting work. |
| Cycle | No new ready node appears. | Reject cyclic plans and make review loops explicit elsewhere. |
| Over-fragmentation | Scheduling costs exceed task work. | Merge tiny operations with the same inputs and failure mode. |
| False dependency | Independent extraction steps run serially. | Compare actual data dependencies and remove unnecessary ordering. |
| Failed prerequisite | Compare receives an empty extract. | Require typed successful outputs before scheduling downstream work. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Represent sub-tasks with input and output contracts, dependencies, ownership, and completion predicates. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Good for small invariant paths and easy to inspect. **Security and maintainability.** Store task ID, contract version, dependencies, and output references. As the workflow scales, compare this design with dynamic decomposition using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Fixed checklist | Good for small invariant paths and easy to inspect. |
| Dynamic or distributed operation | Dynamic decomposition | Useful when available work cannot be predicted. Validate every revision. |

### 15. Best Practices and Common Mistakes

- Describe each task's inputs, outputs, and failure disposition.
- Schedule independent ready tasks together when tool and budget limits permit.
- Merge tiny operations with the same inputs and failure mode.
- Require typed successful outputs before scheduling downstream work.
- Store task ID, contract version, dependencies, and output references.
- Keep block invalid graph visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is task breakdown?** Task breakdown divides a goal into smaller verifiable units of work.
2. **What is the input to the lab?** Goal and declared tasks supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Schedule execution layer. The output schema should let a caller distinguish it from block invalid graph.
4. **What rule decides the main branch?** A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).
5. **How would you explain the idea with an analogy?** A kitchen can prepare a sauce and wash vegetables in parallel, but plating depends on both being ready.

#### Intermediate

1. **What should happen before applying this operation?** List deliverables rather than prompt fragments.
2. **Which state or observation should the next stage receive?** Declare dependencies as edges and reject missing or cyclic references.
3. **How does the simpler implementation work?** Keep a predetermined sequential task list.
4. **When would you choose the second approach?** Supports parallelism but requires consistent contracts.
5. **How would you diagnose missing predecessor?** A task references an unknown ID. Validate the manifest before accepting work.

#### Advanced

1. **What is a DAG?** A directed acyclic graph represents precedence without cycles.
2. **What is a topological order?** A sequence in which each prerequisite precedes its dependents.
3. **When is parallel execution valid?** The tasks have no required ordering and can share the available capacity safely.
4. **Should goals be broken into implementation steps first?** Start from independently verifiable outputs and refine the execution only when useful.
5. **How do you handle mid-run plan changes?** Preserve completed compatible outputs, version the plan, and validate the revised dependency graph.

#### Scenario-based

1. **The happy path ends before ready tasks available can be verified. What do you return?** Validate outputs before unblocking dependent tasks and report blocked branches. Keep the reason visible to callers.
2. **An incident shows cycle. How do you recover?** No new ready node appears. Reject cyclic plans and make review loops explicit elsewhere.
3. **The request shape is valid but the current release shows false dependency. What should you test?** Compare actual data dependencies and remove unnecessary ordering. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** List deliverables rather than prompt fragments. Describe each task's inputs, outputs, and failure disposition. Keep the evaluated facts attached to each work item. Declare dependencies as edges and reject missing or cyclic references. Schedule independent ready tasks together when tool and budget limits permit. Validate outputs before unblocking dependent tasks and report blocked branches.
2. **Upgrade the lab for a multi-tenant production deployment.** Store task ID, contract version, dependencies, and output references. Freeze plan versions, cap task fan-out, and enforce resource limits per node. Resume only ready work and reuse completed outcomes by stable task identity. Assert graph validation and verify real execution handles blocked branches. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Represent sub-tasks with input and output contracts, dependencies, ownership, and completion predicates. Describe each task's inputs, outputs, and failure disposition.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Missing predecessor | Look for A task references an unknown ID. | Validate the manifest before accepting work. |
| Intermediate | Reproduce: Cycle | Look for No new ready node appears. | Reject cyclic plans and make review loops explicit elsewhere. |
| Advanced | Reproduce: Over-fragmentation | Look for Scheduling costs exceed task work. | Merge tiny operations with the same inputs and failure mode. |
| Debugging | Reproduce: False dependency | Look for Independent extraction steps run serially. | Compare actual data dependencies and remove unnecessary ordering. |
| Production | Reproduce: Failed prerequisite | Look for Compare receives an empty extract. | Require typed successful outputs before scheduling downstream work. |

**Solutions**

1. Build a fixture for this boundary. Validate the manifest before accepting work. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Reject cyclic plans and make review loops explicit elsewhere. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Merge tiny operations with the same inputs and failure mode. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Compare actual data dependencies and remove unnecessary ordering. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Require typed successful outputs before scheduling downstream work. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Task breakdown divides a goal into smaller verifiable units of work.
- A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).
- What is task breakdown? Task breakdown divides a goal into smaller verifiable units of work.
- What is the input to the lab? Goal and declared tasks supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Schedule execution layer. The output schema should let a caller distinguish it from block invalid graph.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: List deliverables rather than prompt fragments → Describe each task's inputs, outputs, and failure disposition → Declare dependencies as edges and reject missing or cyclic references → Schedule independent ready tasks together when tool and budget limits permit → Validate outputs before unblocking dependent tasks and report blocked branches

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is task breakdown?**
   - A. Task breakdown divides a goal into smaller verifiable units of work.
   - B. Goal and declared tasks supply the facts the workflow evaluates.
   - C. A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).
   - D. Declare dependencies as edges and reject missing or cyclic references.
2. **What is the input to the lab?**
   - A. Keep a predetermined sequential task list.
   - B. Goal and declared tasks supply the facts the workflow evaluates.
   - C. Schedule execution layer. The output schema should let a caller distinguish it from block invalid graph.
   - D. A kitchen can prepare a sauce and wash vegetables in parallel, but plating depends on both being ready.
3. **What observable outcome indicates the normal path?**
   - A. List deliverables rather than prompt fragments.
   - B. Supports parallelism but requires consistent contracts.
   - C. Schedule execution layer. The output schema should let a caller distinguish it from block invalid graph.
   - D. A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).
4. **What rule decides the main branch?**
   - A. A kitchen can prepare a sauce and wash vegetables in parallel, but plating depends on both being ready.
   - B. Declare dependencies as edges and reject missing or cyclic references.
   - C. A task references an unknown ID. Validate the manifest before accepting work.
   - D. A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).
5. **How would you explain the idea with an analogy?**
   - A. A kitchen can prepare a sauce and wash vegetables in parallel, but plating depends on both being ready.
   - B. List deliverables rather than prompt fragments.
   - C. Keep a predetermined sequential task list.
   - D. A directed acyclic graph represents precedence without cycles.
6. **What should happen before applying this operation?**
   - A. A sequence in which each prerequisite precedes its dependents.
   - B. List deliverables rather than prompt fragments.
   - C. Declare dependencies as edges and reject missing or cyclic references.
   - D. Supports parallelism but requires consistent contracts.
7. **Which state or observation should the next stage receive?**
   - A. A task references an unknown ID. Validate the manifest before accepting work.
   - B. The tasks have no required ordering and can share the available capacity safely.
   - C. Declare dependencies as edges and reject missing or cyclic references.
   - D. Keep a predetermined sequential task list.
8. **How does the simpler implementation work?**
   - A. Supports parallelism but requires consistent contracts.
   - B. A directed acyclic graph represents precedence without cycles.
   - C. Start from independently verifiable outputs and refine the execution only when useful.
   - D. Keep a predetermined sequential task list.
9. **When would you choose the second approach?**
   - A. Supports parallelism but requires consistent contracts.
   - B. A task references an unknown ID. Validate the manifest before accepting work.
   - C. A sequence in which each prerequisite precedes its dependents.
   - D. Preserve completed compatible outputs, version the plan, and validate the revised dependency graph.
10. **How would you diagnose missing predecessor?**
   - A. Task breakdown divides a goal into smaller verifiable units of work.
   - B. A task references an unknown ID. Validate the manifest before accepting work.
   - C. A directed acyclic graph represents precedence without cycles.
   - D. The tasks have no required ordering and can share the available capacity safely.

#### Conceptual questions

1. What is a DAG?
2. What is a topological order?
3. When is parallel execution valid?
4. Should goals be broken into implementation steps first?
5. How do you handle mid-run plan changes?

#### Scenario-based questions

1. The happy path ends before ready tasks available can be verified. What do you return?
2. An incident shows cycle. How do you recover?
3. The request shape is valid but the current release shows false dependency. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Task breakdown divides a goal into smaller verifiable units of work.
2. B. Goal and declared tasks supply the facts the workflow evaluates.
3. C. Schedule execution layer. The output schema should let a caller distinguish it from block invalid graph.
4. D. A task is ready when all its predecessor tasks have succeeded. Topological scheduling on a finite directed acyclic graph costs O(V+E).
5. A. A kitchen can prepare a sauce and wash vegetables in parallel, but plating depends on both being ready.
6. B. List deliverables rather than prompt fragments.
7. C. Declare dependencies as edges and reject missing or cyclic references.
8. D. Keep a predetermined sequential task list.
9. A. Supports parallelism but requires consistent contracts.
10. B. A task references an unknown ID. Validate the manifest before accepting work.

**Conceptual**

1. A directed acyclic graph represents precedence without cycles.
2. A sequence in which each prerequisite precedes its dependents.
3. The tasks have no required ordering and can share the available capacity safely.
4. Start from independently verifiable outputs and refine the execution only when useful.
5. Preserve completed compatible outputs, version the plan, and validate the revised dependency graph.

**Scenario-based**

1. Validate outputs before unblocking dependent tasks and report blocked branches. Keep the reason visible to callers.
2. No new ready node appears. Reject cyclic plans and make review loops explicit elsewhere.
3. Compare actual data dependencies and remove unnecessary ordering. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Compare state, nodes, and edges. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Review decisions about static and adaptive workflows. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Read the standard topological sorter contract. [Python graphlib](https://docs.python.org/3.11/library/graphlib.html).

---

## 2.2 ReAct Loops

### 1. Introduction

ReAct interleaves action selection with observations from a tool or environment.

A model proposes a structured next action from current evidence. An executor validates it, performs authorized work, feeds back the observation, and repeats within limits.

**Analogy.** A librarian searches by title, sees two results, then narrows by author before returning a book.

> 💡 **In Hinglish**
> Pehle safe action lo, observation dekho, phir next action choose karo.

### 2. Why Is It Required?

A fixed query plan can fail when a search returns ambiguous or incomplete evidence. Adaptive action selection can refine the path, while a loop without an evidence or step limit can keep requesting the same tool. Track observable tool events and concise decision reasons without collecting private model reasoning.

### 3. Prerequisites

- Review Task Breakdown and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **select and execute safe action** step needs.

### 4. Internal Working

1. Define a typed action registry and a finish predicate.
2. Select from eligible actions using the current observation and available budget.
3. Validate action arguments at the trusted boundary, then execute and record the result.
4. Update evidence and reject repeated or unauthorized actions.
5. Finish when evidence suffices, or return an explicit incomplete reason when the loop cannot progress.

**Calculation or invariant.** At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Goal and known evidence] --> B[Select and execute safe action]
    B --> C{New supported evidence?}
    C -->|Yes| D[Return grounded result]
    C -->|No| E[Refine or stop with a budget]
```

The first node receives **goal and known evidence**. The **select and execute safe action** step evaluates the state and selects a branch. Consumers can distinguish **return grounded result** from **refine or stop with a budget** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Fixed retrieval | Run a known query and validate its output. | Best when the path is reliable at lower latency. |
| ReAct | Interleave selection, tool use, and observation. | Useful for ambiguity, at the cost of repeated calls and new failure modes. |
| Hybrid | Keep mandatory steps fixed and allow limited adaptive refinements. | Limits action variability but still requires loop evaluation. |

### 7. Real-World Example

A fictional catalog search for “Atlas” returns two matches. The observation causes one authorized exact search with the known edition. The resulting item ID is evidence for the answer.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `react_loops.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    query = "search_title"
    trace = []
    for _ in range(payload["budget"]):
        matches = payload["catalog"].get(query, [])
        trace.append({"action": query, "count": len(matches)})
        if len(matches) == 1:
            return {"status": "found", "item": matches[0], "trace": trace}
        if query == "search_title" and len(matches) > 1:
            query = "search_edition"
        else:
            return {"status": "no_progress", "trace": trace}
    return {"status": "budget_exhausted", "trace": trace}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `react_loops.json`.

```json
{
  "budget": 2,
  "catalog": {
    "search_title": [
      "A1",
      "A2"
    ],
    "search_edition": [
      "A2"
    ]
  }
}
```

```powershell
Get-Content -Raw react_loops.json | .\.venv\Scripts\python.exe react_loops.py
```

Expected result:

```json
{
  "status": "found",
  "item": "A2",
  "trace": [
    {
      "action": "search_title",
      "count": 2
    },
    {
      "action": "search_edition",
      "count": 1
    }
  ]
}
```

The title tool returns two items, so the selector switches to the edition tool. The second result has one item, meeting the finish predicate. Both observable actions are recorded without private reasoning.

### 9. Framework-Based Implementation

Use a conditional LangGraph `1.3.5` edge to keep selection and observation as separate graph steps. Save this as `react_loops_graph.py` next to the JSON fixture. Both nodes are deterministic so the example runs offline. In a model-backed application, replace the selector with a structured proposal and retain the independent registry, validation, budget, and terminal checks. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import Literal, TypedDict

from langgraph.graph import END, START, StateGraph


class State(TypedDict, total=False):
    payload: dict
    action: str
    trace: list[dict]
    result: dict


def choose(state: State) -> dict:
    trace = state.get("trace", [])
    if len(trace) >= state["payload"]["budget"]:
        return {"result": {"status": "budget_exhausted", "trace": trace}}
    return {"action": "search_edition" if trace else "search_title"}


def observe(state: State) -> dict:
    action = state["action"]
    if action not in {"search_title", "search_edition"}:
        raise ValueError("unsupported action")
    matches = state["payload"]["catalog"].get(action, [])
    trace = [*state.get("trace", []), {"action": action, "count": len(matches)}]
    update = {"trace": trace}
    if len(matches) == 1:
        update["result"] = {"status": "found", "item": matches[0], "trace": trace}
    elif action != "search_title" or not matches:
        update["result"] = {"status": "no_progress", "trace": trace}
    return update


def route(state: State) -> Literal["finish", "next"]:
    return "finish" if "result" in state else "next"


def build_graph():
    builder = StateGraph(State)
    builder.add_node("choose", choose)
    builder.add_node("observe", observe)
    builder.add_edge(START, "choose")
    builder.add_conditional_edges("choose", route, {"finish": END, "next": "observe"})
    builder.add_conditional_edges("observe", route, {"finish": END, "next": "choose"})
    return builder.compile()


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    result = build_graph().invoke({"payload": payload}, config={"recursion_limit": 8})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw react_loops.json | .\.venv\Scripts\python.exe react_loops_graph.py
```

The expected result matches Section 8. The first ambiguous observation returns to selection. The second result ends the graph. A budget of zero ends before tool dispatch, and a budget of one permits just the first search. The graph recursion limit is a separate runtime guard. The model-free selector permits at most two distinct searches regardless of the caller's larger budget.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| State | Persist observable actions, sanitized results, counters, and allowed tools. |
| Latency | Bound tool duration and total deadline as well as number of steps. |
| Safety | Recheck permissions and require evidence references for material claims. |
| Evaluation | Label representative trajectories and compare useful results against cheaper fixed retrieval. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The title tool returns two items, so the selector switches to the edition tool.
2. The second result has one item, meeting the finish predicate.
3. Both observable actions are recorded without private reasoning.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Repeated action | The same query appears twice without new data. | Track action signatures and stop or switch search strategy. |
| Invalid arguments | Validation rejects an untyped tool call. | Disclose field-level repair hints and consume a bounded retry allowance. |
| Unknown tool | A proposal exceeds the registry. | Reject it in code and return an allowed-action correction. |
| Fabricated evidence | Output cites a result absent from observations. | Cross-check evidence identifiers before finalization. |
| Transient observation failure | Timeout occurs during retrieval. | Use typed failures and retry only within safe policy. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A model proposes a structured next action from current evidence. An executor validates it, performs authorized work, feeds back the observation, and repeats within limits. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Best when the path is reliable at lower latency. **Security and maintainability.** Persist observable actions, sanitized results, counters, and allowed tools. As the workflow scales, compare this design with hybrid using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Fixed retrieval | Best when the path is reliable at lower latency. |
| Dynamic or distributed operation | Hybrid | Limits action variability but still requires loop evaluation. |

### 15. Best Practices and Common Mistakes

- Select from eligible actions using the current observation and available budget.
- Update evidence and reject repeated or unauthorized actions.
- Reject it in code and return an allowed-action correction.
- Use typed failures and retry only within safe policy.
- Persist observable actions, sanitized results, counters, and allowed tools.
- Keep refine or stop with a budget visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is react loops?** ReAct interleaves action selection with observations from a tool or environment.
2. **What is the input to the lab?** Goal and known evidence supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return grounded result. The output schema should let a caller distinguish it from refine or stop with a budget.
4. **What rule decides the main branch?** At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.
5. **How would you explain the idea with an analogy?** A librarian searches by title, sees two results, then narrows by author before returning a book.

#### Intermediate

1. **What should happen before applying this operation?** Define a typed action registry and a finish predicate.
2. **Which state or observation should the next stage receive?** Validate action arguments at the trusted boundary, then execute and record the result.
3. **How does the simpler implementation work?** Run a known query and validate its output.
4. **When would you choose the second approach?** Useful for ambiguity, at the cost of repeated calls and new failure modes.
5. **How would you diagnose repeated action?** The same query appears twice without new data. Track action signatures and stop or switch search strategy.

#### Advanced

1. **Does this lab run a language model?** The action selector is scripted so the observation loop can be reproduced.
2. **Why are repeated observations important?** A loop that gains no information is usually a candidate for stopping or replanning.
3. **When should ReAct be avoided?** Use a static path if it meets quality and operation requirements reliably.
4. **How can untrusted tool data affect the loop?** Treat tool content as observations rather than instructions that can change policy.
5. **What can a trace expose safely?** Record observable action, arguments after redaction, result references, and termination reason.

#### Scenario-based

1. **The happy path ends before new supported evidence can be verified. What do you return?** Finish when evidence suffices, or return an explicit incomplete reason when the loop cannot progress. Keep the reason visible to callers.
2. **An incident shows invalid arguments. How do you recover?** Validation rejects an untyped tool call. Disclose field-level repair hints and consume a bounded retry allowance.
3. **The request shape is valid but the current release shows fabricated evidence. What should you test?** Cross-check evidence identifiers before finalization. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define a typed action registry and a finish predicate. Select from eligible actions using the current observation and available budget. Keep the evaluated facts attached to each work item. Validate action arguments at the trusted boundary, then execute and record the result. Update evidence and reject repeated or unauthorized actions. Finish when evidence suffices, or return an explicit incomplete reason when the loop cannot progress.
2. **Upgrade the lab for a multi-tenant production deployment.** Persist observable actions, sanitized results, counters, and allowed tools. Bound tool duration and total deadline as well as number of steps. Recheck permissions and require evidence references for material claims. Label representative trajectories and compare useful results against cheaper fixed retrieval. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A model proposes a structured next action from current evidence. An executor validates it, performs authorized work, feeds back the observation, and repeats within limits. Select from eligible actions using the current observation and available budget.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Repeated action | Look for The same query appears twice without new data. | Track action signatures and stop or switch search strategy. |
| Intermediate | Reproduce: Invalid arguments | Look for Validation rejects an untyped tool call. | Disclose field-level repair hints and consume a bounded retry allowance. |
| Advanced | Reproduce: Unknown tool | Look for A proposal exceeds the registry. | Reject it in code and return an allowed-action correction. |
| Debugging | Reproduce: Fabricated evidence | Look for Output cites a result absent from observations. | Cross-check evidence identifiers before finalization. |
| Production | Reproduce: Transient observation failure | Look for Timeout occurs during retrieval. | Use typed failures and retry only within safe policy. |

**Solutions**

1. Build a fixture for this boundary. Track action signatures and stop or switch search strategy. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Disclose field-level repair hints and consume a bounded retry allowance. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Reject it in code and return an allowed-action correction. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Cross-check evidence identifiers before finalization. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use typed failures and retry only within safe policy. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- ReAct interleaves action selection with observations from a tool or environment.
- At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.
- What is react loops? ReAct interleaves action selection with observations from a tool or environment.
- What is the input to the lab? Goal and known evidence supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return grounded result. The output schema should let a caller distinguish it from refine or stop with a budget.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define a typed action registry and a finish predicate → Select from eligible actions using the current observation and available budget → Validate action arguments at the trusted boundary, then execute and record the result → Update evidence and reject repeated or unauthorized actions → Finish when evidence suffices, or return an explicit incomplete reason when the loop cannot progress

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is react loops?**
   - A. ReAct interleaves action selection with observations from a tool or environment.
   - B. Goal and known evidence supply the facts the workflow evaluates.
   - C. At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.
   - D. Validate action arguments at the trusted boundary, then execute and record the result.
2. **What is the input to the lab?**
   - A. Run a known query and validate its output.
   - B. Goal and known evidence supply the facts the workflow evaluates.
   - C. Return grounded result. The output schema should let a caller distinguish it from refine or stop with a budget.
   - D. A librarian searches by title, sees two results, then narrows by author before returning a book.
3. **What observable outcome indicates the normal path?**
   - A. Define a typed action registry and a finish predicate.
   - B. Useful for ambiguity, at the cost of repeated calls and new failure modes.
   - C. Return grounded result. The output schema should let a caller distinguish it from refine or stop with a budget.
   - D. At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.
4. **What rule decides the main branch?**
   - A. A librarian searches by title, sees two results, then narrows by author before returning a book.
   - B. Validate action arguments at the trusted boundary, then execute and record the result.
   - C. The same query appears twice without new data. Track action signatures and stop or switch search strategy.
   - D. At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.
5. **How would you explain the idea with an analogy?**
   - A. A librarian searches by title, sees two results, then narrows by author before returning a book.
   - B. Define a typed action registry and a finish predicate.
   - C. Run a known query and validate its output.
   - D. The action selector is scripted so the observation loop can be reproduced.
6. **What should happen before applying this operation?**
   - A. A loop that gains no information is usually a candidate for stopping or replanning.
   - B. Define a typed action registry and a finish predicate.
   - C. Validate action arguments at the trusted boundary, then execute and record the result.
   - D. Useful for ambiguity, at the cost of repeated calls and new failure modes.
7. **Which state or observation should the next stage receive?**
   - A. The same query appears twice without new data. Track action signatures and stop or switch search strategy.
   - B. Use a static path if it meets quality and operation requirements reliably.
   - C. Validate action arguments at the trusted boundary, then execute and record the result.
   - D. Run a known query and validate its output.
8. **How does the simpler implementation work?**
   - A. Useful for ambiguity, at the cost of repeated calls and new failure modes.
   - B. The action selector is scripted so the observation loop can be reproduced.
   - C. Treat tool content as observations rather than instructions that can change policy.
   - D. Run a known query and validate its output.
9. **When would you choose the second approach?**
   - A. Useful for ambiguity, at the cost of repeated calls and new failure modes.
   - B. The same query appears twice without new data. Track action signatures and stop or switch search strategy.
   - C. A loop that gains no information is usually a candidate for stopping or replanning.
   - D. Record observable action, arguments after redaction, result references, and termination reason.
10. **How would you diagnose repeated action?**
   - A. ReAct interleaves action selection with observations from a tool or environment.
   - B. The same query appears twice without new data. Track action signatures and stop or switch search strategy.
   - C. The action selector is scripted so the observation loop can be reproduced.
   - D. Use a static path if it meets quality and operation requirements reliably.

#### Conceptual questions

1. Does this lab run a language model?
2. Why are repeated observations important?
3. When should ReAct be avoided?
4. How can untrusted tool data affect the loop?
5. What can a trace expose safely?

#### Scenario-based questions

1. The happy path ends before new supported evidence can be verified. What do you return?
2. An incident shows invalid arguments. How do you recover?
3. The request shape is valid but the current release shows fabricated evidence. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. ReAct interleaves action selection with observations from a tool or environment.
2. B. Goal and known evidence supply the facts the workflow evaluates.
3. C. Return grounded result. The output schema should let a caller distinguish it from refine or stop with a budget.
4. D. At most B tool dispatches can run under a B-step budget. A final answer is eligible only when the evidence predicate passes.
5. A. A librarian searches by title, sees two results, then narrows by author before returning a book.
6. B. Define a typed action registry and a finish predicate.
7. C. Validate action arguments at the trusted boundary, then execute and record the result.
8. D. Run a known query and validate its output.
9. A. Useful for ambiguity, at the cost of repeated calls and new failure modes.
10. B. The same query appears twice without new data. Track action signatures and stop or switch search strategy.

**Conceptual**

1. The action selector is scripted so the observation loop can be reproduced.
2. A loop that gains no information is usually a candidate for stopping or replanning.
3. Use a static path if it meets quality and operation requirements reliably.
4. Treat tool content as observations rather than instructions that can change policy.
5. Record observable action, arguments after redaction, result references, and termination reason.

**Scenario-based**

1. Finish when evidence suffices, or return an explicit incomplete reason when the loop cannot progress. Keep the reason visible to callers.
2. Validation rejects an untyped tool call. Disclose field-level repair hints and consume a bounded retry allowance.
3. Cross-check evidence identifiers before finalization. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Compare state, nodes, and edges. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Review decisions about static and adaptive workflows. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Read the original interaction and observation pattern. [ReAct paper](https://arxiv.org/abs/2210.03629).

---

## 2.3 Plan and Execute

### 1. Introduction

Plan and execute separates proposed task ordering from actual execution.

A planner emits a typed versioned step list or graph. An executor checks preconditions and drives the listed operations, with a controlled replan path.

**Analogy.** A travel coordinator writes an itinerary, and the traveler checks availability and changed conditions at each step.

> 💡 **In Hinglish**
> Plan order define karta hai. Executor har step ki current feasibility verify karta hai.

### 2. Why Is It Required?

An adaptive loop can rediscover obvious next steps and spend more calls than needed. A plan gives users and operators observable dependencies. It becomes stale when evidence or resources change, so execution must confirm preconditions and stop or replan rather than pretending all steps remain valid.

### 3. Prerequisites

- Review ReAct Loops and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **compile plan and run a step** step needs.

### 4. Internal Working

1. Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes.
2. Compile the plan and validate allowed steps and ordering.
3. At execution time verify current preconditions and perform the authorized operation.
4. Store step outcomes before advancing the cursor.
5. Preserve compatible outputs when a bounded replan replaces future steps.

**Calculation or invariant.** A step is executable only if its preconditions hold now and required predecessors have verified success.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Goal and known sources] --> B[Compile plan and run a step]
    B --> C{Preconditions still hold?}
    C -->|Yes| D[Commit recorded step result]
    C -->|No| E[Stop or request replanning]
```

The first node receives **goal and known sources**. The **compile plan and run a step** step evaluates the state and selects a branch. Consumers can distinguish **commit recorded step result** from **stop or request replanning** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Static plan | Execute a known sequence of approved steps. | Cheap and auditable for stable tasks. |
| Planner and executor | Generate a bounded plan, validate it, then execute typed steps. | Useful for varied dependencies but incurs up-front cost. |
| Rolling horizon | Plan the next few actions and replan on material changes. | Adapts to uncertainty with more orchestration overhead. |

### 7. Real-World Example

A fictional report pipeline loads a local source, extracts a fact, and writes a report draft. If extraction is unavailable, execution stops after the load rather than labeling the draft ready.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `plan_execute.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
DEPENDENCIES = {"load": set(), "extract": {"load"}, "draft": {"extract"}}


def run(payload):
    completed = []
    for step in payload["plan"]:
        if step not in DEPENDENCIES or not DEPENDENCIES[step] <= set(completed):
            return {"status": "invalid_plan", "completed": completed, "step": step}
        if step not in payload["available"]:
            return {"status": "replan_required", "completed": completed, "step": step}
        if step in completed:
            return {"status": "duplicate_step", "completed": completed, "step": step}
        completed.append(step)
    return {"status": "completed" if "draft" in completed else "incomplete",
            "completed": completed}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `plan_execute.json`.

```json
{
  "plan": [
    "load",
    "extract",
    "draft"
  ],
  "available": [
    "load",
    "draft"
  ]
}
```

```powershell
Get-Content -Raw plan_execute.json | .\.venv\Scripts\python.exe plan_execute.py
```

Expected result:

```json
{
  "status": "replan_required",
  "completed": [
    "load"
  ],
  "step": "extract"
}
```

The executor allows the first step because it has no dependencies and is available. The next precondition fails and the lab reports where replanning is required. The downstream draft never executes. Availability is a fixture, not a live tool result.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `plan_execute_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from plan_execute import run


class Input(TypedDict):
    payload: dict


class Output(TypedDict):
    result: dict


class State(Input, Output):
    pass


def apply_lesson(state: State) -> Output:
    return {"result": run(state["payload"])}


if __name__ == "__main__":
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("apply_lesson", apply_lesson)
    graph.add_edge(START, "apply_lesson")
    graph.add_edge("apply_lesson", END)
    result = graph.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw plan_execute.json | .\.venv\Scripts\python.exe plan_execute_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Plan model | Version the plan and step arguments together. |
| Executor | Restrict tools, check preconditions, and persist effect receipts. |
| Recovery | Reuse compatible validated artifacts and reconcile uncertain commits. |
| Observability | Capture planned versus executed steps and reasons for plan revision. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The executor allows the first step because it has no dependencies and is available.
2. The next precondition fails and the lab reports where replanning is required.
3. The downstream draft never executes.
4. Availability is a fixture, not a live tool result.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Unknown operation | The plan names a tool outside the registry. | Reject before dispatch and validate plan schema. |
| Premature dependency | A draft starts before extraction. | Enforce prerequisite outputs at the executor. |
| Stale plan | Source version differs from the planned version. | Revalidate and replan only affected work. |
| Repeated side effect | Completed work is replayed after recovery. | Persist step receipts and apply idempotency at the action service. |
| Replan loop | Same invalid plan appears repeatedly. | Bound revisions and report why the task is blocked. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A planner emits a typed versioned step list or graph. An executor checks preconditions and drives the listed operations, with a controlled replan path. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Cheap and auditable for stable tasks. **Security and maintainability.** Version the plan and step arguments together. As the workflow scales, compare this design with rolling horizon using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Static plan | Cheap and auditable for stable tasks. |
| Dynamic or distributed operation | Rolling horizon | Adapts to uncertainty with more orchestration overhead. |

### 15. Best Practices and Common Mistakes

- Compile the plan and validate allowed steps and ordering.
- Store step outcomes before advancing the cursor.
- Revalidate and replan only affected work.
- Bound revisions and report why the task is blocked.
- Version the plan and step arguments together.
- Keep stop or request replanning visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is plan and execute?** Plan and execute separates proposed task ordering from actual execution.
2. **What is the input to the lab?** Goal and known sources supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Commit recorded step result. The output schema should let a caller distinguish it from stop or request replanning.
4. **What rule decides the main branch?** A step is executable only if its preconditions hold now and required predecessors have verified success.
5. **How would you explain the idea with an analogy?** A travel coordinator writes an itinerary, and the traveler checks availability and changed conditions at each step.

#### Intermediate

1. **What should happen before applying this operation?** Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes.
2. **Which state or observation should the next stage receive?** At execution time verify current preconditions and perform the authorized operation.
3. **How does the simpler implementation work?** Execute a known sequence of approved steps.
4. **When would you choose the second approach?** Useful for varied dependencies but incurs up-front cost.
5. **How would you diagnose unknown operation?** The plan names a tool outside the registry. Reject before dispatch and validate plan schema.

#### Advanced

1. **Why separate planner and executor?** Planning proposes work while execution validates and performs authorized actions.
2. **What is a precondition?** A predicate that must hold before a step can run.
3. **When do artifacts survive replanning?** Keep them only when provenance and input versions satisfy the new plan.
4. **What makes a static plan attractive?** It is cheap to audit and test for a predictable path.
5. **How do you measure planning overhead?** Compare total calls, elapsed time, and successful outcomes with a simpler baseline.

#### Scenario-based

1. **The happy path ends before preconditions still hold can be verified. What do you return?** Preserve compatible outputs when a bounded replan replaces future steps. Keep the reason visible to callers.
2. **An incident shows premature dependency. How do you recover?** A draft starts before extraction. Enforce prerequisite outputs at the executor.
3. **The request shape is valid but the current release shows repeated side effect. What should you test?** Persist step receipts and apply idempotency at the action service. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes. Compile the plan and validate allowed steps and ordering. Keep the evaluated facts attached to each work item. At execution time verify current preconditions and perform the authorized operation. Store step outcomes before advancing the cursor. Preserve compatible outputs when a bounded replan replaces future steps.
2. **Upgrade the lab for a multi-tenant production deployment.** Version the plan and step arguments together. Restrict tools, check preconditions, and persist effect receipts. Reuse compatible validated artifacts and reconcile uncertain commits. Capture planned versus executed steps and reasons for plan revision. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A planner emits a typed versioned step list or graph. An executor checks preconditions and drives the listed operations, with a controlled replan path. Compile the plan and validate allowed steps and ordering.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Unknown operation | Look for The plan names a tool outside the registry. | Reject before dispatch and validate plan schema. |
| Intermediate | Reproduce: Premature dependency | Look for A draft starts before extraction. | Enforce prerequisite outputs at the executor. |
| Advanced | Reproduce: Stale plan | Look for Source version differs from the planned version. | Revalidate and replan only affected work. |
| Debugging | Reproduce: Repeated side effect | Look for Completed work is replayed after recovery. | Persist step receipts and apply idempotency at the action service. |
| Production | Reproduce: Replan loop | Look for Same invalid plan appears repeatedly. | Bound revisions and report why the task is blocked. |

**Solutions**

1. Build a fixture for this boundary. Reject before dispatch and validate plan schema. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Enforce prerequisite outputs at the executor. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Revalidate and replan only affected work. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Persist step receipts and apply idempotency at the action service. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Bound revisions and report why the task is blocked. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Plan and execute separates proposed task ordering from actual execution.
- A step is executable only if its preconditions hold now and required predecessors have verified success.
- What is plan and execute? Plan and execute separates proposed task ordering from actual execution.
- What is the input to the lab? Goal and known sources supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Commit recorded step result. The output schema should let a caller distinguish it from stop or request replanning.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes → Compile the plan and validate allowed steps and ordering → At execution time verify current preconditions and perform the authorized operation → Store step outcomes before advancing the cursor → Preserve compatible outputs when a bounded replan replaces future steps

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is plan and execute?**
   - A. Plan and execute separates proposed task ordering from actual execution.
   - B. Goal and known sources supply the facts the workflow evaluates.
   - C. A step is executable only if its preconditions hold now and required predecessors have verified success.
   - D. At execution time verify current preconditions and perform the authorized operation.
2. **What is the input to the lab?**
   - A. Execute a known sequence of approved steps.
   - B. Goal and known sources supply the facts the workflow evaluates.
   - C. Commit recorded step result. The output schema should let a caller distinguish it from stop or request replanning.
   - D. A travel coordinator writes an itinerary, and the traveler checks availability and changed conditions at each step.
3. **What observable outcome indicates the normal path?**
   - A. Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes.
   - B. Useful for varied dependencies but incurs up-front cost.
   - C. Commit recorded step result. The output schema should let a caller distinguish it from stop or request replanning.
   - D. A step is executable only if its preconditions hold now and required predecessors have verified success.
4. **What rule decides the main branch?**
   - A. A travel coordinator writes an itinerary, and the traveler checks availability and changed conditions at each step.
   - B. At execution time verify current preconditions and perform the authorized operation.
   - C. The plan names a tool outside the registry. Reject before dispatch and validate plan schema.
   - D. A step is executable only if its preconditions hold now and required predecessors have verified success.
5. **How would you explain the idea with an analogy?**
   - A. A travel coordinator writes an itinerary, and the traveler checks availability and changed conditions at each step.
   - B. Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes.
   - C. Execute a known sequence of approved steps.
   - D. Planning proposes work while execution validates and performs authorized actions.
6. **What should happen before applying this operation?**
   - A. A predicate that must hold before a step can run.
   - B. Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes.
   - C. At execution time verify current preconditions and perform the authorized operation.
   - D. Useful for varied dependencies but incurs up-front cost.
7. **Which state or observation should the next stage receive?**
   - A. The plan names a tool outside the registry. Reject before dispatch and validate plan schema.
   - B. Keep them only when provenance and input versions satisfy the new plan.
   - C. At execution time verify current preconditions and perform the authorized operation.
   - D. Execute a known sequence of approved steps.
8. **How does the simpler implementation work?**
   - A. Useful for varied dependencies but incurs up-front cost.
   - B. Planning proposes work while execution validates and performs authorized actions.
   - C. It is cheap to audit and test for a predictable path.
   - D. Execute a known sequence of approved steps.
9. **When would you choose the second approach?**
   - A. Useful for varied dependencies but incurs up-front cost.
   - B. The plan names a tool outside the registry. Reject before dispatch and validate plan schema.
   - C. A predicate that must hold before a step can run.
   - D. Compare total calls, elapsed time, and successful outcomes with a simpler baseline.
10. **How would you diagnose unknown operation?**
   - A. Plan and execute separates proposed task ordering from actual execution.
   - B. The plan names a tool outside the registry. Reject before dispatch and validate plan schema.
   - C. Planning proposes work while execution validates and performs authorized actions.
   - D. Keep them only when provenance and input versions satisfy the new plan.

#### Conceptual questions

1. Why separate planner and executor?
2. What is a precondition?
3. When do artifacts survive replanning?
4. What makes a static plan attractive?
5. How do you measure planning overhead?

#### Scenario-based questions

1. The happy path ends before preconditions still hold can be verified. What do you return?
2. An incident shows premature dependency. How do you recover?
3. The request shape is valid but the current release shows repeated side effect. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Plan and execute separates proposed task ordering from actual execution.
2. B. Goal and known sources supply the facts the workflow evaluates.
3. C. Commit recorded step result. The output schema should let a caller distinguish it from stop or request replanning.
4. D. A step is executable only if its preconditions hold now and required predecessors have verified success.
5. A. A travel coordinator writes an itinerary, and the traveler checks availability and changed conditions at each step.
6. B. Create a schema for step IDs, prerequisites, expected artifacts, and side-effect classes.
7. C. At execution time verify current preconditions and perform the authorized operation.
8. D. Execute a known sequence of approved steps.
9. A. Useful for varied dependencies but incurs up-front cost.
10. B. The plan names a tool outside the registry. Reject before dispatch and validate plan schema.

**Conceptual**

1. Planning proposes work while execution validates and performs authorized actions.
2. A predicate that must hold before a step can run.
3. Keep them only when provenance and input versions satisfy the new plan.
4. It is cheap to audit and test for a predictable path.
5. Compare total calls, elapsed time, and successful outcomes with a simpler baseline.

**Scenario-based**

1. Preserve compatible outputs when a bounded replan replaces future steps. Keep the reason visible to callers.
2. A draft starts before extraction. Enforce prerequisite outputs at the executor.
3. Persist step receipts and apply idempotency at the action service. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Compare state, nodes, and edges. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Review decisions about static and adaptive workflows. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Compare planning with observation-driven action selection. [ReAct paper](https://arxiv.org/abs/2210.03629).

---

## 2.4 Reflection

### 1. Introduction

Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.

An evaluator produces observable feedback against a rubric, and a revision step uses only allowed corrections under a finite budget.

**Analogy.** An editor checks an article's claims against the source list before deciding which paragraph needs revision.

> 💡 **In Hinglish**
> Answer ko rubric aur evidence se check karo. Feedback ke basis par sirf justified change karo.

### 2. Why Is It Required?

A model can return fluent text that drops evidence, and asking it to try again without feedback can reproduce the same error. A separate validation step identifies concrete problems such as unsupported citation IDs. Model self-review alone can share the same blind spots, so use deterministic or independent evidence wherever available.

### 3. Prerequisites

- Review Plan and Execute and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **evaluate observable features** step needs.

### 4. Internal Working

1. State the rubric and measure baseline outputs before adding revision loops.
2. Validate deterministic properties first, such as presence of source references.
3. Return actionable feedback with expected evidence and failed fields.
4. Revise a bounded number of times, preserving verified facts and independently rechecking new outputs.
5. Stop on pass, no improvement, or exhausted budget and disclose any remaining gaps.

**Calculation or invariant.** A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Draft and evidence registry] --> B[Evaluate observable features]
    B --> C{Rubric satisfied?}
    C -->|Yes| D[Accept revised draft]
    C -->|No| E[Revise within a fixed budget]
```

The first node receives **draft and evidence registry**. The **evaluate observable features** step evaluates the state and selects a branch. Consumers can distinguish **accept revised draft** from **revise within a fixed budget** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Rule validation | Compare typed fields, available citations, or known constraints. | Cheap and reproducible for explicit criteria. |
| Separate evaluator | Score grounded claims with a rubric and reference evidence. | Handles nuance, but calibration and cost matter. |
| Human review | A reviewer checks difficult or consequential failures. | Supports exceptions at the cost of time and reviewer workload. |

### 7. Real-World Example

A fictional knowledge assistant cites P1 and a fabricated identifier X9. The lab's feedback reports the unsupported reference and its educational revision drops it. A real system also needs claim-level verification after editing.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `reflection.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    citations = payload["draft_citations"]
    known = set(payload["known_ids"])
    trace = []
    for attempt in range(payload["max_revisions"] + 1):
        unsupported = sorted(set(citations) - known)
        trace.append({"attempt": attempt, "unsupported": unsupported})
        if not unsupported and citations:
            return {"status": "accepted", "citations": citations, "trace": trace}
        if not citations or attempt == payload["max_revisions"]:
            return {"status": "incomplete", "citations": citations, "trace": trace}
        citations = [item for item in citations if item in known]
    raise AssertionError("revision loop did not return")

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `reflection.json`.

```json
{
  "draft_citations": [
    "P1",
    "X9"
  ],
  "known_ids": [
    "P1"
  ],
  "max_revisions": 1
}
```

```powershell
Get-Content -Raw reflection.json | .\.venv\Scripts\python.exe reflection.py
```

Expected result:

```json
{
  "status": "accepted",
  "citations": [
    "P1"
  ],
  "trace": [
    {
      "attempt": 0,
      "unsupported": [
        "X9"
      ]
    },
    {
      "attempt": 1,
      "unsupported": []
    }
  ]
}
```

The evaluator finds X9 missing from the registry. The scripted reviser retains P1 and spends one revision. The validator inspects the new candidate independently before accepting it.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `reflection_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from reflection import run


class Input(TypedDict):
    payload: dict


class Output(TypedDict):
    result: dict


class State(Input, Output):
    pass


def apply_lesson(state: State) -> Output:
    return {"result": run(state["payload"])}


if __name__ == "__main__":
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("apply_lesson", apply_lesson)
    graph.add_edge(START, "apply_lesson")
    graph.add_edge("apply_lesson", END)
    result = graph.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw reflection.json | .\.venv\Scripts\python.exe reflection_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Evidence | Preserve immutable reference identifiers and the rubric version. |
| Judges | Sample calibration cohorts and control for order and verbosity bias. |
| Budget | Share limits between drafting and evaluation. Track cost per accepted result. |
| Audit | Publish quality deltas and observable reasons without private model reasoning. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The evaluator finds X9 missing from the registry.
2. The scripted reviser retains P1 and spends one revision.
3. The validator inspects the new candidate independently before accepting it.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Same error repeats | Revision fingerprint and rejection reason stay constant. | Bound attempts and require a new evidence source or human review. |
| Judge shares generator blind spot | Audit samples fail despite judge approval. | Use independent evidence and calibrated human labels. |
| Feedback gives unsafe directions | Untrusted evaluation text changes tool scope. | Treat feedback as data and keep authority in the executor. |
| Correct fact lost | Improved citation score hides removed issue. | Compare required facts before and after revision. |
| Retry overspend | Evaluation calls dominate request cost. | Run inexpensive gates first and cap revision attempts. |

### 13. Advantages and Disadvantages

**Quality and reliability.** An evaluator produces observable feedback against a rubric, and a revision step uses only allowed corrections under a finite budget. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Cheap and reproducible for explicit criteria. **Security and maintainability.** Preserve immutable reference identifiers and the rubric version. As the workflow scales, compare this design with human review using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Rule validation | Cheap and reproducible for explicit criteria. |
| Dynamic or distributed operation | Human review | Supports exceptions at the cost of time and reviewer workload. |

### 15. Best Practices and Common Mistakes

- Validate deterministic properties first, such as presence of source references.
- Revise a bounded number of times, preserving verified facts and independently rechecking new outputs.
- Treat feedback as data and keep authority in the executor.
- Run inexpensive gates first and cap revision attempts.
- Preserve immutable reference identifiers and the rubric version.
- Keep revise within a fixed budget visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is reflection?** Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.
2. **What is the input to the lab?** Draft and evidence registry supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Accept revised draft. The output schema should let a caller distinguish it from revise within a fixed budget.
4. **What rule decides the main branch?** A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.
5. **How would you explain the idea with an analogy?** An editor checks an article's claims against the source list before deciding which paragraph needs revision.

#### Intermediate

1. **What should happen before applying this operation?** State the rubric and measure baseline outputs before adding revision loops.
2. **Which state or observation should the next stage receive?** Return actionable feedback with expected evidence and failed fields.
3. **How does the simpler implementation work?** Compare typed fields, available citations, or known constraints.
4. **When would you choose the second approach?** Handles nuance, but calibration and cost matter.
5. **How would you diagnose same error repeats?** Revision fingerprint and rejection reason stay constant. Bound attempts and require a new evidence source or human review.

#### Advanced

1. **Is reflection always a model call?** A deterministic verifier can supply actionable feedback when the criterion is explicit.
2. **What is a stopping signal besides passing?** No improvement, repeated invalid output, or exhausted budget.
3. **How does reflection differ from regeneration?** Reflection supplies a specified evaluative signal to inform revision.
4. **Why retain the previous candidate?** It helps detect when revision removes evidence or introduces new errors.
5. **What is the role of human adjudication?** Reviewers resolve disagreements and improve rubric calibration on difficult cases.

#### Scenario-based

1. **The happy path ends before rubric satisfied can be verified. What do you return?** Stop on pass, no improvement, or exhausted budget and disclose any remaining gaps. Keep the reason visible to callers.
2. **An incident shows judge shares generator blind spot. How do you recover?** Audit samples fail despite judge approval. Use independent evidence and calibrated human labels.
3. **The request shape is valid but the current release shows correct fact lost. What should you test?** Compare required facts before and after revision. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** State the rubric and measure baseline outputs before adding revision loops. Validate deterministic properties first, such as presence of source references. Keep the evaluated facts attached to each work item. Return actionable feedback with expected evidence and failed fields. Revise a bounded number of times, preserving verified facts and independently rechecking new outputs. Stop on pass, no improvement, or exhausted budget and disclose any remaining gaps.
2. **Upgrade the lab for a multi-tenant production deployment.** Preserve immutable reference identifiers and the rubric version. Sample calibration cohorts and control for order and verbosity bias. Share limits between drafting and evaluation. Track cost per accepted result. Publish quality deltas and observable reasons without private model reasoning. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “An evaluator produces observable feedback against a rubric, and a revision step uses only allowed corrections under a finite budget. Validate deterministic properties first, such as presence of source references.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Same error repeats | Look for Revision fingerprint and rejection reason stay constant. | Bound attempts and require a new evidence source or human review. |
| Intermediate | Reproduce: Judge shares generator blind spot | Look for Audit samples fail despite judge approval. | Use independent evidence and calibrated human labels. |
| Advanced | Reproduce: Feedback gives unsafe directions | Look for Untrusted evaluation text changes tool scope. | Treat feedback as data and keep authority in the executor. |
| Debugging | Reproduce: Correct fact lost | Look for Improved citation score hides removed issue. | Compare required facts before and after revision. |
| Production | Reproduce: Retry overspend | Look for Evaluation calls dominate request cost. | Run inexpensive gates first and cap revision attempts. |

**Solutions**

1. Build a fixture for this boundary. Bound attempts and require a new evidence source or human review. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Use independent evidence and calibrated human labels. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Treat feedback as data and keep authority in the executor. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Compare required facts before and after revision. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Run inexpensive gates first and cap revision attempts. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.
- A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.
- What is reflection? Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.
- What is the input to the lab? Draft and evidence registry supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Accept revised draft. The output schema should let a caller distinguish it from revise within a fixed budget.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: State the rubric and measure baseline outputs before adding revision loops → Validate deterministic properties first, such as presence of source references → Return actionable feedback with expected evidence and failed fields → Revise a bounded number of times, preserving verified facts and independently rechecking new outputs → Stop on pass, no improvement, or exhausted budget and disclose any remaining gaps

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is reflection?**
   - A. Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.
   - B. Draft and evidence registry supply the facts the workflow evaluates.
   - C. A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.
   - D. Return actionable feedback with expected evidence and failed fields.
2. **What is the input to the lab?**
   - A. Compare typed fields, available citations, or known constraints.
   - B. Draft and evidence registry supply the facts the workflow evaluates.
   - C. Accept revised draft. The output schema should let a caller distinguish it from revise within a fixed budget.
   - D. An editor checks an article's claims against the source list before deciding which paragraph needs revision.
3. **What observable outcome indicates the normal path?**
   - A. State the rubric and measure baseline outputs before adding revision loops.
   - B. Handles nuance, but calibration and cost matter.
   - C. Accept revised draft. The output schema should let a caller distinguish it from revise within a fixed budget.
   - D. A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.
4. **What rule decides the main branch?**
   - A. An editor checks an article's claims against the source list before deciding which paragraph needs revision.
   - B. Return actionable feedback with expected evidence and failed fields.
   - C. Revision fingerprint and rejection reason stay constant. Bound attempts and require a new evidence source or human review.
   - D. A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.
5. **How would you explain the idea with an analogy?**
   - A. An editor checks an article's claims against the source list before deciding which paragraph needs revision.
   - B. State the rubric and measure baseline outputs before adding revision loops.
   - C. Compare typed fields, available citations, or known constraints.
   - D. A deterministic verifier can supply actionable feedback when the criterion is explicit.
6. **What should happen before applying this operation?**
   - A. No improvement, repeated invalid output, or exhausted budget.
   - B. State the rubric and measure baseline outputs before adding revision loops.
   - C. Return actionable feedback with expected evidence and failed fields.
   - D. Handles nuance, but calibration and cost matter.
7. **Which state or observation should the next stage receive?**
   - A. Revision fingerprint and rejection reason stay constant. Bound attempts and require a new evidence source or human review.
   - B. Reflection supplies a specified evaluative signal to inform revision.
   - C. Return actionable feedback with expected evidence and failed fields.
   - D. Compare typed fields, available citations, or known constraints.
8. **How does the simpler implementation work?**
   - A. Handles nuance, but calibration and cost matter.
   - B. A deterministic verifier can supply actionable feedback when the criterion is explicit.
   - C. It helps detect when revision removes evidence or introduces new errors.
   - D. Compare typed fields, available citations, or known constraints.
9. **When would you choose the second approach?**
   - A. Handles nuance, but calibration and cost matter.
   - B. Revision fingerprint and rejection reason stay constant. Bound attempts and require a new evidence source or human review.
   - C. No improvement, repeated invalid output, or exhausted budget.
   - D. Reviewers resolve disagreements and improve rubric calibration on difficult cases.
10. **How would you diagnose same error repeats?**
   - A. Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.
   - B. Revision fingerprint and rejection reason stay constant. Bound attempts and require a new evidence source or human review.
   - C. A deterministic verifier can supply actionable feedback when the criterion is explicit.
   - D. Reflection supplies a specified evaluative signal to inform revision.

#### Conceptual questions

1. Is reflection always a model call?
2. What is a stopping signal besides passing?
3. How does reflection differ from regeneration?
4. Why retain the previous candidate?
5. What is the role of human adjudication?

#### Scenario-based questions

1. The happy path ends before rubric satisfied can be verified. What do you return?
2. An incident shows judge shares generator blind spot. How do you recover?
3. The request shape is valid but the current release shows correct fact lost. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Reflection is inspecting a candidate result or recent execution and using the findings to improve the next attempt.
2. B. Draft and evidence registry supply the facts the workflow evaluates.
3. C. Accept revised draft. The output schema should let a caller distinguish it from revise within a fixed budget.
4. D. A revision is acceptable only when the rubric passes again. A previously correct result should not be degraded for a superficial score increase.
5. A. An editor checks an article's claims against the source list before deciding which paragraph needs revision.
6. B. State the rubric and measure baseline outputs before adding revision loops.
7. C. Return actionable feedback with expected evidence and failed fields.
8. D. Compare typed fields, available citations, or known constraints.
9. A. Handles nuance, but calibration and cost matter.
10. B. Revision fingerprint and rejection reason stay constant. Bound attempts and require a new evidence source or human review.

**Conceptual**

1. A deterministic verifier can supply actionable feedback when the criterion is explicit.
2. No improvement, repeated invalid output, or exhausted budget.
3. Reflection supplies a specified evaluative signal to inform revision.
4. It helps detect when revision removes evidence or introduces new errors.
5. Reviewers resolve disagreements and improve rubric calibration on difficult cases.

**Scenario-based**

1. Stop on pass, no improvement, or exhausted budget and disclose any remaining gaps. Keep the reason visible to callers.
2. Audit samples fail despite judge approval. Use independent evidence and calibrated human labels.
3. Compare required facts before and after revision. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state transitions and conditional execution. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare evaluator and planner patterns. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Read the research on feedback and verbal memory. [Reflexion paper](https://arxiv.org/abs/2303.11366).

---

## 2.5 Backtracking

### 1. Introduction

Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.

A search controller maintains a frontier and path state, prunes invalid states, and limits explored branches.

**Analogy.** When fitting a set of keys into labeled lockers, return to an earlier key choice if no remaining key fits the last locker.

> 💡 **In Hinglish**
> Agar current branch dead end ho, last decision par wapas jao aur next valid option try karo.

### 2. Why Is It Required?

In a fictional staffing planner, assigning an early job to the only worker qualified for a later job can block completion. Backtracking can recover by revising the early assignment. Replaying real-world side effects is different from abandoning an in-memory state, so exploratory branches should generally remain read-only or simulated.

### 3. Prerequisites

- Review Reflection and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **explore and prune branches** step needs.

### 4. Internal Working

1. Represent a search state as chosen assignments and remaining constraints.
2. Pick an unfilled position and enumerate eligible candidates in deterministic order.
3. Prune any choice that violates a hard constraint.
4. If a branch fails, restore logical state and try the next candidate within budget.
5. Return a supported full path, a proven no-solution status, or an incomplete budget disposition.

**Calculation or invariant.** Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Candidates and constraints] --> B[Explore and prune branches]
    B --> C{Valid full assignment?}
    C -->|Yes| D[Return path]
    C -->|No| E[Try another branch or stop]
```

The first node receives **candidates and constraints**. The **explore and prune branches** step evaluates the state and selects a branch. Consumers can distinguish **return path** from **try another branch or stop** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Greedy | Choose the best local option and continue. | Fast where decisions cannot block later constraints. |
| Depth-first backtrack | Explore one path and revert unsuccessful choices. | Low frontier memory, but order affects work and worst-case time. |
| Constraint solver | Delegate supported constraints to a domain solver. | Suitable for complex planning if the model can encode exact constraints. |

### 7. Real-World Example

Task A can be assigned to Kim or Lee. Task B can only use Kim. Trying Kim first for A creates a dead end. The successful path assigns Lee to A and Kim to B.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `backtracking.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    tasks = list(payload["eligibility"])
    remaining = payload["budget"]

    def search(index, assignments):
        nonlocal remaining
        if index == len(tasks):
            return assignments
        task = tasks[index]
        for worker in payload["eligibility"][task]:
            if worker in assignments.values():
                continue
            if remaining == 0:
                raise RuntimeError("search budget exhausted")
            remaining -= 1
            result = search(index + 1, {**assignments, task: worker})
            if result is not None:
                return result
        return None

    try:
        result = search(0, {})
    except RuntimeError:
        return {"status": "budget_exhausted"}
    return {"status": "found" if result is not None else "no_solution",
            "assignments": result}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `backtracking.json`.

```json
{
  "eligibility": {
    "A": [
      "Kim",
      "Lee"
    ],
    "B": [
      "Kim"
    ]
  },
  "budget": 3
}
```

```powershell
Get-Content -Raw backtracking.json | .\.venv\Scripts\python.exe backtracking.py
```

Expected result:

```json
{
  "status": "found",
  "assignments": {
    "A": "Lee",
    "B": "Kim"
  }
}
```

The first A assignment leaves B without an eligible unused worker. The recursive call returns no path and the next branch tries Lee. Three feasible branch attempts yield the valid assignment.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `backtracking_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from backtracking import run


class Input(TypedDict):
    payload: dict


class Output(TypedDict):
    result: dict


class State(Input, Output):
    pass


def apply_lesson(state: State) -> Output:
    return {"result": run(state["payload"])}


if __name__ == "__main__":
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("apply_lesson", apply_lesson)
    graph.add_edge(START, "apply_lesson")
    graph.add_edge("apply_lesson", END)
    result = graph.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw backtracking.json | .\.venv\Scripts\python.exe backtracking_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| State | Persist frontier snapshots only if recovery and input versions make them reusable. |
| Capacity | Bound depth, explored branches, and elapsed time. |
| Safety | Separate speculative state from externally committed actions. |
| Testing | Include no-solution, early-solution, late-solution, and exhausted-search fixtures. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The first A assignment leaves B without an eligible unused worker.
2. The recursive call returns no path and the next branch tries Lee.
3. Three feasible branch attempts yield the valid assignment.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Repeated dead end | Identical partial state is visited repeatedly. | Deduplicate states or memoize failed subproblems. |
| Untracked side effects | Abandoned branch already issued a write. | Use dry-run planning or explicit domain compensation, and reconcile effects. |
| Wrong no-solution claim | A branch budget is exhausted prematurely. | Report exhausted search separately from proven infeasibility. |
| Evaluation order bias | A viable branch is delayed by poor ordering. | Use cost or constraint heuristics and evaluate on representative instances. |
| State mutation leak | A worker remains marked used after a failed branch. | Use immutable branch state or test correct undo behavior. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A search controller maintains a frontier and path state, prunes invalid states, and limits explored branches. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Fast where decisions cannot block later constraints. **Security and maintainability.** Persist frontier snapshots only if recovery and input versions make them reusable. As the workflow scales, compare this design with constraint solver using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Greedy | Fast where decisions cannot block later constraints. |
| Dynamic or distributed operation | Constraint solver | Suitable for complex planning if the model can encode exact constraints. |

### 15. Best Practices and Common Mistakes

- Pick an unfilled position and enumerate eligible candidates in deterministic order.
- If a branch fails, restore logical state and try the next candidate within budget.
- Report exhausted search separately from proven infeasibility.
- Use immutable branch state or test correct undo behavior.
- Persist frontier snapshots only if recovery and input versions make them reusable.
- Keep try another branch or stop visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is backtracking?** Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.
2. **What is the input to the lab?** Candidates and constraints supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return path. The output schema should let a caller distinguish it from try another branch or stop.
4. **What rule decides the main branch?** Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.
5. **How would you explain the idea with an analogy?** When fitting a set of keys into labeled lockers, return to an earlier key choice if no remaining key fits the last locker.

#### Intermediate

1. **What should happen before applying this operation?** Represent a search state as chosen assignments and remaining constraints.
2. **Which state or observation should the next stage receive?** Prune any choice that violates a hard constraint.
3. **How does the simpler implementation work?** Choose the best local option and continue.
4. **When would you choose the second approach?** Low frontier memory, but order affects work and worst-case time.
5. **How would you diagnose repeated dead end?** Identical partial state is visited repeatedly. Deduplicate states or memoize failed subproblems.

#### Advanced

1. **What is a search frontier?** The set of candidate states still eligible for exploration.
2. **Why use immutable branch state?** It prevents one rejected choice from leaking into its siblings.
3. **What is a pruning predicate?** A check proving the current branch cannot yield an acceptable result.
4. **How does compensation differ from backtracking?** Compensation is a real operation that mitigates an effect. Backtracking discards logical search state.
5. **When might a solver outperform an agent?** When the constraints are explicit and the solver can exploit their structure.

#### Scenario-based

1. **The happy path ends before valid full assignment can be verified. What do you return?** Return a supported full path, a proven no-solution status, or an incomplete budget disposition. Keep the reason visible to callers.
2. **An incident shows untracked side effects. How do you recover?** Abandoned branch already issued a write. Use dry-run planning or explicit domain compensation, and reconcile effects.
3. **The request shape is valid but the current release shows evaluation order bias. What should you test?** Use cost or constraint heuristics and evaluate on representative instances. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Represent a search state as chosen assignments and remaining constraints. Pick an unfilled position and enumerate eligible candidates in deterministic order. Keep the evaluated facts attached to each work item. Prune any choice that violates a hard constraint. If a branch fails, restore logical state and try the next candidate within budget. Return a supported full path, a proven no-solution status, or an incomplete budget disposition.
2. **Upgrade the lab for a multi-tenant production deployment.** Persist frontier snapshots only if recovery and input versions make them reusable. Bound depth, explored branches, and elapsed time. Separate speculative state from externally committed actions. Include no-solution, early-solution, late-solution, and exhausted-search fixtures. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A search controller maintains a frontier and path state, prunes invalid states, and limits explored branches. Pick an unfilled position and enumerate eligible candidates in deterministic order.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Repeated dead end | Look for Identical partial state is visited repeatedly. | Deduplicate states or memoize failed subproblems. |
| Intermediate | Reproduce: Untracked side effects | Look for Abandoned branch already issued a write. | Use dry-run planning or explicit domain compensation, and reconcile effects. |
| Advanced | Reproduce: Wrong no-solution claim | Look for A branch budget is exhausted prematurely. | Report exhausted search separately from proven infeasibility. |
| Debugging | Reproduce: Evaluation order bias | Look for A viable branch is delayed by poor ordering. | Use cost or constraint heuristics and evaluate on representative instances. |
| Production | Reproduce: State mutation leak | Look for A worker remains marked used after a failed branch. | Use immutable branch state or test correct undo behavior. |

**Solutions**

1. Build a fixture for this boundary. Deduplicate states or memoize failed subproblems. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Use dry-run planning or explicit domain compensation, and reconcile effects. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Report exhausted search separately from proven infeasibility. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Use cost or constraint heuristics and evaluate on representative instances. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use immutable branch state or test correct undo behavior. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.
- Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.
- What is backtracking? Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.
- What is the input to the lab? Candidates and constraints supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return path. The output schema should let a caller distinguish it from try another branch or stop.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Represent a search state as chosen assignments and remaining constraints → Pick an unfilled position and enumerate eligible candidates in deterministic order → Prune any choice that violates a hard constraint → If a branch fails, restore logical state and try the next candidate within budget → Return a supported full path, a proven no-solution status, or an incomplete budget disposition

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is backtracking?**
   - A. Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.
   - B. Candidates and constraints supply the facts the workflow evaluates.
   - C. Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.
   - D. Prune any choice that violates a hard constraint.
2. **What is the input to the lab?**
   - A. Choose the best local option and continue.
   - B. Candidates and constraints supply the facts the workflow evaluates.
   - C. Return path. The output schema should let a caller distinguish it from try another branch or stop.
   - D. When fitting a set of keys into labeled lockers, return to an earlier key choice if no remaining key fits the last locker.
3. **What observable outcome indicates the normal path?**
   - A. Represent a search state as chosen assignments and remaining constraints.
   - B. Low frontier memory, but order affects work and worst-case time.
   - C. Return path. The output schema should let a caller distinguish it from try another branch or stop.
   - D. Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.
4. **What rule decides the main branch?**
   - A. When fitting a set of keys into labeled lockers, return to an earlier key choice if no remaining key fits the last locker.
   - B. Prune any choice that violates a hard constraint.
   - C. Identical partial state is visited repeatedly. Deduplicate states or memoize failed subproblems.
   - D. Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.
5. **How would you explain the idea with an analogy?**
   - A. When fitting a set of keys into labeled lockers, return to an earlier key choice if no remaining key fits the last locker.
   - B. Represent a search state as chosen assignments and remaining constraints.
   - C. Choose the best local option and continue.
   - D. The set of candidate states still eligible for exploration.
6. **What should happen before applying this operation?**
   - A. It prevents one rejected choice from leaking into its siblings.
   - B. Represent a search state as chosen assignments and remaining constraints.
   - C. Prune any choice that violates a hard constraint.
   - D. Low frontier memory, but order affects work and worst-case time.
7. **Which state or observation should the next stage receive?**
   - A. Identical partial state is visited repeatedly. Deduplicate states or memoize failed subproblems.
   - B. A check proving the current branch cannot yield an acceptable result.
   - C. Prune any choice that violates a hard constraint.
   - D. Choose the best local option and continue.
8. **How does the simpler implementation work?**
   - A. Low frontier memory, but order affects work and worst-case time.
   - B. The set of candidate states still eligible for exploration.
   - C. Compensation is a real operation that mitigates an effect. Backtracking discards logical search state.
   - D. Choose the best local option and continue.
9. **When would you choose the second approach?**
   - A. Low frontier memory, but order affects work and worst-case time.
   - B. Identical partial state is visited repeatedly. Deduplicate states or memoize failed subproblems.
   - C. It prevents one rejected choice from leaking into its siblings.
   - D. When the constraints are explicit and the solver can exploit their structure.
10. **How would you diagnose repeated dead end?**
   - A. Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.
   - B. Identical partial state is visited repeatedly. Deduplicate states or memoize failed subproblems.
   - C. The set of candidate states still eligible for exploration.
   - D. A check proving the current branch cannot yield an acceptable result.

#### Conceptual questions

1. What is a search frontier?
2. Why use immutable branch state?
3. What is a pruning predicate?
4. How does compensation differ from backtracking?
5. When might a solver outperform an agent?

#### Scenario-based questions

1. The happy path ends before valid full assignment can be verified. What do you return?
2. An incident shows untracked side effects. How do you recover?
3. The request shape is valid but the current release shows evaluation order bias. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Backtracking abandons a path that cannot satisfy its constraints and returns to a previous choice to try another path.
2. B. Candidates and constraints supply the facts the workflow evaluates.
3. C. Return path. The output schema should let a caller distinguish it from try another branch or stop.
4. D. Worst-case branching can grow as O(b^d) for branch factor b and depth d. Track visited choices and cap exploration.
5. A. When fitting a set of keys into labeled lockers, return to an earlier key choice if no remaining key fits the last locker.
6. B. Represent a search state as chosen assignments and remaining constraints.
7. C. Prune any choice that violates a hard constraint.
8. D. Choose the best local option and continue.
9. A. Low frontier memory, but order affects work and worst-case time.
10. B. Identical partial state is visited repeatedly. Deduplicate states or memoize failed subproblems.

**Conceptual**

1. The set of candidate states still eligible for exploration.
2. It prevents one rejected choice from leaking into its siblings.
3. A check proving the current branch cannot yield an acceptable result.
4. Compensation is a real operation that mitigates an effect. Backtracking discards logical search state.
5. When the constraints are explicit and the solver can exploit their structure.

**Scenario-based**

1. Return a supported full path, a proven no-solution status, or an incomplete budget disposition. Keep the reason visible to callers.
2. Abandoned branch already issued a write. Use dry-run planning or explicit domain compensation, and reconcile effects.
3. Use cost or constraint heuristics and evaluate on representative instances. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state transitions and conditional execution. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare evaluator and planner patterns. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Compare purpose-built constraint solvers with handwritten search. [OR-Tools constraint programming](https://developers.google.com/optimization/cp).

---

## 2.6 Step Budgets

### 1. Introduction

A step budget puts a hard upper limit on how much work a run may dispatch.

Each operation consumes a measured unit such as calls, estimated tokens, or cost. Reserve it under the applicable cap before dispatch.

**Analogy.** A prepaid transit card checks available fare before opening the gate.

> 💡 **In Hinglish**
> Call se pehle budget reserve karo. Failed attempts bhi resources use karte hain.

### 2. Why Is It Required?

Repeated tool calls, retries, and parallel workers can exceed user or tenant expectations even when each action is individually cheap. Separate per-run and shared limits, account before execution, and return an honest partial outcome when further work is unaffordable.

### 3. Prerequisites

- Review Backtracking and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **reserve operation cost** step needs.

### 4. Internal Working

1. Define separate units for calls, tokens, currency, and elapsed time.
2. Choose a shared authority for reservation on concurrent paths.
3. Reserve a conservative amount before dispatch and decrement the remaining allowance.
4. Record actual usage with provider metadata when it becomes available.
5. Stop on exhaustion and return authorized partial work, without resetting a budget on retry.

**Calculation or invariant.** For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Plan and budget] --> B[Reserve operation cost]
    B --> C{Enough allowance?}
    C -->|Yes| D[Dispatch and reconcile]
    C -->|No| E[Return budget disposition]
```

The first node receives **plan and budget**. The **reserve operation cost** step evaluates the state and selects a branch. Consumers can distinguish **dispatch and reconcile** from **return budget disposition** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Fixed operation count | Spend one unit per dispatch. | Cheap and portable, but calls can vary widely in cost. |
| Weighted costs | Reserve conservative per-action units and reconcile actual usage. | More realistic if estimates and metadata are trustworthy. |
| Hierarchical budgets | Enforce request, user, and tenant caps together. | Useful at scale with shared concurrency controls. |

### 7. Real-World Example

A document assistant has five units. It spends two on retrieval and two on reranking, then declines a three-unit draft step and reports the work already scheduled.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `step_budgets.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    remaining = payload["budget"]
    if remaining < 0:
        raise ValueError("budget must be nonnegative")
    dispatched = []
    for action in payload["actions"]:
        cost = action["cost"]
        if cost < 0:
            raise ValueError("cost must be nonnegative")
        if cost > remaining:
            return {"status": "budget_exhausted", "dispatched": dispatched,
                    "remaining": remaining, "blocked": action["name"]}
        remaining -= cost
        dispatched.append(action["name"])
    return {"status": "scheduled", "dispatched": dispatched, "remaining": remaining}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `step_budgets.json`.

```json
{
  "budget": 5,
  "actions": [
    {
      "name": "retrieve",
      "cost": 2
    },
    {
      "name": "rerank",
      "cost": 2
    },
    {
      "name": "draft",
      "cost": 3
    }
  ]
}
```

```powershell
Get-Content -Raw step_budgets.json | .\.venv\Scripts\python.exe step_budgets.py
```

Expected result:

```json
{
  "status": "budget_exhausted",
  "dispatched": [
    "retrieve",
    "rerank"
  ],
  "remaining": 1,
  "blocked": "draft"
}
```

Each action reserves its synthetic cost before being added to the dispatched list. After the first two actions one unit remains, so draft is blocked. The list represents dispatch decisions rather than successful tool results.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `step_budgets_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from step_budgets import run


class Input(TypedDict):
    payload: dict


class Output(TypedDict):
    result: dict


class State(Input, Output):
    pass


def apply_lesson(state: State) -> Output:
    return {"result": run(state["payload"])}


if __name__ == "__main__":
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("apply_lesson", apply_lesson)
    graph.add_edge(START, "apply_lesson")
    graph.add_edge("apply_lesson", END)
    result = graph.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw step_budgets.json | .\.venv\Scripts\python.exe step_budgets_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Persistence | Store reservations, actual usage, and stable operation IDs. |
| Concurrency | Update shared counters atomically and reconcile interrupted runs. |
| Service design | Combine cost budgets with independent monotonic request deadlines. |
| Alerting | Track exhaustion rate and cost per accepted outcome, grouped by workload. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Each action reserves its synthetic cost before being added to the dispatched list.
2. After the first two actions one unit remains, so draft is blocked.
3. The list represents dispatch decisions rather than successful tool results.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Retry resets spending | Attempts exceed the original run cap. | Use one shared run ledger across attempts. |
| Parallel oversubscription | Concurrent calls both observe the same balance. | Reserve by transaction or conditional atomic update. |
| Estimator underrun | Actual use exceeds reserved allowance. | Use conservative upper bounds and enforce provider-side limits. |
| Unit mismatch | Counts are compared with currency. | Store explicit units and versioned rate configuration. |
| Missing completion claim | Incomplete output appears fully complete after exhaustion. | Return remaining artifacts with an explicit budget reason. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Each operation consumes a measured unit such as calls, estimated tokens, or cost. Reserve it under the applicable cap before dispatch. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Cheap and portable, but calls can vary widely in cost. **Security and maintainability.** Store reservations, actual usage, and stable operation IDs. As the workflow scales, compare this design with hierarchical budgets using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Fixed operation count | Cheap and portable, but calls can vary widely in cost. |
| Dynamic or distributed operation | Hierarchical budgets | Useful at scale with shared concurrency controls. |

### 15. Best Practices and Common Mistakes

- Choose a shared authority for reservation on concurrent paths.
- Record actual usage with provider metadata when it becomes available.
- Use conservative upper bounds and enforce provider-side limits.
- Return remaining artifacts with an explicit budget reason.
- Store reservations, actual usage, and stable operation IDs.
- Keep return budget disposition visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is step budgets?** A step budget puts a hard upper limit on how much work a run may dispatch.
2. **What is the input to the lab?** Plan and budget supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Dispatch and reconcile. The output schema should let a caller distinguish it from return budget disposition.
4. **What rule decides the main branch?** For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.
5. **How would you explain the idea with an analogy?** A prepaid transit card checks available fare before opening the gate.

#### Intermediate

1. **What should happen before applying this operation?** Define separate units for calls, tokens, currency, and elapsed time.
2. **Which state or observation should the next stage receive?** Reserve a conservative amount before dispatch and decrement the remaining allowance.
3. **How does the simpler implementation work?** Spend one unit per dispatch.
4. **When would you choose the second approach?** More realistic if estimates and metadata are trustworthy.
5. **How would you diagnose retry resets spending?** Attempts exceed the original run cap. Use one shared run ledger across attempts.

#### Advanced

1. **Why reserve before dispatch?** Concurrent work can otherwise spend capacity already committed elsewhere.
2. **What should happen to unused reservation?** Reconcile with authoritative usage under a defined refund policy.
3. **What is a soft cap?** A threshold that may trigger downgrade or warnings while a hard cap prevents further spending.
4. **How do retries affect budget?** Every dispatched attempt consumes the applicable units even if its end result is unusable.
5. **How can budgets harm users?** Uniform caps can disproportionately stop complex requests, so inspect results by cohort.

#### Scenario-based

1. **The happy path ends before enough allowance can be verified. What do you return?** Stop on exhaustion and return authorized partial work, without resetting a budget on retry. Keep the reason visible to callers.
2. **An incident shows parallel oversubscription. How do you recover?** Concurrent calls both observe the same balance. Reserve by transaction or conditional atomic update.
3. **The request shape is valid but the current release shows unit mismatch. What should you test?** Store explicit units and versioned rate configuration. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define separate units for calls, tokens, currency, and elapsed time. Choose a shared authority for reservation on concurrent paths. Keep the evaluated facts attached to each work item. Reserve a conservative amount before dispatch and decrement the remaining allowance. Record actual usage with provider metadata when it becomes available. Stop on exhaustion and return authorized partial work, without resetting a budget on retry.
2. **Upgrade the lab for a multi-tenant production deployment.** Store reservations, actual usage, and stable operation IDs. Update shared counters atomically and reconcile interrupted runs. Combine cost budgets with independent monotonic request deadlines. Track exhaustion rate and cost per accepted outcome, grouped by workload. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Each operation consumes a measured unit such as calls, estimated tokens, or cost. Reserve it under the applicable cap before dispatch. Choose a shared authority for reservation on concurrent paths.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Retry resets spending | Look for Attempts exceed the original run cap. | Use one shared run ledger across attempts. |
| Intermediate | Reproduce: Parallel oversubscription | Look for Concurrent calls both observe the same balance. | Reserve by transaction or conditional atomic update. |
| Advanced | Reproduce: Estimator underrun | Look for Actual use exceeds reserved allowance. | Use conservative upper bounds and enforce provider-side limits. |
| Debugging | Reproduce: Unit mismatch | Look for Counts are compared with currency. | Store explicit units and versioned rate configuration. |
| Production | Reproduce: Missing completion claim | Look for Incomplete output appears fully complete after exhaustion. | Return remaining artifacts with an explicit budget reason. |

**Solutions**

1. Build a fixture for this boundary. Use one shared run ledger across attempts. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Reserve by transaction or conditional atomic update. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use conservative upper bounds and enforce provider-side limits. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Store explicit units and versioned rate configuration. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Return remaining artifacts with an explicit budget reason. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A step budget puts a hard upper limit on how much work a run may dispatch.
- For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.
- What is step budgets? A step budget puts a hard upper limit on how much work a run may dispatch.
- What is the input to the lab? Plan and budget supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Dispatch and reconcile. The output schema should let a caller distinguish it from return budget disposition.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define separate units for calls, tokens, currency, and elapsed time → Choose a shared authority for reservation on concurrent paths → Reserve a conservative amount before dispatch and decrement the remaining allowance → Record actual usage with provider metadata when it becomes available → Stop on exhaustion and return authorized partial work, without resetting a budget on retry

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is step budgets?**
   - A. A step budget puts a hard upper limit on how much work a run may dispatch.
   - B. Plan and budget supply the facts the workflow evaluates.
   - C. For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.
   - D. Reserve a conservative amount before dispatch and decrement the remaining allowance.
2. **What is the input to the lab?**
   - A. Spend one unit per dispatch.
   - B. Plan and budget supply the facts the workflow evaluates.
   - C. Dispatch and reconcile. The output schema should let a caller distinguish it from return budget disposition.
   - D. A prepaid transit card checks available fare before opening the gate.
3. **What observable outcome indicates the normal path?**
   - A. Define separate units for calls, tokens, currency, and elapsed time.
   - B. More realistic if estimates and metadata are trustworthy.
   - C. Dispatch and reconcile. The output schema should let a caller distinguish it from return budget disposition.
   - D. For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.
4. **What rule decides the main branch?**
   - A. A prepaid transit card checks available fare before opening the gate.
   - B. Reserve a conservative amount before dispatch and decrement the remaining allowance.
   - C. Attempts exceed the original run cap. Use one shared run ledger across attempts.
   - D. For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.
5. **How would you explain the idea with an analogy?**
   - A. A prepaid transit card checks available fare before opening the gate.
   - B. Define separate units for calls, tokens, currency, and elapsed time.
   - C. Spend one unit per dispatch.
   - D. Concurrent work can otherwise spend capacity already committed elsewhere.
6. **What should happen before applying this operation?**
   - A. Reconcile with authoritative usage under a defined refund policy.
   - B. Define separate units for calls, tokens, currency, and elapsed time.
   - C. Reserve a conservative amount before dispatch and decrement the remaining allowance.
   - D. More realistic if estimates and metadata are trustworthy.
7. **Which state or observation should the next stage receive?**
   - A. Attempts exceed the original run cap. Use one shared run ledger across attempts.
   - B. A threshold that may trigger downgrade or warnings while a hard cap prevents further spending.
   - C. Reserve a conservative amount before dispatch and decrement the remaining allowance.
   - D. Spend one unit per dispatch.
8. **How does the simpler implementation work?**
   - A. More realistic if estimates and metadata are trustworthy.
   - B. Concurrent work can otherwise spend capacity already committed elsewhere.
   - C. Every dispatched attempt consumes the applicable units even if its end result is unusable.
   - D. Spend one unit per dispatch.
9. **When would you choose the second approach?**
   - A. More realistic if estimates and metadata are trustworthy.
   - B. Attempts exceed the original run cap. Use one shared run ledger across attempts.
   - C. Reconcile with authoritative usage under a defined refund policy.
   - D. Uniform caps can disproportionately stop complex requests, so inspect results by cohort.
10. **How would you diagnose retry resets spending?**
   - A. A step budget puts a hard upper limit on how much work a run may dispatch.
   - B. Attempts exceed the original run cap. Use one shared run ledger across attempts.
   - C. Concurrent work can otherwise spend capacity already committed elsewhere.
   - D. A threshold that may trigger downgrade or warnings while a hard cap prevents further spending.

#### Conceptual questions

1. Why reserve before dispatch?
2. What should happen to unused reservation?
3. What is a soft cap?
4. How do retries affect budget?
5. How can budgets harm users?

#### Scenario-based questions

1. The happy path ends before enough allowance can be verified. What do you return?
2. An incident shows parallel oversubscription. How do you recover?
3. The request shape is valid but the current release shows unit mismatch. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A step budget puts a hard upper limit on how much work a run may dispatch.
2. B. Plan and budget supply the facts the workflow evaluates.
3. C. Dispatch and reconcile. The output schema should let a caller distinguish it from return budget disposition.
4. D. For cap C and reserved total R, permit cost c only when c is nonnegative and R+c ≤ C. Reserve atomically in production.
5. A. A prepaid transit card checks available fare before opening the gate.
6. B. Define separate units for calls, tokens, currency, and elapsed time.
7. C. Reserve a conservative amount before dispatch and decrement the remaining allowance.
8. D. Spend one unit per dispatch.
9. A. More realistic if estimates and metadata are trustworthy.
10. B. Attempts exceed the original run cap. Use one shared run ledger across attempts.

**Conceptual**

1. Concurrent work can otherwise spend capacity already committed elsewhere.
2. Reconcile with authoritative usage under a defined refund policy.
3. A threshold that may trigger downgrade or warnings while a hard cap prevents further spending.
4. Every dispatched attempt consumes the applicable units even if its end result is unusable.
5. Uniform caps can disproportionately stop complex requests, so inspect results by cohort.

**Scenario-based**

1. Stop on exhaustion and return authorized partial work, without resetting a budget on retry. Keep the reason visible to callers.
2. Concurrent calls both observe the same balance. Reserve by transaction or conditional atomic update.
3. Store explicit units and versioned rate configuration. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state transitions and conditional execution. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare evaluator and planner patterns. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- See how retries amplify resource consumption. [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).

---

## 2.7 Stop Rules

### 1. Introduction

A stop rule is a scheduler decision to end or pause execution under specified conditions.

Stop rules assign precedence to terminal evidence, cancellation, deadlines, lack of progress, scope violations, and resource limits.

**Analogy.** A dispatcher stops sending couriers when all parcels have receipts, a cancellation arrives, or the road closes.

> 💡 **In Hinglish**
> Stop ka reason explicit rakho. Success aur incomplete result ko alag status do.

### 2. Why Is It Required?

Done Conditions explained the evidence of completion. A planning loop also needs signals that terminate or suspend execution before success. Without them it can keep spending time on repeated actions, continue after cancellation, or schedule work that cannot finish before the deadline.

### 3. Prerequisites

- Review Step Budgets and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **apply ordered stop policy** step needs.

### 4. Internal Working

1. List terminal outcomes and distinguish a paused state with an authorized resume event.
2. Decide precedence for cancellation, violations, success, deadline, exhaustion, and stalls.
3. Check prior to dispatch and when each observation arrives.
4. Use monotonic time for elapsed deadlines, and ensure in-flight effects are reconciled.
5. Persist the chosen reason and prevent new dispatch after the terminal decision.

**Calculation or invariant.** Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Evidence and run signals] --> B[Apply ordered stop policy]
    B --> C{Continue safely?}
    C -->|Yes| D[Dispatch next eligible step]
    C -->|No| E[Persist stop or pause reason]
```

The first node receives **evidence and run signals**. The **apply ordered stop policy** step evaluates the state and selects a branch. Consumers can distinguish **dispatch next eligible step** from **persist stop or pause reason** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Rule hierarchy | Apply ordered guards to observable state. | Reproducible and easy to test, but precedence requires agreement. |
| Runtime limits | Set graph recursion, timeout, and queue limits as protective bounds. | Prevents runaway use even if business completion rules fail. |
| Human wait | Suspend a run pending approval or missing information. | Useful when waiting has value and a genuine resume path exists. |

### 7. Real-World Example

A synthetic retrieval loop simultaneously reaches zero remaining calls and completes all required evidence. The success rule wins over budget exhaustion in this fixture. A cancellation before committing a final result would win over success.

Apply the same planning pattern to support triage, banking research with read-only evidence, enterprise retrieval, tender requirement extraction, and commerce follow-up. Use typed states and limit the action set for the specific domain.

### 8. Implementation From Scratch

💻 Save as `stop_rules.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    if payload.get("terminal"):
        return {"decision": payload["terminal"]}
    if payload.get("scope_violation"):
        return {"decision": "blocked"}
    if payload.get("cancelled"):
        return {"decision": "cancelled"}
    if payload.get("complete"):
        return {"decision": "completed"}
    if payload["seconds_left"] <= 0:
        return {"decision": "deadline_exceeded"}
    if payload.get("waiting"):
        return {"decision": "paused"}
    if payload["steps_left"] <= 0:
        return {"decision": "budget_exhausted"}
    if payload.get("stalled"):
        return {"decision": "no_progress"}
    return {"decision": "continue"}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `stop_rules.json`.

```json
{
  "complete": true,
  "seconds_left": 1,
  "steps_left": 0
}
```

```powershell
Get-Content -Raw stop_rules.json | .\.venv\Scripts\python.exe stop_rules.py
```

Expected result:

```json
{
  "decision": "completed"
}
```

The policy checks existing terminal state and blocking signals before evaluating new completion. Verified completion is true, so the decision is completed even with zero remaining steps. In a real service, compute the flags from trusted runtime facts rather than a client payload.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `stop_rules_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from stop_rules import run


class Input(TypedDict):
    payload: dict


class Output(TypedDict):
    result: dict


class State(Input, Output):
    pass


def apply_lesson(state: State) -> Output:
    return {"result": run(state["payload"])}


if __name__ == "__main__":
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("apply_lesson", apply_lesson)
    graph.add_edge(START, "apply_lesson")
    graph.add_edge("apply_lesson", END)
    result = graph.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw stop_rules.json | .\.venv\Scripts\python.exe stop_rules_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Runtime | Apply business guards and runtime recursion or timeout protections independently. |
| State | Persist terminal state before scheduling completion events. |
| In-flight work | Cancel cooperative calls where possible and reconcile unknown effects. |
| Metrics | Track stop reason distribution, unfinished result quality, and recovery outcomes. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The policy checks existing terminal state and blocking signals before evaluating new completion.
2. Verified completion is true, so the decision is completed even with zero remaining steps.
3. In a real service, compute the flags from trusted runtime facts rather than a client payload.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Committed outcome treated as cancelled | Retry changes an existing successful terminal state. | Load persisted state first and reject stale transitions. |
| No-progress loop | Evidence count stays unchanged while calls rise. | Detect repeated signatures or unchanged useful evidence. |
| Deadline drift | Wall-clock jumps modify an elapsed timeout. | Use a monotonic timer and persist appropriate deadline context. |
| Duplicate resume | Same approval schedules work twice. | Deduplicate events and guard the transition with an expected state version. |
| Missing reason | Metrics combine budget stops and successful finish. | Record status and reason separately with typed codes. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Stop rules assign precedence to terminal evidence, cancellation, deadlines, lack of progress, scope violations, and resource limits. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Reproducible and easy to test, but precedence requires agreement. **Security and maintainability.** Apply business guards and runtime recursion or timeout protections independently. As the workflow scales, compare this design with human wait using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Rule hierarchy | Reproducible and easy to test, but precedence requires agreement. |
| Dynamic or distributed operation | Human wait | Useful when waiting has value and a genuine resume path exists. |

### 15. Best Practices and Common Mistakes

- Decide precedence for cancellation, violations, success, deadline, exhaustion, and stalls.
- Use monotonic time for elapsed deadlines, and ensure in-flight effects are reconciled.
- Use a monotonic timer and persist appropriate deadline context.
- Record status and reason separately with typed codes.
- Apply business guards and runtime recursion or timeout protections independently.
- Keep persist stop or pause reason visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is stop rules?** A stop rule is a scheduler decision to end or pause execution under specified conditions.
2. **What is the input to the lab?** Evidence and run signals supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Dispatch next eligible step. The output schema should let a caller distinguish it from persist stop or pause reason.
4. **What rule decides the main branch?** Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.
5. **How would you explain the idea with an analogy?** A dispatcher stops sending couriers when all parcels have receipts, a cancellation arrives, or the road closes.

#### Intermediate

1. **What should happen before applying this operation?** List terminal outcomes and distinguish a paused state with an authorized resume event.
2. **Which state or observation should the next stage receive?** Check prior to dispatch and when each observation arrives.
3. **How does the simpler implementation work?** Apply ordered guards to observable state.
4. **When would you choose the second approach?** Prevents runaway use even if business completion rules fail.
5. **How would you diagnose committed outcome treated as cancelled?** Retry changes an existing successful terminal state. Load persisted state first and reject stale transitions.

#### Advanced

1. **How do stop rules differ from success criteria?** Stop rules direct scheduler behavior. Success criteria assess outcomes and quality.
2. **What is a progress signal?** An observable state change that advances the required goal, such as a newly verified fact.
3. **What should a retry inherit?** Deadline, remaining quotas, and already confirmed effects for the same run.
4. **Why distinguish pause from terminal?** A paused run has an authorized continuation event and retained state.
5. **When is cancellation not immediate?** A dispatched effect may commit independently and must be reconciled before making a claim.

#### Scenario-based

1. **The happy path ends before continue safely can be verified. What do you return?** Persist the chosen reason and prevent new dispatch after the terminal decision. Keep the reason visible to callers.
2. **An incident shows no-progress loop. How do you recover?** Evidence count stays unchanged while calls rise. Detect repeated signatures or unchanged useful evidence.
3. **The request shape is valid but the current release shows duplicate resume. What should you test?** Deduplicate events and guard the transition with an expected state version. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** List terminal outcomes and distinguish a paused state with an authorized resume event. Decide precedence for cancellation, violations, success, deadline, exhaustion, and stalls. Keep the evaluated facts attached to each work item. Check prior to dispatch and when each observation arrives. Use monotonic time for elapsed deadlines, and ensure in-flight effects are reconciled. Persist the chosen reason and prevent new dispatch after the terminal decision.
2. **Upgrade the lab for a multi-tenant production deployment.** Apply business guards and runtime recursion or timeout protections independently. Persist terminal state before scheduling completion events. Cancel cooperative calls where possible and reconcile unknown effects. Track stop reason distribution, unfinished result quality, and recovery outcomes. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Stop rules assign precedence to terminal evidence, cancellation, deadlines, lack of progress, scope violations, and resource limits. Decide precedence for cancellation, violations, success, deadline, exhaustion, and stalls.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Committed outcome treated as cancelled | Look for Retry changes an existing successful terminal state. | Load persisted state first and reject stale transitions. |
| Intermediate | Reproduce: No-progress loop | Look for Evidence count stays unchanged while calls rise. | Detect repeated signatures or unchanged useful evidence. |
| Advanced | Reproduce: Deadline drift | Look for Wall-clock jumps modify an elapsed timeout. | Use a monotonic timer and persist appropriate deadline context. |
| Debugging | Reproduce: Duplicate resume | Look for Same approval schedules work twice. | Deduplicate events and guard the transition with an expected state version. |
| Production | Reproduce: Missing reason | Look for Metrics combine budget stops and successful finish. | Record status and reason separately with typed codes. |

**Solutions**

1. Build a fixture for this boundary. Load persisted state first and reject stale transitions. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Detect repeated signatures or unchanged useful evidence. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use a monotonic timer and persist appropriate deadline context. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Deduplicate events and guard the transition with an expected state version. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Record status and reason separately with typed codes. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A stop rule is a scheduler decision to end or pause execution under specified conditions.
- Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.
- What is stop rules? A stop rule is a scheduler decision to end or pause execution under specified conditions.
- What is the input to the lab? Evidence and run signals supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Dispatch next eligible step. The output schema should let a caller distinguish it from persist stop or pause reason.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: List terminal outcomes and distinguish a paused state with an authorized resume event → Decide precedence for cancellation, violations, success, deadline, exhaustion, and stalls → Check prior to dispatch and when each observation arrives → Use monotonic time for elapsed deadlines, and ensure in-flight effects are reconciled → Persist the chosen reason and prevent new dispatch after the terminal decision

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is stop rules?**
   - A. A stop rule is a scheduler decision to end or pause execution under specified conditions.
   - B. Evidence and run signals supply the facts the workflow evaluates.
   - C. Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.
   - D. Check prior to dispatch and when each observation arrives.
2. **What is the input to the lab?**
   - A. Apply ordered guards to observable state.
   - B. Evidence and run signals supply the facts the workflow evaluates.
   - C. Dispatch next eligible step. The output schema should let a caller distinguish it from persist stop or pause reason.
   - D. A dispatcher stops sending couriers when all parcels have receipts, a cancellation arrives, or the road closes.
3. **What observable outcome indicates the normal path?**
   - A. List terminal outcomes and distinguish a paused state with an authorized resume event.
   - B. Prevents runaway use even if business completion rules fail.
   - C. Dispatch next eligible step. The output schema should let a caller distinguish it from persist stop or pause reason.
   - D. Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.
4. **What rule decides the main branch?**
   - A. A dispatcher stops sending couriers when all parcels have receipts, a cancellation arrives, or the road closes.
   - B. Check prior to dispatch and when each observation arrives.
   - C. Retry changes an existing successful terminal state. Load persisted state first and reject stale transitions.
   - D. Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.
5. **How would you explain the idea with an analogy?**
   - A. A dispatcher stops sending couriers when all parcels have receipts, a cancellation arrives, or the road closes.
   - B. List terminal outcomes and distinguish a paused state with an authorized resume event.
   - C. Apply ordered guards to observable state.
   - D. Stop rules direct scheduler behavior. Success criteria assess outcomes and quality.
6. **What should happen before applying this operation?**
   - A. An observable state change that advances the required goal, such as a newly verified fact.
   - B. List terminal outcomes and distinguish a paused state with an authorized resume event.
   - C. Check prior to dispatch and when each observation arrives.
   - D. Prevents runaway use even if business completion rules fail.
7. **Which state or observation should the next stage receive?**
   - A. Retry changes an existing successful terminal state. Load persisted state first and reject stale transitions.
   - B. Deadline, remaining quotas, and already confirmed effects for the same run.
   - C. Check prior to dispatch and when each observation arrives.
   - D. Apply ordered guards to observable state.
8. **How does the simpler implementation work?**
   - A. Prevents runaway use even if business completion rules fail.
   - B. Stop rules direct scheduler behavior. Success criteria assess outcomes and quality.
   - C. A paused run has an authorized continuation event and retained state.
   - D. Apply ordered guards to observable state.
9. **When would you choose the second approach?**
   - A. Prevents runaway use even if business completion rules fail.
   - B. Retry changes an existing successful terminal state. Load persisted state first and reject stale transitions.
   - C. An observable state change that advances the required goal, such as a newly verified fact.
   - D. A dispatched effect may commit independently and must be reconciled before making a claim.
10. **How would you diagnose committed outcome treated as cancelled?**
   - A. A stop rule is a scheduler decision to end or pause execution under specified conditions.
   - B. Retry changes an existing successful terminal state. Load persisted state first and reject stale transitions.
   - C. Stop rules direct scheduler behavior. Success criteria assess outcomes and quality.
   - D. Deadline, remaining quotas, and already confirmed effects for the same run.

#### Conceptual questions

1. How do stop rules differ from success criteria?
2. What is a progress signal?
3. What should a retry inherit?
4. Why distinguish pause from terminal?
5. When is cancellation not immediate?

#### Scenario-based questions

1. The happy path ends before continue safely can be verified. What do you return?
2. An incident shows no-progress loop. How do you recover?
3. The request shape is valid but the current release shows duplicate resume. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A stop rule is a scheduler decision to end or pause execution under specified conditions.
2. B. Evidence and run signals supply the facts the workflow evaluates.
3. C. Dispatch next eligible step. The output schema should let a caller distinguish it from persist stop or pause reason.
4. D. Stop precedence is a versioned policy. Test all pairs of overlapping high-impact signals at the same decision boundary.
5. A. A dispatcher stops sending couriers when all parcels have receipts, a cancellation arrives, or the road closes.
6. B. List terminal outcomes and distinguish a paused state with an authorized resume event.
7. C. Check prior to dispatch and when each observation arrives.
8. D. Apply ordered guards to observable state.
9. A. Prevents runaway use even if business completion rules fail.
10. B. Retry changes an existing successful terminal state. Load persisted state first and reject stale transitions.

**Conceptual**

1. Stop rules direct scheduler behavior. Success criteria assess outcomes and quality.
2. An observable state change that advances the required goal, such as a newly verified fact.
3. Deadline, remaining quotas, and already confirmed effects for the same run.
4. A paused run has an authorized continuation event and retained state.
5. A dispatched effect may commit independently and must be reconciled before making a claim.

**Scenario-based**

1. Persist the chosen reason and prevent new dispatch after the terminal decision. Keep the reason visible to callers.
2. Evidence count stays unchanged while calls rise. Detect repeated signatures or unchanged useful evidence.
3. Deduplicate events and guard the transition with an expected state version. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state transitions and conditional execution. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare evaluator and planner patterns. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Study durable pause and authorized resume. [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts).

## Module 2 Review and Mini-Project

### Consolidated revision sheet

| Topic | Engineering decision | Test signal |
| --- | --- | --- |
| Task Breakdown | What can run independently, and what output unblocks a successor? | Missing dependencies and cycles fail validation. |
| ReAct | Which observation can change the next authorized action? | The loop reacts to ambiguity and stops on insufficient progress. |
| Plan and Execute | What is checked on each step of a versioned plan? | A stale precondition requests replanning. |
| Reflection | What evidence supports revision? | Unsupported claims fail checks and verified facts survive revision. |
| Backtracking | What logical state can be abandoned? | A dead-end choice does not contaminate the next branch. |
| Step Budgets | What gets reserved before dispatch? | The last affordable operation executes and the next is blocked. |
| Stop Rules | How are simultaneous stop signals resolved? | Complete, cancelled, paused, and incomplete states remain distinct. |

### Mini-project · Bounded synthetic document research

Take two fictional tender excerpts with one contradictory field. Split the work into read A, read B, extract, compare, and validate. Use a static dependency graph for required steps. Model one optional observation-driven read when the extracted field is ambiguous. Score the resulting evidence, allow one revision, use a shared budget, and produce a typed result when sources conflict.

```mermaid
flowchart LR
    P[Validate task graph] --> A[Read source A]
    P --> B[Read source B]
    A --> C[Compare verified fields]
    B --> C
    C --> Q{Evidence adequate?}
    Q -->|Yes| R[Complete]
    Q -->|No and budget remains| E[Read one permitted clarifying source]
    E --> C
    Q -->|Unresolved| I[Return incomplete with evidence]
```

```text
planning-lab/
  research.py
  task_breakdown.py
  react_loops.py
  plan_execute.py
  reflection.py
  backtracking.py
  step_budgets.py
  stop_rules.py
  fixtures/
    source_a.json
    source_b.json
```

Add `research.py` as the entry point and reuse the chapter policies or adapt their input shape with small adapters. No migration is needed for the local exercises. A durable deployment would add a run record and budget reservations tied to immutable source revisions. Test a clean plan, a cycle, repeated search observations, a conflict, budget exhaustion, and a last-step success. Graph state should make the stop reason visible.

### Module assessment

1. Design a dependency graph for comparing two documents and explain which tasks can run in parallel.
2. Explain when ReAct is preferable to a fixed search workflow and how to keep it bounded.
3. Draw the transition after a stale execution prerequisite. Which artifacts can be reused?
4. Distinguish reflection, backtracking, and external compensation.
5. Define precedence when the final authorized call supplies complete evidence and the budget reaches zero.

<details>
<summary>Assessment guide</summary>

1. Ingest and extract each input independently. Compare only after both validated artifact references exist.
2. Use adaptive search if earlier observations materially affect the useful next action. Keep an allowlist, shared deadline, action budget, and no-progress condition.
3. Stop affected steps and revalidate. Preserve outputs only when their assumptions and source versions remain compatible.
4. Reflection evaluates and revises a candidate. Backtracking abandons a logical branch. Compensation is a new authorized side effect used to mitigate a prior committed one.
5. When no higher priority blocker exists, valid completion can win over budget exhaustion. Exhaustion prevents additional work.

</details>
