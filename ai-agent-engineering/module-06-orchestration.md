# Module 6 — Orchestration

[Course roadmap and tracker](README.md)

**Orchestration** coordinates steps, dependencies, ownership, state, and recovery. Module 2 designed bounded plans. Module 4 covered memory. Module 5 assembled evidence and prompts. This module composes those ideas into a running system with explicit controls over which worker acts, how steps communicate, and how a run recovers.

| Architecture | Control | Use when |
| --- | --- | --- |
| Workflow | Code selects steps and legal transitions. Nodes can still use a model. | Tasks and failure routes are known and can be tested. |
| Single agent | One model-driven controller selects among authorized actions under runtime limits. | Observations materially change the next useful action. |
| Supervisor with workers | A lead controller delegates bounded tasks and owns final output. | Specialization, separate permissions, or concurrent work have measured value. |
| Hierarchical agents | Supervisors delegate subplans to other supervisors and workers. | Domains have natural boundaries and each tier can enforce its own deadlines and authority. |
| Decentralized agents | Peers coordinate through contracts, events, or leases with shared invariants. | Teams operate independently and can resolve duplicates, conflicts, and ownership across boundaries. |

The labs use fictional workshops, support queues, and service requests. Their agents are deterministic stand-ins so readers can verify control flow without model credentials. A local Agent2Agent exchange and an eager Celery lab demonstrate real interfaces with no external service.

---

## 6.1 Workflows

### 1. Introduction

A workflow defines how a task moves through known steps and outcomes.

A workflow is a versioned state machine or dependency graph where application logic controls nodes, transitions, validation, and failure paths. Individual nodes can call a model without delegating overall control.

**Analogy.** A print shop checks the submitted file, prepares the print job, and issues a receipt. A bad file goes to an error queue before printing.

> 💡 **In Hinglish**
> Workflow mein execution ka path code define karta hai. Model ek step mein help kar sakta hai.

### 2. Why Is It Required?

A fictional workshop receives equipment requests. Operators need to know whether validation happened before assigning a review queue. A free-running controller may repeat or skip a step. Fixed transitions make those obligations testable while still allowing model-based interpretation inside the intake step.

### 3. Prerequisites

- Review Context Engineering and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **normalize then validate** step needs.

### 4. Internal Working

1. Identify input and output contracts, required phases, and the owner of each side effect.
2. Model each phase as a node that produces explicit state updates.
3. Use sequences for mandatory stages and branch only when state and policy require it.
4. Define terminal states and stop scheduling downstream work when a precondition fails.
5. Version the graph, record transition evidence, and test both permitted paths and blocked nodes.

**Calculation or invariant.** A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Fictional request] --> B[Normalize then validate]
    B --> C{Request satisfies contract?}
    C -->|Yes| D[Build planned review artifact]
    C -->|No| E[End with typed rejection]
```

The first node receives **fictional request**. The **normalize then validate** step evaluates the state and selects a branch. Consumers can distinguish **build planned review artifact** from **end with typed rejection** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Linear workflow | Always execute a predetermined node sequence. | Best when operations and dependencies are stable. |
| Conditional graph | Select edges using typed outcomes and policy. | Handles known variants with predictable evaluation and recovery. |
| Agent-controlled loop | Let a bounded controller choose tools based on observations. | Use when flexibility materially improves outcomes. It adds evaluation and authority costs. |

### 7. Real-World Example

A fictional workshop requests a lamp. Normalization converts surrounding spaces and case, validation recognizes an approved inventory item, and the final node creates a review-only artifact. A request for an unsupported item stops before the artifact node.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `workflows.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
ALLOWED = {"lamp", "tripod"}


def normalize(value):
    return value.strip().casefold()


def validate(item):
    return item in ALLOWED


def result(item, valid):
    if not valid:
        return {"status": "rejected", "reason": "unsupported_equipment"}
    return {"status": "review_ready", "item": item, "queue": "equipment-desk"}


def run(payload):
    item = normalize(payload["item"])
    return result(item, validate(item))

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `workflows.json`.

```json
{
  "item": " Lamp "
}
```

```powershell
Get-Content -Raw workflows.json | .\.venv\Scripts\python.exe workflows.py
```

Expected result:

```json
{
  "status": "review_ready",
  "item": "lamp",
  "queue": "equipment-desk"
}
```

Normalize the proposed item before applying the fixed inventory rule. Validation accepts lamp. The result is a review artifact that an authorized staff process can consume. The lab neither reserves inventory nor sends an external event.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` to expose three sequential phases and inspect their state. Save as `workflows_graph.py`. This graph has a result node for both accepted and rejected dispositions. An effectful worker would require a distinct edge reachable only after validation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph

from workflows import normalize, result, validate


class State(TypedDict, total=False):
    item: str
    normalized: str
    valid: bool
    outcome: dict


def clean(state: State) -> dict:
    return {"normalized": normalize(state["item"])}


def check(state: State) -> dict:
    return {"valid": validate(state["normalized"])}


def finish(state: State) -> dict:
    return {"outcome": result(state["normalized"], state["valid"])}


if __name__ == "__main__":
    builder = StateGraph(State)
    for name, node in (("clean", clean), ("check", check), ("finish", finish)):
        builder.add_node(name, node)
    path = (START, "clean", "check", "finish", END)
    for left, right in zip(path, path[1:]):
        builder.add_edge(left, right)
    final = builder.compile().invoke(json.load(sys.stdin))
    print(json.dumps(final["outcome"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw workflows.json | .\.venv\Scripts\python.exe workflows_graph.py
```

The expected result matches Section 8. Try a fixture with an unsupported item and verify it yields the rejected result.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| State design | Maintain a small typed state with validated input, artifact references, reason, and policy version. |
| API | Choose synchronous handling for short deterministic work and queued status for work beyond request deadlines. |
| Events | Record transition, correlation ID, run version, and authorized side effect result. |
| Deployment | Regression-test terminal outcomes, version breaking changes, and preserve replay on existing runs. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Normalize the proposed item before applying the fixed inventory rule.
2. Validation accepts lamp.
3. The result is a review artifact that an authorized staff process can consume.
4. The lab neither reserves inventory nor sends an external event.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Validation skipped | An unknown item gets a review artifact. | Enforce a gate at the actual dispatch transition and test rejected inputs. |
| Repeated side effect | A replay sends two notifications. | Separate deterministic steps from effects and use persisted idempotency keys. |
| Hidden branch | A model string sends execution to an unknown node. | Map outputs to an explicit validated set of transitions. |
| Impossible phase | A task reaches a stage with missing input state. | Make state contracts explicit and run transition tests for all terminal paths. |
| Schema migration failure | Older active runs cannot reach the next node after deploy. | Record workflow versions and maintain a compatible resume or migration path. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A workflow is a versioned state machine or dependency graph where application logic controls nodes, transitions, validation, and failure paths. Individual nodes can call a model without delegating overall control. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Best when operations and dependencies are stable. **Security and maintainability.** Maintain a small typed state with validated input, artifact references, reason, and policy version. As the workflow scales, compare this design with agent-controlled loop using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Linear workflow | Best when operations and dependencies are stable. |
| Dynamic or distributed operation | Agent-controlled loop | Use when flexibility materially improves outcomes. It adds evaluation and authority costs. |

### 15. Best Practices and Common Mistakes

- Model each phase as a node that produces explicit state updates.
- Define terminal states and stop scheduling downstream work when a precondition fails.
- Map outputs to an explicit validated set of transitions.
- Record workflow versions and maintain a compatible resume or migration path.
- Maintain a small typed state with validated input, artifact references, reason, and policy version.
- Keep end with typed rejection visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is workflows?** A workflow defines how a task moves through known steps and outcomes.
2. **What is the input to the lab?** Fictional request supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Build planned review artifact. The output schema should let a caller distinguish it from end with typed rejection.
4. **What rule decides the main branch?** A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.
5. **How would you explain the idea with an analogy?** A print shop checks the submitted file, prepares the print job, and issues a receipt. A bad file goes to an error queue before printing.

#### Intermediate

1. **What should happen before applying this operation?** Identify input and output contracts, required phases, and the owner of each side effect.
2. **Which state or observation should the next stage receive?** Use sequences for mandatory stages and branch only when state and policy require it.
3. **How does the simpler implementation work?** Always execute a predetermined node sequence.
4. **When would you choose the second approach?** Handles known variants with predictable evaluation and recovery.
5. **How would you diagnose validation skipped?** An unknown item gets a review artifact. Enforce a gate at the actual dispatch transition and test rejected inputs.

#### Advanced

1. **Why can a deterministic workflow contain a model call?** The model contributes a bounded node result while application logic controls transitions.
2. **How is a dependency graph different from a finite state machine?** A dependency graph emphasizes prerequisite relationships, while a finite state machine describes legal state transitions and can include loops.
3. **What signals justify moving to an agent?** A fixed path fails representative cases that need adaptive tool choice, and a bounded agent improves measured results.
4. **What makes an effect retry-safe?** Replays converge under stable idempotency and authoritative confirmation.
5. **What is a tail-latency issue in a sequential workflow?** Serial phase durations add together and a slow dependency can dominate the whole route.

#### Scenario-based

1. **The happy path ends before request satisfies contract can be verified. What do you return?** Version the graph, record transition evidence, and test both permitted paths and blocked nodes. Keep the reason visible to callers.
2. **An incident shows repeated side effect. How do you recover?** A replay sends two notifications. Separate deterministic steps from effects and use persisted idempotency keys.
3. **The request shape is valid but the current release shows impossible phase. What should you test?** Make state contracts explicit and run transition tests for all terminal paths. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Identify input and output contracts, required phases, and the owner of each side effect. Model each phase as a node that produces explicit state updates. Keep the evaluated facts attached to each work item. Use sequences for mandatory stages and branch only when state and policy require it. Define terminal states and stop scheduling downstream work when a precondition fails. Version the graph, record transition evidence, and test both permitted paths and blocked nodes.
2. **Upgrade the lab for a multi-tenant production deployment.** Maintain a small typed state with validated input, artifact references, reason, and policy version. Choose synchronous handling for short deterministic work and queued status for work beyond request deadlines. Record transition, correlation ID, run version, and authorized side effect result. Regression-test terminal outcomes, version breaking changes, and preserve replay on existing runs. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A workflow is a versioned state machine or dependency graph where application logic controls nodes, transitions, validation, and failure paths. Individual nodes can call a model without delegating overall control. Model each phase as a node that produces explicit state updates.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Validation skipped | Look for An unknown item gets a review artifact. | Enforce a gate at the actual dispatch transition and test rejected inputs. |
| Intermediate | Reproduce: Repeated side effect | Look for A replay sends two notifications. | Separate deterministic steps from effects and use persisted idempotency keys. |
| Advanced | Reproduce: Hidden branch | Look for A model string sends execution to an unknown node. | Map outputs to an explicit validated set of transitions. |
| Debugging | Reproduce: Impossible phase | Look for A task reaches a stage with missing input state. | Make state contracts explicit and run transition tests for all terminal paths. |
| Production | Reproduce: Schema migration failure | Look for Older active runs cannot reach the next node after deploy. | Record workflow versions and maintain a compatible resume or migration path. |

**Solutions**

1. Build a fixture for this boundary. Enforce a gate at the actual dispatch transition and test rejected inputs. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Separate deterministic steps from effects and use persisted idempotency keys. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Map outputs to an explicit validated set of transitions. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Make state contracts explicit and run transition tests for all terminal paths. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Record workflow versions and maintain a compatible resume or migration path. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A workflow defines how a task moves through known steps and outcomes.
- A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.
- What is workflows? A workflow defines how a task moves through known steps and outcomes.
- What is the input to the lab? Fictional request supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Build planned review artifact. The output schema should let a caller distinguish it from end with typed rejection.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Identify input and output contracts, required phases, and the owner of each side effect → Model each phase as a node that produces explicit state updates → Use sequences for mandatory stages and branch only when state and policy require it → Define terminal states and stop scheduling downstream work when a precondition fails → Version the graph, record transition evidence, and test both permitted paths and blocked nodes

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is workflows?**
   - A. A workflow defines how a task moves through known steps and outcomes.
   - B. Fictional request supply the facts the workflow evaluates.
   - C. A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.
   - D. Use sequences for mandatory stages and branch only when state and policy require it.
2. **What is the input to the lab?**
   - A. Always execute a predetermined node sequence.
   - B. Fictional request supply the facts the workflow evaluates.
   - C. Build planned review artifact. The output schema should let a caller distinguish it from end with typed rejection.
   - D. A print shop checks the submitted file, prepares the print job, and issues a receipt. A bad file goes to an error queue before printing.
3. **What observable outcome indicates the normal path?**
   - A. Identify input and output contracts, required phases, and the owner of each side effect.
   - B. Handles known variants with predictable evaluation and recovery.
   - C. Build planned review artifact. The output schema should let a caller distinguish it from end with typed rejection.
   - D. A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.
4. **What rule decides the main branch?**
   - A. A print shop checks the submitted file, prepares the print job, and issues a receipt. A bad file goes to an error queue before printing.
   - B. Use sequences for mandatory stages and branch only when state and policy require it.
   - C. An unknown item gets a review artifact. Enforce a gate at the actual dispatch transition and test rejected inputs.
   - D. A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.
5. **How would you explain the idea with an analogy?**
   - A. A print shop checks the submitted file, prepares the print job, and issues a receipt. A bad file goes to an error queue before printing.
   - B. Identify input and output contracts, required phases, and the owner of each side effect.
   - C. Always execute a predetermined node sequence.
   - D. The model contributes a bounded node result while application logic controls transitions.
6. **What should happen before applying this operation?**
   - A. A dependency graph emphasizes prerequisite relationships, while a finite state machine describes legal state transitions and can include loops.
   - B. Identify input and output contracts, required phases, and the owner of each side effect.
   - C. Use sequences for mandatory stages and branch only when state and policy require it.
   - D. Handles known variants with predictable evaluation and recovery.
7. **Which state or observation should the next stage receive?**
   - A. An unknown item gets a review artifact. Enforce a gate at the actual dispatch transition and test rejected inputs.
   - B. A fixed path fails representative cases that need adaptive tool choice, and a bounded agent improves measured results.
   - C. Use sequences for mandatory stages and branch only when state and policy require it.
   - D. Always execute a predetermined node sequence.
8. **How does the simpler implementation work?**
   - A. Handles known variants with predictable evaluation and recovery.
   - B. The model contributes a bounded node result while application logic controls transitions.
   - C. Replays converge under stable idempotency and authoritative confirmation.
   - D. Always execute a predetermined node sequence.
9. **When would you choose the second approach?**
   - A. Handles known variants with predictable evaluation and recovery.
   - B. An unknown item gets a review artifact. Enforce a gate at the actual dispatch transition and test rejected inputs.
   - C. A dependency graph emphasizes prerequisite relationships, while a finite state machine describes legal state transitions and can include loops.
   - D. Serial phase durations add together and a slow dependency can dominate the whole route.
10. **How would you diagnose validation skipped?**
   - A. A workflow defines how a task moves through known steps and outcomes.
   - B. An unknown item gets a review artifact. Enforce a gate at the actual dispatch transition and test rejected inputs.
   - C. The model contributes a bounded node result while application logic controls transitions.
   - D. A fixed path fails representative cases that need adaptive tool choice, and a bounded agent improves measured results.

#### Conceptual questions

1. Why can a deterministic workflow contain a model call?
2. How is a dependency graph different from a finite state machine?
3. What signals justify moving to an agent?
4. What makes an effect retry-safe?
5. What is a tail-latency issue in a sequential workflow?

#### Scenario-based questions

1. The happy path ends before request satisfies contract can be verified. What do you return?
2. An incident shows repeated side effect. How do you recover?
3. The request shape is valid but the current release shows impossible phase. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A workflow defines how a task moves through known steps and outcomes.
2. B. Fictional request supply the facts the workflow evaluates.
3. C. Build planned review artifact. The output schema should let a caller distinguish it from end with typed rejection.
4. D. A step may execute only if all mandatory predecessor outcomes allow it and its current preconditions are satisfied. Reaching a graph endpoint does not imply business success.
5. A. A print shop checks the submitted file, prepares the print job, and issues a receipt. A bad file goes to an error queue before printing.
6. B. Identify input and output contracts, required phases, and the owner of each side effect.
7. C. Use sequences for mandatory stages and branch only when state and policy require it.
8. D. Always execute a predetermined node sequence.
9. A. Handles known variants with predictable evaluation and recovery.
10. B. An unknown item gets a review artifact. Enforce a gate at the actual dispatch transition and test rejected inputs.

**Conceptual**

1. The model contributes a bounded node result while application logic controls transitions.
2. A dependency graph emphasizes prerequisite relationships, while a finite state machine describes legal state transitions and can include loops.
3. A fixed path fails representative cases that need adaptive tool choice, and a bounded agent improves measured results.
4. Replays converge under stable idempotency and authoritative confirmation.
5. Serial phase durations add together and a slow dependency can dominate the whole route.

