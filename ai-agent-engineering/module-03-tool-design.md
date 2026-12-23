# Module 3 — Tool Design

[Course roadmap and tracker](README.md)

---

## 3.1 Clear Tool Schemas

### 1. Introduction

A tool schema is a structured contract for what a tool does and which inputs and results it accepts.

A schema defines names, descriptions, types, required and optional fields, bounds, versioning, and a predictable error contract.

**Analogy.** A shipping form names its fields and required entries so the parcel does not get sent with an invalid address.

> 💡 **In Hinglish**
> Tool ko clear input types aur required fields do. Description se model ko selection mein help milti hai.

### 2. Why Is It Required?

Vague names and untyped dictionaries make it easy to send the wrong identifier, exceed a constraint, or select an unrelated capability. The model proposes a tool call, while the runtime parses and validates it before dispatch. Argument validation and caller authorization remain distinct.

### 3. Prerequisites

- Review Stop Rules and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **schema and domain validation** step needs.

### 4. Internal Working

1. Name one bounded operation using a specific verb and object.
2. Define required fields, types, ranges, default behavior, and units.
3. Validate data before side effects and derive trusted identity separately.
4. Return a small result shape plus stable errors.
5. Test both valid and invalid calls across compatible schema versions.

**Calculation or invariant.** Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Proposed input] --> B[Schema and domain validation]
    B --> C{Typed arguments valid?}
    C -->|Yes| D[Call scoped operation]
    C -->|No| E[Return safe field error]
```

The first node receives **proposed input**. The **schema and domain validation** step evaluates the state and selects a branch. Consumers can distinguish **call scoped operation** from **return safe field error** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Manual checks | Validate a narrow object at a direct Python boundary. | Simple for small labs, but repeated logic drifts. |
| Pydantic | Define typed runtime validation and derive JSON Schema. | Useful for Python integration, with clear decisions about coercion. |
| Published JSON Schema | Share a language-neutral contract with providers and clients. | Supports interoperability, but provider subsets and domain validation still need tests. |

### 7. Real-World Example

A fictional order history tool accepts an O-prefixed identifier and one to ten results. A Boolean is rejected as a limit even though bool is an int subclass in Python.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `clear_tool_schemas.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import re


def run(payload):
    if not isinstance(payload, dict) or set(payload) - {"order_id", "limit"}:
        return {"error": "unexpected_shape"}
    order_id = payload.get("order_id")
    limit = payload.get("limit", 5)
    if not isinstance(order_id, str) or not re.fullmatch(r"O-[0-9]{3}", order_id):
        return {"error": "invalid_order_id"}
    if type(limit) is not int or not 1 <= limit <= 10:
        return {"error": "invalid_limit"}
    return {"order_id": order_id, "limit": limit, "validated": True}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `clear_tool_schemas.json`.

```json
{
  "order_id": "O-104",
  "limit": 3
}
```

```powershell
Get-Content -Raw clear_tool_schemas.json | .\.venv\Scripts\python.exe clear_tool_schemas.py
```

Expected result:

```json
{
  "order_id": "O-104",
  "limit": 3,
  "validated": true
}
```

Check the object shape first. The lab then validates the exact identifier pattern and a strict integer range. It returns normalized accepted arguments without querying any actual order data.

### 9. Framework-Based Implementation

