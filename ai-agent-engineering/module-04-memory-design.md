# Module 4 — Memory Design

[Course roadmap and tracker](README.md)

The labs use fictional data and run locally. A thread checkpoint stores execution state, a store holds intentionally reusable records, and a prompt is a temporary view of selected inputs. Retrieval-augmented generation (RAG) fetches evidence from a corpus at request time. It can retrieve memory records, but retrieval and retention answer different questions.

| Layer | Typical content | Lifetime and authority |
| --- | --- | --- |
| Working memory | Current goal, active plan, tool results | One run or checkpoint sequence. Execution state can be resumed. |
| Conversational memory | Recent turns and unresolved references | One authorized conversation. A prompt can use a bounded view. |
| Episodic memory | Prior event, outcome, date, and context | Across sessions with a declared retention policy. An event describes what happened then. |
| Semantic memory | Current facts and preferences with provenance | Across sessions until expiry, correction, or deletion. Authority varies by field and source. |
| Procedural memory | Approved instructions, tool policies, and repeatable workflows | Versioned application configuration. User content cannot revise it implicitly. |
| External evidence corpus | Catalogs, policy documents, and other approved sources | Governed by source ownership and version. Retrieval makes eligible excerpts available as context. |

---

## 4.1 Short-Term Memory

### 1. Introduction

Short-term memory keeps the context needed for an active conversation or execution thread.

Recent turns, unresolved references, and working state are stored by authorized thread and selected within the current context budget.

**Analogy.** A librarian keeps the open book and today's request slip on the counter while helping a patron.

> 💡 **In Hinglish**
> Current session ki zaroori state rakho. Har purana turn prompt mein bhejna zaroori nahi.

### 2. Why Is It Required?

A reader says “Use the second source” after two documents were compared. A stateless system loses the referent. A system that serializes the entire transcript pays increasing token cost and can pick stale context. A bounded, thread-scoped view enables useful continuity while leaving other conversations isolated.

### 3. Prerequisites

- Review Tool Design and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **load checkpoint and select recent turns** step needs.

### 4. Internal Working

1. Resolve tenant, user, and permitted thread before loading memory.
2. Read the latest checkpoint and version for the active run.
3. Append incoming turns using stable event or message IDs when retries are possible.
4. Select complete recent turns and unresolved structured state within the prompt budget.
5. Commit an updated checkpoint conditionally and surface conflicts rather than losing a concurrent turn.

**Calculation or invariant.** visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Authorized thread and new turn] --> B[Load checkpoint and select recent turns]
    B --> C{State belongs to thread?}
    C -->|Yes| D[Use scoped working context]
    C -->|No| E[Reject or start authorized new thread]
```

The first node receives **authorized thread and new turn**. The **load checkpoint and select recent turns** step evaluates the state and selects a branch. Consumers can distinguish **use scoped working context** from **reject or start authorized new thread** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Recent window | Keep the last N turns or fit a recent tail under a token cap. | Simple and cheap, but early commitments may fall out. |
| Window plus summary | Keep recent turns verbatim and compact older context. | Preserves more history, with risk of lossy or outdated summaries. |
| Checkpointed state | Persist typed workflow state and message updates by thread and version. | Supports resumption, but requires retention and concurrency control. |

### 7. Real-World Example

A fictional design tutor receives three single-message turns from thread A and one unrelated turn in thread B. Thread A sees only its last two turns. The lab counts messages, while a production prompt builder should also count tokens and keep tool-call/result pairs intact.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `short_term_memory.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    window = payload["window"]
    if type(window) is not int or window < 0:
        raise ValueError("window must be a nonnegative integer")
    histories = {}
    for item in payload["events"]:
        histories.setdefault(item["thread"], []).append(item["text"])
    thread = payload["fixture_thread"]
    history = histories.get(thread, [])
    return {"thread": thread, "visible": history[-window:] if window else []}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `short_term_memory.json`.

```json
{
  "events": [
    {
      "thread": "A",
      "text": "Compare two color palettes."
    },
    {
      "thread": "B",
      "text": "Draft a greeting."
    },
    {
      "thread": "A",
      "text": "Use the second palette."
    },
    {
      "thread": "A",
      "text": "Keep the heading short."
    }
  ],
  "fixture_thread": "A",
  "window": 2
}
```

```powershell
Get-Content -Raw short_term_memory.json | .\.venv\Scripts\python.exe short_term_memory.py
```

Expected result:

```json
{
  "thread": "A",
  "visible": [
    "Use the second palette.",
    "Keep the heading short."
  ]
}
```

Each synthetic event appends only to its thread. The requested fixture thread is A, so B's message is absent. Taking the last two A messages illustrates history selection. This fixture trusts its local thread labels; an API must authorize the thread first.

### 9. Framework-Based Implementation

This LangGraph `1.3.5` example invokes one graph for several turns using `InMemorySaver` and distinct thread IDs. Save as `short_term_memory_graph.py`. It appends state through an associative list reducer for this sequential lab. A retry-safe production transcript can use stable message IDs with the framework's message reducer and a server-enforced thread mapping. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import operator
import sys
from typing import Annotated, TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph


class State(TypedDict, total=False):
    turns: Annotated[list[str], operator.add]
    window: int
    visible: list[str]


def select_context(state: State) -> dict:
    window = state["window"]
    return {"visible": state["turns"][-window:] if window else []}


def config_for(thread: str) -> dict:
    return {"configurable": {"thread_id": thread}}


def run(payload: dict) -> dict:
    window = payload["window"]
    if type(window) is not int or window < 0:
        raise ValueError("window must be a nonnegative integer")

    builder = StateGraph(State)
    builder.add_node("select_context", select_context)
    builder.add_edge(START, "select_context")
    builder.add_edge("select_context", END)
    graph = builder.compile(checkpointer=InMemorySaver())

    for event in payload["events"]:
        graph.invoke(
            {"turns": [event["text"]], "window": window},
            config_for(event["thread"]),
        )
    thread = payload["fixture_thread"]
    snapshot = graph.get_state(config_for(thread))
    return {"thread": thread, "visible": snapshot.values.get("visible", [])}


if __name__ == "__main__":
    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw short_term_memory.json | .\.venv\Scripts\python.exe short_term_memory_graph.py
```

The output matches Section 8. The selected view is stored with the thread while the full checkpoint still contains the accumulated turns. A production system needs a separate retention policy for checkpoints and a deliberate compaction strategy. Use an approved durable backend such as `PostgresSaver` and run its migrations once during setup.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Checkpointer | Key by an opaque authorized thread identifier. Persist checkpoint revisions in a durable backend when runs must survive restarts. |
| Working state | Maintain explicit active goal, unresolved entities, and artifact references outside free-form text. |
| Redis option | Keep an optional recent-turn cache with bounded expiry through Redis. Rebuild from the authoritative checkpoint and scope cache keys by access context. |
| Monitoring | Track prompt length, checkpoint conflict rates, checkpoint age, and missing-context incidents without routine raw transcript logging. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Each synthetic event appends only to its thread.
2. The requested fixture thread is A, so B's message is absent.
3. Taking the last two A messages illustrates history selection.
4. This fixture trusts its local thread labels; an API must authorize the thread first.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Wrong thread history | A new conversation contains an unrelated message. | Resolve identity server-side and authorize the requested thread before reading a checkpoint. |
| Window of zero | A negative-slice idiom returns the entire history. | Handle zero explicitly and test window values zero, one, and over the message count. |
| Duplicate delivery | The same user message appears twice after retry. | Assign stable IDs and deduplicate appends. |
| Broken tool sequence | A tool result remains after its call was dropped. | Trim coherent message groups and validate the resulting prompt structure. |
| Concurrent lost update | Two workers save different versions from the same base. | Serialize writes or use compare-and-set with ordered replay. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Recent turns, unresolved references, and working state are stored by authorized thread and selected within the current context budget. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Simple and cheap, but early commitments may fall out. **Security and maintainability.** Key by an opaque authorized thread identifier. Persist checkpoint revisions in a durable backend when runs must survive restarts. As the workflow scales, compare this design with checkpointed state using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Recent window | Simple and cheap, but early commitments may fall out. |
| Dynamic or distributed operation | Checkpointed state | Supports resumption, but requires retention and concurrency control. |

### 15. Best Practices and Common Mistakes

- Read the latest checkpoint and version for the active run.
- Select complete recent turns and unresolved structured state within the prompt budget.
- Assign stable IDs and deduplicate appends.
- Serialize writes or use compare-and-set with ordered replay.
- Key by an opaque authorized thread identifier. Persist checkpoint revisions in a durable backend when runs must survive restarts.
- Keep reject or start authorized new thread visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is short-term memory?** Short-term memory keeps the context needed for an active conversation or execution thread.
2. **What is the input to the lab?** Authorized thread and new turn supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Use scoped working context. The output schema should let a caller distinguish it from reject or start authorized new thread.
4. **What rule decides the main branch?** visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.
5. **How would you explain the idea with an analogy?** A librarian keeps the open book and today's request slip on the counter while helping a patron.

#### Intermediate

1. **What should happen before applying this operation?** Resolve tenant, user, and permitted thread before loading memory.
2. **Which state or observation should the next stage receive?** Append incoming turns using stable event or message IDs when retries are possible.
3. **How does the simpler implementation work?** Keep the last N turns or fit a recent tail under a token cap.
4. **When would you choose the second approach?** Preserves more history, with risk of lossy or outdated summaries.
5. **How would you diagnose wrong thread history?** A new conversation contains an unrelated message. Resolve identity server-side and authorize the requested thread before reading a checkpoint.

#### Advanced

1. **How does working state differ from a transcript?** Working state contains operational data needed to resume a run, while a transcript records conversational turns.
2. **Why should thread identity be resolved before persistence?** A user-supplied thread reference does not prove ownership.
3. **How can concurrent appends be made safe?** Use stable message IDs, sequencing, and compare-and-set or a per-thread queue.
4. **When is a rolling window insufficient?** Unresolved commitments or constraints outside the tail can still be required for correct work.
5. **When does a checkpoint differ from prompt context?** A checkpoint may contain full run state while a prompt includes only the selected view for the next model call.

#### Scenario-based

1. **The happy path ends before state belongs to thread can be verified. What do you return?** Commit an updated checkpoint conditionally and surface conflicts rather than losing a concurrent turn. Keep the reason visible to callers.
2. **An incident shows window of zero. How do you recover?** A negative-slice idiom returns the entire history. Handle zero explicitly and test window values zero, one, and over the message count.
3. **The request shape is valid but the current release shows broken tool sequence. What should you test?** Trim coherent message groups and validate the resulting prompt structure. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Resolve tenant, user, and permitted thread before loading memory. Read the latest checkpoint and version for the active run. Keep the evaluated facts attached to each work item. Append incoming turns using stable event or message IDs when retries are possible. Select complete recent turns and unresolved structured state within the prompt budget. Commit an updated checkpoint conditionally and surface conflicts rather than losing a concurrent turn.
2. **Upgrade the lab for a multi-tenant production deployment.** Key by an opaque authorized thread identifier. Persist checkpoint revisions in a durable backend when runs must survive restarts. Maintain explicit active goal, unresolved entities, and artifact references outside free-form text. Keep an optional recent-turn cache with bounded expiry through Redis. Rebuild from the authoritative checkpoint and scope cache keys by access context. Track prompt length, checkpoint conflict rates, checkpoint age, and missing-context incidents without routine raw transcript logging. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Recent turns, unresolved references, and working state are stored by authorized thread and selected within the current context budget. Read the latest checkpoint and version for the active run.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Wrong thread history | Look for A new conversation contains an unrelated message. | Resolve identity server-side and authorize the requested thread before reading a checkpoint. |
| Intermediate | Reproduce: Window of zero | Look for A negative-slice idiom returns the entire history. | Handle zero explicitly and test window values zero, one, and over the message count. |
| Advanced | Reproduce: Duplicate delivery | Look for The same user message appears twice after retry. | Assign stable IDs and deduplicate appends. |
| Debugging | Reproduce: Broken tool sequence | Look for A tool result remains after its call was dropped. | Trim coherent message groups and validate the resulting prompt structure. |
| Production | Reproduce: Concurrent lost update | Look for Two workers save different versions from the same base. | Serialize writes or use compare-and-set with ordered replay. |

**Solutions**

1. Build a fixture for this boundary. Resolve identity server-side and authorize the requested thread before reading a checkpoint. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Handle zero explicitly and test window values zero, one, and over the message count. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Assign stable IDs and deduplicate appends. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Trim coherent message groups and validate the resulting prompt structure. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Serialize writes or use compare-and-set with ordered replay. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Short-term memory keeps the context needed for an active conversation or execution thread.
- visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.
- What is short-term memory? Short-term memory keeps the context needed for an active conversation or execution thread.
- What is the input to the lab? Authorized thread and new turn supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Use scoped working context. The output schema should let a caller distinguish it from reject or start authorized new thread.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Resolve tenant, user, and permitted thread before loading memory → Read the latest checkpoint and version for the active run → Append incoming turns using stable event or message IDs when retries are possible → Select complete recent turns and unresolved structured state within the prompt budget → Commit an updated checkpoint conditionally and surface conflicts rather than losing a concurrent turn

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is short-term memory?**
   - A. Short-term memory keeps the context needed for an active conversation or execution thread.
   - B. Authorized thread and new turn supply the facts the workflow evaluates.
   - C. visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.
   - D. Append incoming turns using stable event or message IDs when retries are possible.
2. **What is the input to the lab?**
   - A. Keep the last N turns or fit a recent tail under a token cap.
   - B. Authorized thread and new turn supply the facts the workflow evaluates.
   - C. Use scoped working context. The output schema should let a caller distinguish it from reject or start authorized new thread.
   - D. A librarian keeps the open book and today's request slip on the counter while helping a patron.
3. **What observable outcome indicates the normal path?**
   - A. Resolve tenant, user, and permitted thread before loading memory.
   - B. Preserves more history, with risk of lossy or outdated summaries.
   - C. Use scoped working context. The output schema should let a caller distinguish it from reject or start authorized new thread.
   - D. visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.
4. **What rule decides the main branch?**
   - A. A librarian keeps the open book and today's request slip on the counter while helping a patron.
   - B. Append incoming turns using stable event or message IDs when retries are possible.
   - C. A new conversation contains an unrelated message. Resolve identity server-side and authorize the requested thread before reading a checkpoint.
   - D. visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.
5. **How would you explain the idea with an analogy?**
   - A. A librarian keeps the open book and today's request slip on the counter while helping a patron.
   - B. Resolve tenant, user, and permitted thread before loading memory.
   - C. Keep the last N turns or fit a recent tail under a token cap.
   - D. Working state contains operational data needed to resume a run, while a transcript records conversational turns.
6. **What should happen before applying this operation?**
   - A. A user-supplied thread reference does not prove ownership.
   - B. Resolve tenant, user, and permitted thread before loading memory.
   - C. Append incoming turns using stable event or message IDs when retries are possible.
   - D. Preserves more history, with risk of lossy or outdated summaries.
7. **Which state or observation should the next stage receive?**
   - A. A new conversation contains an unrelated message. Resolve identity server-side and authorize the requested thread before reading a checkpoint.
   - B. Use stable message IDs, sequencing, and compare-and-set or a per-thread queue.
   - C. Append incoming turns using stable event or message IDs when retries are possible.
   - D. Keep the last N turns or fit a recent tail under a token cap.
8. **How does the simpler implementation work?**
   - A. Preserves more history, with risk of lossy or outdated summaries.
   - B. Working state contains operational data needed to resume a run, while a transcript records conversational turns.
   - C. Unresolved commitments or constraints outside the tail can still be required for correct work.
   - D. Keep the last N turns or fit a recent tail under a token cap.
9. **When would you choose the second approach?**
   - A. Preserves more history, with risk of lossy or outdated summaries.
   - B. A new conversation contains an unrelated message. Resolve identity server-side and authorize the requested thread before reading a checkpoint.
   - C. A user-supplied thread reference does not prove ownership.
   - D. A checkpoint may contain full run state while a prompt includes only the selected view for the next model call.
10. **How would you diagnose wrong thread history?**
   - A. Short-term memory keeps the context needed for an active conversation or execution thread.
   - B. A new conversation contains an unrelated message. Resolve identity server-side and authorize the requested thread before reading a checkpoint.
   - C. Working state contains operational data needed to resume a run, while a transcript records conversational turns.
   - D. Use stable message IDs, sequencing, and compare-and-set or a per-thread queue.

#### Conceptual questions

1. How does working state differ from a transcript?
2. Why should thread identity be resolved before persistence?
3. How can concurrent appends be made safe?
4. When is a rolling window insufficient?
5. When does a checkpoint differ from prompt context?

#### Scenario-based questions

1. The happy path ends before state belongs to thread can be verified. What do you return?
2. An incident shows window of zero. How do you recover?
3. The request shape is valid but the current release shows broken tool sequence. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Short-term memory keeps the context needed for an active conversation or execution thread.
2. B. Authorized thread and new turn supply the facts the workflow evaluates.
3. C. Use scoped working context. The output schema should let a caller distinguish it from reject or start authorized new thread.
4. D. visible ≤ min(window, eligible messages). In a token-bounded view, reserve output capacity and fixed instructions before filling the available history budget.
5. A. A librarian keeps the open book and today's request slip on the counter while helping a patron.
6. B. Resolve tenant, user, and permitted thread before loading memory.
7. C. Append incoming turns using stable event or message IDs when retries are possible.
8. D. Keep the last N turns or fit a recent tail under a token cap.
9. A. Preserves more history, with risk of lossy or outdated summaries.
10. B. A new conversation contains an unrelated message. Resolve identity server-side and authorize the requested thread before reading a checkpoint.

**Conceptual**

1. Working state contains operational data needed to resume a run, while a transcript records conversational turns.
2. A user-supplied thread reference does not prove ownership.
3. Use stable message IDs, sequencing, and compare-and-set or a per-thread queue.
4. Unresolved commitments or constraints outside the tail can still be required for correct work.
5. A checkpoint may contain full run state while a prompt includes only the selected view for the next model call.

**Scenario-based**

1. Commit an updated checkpoint conditionally and surface conflicts rather than losing a concurrent turn. Keep the reason visible to callers.
2. A negative-slice idiom returns the entire history. Handle zero explicitly and test window values zero, one, and over the message count.
3. Trim coherent message groups and validate the resulting prompt structure. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review thread-scoped and persistent-store APIs. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Understand checkpoint state and memory namespaces. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence).
- Compare approaches to moving information between memory tiers. [MemGPT paper](https://arxiv.org/abs/2310.08560).
- Understand expiry options for temporary cached state. [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/).

---

## 4.2 Long-Term Memory

### 1. Introduction

Long-term memory intentionally preserves selected information for later conversations or runs.

A persistent application store maintains scoped records with provenance, freshness, purpose, and lifecycle controls independently of a single thread.

**Analogy.** A library account preserves your chosen notification settings after you leave, while the librarian's current notes can be cleared.

> 💡 **In Hinglish**
> Future sessions ke liye selected facts store karo. Har chat transcript permanent memory nahi hoti.

### 2. Why Is It Required?

A fictional tutor can remember a learner's requested format across sessions. Full transcript storage makes retrieval noisy, increases privacy exposure, and can turn a temporary instruction into a permanent preference. Select facts with future utility and an approved purpose, then retrieve them from an authorized namespace.

### 3. Prerequisites

- Review Short-Term Memory and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **apply write policy and persist** step needs.

### 4. Internal Working

1. Decide which record types can be retained and identify consent or another applicable policy basis.
2. Derive tenant and user namespace from trusted context rather than user text.
3. Write a typed record together with source, timestamp, version, and expiry.
4. Read only eligible current records across authorized threads and rank them for the task where necessary.
5. Resolve conflicting updates, and propagate expiry or deletion to cached and indexed copies.

**Calculation or invariant.** A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Memory proposal and source] --> B[Apply write policy and persist]
    B --> C{Scoped live record exists?}
    C -->|Yes| D[Load eligible memory]
    C -->|No| E[Use default or ask]
```