**Scenario-based**

1. Version the graph, record transition evidence, and test both permitted paths and blocked nodes. Keep the reason visible to callers.
2. A replay sends two notifications. Separate deterministic steps from effects and use persisted idempotency keys.
3. Make state contracts explicit and run transition tests for all terminal paths. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state channels and legal graph transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare fixed, conditional, and adaptive architectures. [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents).
- Study the trade-off between tested workflows and autonomous action. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).

---

## 6.2 Routers

### 1. Introduction

A router selects the next eligible handler for a request or state.

Routing maps typed signals and operational policy to a known branch, with explicit destinations for ambiguous, unauthorized, or unsupported cases.

**Analogy.** A help desk sends room-booking questions to scheduling and projector faults to technical support.

> 💡 **In Hinglish**
> Intent se route choose karo, phir approved destinations aur uncertainty check karo.

### 2. Why Is It Required?

One oversized agent can be slower and harder to audit than separate handlers for known request types. A router can give each path an appropriate policy and context. Low confidence, ambiguous multi-intent inputs, and restricted departments require explicit handling so a classifier cannot expand permissions by naming a route.

### 3. Prerequisites

- Review Workflows and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **validate scores and choose route** step needs.

### 4. Internal Working

1. List known destinations with required eligibility and a documented input contract.
2. Collect typed routing signals such as task type, confidence, and existing session ownership.
3. Filter to destinations permitted by authenticated configuration and current capacity or policy.
4. Apply a threshold and a tie margin, then map the selected label to a fixed handler.
5. Log the route, fallback reason, and downstream result so routing quality can be measured separately.

**Calculation or invariant.** Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Predicted intents and allowed destinations] --> B[Validate scores and choose route]
    B --> C{One permitted clear destination?}
    C -->|Yes| D[Dispatch specialized handler]
    C -->|No| E[Clarify or refer for review]
```

The first node receives **predicted intents and allowed destinations**. The **validate scores and choose route** step evaluates the state and selects a branch. Consumers can distinguish **dispatch specialized handler** from **clarify or refer for review** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Rule routing | Use a deterministic decision table over structured input. | Low latency and easy to diagnose for stable domains. |
| Classifier routing | Predict intent or category and calibrate a threshold. | Better free-text coverage, but scores can shift by cohort. |
| Hybrid routing | Use rules for authority and critical paths, then classify eligible ambiguous work. | Provides control and flexibility, with extra evaluation work. |

### 7. Real-World Example

A fictional workshop organizer asks about a room. The routing fixture proposes scheduling at 0.89 and equipment at 0.45. Both are eligible, and scheduling exceeds the confidence and separation thresholds. If the scores are close, the service asks a clarifying question rather than creating two tasks silently.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `routers.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import math
from decimal import Decimal


def pick(payload):
    allowed = set(payload["fixture_allowed"]) & {"schedule", "equipment"}
    candidates = []
    for route, confidence in payload["scores"].items():
        if not math.isfinite(confidence) or not 0 <= confidence <= 1:
            raise ValueError("scores must be finite probabilities")
        if route in allowed:
            candidates.append((Decimal(str(confidence)), route))
    candidates.sort(key=lambda item: (-item[0], item[1]))
    if not candidates or candidates[0][0] < Decimal("0.75"):
        return "review", "no_confident_eligible_route"
    if len(candidates) > 1 and candidates[0][0] - candidates[1][0] < Decimal("0.10"):
        return "review", "ambiguous"
    return candidates[0][1], "selected"


def describe(route, reason):
    if route == "review":
        return {"route": route, "status": "clarify", "reason": reason}
    return {"route": route, "status": "dispatched", "reason": reason}


def run(payload):
    return describe(*pick(payload))

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `routers.json`.

```json
{
  "scores": {
    "schedule": 0.89,
    "equipment": 0.45
  },
  "fixture_allowed": [
    "schedule",
    "equipment"
  ]
}
```

```powershell
Get-Content -Raw routers.json | .\.venv\Scripts\python.exe routers.py
```

Expected result:

```json
{
  "route": "schedule",
  "status": "dispatched",
  "reason": "selected"
}
```

Validate scores, intersect the requested fixture scope with the registered routes, and rank eligible choices. Scheduling clears both thresholds. Decimal comparisons make the stated decimal boundary predictable in this example. The fixture represents an already-authorized destination set and no department is actually contacted.

### 9. Framework-Based Implementation