Use Pydantic `2.14.4` to enforce typed tool arguments. Save the listing as `clear_tool_schemas_pydantic.py` beside the JSON fixture. In a LangGraph application, validate at the node or exposed tool boundary before invoking a resource adapter. The JSON schema produced by `model_json_schema()` is published to providers only after interoperability checks. [Pydantic model documentation](https://docs.pydantic.dev/latest/concepts/models/) · [Pinned release](https://pypi.org/project/pydantic/2.14.4/)

```python
import json
import sys

from pydantic import BaseModel, ConfigDict, Field, ValidationError


class OrderLookup(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    order_id: str = Field(pattern=r"^O-[0-9]{3}$")
    limit: int = Field(default=5, ge=1, le=10)


if __name__ == "__main__":
    try:
        validated = OrderLookup.model_validate(json.load(sys.stdin))
        print(json.dumps({**validated.model_dump(), "validated": True}, indent=2))
    except ValidationError:
        print(json.dumps({"error": "schema_validation_failed"}))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "pydantic==2.14.4"
Get-Content -Raw clear_tool_schemas.json | .\.venv\Scripts\python.exe clear_tool_schemas_pydantic.py
```

The success output matches the Python fixture. The framework example uses one deliberately stable public code for invalid shape and leaves field-specific mapping to the application.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Registration | Store a canonical, namespaced operation and schema version alongside its adapter. |
| API | Validate before execution and use business checks for correctness beyond shape. |
| Authentication | Authenticate on the service boundary and authorize by tenant, action, and resource. |
| Testing | Test provider schema compatibility, JSON fixtures, evolving defaults, and validation errors. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Check the object shape first.
2. The lab then validates the exact identifier pattern and a strict integer range.
3. It returns normalized accepted arguments without querying any actual order data.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Ambiguous tool name | Similar tool names are often confused. | Write action-specific descriptions and test tool choice with real utterance shapes. |
| Coercion surprise | true is processed as a limit of one. | Use strict integer validation and test booleans and numeric strings. |
| Unknown key | Extra identity or role fields enter arguments. | Reject unexpected fields and bind identity from trusted context. |
| Version drift | Clients rely on a renamed required field. | Roll out additive changes or version breaking schema updates. |
| Bad result type | Downstream logic parses free text as a structured result. | Validate or wrap results in explicit data and error envelopes. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A schema defines names, descriptions, types, required and optional fields, bounds, versioning, and a predictable error contract. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Simple for small labs, but repeated logic drifts. **Security and maintainability.** Store a canonical, namespaced operation and schema version alongside its adapter. As the workflow scales, compare this design with published json schema using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Manual checks | Simple for small labs, but repeated logic drifts. |
| Dynamic or distributed operation | Published JSON Schema | Supports interoperability, but provider subsets and domain validation still need tests. |

### 15. Best Practices and Common Mistakes

- Define required fields, types, ranges, default behavior, and units.
- Return a small result shape plus stable errors.
- Reject unexpected fields and bind identity from trusted context.
- Validate or wrap results in explicit data and error envelopes.
- Store a canonical, namespaced operation and schema version alongside its adapter.
- Keep return safe field error visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is clear tool schemas?** A tool schema is a structured contract for what a tool does and which inputs and results it accepts.
2. **What is the input to the lab?** Proposed input supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Call scoped operation. The output schema should let a caller distinguish it from return safe field error.
4. **What rule decides the main branch?** Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.
5. **How would you explain the idea with an analogy?** A shipping form names its fields and required entries so the parcel does not get sent with an invalid address.

#### Intermediate

1. **What should happen before applying this operation?** Name one bounded operation using a specific verb and object.
2. **Which state or observation should the next stage receive?** Validate data before side effects and derive trusted identity separately.
3. **How does the simpler implementation work?** Validate a narrow object at a direct Python boundary.
4. **When would you choose the second approach?** Useful for Python integration, with clear decisions about coercion.
5. **How would you diagnose ambiguous tool name?** Similar tool names are often confused. Write action-specific descriptions and test tool choice with real utterance shapes.

#### Advanced

1. **What is function calling?** A model response can propose a structured function name and arguments using tool schemas supplied in the request.
2. **What is a tool?** A registered capability routed and executed by the host under its permissions.
3. **Why derive JSON Schema?** It gives providers and other clients a language-neutral view of the input contract.
4. **How is a schema version changed safely?** Use compatibility tests and version breaking changes before sending old callers to the new interface.
5. **What is schema validity unable to establish?** A structurally valid request can still be unauthorized or logically inconsistent.

#### Scenario-based

1. **The happy path ends before typed arguments valid can be verified. What do you return?** Test both valid and invalid calls across compatible schema versions. Keep the reason visible to callers.
2. **An incident shows coercion surprise. How do you recover?** true is processed as a limit of one. Use strict integer validation and test booleans and numeric strings.
3. **The request shape is valid but the current release shows version drift. What should you test?** Roll out additive changes or version breaking schema updates. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Name one bounded operation using a specific verb and object. Define required fields, types, ranges, default behavior, and units. Keep the evaluated facts attached to each work item. Validate data before side effects and derive trusted identity separately. Return a small result shape plus stable errors. Test both valid and invalid calls across compatible schema versions.
2. **Upgrade the lab for a multi-tenant production deployment.** Store a canonical, namespaced operation and schema version alongside its adapter. Validate before execution and use business checks for correctness beyond shape. Authenticate on the service boundary and authorize by tenant, action, and resource. Test provider schema compatibility, JSON fixtures, evolving defaults, and validation errors. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A schema defines names, descriptions, types, required and optional fields, bounds, versioning, and a predictable error contract. Define required fields, types, ranges, default behavior, and units.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Ambiguous tool name | Look for Similar tool names are often confused. | Write action-specific descriptions and test tool choice with real utterance shapes. |
| Intermediate | Reproduce: Coercion surprise | Look for true is processed as a limit of one. | Use strict integer validation and test booleans and numeric strings. |
| Advanced | Reproduce: Unknown key | Look for Extra identity or role fields enter arguments. | Reject unexpected fields and bind identity from trusted context. |
| Debugging | Reproduce: Version drift | Look for Clients rely on a renamed required field. | Roll out additive changes or version breaking schema updates. |
| Production | Reproduce: Bad result type | Look for Downstream logic parses free text as a structured result. | Validate or wrap results in explicit data and error envelopes. |

**Solutions**

1. Build a fixture for this boundary. Write action-specific descriptions and test tool choice with real utterance shapes. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Use strict integer validation and test booleans and numeric strings. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Reject unexpected fields and bind identity from trusted context. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Roll out additive changes or version breaking schema updates. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Validate or wrap results in explicit data and error envelopes. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A tool schema is a structured contract for what a tool does and which inputs and results it accepts.
- Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.
- What is clear tool schemas? A tool schema is a structured contract for what a tool does and which inputs and results it accepts.
- What is the input to the lab? Proposed input supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Call scoped operation. The output schema should let a caller distinguish it from return safe field error.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Name one bounded operation using a specific verb and object → Define required fields, types, ranges, default behavior, and units → Validate data before side effects and derive trusted identity separately → Return a small result shape plus stable errors → Test both valid and invalid calls across compatible schema versions

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is clear tool schemas?**
   - A. A tool schema is a structured contract for what a tool does and which inputs and results it accepts.
   - B. Proposed input supply the facts the workflow evaluates.
   - C. Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.
   - D. Validate data before side effects and derive trusted identity separately.
2. **What is the input to the lab?**
   - A. Validate a narrow object at a direct Python boundary.
   - B. Proposed input supply the facts the workflow evaluates.
   - C. Call scoped operation. The output schema should let a caller distinguish it from return safe field error.
   - D. A shipping form names its fields and required entries so the parcel does not get sent with an invalid address.
3. **What observable outcome indicates the normal path?**
   - A. Name one bounded operation using a specific verb and object.
   - B. Useful for Python integration, with clear decisions about coercion.
   - C. Call scoped operation. The output schema should let a caller distinguish it from return safe field error.
   - D. Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.
4. **What rule decides the main branch?**
   - A. A shipping form names its fields and required entries so the parcel does not get sent with an invalid address.
   - B. Validate data before side effects and derive trusted identity separately.
   - C. Similar tool names are often confused. Write action-specific descriptions and test tool choice with real utterance shapes.
   - D. Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.
5. **How would you explain the idea with an analogy?**
   - A. A shipping form names its fields and required entries so the parcel does not get sent with an invalid address.
   - B. Name one bounded operation using a specific verb and object.
   - C. Validate a narrow object at a direct Python boundary.
   - D. A model response can propose a structured function name and arguments using tool schemas supplied in the request.
6. **What should happen before applying this operation?**
   - A. A registered capability routed and executed by the host under its permissions.
   - B. Name one bounded operation using a specific verb and object.
   - C. Validate data before side effects and derive trusted identity separately.
   - D. Useful for Python integration, with clear decisions about coercion.
7. **Which state or observation should the next stage receive?**
   - A. Similar tool names are often confused. Write action-specific descriptions and test tool choice with real utterance shapes.
   - B. It gives providers and other clients a language-neutral view of the input contract.
   - C. Validate data before side effects and derive trusted identity separately.
   - D. Validate a narrow object at a direct Python boundary.
8. **How does the simpler implementation work?**
   - A. Useful for Python integration, with clear decisions about coercion.
   - B. A model response can propose a structured function name and arguments using tool schemas supplied in the request.
   - C. Use compatibility tests and version breaking changes before sending old callers to the new interface.
   - D. Validate a narrow object at a direct Python boundary.
9. **When would you choose the second approach?**
   - A. Useful for Python integration, with clear decisions about coercion.
   - B. Similar tool names are often confused. Write action-specific descriptions and test tool choice with real utterance shapes.
   - C. A registered capability routed and executed by the host under its permissions.
   - D. A structurally valid request can still be unauthorized or logically inconsistent.
10. **How would you diagnose ambiguous tool name?**
   - A. A tool schema is a structured contract for what a tool does and which inputs and results it accepts.
   - B. Similar tool names are often confused. Write action-specific descriptions and test tool choice with real utterance shapes.
   - C. A model response can propose a structured function name and arguments using tool schemas supplied in the request.
   - D. It gives providers and other clients a language-neutral view of the input contract.

#### Conceptual questions

1. What is function calling?
2. What is a tool?
3. Why derive JSON Schema?
4. How is a schema version changed safely?
5. What is schema validity unable to establish?

#### Scenario-based questions

1. The happy path ends before typed arguments valid can be verified. What do you return?
2. An incident shows coercion surprise. How do you recover?
3. The request shape is valid but the current release shows version drift. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A tool schema is a structured contract for what a tool does and which inputs and results it accepts.
2. B. Proposed input supply the facts the workflow evaluates.
3. C. Call scoped operation. The output schema should let a caller distinguish it from return safe field error.
4. D. Require valid shape AND authorized principal AND valid domain state before action. A schema alone proves only the shape and constraints it encodes.
5. A. A shipping form names its fields and required entries so the parcel does not get sent with an invalid address.
6. B. Name one bounded operation using a specific verb and object.
7. C. Validate data before side effects and derive trusted identity separately.
8. D. Validate a narrow object at a direct Python boundary.
9. A. Useful for Python integration, with clear decisions about coercion.
10. B. Similar tool names are often confused. Write action-specific descriptions and test tool choice with real utterance shapes.

**Conceptual**

1. A model response can propose a structured function name and arguments using tool schemas supplied in the request.
2. A registered capability routed and executed by the host under its permissions.
3. It gives providers and other clients a language-neutral view of the input contract.
4. Use compatibility tests and version breaking changes before sending old callers to the new interface.
5. A structurally valid request can still be unauthorized or logically inconsistent.

**Scenario-based**

1. Test both valid and invalid calls across compatible schema versions. Keep the reason visible to callers.
2. true is processed as a limit of one. Use strict integer validation and test booleans and numeric strings.
3. Roll out additive changes or version breaking schema updates. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review how typed tool work enters the graph. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Explore registration, callable descriptions, and validation. [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools).
- Read the core and validation specifications. [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12).
- Study strict models and generated schemas. [Pydantic models](https://docs.pydantic.dev/latest/concepts/models/).

---

## 3.2 Idempotent Tools

### 1. Introduction

An idempotent operation can be repeated without applying its intended effect more than once.

An idempotency key identifies a logical operation. The receiver binds it to canonical arguments and returns the existing result for an authorized replay.

**Analogy.** A ticket counter prints a replacement receipt for the same booking without booking another seat.

> 💡 **In Hinglish**
> Retry wahi logical request ho toh result reuse karo. Same key ke saath badle hue arguments reject karo.

### 2. Why Is It Required?

The client can time out after a service commits. It then has no way to know whether sending the same request again would duplicate an effect. Server-enforced idempotency or an authoritative reconciliation route makes replays safer. The record must survive process restarts and should not let one tenant replay another tenant's response.

### 3. Prerequisites

- Review Clear Tool Schemas and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **reserve and compare canonical request** step needs.

### 4. Internal Working

1. Assign the key once for a single logical operation.
2. Bind the key to tenant, action, target, and canonical payload.
3. Atomically record the business effect and idempotency result where both share a transaction.
4. On replay authorize access again and return the stored result for matching arguments.
5. Reject different input under the same key and reconcile uncertain external effects with the remote owner.

**Calculation or invariant.** Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Scoped request and operation key] --> B[Reserve and compare canonical request]
    B --> C{Replay compatible?}
    C -->|Yes| D[Return stored or newly committed result]
    C -->|No| E[Reject key conflict]
```

The first node receives **scoped request and operation key**. The **reserve and compare canonical request** step evaluates the state and selects a branch. Consumers can distinguish **return stored** from **newly committed result or reject key conflict** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Natural idempotence | Set a resource to a desired state. | Good for repeated assignments if transition side effects are also controlled. |
| Idempotency ledger | Key an operation and store the result with its input agreement. | Handles retries and lost responses but needs retention and atomicity. |
| Authoritative reconciliation | Query the remote result by operation ID. | Required when downstream effects cannot join the local database transaction. |

### 7. Real-World Example

A fictional support ticket is created once under key K1. The second matching request returns the same ticket. A new title under K1 returns key_conflict.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `idempotent_tools.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import sqlite3
from contextlib import closing


def issue_ticket(connection, tenant, request):
    key, title = request["key"], request["title"]
    with connection:
        connection.execute(
            "INSERT OR IGNORE INTO tickets(tenant, request_key, title) VALUES (?, ?, ?)",
            (tenant, key, title),
        )
        ticket_id, stored_title = connection.execute(
            "SELECT id, title FROM tickets WHERE tenant = ? AND request_key = ?",
            (tenant, key),
        ).fetchone()
    if stored_title != title:
        return {"status": "key_conflict"}
    return {"status": "recorded", "ticket_id": ticket_id}


def run(payload):
    with closing(sqlite3.connect(":memory:")) as connection:
        connection.execute(
            "CREATE TABLE tickets(id INTEGER PRIMARY KEY, tenant TEXT NOT NULL, "
            "request_key TEXT NOT NULL, title TEXT NOT NULL, UNIQUE(tenant, request_key))"
        )
        results = [issue_ticket(connection, "fictional-tenant", request)
                   for request in payload["requests"]]
        count = connection.execute("SELECT count(*) FROM tickets").fetchone()[0]
    return {"results": results, "ticket_count": count}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `idempotent_tools.json`.

```json
{
  "requests": [
    {
      "key": "K1",
      "title": "Package delayed"
    },
    {
      "key": "K1",
      "title": "Package delayed"
    },
    {
      "key": "K1",
      "title": "Different issue"
    }
  ]
}
```

```powershell
Get-Content -Raw idempotent_tools.json | .\.venv\Scripts\python.exe idempotent_tools.py
```

Expected result:

```json
{
  "results": [
    {
      "status": "recorded",
      "ticket_id": 1
    },
    {
      "status": "recorded",
      "ticket_id": 1
    },
    {
      "status": "key_conflict"
    }
  ],
  "ticket_count": 1
}
```

The unique constraint reserves the logical ticket key in one database. In this single logical transaction, the stored ticket row is also the effect. On replay the SELECT recovers its result. Because the fixture uses an in-memory connection, persistence is illustrative within one lab invocation.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `idempotent_tools_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from idempotent_tools import run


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
Get-Content -Raw idempotent_tools.json | .\.venv\Scripts\python.exe idempotent_tools_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Database | Unique key per tenant and operation, with stored request and result. |
| External services | Propagate a supported downstream key or reconcile by receipt. |
| Security | Authenticate before looking up a replay. Limit cached response visibility. |
| Recovery | Test lost replies, process failure, concurrent retries, and expired keys. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The unique constraint reserves the logical ticket key in one database.
2. In this single logical transaction, the stored ticket row is also the effect.
3. On replay the SELECT recovers its result.
4. Because the fixture uses an in-memory connection, persistence is illustrative within one lab invocation.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Duplicate concurrent effects | Two workers both create tickets for the same key. | Enforce a database unique constraint and transaction or atomic idempotency claim. |
| Wrong replay body | A different title returns the previous success. | Compare canonical request parameters before reusing the result. |
| Cross-tenant leak | A replay returns another tenant's ticket. | Scope the key and recheck authentication and authorization on replay. |
| Crash after commit | Client sees a timeout but the record exists. | Store effect and result together, and retry with the same key. |
| Premature expiry | Late retries create a second effect. | Set documented retention aligned with the retry and reconciliation window. |

### 13. Advantages and Disadvantages

**Quality and reliability.** An idempotency key identifies a logical operation. The receiver binds it to canonical arguments and returns the existing result for an authorized replay. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Good for repeated assignments if transition side effects are also controlled. **Security and maintainability.** Unique key per tenant and operation, with stored request and result. As the workflow scales, compare this design with authoritative reconciliation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Natural idempotence | Good for repeated assignments if transition side effects are also controlled. |
| Dynamic or distributed operation | Authoritative reconciliation | Required when downstream effects cannot join the local database transaction. |

### 15. Best Practices and Common Mistakes

- Bind the key to tenant, action, target, and canonical payload.
- On replay authorize access again and return the stored result for matching arguments.
- Scope the key and recheck authentication and authorization on replay.
- Set documented retention aligned with the retry and reconciliation window.
- Unique key per tenant and operation, with stored request and result.
- Keep reject key conflict visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is idempotent tools?** An idempotent operation can be repeated without applying its intended effect more than once.
2. **What is the input to the lab?** Scoped request and operation key supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return stored or newly committed result. The output schema should let a caller distinguish it from reject key conflict.
4. **What rule decides the main branch?** Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.
5. **How would you explain the idea with an analogy?** A ticket counter prints a replacement receipt for the same booking without booking another seat.

#### Intermediate

1. **What should happen before applying this operation?** Assign the key once for a single logical operation.
2. **Which state or observation should the next stage receive?** Atomically record the business effect and idempotency result where both share a transaction.
3. **How does the simpler implementation work?** Set a resource to a desired state.
4. **When would you choose the second approach?** Handles retries and lost responses but needs retention and atomicity.
5. **How would you diagnose duplicate concurrent effects?** Two workers both create tickets for the same key. Enforce a database unique constraint and transaction or atomic idempotency claim.

#### Advanced

1. **Is an identical response required by idempotence?** The intended effect must converge. A particular API may also promise stable response replay.
2. **Why compare arguments?** The same key can otherwise mask a different logical operation.
3. **Why is read-before-write insufficient?** Concurrent requests can both observe a missing record unless the claim is atomic.
4. **What if the remote service cannot deduplicate?** Reconcile the effect before replaying or hand off when its status is unknown.
5. **What does key retention trade off?** Longer retention costs storage, while early expiry makes late replay less safe.

#### Scenario-based

1. **The happy path ends before replay compatible can be verified. What do you return?** Reject different input under the same key and reconcile uncertain external effects with the remote owner. Keep the reason visible to callers.
2. **An incident shows wrong replay body. How do you recover?** A different title returns the previous success. Compare canonical request parameters before reusing the result.
3. **The request shape is valid but the current release shows crash after commit. What should you test?** Store effect and result together, and retry with the same key. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Assign the key once for a single logical operation. Bind the key to tenant, action, target, and canonical payload. Keep the evaluated facts attached to each work item. Atomically record the business effect and idempotency result where both share a transaction. On replay authorize access again and return the stored result for matching arguments. Reject different input under the same key and reconcile uncertain external effects with the remote owner.
2. **Upgrade the lab for a multi-tenant production deployment.** Unique key per tenant and operation, with stored request and result. Propagate a supported downstream key or reconcile by receipt. Authenticate before looking up a replay. Limit cached response visibility. Test lost replies, process failure, concurrent retries, and expired keys. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “An idempotency key identifies a logical operation. The receiver binds it to canonical arguments and returns the existing result for an authorized replay. Bind the key to tenant, action, target, and canonical payload.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Duplicate concurrent effects | Look for Two workers both create tickets for the same key. | Enforce a database unique constraint and transaction or atomic idempotency claim. |
| Intermediate | Reproduce: Wrong replay body | Look for A different title returns the previous success. | Compare canonical request parameters before reusing the result. |
| Advanced | Reproduce: Cross-tenant leak | Look for A replay returns another tenant's ticket. | Scope the key and recheck authentication and authorization on replay. |
| Debugging | Reproduce: Crash after commit | Look for Client sees a timeout but the record exists. | Store effect and result together, and retry with the same key. |
| Production | Reproduce: Premature expiry | Look for Late retries create a second effect. | Set documented retention aligned with the retry and reconciliation window. |

**Solutions**

1. Build a fixture for this boundary. Enforce a database unique constraint and transaction or atomic idempotency claim. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Compare canonical request parameters before reusing the result. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Scope the key and recheck authentication and authorization on replay. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Store effect and result together, and retry with the same key. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Set documented retention aligned with the retry and reconciliation window. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- An idempotent operation can be repeated without applying its intended effect more than once.
- Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.
- What is idempotent tools? An idempotent operation can be repeated without applying its intended effect more than once.
- What is the input to the lab? Scoped request and operation key supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return stored or newly committed result. The output schema should let a caller distinguish it from reject key conflict.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Assign the key once for a single logical operation → Bind the key to tenant, action, target, and canonical payload → Atomically record the business effect and idempotency result where both share a transaction → On replay authorize access again and return the stored result for matching arguments → Reject different input under the same key and reconcile uncertain external effects with the remote owner

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is idempotent tools?**
   - A. An idempotent operation can be repeated without applying its intended effect more than once.
   - B. Scoped request and operation key supply the facts the workflow evaluates.
   - C. Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.
   - D. Atomically record the business effect and idempotency result where both share a transaction.
2. **What is the input to the lab?**
   - A. Set a resource to a desired state.
   - B. Scoped request and operation key supply the facts the workflow evaluates.
   - C. Return stored or newly committed result. The output schema should let a caller distinguish it from reject key conflict.
   - D. A ticket counter prints a replacement receipt for the same booking without booking another seat.
3. **What observable outcome indicates the normal path?**
   - A. Assign the key once for a single logical operation.
   - B. Handles retries and lost responses but needs retention and atomicity.
   - C. Return stored or newly committed result. The output schema should let a caller distinguish it from reject key conflict.
   - D. Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.
4. **What rule decides the main branch?**
   - A. A ticket counter prints a replacement receipt for the same booking without booking another seat.
   - B. Atomically record the business effect and idempotency result where both share a transaction.
   - C. Two workers both create tickets for the same key. Enforce a database unique constraint and transaction or atomic idempotency claim.
   - D. Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.
5. **How would you explain the idea with an analogy?**
   - A. A ticket counter prints a replacement receipt for the same booking without booking another seat.
   - B. Assign the key once for a single logical operation.
   - C. Set a resource to a desired state.
   - D. The intended effect must converge. A particular API may also promise stable response replay.
6. **What should happen before applying this operation?**
   - A. The same key can otherwise mask a different logical operation.
   - B. Assign the key once for a single logical operation.
   - C. Atomically record the business effect and idempotency result where both share a transaction.
   - D. Handles retries and lost responses but needs retention and atomicity.
7. **Which state or observation should the next stage receive?**
   - A. Two workers both create tickets for the same key. Enforce a database unique constraint and transaction or atomic idempotency claim.
   - B. Concurrent requests can both observe a missing record unless the claim is atomic.
   - C. Atomically record the business effect and idempotency result where both share a transaction.
   - D. Set a resource to a desired state.
8. **How does the simpler implementation work?**
   - A. Handles retries and lost responses but needs retention and atomicity.
   - B. The intended effect must converge. A particular API may also promise stable response replay.
   - C. Reconcile the effect before replaying or hand off when its status is unknown.
   - D. Set a resource to a desired state.
9. **When would you choose the second approach?**
   - A. Handles retries and lost responses but needs retention and atomicity.
   - B. Two workers both create tickets for the same key. Enforce a database unique constraint and transaction or atomic idempotency claim.
   - C. The same key can otherwise mask a different logical operation.
   - D. Longer retention costs storage, while early expiry makes late replay less safe.
10. **How would you diagnose duplicate concurrent effects?**
   - A. An idempotent operation can be repeated without applying its intended effect more than once.
   - B. Two workers both create tickets for the same key. Enforce a database unique constraint and transaction or atomic idempotency claim.
   - C. The intended effect must converge. A particular API may also promise stable response replay.
   - D. Concurrent requests can both observe a missing record unless the claim is atomic.

#### Conceptual questions

1. Is an identical response required by idempotence?
2. Why compare arguments?
3. Why is read-before-write insufficient?
4. What if the remote service cannot deduplicate?
5. What does key retention trade off?

#### Scenario-based questions

1. The happy path ends before replay compatible can be verified. What do you return?
2. An incident shows wrong replay body. How do you recover?
3. The request shape is valid but the current release shows crash after commit. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. An idempotent operation can be repeated without applying its intended effect more than once.
2. B. Scoped request and operation key supply the facts the workflow evaluates.
3. C. Return stored or newly committed result. The output schema should let a caller distinguish it from reject key conflict.
4. D. Within tenant and operation scope, equal key plus equivalent input → same stored result. A different input under that key → conflict.
5. A. A ticket counter prints a replacement receipt for the same booking without booking another seat.
6. B. Assign the key once for a single logical operation.
7. C. Atomically record the business effect and idempotency result where both share a transaction.
8. D. Set a resource to a desired state.
9. A. Handles retries and lost responses but needs retention and atomicity.
10. B. Two workers both create tickets for the same key. Enforce a database unique constraint and transaction or atomic idempotency claim.

**Conceptual**

1. The intended effect must converge. A particular API may also promise stable response replay.
2. The same key can otherwise mask a different logical operation.
3. Concurrent requests can both observe a missing record unless the claim is atomic.
4. Reconcile the effect before replaying or hand off when its status is unknown.
5. Longer retention costs storage, while early expiry makes late replay less safe.

**Scenario-based**

1. Reject different input under the same key and reconcile uncertain external effects with the remote owner. Keep the reason visible to callers.
2. A different title returns the previous success. Compare canonical request parameters before reusing the result.
3. Store effect and result together, and retry with the same key. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review how typed tool work enters the graph. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Explore registration, callable descriptions, and validation. [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools).
- Review logical operation identity and ambiguous outcomes. [Making retries safe with idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).
- Compare unique-constraint handling in durable services. [SQLite UPSERT](https://www.sqlite.org/lang_upsert.html).

---

## 3.3 Error Messages

### 1. Introduction

A tool error message tells the caller what failed and which recovery is permitted.

Structured errors carry stable types and fields such as a public code, transient classification, safe detail, and correlation ID.

**Analogy.** A station display distinguishes a cancelled train from a delayed train because commuters choose different next actions.

> 💡 **In Hinglish**
> Error ko actionable banao. User ko safe reason do aur raw internal details logs mein protect karo.

### 2. Why Is It Required?

A host receiving an opaque exception often retries unnecessarily or exposes raw vendor details to the model and customer. A stable error taxonomy maps expected failures to specific actions. Unknown failures still need a safe public response and internal evidence for diagnosis.

### 3. Prerequisites

- Review Idempotent Tools and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **map to safe stable error** step needs.

### 4. Internal Working

1. Identify the category from a typed exception or trusted reason code.
2. Keep internal exception details access-controlled and emit safe public fields.
3. Label transient nature independently of whether a replay is safe.
4. Give the orchestrator a deterministic next action such as repair, reauthenticate, retry, or reconcile.
5. Preserve correlation across logs, traces, and customer-visible error identifiers.

**Calculation or invariant.** Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Tool result or error] --> B[Map to safe stable error]
    B --> C{Recovery authorized?}
    C -->|Yes| D[Emit actionable error]
    C -->|No| E[Stop or reconcile]
```

The first node receives **tool result or error**. The **map to safe stable error** step evaluates the state and selects a branch. Consumers can distinguish **emit actionable error** from **stop or reconcile** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Typed exception mapping | Translate known exception classes to domain errors. | Good within one language stack, but wrapper layers must preserve semantics. |
| Problem details envelope | Return stable machine fields across an API boundary. | Portable and debuggable if detail is sanitized and schemas are versioned. |
| Result union | Make success and failure variants explicit in the type contract. | Useful for orchestrators, but callers must handle each variant. |

### 7. Real-World Example

A fictional inventory read times out and receives a transient warning. An uncertain inventory write timeout uses the same broad cause but a different safe action: reconcile before replay.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `tool_errors.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
MESSAGES = {
    "validation": ("invalid_input", "Correct the submitted fields."),
    "denied": ("not_authorized", "The operation is unavailable to this caller."),
    "timeout": ("dependency_timeout", "The dependency did not respond in time."),
}


def run(payload):
    kind = payload["failure"]
    code, detail = MESSAGES.get(kind, ("tool_failed", "The operation could not finish."))
    if kind == "timeout":
        action = "reconcile" if payload["effect"] == "write" else "review_retry_budget"
    else:
        action = {"validation": "repair", "denied": "stop"}.get(kind, "escalate")
    return {"error": {"code": code, "detail": detail, "next_action": action,
                      "correlation_id": payload["correlation_id"]}}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `tool_errors.json`.

```json
{
  "failure": "timeout",
  "effect": "write",
  "correlation_id": "req-104"
}
```

```powershell
Get-Content -Raw tool_errors.json | .\.venv\Scripts\python.exe tool_errors.py
```

Expected result:

```json
{
  "error": {
    "code": "dependency_timeout",
    "detail": "The dependency did not respond in time.",
    "next_action": "reconcile",
    "correlation_id": "req-104"
  }
}
```

The boundary identifies a timeout, but it also sees that the operation could write. It emits a safe detail string and an explicit reconciliation action. The demo correlation ID is a synthetic fixture; production code should generate or validate it at ingress.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `tool_errors_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from tool_errors import run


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
Get-Content -Raw tool_errors.json | .\.venv\Scripts\python.exe tool_errors_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Contract | Define public errors with stable types, appropriate status, and reason. |
| Logging | Redact payloads and separate safe detail from internal diagnostics. |
| Workflow | Give recognized errors explicit routing, deadlines, and fallback. |
| Evaluation | Test exact expected codes and confirm proprietary or sensitive details are never returned. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The boundary identifies a timeout, but it also sees that the operation could write.
2. It emits a safe detail string and an explicit reconciliation action.
3. The demo correlation ID is a synthetic fixture; production code should generate or validate it at ingress.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Opaque error | Every failure returns internal_error. | Map known dependency and input failures to stable types. |
| Sensitive leak | A raw upstream exception reveals a query or credential. | Sanitize public detail and protect internal logs. |
| Retry flag confusion | Unknown write outcome is marked safe to retry. | Separate transient classification from operation idempotence. |
| Schema mismatch | Callers depend on localized message text. | Branch on stable codes and keep prose presentation-only. |
| Trace fragmentation | The user cannot supply an identifier for a failed request. | Return a safe correlation reference mapped to protected telemetry. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Structured errors carry stable types and fields such as a public code, transient classification, safe detail, and correlation ID. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Good within one language stack, but wrapper layers must preserve semantics. **Security and maintainability.** Define public errors with stable types, appropriate status, and reason. As the workflow scales, compare this design with result union using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Typed exception mapping | Good within one language stack, but wrapper layers must preserve semantics. |
| Dynamic or distributed operation | Result union | Useful for orchestrators, but callers must handle each variant. |

### 15. Best Practices and Common Mistakes

- Keep internal exception details access-controlled and emit safe public fields.
- Give the orchestrator a deterministic next action such as repair, reauthenticate, retry, or reconcile.
- Separate transient classification from operation idempotence.
- Return a safe correlation reference mapped to protected telemetry.
- Define public errors with stable types, appropriate status, and reason.
- Keep stop or reconcile visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is error messages?** A tool error message tells the caller what failed and which recovery is permitted.
2. **What is the input to the lab?** Tool result or error supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Emit actionable error. The output schema should let a caller distinguish it from stop or reconcile.
4. **What rule decides the main branch?** Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.
5. **How would you explain the idea with an analogy?** A station display distinguishes a cancelled train from a delayed train because commuters choose different next actions.

#### Intermediate

1. **What should happen before applying this operation?** Identify the category from a typed exception or trusted reason code.
2. **Which state or observation should the next stage receive?** Label transient nature independently of whether a replay is safe.
3. **How does the simpler implementation work?** Translate known exception classes to domain errors.
4. **When would you choose the second approach?** Portable and debuggable if detail is sanitized and schemas are versioned.
5. **How would you diagnose opaque error?** Every failure returns internal_error. Map known dependency and input failures to stable types.

#### Advanced

1. **What is an error taxonomy?** A versioned set of failure classes with defined recovery semantics.
2. **Should messages be localized?** Human details can be localized while machine-readable codes remain stable.
3. **What is a correlation identifier?** A safe reference used to join records about the same request across services.
4. **What is the difference between retryable and transient?** A transient failure may resolve later, while retryability also depends on side effects, budget, and policy.
5. **What should unknown vendor failures return?** A safe default public envelope and traceable internal diagnostics.

#### Scenario-based

1. **The happy path ends before recovery authorized can be verified. What do you return?** Preserve correlation across logs, traces, and customer-visible error identifiers. Keep the reason visible to callers.
2. **An incident shows sensitive leak. How do you recover?** A raw upstream exception reveals a query or credential. Sanitize public detail and protect internal logs.
3. **The request shape is valid but the current release shows schema mismatch. What should you test?** Branch on stable codes and keep prose presentation-only. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Identify the category from a typed exception or trusted reason code. Keep internal exception details access-controlled and emit safe public fields. Keep the evaluated facts attached to each work item. Label transient nature independently of whether a replay is safe. Give the orchestrator a deterministic next action such as repair, reauthenticate, retry, or reconcile. Preserve correlation across logs, traces, and customer-visible error identifiers.
2. **Upgrade the lab for a multi-tenant production deployment.** Define public errors with stable types, appropriate status, and reason. Redact payloads and separate safe detail from internal diagnostics. Give recognized errors explicit routing, deadlines, and fallback. Test exact expected codes and confirm proprietary or sensitive details are never returned. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Structured errors carry stable types and fields such as a public code, transient classification, safe detail, and correlation ID. Keep internal exception details access-controlled and emit safe public fields.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Opaque error | Look for Every failure returns internal_error. | Map known dependency and input failures to stable types. |
| Intermediate | Reproduce: Sensitive leak | Look for A raw upstream exception reveals a query or credential. | Sanitize public detail and protect internal logs. |
| Advanced | Reproduce: Retry flag confusion | Look for Unknown write outcome is marked safe to retry. | Separate transient classification from operation idempotence. |
| Debugging | Reproduce: Schema mismatch | Look for Callers depend on localized message text. | Branch on stable codes and keep prose presentation-only. |
| Production | Reproduce: Trace fragmentation | Look for The user cannot supply an identifier for a failed request. | Return a safe correlation reference mapped to protected telemetry. |

**Solutions**

1. Build a fixture for this boundary. Map known dependency and input failures to stable types. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Sanitize public detail and protect internal logs. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Separate transient classification from operation idempotence. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Branch on stable codes and keep prose presentation-only. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Return a safe correlation reference mapped to protected telemetry. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A tool error message tells the caller what failed and which recovery is permitted.
- Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.
- What is error messages? A tool error message tells the caller what failed and which recovery is permitted.
- What is the input to the lab? Tool result or error supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Emit actionable error. The output schema should let a caller distinguish it from stop or reconcile.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Identify the category from a typed exception or trusted reason code → Keep internal exception details access-controlled and emit safe public fields → Label transient nature independently of whether a replay is safe → Give the orchestrator a deterministic next action such as repair, reauthenticate, retry, or reconcile → Preserve correlation across logs, traces, and customer-visible error identifiers

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is error messages?**
   - A. A tool error message tells the caller what failed and which recovery is permitted.
   - B. Tool result or error supply the facts the workflow evaluates.
   - C. Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.
   - D. Label transient nature independently of whether a replay is safe.
2. **What is the input to the lab?**
   - A. Translate known exception classes to domain errors.
   - B. Tool result or error supply the facts the workflow evaluates.
   - C. Emit actionable error. The output schema should let a caller distinguish it from stop or reconcile.
   - D. A station display distinguishes a cancelled train from a delayed train because commuters choose different next actions.
3. **What observable outcome indicates the normal path?**
   - A. Identify the category from a typed exception or trusted reason code.
   - B. Portable and debuggable if detail is sanitized and schemas are versioned.
   - C. Emit actionable error. The output schema should let a caller distinguish it from stop or reconcile.
   - D. Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.
4. **What rule decides the main branch?**
   - A. A station display distinguishes a cancelled train from a delayed train because commuters choose different next actions.
   - B. Label transient nature independently of whether a replay is safe.
   - C. Every failure returns internal_error. Map known dependency and input failures to stable types.
   - D. Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.
5. **How would you explain the idea with an analogy?**
   - A. A station display distinguishes a cancelled train from a delayed train because commuters choose different next actions.
   - B. Identify the category from a typed exception or trusted reason code.
   - C. Translate known exception classes to domain errors.
   - D. A versioned set of failure classes with defined recovery semantics.
6. **What should happen before applying this operation?**
   - A. Human details can be localized while machine-readable codes remain stable.
   - B. Identify the category from a typed exception or trusted reason code.
   - C. Label transient nature independently of whether a replay is safe.
   - D. Portable and debuggable if detail is sanitized and schemas are versioned.
7. **Which state or observation should the next stage receive?**
   - A. Every failure returns internal_error. Map known dependency and input failures to stable types.
   - B. A safe reference used to join records about the same request across services.
   - C. Label transient nature independently of whether a replay is safe.
   - D. Translate known exception classes to domain errors.
8. **How does the simpler implementation work?**
   - A. Portable and debuggable if detail is sanitized and schemas are versioned.
   - B. A versioned set of failure classes with defined recovery semantics.
   - C. A transient failure may resolve later, while retryability also depends on side effects, budget, and policy.
   - D. Translate known exception classes to domain errors.
9. **When would you choose the second approach?**
   - A. Portable and debuggable if detail is sanitized and schemas are versioned.
   - B. Every failure returns internal_error. Map known dependency and input failures to stable types.
   - C. Human details can be localized while machine-readable codes remain stable.
   - D. A safe default public envelope and traceable internal diagnostics.
10. **How would you diagnose opaque error?**
   - A. A tool error message tells the caller what failed and which recovery is permitted.
   - B. Every failure returns internal_error. Map known dependency and input failures to stable types.
   - C. A versioned set of failure classes with defined recovery semantics.
   - D. A safe reference used to join records about the same request across services.

#### Conceptual questions

1. What is an error taxonomy?
2. Should messages be localized?
3. What is a correlation identifier?
4. What is the difference between retryable and transient?
5. What should unknown vendor failures return?

#### Scenario-based questions

1. The happy path ends before recovery authorized can be verified. What do you return?
2. An incident shows sensitive leak. How do you recover?
3. The request shape is valid but the current release shows schema mismatch. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A tool error message tells the caller what failed and which recovery is permitted.
2. B. Tool result or error supply the facts the workflow evaluates.
3. C. Emit actionable error. The output schema should let a caller distinguish it from stop or reconcile.
4. D. Transient error AND replay safe AND budget available is needed for retry. The error code alone does not authorize action.
5. A. A station display distinguishes a cancelled train from a delayed train because commuters choose different next actions.
6. B. Identify the category from a typed exception or trusted reason code.
7. C. Label transient nature independently of whether a replay is safe.
8. D. Translate known exception classes to domain errors.
9. A. Portable and debuggable if detail is sanitized and schemas are versioned.
10. B. Every failure returns internal_error. Map known dependency and input failures to stable types.

**Conceptual**

1. A versioned set of failure classes with defined recovery semantics.
2. Human details can be localized while machine-readable codes remain stable.
3. A safe reference used to join records about the same request across services.
4. A transient failure may resolve later, while retryability also depends on side effects, budget, and policy.
5. A safe default public envelope and traceable internal diagnostics.

**Scenario-based**

1. Preserve correlation across logs, traces, and customer-visible error identifiers. Keep the reason visible to callers.
2. A raw upstream exception reveals a query or credential. Sanitize public detail and protect internal logs.
3. Branch on stable codes and keep prose presentation-only. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review how typed tool work enters the graph. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Explore registration, callable descriptions, and validation. [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools).
- Read the interoperable format for structured errors. [Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html).
- Understand ambiguous effect outcomes. [Making retries safe](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

---

## 3.4 Timeouts

### 1. Introduction

A timeout limits how long a caller waits for a particular operation.

A deadline bounds the entire request. Each tool attempt receives the smaller of its configured timeout and the request time remaining.

**Analogy.** A train connection has a departure deadline. A taxi estimate cannot extend the time until the train leaves.

> 💡 **In Hinglish**
> Har tool ka wait limit rakho aur request ki total deadline bhi check karo.

### 2. Why Is It Required?

A slow dependency can use every worker, build queues, and cause unrelated requests to miss their latency goals. Choose timeout budgets based on measured dependency latency and user-visible requirements. Cancellation of waiting does not establish whether a remote operation committed.

### 3. Prerequisites

- Review Error Messages and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **compute attempt wait bound** step needs.

### 4. Internal Working

1. Measure time using a monotonic clock for elapsed durations.
2. Determine remaining request time at the moment of dispatch.
3. Cap each attempt by its configured limit and remaining time.
4. On timeout cancel cooperative local work when possible and record the outcome.
5. For remote writes, reconcile uncertain effects before any action that could duplicate the write.

**Calculation or invariant.** Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Tool call and deadlines] --> B[Compute attempt wait bound]
    B --> C{Result within time?}
    C -->|Yes| D[Return validated result]
    C -->|No| E[Timeout and reconcile when needed]
```

The first node receives **tool call and deadlines**. The **compute attempt wait bound** step evaluates the state and selects a branch. Consumers can distinguish **return validated result** from **timeout and reconcile when needed** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Connection and read bounds | Limit individual network phases. | Useful for protocol control. Combine with an end-to-end deadline. |
| Operation timeout | Bound one attempt including its local steps. | Simple but insufficient to bound multiple retries by itself. |
| Request deadline | Share remaining time across queues, steps, and attempts. | Supports predictable user latency but requires propagation and instrumentation. |

### 7. Real-World Example

A synthetic inventory read would wait half a second. Its attempt budget is 20 milliseconds, so the async fixture records a timeout without waiting for all half a second.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `tool_timeouts.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import asyncio
import math


async def lookup(delay):
    await asyncio.sleep(delay)
    return {"status": "ok", "stock": 4}


async def fetch(payload):
    values = [payload["delay_ms"], payload["tool_timeout_ms"], payload["remaining_ms"]]
    if any(not math.isfinite(value) or value < 0 for value in values):
        raise ValueError("durations must be finite and nonnegative")
    allowance = min(values[1:])
    if allowance == 0:
        return {"status": "not_dispatched", "effective_timeout_ms": 0}
    try:
        return await asyncio.wait_for(lookup(values[0] / 1000), allowance / 1000)
    except TimeoutError:
        return {"status": "timeout", "effective_timeout_ms": allowance}


def run(payload):
    return asyncio.run(fetch(payload))

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `tool_timeouts.json`.

```json
{
  "delay_ms": 500,
  "tool_timeout_ms": 20,
  "remaining_ms": 100
}
```

```powershell
Get-Content -Raw tool_timeouts.json | .\.venv\Scripts\python.exe tool_timeouts.py
```

Expected result:

```json
{
  "status": "timeout",
  "effective_timeout_ms": 20
}
```

The 20-millisecond cap is smaller than the remaining 100 milliseconds, so the async call receives that allowance. The simulated delay is longer and the fixture reports a timeout. Use the async fetch function directly inside an existing event loop rather than nesting asyncio.run.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `tool_timeouts_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from tool_timeouts import run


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
Get-Content -Raw tool_timeouts.json | .\.venv\Scripts\python.exe tool_timeouts_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Configuration | Set per-operation time caps and a shared end-to-end deadline. |
| Networking | Use phase timeouts supported by the client and propagate deadlines where possible. |
| Reliability | Separate waiting cancellation from remote effect confirmation. |
| Metrics | Report phase latency, request latency, cancelled work, and unknown write states. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The 20-millisecond cap is smaller than the remaining 100 milliseconds, so the async call receives that allowance.
2. The simulated delay is longer and the fixture reports a timeout.
3. Use the async fetch function directly inside an existing event loop rather than nesting asyncio.run.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Hung operation | Requests wait despite an expired user deadline. | Check effective time before dispatch and wrap permitted attempts. |
| Cancellation lag | The tool continues cleanup after the timeout. | Keep cancellation cooperative and measure elapsed cleanup separately. |
| False no-effect claim | A remote write eventually appears after a timeout. | Reconcile before repeat and communicate an unknown outcome. |
| Queue time ignored | Users see higher latency than the reported tool span. | Start timing at ingress and include queueing. |
| Too-short thresholds | Most calls time out at the normal latency tail. | Benchmark dependency behavior and agree on an acceptable false-timeout rate. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A deadline bounds the entire request. Each tool attempt receives the smaller of its configured timeout and the request time remaining. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Useful for protocol control. Combine with an end-to-end deadline. **Security and maintainability.** Set per-operation time caps and a shared end-to-end deadline. As the workflow scales, compare this design with request deadline using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Connection and read bounds | Useful for protocol control. Combine with an end-to-end deadline. |
| Dynamic or distributed operation | Request deadline | Supports predictable user latency but requires propagation and instrumentation. |

### 15. Best Practices and Common Mistakes

- Determine remaining request time at the moment of dispatch.
- On timeout cancel cooperative local work when possible and record the outcome.
- Reconcile before repeat and communicate an unknown outcome.
- Benchmark dependency behavior and agree on an acceptable false-timeout rate.
- Set per-operation time caps and a shared end-to-end deadline.
- Keep timeout and reconcile when needed visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is timeouts?** A timeout limits how long a caller waits for a particular operation.
2. **What is the input to the lab?** Tool call and deadlines supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return validated result. The output schema should let a caller distinguish it from timeout and reconcile when needed.
4. **What rule decides the main branch?** Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.
5. **How would you explain the idea with an analogy?** A train connection has a departure deadline. A taxi estimate cannot extend the time until the train leaves.

#### Intermediate

1. **What should happen before applying this operation?** Measure time using a monotonic clock for elapsed durations.
2. **Which state or observation should the next stage receive?** Cap each attempt by its configured limit and remaining time.
3. **How does the simpler implementation work?** Limit individual network phases.
4. **When would you choose the second approach?** Simple but insufficient to bound multiple retries by itself.
5. **How would you diagnose hung operation?** Requests wait despite an expired user deadline. Check effective time before dispatch and wrap permitted attempts.

#### Advanced

1. **Does waiting timeout guarantee downstream cancellation?** No. The remote service can continue or commit after the caller stops waiting.
2. **Why use monotonic clocks?** They measure duration without wall-clock adjustments.
3. **What is the timeout cost of retrying?** Each attempt and delay spends the total request allowance.
4. **How do you choose timeout values?** Measure dependency latency under expected load and allocate the total deadline across phases.
5. **What happens when a coroutine resists cancellation?** The wait can exceed the nominal timeout during cancellation handling, and isolation may be needed.

#### Scenario-based

1. **The happy path ends before result within time can be verified. What do you return?** For remote writes, reconcile uncertain effects before any action that could duplicate the write. Keep the reason visible to callers.
2. **An incident shows cancellation lag. How do you recover?** The tool continues cleanup after the timeout. Keep cancellation cooperative and measure elapsed cleanup separately.
3. **The request shape is valid but the current release shows queue time ignored. What should you test?** Start timing at ingress and include queueing. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Measure time using a monotonic clock for elapsed durations. Determine remaining request time at the moment of dispatch. Keep the evaluated facts attached to each work item. Cap each attempt by its configured limit and remaining time. On timeout cancel cooperative local work when possible and record the outcome. For remote writes, reconcile uncertain effects before any action that could duplicate the write.
2. **Upgrade the lab for a multi-tenant production deployment.** Set per-operation time caps and a shared end-to-end deadline. Use phase timeouts supported by the client and propagate deadlines where possible. Separate waiting cancellation from remote effect confirmation. Report phase latency, request latency, cancelled work, and unknown write states. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A deadline bounds the entire request. Each tool attempt receives the smaller of its configured timeout and the request time remaining. Determine remaining request time at the moment of dispatch.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Hung operation | Look for Requests wait despite an expired user deadline. | Check effective time before dispatch and wrap permitted attempts. |
| Intermediate | Reproduce: Cancellation lag | Look for The tool continues cleanup after the timeout. | Keep cancellation cooperative and measure elapsed cleanup separately. |
| Advanced | Reproduce: False no-effect claim | Look for A remote write eventually appears after a timeout. | Reconcile before repeat and communicate an unknown outcome. |
| Debugging | Reproduce: Queue time ignored | Look for Users see higher latency than the reported tool span. | Start timing at ingress and include queueing. |
| Production | Reproduce: Too-short thresholds | Look for Most calls time out at the normal latency tail. | Benchmark dependency behavior and agree on an acceptable false-timeout rate. |

**Solutions**

1. Build a fixture for this boundary. Check effective time before dispatch and wrap permitted attempts. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Keep cancellation cooperative and measure elapsed cleanup separately. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Reconcile before repeat and communicate an unknown outcome. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Start timing at ingress and include queueing. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Benchmark dependency behavior and agree on an acceptable false-timeout rate. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A timeout limits how long a caller waits for a particular operation.
- Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.
- What is timeouts? A timeout limits how long a caller waits for a particular operation.
- What is the input to the lab? Tool call and deadlines supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return validated result. The output schema should let a caller distinguish it from timeout and reconcile when needed.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Measure time using a monotonic clock for elapsed durations → Determine remaining request time at the moment of dispatch → Cap each attempt by its configured limit and remaining time → On timeout cancel cooperative local work when possible and record the outcome → For remote writes, reconcile uncertain effects before any action that could duplicate the write

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is timeouts?**
   - A. A timeout limits how long a caller waits for a particular operation.
   - B. Tool call and deadlines supply the facts the workflow evaluates.
   - C. Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.
   - D. Cap each attempt by its configured limit and remaining time.
2. **What is the input to the lab?**
   - A. Limit individual network phases.
   - B. Tool call and deadlines supply the facts the workflow evaluates.
   - C. Return validated result. The output schema should let a caller distinguish it from timeout and reconcile when needed.
   - D. A train connection has a departure deadline. A taxi estimate cannot extend the time until the train leaves.
3. **What observable outcome indicates the normal path?**
   - A. Measure time using a monotonic clock for elapsed durations.
   - B. Simple but insufficient to bound multiple retries by itself.
   - C. Return validated result. The output schema should let a caller distinguish it from timeout and reconcile when needed.
   - D. Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.
4. **What rule decides the main branch?**
   - A. A train connection has a departure deadline. A taxi estimate cannot extend the time until the train leaves.
   - B. Cap each attempt by its configured limit and remaining time.
   - C. Requests wait despite an expired user deadline. Check effective time before dispatch and wrap permitted attempts.
   - D. Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.
5. **How would you explain the idea with an analogy?**
   - A. A train connection has a departure deadline. A taxi estimate cannot extend the time until the train leaves.
   - B. Measure time using a monotonic clock for elapsed durations.
   - C. Limit individual network phases.
   - D. No. The remote service can continue or commit after the caller stops waiting.
6. **What should happen before applying this operation?**
   - A. They measure duration without wall-clock adjustments.
   - B. Measure time using a monotonic clock for elapsed durations.
   - C. Cap each attempt by its configured limit and remaining time.
   - D. Simple but insufficient to bound multiple retries by itself.
7. **Which state or observation should the next stage receive?**
   - A. Requests wait despite an expired user deadline. Check effective time before dispatch and wrap permitted attempts.
   - B. Each attempt and delay spends the total request allowance.
   - C. Cap each attempt by its configured limit and remaining time.
   - D. Limit individual network phases.
8. **How does the simpler implementation work?**
   - A. Simple but insufficient to bound multiple retries by itself.
   - B. No. The remote service can continue or commit after the caller stops waiting.
   - C. Measure dependency latency under expected load and allocate the total deadline across phases.
   - D. Limit individual network phases.
9. **When would you choose the second approach?**
   - A. Simple but insufficient to bound multiple retries by itself.
   - B. Requests wait despite an expired user deadline. Check effective time before dispatch and wrap permitted attempts.
   - C. They measure duration without wall-clock adjustments.
   - D. The wait can exceed the nominal timeout during cancellation handling, and isolation may be needed.
10. **How would you diagnose hung operation?**
   - A. A timeout limits how long a caller waits for a particular operation.
   - B. Requests wait despite an expired user deadline. Check effective time before dispatch and wrap permitted attempts.
   - C. No. The remote service can continue or commit after the caller stops waiting.
   - D. Each attempt and delay spends the total request allowance.

#### Conceptual questions

1. Does waiting timeout guarantee downstream cancellation?
2. Why use monotonic clocks?
3. What is the timeout cost of retrying?
4. How do you choose timeout values?
5. What happens when a coroutine resists cancellation?

#### Scenario-based questions

1. The happy path ends before result within time can be verified. What do you return?
2. An incident shows cancellation lag. How do you recover?
3. The request shape is valid but the current release shows queue time ignored. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A timeout limits how long a caller waits for a particular operation.
2. B. Tool call and deadlines supply the facts the workflow evaluates.
3. C. Return validated result. The output schema should let a caller distinguish it from timeout and reconcile when needed.
4. D. Effective timeout = min(operation cap, remaining request time). If remaining time ≤ 0, skip dispatch.
5. A. A train connection has a departure deadline. A taxi estimate cannot extend the time until the train leaves.
6. B. Measure time using a monotonic clock for elapsed durations.
7. C. Cap each attempt by its configured limit and remaining time.
8. D. Limit individual network phases.
9. A. Simple but insufficient to bound multiple retries by itself.
10. B. Requests wait despite an expired user deadline. Check effective time before dispatch and wrap permitted attempts.

**Conceptual**

1. No. The remote service can continue or commit after the caller stops waiting.
2. They measure duration without wall-clock adjustments.
3. Each attempt and delay spends the total request allowance.
4. Measure dependency latency under expected load and allocate the total deadline across phases.
5. The wait can exceed the nominal timeout during cancellation handling, and isolation may be needed.

**Scenario-based**

1. For remote writes, reconcile uncertain effects before any action that could duplicate the write. Keep the reason visible to callers.
2. The tool continues cleanup after the timeout. Keep cancellation cooperative and measure elapsed cleanup separately.
3. Start timing at ingress and include queueing. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Understand graph boundaries and state. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Read engineering guidance on deadlines and retry amplification. [AWS Builders’ Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- Review documented cancellation behavior. [Python asyncio timeouts](https://docs.python.org/3.11/library/asyncio-task.html).

---

## 3.5 Retries

### 1. Introduction

A retry repeats an operation after a failure that may clear on another attempt.

A safe retry combines a classified transient failure, confirmed replay safety, a bounded attempt and deadline policy, and randomized backoff.

**Analogy.** If a shop line is temporarily blocked, waiting and trying once can help. Repeating an uncertain payment can charge twice.

> 💡 **In Hinglish**
> Retry tabhi karo jab error temporary ho, request replay safe ho, aur budget bacha ho.

### 2. Why Is It Required?

Retrying can recover from brief faults. During an outage, synchronized retries amplify load exactly when a dependency is least able to handle it. Put retries at a deliberate layer and cap them. A circuit breaker can short-circuit repeated failures and allow a limited probe after a cooling interval.

### 3. Prerequisites

- Review Timeouts and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **check safe replay and schedule delay** step needs.

### 4. Internal Working

1. Classify the failure and identify whether the operation is safe to repeat.
2. Keep attempt limits, elapsed deadlines, and retry budget shared for the logical operation.
3. Compute capped exponential backoff and draw full jitter from zero through that cap.
4. Respect an applicable retry-after hint as a minimum wait within the remaining budget.
5. Open a separate breaker after excessive failures, then limit probes during recovery.

**Calculation or invariant.** For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Typed failure and policy] --> B[Check safe replay and schedule delay]
    B --> C{Safe within remaining limit?}
    C -->|Yes| D[Retry one attempt]
    C -->|No| E[Return failure or reconcile]
```

The first node receives **typed failure and policy**. The **check safe replay and schedule delay** step evaluates the state and selects a branch. Consumers can distinguish **retry one attempt** from **return failure or reconcile** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Immediate retry | Try again with no added delay. | Suitable only for rare cheap local faults under load controls. |
| Exponential backoff with jitter | Increase a capped delay and spread client attempts. | Standard choice for transient remote errors with safe replay. |
| Circuit breaker | Temporarily block calls, then permit bounded half-open probes. | Helps stop outage amplification. Tune signals to avoid rejecting healthy traffic. |

### 7. Real-World Example

A fictional read returns unavailable and then succeeds on the next attempt. A seeded random number generates a reproducible full-jitter delay. The fixture records scheduled delay without sleeping.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `tool_retries.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import random

TRANSIENT = {"timeout", "unavailable", "rate_limited"}


def run(payload):
    rng = random.Random(payload["seed"])
    spent = 0
    delays = []
    outcomes = payload["outcomes"]
    allowed = min(len(outcomes), payload["max_attempts"])
    for index, outcome in enumerate(outcomes[:allowed]):
        if outcome == "ok":
            return {"status": "ok", "attempts": index + 1, "delays_ms": delays}
        if (outcome not in TRANSIENT or not payload["safe_replay"]
                or index + 1 >= allowed):
            return {"status": "stopped", "attempts": index + 1, "delays_ms": delays}
        ceiling = min(payload["cap_ms"], payload["base_ms"] * 2 ** index)
        delay = rng.randint(0, ceiling)
        if spent + delay >= payload["wait_budget_ms"]:
            return {"status": "deadline", "attempts": index + 1, "delays_ms": delays}
        delays.append(delay)
        spent += delay
    return {"status": "not_dispatched", "attempts": 0, "delays_ms": delays}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `tool_retries.json`.

```json
{
  "seed": 7,
  "outcomes": [
    "unavailable",
    "ok"
  ],
  "max_attempts": 3,
  "base_ms": 100,
  "cap_ms": 500,
  "safe_replay": true,
  "wait_budget_ms": 250
}
```

```powershell
Get-Content -Raw tool_retries.json | .\.venv\Scripts\python.exe tool_retries.py
```

Expected result:

```json
{
  "status": "ok",
  "attempts": 2,
  "delays_ms": [
    41
  ]
}
```

The unavailable result is an eligible transient failure and the fictional read is safe to replay. A seeded random draw schedules 41 milliseconds. The next fixture observation succeeds. In production subtract attempted execution time and any queue delay from a monotonic application deadline as well.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `tool_retries_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from tool_retries import run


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
Get-Content -Raw tool_retries.json | .\.venv\Scripts\python.exe tool_retries_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Policy | Configure transient classes, attempt limits, delay caps, and route-specific budgets. |
| Idempotency | Require a stable request key and authoritative replays for writes. |
| Breaker | Use closed, open, and half-open states with carefully counted eligible failures. |
| Testing | Use injected clocks and random sources to test deadlines, jitter, and recovery deterministically. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The unavailable result is an eligible transient failure and the fictional read is safe to replay.
2. A seeded random draw schedules 41 milliseconds.
3. The next fixture observation succeeds.
4. In production subtract attempted execution time and any queue delay from a monotonic application deadline as well.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Permanent fault loop | The same validation error is retried. | Retry only explicitly transient categories. |
| Thundering herd | Retries align at identical timestamps. | Add jitter and shared retry quotas. |
| Duplicate effect | An ambiguous write is submitted again. | Check server idempotency or reconcile before replay. |
| Layered retry storm | Multiple middleware layers each retry. | Assign one policy owner and measure total attempts. |
| Breaker never closes | All probes remain suppressed after cooldown. | Allow a limited half-open probe and define bounded recovery transitions. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A safe retry combines a classified transient failure, confirmed replay safety, a bounded attempt and deadline policy, and randomized backoff. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Suitable only for rare cheap local faults under load controls. **Security and maintainability.** Configure transient classes, attempt limits, delay caps, and route-specific budgets. As the workflow scales, compare this design with circuit breaker using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Immediate retry | Suitable only for rare cheap local faults under load controls. |
| Dynamic or distributed operation | Circuit breaker | Helps stop outage amplification. Tune signals to avoid rejecting healthy traffic. |

### 15. Best Practices and Common Mistakes

- Keep attempt limits, elapsed deadlines, and retry budget shared for the logical operation.
- Respect an applicable retry-after hint as a minimum wait within the remaining budget.
- Check server idempotency or reconcile before replay.
- Allow a limited half-open probe and define bounded recovery transitions.
- Configure transient classes, attempt limits, delay caps, and route-specific budgets.
- Keep return failure or reconcile visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is retries?** A retry repeats an operation after a failure that may clear on another attempt.
2. **What is the input to the lab?** Typed failure and policy supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Retry one attempt. The output schema should let a caller distinguish it from return failure or reconcile.
4. **What rule decides the main branch?** For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].
5. **How would you explain the idea with an analogy?** If a shop line is temporarily blocked, waiting and trying once can help. Repeating an uncertain payment can charge twice.