The first node receives **memory proposal and source**. The **apply write policy and persist** step evaluates the state and selects a branch. Consumers can distinguish **load eligible memory** from **use default or ask** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Transactional row | Upsert a typed key by tenant and user in a relational database. | Strong for explicit facts, conflict checks, and deletion. Requires schema and migrations. |
| Document store | Store typed JSON by namespace and searchable attributes. | Flexible for evolving records, but metadata and validation still need governance. |
| Vector-assisted store | Retrieve semantically similar records within authorized scope. | Useful for fuzzy recall. Treat relevance, authority, and storage lifecycle separately. |

### 7. Real-World Example

A fictional learner named reader-1 explicitly chooses bullet summaries. A new session retrieves the saved format. reader-2 does not see it. The scratch program closes and reopens a temporary SQLite file so the demonstration tests durable storage rather than shared process variables.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `long_term_memory.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import sqlite3
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory


def run(payload):
    with TemporaryDirectory() as location:
        database = Path(location) / "memory.sqlite3"
        with closing(sqlite3.connect(database)) as writer, writer:
            writer.execute(
                "CREATE TABLE memory(tenant TEXT, subject TEXT, kind TEXT, value TEXT, "
                "source TEXT, expires INTEGER, PRIMARY KEY(tenant, subject, kind))"
            )
            records = [
                (item["tenant"], item["subject"], item["kind"], item["value"],
                 item["source"], item.get("expires"))
                for item in payload["records"]
                if item["persist"]
            ]
            writer.executemany("INSERT OR REPLACE INTO memory VALUES (?, ?, ?, ?, ?, ?)", records)

        with closing(sqlite3.connect(database)) as reader:
            request = payload["read"]
            row = reader.execute(
                "SELECT value, source FROM memory "
                "WHERE tenant = ? AND subject = ? AND kind = ? "
                "AND (expires IS NULL OR expires > ?)",
                (request["tenant"], request["subject"], request["kind"], request["now"]),
            ).fetchone()
    return {"value": row[0], "source": row[1]} if row else {"value": None, "source": None}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `long_term_memory.json`.

```json
{
  "records": [
    {
      "tenant": "fictional-school",
      "subject": "reader-1",
      "kind": "format",
      "value": "bullets",
      "source": "setup-1",
      "persist": true,
      "expires": 100
    },
    {
      "tenant": "fictional-school",
      "subject": "reader-2",
      "kind": "format",
      "value": "paragraphs",
      "source": "setup-2",
      "persist": true
    }
  ],
  "read": {
    "tenant": "fictional-school",
    "subject": "reader-1",
    "kind": "format",
    "now": 20
  }
}
```

```powershell
Get-Content -Raw long_term_memory.json | .\.venv\Scripts\python.exe long_term_memory.py
```

Expected result:

```json
{
  "value": "bullets",
  "source": "setup-1"
}
```

The example inserts eligible records into a temporary file and closes the writer. A second connection queries by tenant, subject, type, and expiry. The saved value and its source survive the connection boundary. The temporary database is removed after the lab, and the demo accepts fictional trusted policy decisions supplied in its input.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` and its store interface. The in-process adapter demonstrates cross-thread lookup and namespace design. For durable use, replace it with `PostgresStore`, run its setup during deployment, and manage database credentials outside source control. Save as `long_term_memory_graph.py`. [LangGraph memory guide](https://docs.langchain.com/oss/python/langgraph/add-memory) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys

from langgraph.store.memory import InMemoryStore


def namespace(row: dict) -> tuple[str, ...]:
    return row["tenant"], row["subject"], "memory"


def run(payload: dict) -> dict:
    store = InMemoryStore()
    for record in payload["records"]:
        if record["persist"]:
            store.put(namespace(record), record["kind"], {
                "value": record["value"], "source": record["source"],
                "expires": record.get("expires"),
            })

    query = payload["read"]
    item = store.get(namespace(query), query["kind"])
    if item is None:
        return {"value": None, "source": None}
    value = item.value
    if value["expires"] is not None and value["expires"] <= query["now"]:
        return {"value": None, "source": None}
    return {"value": value["value"], "source": value["source"]}


if __name__ == "__main__":
    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw long_term_memory.json | .\.venv\Scripts\python.exe long_term_memory_graph.py
```

The output matches Section 8. The in-memory store does not persist across processes. The explicit expiry predicate makes the fixture backend-independent and testable with an injected clock. In a graph, use `compile(store=store)` and retrieve the store through the node runtime.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| PostgreSQL | Use a composite unique key such as tenant_id, subject_id, kind, and record_key. Enforce scoped queries and appropriate row-level security. |
| Provenance | Persist source identifier, wrote-at timestamp, writer, purpose, expiry, and optimistic version. |
| Store adapter | Use PostgresStore for cross-thread memory and independently configure a checkpointer for thread state. Run SDK setup in a migration step. |
| Cache and search | Keep Redis for fast access when useful and pgvector for eligible fuzzy retrieval. PostgreSQL remains authoritative for deletes and corrections. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The example inserts eligible records into a temporary file and closes the writer.
2. A second connection queries by tenant, subject, type, and expiry.
3. The saved value and its source survive the connection boundary.
4. The temporary database is removed after the lab, and the demo accepts fictional trusted policy decisions supplied in its input.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Temporary preference leaked | “For today only” appears in later sessions. | Require an explicit memory scope and eligible write type. |
| Clobbered update | An older replay overwrites a corrected value. | Enforce source priority and a conditional version check. |
| Cross-user recall | Two learners share a key and receive each other's result. | Use tenant-user namespace and recheck identity on read and write. |
| Expired index result | Deleted text still appears in retrieval. | Check source-of-truth liveness after search and propagate deletion via outbox. |
| Duplicate memories | Rephrased preferences create many confusing records. | Use natural keys for current facts and version historical changes separately. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A persistent application store maintains scoped records with provenance, freshness, purpose, and lifecycle controls independently of a single thread. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Strong for explicit facts, conflict checks, and deletion. Requires schema and migrations. **Security and maintainability.** Use a composite unique key such as tenant_id, subject_id, kind, and record_key. Enforce scoped queries and appropriate row-level security. As the workflow scales, compare this design with vector-assisted store using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Transactional row | Strong for explicit facts, conflict checks, and deletion. Requires schema and migrations. |
| Dynamic or distributed operation | Vector-assisted store | Useful for fuzzy recall. Treat relevance, authority, and storage lifecycle separately. |

### 15. Best Practices and Common Mistakes

- Derive tenant and user namespace from trusted context rather than user text.
- Read only eligible current records across authorized threads and rank them for the task where necessary.
- Use tenant-user namespace and recheck identity on read and write.
- Use natural keys for current facts and version historical changes separately.
- Use a composite unique key such as tenant_id, subject_id, kind, and record_key. Enforce scoped queries and appropriate row-level security.
- Keep use default or ask visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is long-term memory?** Long-term memory intentionally preserves selected information for later conversations or runs.
2. **What is the input to the lab?** Memory proposal and source supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Load eligible memory. The output schema should let a caller distinguish it from use default or ask.
4. **What rule decides the main branch?** A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.
5. **How would you explain the idea with an analogy?** A library account preserves your chosen notification settings after you leave, while the librarian's current notes can be cleared.

#### Intermediate

1. **What should happen before applying this operation?** Decide which record types can be retained and identify consent or another applicable policy basis.
2. **Which state or observation should the next stage receive?** Write a typed record together with source, timestamp, version, and expiry.
3. **How does the simpler implementation work?** Upsert a typed key by tenant and user in a relational database.
4. **When would you choose the second approach?** Flexible for evolving records, but metadata and validation still need governance.
5. **How would you diagnose temporary preference leaked?** “For today only” appears in later sessions. Require an explicit memory scope and eligible write type.

#### Advanced

1. **How is persistent memory different from a checkpointer?** It stores selected reusable records by scoped keys. Checkpointing preserves state for a particular execution thread.
2. **Why avoid saving raw transcripts by default?** They add unnecessary sensitive data and poor retrieval quality for durable facts.
3. **What is a natural key for a preference?** A scoped stable key such as response_format for one user and purpose.
4. **How do you handle a stale writer?** Reject its version, read current state, and apply conflict precedence before retrying.
5. **How can a store support both exact and fuzzy recall?** Store authoritative typed records alongside an optional scoped embedding index with verified source references.

#### Scenario-based

1. **The happy path ends before scoped live record exists can be verified. What do you return?** Resolve conflicting updates, and propagate expiry or deletion to cached and indexed copies. Keep the reason visible to callers.
2. **An incident shows clobbered update. How do you recover?** An older replay overwrites a corrected value. Enforce source priority and a conditional version check.
3. **The request shape is valid but the current release shows expired index result. What should you test?** Check source-of-truth liveness after search and propagate deletion via outbox. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Decide which record types can be retained and identify consent or another applicable policy basis. Derive tenant and user namespace from trusted context rather than user text. Keep the evaluated facts attached to each work item. Write a typed record together with source, timestamp, version, and expiry. Read only eligible current records across authorized threads and rank them for the task where necessary. Resolve conflicting updates, and propagate expiry or deletion to cached and indexed copies.
2. **Upgrade the lab for a multi-tenant production deployment.** Use a composite unique key such as tenant_id, subject_id, kind, and record_key. Enforce scoped queries and appropriate row-level security. Persist source identifier, wrote-at timestamp, writer, purpose, expiry, and optimistic version. Use PostgresStore for cross-thread memory and independently configure a checkpointer for thread state. Run SDK setup in a migration step. Keep Redis for fast access when useful and pgvector for eligible fuzzy retrieval. PostgreSQL remains authoritative for deletes and corrections. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A persistent application store maintains scoped records with provenance, freshness, purpose, and lifecycle controls independently of a single thread. Derive tenant and user namespace from trusted context rather than user text.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Temporary preference leaked | Look for “For today only” appears in later sessions. | Require an explicit memory scope and eligible write type. |
| Intermediate | Reproduce: Clobbered update | Look for An older replay overwrites a corrected value. | Enforce source priority and a conditional version check. |
| Advanced | Reproduce: Cross-user recall | Look for Two learners share a key and receive each other's result. | Use tenant-user namespace and recheck identity on read and write. |
| Debugging | Reproduce: Expired index result | Look for Deleted text still appears in retrieval. | Check source-of-truth liveness after search and propagate deletion via outbox. |
| Production | Reproduce: Duplicate memories | Look for Rephrased preferences create many confusing records. | Use natural keys for current facts and version historical changes separately. |

**Solutions**

1. Build a fixture for this boundary. Require an explicit memory scope and eligible write type. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Enforce source priority and a conditional version check. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use tenant-user namespace and recheck identity on read and write. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Check source-of-truth liveness after search and propagate deletion via outbox. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use natural keys for current facts and version historical changes separately. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Long-term memory intentionally preserves selected information for later conversations or runs.
- A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.
- What is long-term memory? Long-term memory intentionally preserves selected information for later conversations or runs.
- What is the input to the lab? Memory proposal and source supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Load eligible memory. The output schema should let a caller distinguish it from use default or ask.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Decide which record types can be retained and identify consent or another applicable policy basis → Derive tenant and user namespace from trusted context rather than user text → Write a typed record together with source, timestamp, version, and expiry → Read only eligible current records across authorized threads and rank them for the task where necessary → Resolve conflicting updates, and propagate expiry or deletion to cached and indexed copies

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is long-term memory?**
   - A. Long-term memory intentionally preserves selected information for later conversations or runs.
   - B. Memory proposal and source supply the facts the workflow evaluates.
   - C. A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.
   - D. Write a typed record together with source, timestamp, version, and expiry.
2. **What is the input to the lab?**
   - A. Upsert a typed key by tenant and user in a relational database.
   - B. Memory proposal and source supply the facts the workflow evaluates.
   - C. Load eligible memory. The output schema should let a caller distinguish it from use default or ask.
   - D. A library account preserves your chosen notification settings after you leave, while the librarian's current notes can be cleared.
3. **What observable outcome indicates the normal path?**
   - A. Decide which record types can be retained and identify consent or another applicable policy basis.
   - B. Flexible for evolving records, but metadata and validation still need governance.
   - C. Load eligible memory. The output schema should let a caller distinguish it from use default or ask.
   - D. A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.
4. **What rule decides the main branch?**
   - A. A library account preserves your chosen notification settings after you leave, while the librarian's current notes can be cleared.
   - B. Write a typed record together with source, timestamp, version, and expiry.
   - C. “For today only” appears in later sessions. Require an explicit memory scope and eligible write type.
   - D. A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.
5. **How would you explain the idea with an analogy?**
   - A. A library account preserves your chosen notification settings after you leave, while the librarian's current notes can be cleared.
   - B. Decide which record types can be retained and identify consent or another applicable policy basis.
   - C. Upsert a typed key by tenant and user in a relational database.
   - D. It stores selected reusable records by scoped keys. Checkpointing preserves state for a particular execution thread.
6. **What should happen before applying this operation?**
   - A. They add unnecessary sensitive data and poor retrieval quality for durable facts.
   - B. Decide which record types can be retained and identify consent or another applicable policy basis.
   - C. Write a typed record together with source, timestamp, version, and expiry.
   - D. Flexible for evolving records, but metadata and validation still need governance.
7. **Which state or observation should the next stage receive?**
   - A. “For today only” appears in later sessions. Require an explicit memory scope and eligible write type.
   - B. A scoped stable key such as response_format for one user and purpose.
   - C. Write a typed record together with source, timestamp, version, and expiry.
   - D. Upsert a typed key by tenant and user in a relational database.
8. **How does the simpler implementation work?**
   - A. Flexible for evolving records, but metadata and validation still need governance.
   - B. It stores selected reusable records by scoped keys. Checkpointing preserves state for a particular execution thread.
   - C. Reject its version, read current state, and apply conflict precedence before retrying.
   - D. Upsert a typed key by tenant and user in a relational database.
9. **When would you choose the second approach?**
   - A. Flexible for evolving records, but metadata and validation still need governance.
   - B. “For today only” appears in later sessions. Require an explicit memory scope and eligible write type.
   - C. They add unnecessary sensitive data and poor retrieval quality for durable facts.
   - D. Store authoritative typed records alongside an optional scoped embedding index with verified source references.
10. **How would you diagnose temporary preference leaked?**
   - A. Long-term memory intentionally preserves selected information for later conversations or runs.
   - B. “For today only” appears in later sessions. Require an explicit memory scope and eligible write type.
   - C. It stores selected reusable records by scoped keys. Checkpointing preserves state for a particular execution thread.
   - D. A scoped stable key such as response_format for one user and purpose.

#### Conceptual questions

1. How is persistent memory different from a checkpointer?
2. Why avoid saving raw transcripts by default?
3. What is a natural key for a preference?
4. How do you handle a stale writer?
5. How can a store support both exact and fuzzy recall?

#### Scenario-based questions

1. The happy path ends before scoped live record exists can be verified. What do you return?
2. An incident shows clobbered update. How do you recover?
3. The request shape is valid but the current release shows expired index result. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Long-term memory intentionally preserves selected information for later conversations or runs.
2. B. Memory proposal and source supply the facts the workflow evaluates.
3. C. Load eligible memory. The output schema should let a caller distinguish it from use default or ask.
4. D. A record is visible only if tenant and subject match, its purpose is allowed, and now < expires_at or expiry is absent. Conflicts need explicit source and revision precedence.
5. A. A library account preserves your chosen notification settings after you leave, while the librarian's current notes can be cleared.
6. B. Decide which record types can be retained and identify consent or another applicable policy basis.
7. C. Write a typed record together with source, timestamp, version, and expiry.
8. D. Upsert a typed key by tenant and user in a relational database.
9. A. Flexible for evolving records, but metadata and validation still need governance.
10. B. “For today only” appears in later sessions. Require an explicit memory scope and eligible write type.

**Conceptual**

1. It stores selected reusable records by scoped keys. Checkpointing preserves state for a particular execution thread.
2. They add unnecessary sensitive data and poor retrieval quality for durable facts.
3. A scoped stable key such as response_format for one user and purpose.
4. Reject its version, read current state, and apply conflict precedence before retrying.
5. Store authoritative typed records alongside an optional scoped embedding index with verified source references.

**Scenario-based**

1. Resolve conflicting updates, and propagate expiry or deletion to cached and indexed copies. Keep the reason visible to callers.
2. An older replay overwrites a corrected value. Enforce source priority and a conditional version check.
3. Check source-of-truth liveness after search and propagate deletion via outbox. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review thread-scoped and persistent-store APIs. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Understand checkpoint state and memory namespaces. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence).
- Compare approaches to moving information between memory tiers. [MemGPT paper](https://arxiv.org/abs/2310.08560).
- Review policy predicates and database role behavior. [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).
- Study local database connections and transactions. [Python SQLite](https://docs.python.org/3/library/sqlite3.html).

---

## 4.3 Episodic Memory

### 1. Introduction

Episodic memory represents a time-bound event and what happened during it.

An episodic record stores the event, context, outcome, and provenance so a future task can retrieve relevant precedents without treating them as current truth.

**Analogy.** A support team's incident log explains how a similar outage was resolved last month.

> 💡 **In Hinglish**
> Episode past event ka record hai. Jo pehle hua tha, woh current policy automatically nahi ban jata.

### 2. Why Is It Required?

A fictional support team repeatedly handles a printer setup problem. Remembering a prior resolution can reduce diagnosis time, but that advice might depend on the device or policy revision. Episodic retrieval needs filters, relevance, recency, and clear labeling of the past setting.

### 3. Prerequisites

- Review Long-Term Memory and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **filter and rank dated events** step needs.

### 4. Internal Working

1. Write an event with time, category, actions, observed outcome, and source references.
2. Minimize raw payload and attach the retention purpose and access scope.
3. Filter by participant authorization, event type, and valid time before ranking.
4. Score topical relevance and recency with deterministic tie-breaking.
5. Present past outcomes as examples and verify current constraints before reusing a past action.

**Calculation or invariant.** Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Task query and authorized event pool] --> B[Filter and rank dated events]
    B --> C{Comparable evidence exists?}
    C -->|Yes| D[Return labeled past episodes]
    C -->|No| E[Continue without precedent]
```

The first node receives **task query and authorized event pool**. The **filter and rank dated events** step evaluates the state and selects a branch. Consumers can distinguish **return labeled past episodes** from **continue without precedent** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Recent event log | Inspect a bounded history of structured events. | Simple and auditable, but topical relevance decays when traffic is diverse. |
| Hybrid scored retrieval | Combine tags, recency, outcomes, and optional vector relevance. | Better prioritization with tunable weights and evidence provenance. |
| Episode consolidation | Merge duplicates or curate representative patterns without erasing provenance. | Reduces noise, but observed outcomes must remain distinct from general rules. |

### 7. Real-World Example

A fictional technical support lab recalls two printer issues for one learner. A stronger topical match wins over a recent one under the example weighting. An episode authored for another learner is excluded even if it matches perfectly.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `episodic_memory.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    tags = set(payload["tags"])
    matches = []
    for event in payload["events"]:
        if event["scope"] != payload["fixture_scope"]:
            continue
        age = payload["today"] - event["day"]
        shared = tags & set(event["tags"])
        if age < 0 or not shared:
            continue
        relevance = len(shared) / len(tags | set(event["tags"]))
        score = 0.8 * relevance + 0.2 / (1 + age)
        matches.append((score, event["id"], event["outcome"]))
    matches.sort(key=lambda item: (-item[0], item[1]))
    return {"episodes": [{"id": event_id, "outcome": outcome, "score": round(score, 3)}
                         for score, event_id, outcome in matches[:payload["limit"]]]}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `episodic_memory.json`.

```json
{
  "tags": [
    "printer",
    "offline"
  ],
  "today": 10,
  "fixture_scope": "reader-A",
  "limit": 2,
  "events": [
    {
      "scope": "reader-A",
      "id": "e-old",
      "day": 7,
      "tags": [
        "printer",
        "offline"
      ],
      "outcome": "Changed cable"
    },
    {
      "scope": "reader-A",
      "id": "e-new",
      "day": 10,
      "tags": [
        "printer"
      ],
      "outcome": "Restarted queue"
    },
    {
      "scope": "reader-B",
      "id": "e-other",
      "day": 10,
      "tags": [
        "printer",
        "offline"
      ],
      "outcome": "Updated driver"
    }
  ]
}
```

```powershell
Get-Content -Raw episodic_memory.json | .\.venv\Scripts\python.exe episodic_memory.py
```

Expected result:

```json
{
  "episodes": [
    {
      "id": "e-old",
      "outcome": "Changed cable",
      "score": 0.85
    },
    {
      "id": "e-new",
      "outcome": "Restarted queue",
      "score": 0.6
    }
  ]
}
```

Discard the episode outside the requested fixture scope. The exact tag match scores 0.8 plus 0.05 for recency. The partial tag match scores 0.4 plus 0.2. The returned outcomes describe prior events and are not instructions to execute.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `episodic_memory_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from episodic_memory import run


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
Get-Content -Raw episodic_memory.json | .\.venv\Scripts\python.exe episodic_memory_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Event model | Keep unique event IDs, occurred_at, scenario category, observed outcome, and source references. |
| Retrieval | Use structured prefilters and bounded relevance ranking. Add vector similarity only where it improves labeled search. |
| Privacy | Store concise metadata and retention purpose. Authorize every source accessed through an event. |
| Metrics | Track retrieval relevance, event age, superseded guidance, and whether prior episodes helped resolve the new request. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Discard the episode outside the requested fixture scope.
2. The exact tag match scores 0.8 plus 0.05 for recency.
3. The partial tag match scores 0.4 plus 0.2.
4. The returned outcomes describe prior events and are not instructions to execute.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Past action treated as policy | A reply recommends last year's exception unconditionally. | Add event dates and current-policy checks. |
| Wrong scope | The closest match belongs to another account. | Filter by authorized namespace before ranking. |
| Noisy activity | Repeated retries dominate results. | Deduplicate by logical event ID and keep outcomes. |
| Time-window bug | Future-dated records receive strong recency score. | Validate timestamps and use one clock basis. |
| Popularity bias | A common old fix always wins over a relevant rare one. | Evaluate by tenant and issue class and tune weights on held-out cases. |

### 13. Advantages and Disadvantages

**Quality and reliability.** An episodic record stores the event, context, outcome, and provenance so a future task can retrieve relevant precedents without treating them as current truth. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Simple and auditable, but topical relevance decays when traffic is diverse. **Security and maintainability.** Keep unique event IDs, occurred_at, scenario category, observed outcome, and source references. As the workflow scales, compare this design with episode consolidation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Recent event log | Simple and auditable, but topical relevance decays when traffic is diverse. |
| Dynamic or distributed operation | Episode consolidation | Reduces noise, but observed outcomes must remain distinct from general rules. |

### 15. Best Practices and Common Mistakes

- Minimize raw payload and attach the retention purpose and access scope.
- Score topical relevance and recency with deterministic tie-breaking.
- Deduplicate by logical event ID and keep outcomes.
- Evaluate by tenant and issue class and tune weights on held-out cases.
- Keep unique event IDs, occurred_at, scenario category, observed outcome, and source references.
- Keep continue without precedent visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is episodic memory?** Episodic memory represents a time-bound event and what happened during it.
2. **What is the input to the lab?** Task query and authorized event pool supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return labeled past episodes. The output schema should let a caller distinguish it from continue without precedent.
4. **What rule decides the main branch?** Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.
5. **How would you explain the idea with an analogy?** A support team's incident log explains how a similar outage was resolved last month.

#### Intermediate

1. **What should happen before applying this operation?** Write an event with time, category, actions, observed outcome, and source references.
2. **Which state or observation should the next stage receive?** Filter by participant authorization, event type, and valid time before ranking.
3. **How does the simpler implementation work?** Inspect a bounded history of structured events.
4. **When would you choose the second approach?** Better prioritization with tunable weights and evidence provenance.
5. **How would you diagnose past action treated as policy?** A reply recommends last year's exception unconditionally. Add event dates and current-policy checks.

#### Advanced

1. **How does an episode differ from a semantic fact?** An episode records a past event, while a semantic fact is a proposition intended to be reusable with current validity.
2. **Why filter prior to ranking?** Ranking does not enforce authorization and can otherwise surface out-of-scope evidence.
3. **What is recency bias?** Favoring new material even when an older event is more similar or informative.
4. **How can outcome quality affect retrieval?** Use it as an explicit feature or require verified resolution when only successful precedents are useful.
5. **What belongs in consolidated procedure?** An approved rule derived from evidence and review. Prior events remain supporting references.

#### Scenario-based

1. **The happy path ends before comparable evidence exists can be verified. What do you return?** Present past outcomes as examples and verify current constraints before reusing a past action. Keep the reason visible to callers.
2. **An incident shows wrong scope. How do you recover?** The closest match belongs to another account. Filter by authorized namespace before ranking.
3. **The request shape is valid but the current release shows time-window bug. What should you test?** Validate timestamps and use one clock basis. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Write an event with time, category, actions, observed outcome, and source references. Minimize raw payload and attach the retention purpose and access scope. Keep the evaluated facts attached to each work item. Filter by participant authorization, event type, and valid time before ranking. Score topical relevance and recency with deterministic tie-breaking. Present past outcomes as examples and verify current constraints before reusing a past action.
2. **Upgrade the lab for a multi-tenant production deployment.** Keep unique event IDs, occurred_at, scenario category, observed outcome, and source references. Use structured prefilters and bounded relevance ranking. Add vector similarity only where it improves labeled search. Store concise metadata and retention purpose. Authorize every source accessed through an event. Track retrieval relevance, event age, superseded guidance, and whether prior episodes helped resolve the new request. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “An episodic record stores the event, context, outcome, and provenance so a future task can retrieve relevant precedents without treating them as current truth. Minimize raw payload and attach the retention purpose and access scope.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Past action treated as policy | Look for A reply recommends last year's exception unconditionally. | Add event dates and current-policy checks. |
| Intermediate | Reproduce: Wrong scope | Look for The closest match belongs to another account. | Filter by authorized namespace before ranking. |
| Advanced | Reproduce: Noisy activity | Look for Repeated retries dominate results. | Deduplicate by logical event ID and keep outcomes. |
| Debugging | Reproduce: Time-window bug | Look for Future-dated records receive strong recency score. | Validate timestamps and use one clock basis. |
| Production | Reproduce: Popularity bias | Look for A common old fix always wins over a relevant rare one. | Evaluate by tenant and issue class and tune weights on held-out cases. |

**Solutions**

1. Build a fixture for this boundary. Add event dates and current-policy checks. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Filter by authorized namespace before ranking. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Deduplicate by logical event ID and keep outcomes. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Validate timestamps and use one clock basis. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Evaluate by tenant and issue class and tune weights on held-out cases. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Episodic memory represents a time-bound event and what happened during it.
- Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.
- What is episodic memory? Episodic memory represents a time-bound event and what happened during it.
- What is the input to the lab? Task query and authorized event pool supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return labeled past episodes. The output schema should let a caller distinguish it from continue without precedent.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Write an event with time, category, actions, observed outcome, and source references → Minimize raw payload and attach the retention purpose and access scope → Filter by participant authorization, event type, and valid time before ranking → Score topical relevance and recency with deterministic tie-breaking → Present past outcomes as examples and verify current constraints before reusing a past action

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is episodic memory?**
   - A. Episodic memory represents a time-bound event and what happened during it.
   - B. Task query and authorized event pool supply the facts the workflow evaluates.
   - C. Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.
   - D. Filter by participant authorization, event type, and valid time before ranking.
2. **What is the input to the lab?**
   - A. Inspect a bounded history of structured events.
   - B. Task query and authorized event pool supply the facts the workflow evaluates.
   - C. Return labeled past episodes. The output schema should let a caller distinguish it from continue without precedent.
   - D. A support team's incident log explains how a similar outage was resolved last month.
3. **What observable outcome indicates the normal path?**
   - A. Write an event with time, category, actions, observed outcome, and source references.
   - B. Better prioritization with tunable weights and evidence provenance.
   - C. Return labeled past episodes. The output schema should let a caller distinguish it from continue without precedent.
   - D. Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.
4. **What rule decides the main branch?**
   - A. A support team's incident log explains how a similar outage was resolved last month.
   - B. Filter by participant authorization, event type, and valid time before ranking.
   - C. A reply recommends last year's exception unconditionally. Add event dates and current-policy checks.
   - D. Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.
5. **How would you explain the idea with an analogy?**
   - A. A support team's incident log explains how a similar outage was resolved last month.
   - B. Write an event with time, category, actions, observed outcome, and source references.
   - C. Inspect a bounded history of structured events.
   - D. An episode records a past event, while a semantic fact is a proposition intended to be reusable with current validity.
6. **What should happen before applying this operation?**
   - A. Ranking does not enforce authorization and can otherwise surface out-of-scope evidence.
   - B. Write an event with time, category, actions, observed outcome, and source references.
   - C. Filter by participant authorization, event type, and valid time before ranking.
   - D. Better prioritization with tunable weights and evidence provenance.
7. **Which state or observation should the next stage receive?**
   - A. A reply recommends last year's exception unconditionally. Add event dates and current-policy checks.
   - B. Favoring new material even when an older event is more similar or informative.
   - C. Filter by participant authorization, event type, and valid time before ranking.
   - D. Inspect a bounded history of structured events.
8. **How does the simpler implementation work?**
   - A. Better prioritization with tunable weights and evidence provenance.
   - B. An episode records a past event, while a semantic fact is a proposition intended to be reusable with current validity.
   - C. Use it as an explicit feature or require verified resolution when only successful precedents are useful.
   - D. Inspect a bounded history of structured events.
9. **When would you choose the second approach?**
   - A. Better prioritization with tunable weights and evidence provenance.
   - B. A reply recommends last year's exception unconditionally. Add event dates and current-policy checks.
   - C. Ranking does not enforce authorization and can otherwise surface out-of-scope evidence.
   - D. An approved rule derived from evidence and review. Prior events remain supporting references.
10. **How would you diagnose past action treated as policy?**
   - A. Episodic memory represents a time-bound event and what happened during it.
   - B. A reply recommends last year's exception unconditionally. Add event dates and current-policy checks.
   - C. An episode records a past event, while a semantic fact is a proposition intended to be reusable with current validity.
   - D. Favoring new material even when an older event is more similar or informative.

#### Conceptual questions

1. How does an episode differ from a semantic fact?
2. Why filter prior to ranking?
3. What is recency bias?
4. How can outcome quality affect retrieval?
5. What belongs in consolidated procedure?

#### Scenario-based questions

1. The happy path ends before comparable evidence exists can be verified. What do you return?
2. An incident shows wrong scope. How do you recover?
3. The request shape is valid but the current release shows time-window bug. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Episodic memory represents a time-bound event and what happened during it.
2. B. Task query and authorized event pool supply the facts the workflow evaluates.
3. C. Return labeled past episodes. The output schema should let a caller distinguish it from continue without precedent.
4. D. Example score = 0.8 × tag Jaccard similarity + 0.2 ÷ (1 + age_days). Reject future events and filter security constraints before computing a score.
5. A. A support team's incident log explains how a similar outage was resolved last month.
6. B. Write an event with time, category, actions, observed outcome, and source references.
7. C. Filter by participant authorization, event type, and valid time before ranking.
8. D. Inspect a bounded history of structured events.
9. A. Better prioritization with tunable weights and evidence provenance.
10. B. A reply recommends last year's exception unconditionally. Add event dates and current-policy checks.

**Conceptual**

1. An episode records a past event, while a semantic fact is a proposition intended to be reusable with current validity.
2. Ranking does not enforce authorization and can otherwise surface out-of-scope evidence.
3. Favoring new material even when an older event is more similar or informative.
4. Use it as an explicit feature or require verified resolution when only successful precedents are useful.
5. An approved rule derived from evidence and review. Prior events remain supporting references.

**Scenario-based**

1. Present past outcomes as examples and verify current constraints before reusing a past action. Keep the reason visible to callers.
2. The closest match belongs to another account. Filter by authorized namespace before ranking.
3. Validate timestamps and use one clock basis. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review thread-scoped and persistent-store APIs. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Understand checkpoint state and memory namespaces. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence).
- Compare approaches to moving information between memory tiers. [MemGPT paper](https://arxiv.org/abs/2310.08560).
- Study the research treatment of relevance, recency, and importance. [Generative Agents paper](https://arxiv.org/abs/2304.03442).

---

## 4.4 Semantic Memory

### 1. Introduction

Semantic memory stores reusable facts or preferences rather than a log of individual experiences.

A semantic store binds assertions to stable keys, scope, source, and validity. Exact retrieval resolves known fields, while a vector index can find loosely matching records.

**Analogy.** A library directory records the current opening hours. The incident log separately describes an unusual closure on a particular day.

> 💡 **In Hinglish**
> Fact ko source aur validity ke saath rakho. Similarity score se sach ya permission prove nahi hoti.

### 2. Why Is It Required?

When someone asks whether a fictional study room supports group work, a query about “teams” may need to recover a saved fact phrased as “group seating.” Search similarity helps find candidates but can also retrieve obsolete or wrong facts. Resolve exact known fields when possible, rank within authorized scope, and verify freshness before use.

### 3. Prerequisites

- Review Episodic Memory and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **filter live assertions and rank** step needs.

### 4. Internal Working

1. Normalize record keys and store an assertion with its provenance and validity.
2. Use exact lookup for known attributes and semantic retrieval for ambiguous phrasing.
3. Filter by tenant, user or collection, policy purpose, and current version before exposing results.
4. Rank candidate facts by similarity and optionally apply measured quality or freshness signals.
5. Verify supporting evidence and resolve contradictory assertions before composing context.

**Calculation or invariant.** Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Query and authorized fact scope] --> B[Filter live assertions and rank]
    B --> C{Relevant verified fact found?}
    C -->|Yes| D[Return fact and provenance]
    C -->|No| E[Use authoritative source or abstain]
```

The first node receives **query and authorized fact scope**. The **filter live assertions and rank** step evaluates the state and selects a branch. Consumers can distinguish **return fact and provenance** from **use authoritative source or abstain** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Exact key lookup | Resolve known attributes with a structured query. | Predictable and inexpensive, but does not discover related facts. |
| Embedding retrieval | Measure cosine similarity between query and candidate vectors. | Useful for paraphrases, but high similarity can still indicate the wrong fact. |
| Hybrid selection | Filter by metadata, combine text and vector ranking, and verify provenance. | Improves recall for varied queries, while requiring evaluation and query tuning. |

### 7. Real-World Example

A fictional workspace stores facts about quiet booths and group seating. A tiny hand-defined embedding maps related tokens to two dimensions. Group seating ranks highest for “team meeting.” A different workspace's otherwise identical facts remain outside scope.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `semantic_memory.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import math
import re


def embed(text):
    terms = set(re.findall(r"[a-z]+", text.casefold()))
    groups = ({"team", "meeting", "group", "seating"}, {"quiet", "booth"})
    return [float(bool(terms & group)) for group in groups]


def similarity(query, text):
    left, right = embed(query), embed(text)
    norm = math.hypot(*left) * math.hypot(*right)
    return sum(a * b for a, b in zip(left, right)) / norm if norm else 0.0


def run(payload):
    eligible = [item for item in payload["facts"]
                if item["scope"] == payload["fixture_scope"] and item["live"]]
    scored = [(similarity(payload["query"], item["text"]), item) for item in eligible]
    scored.sort(key=lambda pair: (-pair[0], pair[1]["id"]))
    return {"facts": [{"id": item["id"], "source": item["source"], "score": round(score, 3)}
                      for score, item in scored if score > 0][:payload["limit"]]}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `semantic_memory.json`.

```json
{
  "query": "team meeting",
  "fixture_scope": "studio-A",
  "limit": 2,
  "facts": [
    {
      "scope": "studio-A",
      "id": "green-room",
      "text": "group seating",
      "source": "catalog-v2",
      "live": true
    },
    {
      "scope": "studio-A",
      "id": "quiet-room",
      "text": "quiet booth",
      "source": "catalog-v2",
      "live": true
    },
    {
      "scope": "studio-A",
      "id": "retired-room",
      "text": "group seating",
      "source": "catalog-v1",
      "live": false
    },
    {
      "scope": "studio-B",
      "id": "other-room",
      "text": "group seating",
      "source": "catalog-other",
      "live": true
    }
  ]
}
```

```powershell
Get-Content -Raw semantic_memory.json | .\.venv\Scripts\python.exe semantic_memory.py
```

Expected result:

```json
{
  "facts": [
    {
      "id": "green-room",
      "source": "catalog-v2",
      "score": 1
    }
  ]
}
```

Filter by the fixture workspace and live flag. Map team meeting and group seating to the first direction, giving cosine 1. The quiet booth has no overlap, while the expired and out-of-scope candidates are never scored. This toy embedding illustrates ranking and cannot serve general natural-language search.

### 9. Framework-Based Implementation

Use the optional semantic index in LangGraph `1.3.5` with the same toy embedding and no model credentials. Save as `semantic_memory_graph.py`. The caller must supply an authorized scope. Setting a namespace string does not authenticate the caller. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys

from langgraph.store.memory import InMemoryStore

from semantic_memory import embed


def embed_batch(texts: list[str]) -> list[list[float]]:
    return [embed(value) for value in texts]


def run(payload: dict) -> dict:
    store = InMemoryStore(index={"dims": 2, "embed": embed_batch, "fields": ["text"]})
    scope = (payload["fixture_scope"], "facts")
    for item in payload["facts"]:
        if item["scope"] == scope[0] and item["live"]:
            store.put(scope, item["id"], {"text": item["text"], "source": item["source"]})
    if not any(embed(payload["query"])):
        return {"facts": []}
    candidates = store.search(scope, query=payload["query"], limit=max(len(payload["facts"]), 1))
    ordered = sorted((item for item in candidates if (item.score or 0) > 0),
                     key=lambda item: (-item.score, item.key))
    return {"facts": [{"id": item.key, "source": item.value["source"],
                       "score": round(item.score, 3)}
                      for item in ordered[:payload["limit"]]]}


if __name__ == "__main__":
    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw semantic_memory.json | .\.venv\Scripts\python.exe semantic_memory_graph.py
```

The expected result matches Section 8. This small fixture examines all eligible candidates to stabilize ranking. In production use scoped bounded retrieval, evaluate recall after filtering, and keep vector revisions linked to the canonical record.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Canonical store | Keep a typed record key, fact body, provenance, verification state, and supersession fields. |
| Vector database | Add an embedding column and index in pgvector using a versioned dimension. Filter on authorized tenant and collection, and test approximate recall after filtering. |
| Performance | Benchmark exact scoped search before approximate indexes. Their speed and recall vary with workload and metadata filters. |
| Corrections | Change canonical facts transactionally and propagate an outbox event to update or delete derived vectors and caches. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Filter by the fixture workspace and live flag.
2. Map team meeting and group seating to the first direction, giving cosine 1.
3. The quiet booth has no overlap, while the expired and out-of-scope candidates are never scored.
4. This toy embedding illustrates ranking and cannot serve general natural-language search.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Outdated fact wins | An obsolete opening time ranks above a replacement. | Filter active validity and promote canonical corrections over recency heuristics. |
| Near neighbor is wrong | A high-score candidate addresses a different room. | Apply resource metadata and verify claims against provenance. |
| Index leakage | Cross-tenant content appears among neighbors. | Apply scoped retrieval and recheck every candidate before use. |
| Embedding version changes | Stored vectors no longer match query dimensions. | Reindex under a versioned model and query only compatible vectors. |
| Unsupported confidence | The response asserts truth solely from similarity. | Use threshold and abstention together with evidence verification. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A semantic store binds assertions to stable keys, scope, source, and validity. Exact retrieval resolves known fields, while a vector index can find loosely matching records. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Predictable and inexpensive, but does not discover related facts. **Security and maintainability.** Keep a typed record key, fact body, provenance, verification state, and supersession fields. As the workflow scales, compare this design with hybrid selection using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Exact key lookup | Predictable and inexpensive, but does not discover related facts. |
| Dynamic or distributed operation | Hybrid selection | Improves recall for varied queries, while requiring evaluation and query tuning. |

### 15. Best Practices and Common Mistakes

- Use exact lookup for known attributes and semantic retrieval for ambiguous phrasing.
- Rank candidate facts by similarity and optionally apply measured quality or freshness signals.
- Apply scoped retrieval and recheck every candidate before use.
- Use threshold and abstention together with evidence verification.
- Keep a typed record key, fact body, provenance, verification state, and supersession fields.
- Keep use authoritative source or abstain visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is semantic memory?** Semantic memory stores reusable facts or preferences rather than a log of individual experiences.
2. **What is the input to the lab?** Query and authorized fact scope supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return fact and provenance. The output schema should let a caller distinguish it from use authoritative source or abstain.
4. **What rule decides the main branch?** Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.
5. **How would you explain the idea with an analogy?** A library directory records the current opening hours. The incident log separately describes an unusual closure on a particular day.

#### Intermediate

1. **What should happen before applying this operation?** Normalize record keys and store an assertion with its provenance and validity.
2. **Which state or observation should the next stage receive?** Filter by tenant, user or collection, policy purpose, and current version before exposing results.
3. **How does the simpler implementation work?** Resolve known attributes with a structured query.
4. **When would you choose the second approach?** Useful for paraphrases, but high similarity can still indicate the wrong fact.
5. **How would you diagnose outdated fact wins?** An obsolete opening time ranks above a replacement. Filter active validity and promote canonical corrections over recency heuristics.

#### Advanced

1. **When is vector retrieval unnecessary?** When the desired field or record key is already known and can be looked up exactly.
2. **What is cosine similarity invariant to?** Positive rescaling of either nonzero vector does not change its direction score.
3. **Why do corpus retrieval and semantic memory overlap?** Both may use retrieval, while semantic memory primarily manages stored interpretations or facts across interactions.
4. **What if equally authoritative sources conflict?** Preserve both with provenance, mark the conflict, and ask for clarification or human verification.
5. **How do you scope an approximate index?** Combine metadata filters or carefully designed partitions with server-side authorization and a post-retrieval check.

#### Scenario-based

1. **The happy path ends before relevant verified fact found can be verified. What do you return?** Verify supporting evidence and resolve contradictory assertions before composing context. Keep the reason visible to callers.
2. **An incident shows near neighbor is wrong. How do you recover?** A high-score candidate addresses a different room. Apply resource metadata and verify claims against provenance.
3. **The request shape is valid but the current release shows embedding version changes. What should you test?** Reindex under a versioned model and query only compatible vectors. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Normalize record keys and store an assertion with its provenance and validity. Use exact lookup for known attributes and semantic retrieval for ambiguous phrasing. Keep the evaluated facts attached to each work item. Filter by tenant, user or collection, policy purpose, and current version before exposing results. Rank candidate facts by similarity and optionally apply measured quality or freshness signals. Verify supporting evidence and resolve contradictory assertions before composing context.
2. **Upgrade the lab for a multi-tenant production deployment.** Keep a typed record key, fact body, provenance, verification state, and supersession fields. Add an embedding column and index in pgvector using a versioned dimension. Filter on authorized tenant and collection, and test approximate recall after filtering. Benchmark exact scoped search before approximate indexes. Their speed and recall vary with workload and metadata filters. Change canonical facts transactionally and propagate an outbox event to update or delete derived vectors and caches. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A semantic store binds assertions to stable keys, scope, source, and validity. Exact retrieval resolves known fields, while a vector index can find loosely matching records. Use exact lookup for known attributes and semantic retrieval for ambiguous phrasing.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Outdated fact wins | Look for An obsolete opening time ranks above a replacement. | Filter active validity and promote canonical corrections over recency heuristics. |
| Intermediate | Reproduce: Near neighbor is wrong | Look for A high-score candidate addresses a different room. | Apply resource metadata and verify claims against provenance. |
| Advanced | Reproduce: Index leakage | Look for Cross-tenant content appears among neighbors. | Apply scoped retrieval and recheck every candidate before use. |
| Debugging | Reproduce: Embedding version changes | Look for Stored vectors no longer match query dimensions. | Reindex under a versioned model and query only compatible vectors. |
| Production | Reproduce: Unsupported confidence | Look for The response asserts truth solely from similarity. | Use threshold and abstention together with evidence verification. |

**Solutions**

1. Build a fixture for this boundary. Filter active validity and promote canonical corrections over recency heuristics. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Apply resource metadata and verify claims against provenance. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Apply scoped retrieval and recheck every candidate before use. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Reindex under a versioned model and query only compatible vectors. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use threshold and abstention together with evidence verification. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Semantic memory stores reusable facts or preferences rather than a log of individual experiences.
- Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.
- What is semantic memory? Semantic memory stores reusable facts or preferences rather than a log of individual experiences.
- What is the input to the lab? Query and authorized fact scope supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return fact and provenance. The output schema should let a caller distinguish it from use authoritative source or abstain.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Normalize record keys and store an assertion with its provenance and validity → Use exact lookup for known attributes and semantic retrieval for ambiguous phrasing → Filter by tenant, user or collection, policy purpose, and current version before exposing results → Rank candidate facts by similarity and optionally apply measured quality or freshness signals → Verify supporting evidence and resolve contradictory assertions before composing context

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is semantic memory?**
   - A. Semantic memory stores reusable facts or preferences rather than a log of individual experiences.
   - B. Query and authorized fact scope supply the facts the workflow evaluates.
   - C. Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.
   - D. Filter by tenant, user or collection, policy purpose, and current version before exposing results.
2. **What is the input to the lab?**
   - A. Resolve known attributes with a structured query.
   - B. Query and authorized fact scope supply the facts the workflow evaluates.
   - C. Return fact and provenance. The output schema should let a caller distinguish it from use authoritative source or abstain.
   - D. A library directory records the current opening hours. The incident log separately describes an unusual closure on a particular day.
3. **What observable outcome indicates the normal path?**
   - A. Normalize record keys and store an assertion with its provenance and validity.
   - B. Useful for paraphrases, but high similarity can still indicate the wrong fact.
   - C. Return fact and provenance. The output schema should let a caller distinguish it from use authoritative source or abstain.
   - D. Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.
4. **What rule decides the main branch?**
   - A. A library directory records the current opening hours. The incident log separately describes an unusual closure on a particular day.
   - B. Filter by tenant, user or collection, policy purpose, and current version before exposing results.
   - C. An obsolete opening time ranks above a replacement. Filter active validity and promote canonical corrections over recency heuristics.
   - D. Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.
5. **How would you explain the idea with an analogy?**
   - A. A library directory records the current opening hours. The incident log separately describes an unusual closure on a particular day.
   - B. Normalize record keys and store an assertion with its provenance and validity.
   - C. Resolve known attributes with a structured query.
   - D. When the desired field or record key is already known and can be looked up exactly.
6. **What should happen before applying this operation?**
   - A. Positive rescaling of either nonzero vector does not change its direction score.
   - B. Normalize record keys and store an assertion with its provenance and validity.
   - C. Filter by tenant, user or collection, policy purpose, and current version before exposing results.
   - D. Useful for paraphrases, but high similarity can still indicate the wrong fact.
7. **Which state or observation should the next stage receive?**
   - A. An obsolete opening time ranks above a replacement. Filter active validity and promote canonical corrections over recency heuristics.
   - B. Both may use retrieval, while semantic memory primarily manages stored interpretations or facts across interactions.
   - C. Filter by tenant, user or collection, policy purpose, and current version before exposing results.
   - D. Resolve known attributes with a structured query.
8. **How does the simpler implementation work?**
   - A. Useful for paraphrases, but high similarity can still indicate the wrong fact.
   - B. When the desired field or record key is already known and can be looked up exactly.
   - C. Preserve both with provenance, mark the conflict, and ask for clarification or human verification.
   - D. Resolve known attributes with a structured query.
9. **When would you choose the second approach?**
   - A. Useful for paraphrases, but high similarity can still indicate the wrong fact.
   - B. An obsolete opening time ranks above a replacement. Filter active validity and promote canonical corrections over recency heuristics.
   - C. Positive rescaling of either nonzero vector does not change its direction score.
   - D. Combine metadata filters or carefully designed partitions with server-side authorization and a post-retrieval check.
10. **How would you diagnose outdated fact wins?**
   - A. Semantic memory stores reusable facts or preferences rather than a log of individual experiences.
   - B. An obsolete opening time ranks above a replacement. Filter active validity and promote canonical corrections over recency heuristics.
   - C. When the desired field or record key is already known and can be looked up exactly.
   - D. Both may use retrieval, while semantic memory primarily manages stored interpretations or facts across interactions.

#### Conceptual questions

1. When is vector retrieval unnecessary?
2. What is cosine similarity invariant to?
3. Why do corpus retrieval and semantic memory overlap?
4. What if equally authoritative sources conflict?
5. How do you scope an approximate index?

#### Scenario-based questions

1. The happy path ends before relevant verified fact found can be verified. What do you return?
2. An incident shows near neighbor is wrong. How do you recover?
3. The request shape is valid but the current release shows embedding version changes. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Semantic memory stores reusable facts or preferences rather than a log of individual experiences.
2. B. Query and authorized fact scope supply the facts the workflow evaluates.
3. C. Return fact and provenance. The output schema should let a caller distinguish it from use authoritative source or abstain.
4. D. Cosine(q, v) = (q · v) / (||q|| × ||v||). A zero vector provides no usable directional similarity. Relatedness is a retrieval signal rather than proof of truth.
5. A. A library directory records the current opening hours. The incident log separately describes an unusual closure on a particular day.
6. B. Normalize record keys and store an assertion with its provenance and validity.
7. C. Filter by tenant, user or collection, policy purpose, and current version before exposing results.
8. D. Resolve known attributes with a structured query.
9. A. Useful for paraphrases, but high similarity can still indicate the wrong fact.
10. B. An obsolete opening time ranks above a replacement. Filter active validity and promote canonical corrections over recency heuristics.

**Conceptual**

1. When the desired field or record key is already known and can be looked up exactly.
2. Positive rescaling of either nonzero vector does not change its direction score.
3. Both may use retrieval, while semantic memory primarily manages stored interpretations or facts across interactions.
4. Preserve both with provenance, mark the conflict, and ask for clarification or human verification.
5. Combine metadata filters or carefully designed partitions with server-side authorization and a post-retrieval check.

**Scenario-based**

1. Verify supporting evidence and resolve contradictory assertions before composing context. Keep the reason visible to callers.
2. A high-score candidate addresses a different room. Apply resource metadata and verify claims against provenance.
3. Reindex under a versioned model and query only compatible vectors. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review scoped record retrieval and memory persistence. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Inspect store adapters and workflow examples. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).
- Compare exact distance queries with approximate indexes and metadata filtering. [pgvector](https://github.com/pgvector/pgvector).
- Review the original approach to retrieving external evidence. [RAG paper](https://arxiv.org/abs/2005.11401).

---

## 4.5 Memory Summarization

### 1. Introduction

Memory summarization compresses earlier context into a smaller representation for future use.

A rolling compactor produces a versioned summary of a stable prefix, carries critical state and provenance separately, and selects a verbatim recent tail.

**Analogy.** A meeting secretary writes decisions and action items while keeping the latest discussion available verbatim.

> 💡 **In Hinglish**
> Purani baat ko compact karo, lekin decisions, pending items aur source IDs preserve karo.

### 2. Why Is It Required?

Sending the full conversation at every turn increases cost and can crowd out the user's latest request. Free-form summaries can also lose negative facts, change dates, or silently drop commitments. A safer representation uses structured slots for critical facts, a processed-through cursor, and source references to rehydrate details.

### 3. Prerequisites

- Review Semantic Memory and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **compact eligible prefix with provenance** step needs.

### 4. Internal Working

1. Choose a compaction trigger from context budget or history length and freeze the input prefix.
2. Extract structured facts, decisions, and unresolved obligations with event references.
3. Merge against the previous summary using an ordered cursor and version-aware conflict policy.
4. Check retained invariants, preserve a recent verbatim tail, and commit summary version atomically.
5. On failed validation or concurrent updates, keep the prior version and retry against an authorized snapshot.

**Calculation or invariant.** Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Versioned history and previous summary] --> B[Compact eligible prefix with provenance]
    B --> C{Required state preserved?}
    C -->|Yes| D[Save summary and recent tail]
    C -->|No| E[Keep prior summary and recover]
```

The first node receives **versioned history and previous summary**. The **compact eligible prefix with provenance** step evaluates the state and selects a branch. Consumers can distinguish **save summary and recent tail** from **keep prior summary and recover** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Extractive summary | Select authoritative original text or structured events. | Traceable and stable, but may compress less than abstraction. |
| Abstractive summary | Condense conversation into new language under a schema and validation rules. | Handles narrative well but can hallucinate or drop conditions. |
| Hybrid checkpoint | Combine structured facts, source-linked summary, and recent verbatim turns. | Preserves operational constraints with extra state and maintenance. |

### 7. Real-World Example

A fictional workshop records a change from slide format to bullet format before two newer messages. The compactor applies the old prefix in order and retains two recent turns verbatim. A resolved action is removed from open work while its event history remains separately available under retention policy.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `memory_summarization.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    events = payload["events"]
    tail_size = payload["tail_size"]
    if not isinstance(tail_size, int) or tail_size < 0:
        raise ValueError("tail_size must be nonnegative")
    ids = [item["id"] for item in events]
    if ids != sorted(set(ids)):
        raise ValueError("event IDs must be unique and ordered")
    previous = payload["summary"]
    facts = dict(previous["facts"])
    open_items = dict(previous["open"])
    cursor = previous["through"]
    pending = [item for item in events if item["id"] > cursor]
    cutoff = max(0, len(pending) - tail_size)
    for event in pending[:cutoff]:
        kind = event["kind"]
        if kind == "fact":
            facts[event["key"]] = {"value": event["value"], "event": event["id"]}
        elif kind == "open":
            open_items[event["key"]] = event["id"]
        elif kind == "close":
            open_items.pop(event["key"], None)
        cursor = event["id"]
    return {"summary": {"through": cursor, "facts": facts, "open": open_items},
            "recent_ids": [item["id"] for item in pending[cutoff:]]}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `memory_summarization.json`.

```json
{
  "summary": {
    "through": 1,
    "facts": {
      "format": {
        "value": "slides",
        "event": 1
      }
    },
    "open": {}
  },
  "tail_size": 2,
  "events": [
    {
      "id": 2,
      "kind": "fact",
      "key": "format",
      "value": "bullets"
    },
    {
      "id": 3,
      "kind": "open",
      "key": "check-source"
    },
    {
      "id": 4,
      "kind": "close",
      "key": "check-source"
    },
    {
      "id": 5,
      "kind": "message"
    },
    {
      "id": 6,
      "kind": "message"
    }
  ]
}
```

```powershell
Get-Content -Raw memory_summarization.json | .\.venv\Scripts\python.exe memory_summarization.py
```

Expected result:

```json
{
  "summary": {
    "through": 4,
    "facts": {
      "format": {
        "value": "bullets",
        "event": 2
      }
    },
    "open": {}
  },
  "recent_ids": [
    5,
    6
  ]
}
```

Starting after event 1, collapse the first three pending events and advance the cursor through event 4. The newer format replaces the prior version, and the close event removes the open item. Events 5 and 6 remain verbatim candidates. The lab uses structured events rather than an unvalidated text generator.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `memory_summarization_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from memory_summarization import run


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
Get-Content -Raw memory_summarization.json | .\.venv\Scripts\python.exe memory_summarization_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Storage | Keep a versioned summary record with through-event pointer, schema version, and provenance. Store the transcript under its own retention approval. |
| Execution | Use a background compactor when possible and commit updates against the expected prior summary. |
| Validation | Compare deadlines, preferences, identities, and unresolved work against source events before deployment. |
| Metrics | Track compression ratio, missing facts, rejected summaries, and token use per successful run. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Starting after event 1, collapse the first three pending events and advance the cursor through event 4.
2. The newer format replaces the prior version, and the close event removes the open item.
3. Events 5 and 6 remain verbatim candidates.
4. The lab uses structured events rather than an unvalidated text generator.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Lost pending item | A summary declares no work even though a tool result is pending. | Keep actionable fields structured and assert they survive compaction. |
| Duplicate delta | Reprocessing a prefix repeats an action item. | Apply a stable cursor and idempotent merge. |
| Stale summary write | An old compactor overwrites a newer snapshot. | Use compare-and-set on summary version and reconcile input cursor. |
| Unsupported abstraction | A summary invents a commitment or date. | Require source references and validate important claims. |
| Cross-boundary trim | Tool-call and result are split between summary and tail. | Trim coherent turn groups and preserve structured tool state. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A rolling compactor produces a versioned summary of a stable prefix, carries critical state and provenance separately, and selects a verbatim recent tail. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Traceable and stable, but may compress less than abstraction. **Security and maintainability.** Keep a versioned summary record with through-event pointer, schema version, and provenance. Store the transcript under its own retention approval. As the workflow scales, compare this design with hybrid checkpoint using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Extractive summary | Traceable and stable, but may compress less than abstraction. |
| Dynamic or distributed operation | Hybrid checkpoint | Preserves operational constraints with extra state and maintenance. |

### 15. Best Practices and Common Mistakes

- Extract structured facts, decisions, and unresolved obligations with event references.
- Check retained invariants, preserve a recent verbatim tail, and commit summary version atomically.
- Use compare-and-set on summary version and reconcile input cursor.
- Trim coherent turn groups and preserve structured tool state.
- Keep a versioned summary record with through-event pointer, schema version, and provenance. Store the transcript under its own retention approval.
- Keep keep prior summary and recover visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is memory summarization?** Memory summarization compresses earlier context into a smaller representation for future use.
2. **What is the input to the lab?** Versioned history and previous summary supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Save summary and recent tail. The output schema should let a caller distinguish it from keep prior summary and recover.
4. **What rule decides the main branch?** Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.
5. **How would you explain the idea with an analogy?** A meeting secretary writes decisions and action items while keeping the latest discussion available verbatim.

#### Intermediate

1. **What should happen before applying this operation?** Choose a compaction trigger from context budget or history length and freeze the input prefix.
2. **Which state or observation should the next stage receive?** Merge against the previous summary using an ordered cursor and version-aware conflict policy.
3. **How does the simpler implementation work?** Select authoritative original text or structured events.
4. **When would you choose the second approach?** Handles narrative well but can hallucinate or drop conditions.
5. **How would you diagnose lost pending item?** A summary declares no work even though a tool result is pending. Keep actionable fields structured and assert they survive compaction.

#### Advanced

1. **How does summarization differ from deletion?** A summary creates derived context; deletion removes source and related derived copies according to policy.
2. **Why preserve a verbatim tail?** Recent wording and unresolved references can matter for the next turn.
3. **What is a compaction cursor?** The latest source event included in the immutable summarized prefix.
4. **How do you evaluate factual preservation?** Compare critical structured fields and source references against gold reader judgments or deterministic evidence.
5. **What should happen when a source fact is corrected?** Rebuild or revise affected derived summaries and invalidate stale cached context.

#### Scenario-based

1. **The happy path ends before required state preserved can be verified. What do you return?** On failed validation or concurrent updates, keep the prior version and retry against an authorized snapshot. Keep the reason visible to callers.
2. **An incident shows duplicate delta. How do you recover?** Reprocessing a prefix repeats an action item. Apply a stable cursor and idempotent merge.
3. **The request shape is valid but the current release shows unsupported abstraction. What should you test?** Require source references and validate important claims. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Choose a compaction trigger from context budget or history length and freeze the input prefix. Extract structured facts, decisions, and unresolved obligations with event references. Keep the evaluated facts attached to each work item. Merge against the previous summary using an ordered cursor and version-aware conflict policy. Check retained invariants, preserve a recent verbatim tail, and commit summary version atomically. On failed validation or concurrent updates, keep the prior version and retry against an authorized snapshot.
2. **Upgrade the lab for a multi-tenant production deployment.** Keep a versioned summary record with through-event pointer, schema version, and provenance. Store the transcript under its own retention approval. Use a background compactor when possible and commit updates against the expected prior summary. Compare deadlines, preferences, identities, and unresolved work against source events before deployment. Track compression ratio, missing facts, rejected summaries, and token use per successful run. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A rolling compactor produces a versioned summary of a stable prefix, carries critical state and provenance separately, and selects a verbatim recent tail. Extract structured facts, decisions, and unresolved obligations with event references.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Lost pending item | Look for A summary declares no work even though a tool result is pending. | Keep actionable fields structured and assert they survive compaction. |
| Intermediate | Reproduce: Duplicate delta | Look for Reprocessing a prefix repeats an action item. | Apply a stable cursor and idempotent merge. |
| Advanced | Reproduce: Stale summary write | Look for An old compactor overwrites a newer snapshot. | Use compare-and-set on summary version and reconcile input cursor. |
| Debugging | Reproduce: Unsupported abstraction | Look for A summary invents a commitment or date. | Require source references and validate important claims. |
| Production | Reproduce: Cross-boundary trim | Look for Tool-call and result are split between summary and tail. | Trim coherent turn groups and preserve structured tool state. |

**Solutions**

1. Build a fixture for this boundary. Keep actionable fields structured and assert they survive compaction. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Apply a stable cursor and idempotent merge. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use compare-and-set on summary version and reconcile input cursor. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Require source references and validate important claims. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Trim coherent turn groups and preserve structured tool state. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Memory summarization compresses earlier context into a smaller representation for future use.
- Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.
- What is memory summarization? Memory summarization compresses earlier context into a smaller representation for future use.
- What is the input to the lab? Versioned history and previous summary supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Save summary and recent tail. The output schema should let a caller distinguish it from keep prior summary and recover.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Choose a compaction trigger from context budget or history length and freeze the input prefix → Extract structured facts, decisions, and unresolved obligations with event references → Merge against the previous summary using an ordered cursor and version-aware conflict policy → Check retained invariants, preserve a recent verbatim tail, and commit summary version atomically → On failed validation or concurrent updates, keep the prior version and retry against an authorized snapshot

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is memory summarization?**
   - A. Memory summarization compresses earlier context into a smaller representation for future use.
   - B. Versioned history and previous summary supply the facts the workflow evaluates.
   - C. Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.
   - D. Merge against the previous summary using an ordered cursor and version-aware conflict policy.
2. **What is the input to the lab?**
   - A. Select authoritative original text or structured events.
   - B. Versioned history and previous summary supply the facts the workflow evaluates.
   - C. Save summary and recent tail. The output schema should let a caller distinguish it from keep prior summary and recover.
   - D. A meeting secretary writes decisions and action items while keeping the latest discussion available verbatim.
3. **What observable outcome indicates the normal path?**
   - A. Choose a compaction trigger from context budget or history length and freeze the input prefix.
   - B. Handles narrative well but can hallucinate or drop conditions.
   - C. Save summary and recent tail. The output schema should let a caller distinguish it from keep prior summary and recover.
   - D. Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.
4. **What rule decides the main branch?**
   - A. A meeting secretary writes decisions and action items while keeping the latest discussion available verbatim.
   - B. Merge against the previous summary using an ordered cursor and version-aware conflict policy.
   - C. A summary declares no work even though a tool result is pending. Keep actionable fields structured and assert they survive compaction.
   - D. Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.
5. **How would you explain the idea with an analogy?**
   - A. A meeting secretary writes decisions and action items while keeping the latest discussion available verbatim.
   - B. Choose a compaction trigger from context budget or history length and freeze the input prefix.
   - C. Select authoritative original text or structured events.
   - D. A summary creates derived context; deletion removes source and related derived copies according to policy.
6. **What should happen before applying this operation?**
   - A. Recent wording and unresolved references can matter for the next turn.
   - B. Choose a compaction trigger from context budget or history length and freeze the input prefix.
   - C. Merge against the previous summary using an ordered cursor and version-aware conflict policy.
   - D. Handles narrative well but can hallucinate or drop conditions.
7. **Which state or observation should the next stage receive?**
   - A. A summary declares no work even though a tool result is pending. Keep actionable fields structured and assert they survive compaction.
   - B. The latest source event included in the immutable summarized prefix.
   - C. Merge against the previous summary using an ordered cursor and version-aware conflict policy.
   - D. Select authoritative original text or structured events.
8. **How does the simpler implementation work?**
   - A. Handles narrative well but can hallucinate or drop conditions.
   - B. A summary creates derived context; deletion removes source and related derived copies according to policy.
   - C. Compare critical structured fields and source references against gold reader judgments or deterministic evidence.
   - D. Select authoritative original text or structured events.
9. **When would you choose the second approach?**
   - A. Handles narrative well but can hallucinate or drop conditions.
   - B. A summary declares no work even though a tool result is pending. Keep actionable fields structured and assert they survive compaction.
   - C. Recent wording and unresolved references can matter for the next turn.
   - D. Rebuild or revise affected derived summaries and invalidate stale cached context.
10. **How would you diagnose lost pending item?**
   - A. Memory summarization compresses earlier context into a smaller representation for future use.
   - B. A summary declares no work even though a tool result is pending. Keep actionable fields structured and assert they survive compaction.
   - C. A summary creates derived context; deletion removes source and related derived copies according to policy.
   - D. The latest source event included in the immutable summarized prefix.

#### Conceptual questions

1. How does summarization differ from deletion?
2. Why preserve a verbatim tail?
3. What is a compaction cursor?
4. How do you evaluate factual preservation?
5. What should happen when a source fact is corrected?

#### Scenario-based questions

1. The happy path ends before required state preserved can be verified. What do you return?
2. An incident shows duplicate delta. How do you recover?
3. The request shape is valid but the current release shows unsupported abstraction. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Memory summarization compresses earlier context into a smaller representation for future use.
2. B. Versioned history and previous summary supply the facts the workflow evaluates.
3. C. Save summary and recent tail. The output schema should let a caller distinguish it from keep prior summary and recover.
4. D. Use a high-water mark c: merge only events with id > c in the frozen prefix, then advance c once from the same snapshot. Keep tokens for fixed instructions, selected context, recent turns, and output.
5. A. A meeting secretary writes decisions and action items while keeping the latest discussion available verbatim.
6. B. Choose a compaction trigger from context budget or history length and freeze the input prefix.
7. C. Merge against the previous summary using an ordered cursor and version-aware conflict policy.
8. D. Select authoritative original text or structured events.
9. A. Handles narrative well but can hallucinate or drop conditions.
10. B. A summary declares no work even though a tool result is pending. Keep actionable fields structured and assert they survive compaction.

**Conceptual**

1. A summary creates derived context; deletion removes source and related derived copies according to policy.
2. Recent wording and unresolved references can matter for the next turn.
3. The latest source event included in the immutable summarized prefix.
4. Compare critical structured fields and source references against gold reader judgments or deterministic evidence.
5. Rebuild or revise affected derived summaries and invalidate stale cached context.

**Scenario-based**

1. On failed validation or concurrent updates, keep the prior version and retry against an authorized snapshot. Keep the reason visible to callers.
2. Reprocessing a prefix repeats an action item. Apply a stable cursor and idempotent merge.
3. Require source references and validate important claims. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review scoped record retrieval and memory persistence. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Inspect store adapters and workflow examples. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).
- Compare trimming and summarization strategies for long threads. [LangGraph summarize message history](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Study how a system can move context between limited and durable storage tiers. [MemGPT paper](https://arxiv.org/abs/2310.08560).

---

## 4.6 Forgetting Mechanisms

### 1. Introduction

Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.

A retention policy defines read eligibility, physical deletion, revocation propagation, and how caches, embeddings, and derived summaries are invalidated.

**Analogy.** A short-term locker code expires at closing, and staff also remove its entry from the access register.

> 💡 **In Hinglish**
> Read se memory hataana aur storage se delete karna alag operations hain. Dono ka lifecycle define karo.

### 2. Why Is It Required?

Keeping every preference forever increases the chance of stale recommendations and unnecessary data retention. A temporary instruction can leak into a later workflow through a cache even after the original expires. Design a hard read-eligibility check and an auditable cleanup process with a clear deadline and scope.

### 3. Prerequisites

- Review Memory Summarization and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **check expiry and revocation** step needs.

### 4. Internal Working

1. Classify data purpose and record the retention rule, clock, and governing policy version.
2. Evaluate expiry and revocation at the source of truth on each eligible read.
3. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
4. Process physical deletion with an idempotent, observable workflow while respecting applicable hold policy.
5. Verify accesses remain suppressed during cleanup and model backups and restore procedures explicitly.

**Calculation or invariant.** For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Read time and retention policy] --> B[Check expiry and revocation]
    B --> C{Record still eligible?}
    C -->|Yes| D[Serve authorized memory]
    C -->|No| E[Suppress and schedule cleanup]
```

The first node receives **read time and retention policy**. The **check expiry and revocation** step evaluates the state and selects a branch. Consumers can distinguish **serve authorized memory** from **suppress and schedule cleanup** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Absolute expiry | Store an expires_at timestamp and exclude records at or beyond it. | Predictable retention. Background physical cleanup still needs measurement. |
| Sliding expiry | Refresh idle lifetime when authorized activity occurs. | Useful for session cache. Can retain active data too long without an absolute cap. |
| Explicit deletion | Remove or tombstone an identified record and propagate a deletion event. | Necessary for revocation and corrections. Requires tracking copies and replays. |

### 7. Real-World Example

A fictional stationery assistant stores a one-week color preference, an active note, and a revoked preference. At exactly the expired record's deadline, the lab suppresses it and labels it for deletion. The revoked preference is also suppressed.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `forgetting_mechanisms.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    now = payload["now"]
    scope = payload["fixture_scope"]
    visible, cleanup = [], []
    for row in payload["records"]:
        if row["scope"] != scope:
            continue
        expiry = row.get("expires")
        if row.get("revoked", False):
            cleanup.append({"id": row["id"], "reason": "revoked"})
        elif expiry is not None and now >= expiry:
            cleanup.append({"id": row["id"], "reason": "expired"})
        else:
            visible.append(row["id"])
    return {"visible": sorted(visible), "cleanup": sorted(cleanup, key=lambda row: row["id"])}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `forgetting_mechanisms.json`.

```json
{
  "now": 10,
  "fixture_scope": "A",
  "records": [
    {
      "id": "expired",
      "scope": "A",
      "expires": 10
    },
    {
      "id": "live",
      "scope": "A",
      "expires": 12
    },
    {
      "id": "revoked",
      "scope": "A",
      "revoked": true
    },
    {
      "id": "other",
      "scope": "B",
      "expires": 1
    }
  ]
}
```

```powershell
Get-Content -Raw forgetting_mechanisms.json | .\.venv\Scripts\python.exe forgetting_mechanisms.py
```

Expected result:

```json
{
  "visible": [
    "live"
  ],
  "cleanup": [
    {
      "id": "expired",
      "reason": "expired"
    },
    {
      "id": "revoked",
      "reason": "revoked"
    }
  ]
}
```

The read view filters to fixture scope A and classifies explicit revocations before expiry. The record with expires equal to now is suppressed. Cleanup contains eligible operation identifiers and reasons, keeping the decision distinct from physical deletion.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` as the store adapter. Save as `forgetting_mechanisms_graph.py` beside the fixture. In this lab, policy decisions are deterministic and `InMemoryStore.delete` demonstrates the cleanup effect. An actual distributed cleanup job needs a durable transaction, invalidation events, and replay checks. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys

from langgraph.store.memory import InMemoryStore

from forgetting_mechanisms import run


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    store = InMemoryStore()
    for row in payload["records"]:
        store.put((row["scope"], "facts"), row["id"], row)

    disposition = run(payload)
    scope = (payload["fixture_scope"], "facts")
    for action in disposition["cleanup"]:
        store.delete(scope, action["id"])
        assert store.get(scope, action["id"]) is None
    print(json.dumps(disposition, indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw forgetting_mechanisms.json | .\.venv\Scripts\python.exe forgetting_mechanisms_graph.py
```

The expected result matches Section 8. The lab uses snapshot-based fictional inputs. Production cleanup must avoid deleting a new replacement at the same key by verifying the current version in the authoritative transaction.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Redis | Use SET key value EX seconds for an expiring entry with an atomic TTL. Check Redis overwrite semantics and keep sensitive access bound to canonical policy. |
| PostgreSQL | Index expires_at for batched cleanup and enforce expiry on authorized reads. Commit deletes or revocations with outbox messages. |
| Derived memory | Maintain links from source records to summaries and vectors so a deletion can invalidate the right copies. |
| Audit | Track deletion initiation and completion by scope with limited metadata. Document backup retention and verify restored data before use. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The read view filters to fixture scope A and classifies explicit revocations before expiry.
2. The record with expires equal to now is suppressed.
3. Cleanup contains eligible operation identifiers and reasons, keeping the decision distinct from physical deletion.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Off-by-one expiry | A record is served exactly at its deadline. | Use one explicit inclusive expiry boundary with an injected clock. |
| Cache resurrection | A deleted value is served from Redis. | Invalidate with a versioned deletion event and check canonical eligibility on sensitive reads. |
| Sliding lifetime drift | Frequent reads retain a transient preference indefinitely. | Enforce an absolute upper bound as well as idle expiry. |
| Index copy remains | A vector search surfaces a removed fact. | Filter by live canonical records and propagate idempotent index deletes. |
| Restore reintroduces deleted memory | A backup restore makes old records visible again. | Reapply deletion markers or the replay ledger before reopening traffic and test recovery. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A retention policy defines read eligibility, physical deletion, revocation propagation, and how caches, embeddings, and derived summaries are invalidated. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Predictable retention. Background physical cleanup still needs measurement. **Security and maintainability.** Use SET key value EX seconds for an expiring entry with an atomic TTL. Check Redis overwrite semantics and keep sensitive access bound to canonical policy. As the workflow scales, compare this design with explicit deletion using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Absolute expiry | Predictable retention. Background physical cleanup still needs measurement. |
| Dynamic or distributed operation | Explicit deletion | Necessary for revocation and corrections. Requires tracking copies and replays. |

### 15. Best Practices and Common Mistakes

- Evaluate expiry and revocation at the source of truth on each eligible read.
- Process physical deletion with an idempotent, observable workflow while respecting applicable hold policy.
- Enforce an absolute upper bound as well as idle expiry.
- Reapply deletion markers or the replay ledger before reopening traffic and test recovery.
- Use SET key value EX seconds for an expiring entry with an atomic TTL. Check Redis overwrite semantics and keep sensitive access bound to canonical policy.
- Keep suppress and schedule cleanup visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is forgetting mechanisms?** Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.
2. **What is the input to the lab?** Read time and retention policy supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Serve authorized memory. The output schema should let a caller distinguish it from suppress and schedule cleanup.
4. **What rule decides the main branch?** For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.
5. **How would you explain the idea with an analogy?** A short-term locker code expires at closing, and staff also remove its entry from the access register.

#### Intermediate

1. **What should happen before applying this operation?** Classify data purpose and record the retention rule, clock, and governing policy version.
2. **Which state or observation should the next stage receive?** Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
3. **How does the simpler implementation work?** Store an expires_at timestamp and exclude records at or beyond it.
4. **When would you choose the second approach?** Useful for session cache. Can retain active data too long without an absolute cap.
5. **How would you diagnose off-by-one expiry?** A record is served exactly at its deadline. Use one explicit inclusive expiry boundary with an injected clock.

#### Advanced

1. **How does TTL differ from immediate deletion?** Time to live makes data ineligible after a threshold, while physical removal can follow separately.
2. **Why filter on read even with a cleanup job?** Cleanup can lag, which would otherwise make expired records visible.
3. **When should a tombstone remain?** When downstream consumers or restores need bounded evidence that a record was removed.
4. **How can backups affect forgetting?** A restore can recreate historical data unless cleanup records are reapplied before serving.
5. **What should a user-facing deletion summary avoid?** Repeating the deleted content or claiming removal across copies before the documented process completes.

#### Scenario-based

1. **The happy path ends before record still eligible can be verified. What do you return?** Verify accesses remain suppressed during cleanup and model backups and restore procedures explicitly. Keep the reason visible to callers.
2. **An incident shows cache resurrection. How do you recover?** A deleted value is served from Redis. Invalidate with a versioned deletion event and check canonical eligibility on sensitive reads.
3. **The request shape is valid but the current release shows index copy remains. What should you test?** Filter by live canonical records and propagate idempotent index deletes. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Classify data purpose and record the retention rule, clock, and governing policy version. Evaluate expiry and revocation at the source of truth on each eligible read. Keep the evaluated facts attached to each work item. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors. Process physical deletion with an idempotent, observable workflow while respecting applicable hold policy. Verify accesses remain suppressed during cleanup and model backups and restore procedures explicitly.
2. **Upgrade the lab for a multi-tenant production deployment.** Use SET key value EX seconds for an expiring entry with an atomic TTL. Check Redis overwrite semantics and keep sensitive access bound to canonical policy. Index expires_at for batched cleanup and enforce expiry on authorized reads. Commit deletes or revocations with outbox messages. Maintain links from source records to summaries and vectors so a deletion can invalidate the right copies. Track deletion initiation and completion by scope with limited metadata. Document backup retention and verify restored data before use. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A retention policy defines read eligibility, physical deletion, revocation propagation, and how caches, embeddings, and derived summaries are invalidated. Evaluate expiry and revocation at the source of truth on each eligible read.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Off-by-one expiry | Look for A record is served exactly at its deadline. | Use one explicit inclusive expiry boundary with an injected clock. |
| Intermediate | Reproduce: Cache resurrection | Look for A deleted value is served from Redis. | Invalidate with a versioned deletion event and check canonical eligibility on sensitive reads. |
| Advanced | Reproduce: Sliding lifetime drift | Look for Frequent reads retain a transient preference indefinitely. | Enforce an absolute upper bound as well as idle expiry. |
| Debugging | Reproduce: Index copy remains | Look for A vector search surfaces a removed fact. | Filter by live canonical records and propagate idempotent index deletes. |
| Production | Reproduce: Restore reintroduces deleted memory | Look for A backup restore makes old records visible again. | Reapply deletion markers or the replay ledger before reopening traffic and test recovery. |

**Solutions**

1. Build a fixture for this boundary. Use one explicit inclusive expiry boundary with an injected clock. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Invalidate with a versioned deletion event and check canonical eligibility on sensitive reads. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Enforce an absolute upper bound as well as idle expiry. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Filter by live canonical records and propagate idempotent index deletes. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Reapply deletion markers or the replay ledger before reopening traffic and test recovery. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.
- For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.
- What is forgetting mechanisms? Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.
- What is the input to the lab? Read time and retention policy supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Serve authorized memory. The output schema should let a caller distinguish it from suppress and schedule cleanup.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Classify data purpose and record the retention rule, clock, and governing policy version → Evaluate expiry and revocation at the source of truth on each eligible read → Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors → Process physical deletion with an idempotent, observable workflow while respecting applicable hold policy → Verify accesses remain suppressed during cleanup and model backups and restore procedures explicitly

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is forgetting mechanisms?**
   - A. Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.
   - B. Read time and retention policy supply the facts the workflow evaluates.
   - C. For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.
   - D. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
2. **What is the input to the lab?**
   - A. Store an expires_at timestamp and exclude records at or beyond it.
   - B. Read time and retention policy supply the facts the workflow evaluates.
   - C. Serve authorized memory. The output schema should let a caller distinguish it from suppress and schedule cleanup.
   - D. A short-term locker code expires at closing, and staff also remove its entry from the access register.
3. **What observable outcome indicates the normal path?**
   - A. Classify data purpose and record the retention rule, clock, and governing policy version.
   - B. Useful for session cache. Can retain active data too long without an absolute cap.
   - C. Serve authorized memory. The output schema should let a caller distinguish it from suppress and schedule cleanup.
   - D. For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.
4. **What rule decides the main branch?**
   - A. A short-term locker code expires at closing, and staff also remove its entry from the access register.
   - B. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
   - C. A record is served exactly at its deadline. Use one explicit inclusive expiry boundary with an injected clock.
   - D. For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.
5. **How would you explain the idea with an analogy?**
   - A. A short-term locker code expires at closing, and staff also remove its entry from the access register.
   - B. Classify data purpose and record the retention rule, clock, and governing policy version.
   - C. Store an expires_at timestamp and exclude records at or beyond it.
   - D. Time to live makes data ineligible after a threshold, while physical removal can follow separately.
6. **What should happen before applying this operation?**
   - A. Cleanup can lag, which would otherwise make expired records visible.
   - B. Classify data purpose and record the retention rule, clock, and governing policy version.
   - C. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
   - D. Useful for session cache. Can retain active data too long without an absolute cap.
7. **Which state or observation should the next stage receive?**
   - A. A record is served exactly at its deadline. Use one explicit inclusive expiry boundary with an injected clock.
   - B. When downstream consumers or restores need bounded evidence that a record was removed.
   - C. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
   - D. Store an expires_at timestamp and exclude records at or beyond it.
8. **How does the simpler implementation work?**
   - A. Useful for session cache. Can retain active data too long without an absolute cap.
   - B. Time to live makes data ineligible after a threshold, while physical removal can follow separately.
   - C. A restore can recreate historical data unless cleanup records are reapplied before serving.
   - D. Store an expires_at timestamp and exclude records at or beyond it.
9. **When would you choose the second approach?**
   - A. Useful for session cache. Can retain active data too long without an absolute cap.
   - B. A record is served exactly at its deadline. Use one explicit inclusive expiry boundary with an injected clock.
   - C. Cleanup can lag, which would otherwise make expired records visible.
   - D. Repeating the deleted content or claiming removal across copies before the documented process completes.
10. **How would you diagnose off-by-one expiry?**
   - A. Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.
   - B. A record is served exactly at its deadline. Use one explicit inclusive expiry boundary with an injected clock.
   - C. Time to live makes data ineligible after a threshold, while physical removal can follow separately.
   - D. When downstream consumers or restores need bounded evidence that a record was removed.

#### Conceptual questions

1. How does TTL differ from immediate deletion?
2. Why filter on read even with a cleanup job?
3. When should a tombstone remain?
4. How can backups affect forgetting?
5. What should a user-facing deletion summary avoid?

#### Scenario-based questions

1. The happy path ends before record still eligible can be verified. What do you return?
2. An incident shows cache resurrection. How do you recover?
3. The request shape is valid but the current release shows index copy remains. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Forgetting mechanisms suppress or remove memory when it expires, is revoked, or loses its purpose.
2. B. Read time and retention policy supply the facts the workflow evaluates.
3. C. Serve authorized memory. The output schema should let a caller distinguish it from suppress and schedule cleanup.
4. D. For a valid absolute expiry E, visible if now < E and the record is not revoked. Never refresh a temporary cache past the canonical area's absolute deadline.
5. A. A short-term locker code expires at closing, and staff also remove its entry from the access register.
6. B. Classify data purpose and record the retention rule, clock, and governing policy version.
7. C. Invalidate scoped cache entries, derived summaries, search vectors, and downstream mirrors.
8. D. Store an expires_at timestamp and exclude records at or beyond it.
9. A. Useful for session cache. Can retain active data too long without an absolute cap.
10. B. A record is served exactly at its deadline. Use one explicit inclusive expiry boundary with an injected clock.

**Conceptual**

1. Time to live makes data ineligible after a threshold, while physical removal can follow separately.
2. Cleanup can lag, which would otherwise make expired records visible.
3. When downstream consumers or restores need bounded evidence that a record was removed.
4. A restore can recreate historical data unless cleanup records are reapplied before serving.
5. Repeating the deleted content or claiming removal across copies before the documented process completes.

**Scenario-based**

1. Verify accesses remain suppressed during cleanup and model backups and restore procedures explicitly. Keep the reason visible to callers.
2. A deleted value is served from Redis. Invalidate with a versioned deletion event and check canonical eligibility on sensitive reads.
3. Filter by live canonical records and propagate idempotent index deletes. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review scoped record retrieval and memory persistence. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Inspect store adapters and workflow examples. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).
- Read time-to-live behavior and interactions with overwrites. [Redis EXPIRE](https://redis.io/docs/latest/commands/expire/).
- Learn atomic value-plus-expiry options. [Redis SET](https://redis.io/docs/latest/commands/set/).
- Review delete predicates and returned identifiers. [PostgreSQL DELETE](https://www.postgresql.org/docs/current/sql-delete.html).

---

## 4.7 User Profiles

### 1. Introduction

A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.

A profile uses typed fields, scoped identity, consent or approved purpose, provenance, and precedence rules to resolve explicit, inferred, default, and session-only values.

**Analogy.** A music venue records a patron's preferred notification channel. A request to send today's reminder elsewhere does not update the saved setting.

> 💡 **In Hinglish**
> User profile mein sirf allowed preferences rakho. Is turn ke override ko permanent setting mat samjho.

### 2. Why Is It Required?

A reader says “Use paragraphs for this answer” after choosing bullet summaries for normal use. Saving this override without consent contradicts their long-term preference. Inference can also be stale or sensitive. Model outputs need to be separated from durable write authority, and configuration must respect safety and product policy.

### 3. Prerequisites

- Review Forgetting Mechanisms and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **resolve field precedence** step needs.

### 4. Internal Working

1. Define allowed fields, accepted values, permitted purpose, and who can update each field.
2. Resolve authenticated subject and tenant before reading persistent profile data.
3. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
4. Treat inferred signals as provisional unless the application explicitly supports them with lower precedence and lifecycle controls.
5. Show or export profile fields where appropriate and accept targeted corrections, withdrawal, and deletion independently of profile reads.

**Calculation or invariant.** For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Authorized user and current request] --> B[Resolve field precedence]
    B --> C{Usable preference found?}
    C -->|Yes| D[Apply selected value with source]
    C -->|No| E[Use default or clarify]
```

The first node receives **authorized user and current request**. The **resolve field precedence** step evaluates the state and selects a branch. Consumers can distinguish **apply selected value with source** from **use default or clarify** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Explicit settings | A user writes an approved typed preference through an authenticated preference endpoint. | Easy to explain and correct, with some interaction friction. |
| Session override | Apply a temporary value only within request or thread scope. | Useful for changing needs, but requires explicit state lifetime. |
| Inferred personalization | Propose a reversible suggestion based on eligible signals and review. | Reduces repeated setup when accurate, but risks unwanted or incorrect personalization. |

### 7. Real-World Example

A fictional reading app stores reader-1's approved format as bullets. The current request asks for paragraphs. The effective response uses paragraphs, the next request without an override returns to bullets, and a different reader receives the default unless they have their own valid setting.

Apply the same separation of scope, provenance, and storage lifetime to other workflows. A source record can be authoritative for a specific task without being appropriate to reuse as user memory.

### 8. Implementation From Scratch

💻 Save as `user_profiles.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
FORMATS = {"bullets", "paragraphs", "outline"}
DEFAULT_FORMAT = "bullets"


def run(payload):
    request = payload["request"]
    override = request.get("format_override")
    if override is not None:
        if override not in FORMATS:
            return {"status": "invalid_override"}
        return {"status": "ok", "format": override, "source": "current_request"}

    eligible = [
        item for item in payload["settings"]
        if item["tenant"] == request["tenant"]
        and item["subject"] == request["subject"]
        and item["confirmed"]
    ]
    current = max(eligible, key=lambda item: (item["version"], item["source"]), default=None)
    if current is None or current.get("revoked", False):
        return {"status": "ok", "format": DEFAULT_FORMAT, "source": "default"}
    expires = current.get("expires")
    if (expires is not None and expires <= request["now"]) or current["format"] not in FORMATS:
        return {"status": "ok", "format": DEFAULT_FORMAT, "source": "default"}
    return {"status": "ok", "format": current["format"], "source": current["source"]}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `user_profiles.json`.

```json
{
  "request": {
    "tenant": "fictional-reading-room",
    "subject": "reader-1",
    "now": 10,
    "format_override": "paragraphs"
  },
  "settings": [
    {
      "tenant": "fictional-reading-room",
      "subject": "reader-1",
      "format": "bullets",
      "confirmed": true,
      "version": 1,
      "source": "settings-1"
    },
    {
      "tenant": "fictional-reading-room",
      "subject": "reader-1",
      "format": "outline",
      "confirmed": false,
      "version": 2,
      "source": "inferred"
    }
  ]
}
```

```powershell
Get-Content -Raw user_profiles.json | .\.venv\Scripts\python.exe user_profiles.py
```

Expected result:

```json
{
  "status": "ok",
  "format": "paragraphs",
  "source": "current_request"
}
```

Validate and apply the temporary override before reading saved settings. It affects this result and never writes to the input settings. Removing the override reveals the confirmed bullet setting and its source, because the inferred candidate lacks confirmation. The newest confirmed version is checked before expiry and revocation, so falling back cannot resurrect an earlier version.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` to apply profile resolution inside a graph with an explicit runtime context for trusted identity. Save as `user_profiles_graph.py` next to the scratch listing. For this local fixture the script creates trusted context directly. A production handler must authenticate users and derive the scope outside the request body. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.runtime import Runtime
from langgraph.store.memory import InMemoryStore

from user_profiles import run


class Context(TypedDict):
    tenant: str
    subject: str
    now: int


class State(TypedDict, total=False):
    format_override: str | None
    result: dict


def resolve(state: State, runtime: Runtime[Context]) -> dict:
    context = runtime.context
    scope = (context["tenant"], context["subject"], "profiles")
    request = {**context, "format_override": state.get("format_override")}
    if request["format_override"] is not None:
        return {"result": run({"request": request, "settings": []})}
    items = runtime.store.search(scope, limit=1)
    settings = items[0].value["settings"] if items else []
    return {"result": run({"request": request, "settings": settings})}


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    source = payload["request"]
    context = {key: source[key] for key in ("tenant", "subject", "now")}
    store = InMemoryStore()
    grouped = {}
    for item in payload["settings"]:
        scope = (item["tenant"], item["subject"], "profiles")
        grouped.setdefault(scope, []).append(item)
    for scope, settings in grouped.items():
        store.put(scope, "format", {"settings": settings})

    graph = StateGraph(State, context_schema=Context)
    graph.add_node("resolve", resolve)
    graph.add_edge(START, "resolve")
    graph.add_edge("resolve", END)
    result = graph.compile(store=store).invoke(
        {"format_override": source.get("format_override")}, context=context
    )
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw user_profiles.json | .\.venv\Scripts\python.exe user_profiles_graph.py
```

The expected result matches Section 8. Re-run without the `format_override` field to exercise scoped store lookup. The example keeps temporary overrides outside the persistent store.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Schema | Define allowed field names, accepted values, provenance, scope, version, expiry, and purpose. Put high-risk fields behind stricter collection rules. |
| API | Separate request overrides from durable profile updates. Enforce authenticated identity, ownership, consent, and version preconditions. |
| Store | Use tenant-and-user scoped rows and expose only fields necessary for the current task. Cache with a short policy-bound lifetime and invalidate on change. |
| Testing | Test revoked, malformed, wrong-scope, expired, simultaneous, and one-turn-only values. Monitor correction rates and avoid collecting raw sensitive strings. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Validate and apply the temporary override before reading saved settings.
2. It affects this result and never writes to the input settings.
3. Removing the override reveals the confirmed bullet setting and its source, because the inferred candidate lacks confirmation. The newest confirmed version is checked before expiry and revocation, so falling back cannot resurrect an earlier version.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Scope confusion | Temporary formatting becomes a durable setting. | Use separate API paths and require an explicit authorized write. |
| Inferred fact overrides user | Analytics derive a conflicting profile value after a correction. | Give confirmed settings higher authority and audit provenance. |
| Cross-profile disclosure | A tenant user sees another tenant's preferences. | Authorize on authenticated subject and namespace, and avoid raw profile dumps in context. |
| Revocation lag | A withdrawn preference remains active through cache. | Check eligibility, invalidate affected copies, and test replay. |
| Unvalidated preference | Arbitrary text in a format field changes prompt behavior. | Validate controlled enums and pass scoped values as typed inputs. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A profile uses typed fields, scoped identity, consent or approved purpose, provenance, and precedence rules to resolve explicit, inferred, default, and session-only values. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Easy to explain and correct, with some interaction friction. **Security and maintainability.** Define allowed field names, accepted values, provenance, scope, version, expiry, and purpose. Put high-risk fields behind stricter collection rules. As the workflow scales, compare this design with inferred personalization using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Explicit settings | Easy to explain and correct, with some interaction friction. |
| Dynamic or distributed operation | Inferred personalization | Reduces repeated setup when accurate, but risks unwanted or incorrect personalization. |

### 15. Best Practices and Common Mistakes

- Resolve authenticated subject and tenant before reading persistent profile data.
- Treat inferred signals as provisional unless the application explicitly supports them with lower precedence and lifecycle controls.
- Authorize on authenticated subject and namespace, and avoid raw profile dumps in context.
- Validate controlled enums and pass scoped values as typed inputs.
- Define allowed field names, accepted values, provenance, scope, version, expiry, and purpose. Put high-risk fields behind stricter collection rules.
- Keep use default or clarify visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is user profiles?** A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.
2. **What is the input to the lab?** Authorized user and current request supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Apply selected value with source. The output schema should let a caller distinguish it from use default or clarify.
4. **What rule decides the main branch?** For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.
5. **How would you explain the idea with an analogy?** A music venue records a patron's preferred notification channel. A request to send today's reminder elsewhere does not update the saved setting.

#### Intermediate

1. **What should happen before applying this operation?** Define allowed fields, accepted values, permitted purpose, and who can update each field.
2. **Which state or observation should the next stage receive?** Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
3. **How does the simpler implementation work?** A user writes an approved typed preference through an authenticated preference endpoint.
4. **When would you choose the second approach?** Useful for changing needs, but requires explicit state lifetime.
5. **How would you diagnose scope confusion?** Temporary formatting becomes a durable setting. Use separate API paths and require an explicit authorized write.

#### Advanced

1. **Can an inferred preference become official?** Only through a product-approved write policy such as a user confirmation route.
2. **Why record provenance?** It supports explanation, correction, and precedence decisions when sources disagree.
3. **How do you apply a correction concurrently?** Require the current version, commit the update atomically, and invalidate the prior cached version.
4. **When should a profile field be omitted from context?** When the request does not need it, the caller lacks access, or its purpose or validity no longer permits use.
5. **What can an access-controlled profile export include?** Only eligible subject data and source metadata allowed by the applicable product rules.

#### Scenario-based

1. **The happy path ends before usable preference found can be verified. What do you return?** Show or export profile fields where appropriate and accept targeted corrections, withdrawal, and deletion independently of profile reads. Keep the reason visible to callers.
2. **An incident shows inferred fact overrides user. How do you recover?** Analytics derive a conflicting profile value after a correction. Give confirmed settings higher authority and audit provenance.
3. **The request shape is valid but the current release shows revocation lag. What should you test?** Check eligibility, invalidate affected copies, and test replay. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define allowed fields, accepted values, permitted purpose, and who can update each field. Resolve authenticated subject and tenant before reading persistent profile data. Keep the evaluated facts attached to each work item. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults. Treat inferred signals as provisional unless the application explicitly supports them with lower precedence and lifecycle controls. Show or export profile fields where appropriate and accept targeted corrections, withdrawal, and deletion independently of profile reads.
2. **Upgrade the lab for a multi-tenant production deployment.** Define allowed field names, accepted values, provenance, scope, version, expiry, and purpose. Put high-risk fields behind stricter collection rules. Separate request overrides from durable profile updates. Enforce authenticated identity, ownership, consent, and version preconditions. Use tenant-and-user scoped rows and expose only fields necessary for the current task. Cache with a short policy-bound lifetime and invalidate on change. Test revoked, malformed, wrong-scope, expired, simultaneous, and one-turn-only values. Monitor correction rates and avoid collecting raw sensitive strings. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A profile uses typed fields, scoped identity, consent or approved purpose, provenance, and precedence rules to resolve explicit, inferred, default, and session-only values. Resolve authenticated subject and tenant before reading persistent profile data.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Scope confusion | Look for Temporary formatting becomes a durable setting. | Use separate API paths and require an explicit authorized write. |
| Intermediate | Reproduce: Inferred fact overrides user | Look for Analytics derive a conflicting profile value after a correction. | Give confirmed settings higher authority and audit provenance. |
| Advanced | Reproduce: Cross-profile disclosure | Look for A tenant user sees another tenant's preferences. | Authorize on authenticated subject and namespace, and avoid raw profile dumps in context. |
| Debugging | Reproduce: Revocation lag | Look for A withdrawn preference remains active through cache. | Check eligibility, invalidate affected copies, and test replay. |
| Production | Reproduce: Unvalidated preference | Look for Arbitrary text in a format field changes prompt behavior. | Validate controlled enums and pass scoped values as typed inputs. |

**Solutions**

1. Build a fixture for this boundary. Use separate API paths and require an explicit authorized write. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Give confirmed settings higher authority and audit provenance. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Authorize on authenticated subject and namespace, and avoid raw profile dumps in context. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Check eligibility, invalidate affected copies, and test replay. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Validate controlled enums and pass scoped values as typed inputs. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.
- For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.
- What is user profiles? A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.
- What is the input to the lab? Authorized user and current request supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Apply selected value with source. The output schema should let a caller distinguish it from use default or clarify.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define allowed fields, accepted values, permitted purpose, and who can update each field → Resolve authenticated subject and tenant before reading persistent profile data → Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults → Treat inferred signals as provisional unless the application explicitly supports them with lower precedence and lifecycle controls → Show or export profile fields where appropriate and accept targeted corrections, withdrawal, and deletion independently of profile reads

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is user profiles?**
   - A. A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.
   - B. Authorized user and current request supply the facts the workflow evaluates.
   - C. For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.
   - D. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
2. **What is the input to the lab?**
   - A. A user writes an approved typed preference through an authenticated preference endpoint.
   - B. Authorized user and current request supply the facts the workflow evaluates.
   - C. Apply selected value with source. The output schema should let a caller distinguish it from use default or clarify.
   - D. A music venue records a patron's preferred notification channel. A request to send today's reminder elsewhere does not update the saved setting.
3. **What observable outcome indicates the normal path?**
   - A. Define allowed fields, accepted values, permitted purpose, and who can update each field.
   - B. Useful for changing needs, but requires explicit state lifetime.
   - C. Apply selected value with source. The output schema should let a caller distinguish it from use default or clarify.
   - D. For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.
4. **What rule decides the main branch?**
   - A. A music venue records a patron's preferred notification channel. A request to send today's reminder elsewhere does not update the saved setting.
   - B. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
   - C. Temporary formatting becomes a durable setting. Use separate API paths and require an explicit authorized write.
   - D. For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.
5. **How would you explain the idea with an analogy?**
   - A. A music venue records a patron's preferred notification channel. A request to send today's reminder elsewhere does not update the saved setting.
   - B. Define allowed fields, accepted values, permitted purpose, and who can update each field.
   - C. A user writes an approved typed preference through an authenticated preference endpoint.
   - D. Only through a product-approved write policy such as a user confirmation route.
6. **What should happen before applying this operation?**
   - A. It supports explanation, correction, and precedence decisions when sources disagree.
   - B. Define allowed fields, accepted values, permitted purpose, and who can update each field.
   - C. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
   - D. Useful for changing needs, but requires explicit state lifetime.
7. **Which state or observation should the next stage receive?**
   - A. Temporary formatting becomes a durable setting. Use separate API paths and require an explicit authorized write.
   - B. Require the current version, commit the update atomically, and invalidate the prior cached version.
   - C. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
   - D. A user writes an approved typed preference through an authenticated preference endpoint.
8. **How does the simpler implementation work?**
   - A. Useful for changing needs, but requires explicit state lifetime.
   - B. Only through a product-approved write policy such as a user confirmation route.
   - C. When the request does not need it, the caller lacks access, or its purpose or validity no longer permits use.
   - D. A user writes an approved typed preference through an authenticated preference endpoint.
9. **When would you choose the second approach?**
   - A. Useful for changing needs, but requires explicit state lifetime.
   - B. Temporary formatting becomes a durable setting. Use separate API paths and require an explicit authorized write.
   - C. It supports explanation, correction, and precedence decisions when sources disagree.
   - D. Only eligible subject data and source metadata allowed by the applicable product rules.
10. **How would you diagnose scope confusion?**
   - A. A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.
   - B. Temporary formatting becomes a durable setting. Use separate API paths and require an explicit authorized write.
   - C. Only through a product-approved write policy such as a user confirmation route.
   - D. Require the current version, commit the update atomically, and invalidate the prior cached version.

#### Conceptual questions

1. Can an inferred preference become official?
2. Why record provenance?
3. How do you apply a correction concurrently?
4. When should a profile field be omitted from context?
5. What can an access-controlled profile export include?

#### Scenario-based questions

1. The happy path ends before usable preference found can be verified. What do you return?
2. An incident shows inferred fact overrides user. How do you recover?
3. The request shape is valid but the current release shows revocation lag. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A user profile is a controlled set of durable preferences and settings used to adapt an application to a particular person.
2. B. Authorized user and current request supply the facts the workflow evaluates.
3. C. Apply selected value with source. The output schema should let a caller distinguish it from use default or clarify.
4. D. For a flexible field, application policy gates eligibility. Among allowed values use current explicit override > latest confirmed live setting > default. An expired or revoked latest confirmed record falls back to the default. An older revision cannot be revived by withdrawal. Stronger system constraints remain in force.
5. A. A music venue records a patron's preferred notification channel. A request to send today's reminder elsewhere does not update the saved setting.
6. B. Define allowed fields, accepted values, permitted purpose, and who can update each field.
7. C. Use explicit current-request instructions when permitted, then confirmed persistent preferences, then approved defaults.
8. D. A user writes an approved typed preference through an authenticated preference endpoint.
9. A. Useful for changing needs, but requires explicit state lifetime.
10. B. Temporary formatting becomes a durable setting. Use separate API paths and require an explicit authorized write.

**Conceptual**

1. Only through a product-approved write policy such as a user confirmation route.
2. It supports explanation, correction, and precedence decisions when sources disagree.
3. Require the current version, commit the update atomically, and invalidate the prior cached version.
4. When the request does not need it, the caller lacks access, or its purpose or validity no longer permits use.
5. Only eligible subject data and source metadata allowed by the applicable product rules.

**Scenario-based**

1. Show or export profile fields where appropriate and accept targeted corrections, withdrawal, and deletion independently of profile reads. Keep the reason visible to callers.
2. Analytics derive a conflicting profile value after a correction. Give confirmed settings higher authority and audit provenance.
3. Check eligibility, invalidate affected copies, and test replay. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Compare user-scoped store access and thread-level context. [LangGraph memory](https://docs.langchain.com/oss/python/langgraph/add-memory).
- Learn how scoped database policy interacts with application roles. [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html).
- Inspect typed state and store integration patterns. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).

## Module 4 Review and Mini-Project

### Consolidated revision sheet

| Chapter | Engineering decision | Test signal |
| --- | --- | --- |
| Short-Term Memory | Which state is scoped to this thread and how much enters the prompt? | Another thread's turns never appear, and a zero window yields no visible turns. |
| Long-Term Memory | Which selected records should survive a thread or process? | A separate session can load the allowed value, and an expired entry is unavailable. |
| Episodic Memory | Which past event is relevant, and what was true at that time? | A comparable episode outranks a weaker match and retains date and provenance. |
| Semantic Memory | Which assertion is current, relevant, and authorized? | Superseded and out-of-scope facts are absent even if their vectors rank highly. |
| Memory Summarization | Which prefix is compacted and what must survive? | Pending items and required facts persist, and a repeated merge does not reapply old events. |
| Forgetting Mechanisms | When does a record become unreadable, and which copies must be removed? | Expired and revoked records stop serving immediately, with cleanup tracked separately. |
| User Profiles | Which settings are durable, and which overrides apply only to this turn? | A temporary override does not change the stored setting. A revoked newest revision does not revive an older one. |

### Mini-project · Fictional study-room assistant

Build a local assistant that prepares context for a reader choosing a room for one session. It returns a bounded recent window, a past setup episode, a scoped semantic match, and an effective presentation preference. Each value includes enough metadata to distinguish a historical episode from today's useful fact. The entry point uses no model credentials and makes no outbound requests.

```mermaid
flowchart LR
    A[Authenticated reader and request] --> B[Thread state and bounded history]
    A --> C[Scoped profile lookup]
    A --> D[Filter past episodes and current facts]
    C --> E[Apply one-turn override]
    D --> F[Filter expiry and revocation]
    B --> G[Assemble limited prompt context]
    E --> G
    F --> G
```

```text
memory-lab/
  room_context.py
  short_term_memory.py
  episodic_memory.py
  semantic_memory.py
  forgetting_mechanisms.py
  user_profiles.py
```

Add `room_context.py` and copy the five chapter listings beside it. Their existing functions work unchanged. Chapter 4.2 adds a durable storage option and Chapter 4.5 adds compaction when the context grows. Use a short local window before introducing either dependency.

```python
import json

from episodic_memory import run as recall_episode
from forgetting_mechanisms import run as apply_retention
from semantic_memory import run as recall_fact
from short_term_memory import run as select_thread
from user_profiles import run as choose_format


def build_context():
    thread = select_thread({
        "fixture_thread": "T-A", "window": 1,
        "events": [{"thread": "T-A", "text": "Find a room for team study."},
                   {"thread": "T-B", "text": "Use a private booth."}],
    })
    facts = [
        {"id": "green", "scope": "school-A", "text": "group seating",
         "source": "catalog-v2", "live": True, "expires": 20},
        {"id": "retired", "scope": "school-A", "text": "group seating",
         "source": "catalog-v1", "live": True, "expires": 10},
        {"id": "other", "scope": "school-B", "text": "group seating",
         "source": "other-catalog", "live": True},
    ]
    eligible = apply_retention({"now": 10, "fixture_scope": "school-A", "records": facts})
    current = recall_fact({
        "fixture_scope": "school-A", "query": "team meeting", "limit": 2,
        "facts": [fact for fact in facts if fact["id"] in eligible["visible"]],
    })
    past = recall_episode({
        "fixture_scope": "school-A:reader-1", "today": 10,
        "tags": ["group"], "limit": 1,
        "events": [{"id": "session-3", "scope": "school-A:reader-1",
                    "day": 8, "tags": ["group"], "outcome": "Used a large table"}],
    })
    style = choose_format({
        "request": {"tenant": "school-A", "subject": "reader-1", "now": 10,
                    "format_override": "paragraphs"},
        "settings": [{"tenant": "school-A", "subject": "reader-1", "format": "bullets",
                      "confirmed": True, "version": 1, "source": "settings-v1"}],
    })
    return {"history": thread["visible"], "current_facts": current["facts"],
            "past_examples": past["episodes"], "presentation": style}


if __name__ == "__main__":
    print(json.dumps(build_context(), indent=2))
```

Run `.\.venv\Scripts\python.exe room_context.py`. Verify that the output contains only the T-A message, the current `green` fact reference, one historical example, and a paragraph override. Move the `green` expiry to 10 and the current-facts list should be empty. Remove the override and the format should return to the confirmed saved bullet setting. Add the real time or event sequence to the integration once moving beyond a fixture.

### Production storage extension

Use PostgreSQL for the canonical record and choose the appropriate durability for thread checkpoints. Optional Redis caching holds bounded recent context or computed views. A pgvector index can retrieve semantically similar facts when exact lookup is insufficient. Begin with exact search on authorized rows and measure candidate recall before switching to an approximate index. [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) · [pgvector](https://github.com/pgvector/pgvector)

The following SQL listing is a proposed migration for a dedicated fictional lab database. PostgreSQL needs pgvector installed and extension creation must be authorized. The two-dimensional vector matches the toy embedding in Chapter 4.4. A real deployment chooses its documented embedding dimension and tracks the model revision.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE lab_memory_fact (
    tenant_id text NOT NULL,
    subject_id text NOT NULL,
    record_key text NOT NULL,
    source_ref text NOT NULL,
    fact_text text NOT NULL,
    embedding vector(2),
    embedding_revision text,
    record_version bigint NOT NULL CHECK (record_version > 0),
    expires_at timestamptz,
    revoked_at timestamptz,
    PRIMARY KEY (tenant_id, subject_id, record_key),
    CHECK ((embedding IS NULL) = (embedding_revision IS NULL))
);

CREATE INDEX lab_memory_fact_expiry
    ON lab_memory_fact (expires_at)
    WHERE expires_at IS NOT NULL;

INSERT INTO lab_memory_fact
    (tenant_id, subject_id, record_key, source_ref, fact_text,
     embedding, embedding_revision, record_version)
VALUES
    ('school-A', 'reader-1', 'green', 'catalog-v2', 'group seating',
     '[1,0]', 'toy-v1', 1);

-- Bind these scope variables from authenticated service context.
PREPARE scoped_fact_search(text, text, vector, text) AS
SELECT record_key, source_ref, fact_text,
       1 - (embedding <=> $3) AS similarity
FROM lab_memory_fact
WHERE tenant_id = $1 AND subject_id = $2
  AND revoked_at IS NULL
  AND (expires_at IS NULL OR expires_at > CURRENT_TIMESTAMP)
  AND embedding IS NOT NULL AND embedding_revision = $4
ORDER BY embedding <=> $3, record_key
LIMIT 5;

EXECUTE scoped_fact_search('school-A', 'reader-1', '[1,0]', 'toy-v1');
```

The fixture returns one fact at cosine similarity 1. Executing under a different tenant or reader returns zero rows. At a service boundary enforce row access independently of this demo query, test the runtime role, and consider row-level security (RLS) with controlled session context. Owner and privileged roles can have different policy behavior. Persist revisions in a transaction, use a conditional update by version, and commit an outbox event next to a revocation or correction so index and cache workers can converge.

For Redis, these commands show an optional cache populated by an authorized application, with a ten-minute maximum lifetime:

```text
SET workshop:school-A:thread:T-A:recent:v1 demo-view EX 600
TTL workshop:school-A:thread:T-A:recent:v1
DEL workshop:school-A:thread:T-A:recent:v1
```

A fresh access should show a positive time to live (TTL) no greater than 600 seconds. After deletion, the TTL command reports a missing key. Keep scope and source version in the cache key. If the authoritative expiry is sooner than ten minutes, reduce the cached lifetime. An update or deletion must also invalidate any already-created copies that depend on the changed source. [Redis SET](https://redis.io/docs/latest/commands/set/) · [Redis TTL](https://redis.io/docs/latest/commands/ttl/)

### Module assessment

1. Classify a recent ambiguous reference, a months-old troubleshooting outcome, an explicit saved format, and a tool permission rule as different memory layers. Explain where each belongs.
2. Design a context budget for a multi-turn workflow with past tool calls. What cannot be removed as an independent message?
3. A vector query returns a highly similar expired fact. Which controls keep it out of the answer?
4. Describe how to compact history without repeating old operations or reintroducing a withdrawn preference.
5. Design a deletion workflow for a PostgreSQL row with a Redis copy, vector entry, and derived summary.

<details>
<summary>Assessment guide</summary>

1. The unresolved reference is thread-scoped working context. The troubleshooting outcome is an episode. The reusable format is a typed semantic profile setting. Tool permissions belong to approved procedural policy.
2. Reserve output, instructions, and current request space. Preserve coherent call/result groups and unresolved required state. Keep references to older evidence when trimming the prompt.
3. Filter authorized scope and liveness before ranking where practical, recheck canonical eligibility before use, and remove or invalidate expired derived entries. Similarity does not establish current truth.
4. Process a stable prefix with an idempotent cursor and source provenance. Resolve corrections and revocations before consuming derived state. Advance the cursor with a versioned write.
5. Make the fact unreadable first, store a durable deletion event, and invalidate scoped cache, vector, and summary copies. Reconcile worker retries and verify restore behavior. Audit the outcome with limited metadata.

</details>

**Next module** — Module 5, Context Engineering.