Save as `routers_graph.py` and use LangGraph `1.3.5`. The graph records the decision first, then uses a conditional edge to call only the selected handler. [LangGraph workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph

from routers import describe, pick


class State(TypedDict, total=False):
    request: dict
    route: str
    reason: str
    outcome: dict


def classify(state: State) -> dict:
    route, reason = pick(state["request"])
    return {"route": route, "reason": reason}


def path(state: State) -> str:
    return state["route"]


def handle(state: State) -> dict:
    return {"outcome": describe(state["route"], state["reason"])}


if __name__ == "__main__":
    builder = StateGraph(State)
    builder.add_node("classify", classify)
    destinations = {route: route for route in ("schedule", "equipment", "review")}
    for destination in destinations:
        builder.add_node(destination, handle)
        builder.add_edge(destination, END)
    builder.add_edge(START, "classify")
    builder.add_conditional_edges("classify", path, destinations)
    final = builder.compile().invoke({"request": json.load(sys.stdin)})
    print(json.dumps(final["outcome"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw routers.json | .\.venv\Scripts\python.exe routers_graph.py
```

The expected result matches Section 8. The same local function stands in for three branches. Production handlers can use separate credentials and tailored input state.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Policy | Derive allowed handlers from authenticated state. Keep classifier confidence and authority independent. |
| Observability | Emit top eligible score, margin, chosen branch, and fallback reason using safe metadata. |
| Evaluation | Track misroute cost, abstention, precision by route, and eventual task completion. |
| Performance | Put cheap deterministic checks first and avoid a model routing call when typed input already selects the right handler. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Validate scores, intersect the requested fixture scope with the registered routes, and rank eligible choices.
2. Scheduling clears both thresholds.
3. Decimal comparisons make the stated decimal boundary predictable in this example.
4. The fixture represents an already-authorized destination set and no department is actually contacted.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Rare intent misroute | A category repeatedly lands in the default queue. | Use an explicit unknown route and evaluate per-label recall. |
| Permission confusion | A high-confidence score reaches a restricted queue. | Filter against an authenticated allowlist and recheck at the handler. |
| Near-tie dispatch | Multi-intent requests get unstable routes. | Add an ambiguity fallback or explicit multi-intent decomposition. |
| Threshold drift | A new language changes calibrated confidence. | Monitor reliability and adjust using independent labeled cohorts. |
| Default loop | A fallback routes back into the same classifier indefinitely. | Bound routed hops and record why fallback terminates. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Routing maps typed signals and operational policy to a known branch, with explicit destinations for ambiguous, unauthorized, or unsupported cases. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Low latency and easy to diagnose for stable domains. **Security and maintainability.** Derive allowed handlers from authenticated state. Keep classifier confidence and authority independent. As the workflow scales, compare this design with hybrid routing using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Rule routing | Low latency and easy to diagnose for stable domains. |
| Dynamic or distributed operation | Hybrid routing | Provides control and flexibility, with extra evaluation work. |

### 15. Best Practices and Common Mistakes

- Collect typed routing signals such as task type, confidence, and existing session ownership.
- Apply a threshold and a tie margin, then map the selected label to a fixed handler.
- Add an ambiguity fallback or explicit multi-intent decomposition.
- Bound routed hops and record why fallback terminates.
- Derive allowed handlers from authenticated state. Keep classifier confidence and authority independent.
- Keep clarify or refer for review visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is routers?** A router selects the next eligible handler for a request or state.
2. **What is the input to the lab?** Predicted intents and allowed destinations supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Dispatch specialized handler. The output schema should let a caller distinguish it from clarify or refer for review.
4. **What rule decides the main branch?** Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.
5. **How would you explain the idea with an analogy?** A help desk sends room-booking questions to scheduling and projector faults to technical support.

#### Intermediate

1. **What should happen before applying this operation?** List known destinations with required eligibility and a documented input contract.
2. **Which state or observation should the next stage receive?** Filter to destinations permitted by authenticated configuration and current capacity or policy.
3. **How does the simpler implementation work?** Use a deterministic decision table over structured input.
4. **When would you choose the second approach?** Better free-text coverage, but scores can shift by cohort.
5. **How would you diagnose rare intent misroute?** A category repeatedly lands in the default queue. Use an explicit unknown route and evaluate per-label recall.

#### Advanced

1. **What distinguishes a router from a handoff?** Routing selects a destination. A handoff changes the current owner of ongoing work through acceptance.
2. **Can a router use an LLM?** Yes, for structured proposed labels, while application code validates destinations and authorization.
3. **How do you evaluate class imbalance?** Track metrics by destination and use representative labeled cases including uncommon categories.
4. **What is an ambiguity margin?** A minimum confidence difference between the first and second eligible candidates.
5. **Why record fallback reasons?** They reveal whether user clarification, authorization, capacity, or classification uncertainty prevented dispatch.

#### Scenario-based

1. **The happy path ends before one permitted clear destination can be verified. What do you return?** Log the route, fallback reason, and downstream result so routing quality can be measured separately. Keep the reason visible to callers.
2. **An incident shows permission confusion. How do you recover?** A high-confidence score reaches a restricted queue. Filter against an authenticated allowlist and recheck at the handler.
3. **The request shape is valid but the current release shows threshold drift. What should you test?** Monitor reliability and adjust using independent labeled cohorts. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** List known destinations with required eligibility and a documented input contract. Collect typed routing signals such as task type, confidence, and existing session ownership. Keep the evaluated facts attached to each work item. Filter to destinations permitted by authenticated configuration and current capacity or policy. Apply a threshold and a tie margin, then map the selected label to a fixed handler. Log the route, fallback reason, and downstream result so routing quality can be measured separately.
2. **Upgrade the lab for a multi-tenant production deployment.** Derive allowed handlers from authenticated state. Keep classifier confidence and authority independent. Emit top eligible score, margin, chosen branch, and fallback reason using safe metadata. Track misroute cost, abstention, precision by route, and eventual task completion. Put cheap deterministic checks first and avoid a model routing call when typed input already selects the right handler. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Routing maps typed signals and operational policy to a known branch, with explicit destinations for ambiguous, unauthorized, or unsupported cases. Collect typed routing signals such as task type, confidence, and existing session ownership.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Rare intent misroute | Look for A category repeatedly lands in the default queue. | Use an explicit unknown route and evaluate per-label recall. |
| Intermediate | Reproduce: Permission confusion | Look for A high-confidence score reaches a restricted queue. | Filter against an authenticated allowlist and recheck at the handler. |
| Advanced | Reproduce: Near-tie dispatch | Look for Multi-intent requests get unstable routes. | Add an ambiguity fallback or explicit multi-intent decomposition. |
| Debugging | Reproduce: Threshold drift | Look for A new language changes calibrated confidence. | Monitor reliability and adjust using independent labeled cohorts. |
| Production | Reproduce: Default loop | Look for A fallback routes back into the same classifier indefinitely. | Bound routed hops and record why fallback terminates. |

**Solutions**

1. Build a fixture for this boundary. Use an explicit unknown route and evaluate per-label recall. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Filter against an authenticated allowlist and recheck at the handler. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Add an ambiguity fallback or explicit multi-intent decomposition. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Monitor reliability and adjust using independent labeled cohorts. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Bound routed hops and record why fallback terminates. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A router selects the next eligible handler for a request or state.
- Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.
- What is routers? A router selects the next eligible handler for a request or state.
- What is the input to the lab? Predicted intents and allowed destinations supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Dispatch specialized handler. The output schema should let a caller distinguish it from clarify or refer for review.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: List known destinations with required eligibility and a documented input contract → Collect typed routing signals such as task type, confidence, and existing session ownership → Filter to destinations permitted by authenticated configuration and current capacity or policy → Apply a threshold and a tie margin, then map the selected label to a fixed handler → Log the route, fallback reason, and downstream result so routing quality can be measured separately

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is routers?**
   - A. A router selects the next eligible handler for a request or state.
   - B. Predicted intents and allowed destinations supply the facts the workflow evaluates.
   - C. Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.
   - D. Filter to destinations permitted by authenticated configuration and current capacity or policy.
2. **What is the input to the lab?**
   - A. Use a deterministic decision table over structured input.
   - B. Predicted intents and allowed destinations supply the facts the workflow evaluates.
   - C. Dispatch specialized handler. The output schema should let a caller distinguish it from clarify or refer for review.
   - D. A help desk sends room-booking questions to scheduling and projector faults to technical support.
3. **What observable outcome indicates the normal path?**
   - A. List known destinations with required eligibility and a documented input contract.
   - B. Better free-text coverage, but scores can shift by cohort.
   - C. Dispatch specialized handler. The output schema should let a caller distinguish it from clarify or refer for review.
   - D. Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.
4. **What rule decides the main branch?**
   - A. A help desk sends room-booking questions to scheduling and projector faults to technical support.
   - B. Filter to destinations permitted by authenticated configuration and current capacity or policy.
   - C. A category repeatedly lands in the default queue. Use an explicit unknown route and evaluate per-label recall.
   - D. Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.
5. **How would you explain the idea with an analogy?**
   - A. A help desk sends room-booking questions to scheduling and projector faults to technical support.
   - B. List known destinations with required eligibility and a documented input contract.
   - C. Use a deterministic decision table over structured input.
   - D. Routing selects a destination. A handoff changes the current owner of ongoing work through acceptance.
6. **What should happen before applying this operation?**
   - A. Yes, for structured proposed labels, while application code validates destinations and authorization.
   - B. List known destinations with required eligibility and a documented input contract.
   - C. Filter to destinations permitted by authenticated configuration and current capacity or policy.
   - D. Better free-text coverage, but scores can shift by cohort.
7. **Which state or observation should the next stage receive?**
   - A. A category repeatedly lands in the default queue. Use an explicit unknown route and evaluate per-label recall.
   - B. Track metrics by destination and use representative labeled cases including uncommon categories.
   - C. Filter to destinations permitted by authenticated configuration and current capacity or policy.
   - D. Use a deterministic decision table over structured input.
8. **How does the simpler implementation work?**
   - A. Better free-text coverage, but scores can shift by cohort.
   - B. Routing selects a destination. A handoff changes the current owner of ongoing work through acceptance.
   - C. A minimum confidence difference between the first and second eligible candidates.
   - D. Use a deterministic decision table over structured input.
9. **When would you choose the second approach?**
   - A. Better free-text coverage, but scores can shift by cohort.
   - B. A category repeatedly lands in the default queue. Use an explicit unknown route and evaluate per-label recall.
   - C. Yes, for structured proposed labels, while application code validates destinations and authorization.
   - D. They reveal whether user clarification, authorization, capacity, or classification uncertainty prevented dispatch.
10. **How would you diagnose rare intent misroute?**
   - A. A router selects the next eligible handler for a request or state.
   - B. A category repeatedly lands in the default queue. Use an explicit unknown route and evaluate per-label recall.
   - C. Routing selects a destination. A handoff changes the current owner of ongoing work through acceptance.
   - D. Track metrics by destination and use representative labeled cases including uncommon categories.

#### Conceptual questions

1. What distinguishes a router from a handoff?
2. Can a router use an LLM?
3. How do you evaluate class imbalance?
4. What is an ambiguity margin?
5. Why record fallback reasons?

#### Scenario-based questions

1. The happy path ends before one permitted clear destination can be verified. What do you return?
2. An incident shows permission confusion. How do you recover?
3. The request shape is valid but the current release shows threshold drift. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A router selects the next eligible handler for a request or state.
2. B. Predicted intents and allowed destinations supply the facts the workflow evaluates.
3. C. Dispatch specialized handler. The output schema should let a caller distinguish it from clarify or refer for review.
4. D. Route only if the top eligible confidence clears a calibrated threshold and the gap to the runner-up meets the ambiguity margin. Tests should include scores on both sides of each boundary.
5. A. A help desk sends room-booking questions to scheduling and projector faults to technical support.
6. B. List known destinations with required eligibility and a documented input contract.
7. C. Filter to destinations permitted by authenticated configuration and current capacity or policy.
8. D. Use a deterministic decision table over structured input.
9. A. Better free-text coverage, but scores can shift by cohort.
10. B. A category repeatedly lands in the default queue. Use an explicit unknown route and evaluate per-label recall.

**Conceptual**

1. Routing selects a destination. A handoff changes the current owner of ongoing work through acceptance.
2. Yes, for structured proposed labels, while application code validates destinations and authorization.
3. Track metrics by destination and use representative labeled cases including uncommon categories.
4. A minimum confidence difference between the first and second eligible candidates.
5. They reveal whether user clarification, authorization, capacity, or classification uncertainty prevented dispatch.

**Scenario-based**

1. Log the route, fallback reason, and downstream result so routing quality can be measured separately. Keep the reason visible to callers.
2. A high-confidence score reaches a restricted queue. Filter against an authenticated allowlist and recheck at the handler.
3. Monitor reliability and adjust using independent labeled cohorts. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state channels and legal graph transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare fixed, conditional, and adaptive architectures. [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents).

---

## 6.3 Handoffs

### 1. Introduction

A handoff transfers active responsibility for a task from one owner to another.

A safe handoff exchanges a minimal state envelope and records authorized acceptance with an ownership revision so only the current owner advances the task.

**Analogy.** A nurse transferring a patient tells the receiving nurse the active concerns and obtains acknowledgment before ending responsibility.

> 💡 **In Hinglish**
> Handoff mein task ka owner change hota hai. Context aur acceptance dono record karo.

### 2. Why Is It Required?

A fictional workshop intake can capture a broken projector report, but only the audiovisual desk can own the repair. Forwarding a chat message alone leaves responsibility unclear. Acknowledgment and an ownership version protect against duplicate work, dropped requests, and resumed work from a stale owner.

### 3. Prerequisites

- Review Routers and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **verify task revision and destination** step needs.

### 4. Internal Working

1. Declare which roles can initiate and accept specific transfers.
2. Create a minimal envelope with task identifier, reason, open work, evidence references, and deadline.
3. Check policy, expected owner, and expected revision before accepting the proposed handoff.
4. Persist the new owner and revision atomically, then signal the accepted destination.
5. Deduplicate replayed proposals, guard later writes by owner revision, and define timeout and return paths.

**Calculation or invariant.** Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Current owner and allowed handoff proposal] --> B[Verify task revision and destination]
    B --> C{Destination accepts transfer?}
    C -->|Yes| D[Activate new owner and run specialist]
    C -->|No| E[Keep old owner or surface blocked handoff]
```

The first node receives **current owner and allowed handoff proposal**. The **verify task revision and destination** step evaluates the state and selects a branch. Consumers can distinguish **activate new owner and run specialist** from **keep old owner or surface blocked handoff** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Central dispatch | One orchestrator assigns work and records ownership in a shared store. | Easy to audit but creates a coordination dependency. |
| Explicit agent handoff | A specialist receives task context and becomes active after it accepts. | Fits ongoing specialist conversations. Requires acceptance and stale-write handling. |
| Human escalation | A review queue receives a minimal envelope and a responsible owner. | Handles higher-impact judgment, with additional wait and capacity management. |

### 7. Real-World Example

A fictional intake desk owns task W-12 at revision 3. It proposes a transfer to the equipment desk with a cited device report. A valid acceptance moves the owner to equipment at revision 4. A repeated revision-3 attempt is rejected.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `handoffs.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
TARGETS = {"intake": {"equipment", "scheduling"}}


def transfer(payload):
    current, proposal = payload["current"], payload["proposal"]
    if current["owner"] != proposal["from"] or current["revision"] != proposal["revision"]:
        return {"status": "stale", "owner": current["owner"], "revision": current["revision"]}
    if proposal["to"] not in TARGETS.get(current["owner"], set()):
        return {"status": "denied", "owner": current["owner"], "revision": current["revision"]}
    if not proposal["accepted"] or not proposal["evidence"]:
        return {"status": "pending", "owner": current["owner"], "revision": current["revision"]}
    return {"status": "transferred", "owner": proposal["to"],
            "revision": current["revision"] + 1, "evidence": proposal["evidence"]}


def run(payload):
    return transfer(payload)

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `handoffs.json`.

```json
{
  "current": {
    "owner": "intake",
    "revision": 3
  },
  "proposal": {
    "from": "intake",
    "to": "equipment",
    "revision": 3,
    "accepted": true,
    "evidence": [
      "device-report@2"
    ]
  }
}
```

```powershell
Get-Content -Raw handoffs.json | .\.venv\Scripts\python.exe handoffs.py
```

Expected result:

```json
{
  "status": "transferred",
  "owner": "equipment",
  "revision": 4,
  "evidence": [
    "device-report@2"
  ]
}
```

Check the expected owner and revision, then confirm that equipment is an allowed destination. The synthetic acceptance and evidence reference make the transfer eligible. The result sets the next owner and revision. In a service, the accepted signal needs authenticated provenance and transactional persistence.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` and `Command` to update ownership state and choose the next graph node together. Save as `handoffs_graph.py`. A command expresses an execution transition. Production durability and cross-worker ownership still require external state and a compare-and-set transaction. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import Literal, TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import Command

from handoffs import transfer


class State(TypedDict, total=False):
    payload: dict
    outcome: dict


def accept(state: State) -> Command[Literal["specialist", "__end__"]]:
    outcome = transfer(state["payload"])
    destination = "specialist" if outcome["status"] == "transferred" else END
    return Command(update={"outcome": outcome}, goto=destination)


def specialist(state: State) -> dict:
    if state["outcome"]["status"] != "transferred":
        raise RuntimeError("specialist started before acceptance")
    return {}


if __name__ == "__main__":
    builder = StateGraph(State)
    builder.add_node("accept", accept)
    builder.add_node("specialist", specialist)
    builder.add_edge(START, "accept")
    builder.add_edge("specialist", END)
    final = builder.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(final["outcome"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw handoffs.json | .\.venv\Scripts\python.exe handoffs_graph.py
```

The transferred result matches Section 8. A pending or stale outcome ends the local graph without activating the specialist. A durable wait and authorized resume require a separate state contract.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Envelope schema | Include run ID, expected owner, ownership revision, evidence references, unresolved work, and expiry. |
| Database | Commit a compare-and-set transition and audit event. Dispatch notification through an outbox if available. |
| Privacy | Transfer only necessary context. Issue scoped artifact references, and have the receiving service authorize each access. |
| Operations | Monitor unaccepted, expired, repeated, and revoked transfers. Keep a clear owner while pending. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Check the expected owner and revision, then confirm that equipment is an allowed destination.
2. The synthetic acceptance and evidence reference make the transfer eligible.
3. The result sets the next owner and revision.
4. In a service, the accepted signal needs authenticated provenance and transactional persistence.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Ambiguous ownership | Two desks both respond or send duplicate updates. | Use a single committed owner field and a conditional write. |
| Dropped envelope | The destination has no device reference. | Require evidence and open work fields before acceptance. |
| Wrong target | A file is sent to a destination lacking access. | Filter destinations and authorize each artifact reference independently. |
| Stale acceptance | An older staff response takes ownership after reassigning. | Check owner revision and expiry at acceptance. |
| Ping-pong | Teams repeatedly transfer the same task. | Cap handoff hops, record why each happened, and define a fallback owner. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A safe handoff exchanges a minimal state envelope and records authorized acceptance with an ownership revision so only the current owner advances the task. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Easy to audit but creates a coordination dependency. **Security and maintainability.** Include run ID, expected owner, ownership revision, evidence references, unresolved work, and expiry. As the workflow scales, compare this design with human escalation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Central dispatch | Easy to audit but creates a coordination dependency. |
| Dynamic or distributed operation | Human escalation | Handles higher-impact judgment, with additional wait and capacity management. |

### 15. Best Practices and Common Mistakes

- Create a minimal envelope with task identifier, reason, open work, evidence references, and deadline.
- Persist the new owner and revision atomically, then signal the accepted destination.
- Filter destinations and authorize each artifact reference independently.
- Cap handoff hops, record why each happened, and define a fallback owner.
- Include run ID, expected owner, ownership revision, evidence references, unresolved work, and expiry.
- Keep keep old owner or surface blocked handoff visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is handoffs?** A handoff transfers active responsibility for a task from one owner to another.
2. **What is the input to the lab?** Current owner and allowed handoff proposal supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Activate new owner and run specialist. The output schema should let a caller distinguish it from keep old owner or surface blocked handoff.
4. **What rule decides the main branch?** Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.
5. **How would you explain the idea with an analogy?** A nurse transferring a patient tells the receiving nurse the active concerns and obtains acknowledgment before ending responsibility.

#### Intermediate

1. **What should happen before applying this operation?** Declare which roles can initiate and accept specific transfers.
2. **Which state or observation should the next stage receive?** Check policy, expected owner, and expected revision before accepting the proposed handoff.
3. **How does the simpler implementation work?** One orchestrator assigns work and records ownership in a shared store.
4. **When would you choose the second approach?** Fits ongoing specialist conversations. Requires acceptance and stale-write handling.
5. **How would you diagnose ambiguous ownership?** Two desks both respond or send duplicate updates. Use a single committed owner field and a conditional write.

#### Advanced

1. **How do handoffs differ from tool delegation?** A tool call returns to the current owner, while an accepted handoff changes the active owner.
2. **What is an ownership revision?** A monotonically updated version used to reject work from a previously active owner.
3. **Why require acceptance?** It exposes readiness and prevents responsibility from being dropped silently.
4. **What is an outbox?** A durable event record committed with the ownership change and delivered by a retryable publisher.
5. **How do handoffs handle an unauthorized destination?** Reject the transfer and keep a legitimate owner or explicit block state.

#### Scenario-based

1. **The happy path ends before destination accepts transfer can be verified. What do you return?** Deduplicate replayed proposals, guard later writes by owner revision, and define timeout and return paths. Keep the reason visible to callers.
2. **An incident shows dropped envelope. How do you recover?** The destination has no device reference. Require evidence and open work fields before acceptance.
3. **The request shape is valid but the current release shows stale acceptance. What should you test?** Check owner revision and expiry at acceptance. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Declare which roles can initiate and accept specific transfers. Create a minimal envelope with task identifier, reason, open work, evidence references, and deadline. Keep the evaluated facts attached to each work item. Check policy, expected owner, and expected revision before accepting the proposed handoff. Persist the new owner and revision atomically, then signal the accepted destination. Deduplicate replayed proposals, guard later writes by owner revision, and define timeout and return paths.
2. **Upgrade the lab for a multi-tenant production deployment.** Include run ID, expected owner, ownership revision, evidence references, unresolved work, and expiry. Commit a compare-and-set transition and audit event. Dispatch notification through an outbox if available. Transfer only necessary context. Issue scoped artifact references, and have the receiving service authorize each access. Monitor unaccepted, expired, repeated, and revoked transfers. Keep a clear owner while pending. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A safe handoff exchanges a minimal state envelope and records authorized acceptance with an ownership revision so only the current owner advances the task. Create a minimal envelope with task identifier, reason, open work, evidence references, and deadline.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Ambiguous ownership | Look for Two desks both respond or send duplicate updates. | Use a single committed owner field and a conditional write. |
| Intermediate | Reproduce: Dropped envelope | Look for The destination has no device reference. | Require evidence and open work fields before acceptance. |
| Advanced | Reproduce: Wrong target | Look for A file is sent to a destination lacking access. | Filter destinations and authorize each artifact reference independently. |
| Debugging | Reproduce: Stale acceptance | Look for An older staff response takes ownership after reassigning. | Check owner revision and expiry at acceptance. |
| Production | Reproduce: Ping-pong | Look for Teams repeatedly transfer the same task. | Cap handoff hops, record why each happened, and define a fallback owner. |

**Solutions**

1. Build a fixture for this boundary. Use a single committed owner field and a conditional write. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Require evidence and open work fields before acceptance. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Filter destinations and authorize each artifact reference independently. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Check owner revision and expiry at acceptance. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Cap handoff hops, record why each happened, and define a fallback owner. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A handoff transfers active responsibility for a task from one owner to another.
- Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.
- What is handoffs? A handoff transfers active responsibility for a task from one owner to another.
- What is the input to the lab? Current owner and allowed handoff proposal supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Activate new owner and run specialist. The output schema should let a caller distinguish it from keep old owner or surface blocked handoff.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Declare which roles can initiate and accept specific transfers → Create a minimal envelope with task identifier, reason, open work, evidence references, and deadline → Check policy, expected owner, and expected revision before accepting the proposed handoff → Persist the new owner and revision atomically, then signal the accepted destination → Deduplicate replayed proposals, guard later writes by owner revision, and define timeout and return paths

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is handoffs?**
   - A. A handoff transfers active responsibility for a task from one owner to another.
   - B. Current owner and allowed handoff proposal supply the facts the workflow evaluates.
   - C. Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.
   - D. Check policy, expected owner, and expected revision before accepting the proposed handoff.
2. **What is the input to the lab?**
   - A. One orchestrator assigns work and records ownership in a shared store.
   - B. Current owner and allowed handoff proposal supply the facts the workflow evaluates.
   - C. Activate new owner and run specialist. The output schema should let a caller distinguish it from keep old owner or surface blocked handoff.
   - D. A nurse transferring a patient tells the receiving nurse the active concerns and obtains acknowledgment before ending responsibility.
3. **What observable outcome indicates the normal path?**
   - A. Declare which roles can initiate and accept specific transfers.
   - B. Fits ongoing specialist conversations. Requires acceptance and stale-write handling.
   - C. Activate new owner and run specialist. The output schema should let a caller distinguish it from keep old owner or surface blocked handoff.
   - D. Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.
4. **What rule decides the main branch?**
   - A. A nurse transferring a patient tells the receiving nurse the active concerns and obtains acknowledgment before ending responsibility.
   - B. Check policy, expected owner, and expected revision before accepting the proposed handoff.
   - C. Two desks both respond or send duplicate updates. Use a single committed owner field and a conditional write.
   - D. Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.
5. **How would you explain the idea with an analogy?**
   - A. A nurse transferring a patient tells the receiving nurse the active concerns and obtains acknowledgment before ending responsibility.
   - B. Declare which roles can initiate and accept specific transfers.
   - C. One orchestrator assigns work and records ownership in a shared store.
   - D. A tool call returns to the current owner, while an accepted handoff changes the active owner.
6. **What should happen before applying this operation?**
   - A. A monotonically updated version used to reject work from a previously active owner.
   - B. Declare which roles can initiate and accept specific transfers.
   - C. Check policy, expected owner, and expected revision before accepting the proposed handoff.
   - D. Fits ongoing specialist conversations. Requires acceptance and stale-write handling.
7. **Which state or observation should the next stage receive?**
   - A. Two desks both respond or send duplicate updates. Use a single committed owner field and a conditional write.
   - B. It exposes readiness and prevents responsibility from being dropped silently.
   - C. Check policy, expected owner, and expected revision before accepting the proposed handoff.
   - D. One orchestrator assigns work and records ownership in a shared store.
8. **How does the simpler implementation work?**
   - A. Fits ongoing specialist conversations. Requires acceptance and stale-write handling.
   - B. A tool call returns to the current owner, while an accepted handoff changes the active owner.
   - C. A durable event record committed with the ownership change and delivered by a retryable publisher.
   - D. One orchestrator assigns work and records ownership in a shared store.
9. **When would you choose the second approach?**
   - A. Fits ongoing specialist conversations. Requires acceptance and stale-write handling.
   - B. Two desks both respond or send duplicate updates. Use a single committed owner field and a conditional write.
   - C. A monotonically updated version used to reject work from a previously active owner.
   - D. Reject the transfer and keep a legitimate owner or explicit block state.
10. **How would you diagnose ambiguous ownership?**
   - A. A handoff transfers active responsibility for a task from one owner to another.
   - B. Two desks both respond or send duplicate updates. Use a single committed owner field and a conditional write.
   - C. A tool call returns to the current owner, while an accepted handoff changes the active owner.
   - D. It exposes readiness and prevents responsibility from being dropped silently.

#### Conceptual questions

1. How do handoffs differ from tool delegation?
2. What is an ownership revision?
3. Why require acceptance?
4. What is an outbox?
5. How do handoffs handle an unauthorized destination?

#### Scenario-based questions

1. The happy path ends before destination accepts transfer can be verified. What do you return?
2. An incident shows dropped envelope. How do you recover?
3. The request shape is valid but the current release shows stale acceptance. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A handoff transfers active responsibility for a task from one owner to another.
2. B. Current owner and allowed handoff proposal supply the facts the workflow evaluates.
3. C. Activate new owner and run specialist. The output schema should let a caller distinguish it from keep old owner or surface blocked handoff.
4. D. Accept only if expected owner and version match current committed state, the destination is permitted, and required context is present. Transition owner and revision as one transaction.
5. A. A nurse transferring a patient tells the receiving nurse the active concerns and obtains acknowledgment before ending responsibility.
6. B. Declare which roles can initiate and accept specific transfers.
7. C. Check policy, expected owner, and expected revision before accepting the proposed handoff.
8. D. One orchestrator assigns work and records ownership in a shared store.
9. A. Fits ongoing specialist conversations. Requires acceptance and stale-write handling.
10. B. Two desks both respond or send duplicate updates. Use a single committed owner field and a conditional write.

**Conceptual**

1. A tool call returns to the current owner, while an accepted handoff changes the active owner.
2. A monotonically updated version used to reject work from a previously active owner.
3. It exposes readiness and prevents responsibility from being dropped silently.
4. A durable event record committed with the ownership change and delivered by a retryable publisher.
5. Reject the transfer and keep a legitimate owner or explicit block state.

**Scenario-based**

1. Deduplicate replayed proposals, guard later writes by owner revision, and define timeout and return paths. Keep the reason visible to callers.
2. The destination has no device reference. Require evidence and open work fields before acceptance.
3. Check owner revision and expiry at acceptance. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study state channels and legal graph transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare fixed, conditional, and adaptive architectures. [Workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents).
- Review active-agent state and handoff patterns. [LangChain handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs).

---

## 6.4 Sub-agents

### 1. Introduction

A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.

A supervisor delegates a typed objective with permitted resources, deadline, and result schema. The specialist owns its local execution state and returns an artifact to the supervisor.

**Analogy.** A workshop lead asks the equipment specialist for a compatibility check while retaining responsibility for the overall event plan.

> 💡 **In Hinglish**
> Sub-agent ko chhota task aur limited context do. Final decision supervisor ke paas reh sakta hai.

### 2. Why Is It Required?

A large single-agent prompt can expose unrelated tools, overwhelm context, and combine responsibilities that need different credentials. A specialist with a narrow result contract can improve evaluation or isolation. Extra agents also multiply latency, context transfer, and failure paths. Use deterministic functions for checks that do not benefit from adaptive execution.

### 3. Prerequisites

- Review Handoffs and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **delegate bounded inputs to specialist** step needs.

### 4. Internal Working

1. Identify a genuine independent capability, scope boundary, or context limit that justifies delegation.
2. Define a specialist input schema with only necessary data and a finite tool and budget policy.
3. Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
4. Validate the returned artifact, provenance, and error status before merging it into parent state.
5. Keep the supervisor responsible for final output and test the simpler single-workflow baseline.

**Calculation or invariant.** Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Top-level goal and worker registry] --> B[Delegate bounded inputs to specialist]
    B --> C{Artifact passes parent validation?}
    C -->|Yes| D[Merge accepted result under supervisor]
    C -->|No| E[Retry within budget or retain incomplete status]
```

The first node receives **top-level goal and worker registry**. The **delegate bounded inputs to specialist** step evaluates the state and selects a branch. Consumers can distinguish **merge accepted result under supervisor** from **retry within budget or retain incomplete status** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Specialist function | Execute a typed deterministic operation inside the main process. | Usually best for bounded checks with known rules. |
| Subgraph or tool-wrapped agent | Invoke an independently testable specialist with local state. | Helps isolate responsibilities, but adds context mapping and failure handling. |
| Hierarchical or peer delegation | Route through domain supervisors or decentralized peers. | Fits larger ownership domains if contracts, leases, and budgets are managed explicitly. |

### 7. Real-World Example

A fictional workshop lead asks a specialist to check an item's power requirement against available room capacity. The worker sees just the item and capacities. The parent keeps visitor information out of the worker payload and adds a review decision based on the typed result.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `sub_agents.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def check_worker(item, required_watts, available_watts):
    if min(required_watts, available_watts) < 0:
        raise ValueError("watts must be nonnegative")
    return {"item": item, "compatible": required_watts <= available_watts}


def interpret(result):
    return {"status": "ready" if result["compatible"] else "manual_review",
            "worker_result": result}


def run(payload):
    result = check_worker(payload["item"], payload["required_watts"], payload["available_watts"])
    return interpret(result)

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `sub_agents.json`.

```json
{
  "item": "lamp",
  "required_watts": 50,
  "available_watts": 100,
  "visitor_notes": "Unrelated fictional note."
}
```

```powershell
Get-Content -Raw sub_agents.json | .\.venv\Scripts\python.exe sub_agents.py
```

Expected result:

```json
{
  "status": "ready",
  "worker_result": {
    "item": "lamp",
    "compatible": true
  }
}
```

The supervisor selects only the task and its power limits. The specialist compares them and emits a Boolean verdict. The supervisor maps the verdict to readiness without forwarding the visitor notes.

### 9. Framework-Based Implementation

Save as `sub_agents_graph.py` and use LangGraph `1.3.5`. The worker has a different state schema. An adapter sends only the required fields and projects the result back into the parent. [LangGraph subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from sub_agents import check_worker, interpret


class Child(TypedDict, total=False):
    item: str
    required_watts: int
    available_watts: int
    verdict: dict


class Parent(TypedDict, total=False):
    payload: dict
    output: dict


def inspect_capacity(state: Child) -> dict:
    return {"verdict": check_worker(
        state["item"], state["required_watts"], state["available_watts"]
    )}


def build_child():
    builder = StateGraph(Child)
    builder.add_node("inspect_capacity", inspect_capacity)
    builder.add_edge(START, "inspect_capacity")
    builder.add_edge("inspect_capacity", END)
    return builder.compile()


if __name__ == "__main__":
    child = build_child()

    def delegate(state: Parent) -> dict:
        request = state["payload"]
        result = child.invoke({
            "item": request["item"], "required_watts": request["required_watts"],
            "available_watts": request["available_watts"],
        })
        return {"output": interpret(result["verdict"])}

    builder = StateGraph(Parent)
    builder.add_node("delegate", delegate)
    builder.add_edge(START, "delegate")
    builder.add_edge("delegate", END)
    final = builder.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(final["output"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw sub_agents.json | .\.venv\Scripts\python.exe sub_agents_graph.py
```

The expected result is unchanged. The child is deliberately stateless between calls. Add persistent child memory only for an evaluated need and scope it to the correct task or caller.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Configuration | Give each specialist a stable ID, purpose, schema version, maximum attempts, and allowed resource scope. |
| State | Keep child scratch state isolated. Use a parent merge contract and explicit provenance, and choose carefully whether child state needs persistence. |
| Security | Use scoped credentials and do not pass unrelated messages or tool permissions to a worker. |
| Quality | Benchmark specialist results, delegation precision, fan-out, cost, and the final success rate against a baseline. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The supervisor selects only the task and its power limits.
2. The specialist compares them and emits a Boolean verdict.
3. The supervisor maps the verdict to readiness without forwarding the visitor notes.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Context leakage | The specialist sees the visitor's unrelated notes. | Explicitly map only fields needed by the specialist. |
| Recursive overrun | A child spawns more workers than allowed. | Reserve a shared budget and cap delegation depth and fan-out. |
| Invalid artifact | A worker returns prose where a typed verdict is expected. | Validate the artifact at the parent boundary and preserve a typed failure route. |
| Authority creep | A read-only specialist can perform an external booking. | Give separate scoped tools and recheck authorization at the resource. |
| Simple task split needlessly | More model calls increase latency without quality gain. | Compare against a deterministic function and single-agent baseline. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A supervisor delegates a typed objective with permitted resources, deadline, and result schema. The specialist owns its local execution state and returns an artifact to the supervisor. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Usually best for bounded checks with known rules. **Security and maintainability.** Give each specialist a stable ID, purpose, schema version, maximum attempts, and allowed resource scope. As the workflow scales, compare this design with hierarchical or peer delegation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Specialist function | Usually best for bounded checks with known rules. |
| Dynamic or distributed operation | Hierarchical or peer delegation | Fits larger ownership domains if contracts, leases, and budgets are managed explicitly. |

### 15. Best Practices and Common Mistakes

- Define a specialist input schema with only necessary data and a finite tool and budget policy.
- Validate the returned artifact, provenance, and error status before merging it into parent state.
- Validate the artifact at the parent boundary and preserve a typed failure route.
- Compare against a deterministic function and single-agent baseline.
- Give each specialist a stable ID, purpose, schema version, maximum attempts, and allowed resource scope.
- Keep retry within budget or retain incomplete status visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is sub-agents?** A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.
2. **What is the input to the lab?** Top-level goal and worker registry supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Merge accepted result under supervisor. The output schema should let a caller distinguish it from retry within budget or retain incomplete status.
4. **What rule decides the main branch?** Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.
5. **How would you explain the idea with an analogy?** A workshop lead asks the equipment specialist for a compatibility check while retaining responsibility for the overall event plan.

#### Intermediate

1. **What should happen before applying this operation?** Identify a genuine independent capability, scope boundary, or context limit that justifies delegation.
2. **Which state or observation should the next stage receive?** Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
3. **How does the simpler implementation work?** Execute a typed deterministic operation inside the main process.
4. **When would you choose the second approach?** Helps isolate responsibilities, but adds context mapping and failure handling.
5. **How would you diagnose context leakage?** The specialist sees the visitor's unrelated notes. Explicitly map only fields needed by the specialist.

#### Advanced

1. **Does a sub-agent have to use an LLM?** No. The specialist abstraction can wrap deterministic work if that is the simplest implementation.
2. **How does a worker differ from an active handoff recipient?** The worker's result returns to the supervisor, which keeps responsibility for the overall task.
3. **What is hierarchical coordination?** Supervisors delegate to specialized supervisors or agents within bounded domains.
4. **When is decentralized coordination useful?** When domains are independently owned and can agree on versioned messaging, ownership, and consistency rules.
5. **How do you prevent cross-agent context pollution?** Give each worker a minimal typed input and merge only its verified result fields.

#### Scenario-based

1. **The happy path ends before artifact passes parent validation can be verified. What do you return?** Keep the supervisor responsible for final output and test the simpler single-workflow baseline. Keep the reason visible to callers.
2. **An incident shows recursive overrun. How do you recover?** A child spawns more workers than allowed. Reserve a shared budget and cap delegation depth and fan-out.
3. **The request shape is valid but the current release shows authority creep. What should you test?** Give separate scoped tools and recheck authorization at the resource. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Identify a genuine independent capability, scope boundary, or context limit that justifies delegation. Define a specialist input schema with only necessary data and a finite tool and budget policy. Keep the evaluated facts attached to each work item. Invoke the specialist with isolated working state or explicitly shared fields through an adapter. Validate the returned artifact, provenance, and error status before merging it into parent state. Keep the supervisor responsible for final output and test the simpler single-workflow baseline.
2. **Upgrade the lab for a multi-tenant production deployment.** Give each specialist a stable ID, purpose, schema version, maximum attempts, and allowed resource scope. Keep child scratch state isolated. Use a parent merge contract and explicit provenance, and choose carefully whether child state needs persistence. Use scoped credentials and do not pass unrelated messages or tool permissions to a worker. Benchmark specialist results, delegation precision, fan-out, cost, and the final success rate against a baseline. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A supervisor delegates a typed objective with permitted resources, deadline, and result schema. The specialist owns its local execution state and returns an artifact to the supervisor. Define a specialist input schema with only necessary data and a finite tool and budget policy.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Context leakage | Look for The specialist sees the visitor's unrelated notes. | Explicitly map only fields needed by the specialist. |
| Intermediate | Reproduce: Recursive overrun | Look for A child spawns more workers than allowed. | Reserve a shared budget and cap delegation depth and fan-out. |
| Advanced | Reproduce: Invalid artifact | Look for A worker returns prose where a typed verdict is expected. | Validate the artifact at the parent boundary and preserve a typed failure route. |
| Debugging | Reproduce: Authority creep | Look for A read-only specialist can perform an external booking. | Give separate scoped tools and recheck authorization at the resource. |
| Production | Reproduce: Simple task split needlessly | Look for More model calls increase latency without quality gain. | Compare against a deterministic function and single-agent baseline. |

**Solutions**

1. Build a fixture for this boundary. Explicitly map only fields needed by the specialist. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Reserve a shared budget and cap delegation depth and fan-out. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Validate the artifact at the parent boundary and preserve a typed failure route. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Give separate scoped tools and recheck authorization at the resource. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Compare against a deterministic function and single-agent baseline. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.
- Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.
- What is sub-agents? A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.
- What is the input to the lab? Top-level goal and worker registry supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Merge accepted result under supervisor. The output schema should let a caller distinguish it from retry within budget or retain incomplete status.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Identify a genuine independent capability, scope boundary, or context limit that justifies delegation → Define a specialist input schema with only necessary data and a finite tool and budget policy → Invoke the specialist with isolated working state or explicitly shared fields through an adapter → Validate the returned artifact, provenance, and error status before merging it into parent state → Keep the supervisor responsible for final output and test the simpler single-workflow baseline

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is sub-agents?**
   - A. A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.
   - B. Top-level goal and worker registry supply the facts the workflow evaluates.
   - C. Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.
   - D. Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
2. **What is the input to the lab?**
   - A. Execute a typed deterministic operation inside the main process.
   - B. Top-level goal and worker registry supply the facts the workflow evaluates.
   - C. Merge accepted result under supervisor. The output schema should let a caller distinguish it from retry within budget or retain incomplete status.
   - D. A workshop lead asks the equipment specialist for a compatibility check while retaining responsibility for the overall event plan.
3. **What observable outcome indicates the normal path?**
   - A. Identify a genuine independent capability, scope boundary, or context limit that justifies delegation.
   - B. Helps isolate responsibilities, but adds context mapping and failure handling.
   - C. Merge accepted result under supervisor. The output schema should let a caller distinguish it from retry within budget or retain incomplete status.
   - D. Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.
4. **What rule decides the main branch?**
   - A. A workshop lead asks the equipment specialist for a compatibility check while retaining responsibility for the overall event plan.
   - B. Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
   - C. The specialist sees the visitor's unrelated notes. Explicitly map only fields needed by the specialist.
   - D. Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.
5. **How would you explain the idea with an analogy?**
   - A. A workshop lead asks the equipment specialist for a compatibility check while retaining responsibility for the overall event plan.
   - B. Identify a genuine independent capability, scope boundary, or context limit that justifies delegation.
   - C. Execute a typed deterministic operation inside the main process.
   - D. No. The specialist abstraction can wrap deterministic work if that is the simplest implementation.
6. **What should happen before applying this operation?**
   - A. The worker's result returns to the supervisor, which keeps responsibility for the overall task.
   - B. Identify a genuine independent capability, scope boundary, or context limit that justifies delegation.
   - C. Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
   - D. Helps isolate responsibilities, but adds context mapping and failure handling.
7. **Which state or observation should the next stage receive?**
   - A. The specialist sees the visitor's unrelated notes. Explicitly map only fields needed by the specialist.
   - B. Supervisors delegate to specialized supervisors or agents within bounded domains.
   - C. Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
   - D. Execute a typed deterministic operation inside the main process.
8. **How does the simpler implementation work?**
   - A. Helps isolate responsibilities, but adds context mapping and failure handling.
   - B. No. The specialist abstraction can wrap deterministic work if that is the simplest implementation.
   - C. When domains are independently owned and can agree on versioned messaging, ownership, and consistency rules.
   - D. Execute a typed deterministic operation inside the main process.
9. **When would you choose the second approach?**
   - A. Helps isolate responsibilities, but adds context mapping and failure handling.
   - B. The specialist sees the visitor's unrelated notes. Explicitly map only fields needed by the specialist.
   - C. The worker's result returns to the supervisor, which keeps responsibility for the overall task.
   - D. Give each worker a minimal typed input and merge only its verified result fields.
10. **How would you diagnose context leakage?**
   - A. A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.
   - B. The specialist sees the visitor's unrelated notes. Explicitly map only fields needed by the specialist.
   - C. No. The specialist abstraction can wrap deterministic work if that is the simplest implementation.
   - D. Supervisors delegate to specialized supervisors or agents within bounded domains.

#### Conceptual questions

1. Does a sub-agent have to use an LLM?
2. How does a worker differ from an active handoff recipient?
3. What is hierarchical coordination?
4. When is decentralized coordination useful?
5. How do you prevent cross-agent context pollution?

#### Scenario-based questions

1. The happy path ends before artifact passes parent validation can be verified. What do you return?
2. An incident shows recursive overrun. How do you recover?
3. The request shape is valid but the current release shows authority creep. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A sub-agent is a bounded specialist invoked by a parent workflow or supervisor to perform part of a task.
2. B. Top-level goal and worker registry supply the facts the workflow evaluates.
3. C. Merge accepted result under supervisor. The output schema should let a caller distinguish it from retry within budget or retain incomplete status.
4. D. Delegation budget must fit within the remaining parent budget. The parent owns the aggregate outcome and may accept a child artifact only after validating its contract.
5. A. A workshop lead asks the equipment specialist for a compatibility check while retaining responsibility for the overall event plan.
6. B. Identify a genuine independent capability, scope boundary, or context limit that justifies delegation.
7. C. Invoke the specialist with isolated working state or explicitly shared fields through an adapter.
8. D. Execute a typed deterministic operation inside the main process.
9. A. Helps isolate responsibilities, but adds context mapping and failure handling.
10. B. The specialist sees the visitor's unrelated notes. Explicitly map only fields needed by the specialist.

**Conceptual**

1. No. The specialist abstraction can wrap deterministic work if that is the simplest implementation.
2. The worker's result returns to the supervisor, which keeps responsibility for the overall task.
3. Supervisors delegate to specialized supervisors or agents within bounded domains.
4. When domains are independently owned and can agree on versioned messaging, ownership, and consistency rules.
5. Give each worker a minimal typed input and merge only its verified result fields.

**Scenario-based**

1. Keep the supervisor responsible for final output and test the simpler single-workflow baseline. Keep the reason visible to callers.
2. A child spawns more workers than allowed. Reserve a shared budget and cap delegation depth and fan-out.
3. Give separate scoped tools and recheck authorization at the resource. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review explicit workflow control and state. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Study shared and isolated state schemas. [LangGraph subgraphs](https://docs.langchain.com/oss/python/langgraph/use-subgraphs).
- Compare orchestrator-worker versus simpler controls. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).

---

## 6.5 Agent-to-Agent Communication (A2A)

### 1. Introduction

Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.

A client discovers a configured agent's Agent Card, uses an agreed binding and version, and sends messages or tracks tasks and artifacts without exposing the remote agent's implementation.

**Analogy.** A local team contacts a partner desk using a published service directory and receives an acknowledgment or a tracked work item.

> 💡 **In Hinglish**
> A2A remote agent ko kaam dene aur status ya artifact lene ka protocol hai. Trust aur authorization app enforce karti hai.

### 2. Why Is It Required?

Independent teams may use different runtimes and authentication boundaries. A shared protocol helps clients discover skills, dispatch typed messages, follow long-running work, and consume outputs. Model Context Protocol (MCP) commonly exposes contextual resources and executable tools to a host. A2A centers on communication with another agent as a service, and a system can use both.

### 3. Prerequisites

- Review Sub-agents and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **validate skill and dispatch message** step needs.

### 4. Internal Working

1. Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version.
2. Authenticate both the service and the originating caller as required, then authorize the requested skill.
3. Send a message with correlation context and stable business operation identity when deduplication matters.
4. Handle an immediate message or track a task through negotiated updates, with expiry and cancellation rules.
5. Validate result data and artifact permissions. Treat remote results as external evidence, and reconcile unknown delivery outcomes.

**Calculation or invariant.** A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Configured client and authorized Agent Card] --> B[Validate skill and dispatch message]
    B --> C{Immediate reply or trackable task?}
    C -->|Yes| D[Consume authorized agent result]
    C -->|No| E[Retry safely or reconcile task state]
```

The first node receives **configured client and authorized agent card**. The **validate skill and dispatch message** step evaluates the state and selects a branch. Consumers can distinguish **consume authorized agent result** from **retry safely or reconcile task state** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Direct RPC | Call a known endpoint with an application-specific contract. | Simpler for one internal stable service, but discovery and task semantics must be implemented separately. |
| Agent2Agent | Use standardized cards, messages, tasks, and artifacts across compatible agents. | Useful for remote interoperability. Requires trusted service configuration and lifecycle integration. |
| Model Context Protocol | Expose callable tools, readable resources, or reusable prompts to a host. | Suits tool and context integration. Can coexist with agent task coordination. |

### 7. Real-World Example

A fictional workshop directory agent claims a room-status skill. A configured client resolves its card and asks about R-01. The SDK server returns a direct agent message because the lookup completes immediately. Longer-running work can return a task handle and deliver status or artifacts through supported operations.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `a2a_communication.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
DIRECTORY = {"R-01": "available", "R-02": "reserved"}


def run(payload):
    room = payload["room"]
    return {"skill": "room_status", "room": room,
            "status": DIRECTORY.get(room, "unknown")}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `a2a_communication.json`.

```json
{
  "room": "R-01"
}
```

```powershell
Get-Content -Raw a2a_communication.json | .\.venv\Scripts\python.exe a2a_communication.py
```

Expected result:

```json
{
  "skill": "room_status",
  "room": "R-01",
  "status": "available"
}
```

The scratch example runs the remote capability's domain function with a fictional room ID. It returns the typed status without network semantics. The SDK lab adds Agent Card discovery, a real request binding, and response validation around the same function.

### 9. Framework-Based Implementation

Use official A2A SDK `1.4.1` with the HTTP server extra and HTTPX `0.29.0`. Save as `a2a_communication_graph.py` alongside Section 8. The client calls a real SDK Agent Card route and A2A JavaScript Object Notation Remote Procedure Call (JSON-RPC) interface through HTTPX's local Asynchronous Server Gateway Interface (ASGI) transport. The in-process loopback requires no external server or credentials. [Official Python SDK](https://github.com/a2aproject/a2a-python) · [Release pin](https://pypi.org/project/a2a-sdk/1.4.1/)

```python
import asyncio
import json
import sys
from uuid import uuid4

import httpx
from a2a.client import A2ACardResolver, ClientConfig, ClientFactory
from a2a.server.agent_execution import AgentExecutor, RequestContext
from a2a.server.events import EventQueue
from a2a.server.request_handlers import DefaultRequestHandler
from a2a.server.routes import create_agent_card_routes, create_jsonrpc_routes
from a2a.server.tasks import InMemoryTaskStore
from a2a.types import (
    AgentCapabilities, AgentCard, AgentInterface, AgentSkill,
    Message, Part, Role, SendMessageRequest,
)
from starlette.applications import Starlette

from a2a_communication import run

ORIGIN = "http://workshop.test"


class DirectoryExecutor(AgentExecutor):
    async def execute(self, context: RequestContext, event_queue: EventQueue) -> None:
        result = run({"room": context.get_user_input()})
        reply = Message(message_id=uuid4().hex, role=Role.ROLE_AGENT,
                        parts=[Part(text=json.dumps(result))])
        await event_queue.enqueue_event(reply)

    async def cancel(self, context: RequestContext, event_queue: EventQueue) -> None:
        raise RuntimeError("this synchronous fixture has no cancellable task")


def build_app():
    card = AgentCard(
        name="Fictional Workshop Directory", description="Read a fictional room status.",
        version="1.0.0", capabilities=AgentCapabilities(),
        default_input_modes=["text/plain"], default_output_modes=["text/plain"],
        supported_interfaces=[AgentInterface(
            url=ORIGIN + "/rpc", protocol_binding="JSONRPC", protocol_version="1.0"
        )],
        skills=[AgentSkill(id="room_status", name="Room status",
                           description="Check a fictional room ID.", tags=["rooms"])],
    )
    handler = DefaultRequestHandler(DirectoryExecutor(), InMemoryTaskStore(), card)
    return Starlette(routes=[
        *create_agent_card_routes(card), *create_jsonrpc_routes(handler, "/rpc"),
    ])


async def request_room(room: str) -> dict:
    transport = httpx.ASGITransport(app=build_app())
    async with httpx.AsyncClient(transport=transport, base_url=ORIGIN) as http:
        card = await A2ACardResolver(http, ORIGIN).get_agent_card()
        if "room_status" not in {skill.id for skill in card.skills}:
            raise RuntimeError("room_status was not advertised")
        client = ClientFactory(ClientConfig(httpx_client=http, streaming=False)).create(card)
        request = SendMessageRequest(message=Message(
            message_id=uuid4().hex, role=Role.ROLE_USER, parts=[Part(text=room)]
        ))
        responses = [response async for response in client.send_message(request)]
        if len(responses) != 1 or not responses[0].HasField("message"):
            raise RuntimeError("expected one immediate agent message")
        return json.loads(responses[0].message.parts[0].text)


if __name__ == "__main__":
    print(json.dumps(asyncio.run(request_room(json.load(sys.stdin)["room"])), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "a2a-sdk[http-server]==1.4.1" "httpx==0.29.0"
Get-Content -Raw a2a_communication.json | .\.venv\Scripts\python.exe a2a_communication_graph.py
```

The expected result matches Section 8. The SDK lab deliberately uses a direct response. For long-running tasks, implement durable task storage and test status, cancellation, and artifact access over the chosen binding.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Discovery | Configure approved service origins and track interface revisions. Agent metadata informs routing without overriding access checks. |
| Authentication | Control credentials outside message content and enforce tenant-aware authorization per skill, task, and artifact. |
| Durability | Persist correlation and task IDs, idempotency records, status and artifact metadata, and cancellation intent. |
| Operations | Measure discovery failures, delivery and completion latency, retries, disconnects, and artifact validation errors. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The scratch example runs the remote capability's domain function with a fictional room ID.
2. It returns the typed status without network semantics.
3. The SDK lab adds Agent Card discovery, a real request binding, and response validation around the same function.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Binding mismatch | A client expects a transport absent from the card. | Validate supported binding and version before dispatch. |
| Spoofed discovery | An unapproved service supplies a plausible Agent Card. | Restrict origins, verify service identity, and use trusted discovery configuration. |
| Duplicate remote work | A timeout leads to submitting the same effect twice. | Use stable business operation identity and reconcile task state with the server. |
| Lost updates | A stream drops an event during a reconnect. | Use status reads or supported replay and reconcile with the latest authoritative state. |
| Unusable artifact | A result link references another tenant's private object. | Bind artifact visibility to scoped authorization and validate the recipient's access. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A client discovers a configured agent's Agent Card, uses an agreed binding and version, and sends messages or tracks tasks and artifacts without exposing the remote agent's implementation. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Simpler for one internal stable service, but discovery and task semantics must be implemented separately. **Security and maintainability.** Configure approved service origins and track interface revisions. Agent metadata informs routing without overriding access checks. As the workflow scales, compare this design with model context protocol using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Direct RPC | Simpler for one internal stable service, but discovery and task semantics must be implemented separately. |
| Dynamic or distributed operation | Model Context Protocol | Suits tool and context integration. Can coexist with agent task coordination. |

### 15. Best Practices and Common Mistakes

- Authenticate both the service and the originating caller as required, then authorize the requested skill.
- Handle an immediate message or track a task through negotiated updates, with expiry and cancellation rules.
- Use stable business operation identity and reconcile task state with the server.
- Bind artifact visibility to scoped authorization and validate the recipient's access.
- Configure approved service origins and track interface revisions. Agent metadata informs routing without overriding access checks.
- Keep retry safely or reconcile task state visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is agent-to-agent communication (a2a)?** Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.
2. **What is the input to the lab?** Configured client and authorized Agent Card supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Consume authorized agent result. The output schema should let a caller distinguish it from retry safely or reconcile task state.
4. **What rule decides the main branch?** A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.
5. **How would you explain the idea with an analogy?** A local team contacts a partner desk using a published service directory and receives an acknowledgment or a tracked work item.

#### Intermediate

1. **What should happen before applying this operation?** Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version.
2. **Which state or observation should the next stage receive?** Send a message with correlation context and stable business operation identity when deduplication matters.
3. **How does the simpler implementation work?** Call a known endpoint with an application-specific contract.
4. **When would you choose the second approach?** Useful for remote interoperability. Requires trusted service configuration and lifecycle integration.
5. **How would you diagnose binding mismatch?** A client expects a transport absent from the card. Validate supported binding and version before dispatch.

#### Advanced

1. **What is an Agent Card?** A discovery document describing an agent's metadata, interfaces, supported capabilities, and skills.
2. **When can A2A return a Message rather than a Task?** A supported direct response can complete immediately without a tracked multi-step task.
3. **What is an artifact?** Output associated with a task, with access and lifecycle semantics controlled by the service.
4. **What overlaps between A2A and MCP?** Both help systems integrate capabilities, but they offer different organizing abstractions and can be used together.
5. **How do you recover from a disconnected status stream?** Consult supported task status or event replay and reconcile against an authoritative task record.

#### Scenario-based

1. **The happy path ends before immediate reply or trackable task can be verified. What do you return?** Validate result data and artifact permissions. Treat remote results as external evidence, and reconcile unknown delivery outcomes. Keep the reason visible to callers.
2. **An incident shows spoofed discovery. How do you recover?** An unapproved service supplies a plausible Agent Card. Restrict origins, verify service identity, and use trusted discovery configuration.
3. **The request shape is valid but the current release shows lost updates. What should you test?** Use status reads or supported replay and reconcile with the latest authoritative state. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version. Authenticate both the service and the originating caller as required, then authorize the requested skill. Keep the evaluated facts attached to each work item. Send a message with correlation context and stable business operation identity when deduplication matters. Handle an immediate message or track a task through negotiated updates, with expiry and cancellation rules. Validate result data and artifact permissions. Treat remote results as external evidence, and reconcile unknown delivery outcomes.
2. **Upgrade the lab for a multi-tenant production deployment.** Configure approved service origins and track interface revisions. Agent metadata informs routing without overriding access checks. Control credentials outside message content and enforce tenant-aware authorization per skill, task, and artifact. Persist correlation and task IDs, idempotency records, status and artifact metadata, and cancellation intent. Measure discovery failures, delivery and completion latency, retries, disconnects, and artifact validation errors. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A client discovers a configured agent's Agent Card, uses an agreed binding and version, and sends messages or tracks tasks and artifacts without exposing the remote agent's implementation. Authenticate both the service and the originating caller as required, then authorize the requested skill.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Binding mismatch | Look for A client expects a transport absent from the card. | Validate supported binding and version before dispatch. |
| Intermediate | Reproduce: Spoofed discovery | Look for An unapproved service supplies a plausible Agent Card. | Restrict origins, verify service identity, and use trusted discovery configuration. |
| Advanced | Reproduce: Duplicate remote work | Look for A timeout leads to submitting the same effect twice. | Use stable business operation identity and reconcile task state with the server. |
| Debugging | Reproduce: Lost updates | Look for A stream drops an event during a reconnect. | Use status reads or supported replay and reconcile with the latest authoritative state. |
| Production | Reproduce: Unusable artifact | Look for A result link references another tenant's private object. | Bind artifact visibility to scoped authorization and validate the recipient's access. |

**Solutions**

1. Build a fixture for this boundary. Validate supported binding and version before dispatch. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Restrict origins, verify service identity, and use trusted discovery configuration. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use stable business operation identity and reconcile task state with the server. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Use status reads or supported replay and reconcile with the latest authoritative state. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Bind artifact visibility to scoped authorization and validate the recipient's access. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.
- A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.
- What is agent-to-agent communication (a2a)? Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.
- What is the input to the lab? Configured client and authorized Agent Card supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Consume authorized agent result. The output schema should let a caller distinguish it from retry safely or reconcile task state.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version → Authenticate both the service and the originating caller as required, then authorize the requested skill → Send a message with correlation context and stable business operation identity when deduplication matters → Handle an immediate message or track a task through negotiated updates, with expiry and cancellation rules → Validate result data and artifact permissions

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is agent-to-agent communication (a2a)?**
   - A. Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.
   - B. Configured client and authorized Agent Card supply the facts the workflow evaluates.
   - C. A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.
   - D. Send a message with correlation context and stable business operation identity when deduplication matters.
2. **What is the input to the lab?**
   - A. Call a known endpoint with an application-specific contract.
   - B. Configured client and authorized Agent Card supply the facts the workflow evaluates.
   - C. Consume authorized agent result. The output schema should let a caller distinguish it from retry safely or reconcile task state.
   - D. A local team contacts a partner desk using a published service directory and receives an acknowledgment or a tracked work item.
3. **What observable outcome indicates the normal path?**
   - A. Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version.
   - B. Useful for remote interoperability. Requires trusted service configuration and lifecycle integration.
   - C. Consume authorized agent result. The output schema should let a caller distinguish it from retry safely or reconcile task state.
   - D. A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.
4. **What rule decides the main branch?**
   - A. A local team contacts a partner desk using a published service directory and receives an acknowledgment or a tracked work item.
   - B. Send a message with correlation context and stable business operation identity when deduplication matters.
   - C. A client expects a transport absent from the card. Validate supported binding and version before dispatch.
   - D. A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.
5. **How would you explain the idea with an analogy?**
   - A. A local team contacts a partner desk using a published service directory and receives an acknowledgment or a tracked work item.
   - B. Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version.
   - C. Call a known endpoint with an application-specific contract.
   - D. A discovery document describing an agent's metadata, interfaces, supported capabilities, and skills.
6. **What should happen before applying this operation?**
   - A. A supported direct response can complete immediately without a tracked multi-step task.
   - B. Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version.
   - C. Send a message with correlation context and stable business operation identity when deduplication matters.
   - D. Useful for remote interoperability. Requires trusted service configuration and lifecycle integration.
7. **Which state or observation should the next stage receive?**
   - A. A client expects a transport absent from the card. Validate supported binding and version before dispatch.
   - B. Output associated with a task, with access and lifecycle semantics controlled by the service.
   - C. Send a message with correlation context and stable business operation identity when deduplication matters.
   - D. Call a known endpoint with an application-specific contract.
8. **How does the simpler implementation work?**
   - A. Useful for remote interoperability. Requires trusted service configuration and lifecycle integration.
   - B. A discovery document describing an agent's metadata, interfaces, supported capabilities, and skills.
   - C. Both help systems integrate capabilities, but they offer different organizing abstractions and can be used together.
   - D. Call a known endpoint with an application-specific contract.
9. **When would you choose the second approach?**
   - A. Useful for remote interoperability. Requires trusted service configuration and lifecycle integration.
   - B. A client expects a transport absent from the card. Validate supported binding and version before dispatch.
   - C. A supported direct response can complete immediately without a tracked multi-step task.
   - D. Consult supported task status or event replay and reconcile against an authoritative task record.
10. **How would you diagnose binding mismatch?**
   - A. Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.
   - B. A client expects a transport absent from the card. Validate supported binding and version before dispatch.
   - C. A discovery document describing an agent's metadata, interfaces, supported capabilities, and skills.
   - D. Output associated with a task, with access and lifecycle semantics controlled by the service.

#### Conceptual questions

1. What is an Agent Card?
2. When can A2A return a Message rather than a Task?
3. What is an artifact?
4. What overlaps between A2A and MCP?
5. How do you recover from a disconnected status stream?

#### Scenario-based questions

1. The happy path ends before immediate reply or trackable task can be verified. What do you return?
2. An incident shows spoofed discovery. How do you recover?
3. The request shape is valid but the current release shows lost updates. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Agent-to-Agent (A2A), formally Agent2Agent, is an open protocol for interoperable communication with remote agents.
2. B. Configured client and authorized Agent Card supply the facts the workflow evaluates.
3. C. Consume authorized agent result. The output schema should let a caller distinguish it from retry safely or reconcile task state.
4. D. A published skill describes a capability. It does not authorize invoking it. The caller and service must agree on scope, binding, protocol compatibility, and effect recovery.
5. A. A local team contacts a partner desk using a published service directory and receives an acknowledgment or a tracked work item.
6. B. Discover the Agent Card from an approved origin or trusted registry and validate its interfaces, skills, and protocol version.
7. C. Send a message with correlation context and stable business operation identity when deduplication matters.
8. D. Call a known endpoint with an application-specific contract.
9. A. Useful for remote interoperability. Requires trusted service configuration and lifecycle integration.
10. B. A client expects a transport absent from the card. Validate supported binding and version before dispatch.

**Conceptual**

1. A discovery document describing an agent's metadata, interfaces, supported capabilities, and skills.
2. A supported direct response can complete immediately without a tracked multi-step task.
3. Output associated with a task, with access and lifecycle semantics controlled by the service.
4. Both help systems integrate capabilities, but they offer different organizing abstractions and can be used together.
5. Consult supported task status or event replay and reconcile against an authoritative task record.

**Scenario-based**

1. Validate result data and artifact permissions. Treat remote results as external evidence, and reconcile unknown delivery outcomes. Keep the reason visible to callers.
2. An unapproved service supplies a plausible Agent Card. Restrict origins, verify service identity, and use trusted discovery configuration.
3. Use status reads or supported replay and reconcile with the latest authoritative state. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review discovery, versions, tasks, messages, and artifacts. [Agent2Agent specification](https://a2a-protocol.org/latest/specification/).
- Inspect compatible transports, releases, and examples. [Official Python SDK](https://github.com/a2aproject/a2a-python).
- Trace the SDK's Agent Card, server, and client lifecycle. [A2A Python tutorial](https://a2a-protocol.org/latest/tutorials/python/).
- Compare host/client/server capability discovery. [Model Context Protocol](https://modelcontextprotocol.io/).

---

## 6.6 State Management

### 1. Introduction

State management defines what a run knows, where that information lives, and which transitions can change it.

Typed state and authorized versioned updates coordinate multiple nodes. Durable checkpoints make recovery possible when a process stops between steps.

**Analogy.** A project board records accepted work and its revision so another shift can resume without repeating the same assignment.

> 💡 **In Hinglish**
> State mein current facts aur version rakho. Replay pe completed effect dobara apply nahi hona chahiye.

### 2. Why Is It Required?

Request-local variables disappear on crashes. A shared dictionary can silently overwrite independent branch updates or carry private context into unrelated workers. Workflow state must support reliable mutation, verify causal order, isolate teams, and make recovery auditable.

### 3. Prerequisites

- Review Agent-to-Agent Communication and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **load committed snapshot and validate update** step needs.

### 4. Internal Working

1. Separate incoming request, execution checkpoint, durable domain record, and long-term memory.
2. Define a typed schema with ownership per field and reducers or conflict rules for shared state.
3. Resolve run identity from trusted context and compare expected revision before state-changing operations.
4. Commit the transition and event identity, then use checkpoint or journal on recovery.
5. Replay deterministic steps safely, reconcile uncertain effects, and migrate old state across schema versions.

**Calculation or invariant.** Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Run identity and versioned event] --> B[Load committed snapshot and validate update]
    B --> C{Transition legal and novel?}
    C -->|Yes| D[Commit state and event identity]
    C -->|No| E[Reject stale write or replay safely]
```

The first node receives **run identity and versioned event**. The **load committed snapshot and validate update** step evaluates the state and selects a branch. Consumers can distinguish **commit state and event identity** from **reject stale write or replay safely** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Isolated state | Give each worker local scratch state and return a typed artifact. | Strong isolation, with explicit mapping and merge work. |
| Shared graph state | Use typed channels and reducers for coordinated results. | Efficient across nodes, but reducers and concurrent writes require care. |
| Durable checkpoint or journal | Persist resumable state or versioned events in an authoritative store. | Supports recovery and audits, with storage, retention, and migration costs. |

### 7. Real-World Example

A fictional workshop tracks equipment units in a single run. A signed-off event adds two units at revision zero. A duplicate event applies no new inventory change, and a different event based on revision zero is rejected as stale. The local scratch example closes its database and reopens it for each event.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `state_management.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import json
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory


def initial():
    return {"units": 0, "revision": 0, "events": {}}


def transition(state, event):
    seen = state["events"].get(event["id"])
    if seen is not None:
        return state, "duplicate" if seen == event else "event_conflict"
    if event["expected_revision"] != state["revision"]:
        return state, "stale"
    return {
        "units": state["units"] + event["delta"],
        "revision": state["revision"] + 1,
        "events": {**state["events"], event["id"]: event},
    }, "applied"


def commit(database, event):
    with closing(sqlite3.connect(database)) as connection, connection:
        connection.execute("BEGIN IMMEDIATE")
        raw = connection.execute("SELECT snapshot FROM run").fetchone()[0]
        state, outcome = transition(json.loads(raw), event)
        if outcome == "applied":
            connection.execute("UPDATE run SET snapshot = ?", (json.dumps(state),))
        return outcome


def view(state, outcomes):
    return {"units": state["units"], "revision": state["revision"], "outcomes": outcomes}


def run(payload):
    with TemporaryDirectory() as location:
        database = Path(location) / "run.sqlite3"
        with closing(sqlite3.connect(database)) as connection, connection:
            connection.execute("CREATE TABLE run(snapshot TEXT NOT NULL)")
            connection.execute("INSERT INTO run VALUES (?)", (json.dumps(initial()),))
        outcomes = [commit(database, event) for event in payload["events"]]
        with closing(sqlite3.connect(database)) as connection:
            stored = json.loads(connection.execute("SELECT snapshot FROM run").fetchone()[0])
    return view(stored, outcomes)

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `state_management.json`.

```json
{
  "events": [
    {
      "id": "receive-1",
      "expected_revision": 0,
      "delta": 2
    },
    {
      "id": "receive-1",
      "expected_revision": 0,
      "delta": 2
    },
    {
      "id": "receive-2",
      "expected_revision": 0,
      "delta": 1
    }
  ]
}
```

```powershell
Get-Content -Raw state_management.json | .\.venv\Scripts\python.exe state_management.py
```

Expected result:

```json
{
  "units": 2,
  "revision": 1,
  "outcomes": [
    "applied",
    "duplicate",
    "stale"
  ]
}
```

The local SQLite transaction reads and updates one state row and embeds the event ledger in the same snapshot. A new connection handles each event, so process-local variables cannot account for the persisted result. The duplicate check runs before version checking to recognize a true replay. Production should keep an independently indexed event ledger and avoid unbounded snapshot growth.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` with `InMemorySaver` to restore graph state between invocations for the same thread. Save as `state_management_graph.py`. The fixture is single-process and sequential. For cross-process durability, use a production checkpointer such as `PostgresSaver` and a separate transactional domain ledger for externally visible effects. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from state_management import initial, transition, view


class State(TypedDict, total=False):
    event: dict
    snapshot: dict
    outcome: str


def apply_event(state: State) -> dict:
    snapshot, outcome = transition(state.get("snapshot", initial()), state["event"])
    return {"snapshot": snapshot, "outcome": outcome}


def run(payload):
    builder = StateGraph(State)
    builder.add_node("apply_event", apply_event)
    builder.add_edge(START, "apply_event")
    builder.add_edge("apply_event", END)
    graph = builder.compile(checkpointer=InMemorySaver())
    config = {"configurable": {"thread_id": "fictional-workshop-run"}}
    outcomes = []
    snapshot = initial()
    for event in payload["events"]:
        state = graph.invoke({"event": event}, config)
        snapshot = state["snapshot"]
        outcomes.append(state["outcome"])
    return view(snapshot, outcomes)


if __name__ == "__main__":
    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw state_management.json | .\.venv\Scripts\python.exe state_management_graph.py
```

The results match the scratch lab. In-process checkpointing preserves state across graph calls. It does not provide the cross-process durability of SQLite or PostgreSQL.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Persistence | Store run ID, schema version, state version, event identity, timestamps, and restart-safe artifact references. |
| Concurrency | Use expected-version updates for mutable records and define ordered or commutative reducers by field. |
| Recovery | Isolate external side effects behind idempotency and confirmation. Store events alongside state or use an outbox. |
| Privacy | Authorize access, redact routine telemetry, and define retention for snapshots, raw state, and indexes. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The local SQLite transaction reads and updates one state row and embeds the event ledger in the same snapshot.
2. A new connection handles each event, so process-local variables cannot account for the persisted result.
3. The duplicate check runs before version checking to recognize a true replay.
4. Production should keep an independently indexed event ledger and avoid unbounded snapshot growth.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Lost update | Two branch updates try to replace the same field. | Use a reducer or compare-and-set with a domain-specific conflict strategy. |
| Replayed effect | A resumed workflow sends a second notification. | Bind external effect identity to the operation and reconcile receipt state. |
| State leakage | A worker sees another tenant's run. | Authorize thread identity and isolate namespaces or scopes before loading snapshots. |
| Stale resume | An old event is accepted after a new revision. | Reject mismatched expected revisions and re-plan against current state. |
| Schema mismatch | Deployment cannot read existing checkpoint state. | Version schemas, test replays, and migrate old runs before removing compatibility. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Typed state and authorized versioned updates coordinate multiple nodes. Durable checkpoints make recovery possible when a process stops between steps. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Strong isolation, with explicit mapping and merge work. **Security and maintainability.** Store run ID, schema version, state version, event identity, timestamps, and restart-safe artifact references. As the workflow scales, compare this design with durable checkpoint or journal using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Isolated state | Strong isolation, with explicit mapping and merge work. |
| Dynamic or distributed operation | Durable checkpoint or journal | Supports recovery and audits, with storage, retention, and migration costs. |

### 15. Best Practices and Common Mistakes

- Define a typed schema with ownership per field and reducers or conflict rules for shared state.
- Commit the transition and event identity, then use checkpoint or journal on recovery.
- Authorize thread identity and isolate namespaces or scopes before loading snapshots.
- Version schemas, test replays, and migrate old runs before removing compatibility.
- Store run ID, schema version, state version, event identity, timestamps, and restart-safe artifact references.
- Keep reject stale write or replay safely visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is state management?** State management defines what a run knows, where that information lives, and which transitions can change it.
2. **What is the input to the lab?** Run identity and versioned event supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Commit state and event identity. The output schema should let a caller distinguish it from reject stale write or replay safely.
4. **What rule decides the main branch?** Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.
5. **How would you explain the idea with an analogy?** A project board records accepted work and its revision so another shift can resume without repeating the same assignment.

#### Intermediate

1. **What should happen before applying this operation?** Separate incoming request, execution checkpoint, durable domain record, and long-term memory.
2. **Which state or observation should the next stage receive?** Resolve run identity from trusted context and compare expected revision before state-changing operations.
3. **How does the simpler implementation work?** Give each worker local scratch state and return a typed artifact.
4. **When would you choose the second approach?** Efficient across nodes, but reducers and concurrent writes require care.
5. **How would you diagnose lost update?** Two branch updates try to replace the same field. Use a reducer or compare-and-set with a domain-specific conflict strategy.

#### Advanced

1. **How does workflow state differ from long-term memory?** Workflow state tracks one run's execution, while long-term memory stores selected reusable records beyond a run.
2. **What does a reducer do?** It combines updates according to a defined rule, such as appending branch results without overwriting each other.
3. **How does event sourcing differ from snapshot persistence?** Event sourcing treats ordered events as authoritative and derives state. Snapshots can store current state directly or accelerate replay.
4. **Can a checkpointer guarantee exactly-once remote effects?** A checkpoint does not control an independent remote service. Use stable effect IDs, authoritative receipts, and safe retries.
5. **What does optimistic concurrency assume?** It allows speculative reads but rejects a write if another writer changed the expected version.

#### Scenario-based

1. **The happy path ends before transition legal and novel can be verified. What do you return?** Replay deterministic steps safely, reconcile uncertain effects, and migrate old state across schema versions. Keep the reason visible to callers.
2. **An incident shows replayed effect. How do you recover?** A resumed workflow sends a second notification. Bind external effect identity to the operation and reconcile receipt state.
3. **The request shape is valid but the current release shows stale resume. What should you test?** Reject mismatched expected revisions and re-plan against current state. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Separate incoming request, execution checkpoint, durable domain record, and long-term memory. Define a typed schema with ownership per field and reducers or conflict rules for shared state. Keep the evaluated facts attached to each work item. Resolve run identity from trusted context and compare expected revision before state-changing operations. Commit the transition and event identity, then use checkpoint or journal on recovery. Replay deterministic steps safely, reconcile uncertain effects, and migrate old state across schema versions.
2. **Upgrade the lab for a multi-tenant production deployment.** Store run ID, schema version, state version, event identity, timestamps, and restart-safe artifact references. Use expected-version updates for mutable records and define ordered or commutative reducers by field. Isolate external side effects behind idempotency and confirmation. Store events alongside state or use an outbox. Authorize access, redact routine telemetry, and define retention for snapshots, raw state, and indexes. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Typed state and authorized versioned updates coordinate multiple nodes. Durable checkpoints make recovery possible when a process stops between steps. Define a typed schema with ownership per field and reducers or conflict rules for shared state.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Lost update | Look for Two branch updates try to replace the same field. | Use a reducer or compare-and-set with a domain-specific conflict strategy. |
| Intermediate | Reproduce: Replayed effect | Look for A resumed workflow sends a second notification. | Bind external effect identity to the operation and reconcile receipt state. |
| Advanced | Reproduce: State leakage | Look for A worker sees another tenant's run. | Authorize thread identity and isolate namespaces or scopes before loading snapshots. |
| Debugging | Reproduce: Stale resume | Look for An old event is accepted after a new revision. | Reject mismatched expected revisions and re-plan against current state. |
| Production | Reproduce: Schema mismatch | Look for Deployment cannot read existing checkpoint state. | Version schemas, test replays, and migrate old runs before removing compatibility. |

**Solutions**

1. Build a fixture for this boundary. Use a reducer or compare-and-set with a domain-specific conflict strategy. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Bind external effect identity to the operation and reconcile receipt state. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Authorize thread identity and isolate namespaces or scopes before loading snapshots. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Reject mismatched expected revisions and re-plan against current state. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Version schemas, test replays, and migrate old runs before removing compatibility. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- State management defines what a run knows, where that information lives, and which transitions can change it.
- Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.
- What is state management? State management defines what a run knows, where that information lives, and which transitions can change it.
- What is the input to the lab? Run identity and versioned event supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Commit state and event identity. The output schema should let a caller distinguish it from reject stale write or replay safely.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Separate incoming request, execution checkpoint, durable domain record, and long-term memory → Define a typed schema with ownership per field and reducers or conflict rules for shared state → Resolve run identity from trusted context and compare expected revision before state-changing operations → Commit the transition and event identity, then use checkpoint or journal on recovery → Replay deterministic steps safely, reconcile uncertain effects, and migrate old state across schema versions

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is state management?**
   - A. State management defines what a run knows, where that information lives, and which transitions can change it.
   - B. Run identity and versioned event supply the facts the workflow evaluates.
   - C. Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.
   - D. Resolve run identity from trusted context and compare expected revision before state-changing operations.
2. **What is the input to the lab?**
   - A. Give each worker local scratch state and return a typed artifact.
   - B. Run identity and versioned event supply the facts the workflow evaluates.
   - C. Commit state and event identity. The output schema should let a caller distinguish it from reject stale write or replay safely.
   - D. A project board records accepted work and its revision so another shift can resume without repeating the same assignment.
3. **What observable outcome indicates the normal path?**
   - A. Separate incoming request, execution checkpoint, durable domain record, and long-term memory.
   - B. Efficient across nodes, but reducers and concurrent writes require care.
   - C. Commit state and event identity. The output schema should let a caller distinguish it from reject stale write or replay safely.
   - D. Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.
4. **What rule decides the main branch?**
   - A. A project board records accepted work and its revision so another shift can resume without repeating the same assignment.
   - B. Resolve run identity from trusted context and compare expected revision before state-changing operations.
   - C. Two branch updates try to replace the same field. Use a reducer or compare-and-set with a domain-specific conflict strategy.
   - D. Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.
5. **How would you explain the idea with an analogy?**
   - A. A project board records accepted work and its revision so another shift can resume without repeating the same assignment.
   - B. Separate incoming request, execution checkpoint, durable domain record, and long-term memory.
   - C. Give each worker local scratch state and return a typed artifact.
   - D. Workflow state tracks one run's execution, while long-term memory stores selected reusable records beyond a run.
6. **What should happen before applying this operation?**
   - A. It combines updates according to a defined rule, such as appending branch results without overwriting each other.
   - B. Separate incoming request, execution checkpoint, durable domain record, and long-term memory.
   - C. Resolve run identity from trusted context and compare expected revision before state-changing operations.
   - D. Efficient across nodes, but reducers and concurrent writes require care.
7. **Which state or observation should the next stage receive?**
   - A. Two branch updates try to replace the same field. Use a reducer or compare-and-set with a domain-specific conflict strategy.
   - B. Event sourcing treats ordered events as authoritative and derives state. Snapshots can store current state directly or accelerate replay.
   - C. Resolve run identity from trusted context and compare expected revision before state-changing operations.
   - D. Give each worker local scratch state and return a typed artifact.
8. **How does the simpler implementation work?**
   - A. Efficient across nodes, but reducers and concurrent writes require care.
   - B. Workflow state tracks one run's execution, while long-term memory stores selected reusable records beyond a run.
   - C. A checkpoint does not control an independent remote service. Use stable effect IDs, authoritative receipts, and safe retries.
   - D. Give each worker local scratch state and return a typed artifact.
9. **When would you choose the second approach?**
   - A. Efficient across nodes, but reducers and concurrent writes require care.
   - B. Two branch updates try to replace the same field. Use a reducer or compare-and-set with a domain-specific conflict strategy.
   - C. It combines updates according to a defined rule, such as appending branch results without overwriting each other.
   - D. It allows speculative reads but rejects a write if another writer changed the expected version.
10. **How would you diagnose lost update?**
   - A. State management defines what a run knows, where that information lives, and which transitions can change it.
   - B. Two branch updates try to replace the same field. Use a reducer or compare-and-set with a domain-specific conflict strategy.
   - C. Workflow state tracks one run's execution, while long-term memory stores selected reusable records beyond a run.
   - D. Event sourcing treats ordered events as authoritative and derives state. Snapshots can store current state directly or accelerate replay.

#### Conceptual questions

1. How does workflow state differ from long-term memory?
2. What does a reducer do?
3. How does event sourcing differ from snapshot persistence?
4. Can a checkpointer guarantee exactly-once remote effects?
5. What does optimistic concurrency assume?

#### Scenario-based questions

1. The happy path ends before transition legal and novel can be verified. What do you return?
2. An incident shows replayed effect. How do you recover?
3. The request shape is valid but the current release shows stale resume. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. State management defines what a run knows, where that information lives, and which transitions can change it.
2. B. Run identity and versioned event supply the facts the workflow evaluates.
3. C. Commit state and event identity. The output schema should let a caller distinguish it from reject stale write or replay safely.
4. D. Apply a novel event only when expected_revision equals the current committed revision. An identical event replay returns a duplicate disposition. A reused event ID with changed input is a conflict.
5. A. A project board records accepted work and its revision so another shift can resume without repeating the same assignment.
6. B. Separate incoming request, execution checkpoint, durable domain record, and long-term memory.
7. C. Resolve run identity from trusted context and compare expected revision before state-changing operations.
8. D. Give each worker local scratch state and return a typed artifact.
9. A. Efficient across nodes, but reducers and concurrent writes require care.
10. B. Two branch updates try to replace the same field. Use a reducer or compare-and-set with a domain-specific conflict strategy.

**Conceptual**

1. Workflow state tracks one run's execution, while long-term memory stores selected reusable records beyond a run.
2. It combines updates according to a defined rule, such as appending branch results without overwriting each other.
3. Event sourcing treats ordered events as authoritative and derives state. Snapshots can store current state directly or accelerate replay.
4. A checkpoint does not control an independent remote service. Use stable effect IDs, authoritative receipts, and safe retries.
5. It allows speculative reads but rejects a write if another writer changed the expected version.

**Scenario-based**

1. Replay deterministic steps safely, reconcile uncertain effects, and migrate old state across schema versions. Keep the reason visible to callers.
2. A resumed workflow sends a second notification. Bind external effect identity to the operation and reconcile receipt state.
3. Reject mismatched expected revisions and re-plan against current state. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review thread-scoped checkpoints and persisted state. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence).
- Review connection lifetimes and local transaction behavior. [Python SQLite](https://docs.python.org/3/library/sqlite3.html).
- Study concurrent transactions and retry semantics. [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html).

---

## 6.7 Parallel Execution

### 1. Introduction

Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.

Fan-out and fan-in dispatch independent jobs with bounded concurrency and deterministic merging. Each branch needs its own deadline, isolation, and failure disposition.

**Analogy.** Two workshop staff independently verify lighting and audio before a third combines the readiness reports.

> 💡 **In Hinglish**
> Independent tasks saath chal sakte hain. Fan-in pe failures aur result order explicitly handle karo.

### 2. Why Is It Required?

Checking several independent services serially can add avoidable latency. Unbounded fan-out can overload dependencies and make partial failures difficult to recover. Bound concurrency and define whether the join requires every branch, a quorum, or a partial result. Make consumer-visible ordering stable even when completion order varies.

### 3. Prerequisites

- Review State Management and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **bound fan-out and run workers** step needs.

### 4. Internal Working

1. Determine which branches have no required ordering or shared side-effect dependency.
2. Allocate a concurrency limit and per-branch time and cost budgets before dispatch.
3. Run independent work through async tasks, a graph super-step, or a distributed queue.
4. Collect stable branch identities and typed statuses and apply a merge or reducer policy.
5. Handle failures and cancellation explicitly, then log actual fan-out, tail latency, and partial results.

**Calculation or invariant.** With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Independent jobs and deadline] --> B[Bound fan-out and run workers]
    B --> C{Join has required accepted outputs?}
    C -->|Yes| D[Merge typed results in stable order]
    C -->|No| E[Return partial or cancel and reconcile]
```

The first node receives **independent jobs and deadline**. The **bound fan-out and run workers** step evaluates the state and selects a branch. Consumers can distinguish **merge typed results in stable order** from **return partial or cancel and reconcile** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Async I/O | Use one event loop for overlapping waits with a bounded semaphore or task group. | Good for network waits. CPU-heavy work blocks without appropriate isolation. |
| Graph fan-out and fan-in | Schedule parallel branches and merge with reducers or an explicit join. | Useful for visible workflow state and partial-outcome policy. |
| Distributed queue | Publish tasks to a broker for workers and aggregate results using a coordinated join. | Good across processes and machines, with delivery duplication, backend, and orchestration costs. |

### 7. Real-World Example

A fictional event needs audio and lighting checks. Audio succeeds and lighting returns a simulated failure. Both branch outcomes appear in stable order and the parent marks partial completion, preserving the audio result for diagnosis.

The examples use fictional workshop and community services. In banking support, enterprise retrieval, tender review, and e-commerce, apply the same boundaries around who owns work, what evidence can cross a boundary, and which failure is visible to a caller.

### 8. Implementation From Scratch

💻 Save as `parallel_execution.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import asyncio


def validate_jobs(payload):
    jobs = payload["jobs"]
    ids = [job["id"] for job in jobs]
    if len(set(ids)) != len(ids):
        raise ValueError("job IDs must be unique")
    cap = payload["max_parallel"]
    if type(cap) is not int or cap < 1:
        raise ValueError("max_parallel must be positive")
    return jobs, cap


def inspect_job(job):
    return {"id": job["id"], "status": "failed" if job.get("fail") else "ok"}


def join(results):
    ordered = sorted(results, key=lambda item: item["id"])
    failures = sum(item["status"] != "ok" for item in ordered)
    if not failures:
        status = "completed"
    elif failures == len(ordered):
        status = "failed"
    else:
        status = "partial"
    return {"status": status, "results": ordered}


async def gather_checks(jobs, cap):
    gate = asyncio.Semaphore(cap)

    async def check(job):
        async with gate:
            await asyncio.sleep(0)
            return inspect_job(job)

    async with asyncio.TaskGroup() as group:
        work = [group.create_task(check(job)) for job in jobs]
    return join([task.result() for task in work])


def run(payload):
    return asyncio.run(gather_checks(*validate_jobs(payload)))

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `parallel_execution.json`.

```json
{
  "max_parallel": 2,
  "jobs": [
    {
      "id": "lighting",
      "fail": true
    },
    {
      "id": "audio"
    }
  ]
}
```

```powershell
Get-Content -Raw parallel_execution.json | .\.venv\Scripts\python.exe parallel_execution.py
```

Expected result:

```json
{
  "status": "partial",
  "results": [
    {
      "id": "audio",
      "status": "ok"
    },
    {
      "id": "lighting",
      "status": "failed"
    }
  ]
}
```

Validate unique branch identities and a positive concurrency cap. Async tasks acquire the semaphore, yield to simulate an asynchronous boundary, and produce typed branch results. The join sorts by ID, marks a mix of successful and failed checks as partial, and returns failed if all checks fail. An explicitly empty job list completes with no checks. Unexpected uncaught exceptions follow TaskGroup cancellation rules; the simulated domain failure stays an ordinary result.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` with `Send` for dynamic fan-out, a result reducer, and a collection node. Save as `parallel_execution_graph.py`. The graph runs the same fixture and outputs its verified combined result. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import operator
import sys
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import Send
from parallel_execution import inspect_job, join, validate_jobs


class State(TypedDict, total=False):
    jobs: list[dict]
    results: Annotated[list[dict], operator.add]
    outcome: dict


def distribute(state: State):
    return [Send("work", job) for job in state["jobs"]] or "collect"


def work(job: dict) -> dict:
    return {"results": [inspect_job(job)]}


def collect(state: State) -> dict:
    return {"outcome": join(state.get("results", []))}


if __name__ == "__main__":
    jobs, cap = validate_jobs(json.load(sys.stdin))
    builder = StateGraph(State)
    builder.add_node("work", work)
    builder.add_node("collect", collect)
    builder.add_conditional_edges(START, distribute, ["work", "collect"])
    builder.add_edge("work", "collect")
    builder.add_edge("collect", END)
    final = builder.compile().invoke({"jobs": jobs}, config={"max_concurrency": cap})
    print(json.dumps(final["outcome"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw parallel_execution.json | .\.venv\Scripts\python.exe parallel_execution_graph.py
```

The reducer combines independent results, and the collection step reorders them deterministically. The graph's local concurrency limit does not cap requests across multiple application processes. A deployment needs shared quotas or a broker-controlled worker pool.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Scheduling | Distinguish async I/O from worker process concurrency, and bound queue depth and per-tenant fan-out. |
| Reliability | Store branch statuses and receipts by run and logical branch ID; decide which exceptional failures require cancellation. |
| Celery | Configure broker and result backend, JSON serializers where appropriate, retry and late acknowledgment policy, and idempotent tasks. |
| Monitoring | Measure branch completion, join timeout, partial-success count, latency, scheduling overhead, and duplicate deliveries. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Validate unique branch identities and a positive concurrency cap.
2. Async tasks acquire the semaphore, yield to simulate an asynchronous boundary, and produce typed branch results.
3. The join sorts by ID, marks a mix of successful and failed checks as partial, and returns failed if all checks fail. An explicitly empty job list completes with no checks.
4. Unexpected uncaught exceptions follow TaskGroup cancellation rules; the simulated domain failure stays an ordinary result.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Unsafe shared state | Two branch writes collide or silently overwrite. | Return independent records and merge with a deterministic reducer. |
| Fan-out surge | A request sends too many concurrent downstream calls. | Cap width and use backpressure and tenant-aware limits. |
| Partial failure mistaken for success | One worker fails but the aggregate reports ready. | Preserve all statuses and apply explicit join policy. |
| Duplicate distributed delivery | A retried message creates another side effect. | Use stable task identity and idempotent worker writes. |
| Join stalls | A missing branch result leaves the run pending indefinitely. | Use per-branch deadlines, a join timeout, and a clear recovery rule. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Fan-out and fan-in dispatch independent jobs with bounded concurrency and deterministic merging. Each branch needs its own deadline, isolation, and failure disposition. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Good for network waits. CPU-heavy work blocks without appropriate isolation. **Security and maintainability.** Distinguish async I/O from worker process concurrency, and bound queue depth and per-tenant fan-out. As the workflow scales, compare this design with distributed queue using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Async I/O | Good for network waits. CPU-heavy work blocks without appropriate isolation. |
| Dynamic or distributed operation | Distributed queue | Good across processes and machines, with delivery duplication, backend, and orchestration costs. |

### 15. Best Practices and Common Mistakes

- Allocate a concurrency limit and per-branch time and cost budgets before dispatch.
- Collect stable branch identities and typed statuses and apply a merge or reducer policy.
- Preserve all statuses and apply explicit join policy.
- Use per-branch deadlines, a join timeout, and a clear recovery rule.
- Distinguish async I/O from worker process concurrency, and bound queue depth and per-tenant fan-out.
- Keep return partial or cancel and reconcile visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is parallel execution?** Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.
2. **What is the input to the lab?** Independent jobs and deadline supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Merge typed results in stable order. The output schema should let a caller distinguish it from return partial or cancel and reconcile.
4. **What rule decides the main branch?** With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.
5. **How would you explain the idea with an analogy?** Two workshop staff independently verify lighting and audio before a third combines the readiness reports.

#### Intermediate

1. **What should happen before applying this operation?** Determine which branches have no required ordering or shared side-effect dependency.
2. **Which state or observation should the next stage receive?** Run independent work through async tasks, a graph super-step, or a distributed queue.
3. **How does the simpler implementation work?** Use one event loop for overlapping waits with a bounded semaphore or task group.
4. **When would you choose the second approach?** Useful for visible workflow state and partial-outcome policy.
5. **How would you diagnose unsafe shared state?** Two branch writes collide or silently overwrite. Return independent records and merge with a deterministic reducer.

#### Advanced

1. **How do concurrency and parallelism differ?** Concurrency overlaps progress among tasks, while parallelism executes work simultaneously on separate execution resources.
2. **When is fan-out unsafe?** When branches depend on each other's state, compete for scarce shared writes, or can duplicate an effect.
3. **What is a reducer in a parallel graph?** A function deciding how simultaneous branch updates combine for a shared state field.
4. **How does a Celery chord differ from a group?** A group dispatches tasks, while a chord also schedules a callback after the group succeeds with the results.
5. **Why use stable branch IDs?** They support result sorting, deduplication, idempotent reconciliation, and failure attribution.

#### Scenario-based

1. **The happy path ends before join has required accepted outputs can be verified. What do you return?** Handle failures and cancellation explicitly, then log actual fan-out, tail latency, and partial results. Keep the reason visible to callers.
2. **An incident shows fan-out surge. How do you recover?** A request sends too many concurrent downstream calls. Cap width and use backpressure and tenant-aware limits.
3. **The request shape is valid but the current release shows duplicate distributed delivery. What should you test?** Use stable task identity and idempotent worker writes. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Determine which branches have no required ordering or shared side-effect dependency. Allocate a concurrency limit and per-branch time and cost budgets before dispatch. Keep the evaluated facts attached to each work item. Run independent work through async tasks, a graph super-step, or a distributed queue. Collect stable branch identities and typed statuses and apply a merge or reducer policy. Handle failures and cancellation explicitly, then log actual fan-out, tail latency, and partial results.
2. **Upgrade the lab for a multi-tenant production deployment.** Distinguish async I/O from worker process concurrency, and bound queue depth and per-tenant fan-out. Store branch statuses and receipts by run and logical branch ID; decide which exceptional failures require cancellation. Configure broker and result backend, JSON serializers where appropriate, retry and late acknowledgment policy, and idempotent tasks. Measure branch completion, join timeout, partial-success count, latency, scheduling overhead, and duplicate deliveries. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Fan-out and fan-in dispatch independent jobs with bounded concurrency and deterministic merging. Each branch needs its own deadline, isolation, and failure disposition. Allocate a concurrency limit and per-branch time and cost budgets before dispatch.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Unsafe shared state | Look for Two branch writes collide or silently overwrite. | Return independent records and merge with a deterministic reducer. |
| Intermediate | Reproduce: Fan-out surge | Look for A request sends too many concurrent downstream calls. | Cap width and use backpressure and tenant-aware limits. |
| Advanced | Reproduce: Partial failure mistaken for success | Look for One worker fails but the aggregate reports ready. | Preserve all statuses and apply explicit join policy. |
| Debugging | Reproduce: Duplicate distributed delivery | Look for A retried message creates another side effect. | Use stable task identity and idempotent worker writes. |
| Production | Reproduce: Join stalls | Look for A missing branch result leaves the run pending indefinitely. | Use per-branch deadlines, a join timeout, and a clear recovery rule. |

**Solutions**

1. Build a fixture for this boundary. Return independent records and merge with a deterministic reducer. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Cap width and use backpressure and tenant-aware limits. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Preserve all statuses and apply explicit join policy. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Use stable task identity and idempotent worker writes. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use per-branch deadlines, a join timeout, and a clear recovery rule. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.
- With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.
- What is parallel execution? Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.
- What is the input to the lab? Independent jobs and deadline supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Merge typed results in stable order. The output schema should let a caller distinguish it from return partial or cancel and reconcile.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Determine which branches have no required ordering or shared side-effect dependency → Allocate a concurrency limit and per-branch time and cost budgets before dispatch → Run independent work through async tasks, a graph super-step, or a distributed queue → Collect stable branch identities and typed statuses and apply a merge or reducer policy → Handle failures and cancellation explicitly, then log actual fan-out, tail latency, and partial results

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is parallel execution?**
   - A. Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.
   - B. Independent jobs and deadline supply the facts the workflow evaluates.
   - C. With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.
   - D. Run independent work through async tasks, a graph super-step, or a distributed queue.
2. **What is the input to the lab?**
   - A. Use one event loop for overlapping waits with a bounded semaphore or task group.
   - B. Independent jobs and deadline supply the facts the workflow evaluates.
   - C. Merge typed results in stable order. The output schema should let a caller distinguish it from return partial or cancel and reconcile.
   - D. Two workshop staff independently verify lighting and audio before a third combines the readiness reports.
3. **What observable outcome indicates the normal path?**
   - A. Determine which branches have no required ordering or shared side-effect dependency.
   - B. Useful for visible workflow state and partial-outcome policy.
   - C. Merge typed results in stable order. The output schema should let a caller distinguish it from return partial or cancel and reconcile.
   - D. With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.
4. **What rule decides the main branch?**
   - A. Two workshop staff independently verify lighting and audio before a third combines the readiness reports.
   - B. Run independent work through async tasks, a graph super-step, or a distributed queue.
   - C. Two branch writes collide or silently overwrite. Return independent records and merge with a deterministic reducer.
   - D. With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.
5. **How would you explain the idea with an analogy?**
   - A. Two workshop staff independently verify lighting and audio before a third combines the readiness reports.
   - B. Determine which branches have no required ordering or shared side-effect dependency.
   - C. Use one event loop for overlapping waits with a bounded semaphore or task group.
   - D. Concurrency overlaps progress among tasks, while parallelism executes work simultaneously on separate execution resources.
6. **What should happen before applying this operation?**
   - A. When branches depend on each other's state, compete for scarce shared writes, or can duplicate an effect.
   - B. Determine which branches have no required ordering or shared side-effect dependency.
   - C. Run independent work through async tasks, a graph super-step, or a distributed queue.
   - D. Useful for visible workflow state and partial-outcome policy.
7. **Which state or observation should the next stage receive?**
   - A. Two branch writes collide or silently overwrite. Return independent records and merge with a deterministic reducer.
   - B. A function deciding how simultaneous branch updates combine for a shared state field.
   - C. Run independent work through async tasks, a graph super-step, or a distributed queue.
   - D. Use one event loop for overlapping waits with a bounded semaphore or task group.
8. **How does the simpler implementation work?**
   - A. Useful for visible workflow state and partial-outcome policy.
   - B. Concurrency overlaps progress among tasks, while parallelism executes work simultaneously on separate execution resources.
   - C. A group dispatches tasks, while a chord also schedules a callback after the group succeeds with the results.
   - D. Use one event loop for overlapping waits with a bounded semaphore or task group.
9. **When would you choose the second approach?**
   - A. Useful for visible workflow state and partial-outcome policy.
   - B. Two branch writes collide or silently overwrite. Return independent records and merge with a deterministic reducer.
   - C. When branches depend on each other's state, compete for scarce shared writes, or can duplicate an effect.
   - D. They support result sorting, deduplication, idempotent reconciliation, and failure attribution.
10. **How would you diagnose unsafe shared state?**
   - A. Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.
   - B. Two branch writes collide or silently overwrite. Return independent records and merge with a deterministic reducer.
   - C. Concurrency overlaps progress among tasks, while parallelism executes work simultaneously on separate execution resources.
   - D. A function deciding how simultaneous branch updates combine for a shared state field.

#### Conceptual questions

1. How do concurrency and parallelism differ?
2. When is fan-out unsafe?
3. What is a reducer in a parallel graph?
4. How does a Celery chord differ from a group?
5. Why use stable branch IDs?

#### Scenario-based questions

1. The happy path ends before join has required accepted outputs can be verified. What do you return?
2. An incident shows fan-out surge. How do you recover?
3. The request shape is valid but the current release shows duplicate distributed delivery. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Parallel execution runs independent units of work concurrently or simultaneously, then joins their outcomes.
2. B. Independent jobs and deadline supply the facts the workflow evaluates.
3. C. Merge typed results in stable order. The output schema should let a caller distinguish it from return partial or cancel and reconcile.
4. D. With enough concurrency and independent I/O, elapsed work is roughly the slowest branch plus coordination, rather than the sum. Shared quotas, queueing, retries, and required joins can change this.
5. A. Two workshop staff independently verify lighting and audio before a third combines the readiness reports.
6. B. Determine which branches have no required ordering or shared side-effect dependency.
7. C. Run independent work through async tasks, a graph super-step, or a distributed queue.
8. D. Use one event loop for overlapping waits with a bounded semaphore or task group.
9. A. Useful for visible workflow state and partial-outcome policy.
10. B. Two branch writes collide or silently overwrite. Return independent records and merge with a deterministic reducer.

**Conceptual**

1. Concurrency overlaps progress among tasks, while parallelism executes work simultaneously on separate execution resources.
2. When branches depend on each other's state, compete for scarce shared writes, or can duplicate an effect.
3. A function deciding how simultaneous branch updates combine for a shared state field.
4. A group dispatches tasks, while a chord also schedules a callback after the group succeeds with the results.
5. They support result sorting, deduplication, idempotent reconciliation, and failure attribution.

**Scenario-based**

1. Handle failures and cancellation explicitly, then log actual fan-out, tail latency, and partial results. Keep the reason visible to callers.
2. A request sends too many concurrent downstream calls. Cap width and use backpressure and tenant-aware limits.
3. Use stable task identity and idempotent worker writes. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Compare parallelization and orchestrator-worker patterns. [LangGraph workflows and agents](https://docs.langchain.com/oss/python/langgraph/workflows-agents).
- Review task groups, exception propagation, and cancellation. [Python asyncio tasks](https://docs.python.org/3.11/library/asyncio-task.html).
- Study groups, chords, and result requirements. [Celery Canvas](https://docs.celeryq.dev/en/stable/userguide/canvas.html).

## Module 6 Review and Mini-Project

### Consolidated revision sheet

| Chapter | Engineering decision | Test signal |
| --- | --- | --- |
| Workflows | Which steps and legal outcomes are specified by application logic? | Invalid requests end before effectful work, while accepted work follows the declared path. |
| Routers | What typed decision selects an allowed handler? | Low-confidence, ambiguous, and restricted choices produce explicit outcomes. |
| Handoffs | Who owns the task before and after accepted transfer? | A valid transfer increases the ownership revision; a stale event cannot move it. |
| Sub-agents | What may a specialist see and return? | The supervisor merges validated output and keeps unrelated context out of the worker. |
| A2A | How does an approved client discover, request, and track remote-agent work? | A configured card and binding work with a local SDK round-trip. |
| State Management | What state is shared, isolated, persisted, and replayed? | A retried event applies once and a stale version cannot overwrite committed work. |
| Parallel Execution | Which tasks may overlap, and what counts as a complete join? | Branch failures remain observable, output order is stable, and concurrency is bounded. |

### Mini-project · Fictional workshop equipment coordination

A workshop receives a lamp request. The intake workflow validates the equipment, the router selects the equipment desk, and the transfer service changes ownership only after accepted evidence is present. The equipment desk uses an isolated capacity specialist and runs independent power and inventory checks. A supervisor assembles a review result. It does not reserve equipment or send notifications.

```mermaid
flowchart TD
    U[Workshop request] --> W[Validate equipment]
    W -->|Rejected| X[Typed rejection]
    W --> R[Choose eligible desk]
    R -->|Uncertain or unsupported| Q[Clarify]
    R -->|Equipment| H{Specialist accepts handoff?}
    H -->|No| P[Retain intake as owner]
    H -->|Yes| S[Invoke isolated capacity specialist]
    S --> A[Power check]
    S --> B[Inventory check]
    A --> J[Join typed results]
    B --> J
    J --> O[Review-ready or incomplete artifact]
```

```text
orchestration-lab/
  workshop_orchestration.py
  workflows.py
  routers.py
  handoffs.py
  sub_agents.py
  parallel_execution.py
  celery_workshop.py
  fixtures/
    requests.json
```

Add `workshop_orchestration.py` as the integrated entry point and reuse the five existing chapter scripts. The local fixture requires no database migration or service account. It uses Python 3.11 and the standard library. Add the optional Celery adapter below to practice a distributed queue interface.

```python
import json

from handoffs import transfer
from parallel_execution import run as run_checks
from routers import run as choose_route
from sub_agents import run as assess_capacity
from workflows import run as intake


def coordinate(request: dict) -> dict:
    submitted = intake({"item": request["item"]})
    if submitted["status"] == "rejected":
        return submitted

    routing = choose_route({
        "scores": request["scores"], "fixture_allowed": ["equipment"]
    })
    if routing["route"] != "equipment":
        return {"status": "needs_clarification", "route": routing}

    move = transfer({
        "current": {"owner": "intake", "revision": 0},
        "proposal": {"from": "intake", "to": "equipment", "revision": 0,
                     "accepted": request["fixture_accept"],
                     "evidence": ["equipment-note@1"]},
    })
    if move["status"] != "transferred":
        return {"status": "waiting_for_handoff", "ownership": move}

    capacity = assess_capacity({
        "item": submitted["item"], "required_watts": request["required_watts"],
        "available_watts": request["available_watts"],
    })
    branches = run_checks({
        "max_parallel": 2,
        "jobs": [{"id": "power", "fail": capacity["status"] != "ready"},
                 {"id": "inventory", "fail": not request["fixture_inventory_ok"]}],
    })
    return {"status": "review_ready" if branches["status"] == "completed" else "manual_review",
            "ownership": move, "checks": branches["results"]}


if __name__ == "__main__":
    fixture = {
        "item": "Lamp", "scores": {"equipment": 0.95},
        "fixture_accept": True, "required_watts": 50, "available_watts": 100,
        "fixture_inventory_ok": True,
    }
    print(json.dumps(coordinate(fixture), indent=2))
```

Run `.\.venv\Scripts\python.exe workshop_orchestration.py`. The expected result is `review_ready`, equipment ownership at revision 1, and two successful branch results. Set `fixture_accept` to false and verify that intake remains the owner. Set `fixture_inventory_ok` to false and verify that the run returns manual review while preserving the power check.

### Production extension · Event-driven and durable execution

A synchronous graph can answer a short request directly. For longer work, accept validated input, allocate a stable run ID, and return a status resource. Commit the run record and an outbox message in one transaction. A publisher delivers the outbox event, and workers process it using a unique logical step ID. Persist accepted branch results and reconcile the join against the expected manifest. Duplicate delivery can occur, even with a durable broker.

Use an `orchestration_run` record with `tenant_id`, `run_id`, `workflow_version`, `state_version`, `owner`, `status`, and deadline. A separate `step_result` keyed by tenant, run, and logical step records status and artifact references. Store an `outbox_event` keyed by a stable event identity. A supervisor updates terminal state only if the committed revision and join requirements still match. Require an effect idempotency key or authoritative receipt before retrying an external write.

Persist graph checkpoints independently of those domain records. A checkpoint can recover the next scheduled graph work, while domain state determines whether an effect already committed. After a crash, reload the current version and ownership, reconcile uncertain receipts, and resume eligible work. Interrupts are useful for review or external input. Authorize the resume event and make work that can replay idempotent before moving any effect ahead of an interrupt. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

### Celery extension · Distributed task interfaces

Install `celery==5.7.0` in the lab environment. The default eager mode executes tasks locally in the calling process. A **group** describes independent jobs. A **chord** adds a final callback after all header tasks produce successful task results. In this example a domain `failed` status is returned as ordinary task data so the finalizer can report partial completion. An unhandled task exception instead follows Celery's failure path and needs its own errback or reconciliation strategy. [Celery Canvas](https://docs.celeryq.dev/en/stable/userguide/canvas.html) · [Celery release pin](https://pypi.org/project/celery/5.7.0/)

Save as `celery_workshop.py` beside `parallel_execution.py`.

```python
import json
import os

from celery import Celery, chord, group

from parallel_execution import inspect_job, join

app = Celery(
    "workshop",
    broker=os.environ.get("WORKSHOP_BROKER_URL", "memory://"),
    backend=os.environ.get("WORKSHOP_RESULT_BACKEND", "cache+memory://"),
)
app.conf.update(
    task_always_eager=os.environ.get("WORKSHOP_EAGER", "1") == "1",
    task_eager_propagates=True,
    task_serializer="json",
    result_serializer="json",
    accept_content=["json"],
    result_expires=600,
)


@app.task(name="workshop.inspect")
def inspect_equipment(job: dict) -> dict:
    return inspect_job(job)


@app.task(name="workshop.finalize")
def finalize(results: list[dict]) -> dict:
    return join(results)


def dispatch(jobs: list[dict]):
    if len({job["id"] for job in jobs}) != len(jobs):
        raise ValueError("job IDs must be unique")
    if not jobs:
        return finalize.apply_async(args=[[]])
    header = group(inspect_equipment.s(job) for job in jobs)
    return chord(header, finalize.s()).apply_async()


if __name__ == "__main__":
    handle = dispatch([{"id": "audio"}, {"id": "lighting", "fail": True}])
    print(json.dumps(handle.get(timeout=15), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "celery==5.7.0"
.\.venv\Scripts\python.exe celery_workshop.py
```

The local program prints `partial`, with audio OK and lighting failed. Dispatch returns a result handle. Calling `get()` in the demo script inspects that handle from outside any worker task. A web service can instead return the domain run ID and let a status handler read committed state.

For distributed practice, use Linux, a Linux container, or Windows Subsystem for Linux (WSL). Point `WORKSHOP_BROKER_URL` and `WORKSHOP_RESULT_BACKEND` to your own approved broker and chord-capable backend. One option is a local lab Redis instance and `celery[redis]==5.7.0`. In the worker and producer environments use matching environment variables, such as:

```bash
export WORKSHOP_EAGER=0
export WORKSHOP_BROKER_URL=redis://127.0.0.1:6379/0
export WORKSHOP_RESULT_BACKEND=redis://127.0.0.1:6379/1
```

Start the worker with `celery -A celery_workshop:app worker --loglevel=INFO --concurrency=2`. Run the producer with `python celery_workshop.py` in a separate terminal with the same environment variables. Keep the Redis endpoint private and use managed configuration in production. Celery does not officially support native Windows workers. The eager fixture verifies task composition, while a real broker test is needed for delivery, retry, and worker-loss behavior. [Celery FAQ](https://docs.celeryq.dev/en/stable/faq.html) · [Celery testing guide](https://docs.celeryq.dev/en/stable/userguide/testing.html)

### Module assessment

1. Choose between a fixed workflow, a single agent, and a supervisor-worker system for a fictional workshop service. Describe the evidence that would justify extra agents.
2. A classifier predicts two equally plausible routes, one restricted. How does the application choose an outcome safely?
3. Explain the difference between a handoff and a child-agent invocation, including ownership and replay behavior.
4. A remote agent returns a task while the local process crashes after sending a write. What state must be restored before retrying?
5. Design a fan-out and fan-in stage for three independent readiness checks. Explain what the join returns when one branch times out.

<details>
<summary>Assessment guide</summary>

1. Start with typed workflow steps if decisions and effects are predictable. Add a bounded agent only when adaptive choices improve evaluated results. Add specialists for justified permission or knowledge boundaries, independent work, or measured quality gains.
2. Filter destinations by trusted authority and check evidence and confidence independently. Select only a justified eligible route; otherwise clarify or record a review disposition.
3. A handoff atomically changes the active owner after authorized acceptance. A child performs a bounded task and reports back to the supervisor. Use stable event identities and versions in both cases.
4. Restore checkpoint, ownership revision, business operation key, remote task reference if known, and effect receipt state. Reconcile with the authoritative service before replaying.
5. Record expected branch IDs and deadlines. Persist typed successes and timeout dispositions. Merge deterministically and report partial, failed, or pending according to the task contract rather than losing successful branch work.

</details>

**Next module** — Module 7, Evaluation and Testing.