#### Intermediate

1. **What should happen before applying this operation?** Classify the failure and identify whether the operation is safe to repeat.
2. **Which state or observation should the next stage receive?** Compute capped exponential backoff and draw full jitter from zero through that cap.
3. **How does the simpler implementation work?** Try again with no added delay.
4. **When would you choose the second approach?** Standard choice for transient remote errors with safe replay.
5. **How would you diagnose permanent fault loop?** The same validation error is retried. Retry only explicitly transient categories.

#### Advanced

1. **Why randomize delay?** It reduces synchronization when many clients observe the same outage.
2. **What is exponential backoff?** A delay ceiling grows by a factor, usually two, until it reaches a cap.
3. **When is Retry-After used?** Use a valid service hint as a wait constraint when safe and within the remaining request deadline.
4. **Is a circuit breaker a retry loop?** It suppresses dispatch during sustained faults and permits constrained probes later.
5. **What is attempt amplification?** Multiple retry layers can multiply the number of calls per original request.

#### Scenario-based

1. **The happy path ends before safe within remaining limit can be verified. What do you return?** Open a separate breaker after excessive failures, then limit probes during recovery. Keep the reason visible to callers.
2. **An incident shows thundering herd. How do you recover?** Retries align at identical timestamps. Add jitter and shared retry quotas.
3. **The request shape is valid but the current release shows layered retry storm. What should you test?** Assign one policy owner and measure total attempts. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Classify the failure and identify whether the operation is safe to repeat. Keep attempt limits, elapsed deadlines, and retry budget shared for the logical operation. Keep the evaluated facts attached to each work item. Compute capped exponential backoff and draw full jitter from zero through that cap. Respect an applicable retry-after hint as a minimum wait within the remaining budget. Open a separate breaker after excessive failures, then limit probes during recovery.
2. **Upgrade the lab for a multi-tenant production deployment.** Configure transient classes, attempt limits, delay caps, and route-specific budgets. Require a stable request key and authoritative replays for writes. Use closed, open, and half-open states with carefully counted eligible failures. Use injected clocks and random sources to test deadlines, jitter, and recovery deterministically. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A safe retry combines a classified transient failure, confirmed replay safety, a bounded attempt and deadline policy, and randomized backoff. Keep attempt limits, elapsed deadlines, and retry budget shared for the logical operation.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Permanent fault loop | Look for The same validation error is retried. | Retry only explicitly transient categories. |
| Intermediate | Reproduce: Thundering herd | Look for Retries align at identical timestamps. | Add jitter and shared retry quotas. |
| Advanced | Reproduce: Duplicate effect | Look for An ambiguous write is submitted again. | Check server idempotency or reconcile before replay. |
| Debugging | Reproduce: Layered retry storm | Look for Multiple middleware layers each retry. | Assign one policy owner and measure total attempts. |
| Production | Reproduce: Breaker never closes | Look for All probes remain suppressed after cooldown. | Allow a limited half-open probe and define bounded recovery transitions. |

**Solutions**

1. Build a fixture for this boundary. Retry only explicitly transient categories. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Add jitter and shared retry quotas. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Check server idempotency or reconcile before replay. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Assign one policy owner and measure total attempts. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Allow a limited half-open probe and define bounded recovery transitions. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A retry repeats an operation after a failure that may clear on another attempt.
- For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].
- What is retries? A retry repeats an operation after a failure that may clear on another attempt.
- What is the input to the lab? Typed failure and policy supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Retry one attempt. The output schema should let a caller distinguish it from return failure or reconcile.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Classify the failure and identify whether the operation is safe to repeat → Keep attempt limits, elapsed deadlines, and retry budget shared for the logical operation → Compute capped exponential backoff and draw full jitter from zero through that cap → Respect an applicable retry-after hint as a minimum wait within the remaining budget → Open a separate breaker after excessive failures, then limit probes during recovery

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is retries?**
   - A. A retry repeats an operation after a failure that may clear on another attempt.
   - B. Typed failure and policy supply the facts the workflow evaluates.
   - C. For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].
   - D. Compute capped exponential backoff and draw full jitter from zero through that cap.
2. **What is the input to the lab?**
   - A. Try again with no added delay.
   - B. Typed failure and policy supply the facts the workflow evaluates.
   - C. Retry one attempt. The output schema should let a caller distinguish it from return failure or reconcile.
   - D. If a shop line is temporarily blocked, waiting and trying once can help. Repeating an uncertain payment can charge twice.
3. **What observable outcome indicates the normal path?**
   - A. Classify the failure and identify whether the operation is safe to repeat.
   - B. Standard choice for transient remote errors with safe replay.
   - C. Retry one attempt. The output schema should let a caller distinguish it from return failure or reconcile.
   - D. For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].
4. **What rule decides the main branch?**
   - A. If a shop line is temporarily blocked, waiting and trying once can help. Repeating an uncertain payment can charge twice.
   - B. Compute capped exponential backoff and draw full jitter from zero through that cap.
   - C. The same validation error is retried. Retry only explicitly transient categories.
   - D. For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].
5. **How would you explain the idea with an analogy?**
   - A. If a shop line is temporarily blocked, waiting and trying once can help. Repeating an uncertain payment can charge twice.
   - B. Classify the failure and identify whether the operation is safe to repeat.
   - C. Try again with no added delay.
   - D. It reduces synchronization when many clients observe the same outage.
6. **What should happen before applying this operation?**
   - A. A delay ceiling grows by a factor, usually two, until it reaches a cap.
   - B. Classify the failure and identify whether the operation is safe to repeat.
   - C. Compute capped exponential backoff and draw full jitter from zero through that cap.
   - D. Standard choice for transient remote errors with safe replay.
7. **Which state or observation should the next stage receive?**
   - A. The same validation error is retried. Retry only explicitly transient categories.
   - B. Use a valid service hint as a wait constraint when safe and within the remaining request deadline.
   - C. Compute capped exponential backoff and draw full jitter from zero through that cap.
   - D. Try again with no added delay.
8. **How does the simpler implementation work?**
   - A. Standard choice for transient remote errors with safe replay.
   - B. It reduces synchronization when many clients observe the same outage.
   - C. It suppresses dispatch during sustained faults and permits constrained probes later.
   - D. Try again with no added delay.
9. **When would you choose the second approach?**
   - A. Standard choice for transient remote errors with safe replay.
   - B. The same validation error is retried. Retry only explicitly transient categories.
   - C. A delay ceiling grows by a factor, usually two, until it reaches a cap.
   - D. Multiple retry layers can multiply the number of calls per original request.
10. **How would you diagnose permanent fault loop?**
   - A. A retry repeats an operation after a failure that may clear on another attempt.
   - B. The same validation error is retried. Retry only explicitly transient categories.
   - C. It reduces synchronization when many clients observe the same outage.
   - D. Use a valid service hint as a wait constraint when safe and within the remaining request deadline.

#### Conceptual questions

1. Why randomize delay?
2. What is exponential backoff?
3. When is Retry-After used?
4. Is a circuit breaker a retry loop?
5. What is attempt amplification?

#### Scenario-based questions

1. The happy path ends before safe within remaining limit can be verified. What do you return?
2. An incident shows thundering herd. How do you recover?
3. The request shape is valid but the current release shows layered retry storm. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A retry repeats an operation after a failure that may clear on another attempt.
2. B. Typed failure and policy supply the facts the workflow evaluates.
3. C. Retry one attempt. The output schema should let a caller distinguish it from return failure or reconcile.
4. D. For retry index i starting at zero, cap = min(maximum, base × 2^i) and choose delay uniformly from [0, cap].
5. A. If a shop line is temporarily blocked, waiting and trying once can help. Repeating an uncertain payment can charge twice.
6. B. Classify the failure and identify whether the operation is safe to repeat.
7. C. Compute capped exponential backoff and draw full jitter from zero through that cap.
8. D. Try again with no added delay.
9. A. Standard choice for transient remote errors with safe replay.
10. B. The same validation error is retried. Retry only explicitly transient categories.

**Conceptual**

1. It reduces synchronization when many clients observe the same outage.
2. A delay ceiling grows by a factor, usually two, until it reaches a cap.
3. Use a valid service hint as a wait constraint when safe and within the remaining request deadline.
4. It suppresses dispatch during sustained faults and permits constrained probes later.
5. Multiple retry layers can multiply the number of calls per original request.

**Scenario-based**

1. Open a separate breaker after excessive failures, then limit probes during recovery. Keep the reason visible to callers.
2. Retries align at identical timestamps. Add jitter and shared retry quotas.
3. Assign one policy owner and measure total attempts. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Understand graph boundaries and state. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Read engineering guidance on deadlines and retry amplification. [AWS Builders’ Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- Review closed, open, and half-open operation. [Microsoft Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker).
- Read retry-related HTTP semantics. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html).

---

## 3.6 Tool Choice

### 1. Introduction

Tool choice selects the capability that can legally and effectively serve the current request.

A host exposes an allowed registry and validates a typed model or deterministic selection against scope, argument constraints, and available capabilities.

**Analogy.** A helpdesk operator chooses the order-read console for a tracking question and a reviewer queue for a disputed payment.

> 💡 **In Hinglish**
> Intent se candidate tool choose karo, par scope aur arguments executor validate kare.

### 2. Why Is It Required?

When many similar tools are shown to a model, naming collisions and overlapping descriptions increase mistakes. An unrestricted caller can propose a tool it cannot use. Compare deterministic routing for predictable tasks with model selection for genuinely ambiguous cases, then apply the same runtime authorization.

### 3. Prerequisites

- Review Retries and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **filter capabilities and resolve selection** step needs.

### 4. Internal Working

1. Register each operation with a precise description, input schema, and required authority.
2. Discover tools from configured sources and compare their contracts before publishing a subset.
3. Select from relevant tools using a deterministic policy or model proposal.
4. Validate the proposed name and arguments and recheck service authorization before dispatch.
5. Return a safe typed result and evaluate selection accuracy, argument correctness, and abstentions.

**Calculation or invariant.** Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Recognized intent and registry] --> B[Filter capabilities and resolve selection]
    B --> C{Tool permitted and suitable?}
    C -->|Yes| D[Dispatch validated call]
    C -->|No| E[Abstain or route to review]
```

The first node receives **recognized intent and registry**. The **filter capabilities and resolve selection** step evaluates the state and selects a branch. Consumers can distinguish **dispatch validated call** from **abstain or route to review** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Deterministic router | Use known intent-to-tool mapping. | Reliable and fast for stable taxonomies. |
| Model-assisted choice | Pass scoped definitions and accept a typed tool proposal. | Useful for open language, but proposal validity needs independent validation. |
| Hybrid selection | Filter by authorization and domain before model-assisted ranking. | Useful at scale and reduces choice ambiguity. Requires registry and policy governance. |

### 7. Real-World Example

A fictional support app knows how to track an order and request a refund. A standard customer can select status retrieval but receives a review disposition for refund initiation.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `tool_choice.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
REGISTRY = {"track_order": "order_status", "request_refund": "refund_request"}
FOR_ROLE = {"customer": {"order_status"}, "review_agent": set(REGISTRY.values())}


def run(payload):
    tool = REGISTRY.get(payload["intent"])
    if tool is None:
        return {"status": "no_tool"}
    if tool not in FOR_ROLE.get(payload["fixture_role"], set()):
        return {"status": "review", "reason": "capability_denied"}
    return {"status": "selected", "tool": tool}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `tool_choice.json`.

```json
{
  "intent": "track_order",
  "fixture_role": "customer"
}
```

```powershell
Get-Content -Raw tool_choice.json | .\.venv\Scripts\python.exe tool_choice.py
```

Expected result:

```json
{
  "status": "selected",
  "tool": "order_status"
}
```

Resolve the meaningful intent through the allowlisted registry, then verify that the fixture role includes the selected tool. The lab returns a selection, not an invocation. A real handler must derive roles and resource scope from authenticated context.

### 9. Framework-Based Implementation

The following LangChain Core `1.9.6` listing declares a typed function with `@tool` and executes it only after the same deterministic selection check. No model credentials are needed. In a model integration, expose the filtered tool schemas via the provider's `bind_tools` implementation and validate its structured proposal through the same gate. Save as `tool_choice_langchain.py`. [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools) · [Pinned LangChain Core](https://pypi.org/project/langchain-core/1.9.6/)

```python
import json
import sys

from langchain_core.tools import tool

from tool_choice import run


@tool
def order_status(order_id: str) -> dict:
    """Look up the tracking state of the one fictional order."""
    if order_id != "O-104":
        return {"status": "unavailable"}
    return {"status": "in_transit"}


if __name__ == "__main__":
    selection = run(json.load(sys.stdin))
    if selection.get("tool") == "order_status":
        selection["result"] = order_status.invoke({"order_id": "O-104"})
    print(json.dumps(selection, indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langchain-core==1.9.6"
Get-Content -Raw tool_choice.json | .\.venv\Scripts\python.exe tool_choice_langchain.py
```

The sample yields `{"status":"selected","tool":"order_status","result":{"status":"in_transit"}}`. The registry advertises a refund candidate in Python, while this remote-free tool listing exposes only the fictional order read. Production dispatch must check resource ownership in addition to role.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Registration | Publish stable identifiers, owner, schema, side effects, and version. |
| Access | Derive permissions from runtime context and enforce at service boundaries. |
| Execution | Capture proposal, validation, dispatch, and sanitized result as separate events. |
| Evaluation | Judge correct tool, arguments, authorization, and final outcome independently. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Resolve the meaningful intent through the allowlisted registry, then verify that the fixture role includes the selected tool.
2. The lab returns a selection, not an invocation.
3. A real handler must derive roles and resource scope from authenticated context.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Similar names | get_order and find_order are confused. | Differentiate inputs and descriptions and benchmark likely collisions. |
| Registry drift | Model chooses a formerly registered operation. | Pin registry versions and handle missing tools as explicit failures. |
| Argument hallucination | A plausible order ID is fabricated. | Ground arguments in trusted sources or ask a clarifying question. |
| Mis-scoped capability | A read-only customer can see a write tool. | Filter by role and recheck in the downstream service. |
| Forced tool selection | A greeting results in an irrelevant invocation. | Permit abstention and evaluate no-tool cases. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A host exposes an allowed registry and validates a typed model or deterministic selection against scope, argument constraints, and available capabilities. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Reliable and fast for stable taxonomies. **Security and maintainability.** Publish stable identifiers, owner, schema, side effects, and version. As the workflow scales, compare this design with hybrid selection using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Deterministic router | Reliable and fast for stable taxonomies. |
| Dynamic or distributed operation | Hybrid selection | Useful at scale and reduces choice ambiguity. Requires registry and policy governance. |

### 15. Best Practices and Common Mistakes

- Discover tools from configured sources and compare their contracts before publishing a subset.
- Validate the proposed name and arguments and recheck service authorization before dispatch.
- Ground arguments in trusted sources or ask a clarifying question.
- Permit abstention and evaluate no-tool cases.
- Publish stable identifiers, owner, schema, side effects, and version.
- Keep abstain or route to review visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is tool choice?** Tool choice selects the capability that can legally and effectively serve the current request.
2. **What is the input to the lab?** Recognized intent and registry supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Dispatch validated call. The output schema should let a caller distinguish it from abstain or route to review.
4. **What rule decides the main branch?** Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.
5. **How would you explain the idea with an analogy?** A helpdesk operator chooses the order-read console for a tracking question and a reviewer queue for a disputed payment.

#### Intermediate

1. **What should happen before applying this operation?** Register each operation with a precise description, input schema, and required authority.
2. **Which state or observation should the next stage receive?** Select from relevant tools using a deterministic policy or model proposal.
3. **How does the simpler implementation work?** Use known intent-to-tool mapping.
4. **When would you choose the second approach?** Useful for open language, but proposal validity needs independent validation.
5. **How would you diagnose similar names?** get_order and find_order are confused. Differentiate inputs and descriptions and benchmark likely collisions.

#### Advanced

1. **How does a model choose a tool?** It predicts a tool proposal from the user context and supplied descriptions, schemas, and instructions.
2. **Can selection be useful without an LLM?** Yes. A deterministic router is preferable for stable intent mappings that meet the quality requirements.
3. **What is tool discovery?** A client obtains available capabilities and schemas from a configured registry or protocol server.
4. **Why offer a no-tool choice?** Some messages do not require tool work and forced dispatch can add cost or unintended effects.
5. **How do you judge tool accuracy?** Compare chosen operation and structured arguments against independent eligible alternatives and expected actions.

#### Scenario-based

1. **The happy path ends before tool permitted and suitable can be verified. What do you return?** Return a safe typed result and evaluate selection accuracy, argument correctness, and abstentions. Keep the reason visible to callers.
2. **An incident shows registry drift. How do you recover?** Model chooses a formerly registered operation. Pin registry versions and handle missing tools as explicit failures.
3. **The request shape is valid but the current release shows mis-scoped capability. What should you test?** Filter by role and recheck in the downstream service. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Register each operation with a precise description, input schema, and required authority. Discover tools from configured sources and compare their contracts before publishing a subset. Keep the evaluated facts attached to each work item. Select from relevant tools using a deterministic policy or model proposal. Validate the proposed name and arguments and recheck service authorization before dispatch. Return a safe typed result and evaluate selection accuracy, argument correctness, and abstentions.
2. **Upgrade the lab for a multi-tenant production deployment.** Publish stable identifiers, owner, schema, side effects, and version. Derive permissions from runtime context and enforce at service boundaries. Capture proposal, validation, dispatch, and sanitized result as separate events. Judge correct tool, arguments, authorization, and final outcome independently. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A host exposes an allowed registry and validates a typed model or deterministic selection against scope, argument constraints, and available capabilities. Discover tools from configured sources and compare their contracts before publishing a subset.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Similar names | Look for get_order and find_order are confused. | Differentiate inputs and descriptions and benchmark likely collisions. |
| Intermediate | Reproduce: Registry drift | Look for Model chooses a formerly registered operation. | Pin registry versions and handle missing tools as explicit failures. |
| Advanced | Reproduce: Argument hallucination | Look for A plausible order ID is fabricated. | Ground arguments in trusted sources or ask a clarifying question. |
| Debugging | Reproduce: Mis-scoped capability | Look for A read-only customer can see a write tool. | Filter by role and recheck in the downstream service. |
| Production | Reproduce: Forced tool selection | Look for A greeting results in an irrelevant invocation. | Permit abstention and evaluate no-tool cases. |

**Solutions**

1. Build a fixture for this boundary. Differentiate inputs and descriptions and benchmark likely collisions. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Pin registry versions and handle missing tools as explicit failures. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Ground arguments in trusted sources or ask a clarifying question. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Filter by role and recheck in the downstream service. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Permit abstention and evaluate no-tool cases. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Tool choice selects the capability that can legally and effectively serve the current request.
- Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.
- What is tool choice? Tool choice selects the capability that can legally and effectively serve the current request.
- What is the input to the lab? Recognized intent and registry supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Dispatch validated call. The output schema should let a caller distinguish it from abstain or route to review.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Register each operation with a precise description, input schema, and required authority → Discover tools from configured sources and compare their contracts before publishing a subset → Select from relevant tools using a deterministic policy or model proposal → Validate the proposed name and arguments and recheck service authorization before dispatch → Return a safe typed result and evaluate selection accuracy, argument correctness, and abstentions

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is tool choice?**
   - A. Tool choice selects the capability that can legally and effectively serve the current request.
   - B. Recognized intent and registry supply the facts the workflow evaluates.
   - C. Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.
   - D. Select from relevant tools using a deterministic policy or model proposal.
2. **What is the input to the lab?**
   - A. Use known intent-to-tool mapping.
   - B. Recognized intent and registry supply the facts the workflow evaluates.
   - C. Dispatch validated call. The output schema should let a caller distinguish it from abstain or route to review.
   - D. A helpdesk operator chooses the order-read console for a tracking question and a reviewer queue for a disputed payment.
3. **What observable outcome indicates the normal path?**
   - A. Register each operation with a precise description, input schema, and required authority.
   - B. Useful for open language, but proposal validity needs independent validation.
   - C. Dispatch validated call. The output schema should let a caller distinguish it from abstain or route to review.
   - D. Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.
4. **What rule decides the main branch?**
   - A. A helpdesk operator chooses the order-read console for a tracking question and a reviewer queue for a disputed payment.
   - B. Select from relevant tools using a deterministic policy or model proposal.
   - C. get_order and find_order are confused. Differentiate inputs and descriptions and benchmark likely collisions.
   - D. Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.
5. **How would you explain the idea with an analogy?**
   - A. A helpdesk operator chooses the order-read console for a tracking question and a reviewer queue for a disputed payment.
   - B. Register each operation with a precise description, input schema, and required authority.
   - C. Use known intent-to-tool mapping.
   - D. It predicts a tool proposal from the user context and supplied descriptions, schemas, and instructions.
6. **What should happen before applying this operation?**
   - A. Yes. A deterministic router is preferable for stable intent mappings that meet the quality requirements.
   - B. Register each operation with a precise description, input schema, and required authority.
   - C. Select from relevant tools using a deterministic policy or model proposal.
   - D. Useful for open language, but proposal validity needs independent validation.
7. **Which state or observation should the next stage receive?**
   - A. get_order and find_order are confused. Differentiate inputs and descriptions and benchmark likely collisions.
   - B. A client obtains available capabilities and schemas from a configured registry or protocol server.
   - C. Select from relevant tools using a deterministic policy or model proposal.
   - D. Use known intent-to-tool mapping.
8. **How does the simpler implementation work?**
   - A. Useful for open language, but proposal validity needs independent validation.
   - B. It predicts a tool proposal from the user context and supplied descriptions, schemas, and instructions.
   - C. Some messages do not require tool work and forced dispatch can add cost or unintended effects.
   - D. Use known intent-to-tool mapping.
9. **When would you choose the second approach?**
   - A. Useful for open language, but proposal validity needs independent validation.
   - B. get_order and find_order are confused. Differentiate inputs and descriptions and benchmark likely collisions.
   - C. Yes. A deterministic router is preferable for stable intent mappings that meet the quality requirements.
   - D. Compare chosen operation and structured arguments against independent eligible alternatives and expected actions.
10. **How would you diagnose similar names?**
   - A. Tool choice selects the capability that can legally and effectively serve the current request.
   - B. get_order and find_order are confused. Differentiate inputs and descriptions and benchmark likely collisions.
   - C. It predicts a tool proposal from the user context and supplied descriptions, schemas, and instructions.
   - D. A client obtains available capabilities and schemas from a configured registry or protocol server.

#### Conceptual questions

1. How does a model choose a tool?
2. Can selection be useful without an LLM?
3. What is tool discovery?
4. Why offer a no-tool choice?
5. How do you judge tool accuracy?

#### Scenario-based questions

1. The happy path ends before tool permitted and suitable can be verified. What do you return?
2. An incident shows registry drift. How do you recover?
3. The request shape is valid but the current release shows mis-scoped capability. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Tool choice selects the capability that can legally and effectively serve the current request.
2. B. Recognized intent and registry supply the facts the workflow evaluates.
3. C. Dispatch validated call. The output schema should let a caller distinguish it from abstain or route to review.
4. D. Selection does not grant authority. The executable set is the intersection of registered, relevant, healthy, and authorized tools.
5. A. A helpdesk operator chooses the order-read console for a tracking question and a reviewer queue for a disputed payment.
6. B. Register each operation with a precise description, input schema, and required authority.
7. C. Select from relevant tools using a deterministic policy or model proposal.
8. D. Use known intent-to-tool mapping.
9. A. Useful for open language, but proposal validity needs independent validation.
10. B. get_order and find_order are confused. Differentiate inputs and descriptions and benchmark likely collisions.

**Conceptual**

1. It predicts a tool proposal from the user context and supplied descriptions, schemas, and instructions.
2. Yes. A deterministic router is preferable for stable intent mappings that meet the quality requirements.
3. A client obtains available capabilities and schemas from a configured registry or protocol server.
4. Some messages do not require tool work and forced dispatch can add cost or unintended effects.
5. Compare chosen operation and structured arguments against independent eligible alternatives and expected actions.

**Scenario-based**

1. Return a safe typed result and evaluate selection accuracy, argument correctness, and abstentions. Keep the reason visible to callers.
2. Model chooses a formerly registered operation. Pin registry versions and handle missing tools as explicit failures.
3. Filter by role and recheck in the downstream service. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study tool schemas and invocation. [LangChain tools](https://docs.langchain.com/oss/python/langchain/tools).
- Use explicit routes and authorized tool boundaries. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Understand risks of unnecessary functionality, permissions, and autonomy. [OWASP Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/).

---

## 3.7 Model Context Protocol (MCP) Servers

### 1. Introduction

Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.

An MCP host integrates clients, which communicate with servers over supported transports to obtain tools, resources, and prompts under negotiated protocol capabilities.

**Analogy.** A universal dock exposes consistently described ports, while each connected service still controls which operations are permitted.

> 💡 **In Hinglish**
> MCP discovery aur calls ko standard banata hai. Access permission aur trust app ko enforce karna hai.

### 2. Why Is It Required?

Bespoke integrations require each host to invent discovery, schemas, invocation, and error handling. MCP standardizes the interface between host and server. It can sit in front of an existing Representational State Transfer (REST) application programming interface (API). Model function calling remains the model-to-host proposal step and can be used with local functions, REST, or MCP.

### 3. Prerequisites

- Review Tool Choice and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **discover trusted tool definitions** step needs.

### 4. Internal Working

1. Configure a trusted server and supported transport. Confirm protocol version and capabilities.
2. List available tools and map allowed names and schemas into the host registry.
3. Select an authorized tool from validated host proposals and serialize typed arguments.
4. Validate authorization and scoped access in the server before invoking the backing service.
5. Return typed results or safe errors. A host validates the result and treats remote content as untrusted task data.

**Calculation or invariant.** Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Configured host client] --> B[Discover trusted tool definitions]
    B --> C{Call allowed and valid?}
    C -->|Yes| D[Run scoped server operation]
    C -->|No| E[Reject safely or reconcile result]
```

The first node receives **configured host client**. The **discover trusted tool definitions** step evaluates the state and selects a branch. Consumers can distinguish **run scoped server operation** from **reject safely or reconcile result** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Direct function | The host registers and invokes an in-process Python function. | Lowest complexity for one runtime, but clients cannot discover it across processes without another interface. |
| REST adapter | Define HTTP endpoints, resources, and client contracts. | Fine for established services and domain APIs, but generic agent discovery may require host-specific code. |
| MCP server | Expose capabilities over an interoperable protocol and supported transports. | Useful when many hosts need reusable discovery and invocation. Adds compatibility, authorization, and operations work. |

### 7. Real-World Example

A fictional book catalog exposes a single read-only `lookup_book` capability. The host confirms it was advertised, validates arguments against the contract, and requests the title for B-01. The same function can be called locally or exposed through the MCP server.

A support assistant can use a constrained case tool. A banking helpdesk can read a synthetic policy without granting financial authority. Enterprise search and tender analysis use scoped document adapters. E-commerce keeps order reads and writes under distinct permissions.

### 8. Implementation From Scratch

💻 Save as `mcp_dispatch.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
BOOKS = {"B-01": "Example Catalog Handbook"}


def run(payload):
    if payload.get("tool") != "lookup_book":
        return {"status": "unknown_tool"}
    arguments = payload.get("arguments")
    if not isinstance(arguments, dict) or set(arguments) != {"book_id"}:
        return {"status": "invalid_arguments"}
    book_id = arguments["book_id"]
    if not isinstance(book_id, str):
        return {"status": "invalid_arguments"}
    title = BOOKS.get(book_id)
    if title is None:
        return {"status": "not_found"}
    return {"status": "found", "book_id": book_id, "title": title}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `mcp_dispatch.json`.

```json
{
  "tool": "lookup_book",
  "arguments": {
    "book_id": "B-01"
  }
}
```

```powershell
Get-Content -Raw mcp_dispatch.json | .\.venv\Scripts\python.exe mcp_dispatch.py
```

Expected result:

```json
{
  "status": "found",
  "book_id": "B-01",
  "title": "Example Catalog Handbook"
}
```

Resolve the tool through the allowlisted function and validate the one required argument. Look up the synthetic book identifier in the local catalog. This function illustrates domain dispatch and intentionally leaves protocol negotiation and transport to the SDK example.

### 9. Framework-Based Implementation

Use official MCP SDK `2.4.1` and Python 3.11 or newer. This is an actual local MCP server and client. The server has no remote access or credential requirement. Save both files beside `mcp_dispatch.py`. [Official Python SDK](https://github.com/modelcontextprotocol/python-sdk) · [SDK 2.4.1](https://pypi.org/project/mcp/2.4.1/)

Save as `catalog_mcp_server.py`.

```python
from mcp.server import MCPServer

from mcp_dispatch import run

server = MCPServer("Fictional catalog", log_level=None)


@server.tool()
def lookup_book(book_id: str) -> dict[str, str]:
    """Return the title of a fictional book by its exact catalog identifier."""
    return run({"tool": "lookup_book", "arguments": {"book_id": book_id}})


if __name__ == "__main__":
    server.run(transport="stdio")
```

Save as `catalog_mcp_client.py`.

```python
import asyncio
import json
from pathlib import Path
import sys

from mcp import Client, StdioServerParameters


async def main():
    server_file = Path(__file__).with_name("catalog_mcp_server.py").resolve()
    params = StdioServerParameters(command=sys.executable, args=[str(server_file)])
    async with asyncio.timeout(10), Client(params) as client:
        listed = await client.list_tools()
        if "lookup_book" not in {tool.name for tool in listed.tools}:
            raise RuntimeError("lookup_book was not advertised")
        result = await client.call_tool(
            "lookup_book", {"book_id": "B-01"}, read_timeout_seconds=5
        )
        if result.is_error or result.structured_content is None:
            raise RuntimeError("lookup_book failed or returned no structured result")
        print(json.dumps(result.structured_content, indent=2))


if __name__ == "__main__":
    asyncio.run(main())
```

```powershell
.\.venv\Scripts\python.exe -m pip install "mcp==2.4.1"
.\.venv\Scripts\python.exe catalog_mcp_client.py
```

Expected result:

```json
{"status":"found","book_id":"B-01","title":"Example Catalog Handbook"}
```

The client launches the configured local server, opens its transport, and lists the tool definitions. It then calls the known read tool and validates the response envelope. For a remote service, use the current Streamable HTTP transport and configure user authentication and authorization explicitly. Treat stdio program paths as trusted configuration rather than accepting them from user input.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Transport | Use standard input and output (stdio) for trusted local subprocesses or Streamable HTTP for remote services. Pin and test supported protocol versions. |
| Authentication | Authenticate users and authorize actions at the server. Apply the authorization requirements for the chosen transport and server configuration. |
| Deployment | Limit capabilities, scope subprocess environment, control egress, and monitor dependencies. |
| Testing | Smoke-test list and call, error envelopes, unknown IDs, schema changes, deadlines, and service authorization. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Resolve the tool through the allowlisted function and validate the one required argument.
2. Look up the synthetic book identifier in the local catalog.
3. This function illustrates domain dispatch and intentionally leaves protocol negotiation and transport to the SDK example.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Protocol mismatch | Client and server reject the requested version or capability. | Pin compatible SDKs and test the client/server pair in integration. |
| Discovery fails | The configured server returns no expected tool. | Validate server identity, reported names, version, and registration before exposing a route. |
| Unsafe capability | A general write tool appears in a read-only host. | Filter capabilities and enforce least privilege on the server. |
| Server stalls | No result returns before the attempt deadline. | Apply transport and call deadlines and reconcile any uncertain effects. |
| Result injects directions | Remote text attempts to override the host's policy. | Treat remote content as data and validate structured results independently. |

### 13. Advantages and Disadvantages

**Quality and reliability.** An MCP host integrates clients, which communicate with servers over supported transports to obtain tools, resources, and prompts under negotiated protocol capabilities. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Lowest complexity for one runtime, but clients cannot discover it across processes without another interface. **Security and maintainability.** Use standard input and output (stdio) for trusted local subprocesses or Streamable HTTP for remote services. Pin and test supported protocol versions. As the workflow scales, compare this design with mcp server using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Direct function | Lowest complexity for one runtime, but clients cannot discover it across processes without another interface. |
| Dynamic or distributed operation | MCP server | Useful when many hosts need reusable discovery and invocation. Adds compatibility, authorization, and operations work. |

### 15. Best Practices and Common Mistakes

- List available tools and map allowed names and schemas into the host registry.
- Validate authorization and scoped access in the server before invoking the backing service.
- Filter capabilities and enforce least privilege on the server.
- Treat remote content as data and validate structured results independently.
- Use standard input and output (stdio) for trusted local subprocesses or Streamable HTTP for remote services. Pin and test supported protocol versions.
- Keep reject safely or reconcile result visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is model context protocol (mcp) servers?** Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.
2. **What is the input to the lab?** Configured host client supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Run scoped server operation. The output schema should let a caller distinguish it from reject safely or reconcile result.
4. **What rule decides the main branch?** Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.
5. **How would you explain the idea with an analogy?** A universal dock exposes consistently described ports, while each connected service still controls which operations are permitted.

#### Intermediate

1. **What should happen before applying this operation?** Configure a trusted server and supported transport. Confirm protocol version and capabilities.
2. **Which state or observation should the next stage receive?** Select an authorized tool from validated host proposals and serialize typed arguments.
3. **How does the simpler implementation work?** The host registers and invokes an in-process Python function.
4. **When would you choose the second approach?** Fine for established services and domain APIs, but generic agent discovery may require host-specific code.
5. **How would you diagnose protocol mismatch?** Client and server reject the requested version or capability. Pin compatible SDKs and test the client/server pair in integration.

#### Advanced

1. **What is the host's responsibility?** The host manages clients, tool registration, user context, authorization decisions, and whether the model gets a capability.
2. **How does REST relate to MCP?** A server can adapt an existing REST endpoint and expose it through MCP capability discovery and calling.
3. **What is a resource?** A readable context capability described by the protocol, distinct from a callable tool operation.
4. **Do schema descriptions confer trust?** No. Authenticate the source and independently check the actual operation and its output.
5. **Why pin the SDK and protocol compatibility matrix?** Servers and clients can implement different revisions and capabilities, which affects interoperability.

#### Scenario-based

1. **The happy path ends before call allowed and valid can be verified. What do you return?** Return typed results or safe errors. A host validates the result and treats remote content as untrusted task data. Keep the reason visible to callers.
2. **An incident shows discovery fails. How do you recover?** The configured server returns no expected tool. Validate server identity, reported names, version, and registration before exposing a route.
3. **The request shape is valid but the current release shows server stalls. What should you test?** Apply transport and call deadlines and reconcile any uncertain effects. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Configure a trusted server and supported transport. Confirm protocol version and capabilities. List available tools and map allowed names and schemas into the host registry. Keep the evaluated facts attached to each work item. Select an authorized tool from validated host proposals and serialize typed arguments. Validate authorization and scoped access in the server before invoking the backing service. Return typed results or safe errors. A host validates the result and treats remote content as untrusted task data.
2. **Upgrade the lab for a multi-tenant production deployment.** Use standard input and output (stdio) for trusted local subprocesses or Streamable HTTP for remote services. Pin and test supported protocol versions. Authenticate users and authorize actions at the server. Apply the authorization requirements for the chosen transport and server configuration. Limit capabilities, scope subprocess environment, control egress, and monitor dependencies. Smoke-test list and call, error envelopes, unknown IDs, schema changes, deadlines, and service authorization. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “An MCP host integrates clients, which communicate with servers over supported transports to obtain tools, resources, and prompts under negotiated protocol capabilities. List available tools and map allowed names and schemas into the host registry.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Protocol mismatch | Look for Client and server reject the requested version or capability. | Pin compatible SDKs and test the client/server pair in integration. |
| Intermediate | Reproduce: Discovery fails | Look for The configured server returns no expected tool. | Validate server identity, reported names, version, and registration before exposing a route. |
| Advanced | Reproduce: Unsafe capability | Look for A general write tool appears in a read-only host. | Filter capabilities and enforce least privilege on the server. |
| Debugging | Reproduce: Server stalls | Look for No result returns before the attempt deadline. | Apply transport and call deadlines and reconcile any uncertain effects. |
| Production | Reproduce: Result injects directions | Look for Remote text attempts to override the host's policy. | Treat remote content as data and validate structured results independently. |

**Solutions**

1. Build a fixture for this boundary. Pin compatible SDKs and test the client/server pair in integration. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Validate server identity, reported names, version, and registration before exposing a route. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Filter capabilities and enforce least privilege on the server. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Apply transport and call deadlines and reconcile any uncertain effects. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Treat remote content as data and validate structured results independently. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.
- Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.
- What is model context protocol (mcp) servers? Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.
- What is the input to the lab? Configured host client supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Run scoped server operation. The output schema should let a caller distinguish it from reject safely or reconcile result.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Configure a trusted server and supported transport → List available tools and map allowed names and schemas into the host registry → Select an authorized tool from validated host proposals and serialize typed arguments → Validate authorization and scoped access in the server before invoking the backing service → Return typed results or safe errors

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is model context protocol (mcp) servers?**
   - A. Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.
   - B. Configured host client supply the facts the workflow evaluates.
   - C. Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.
   - D. Select an authorized tool from validated host proposals and serialize typed arguments.
2. **What is the input to the lab?**
   - A. The host registers and invokes an in-process Python function.
   - B. Configured host client supply the facts the workflow evaluates.
   - C. Run scoped server operation. The output schema should let a caller distinguish it from reject safely or reconcile result.
   - D. A universal dock exposes consistently described ports, while each connected service still controls which operations are permitted.
3. **What observable outcome indicates the normal path?**
   - A. Configure a trusted server and supported transport. Confirm protocol version and capabilities.
   - B. Fine for established services and domain APIs, but generic agent discovery may require host-specific code.
   - C. Run scoped server operation. The output schema should let a caller distinguish it from reject safely or reconcile result.
   - D. Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.
4. **What rule decides the main branch?**
   - A. A universal dock exposes consistently described ports, while each connected service still controls which operations are permitted.
   - B. Select an authorized tool from validated host proposals and serialize typed arguments.
   - C. Client and server reject the requested version or capability. Pin compatible SDKs and test the client/server pair in integration.
   - D. Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.
5. **How would you explain the idea with an analogy?**
   - A. A universal dock exposes consistently described ports, while each connected service still controls which operations are permitted.
   - B. Configure a trusted server and supported transport. Confirm protocol version and capabilities.
   - C. The host registers and invokes an in-process Python function.
   - D. The host manages clients, tool registration, user context, authorization decisions, and whether the model gets a capability.
6. **What should happen before applying this operation?**
   - A. A server can adapt an existing REST endpoint and expose it through MCP capability discovery and calling.
   - B. Configure a trusted server and supported transport. Confirm protocol version and capabilities.
   - C. Select an authorized tool from validated host proposals and serialize typed arguments.
   - D. Fine for established services and domain APIs, but generic agent discovery may require host-specific code.
7. **Which state or observation should the next stage receive?**
   - A. Client and server reject the requested version or capability. Pin compatible SDKs and test the client/server pair in integration.
   - B. A readable context capability described by the protocol, distinct from a callable tool operation.
   - C. Select an authorized tool from validated host proposals and serialize typed arguments.
   - D. The host registers and invokes an in-process Python function.
8. **How does the simpler implementation work?**
   - A. Fine for established services and domain APIs, but generic agent discovery may require host-specific code.
   - B. The host manages clients, tool registration, user context, authorization decisions, and whether the model gets a capability.
   - C. No. Authenticate the source and independently check the actual operation and its output.
   - D. The host registers and invokes an in-process Python function.
9. **When would you choose the second approach?**
   - A. Fine for established services and domain APIs, but generic agent discovery may require host-specific code.
   - B. Client and server reject the requested version or capability. Pin compatible SDKs and test the client/server pair in integration.
   - C. A server can adapt an existing REST endpoint and expose it through MCP capability discovery and calling.
   - D. Servers and clients can implement different revisions and capabilities, which affects interoperability.
10. **How would you diagnose protocol mismatch?**
   - A. Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.
   - B. Client and server reject the requested version or capability. Pin compatible SDKs and test the client/server pair in integration.
   - C. The host manages clients, tool registration, user context, authorization decisions, and whether the model gets a capability.
   - D. A readable context capability described by the protocol, distinct from a callable tool operation.

#### Conceptual questions

1. What is the host's responsibility?
2. How does REST relate to MCP?
3. What is a resource?
4. Do schema descriptions confer trust?
5. Why pin the SDK and protocol compatibility matrix?

#### Scenario-based questions

1. The happy path ends before call allowed and valid can be verified. What do you return?
2. An incident shows discovery fails. How do you recover?
3. The request shape is valid but the current release shows server stalls. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Model Context Protocol (MCP) is an open protocol through which hosts discover and invoke capabilities exposed by connected servers.
2. B. Configured host client supply the facts the workflow evaluates.
3. C. Run scoped server operation. The output schema should let a caller distinguish it from reject safely or reconcile result.
4. D. Configured server trust, an authorized resource, an allowed tool, valid arguments, and remaining deadline are all required at the call path.
5. A. A universal dock exposes consistently described ports, while each connected service still controls which operations are permitted.
6. B. Configure a trusted server and supported transport. Confirm protocol version and capabilities.
7. C. Select an authorized tool from validated host proposals and serialize typed arguments.
8. D. The host registers and invokes an in-process Python function.
9. A. Fine for established services and domain APIs, but generic agent discovery may require host-specific code.
10. B. Client and server reject the requested version or capability. Pin compatible SDKs and test the client/server pair in integration.

**Conceptual**

1. The host manages clients, tool registration, user context, authorization decisions, and whether the model gets a capability.
2. A server can adapt an existing REST endpoint and expose it through MCP capability discovery and calling.
3. A readable context capability described by the protocol, distinct from a callable tool operation.
4. No. Authenticate the source and independently check the actual operation and its output.
5. Servers and clients can implement different revisions and capabilities, which affects interoperability.

**Scenario-based**

1. Return typed results or safe errors. A host validates the result and treats remote content as untrusted task data. Keep the reason visible to callers.
2. The configured server returns no expected tool. Validate server identity, reported names, version, and registration before exposing a route.
3. Apply transport and call deadlines and reconcile any uncertain effects. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Read the normative protocol revision. [MCP specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28).
- Study current server and client examples. [Official MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk).
- Compare local stdio and remote Streamable HTTP. [SDK transports](https://py.sdk.modelcontextprotocol.io/client/transports/).
- Review host and tool authority risks. [OWASP Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/).

## Module 3 Review and Mini-Project

### Consolidated revision sheet

| Topic | Engineering decision | Verification |
| --- | --- | --- |
| Clear Tool Schemas | Which typed fields, bounds, descriptions, and versions are part of the interface? | Reject malformed fields and extra identity claims. |
| Idempotent Tools | What uniquely identifies the logical action, and who records its effect? | Duplicate delivery produces one effect and conflicting arguments fail. |
| Error Messages | Which public code and recovery action represent the failure? | Expected faults map to stable, sanitized outcomes. |
| Timeouts | How much time is left before an attempt can start or must end? | Timeout, skipped dispatch, and uncertain external effects are distinguished. |
| Retries | When is replay safe, and what is the capped delay? | Permanent errors stop, transient reads stay within attempts and deadline. |
| Tool Choice | Which tools are both relevant and authorized? | Test correct tool, correct argument, abstention, and rejected capability. |
| MCP Servers | Which protocol capabilities should a configured host discover and call? | A pinned SDK client connects, lists, and calls with typed input and output. |

### Mini-project · Fictional catalog lookup with a safe execution boundary

Build a local catalog lookup that validates the request, maps it to a read-only capability, applies a step budget, and returns a typed result. Extend it with a local Model Context Protocol (MCP) server by running the two listings in Chapter 3.7. Keep fixture credentials out of input payloads and never treat a client proposal as authorization for a different resource.

```mermaid
flowchart LR
    R[Typed request] --> V[Schema and scope]
    V --> P[Bounded plan]
    P --> T[Registered read tool]
    T --> C[Local catalog or configured MCP server]
    C --> E[Validate result and reason]
    E --> P
```

Suggested lab layout:

```text
catalog-lab/
  catalog_workflow.py
  mcp_dispatch.py
  catalog_mcp_client.py
  catalog_mcp_server.py
  fixtures/
    catalog_queries.json
```

Add `catalog_workflow.py` as the course exercise's entry point. Reuse the existing dispatcher in `mcp_dispatch.py` and the chapter server/client listings. No earlier lab needs modifying and no database is needed for the read-only demonstration. A production extension would add persistent tool call records for correlation and, for write adapters only, a scoped idempotency key and a stored outcome. Run the server/client smoke test directly before connecting it to a graph or model.

Save as `catalog_workflow.py` beside `mcp_dispatch.py`. This combines a task contract, finite dispatch loop, done condition, and scoped tool registry using a local fixture. The fictional catalog is public in this exercise. The server/client transport can be swapped in at the dispatch point in a follow-up exercise.

```python
import json

from mcp_dispatch import run as call_catalog


def find_book(candidate_ids: list[str], max_calls: int) -> dict:
    if max_calls < 0:
        raise ValueError("max_calls must be nonnegative")
    candidates = list(dict.fromkeys(candidate_ids))
    if any(not item.startswith("B-") or len(item) != 4 for item in candidates):
        return {"status": "invalid_input", "attempts": 0}

    attempts = 0
    for book_id in candidates:
        if attempts == max_calls:
            return {"status": "budget_exhausted", "attempts": attempts}
        attempts += 1
        result = call_catalog(
            {"tool": "lookup_book", "arguments": {"book_id": book_id}}
        )
        if result["status"] == "found":
            return {"status": "completed", "attempts": attempts, "book": result}
        if result["status"] != "not_found":
            return {"status": "tool_error", "attempts": attempts}
    return {"status": "source_exhausted", "attempts": attempts}


if __name__ == "__main__":
    print(json.dumps(find_book(["B-09", "B-01"], 2), indent=2))
```

Run `.\.venv\Scripts\python.exe catalog_workflow.py`. The demonstration completes after two attempts. With one call, it reports `budget_exhausted`. With an empty candidate list, it reports `source_exhausted` and consumes no budget. A duplicate candidate consumes no additional call. For the transport extension, preserve the same inputs and finish predicate while replacing the direct call with an authorized MCP adapter.

### Module assessment

1. Draw the lifecycle of a model-proposed tool call, from schema advertisement to validated result.
2. Explain how to recover when a remote write times out and the caller does not know whether it committed.
3. Calculate the full-jitter ceiling on retries 0, 1, and 2 when base is 100 milliseconds and maximum is 250 milliseconds.
4. Design error classifications for malformed input, unavailable dependency, and unclear write outcome.
5. Compare a function tool, existing REST API, and MCP server for a capability shared across multiple hosts.

<details>
<summary>Assessment guide</summary>

1. Register and advertise the filtered schema, receive a proposal, validate shape and authority, execute once under policy, and validate the result before adding it to the workflow.
2. Reconcile against an authoritative receipt or a server-enforced idempotency key. Keep an unknown outcome until evidence confirms it.
3. The ceilings are 100, 200, and 250 milliseconds. Full jitter samples independently inside each allowed interval.
4. Malformed input asks for correction. A safe read can retry an unavailable dependency within limits. An unclear write proceeds through reconciliation.
5. A direct function is simple in one host. REST implements a domain service interface. An MCP adapter adds interoperable capability discovery and invocation while still delegating domain and access checks to the service.

</details>

**Next module** — Module 4, Memory Design.
