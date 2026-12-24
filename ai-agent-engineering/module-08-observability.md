# Module 8 — Observability

[Course roadmap and tracker](README.md)

**Logging** records discrete events. **Monitoring** regularly measures known conditions and alerts when they cross a threshold. **Observability** is the ability to infer how a system behaved using the telemetry it produces, including for failure modes that had no dedicated alert. Evaluation from Module 7 supplies quality criteria. Observability supplies production evidence about where and why behavior diverged.

| Signal | What it tells you | Common destination |
| --- | --- | --- |
| Trace | Which operations participated in one request or run | OpenTelemetry-compatible backends, LangSmith, Langfuse, or MLflow |
| Span | What happened during one operation, with timing and outcome | Trace backend |
| Metric | How a property behaves across requests or time windows | Prometheus or another time-series backend |
| Structured log | What occurred at a specific boundary, with safe structured fields | Protected log aggregation |

The standalone labs use fictional workshop and library services. Local SDK examples export to memory or standard output. Optional deployment and dashboard instructions describe how to connect services without embedding credentials or using real customer traffic.

---

## 8.1 Traces

### 1. Introduction

A trace links operations that participated in one request or workflow execution.

A trace consists of spans that share a trace identifier. Parent references and links reconstruct causal work across process boundaries while preserving the context needed to diagnose a run.

**Analogy.** An order's tracking history follows a package from intake through sorting and delivery, even though separate teams record each step.

> 💡 **In Hinglish**
> Trace ek request ka poora safar dikhata hai. Har operation apna span add karta hai.

### 2. Why Is It Required?

A fictional workshop assistant returns an error, but application logs alone show only the final failure. A trace connects the request, retrieval, tool attempts, and output validation. This lets an operator distinguish a slow dependency, repeated work, or a blocked validation step without inspecting private model reasoning.

### 3. Prerequisites

- Review Evaluation and Testing and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **start parent trace and correlate child work** step needs.

### 4. Internal Working

1. At ingress validate incoming trace context under service trust rules and create or continue the trace.
2. Create spans for meaningful operations, using the propagated parent or an explicit span link for work with multiple causes.
3. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
4. Record safe resource, deployment, prompt, and model version attributes using stable names.
5. Apply sampling, export asynchronously, and verify joins with safe correlated logs and metrics.

**Calculation or invariant.** A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Ingress request and propagated context] --> B[Start parent trace and correlate child work]
    B --> C{Trace context accepted and coherent?}
    C -->|Yes| D[Export linked eligible spans]
    C -->|No| E[Report missing or orphaned evidence]
```

The first node receives **ingress request and propagated context**. The **start parent trace and correlate child work** step evaluates the state and selects a branch. Consumers can distinguish **export linked eligible spans** from **report missing or orphaned evidence** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Manual correlation | Log an application request or run ID at boundaries. | Cheap and useful for search, but cannot reconstruct causality, partitions, or durations by itself. |
| Distributed tracing | Propagate trace and span context and export structured spans. | Makes multi-service diagnostics practical, with instrumentation and sampler design cost. |
| Linked asynchronous work | Use span links or supported parent propagation for queued and batched jobs. | Represents delayed work and multiple causes honestly, but requires correct carrier and retention policies. |

### 7. Real-World Example

A fictional room-status request produces an ingress span, a catalog span, and an answer span. A reader can see which nodes share the trace and which child operations begin under ingress. The SDK example injects and extracts a local trace carrier before starting child work.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `traces.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def topology(rows):
    by_id = {row["id"]: row for row in rows}
    if not rows or len(by_id) != len(rows):
        raise ValueError("need nonempty trace with unique span IDs")
    roots = [row["id"] for row in rows if row["parent"] is None]
    if len(roots) != 1:
        raise ValueError("expected one root")
    children = {key: [] for key in by_id}
    for row in rows:
        path, cursor = set(), row["id"]
        while cursor is not None:
            if cursor in path or cursor not in by_id:
                raise ValueError("cycle or missing parent")
            path.add(cursor)
            cursor = by_id[cursor]["parent"]
        if row["parent"] is not None:
            children[row["parent"]].append(row["id"])
    return roots[0], children


def run(payload):
    rows = payload["spans"]
    root, children = topology(rows)
    return {"trace_id": payload["trace_id"], "root": root,
            "children": sorted(children[root]), "span_count": len(rows)}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `traces.json`.

```json
{
  "trace_id": "workshop-fixture-1",
  "spans": [
    {
      "id": "ingress",
      "parent": null
    },
    {
      "id": "catalog",
      "parent": "ingress"
    },
    {
      "id": "answer",
      "parent": "ingress"
    }
  ]
}
```

```powershell
Get-Content -Raw traces.json | .\.venv\Scripts\python.exe traces.py
```

Expected result:

```json
{
  "trace_id": "workshop-fixture-1",
  "root": "ingress",
  "children": [
    "answer",
    "catalog"
  ],
  "span_count": 3
}
```

The fixture finds the root and validates both child references. It reports immediate children in stable order. The logical trace ID in this example identifies a synthetic fixture. Real OpenTelemetry uses generated trace and span identifiers and supports propagation independently of application identity.

### 9. Framework-Based Implementation

Use OpenTelemetry Python `1.46.2` and an in-memory exporter. Save as `traces_graph.py` alongside the lab. Runtime span IDs are generated by the SDK. The printed result uses stable fixture labels, while an assertion verifies that exported spans share one real SDK trace ID. [Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/) · [SDK release pin](https://pypi.org/project/opentelemetry-sdk/1.46.2/)

```python
import json
import sys

from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator
from traces import run, topology


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    root, children = topology(payload["spans"])
    exporter = InMemorySpanExporter()
    provider = TracerProvider()
    provider.add_span_processor(SimpleSpanProcessor(exporter))
    tracer = provider.get_tracer("fictional.workshop")
    propagation = TraceContextTextMapPropagator()

    def emit(span_id, parent=None):
        with tracer.start_as_current_span(span_id, context=parent):
            carrier = {}
            propagation.inject(carrier)
            for child in children[span_id]:
                emit(child, propagation.extract(carrier))

    try:
        emit(root)
        spans = exporter.get_finished_spans()
        assert len({span.context.trace_id for span in spans}) == 1
        by_id = {span.context.span_id: span.name for span in spans}
        exported = [{"id": span.name,
                     "parent": by_id[span.parent.span_id] if span.parent else None}
                    for span in spans]
        print(json.dumps(run({**payload, "spans": exported}), indent=2))
    finally:
        provider.shutdown()
```

```powershell
.\.venv\Scripts\python.exe -m pip install "opentelemetry-sdk==1.46.2"
Get-Content -Raw traces.json | .\.venv\Scripts\python.exe traces_graph.py
```

The output matches Section 8. The carrier is a local demonstration of propagation. At a real trust boundary, extraction and forwarding should follow the service's trace-context and data-retention policy.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Ingress | Use trace context from trusted infrastructure, with a separate request or workflow ID for support and reconciliation. |
| Propagation | Use OpenTelemetry-compatible auto instrumentation where suitable. Set explicit policy for asynchronous messages and external vendors. |
| Sampling | Choose the sampling point and keep budgets for high-value failure traces. Avoid reading sampled trace ratios as service-wide incident rates. |
| Security | Export through controlled infrastructure with redaction, retention, and permission filters. Raw prompts and tool arguments stay off by default. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The fixture finds the root and validates both child references.
2. It reports immediate children in stable order.
3. The logical trace ID in this example identifies a synthetic fixture.
4. Real OpenTelemetry uses generated trace and span identifiers and supports propagation independently of application identity.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Trace break at queue | Worker has a new trace ID for the same orchestration request. | Propagate approved context in message metadata or explicitly link queued follow-up work. |
| Orphan span | The parent is missing from the retained trace or refers to wrong topology. | Check exporter reliability, propagation, and known sampling behavior. |
| Sensitive baggage | Raw customer text appears in headers. | Prohibit unsafe baggage values and restrict propagation across trust boundaries. |
| False causality | Parallel branches appear as a sequential nested path. | Attach both to the correct parent or link predecessor contexts. |
| Tail error absent | Most error traces are dropped by unconditional low sampling. | Combine unbiased base sampling with an approved error/tail sampling policy and monitor export drop rates. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A trace consists of spans that share a trace identifier. Parent references and links reconstruct causal work across process boundaries while preserving the context needed to diagnose a run. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Cheap and useful for search, but cannot reconstruct causality, partitions, or durations by itself. **Security and maintainability.** Use trace context from trusted infrastructure, with a separate request or workflow ID for support and reconciliation. As the workflow scales, compare this design with linked asynchronous work using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Manual correlation | Cheap and useful for search, but cannot reconstruct causality, partitions, or durations by itself. |
| Dynamic or distributed operation | Linked asynchronous work | Represents delayed work and multiple causes honestly, but requires correct carrier and retention policies. |

### 15. Best Practices and Common Mistakes

- Create spans for meaningful operations, using the propagated parent or an explicit span link for work with multiple causes.
- Record safe resource, deployment, prompt, and model version attributes using stable names.
- Prohibit unsafe baggage values and restrict propagation across trust boundaries.
- Combine unbiased base sampling with an approved error/tail sampling policy and monitor export drop rates.
- Use trace context from trusted infrastructure, with a separate request or workflow ID for support and reconciliation.
- Keep report missing or orphaned evidence visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is traces?** A trace links operations that participated in one request or workflow execution.
2. **What is the input to the lab?** Ingress request and propagated context supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Export linked eligible spans. The output schema should let a caller distinguish it from report missing or orphaned evidence.
4. **What rule decides the main branch?** A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.
5. **How would you explain the idea with an analogy?** An order's tracking history follows a package from intake through sorting and delivery, even though separate teams record each step.

#### Intermediate

1. **What should happen before applying this operation?** At ingress validate incoming trace context under service trust rules and create or continue the trace.
2. **Which state or observation should the next stage receive?** Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
3. **How does the simpler implementation work?** Log an application request or run ID at boundaries.
4. **When would you choose the second approach?** Makes multi-service diagnostics practical, with instrumentation and sampler design cost.
5. **How would you diagnose trace break at queue?** Worker has a new trace ID for the same orchestration request. Propagate approved context in message metadata or explicitly link queued follow-up work.

#### Advanced

1. **How does a trace identifier differ from a request ID?** A trace ID groups spans across boundaries, whereas an application request or correlation ID can identify a business request across multiple traces or retries.
2. **When should a span link be used?** Use links when work has another causal context or multiple predecessors that do not fit a simple parent relationship.
3. **What is head sampling?** It decides whether to record or export a trace at the beginning using available context.
4. **What is tail sampling?** It selects traces after observing outcomes or latency, giving more control over rare failures at extra buffering cost.
5. **Why should metrics not be derived from biased traces without care?** Sampling can change the observed mix and make ratios unrepresentative of production traffic.

#### Scenario-based

1. **The happy path ends before trace context accepted and coherent can be verified. What do you return?** Apply sampling, export asynchronously, and verify joins with safe correlated logs and metrics. Keep the reason visible to callers.
2. **An incident shows orphan span. How do you recover?** The parent is missing from the retained trace or refers to wrong topology. Check exporter reliability, propagation, and known sampling behavior.
3. **The request shape is valid but the current release shows false causality. What should you test?** Attach both to the correct parent or link predecessor contexts. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** At ingress validate incoming trace context under service trust rules and create or continue the trace. Create spans for meaningful operations, using the propagated parent or an explicit span link for work with multiple causes. Keep the evaluated facts attached to each work item. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful. Record safe resource, deployment, prompt, and model version attributes using stable names. Apply sampling, export asynchronously, and verify joins with safe correlated logs and metrics.
2. **Upgrade the lab for a multi-tenant production deployment.** Use trace context from trusted infrastructure, with a separate request or workflow ID for support and reconciliation. Use OpenTelemetry-compatible auto instrumentation where suitable. Set explicit policy for asynchronous messages and external vendors. Choose the sampling point and keep budgets for high-value failure traces. Avoid reading sampled trace ratios as service-wide incident rates. Export through controlled infrastructure with redaction, retention, and permission filters. Raw prompts and tool arguments stay off by default. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A trace consists of spans that share a trace identifier. Parent references and links reconstruct causal work across process boundaries while preserving the context needed to diagnose a run. Create spans for meaningful operations, using the propagated parent or an explicit span link for work with multiple causes.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Trace break at queue | Look for Worker has a new trace ID for the same orchestration request. | Propagate approved context in message metadata or explicitly link queued follow-up work. |
| Intermediate | Reproduce: Orphan span | Look for The parent is missing from the retained trace or refers to wrong topology. | Check exporter reliability, propagation, and known sampling behavior. |
| Advanced | Reproduce: Sensitive baggage | Look for Raw customer text appears in headers. | Prohibit unsafe baggage values and restrict propagation across trust boundaries. |
| Debugging | Reproduce: False causality | Look for Parallel branches appear as a sequential nested path. | Attach both to the correct parent or link predecessor contexts. |
| Production | Reproduce: Tail error absent | Look for Most error traces are dropped by unconditional low sampling. | Combine unbiased base sampling with an approved error/tail sampling policy and monitor export drop rates. |

**Solutions**

1. Build a fixture for this boundary. Propagate approved context in message metadata or explicitly link queued follow-up work. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Check exporter reliability, propagation, and known sampling behavior. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Prohibit unsafe baggage values and restrict propagation across trust boundaries. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Attach both to the correct parent or link predecessor contexts. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Combine unbiased base sampling with an approved error/tail sampling policy and monitor export drop rates. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A trace links operations that participated in one request or workflow execution.
- A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.
- What is traces? A trace links operations that participated in one request or workflow execution.
- What is the input to the lab? Ingress request and propagated context supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Export linked eligible spans. The output schema should let a caller distinguish it from report missing or orphaned evidence.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: At ingress validate incoming trace context under service trust rules and create or continue the trace → Create spans for meaningful operations, using the propagated parent or an explicit span link for work with multiple causes → Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful → Record safe resource, deployment, prompt, and model version attributes using stable names → Apply sampling, export asynchronously, and verify joins with safe correlated logs and metrics

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is traces?**
   - A. A trace links operations that participated in one request or workflow execution.
   - B. Ingress request and propagated context supply the facts the workflow evaluates.
   - C. A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.
   - D. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
2. **What is the input to the lab?**
   - A. Log an application request or run ID at boundaries.
   - B. Ingress request and propagated context supply the facts the workflow evaluates.
   - C. Export linked eligible spans. The output schema should let a caller distinguish it from report missing or orphaned evidence.
   - D. An order's tracking history follows a package from intake through sorting and delivery, even though separate teams record each step.
3. **What observable outcome indicates the normal path?**
   - A. At ingress validate incoming trace context under service trust rules and create or continue the trace.
   - B. Makes multi-service diagnostics practical, with instrumentation and sampler design cost.
   - C. Export linked eligible spans. The output schema should let a caller distinguish it from report missing or orphaned evidence.
   - D. A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.
4. **What rule decides the main branch?**
   - A. An order's tracking history follows a package from intake through sorting and delivery, even though separate teams record each step.
   - B. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
   - C. Worker has a new trace ID for the same orchestration request. Propagate approved context in message metadata or explicitly link queued follow-up work.
   - D. A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.
5. **How would you explain the idea with an analogy?**
   - A. An order's tracking history follows a package from intake through sorting and delivery, even though separate teams record each step.
   - B. At ingress validate incoming trace context under service trust rules and create or continue the trace.
   - C. Log an application request or run ID at boundaries.
   - D. A trace ID groups spans across boundaries, whereas an application request or correlation ID can identify a business request across multiple traces or retries.
6. **What should happen before applying this operation?**
   - A. Use links when work has another causal context or multiple predecessors that do not fit a simple parent relationship.
   - B. At ingress validate incoming trace context under service trust rules and create or continue the trace.
   - C. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
   - D. Makes multi-service diagnostics practical, with instrumentation and sampler design cost.
7. **Which state or observation should the next stage receive?**
   - A. Worker has a new trace ID for the same orchestration request. Propagate approved context in message metadata or explicitly link queued follow-up work.
   - B. It decides whether to record or export a trace at the beginning using available context.
   - C. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
   - D. Log an application request or run ID at boundaries.
8. **How does the simpler implementation work?**
   - A. Makes multi-service diagnostics practical, with instrumentation and sampler design cost.
   - B. A trace ID groups spans across boundaries, whereas an application request or correlation ID can identify a business request across multiple traces or retries.
   - C. It selects traces after observing outcomes or latency, giving more control over rare failures at extra buffering cost.
   - D. Log an application request or run ID at boundaries.
9. **When would you choose the second approach?**
   - A. Makes multi-service diagnostics practical, with instrumentation and sampler design cost.
   - B. Worker has a new trace ID for the same orchestration request. Propagate approved context in message metadata or explicitly link queued follow-up work.
   - C. Use links when work has another causal context or multiple predecessors that do not fit a simple parent relationship.
   - D. Sampling can change the observed mix and make ratios unrepresentative of production traffic.
10. **How would you diagnose trace break at queue?**
   - A. A trace links operations that participated in one request or workflow execution.
   - B. Worker has a new trace ID for the same orchestration request. Propagate approved context in message metadata or explicitly link queued follow-up work.
   - C. A trace ID groups spans across boundaries, whereas an application request or correlation ID can identify a business request across multiple traces or retries.
   - D. It decides whether to record or export a trace at the beginning using available context.

#### Conceptual questions

1. How does a trace identifier differ from a request ID?
2. When should a span link be used?
3. What is head sampling?
4. What is tail sampling?
5. Why should metrics not be derived from biased traces without care?

#### Scenario-based questions

1. The happy path ends before trace context accepted and coherent can be verified. What do you return?
2. An incident shows orphan span. How do you recover?
3. The request shape is valid but the current release shows false causality. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A trace links operations that participated in one request or workflow execution.
2. B. Ingress request and propagated context supply the facts the workflow evaluates.
3. C. Export linked eligible spans. The output schema should let a caller distinguish it from report missing or orphaned evidence.
4. D. A complete tree in the simple fixture has one root, unique span IDs, valid parent references, and a path from each span to the root. Distributed backends can show partial traces due to sampling or dropped spans.
5. A. An order's tracking history follows a package from intake through sorting and delivery, even though separate teams record each step.
6. B. At ingress validate incoming trace context under service trust rules and create or continue the trace.
7. C. Propagate context through supported HTTP or queue carriers and attach a separate application request or run ID where useful.
8. D. Log an application request or run ID at boundaries.
9. A. Makes multi-service diagnostics practical, with instrumentation and sampler design cost.
10. B. Worker has a new trace ID for the same orchestration request. Propagate approved context in message metadata or explicitly link queued follow-up work.

**Conceptual**

1. A trace ID groups spans across boundaries, whereas an application request or correlation ID can identify a business request across multiple traces or retries.
2. Use links when work has another causal context or multiple predecessors that do not fit a simple parent relationship.
3. It decides whether to record or export a trace at the beginning using available context.
4. It selects traces after observing outcomes or latency, giving more control over rare failures at extra buffering cost.
5. Sampling can change the observed mix and make ratios unrepresentative of production traffic.

**Scenario-based**

1. Apply sampling, export asynchronously, and verify joins with safe correlated logs and metrics. Keep the reason visible to callers.
2. The parent is missing from the retained trace or refers to wrong topology. Check exporter reliability, propagation, and known sampling behavior.
3. Attach both to the correct parent or link predecessor contexts. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review local instrumentation, spans, and exporters. [OpenTelemetry Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/).
- Read how request tracing identifiers propagate across services. [W3C Trace Context](https://www.w3.org/TR/trace-context/).
- Study foundational distributed tracing design and sampling. [Dapper research](https://research.google/pubs/dapper-a-large-scale-distributed-systems-tracing-infrastructure/).

---

## 8.2 Spans

### 1. Introduction

A span represents one operation with a name, start time, end time, context, and end status.

A span describes a causally scoped operation through attributes, timed events, parent or link relationships, and status. Carefully chosen spans show work and failures without collecting every low-level detail.

**Analogy.** A mechanic's service record distinguishes inspection, parts lookup, and installation with a start and stop time for each.

> 💡 **In Hinglish**
> Span ek operation ka record hai. Timing, outcome aur relevant events rakho; raw payload mat rakho.

### 2. Why Is It Required?

A single request-level duration cannot say whether the delay occurred in queuing, retrieval, a retry, or an output check. A meaningful span boundary around each stage identifies the work involved. Excessive per-token spans or arbitrary high-cardinality span names increase expensive signal volume and obscure diagnosis.

### 3. Prerequisites

- Review Traces and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **record duration and significant events** step needs.

### 4. Internal Working

1. Choose a predictable operation name and define what work begins and ends inside the span.
2. Attach bounded attributes such as safe tool name, model and prompt revision, and attempt number.
3. Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
4. Finish the span on every path and use error status when that operation actually failed.
5. Compare nested and overlapping spans carefully and distinguish a dependency retry from the final request outcome.

**Calculation or invariant.** Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Operation start and safe context] --> B[Record duration and significant events]
    B --> C{Operation ended with typed status?}
    C -->|Yes| D[Export completed span]
    C -->|No| E[Diagnose missing end or error]
```

The first node receives **operation start and safe context**. The **record duration and significant events** step evaluates the state and selects a branch. Consumers can distinguish **export completed span** from **diagnose missing end or error** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Single duration metric | Time one bounded function without tracing context. | Easy to aggregate, but does not reconstruct request-specific operation trees. |
| Operation spans | Trace meaningful stages with events and outcomes. | Strong diagnostic value if instrumentation avoids sensitive or redundant data. |
| Fine-grained event enrichment | Add important instants or links within an existing span. | Useful for retries and streaming milestones, but excessive events amplify storage and noise. |

### 7. Real-World Example

A fictional library reader waits for a catalog lookup. The lookup begins at 10 milliseconds and ends at 42 milliseconds with a timeout classification. A retry event at 20 milliseconds is inside the span. The SDK implementation exports the same synthetic duration, uppercase status, and event names.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `spans.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    start, end = payload["start_ms"], payload["end_ms"]
    if end < start:
        raise ValueError("span ends before it starts")
    events = payload["events"]
    if any(not start <= event["time_ms"] <= end for event in events):
        raise ValueError("event outside span")
    if payload["status"] not in {"OK", "ERROR", "UNSET"}:
        raise ValueError("invalid span status")
    return {"name": payload["name"], "duration_ms": end - start,
            "status": payload["status"], "events": [event["name"] for event in events]}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `spans.json`.

```json
{
  "name": "catalog.lookup",
  "start_ms": 10,
  "end_ms": 42,
  "status": "ERROR",
  "events": [
    {
      "name": "retry.scheduled",
      "time_ms": 20
    }
  ]
}
```

```powershell
Get-Content -Raw spans.json | .\.venv\Scripts\python.exe spans.py
```

Expected result:

```json
{
  "name": "catalog.lookup",
  "duration_ms": 32,
  "status": "ERROR",
  "events": [
    "retry.scheduled"
  ]
}
```

Check that start and end are ordered and that the retry event falls in the measured interval. Report a 32-millisecond span and its explicit error status. The fixture fixes timestamps for reproducibility; real instrumentation should measure the actual boundary and export SDK timestamps.

### 9. Framework-Based Implementation

Use OpenTelemetry `1.46.2` to create and export a single local span. Save as `spans_graph.py`. The fixture timestamps are expressed in milliseconds and converted to the SDK's nanoseconds. Production code normally lets the SDK stamp the operation. [Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/) · [SDK release pin](https://pypi.org/project/opentelemetry-sdk/1.46.2/)

```python
import json
import sys

from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.trace import Status, StatusCode

from spans import run


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    expected = run(payload)
    exporter = InMemorySpanExporter()
    provider = TracerProvider()
    provider.add_span_processor(SimpleSpanProcessor(exporter))
    tracer = provider.get_tracer("fictional.library")
    try:
        span = tracer.start_span(payload["name"], start_time=payload["start_ms"] * 1_000_000)
        for event in payload["events"]:
            span.add_event(event["name"], timestamp=event["time_ms"] * 1_000_000)
        span.set_status(Status(StatusCode[payload["status"]]))
        span.end(end_time=payload["end_ms"] * 1_000_000)
        actual, = exporter.get_finished_spans()
        result = {"name": actual.name,
                  "duration_ms": (actual.end_time - actual.start_time) // 1_000_000,
                  "status": actual.status.status_code.name,
                  "events": [event.name for event in actual.events]}
        assert result == expected
        print(json.dumps(result, indent=2))
    finally:
        provider.shutdown()
```

```powershell
.\.venv\Scripts\python.exe -m pip install "opentelemetry-sdk==1.46.2"
Get-Content -Raw spans.json | .\.venv\Scripts\python.exe spans_graph.py
```

The printed output matches Section 8. Emit safe events and bounded attributes rather than entire prompts or responses.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Naming | Use stable operation types and semantic conventions relevant to the runtime and installed instrumentation version. |
| Timings | Measure local elapsed time using a monotonic clock, and use SDK-generated timestamps for interoperable spans. |
| Error policy | Set status for the operation boundary. Record sanitized codes and safe version tags. |
| Volume | Sample and limit attributes and events. Preserve important first-token or failure evidence at stable grain. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Check that start and end are ordered and that the retry event falls in the measured interval.
2. Report a 32-millisecond span and its explicit error status.
3. The fixture fixes timestamps for reproducibility; real instrumentation should measure the actual boundary and export SDK timestamps.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Missing end | A span remains open after an exception. | Use a context manager or a finally block and test the failure path. |
| Incorrect span status | Final request is marked failed even though fallback recovered. | Record dependency errors in child spans and business outcomes at the parent boundary. |
| Clock mismatch | A child timestamp looks earlier than its parent. | Diagnose clock skew and compare durations measured with a consistent local clock. |
| High-cardinality naming | Tool span names include arbitrary user or order identifiers. | Use stable operation names and protect any redacted identifiers in separate fields. |
| Exception text leaks | An exception event contains credentials or message payloads. | Use a safe error classification and configure content capture and exception scrubbing. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A span describes a causally scoped operation through attributes, timed events, parent or link relationships, and status. Carefully chosen spans show work and failures without collecting every low-level detail. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Easy to aggregate, but does not reconstruct request-specific operation trees. **Security and maintainability.** Use stable operation types and semantic conventions relevant to the runtime and installed instrumentation version. As the workflow scales, compare this design with fine-grained event enrichment using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Single duration metric | Easy to aggregate, but does not reconstruct request-specific operation trees. |
| Dynamic or distributed operation | Fine-grained event enrichment | Useful for retries and streaming milestones, but excessive events amplify storage and noise. |

### 15. Best Practices and Common Mistakes

- Attach bounded attributes such as safe tool name, model and prompt revision, and attempt number.
- Finish the span on every path and use error status when that operation actually failed.
- Diagnose clock skew and compare durations measured with a consistent local clock.
- Use a safe error classification and configure content capture and exception scrubbing.
- Use stable operation types and semantic conventions relevant to the runtime and installed instrumentation version.
- Keep diagnose missing end or error visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is spans?** A span represents one operation with a name, start time, end time, context, and end status.
2. **What is the input to the lab?** Operation start and safe context supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Export completed span. The output schema should let a caller distinguish it from diagnose missing end or error.
4. **What rule decides the main branch?** Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.
5. **How would you explain the idea with an analogy?** A mechanic's service record distinguishes inspection, parts lookup, and installation with a start and stop time for each.

#### Intermediate

1. **What should happen before applying this operation?** Choose a predictable operation name and define what work begins and ends inside the span.
2. **Which state or observation should the next stage receive?** Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
3. **How does the simpler implementation work?** Time one bounded function without tracing context.
4. **When would you choose the second approach?** Strong diagnostic value if instrumentation avoids sensitive or redundant data.
5. **How would you diagnose missing end?** A span remains open after an exception. Use a context manager or a finally block and test the failure path.

#### Advanced

1. **What is a span event?** A timestamped event inside an operation, such as a retry scheduled or first content observed.
2. **What is span kind?** The relationship of the operation to its boundary, such as internal, client, server, producer, or consumer.
3. **Why not put entity IDs in a span name?** A dynamic name reduces meaningful aggregation and can leak customer identifiers.
4. **When should a child and root status differ?** A failed dependency can coexist with a successful parent if a valid fallback completed the task.
5. **How do links differ from attributes?** A link points to another span context. An attribute stores descriptive data about the current span.

#### Scenario-based

1. **The happy path ends before operation ended with typed status can be verified. What do you return?** Compare nested and overlapping spans carefully and distinguish a dependency retry from the final request outcome. Keep the reason visible to callers.
2. **An incident shows incorrect span status. How do you recover?** Final request is marked failed even though fallback recovered. Record dependency errors in child spans and business outcomes at the parent boundary.
3. **The request shape is valid but the current release shows high-cardinality naming. What should you test?** Use stable operation names and protect any redacted identifiers in separate fields. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Choose a predictable operation name and define what work begins and ends inside the span. Attach bounded attributes such as safe tool name, model and prompt revision, and attempt number. Keep the evaluated facts attached to each work item. Record events for retries, first output, safe failure categories, or cancellation at meaningful points. Finish the span on every path and use error status when that operation actually failed. Compare nested and overlapping spans carefully and distinguish a dependency retry from the final request outcome.
2. **Upgrade the lab for a multi-tenant production deployment.** Use stable operation types and semantic conventions relevant to the runtime and installed instrumentation version. Measure local elapsed time using a monotonic clock, and use SDK-generated timestamps for interoperable spans. Set status for the operation boundary. Record sanitized codes and safe version tags. Sample and limit attributes and events. Preserve important first-token or failure evidence at stable grain. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A span describes a causally scoped operation through attributes, timed events, parent or link relationships, and status. Carefully chosen spans show work and failures without collecting every low-level detail. Attach bounded attributes such as safe tool name, model and prompt revision, and attempt number.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Missing end | Look for A span remains open after an exception. | Use a context manager or a finally block and test the failure path. |
| Intermediate | Reproduce: Incorrect span status | Look for Final request is marked failed even though fallback recovered. | Record dependency errors in child spans and business outcomes at the parent boundary. |
| Advanced | Reproduce: Clock mismatch | Look for A child timestamp looks earlier than its parent. | Diagnose clock skew and compare durations measured with a consistent local clock. |
| Debugging | Reproduce: High-cardinality naming | Look for Tool span names include arbitrary user or order identifiers. | Use stable operation names and protect any redacted identifiers in separate fields. |
| Production | Reproduce: Exception text leaks | Look for An exception event contains credentials or message payloads. | Use a safe error classification and configure content capture and exception scrubbing. |

**Solutions**

1. Build a fixture for this boundary. Use a context manager or a finally block and test the failure path. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Record dependency errors in child spans and business outcomes at the parent boundary. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Diagnose clock skew and compare durations measured with a consistent local clock. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Use stable operation names and protect any redacted identifiers in separate fields. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use a safe error classification and configure content capture and exception scrubbing. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A span represents one operation with a name, start time, end time, context, and end status.
- Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.
- What is spans? A span represents one operation with a name, start time, end time, context, and end status.
- What is the input to the lab? Operation start and safe context supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Export completed span. The output schema should let a caller distinguish it from diagnose missing end or error.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Choose a predictable operation name and define what work begins and ends inside the span → Attach bounded attributes such as safe tool name, model and prompt revision, and attempt number → Record events for retries, first output, safe failure categories, or cancellation at meaningful points → Finish the span on every path and use error status when that operation actually failed → Compare nested and overlapping spans carefully and distinguish a dependency retry from the final request outcome

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is spans?**
   - A. A span represents one operation with a name, start time, end time, context, and end status.
   - B. Operation start and safe context supply the facts the workflow evaluates.
   - C. Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.
   - D. Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
2. **What is the input to the lab?**
   - A. Time one bounded function without tracing context.
   - B. Operation start and safe context supply the facts the workflow evaluates.
   - C. Export completed span. The output schema should let a caller distinguish it from diagnose missing end or error.
   - D. A mechanic's service record distinguishes inspection, parts lookup, and installation with a start and stop time for each.
3. **What observable outcome indicates the normal path?**
   - A. Choose a predictable operation name and define what work begins and ends inside the span.
   - B. Strong diagnostic value if instrumentation avoids sensitive or redundant data.
   - C. Export completed span. The output schema should let a caller distinguish it from diagnose missing end or error.
   - D. Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.
4. **What rule decides the main branch?**
   - A. A mechanic's service record distinguishes inspection, parts lookup, and installation with a start and stop time for each.
   - B. Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
   - C. A span remains open after an exception. Use a context manager or a finally block and test the failure path.
   - D. Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.
5. **How would you explain the idea with an analogy?**
   - A. A mechanic's service record distinguishes inspection, parts lookup, and installation with a start and stop time for each.
   - B. Choose a predictable operation name and define what work begins and ends inside the span.
   - C. Time one bounded function without tracing context.
   - D. A timestamped event inside an operation, such as a retry scheduled or first content observed.
6. **What should happen before applying this operation?**
   - A. The relationship of the operation to its boundary, such as internal, client, server, producer, or consumer.
   - B. Choose a predictable operation name and define what work begins and ends inside the span.
   - C. Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
   - D. Strong diagnostic value if instrumentation avoids sensitive or redundant data.
7. **Which state or observation should the next stage receive?**
   - A. A span remains open after an exception. Use a context manager or a finally block and test the failure path.
   - B. A dynamic name reduces meaningful aggregation and can leak customer identifiers.
   - C. Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
   - D. Time one bounded function without tracing context.
8. **How does the simpler implementation work?**
   - A. Strong diagnostic value if instrumentation avoids sensitive or redundant data.
   - B. A timestamped event inside an operation, such as a retry scheduled or first content observed.
   - C. A failed dependency can coexist with a successful parent if a valid fallback completed the task.
   - D. Time one bounded function without tracing context.
9. **When would you choose the second approach?**
   - A. Strong diagnostic value if instrumentation avoids sensitive or redundant data.
   - B. A span remains open after an exception. Use a context manager or a finally block and test the failure path.
   - C. The relationship of the operation to its boundary, such as internal, client, server, producer, or consumer.
   - D. A link points to another span context. An attribute stores descriptive data about the current span.
10. **How would you diagnose missing end?**
   - A. A span represents one operation with a name, start time, end time, context, and end status.
   - B. A span remains open after an exception. Use a context manager or a finally block and test the failure path.
   - C. A timestamped event inside an operation, such as a retry scheduled or first content observed.
   - D. A dynamic name reduces meaningful aggregation and can leak customer identifiers.

#### Conceptual questions

1. What is a span event?
2. What is span kind?
3. Why not put entity IDs in a span name?
4. When should a child and root status differ?
5. How do links differ from attributes?

#### Scenario-based questions

1. The happy path ends before operation ended with typed status can be verified. What do you return?
2. An incident shows incorrect span status. How do you recover?
3. The request shape is valid but the current release shows high-cardinality naming. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A span represents one operation with a name, start time, end time, context, and end status.
2. B. Operation start and safe context supply the facts the workflow evaluates.
3. C. Export completed span. The output schema should let a caller distinguish it from diagnose missing end or error.
4. D. Duration = end − start using compatible clocks. For nested spans, parent duration includes the child's elapsed interval. Do not sum nested or parallel durations to infer end-to-end latency.
5. A. A mechanic's service record distinguishes inspection, parts lookup, and installation with a start and stop time for each.
6. B. Choose a predictable operation name and define what work begins and ends inside the span.
7. C. Record events for retries, first output, safe failure categories, or cancellation at meaningful points.
8. D. Time one bounded function without tracing context.
9. A. Strong diagnostic value if instrumentation avoids sensitive or redundant data.
10. B. A span remains open after an exception. Use a context manager or a finally block and test the failure path.

**Conceptual**

1. A timestamped event inside an operation, such as a retry scheduled or first content observed.
2. The relationship of the operation to its boundary, such as internal, client, server, producer, or consumer.
3. A dynamic name reduces meaningful aggregation and can leak customer identifiers.
4. A failed dependency can coexist with a successful parent if a valid fallback completed the task.
5. A link points to another span context. An attribute stores descriptive data about the current span.

**Scenario-based**

1. Compare nested and overlapping spans carefully and distinguish a dependency retry from the final request outcome. Keep the reason visible to callers.
2. Final request is marked failed even though fallback recovered. Record dependency errors in child spans and business outcomes at the parent boundary.
3. Use stable operation names and protect any redacted identifiers in separate fields. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review local instrumentation, spans, and exporters. [OpenTelemetry Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/).
- Read how request tracing identifiers propagate across services. [W3C Trace Context](https://www.w3.org/TR/trace-context/).
- Review relationships, span types, events, and status. [OpenTelemetry trace concepts](https://opentelemetry.io/docs/concepts/signals/traces/).
- Check current instrument and attribute definitions and stability. [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai).

---

## 8.3 Token Usage

### 1. Introduction

Token usage measures the text or model units consumed and produced by model calls.

Usage observability captures provider-reported input, output, cached input where applicable, attempt IDs, and billing metadata, then derives aggregate costs and efficiency without exposing raw content.

**Analogy.** A utility meter separately records delivered energy and discounted units, and a bill reconciles usage against the applicable rates.

> 💡 **In Hinglish**
> Input, output aur cached tokens alag track karo. Attempts duplicate count na ho aur rates versioned rakho.

### 2. Why Is It Required?

One successful agent response may include several calls for classification, retrieval, reasoning, or validation. A single prompt-length estimate misses retries, cached discounts, and actual output. Capture per-attempt provider usage, label estimates independently, and tie totals to accepted tasks so the service can explain a cost change.

### 3. Prerequisites

- Review Spans and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **deduplicate and apply rate revision** step needs.

### 4. Internal Working

1. Read the provider's usage schema and document which counters overlap, such as cached input within total input.
2. Capture usage on every attempt and distinguish actual from estimated or unknown counts, including streaming failures.
3. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
4. Compute cost from billable token categories and aggregate by request, route, and model without exposing raw content.
5. Reconcile estimates with billing reports, and track cost per verified success rather than per apparent response alone.

**Calculation or invariant.** When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Reported provider usage and attempt keys] --> B[Deduplicate and apply rate revision]
    B --> C{Usage accounting complete?}
    C -->|Yes| D[Report tokens and priced totals]
    C -->|No| E[Expose missing counts for reconciliation]
```

The first node receives **reported provider usage and attempt keys**. The **deduplicate and apply rate revision** step evaluates the state and selects a branch. Consumers can distinguish **report tokens and priced totals** from **expose missing counts for reconciliation** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Local estimator | Tokenize available text before sending a call. | Useful for planning and early checks, but may omit provider framing or hidden usage dimensions. |
| Provider usage | Record the finalized accounting payload from the called API. | Grounded per call, but some failures or early stream closes can leave it missing. |
| Billing reconciliation | Compare usage totals and effective rates against billing export. | Helps validate overall costs, though invoice adjustments and time windows introduce lag. |

### 7. Real-World Example

A fictional assistant makes one model call reporting 100 input tokens, of which 40 qualify as cached input, and 20 output tokens. A second record repeats the same attempt and is deduplicated. A different attempt lacks usage and is counted separately as unknown.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `token_usage.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
from decimal import Decimal


def run(payload):
    rates = {name: Decimal(value) for name, value in payload["rates"].items()}
    if any(not value.is_finite() or value < 0 for value in rates.values()):
        raise ValueError("rates must be finite and nonnegative")
    attempts = {}
    for row in payload["attempts"]:
        key = row["id"]
        if key in attempts and attempts[key] != row:
            raise ValueError("conflicting attempt usage")
        attempts[key] = row

    input_tokens = output_tokens = cached = missing = 0
    for row in attempts.values():
        usage = row.get("usage")
        if usage is None:
            missing += 1
            continue
        values = [usage[key] for key in ("input", "output", "cached")]
        if any(type(value) is not int or value < 0 for value in values) or values[2] > values[0]:
            raise ValueError("invalid usage")
        input_tokens += values[0]
        output_tokens += values[1]
        cached += values[2]

    cost = ((input_tokens - cached) * rates["input"] + cached * rates["cached"]
            + output_tokens * rates["output"]) / Decimal("1000000")
    return {"unique_attempts": len(attempts), "missing_usage": missing, "input": input_tokens,
            "cached_input": cached, "output": output_tokens, "illustrative_cost": format(cost, "f")}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `token_usage.json`.

```json
{
  "rates": {
    "input": "2",
    "cached": "1",
    "output": "6"
  },
  "attempts": [
    {
      "id": "m-1",
      "usage": {
        "input": 100,
        "cached": 40,
        "output": 20
      }
    },
    {
      "id": "m-1",
      "usage": {
        "input": 100,
        "cached": 40,
        "output": 20
      }
    },
    {
      "id": "m-2",
      "usage": null
    }
  ]
}
```

```powershell
Get-Content -Raw token_usage.json | .\.venv\Scripts\python.exe token_usage.py
```

Expected result:

```json
{
  "unique_attempts": 2,
  "missing_usage": 1,
  "input": 100,
  "cached_input": 40,
  "output": 20,
  "illustrative_cost": "0.00028"
}
```

Collapse the duplicate attempt and keep one separate unknown-usage row. Price 60 uncached input tokens, 40 cached input tokens, and 20 output tokens at the fictional rates. The reported cost covers known usage only and must not be treated as the final invoice total.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `token_usage_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from token_usage import run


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
Get-Content -Raw token_usage.json | .\.venv\Scripts\python.exe token_usage_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Schema | Record attempt ID, request ID, model alias and actual revision, input/output/cache fields, source of usage, and price revision. |
| Cost | Use decimal arithmetic and a per-provider tariff model. Preserve currencies, date ranges, and billing units. |
| Observability | Track tokens per request, missing usage, retries, and cost per successful task. Use permitted representative samples to diagnose excessive calls. |
| Privacy | Instrument counts and safe attributes by default. Do not put raw prompts, output text, or personal identifiers into token metrics. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Collapse the duplicate attempt and keep one separate unknown-usage row.
2. Price 60 uncached input tokens, 40 cached input tokens, and 20 output tokens at the fictional rates.
3. The reported cost covers known usage only and must not be treated as the final invoice total.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Double-counted cache | Input total and cached subset are both priced as full input. | Document overlapping counters and subtract the cached subset before pricing. |
| Duplicate completion record | A retried exporter counts one provider attempt twice. | Deduplicate with provider and attempt identity and compare repeated records. |
| Missing stream usage | A disconnected caller never receives final accounting. | Record usage as unknown and reconcile without silently assuming zero. |
| Wrong tariff | Cost changes when model pricing is updated retroactively in the report. | Persist a pricing revision and an effective time for each attempt. |
| Aggregation leakage | Raw customer identifiers appear in metric labels. | Use low-cardinality approved categories and protected trace correlation instead. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Usage observability captures provider-reported input, output, cached input where applicable, attempt IDs, and billing metadata, then derives aggregate costs and efficiency without exposing raw content. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Useful for planning and early checks, but may omit provider framing or hidden usage dimensions. **Security and maintainability.** Record attempt ID, request ID, model alias and actual revision, input/output/cache fields, source of usage, and price revision. As the workflow scales, compare this design with billing reconciliation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Local estimator | Useful for planning and early checks, but may omit provider framing or hidden usage dimensions. |
| Dynamic or distributed operation | Billing reconciliation | Helps validate overall costs, though invoice adjustments and time windows introduce lag. |

### 15. Best Practices and Common Mistakes

- Capture usage on every attempt and distinguish actual from estimated or unknown counts, including streaming failures.
- Compute cost from billable token categories and aggregate by request, route, and model without exposing raw content.
- Record usage as unknown and reconcile without silently assuming zero.
- Use low-cardinality approved categories and protected trace correlation instead.
- Record attempt ID, request ID, model alias and actual revision, input/output/cache fields, source of usage, and price revision.
- Keep expose missing counts for reconciliation visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is token usage?** Token usage measures the text or model units consumed and produced by model calls.
2. **What is the input to the lab?** Reported provider usage and attempt keys supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Report tokens and priced totals. The output schema should let a caller distinguish it from expose missing counts for reconciliation.
4. **What rule decides the main branch?** When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.
5. **How would you explain the idea with an analogy?** A utility meter separately records delivered energy and discounted units, and a bill reconciles usage against the applicable rates.

#### Intermediate

1. **What should happen before applying this operation?** Read the provider's usage schema and document which counters overlap, such as cached input within total input.
2. **Which state or observation should the next stage receive?** Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
3. **How does the simpler implementation work?** Tokenize available text before sending a call.
4. **When would you choose the second approach?** Grounded per call, but some failures or early stream closes can leave it missing.
5. **How would you diagnose double-counted cache?** Input total and cached subset are both priced as full input. Document overlapping counters and subtract the cached subset before pricing.

#### Advanced

1. **Why may output counts exceed visible response text?** Providers can report additional billable categories. Interpret according to the specific usage schema.
2. **Why distinguish provider cache hits from application response cache hits?** Provider prompt caching may still incur an inference call while serving a validated application cache hit can avoid the call.
3. **What is cost per successful task?** Total applicable attempt and service cost divided by verified successful tasks in the same eligible population.
4. **How should failed attempts be treated?** Include their reported billed usage or classify it as unknown and reconcile later.
5. **Why version the rate table?** Billable rates can change over time and historical costs need reproducible price assumptions.

#### Scenario-based

1. **The happy path ends before usage accounting complete can be verified. What do you return?** Reconcile estimates with billing reports, and track cost per verified success rather than per apparent response alone. Keep the reason visible to callers.
2. **An incident shows duplicate completion record. How do you recover?** A retried exporter counts one provider attempt twice. Deduplicate with provider and attempt identity and compare repeated records.
3. **The request shape is valid but the current release shows wrong tariff. What should you test?** Persist a pricing revision and an effective time for each attempt. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Read the provider's usage schema and document which counters overlap, such as cached input within total input. Capture usage on every attempt and distinguish actual from estimated or unknown counts, including streaming failures. Keep the evaluated facts attached to each work item. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary. Compute cost from billable token categories and aggregate by request, route, and model without exposing raw content. Reconcile estimates with billing reports, and track cost per verified success rather than per apparent response alone.
2. **Upgrade the lab for a multi-tenant production deployment.** Record attempt ID, request ID, model alias and actual revision, input/output/cache fields, source of usage, and price revision. Use decimal arithmetic and a per-provider tariff model. Preserve currencies, date ranges, and billing units. Track tokens per request, missing usage, retries, and cost per successful task. Use permitted representative samples to diagnose excessive calls. Instrument counts and safe attributes by default. Do not put raw prompts, output text, or personal identifiers into token metrics. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Usage observability captures provider-reported input, output, cached input where applicable, attempt IDs, and billing metadata, then derives aggregate costs and efficiency without exposing raw content. Capture usage on every attempt and distinguish actual from estimated or unknown counts, including streaming failures.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Double-counted cache | Look for Input total and cached subset are both priced as full input. | Document overlapping counters and subtract the cached subset before pricing. |
| Intermediate | Reproduce: Duplicate completion record | Look for A retried exporter counts one provider attempt twice. | Deduplicate with provider and attempt identity and compare repeated records. |
| Advanced | Reproduce: Missing stream usage | Look for A disconnected caller never receives final accounting. | Record usage as unknown and reconcile without silently assuming zero. |
| Debugging | Reproduce: Wrong tariff | Look for Cost changes when model pricing is updated retroactively in the report. | Persist a pricing revision and an effective time for each attempt. |
| Production | Reproduce: Aggregation leakage | Look for Raw customer identifiers appear in metric labels. | Use low-cardinality approved categories and protected trace correlation instead. |

**Solutions**

1. Build a fixture for this boundary. Document overlapping counters and subtract the cached subset before pricing. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Deduplicate with provider and attempt identity and compare repeated records. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Record usage as unknown and reconcile without silently assuming zero. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Persist a pricing revision and an effective time for each attempt. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use low-cardinality approved categories and protected trace correlation instead. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Token usage measures the text or model units consumed and produced by model calls.
- When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.
- What is token usage? Token usage measures the text or model units consumed and produced by model calls.
- What is the input to the lab? Reported provider usage and attempt keys supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Report tokens and priced totals. The output schema should let a caller distinguish it from expose missing counts for reconciliation.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Read the provider's usage schema and document which counters overlap, such as cached input within total input → Capture usage on every attempt and distinguish actual from estimated or unknown counts, including streaming failures → Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary → Compute cost from billable token categories and aggregate by request, route, and model without exposing raw content → Reconcile estimates with billing reports, and track cost per verified success rather than per apparent response alone

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is token usage?**
   - A. Token usage measures the text or model units consumed and produced by model calls.
   - B. Reported provider usage and attempt keys supply the facts the workflow evaluates.
   - C. When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.
   - D. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
2. **What is the input to the lab?**
   - A. Tokenize available text before sending a call.
   - B. Reported provider usage and attempt keys supply the facts the workflow evaluates.
   - C. Report tokens and priced totals. The output schema should let a caller distinguish it from expose missing counts for reconciliation.
   - D. A utility meter separately records delivered energy and discounted units, and a bill reconciles usage against the applicable rates.
3. **What observable outcome indicates the normal path?**
   - A. Read the provider's usage schema and document which counters overlap, such as cached input within total input.
   - B. Grounded per call, but some failures or early stream closes can leave it missing.
   - C. Report tokens and priced totals. The output schema should let a caller distinguish it from expose missing counts for reconciliation.
   - D. When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.
4. **What rule decides the main branch?**
   - A. A utility meter separately records delivered energy and discounted units, and a bill reconciles usage against the applicable rates.
   - B. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
   - C. Input total and cached subset are both priced as full input. Document overlapping counters and subtract the cached subset before pricing.
   - D. When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.
5. **How would you explain the idea with an analogy?**
   - A. A utility meter separately records delivered energy and discounted units, and a bill reconciles usage against the applicable rates.
   - B. Read the provider's usage schema and document which counters overlap, such as cached input within total input.
   - C. Tokenize available text before sending a call.
   - D. Providers can report additional billable categories. Interpret according to the specific usage schema.
6. **What should happen before applying this operation?**
   - A. Provider prompt caching may still incur an inference call while serving a validated application cache hit can avoid the call.
   - B. Read the provider's usage schema and document which counters overlap, such as cached input within total input.
   - C. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
   - D. Grounded per call, but some failures or early stream closes can leave it missing.
7. **Which state or observation should the next stage receive?**
   - A. Input total and cached subset are both priced as full input. Document overlapping counters and subtract the cached subset before pricing.
   - B. Total applicable attempt and service cost divided by verified successful tasks in the same eligible population.
   - C. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
   - D. Tokenize available text before sending a call.
8. **How does the simpler implementation work?**
   - A. Grounded per call, but some failures or early stream closes can leave it missing.
   - B. Providers can report additional billable categories. Interpret according to the specific usage schema.
   - C. Include their reported billed usage or classify it as unknown and reconcile later.
   - D. Tokenize available text before sending a call.
9. **When would you choose the second approach?**
   - A. Grounded per call, but some failures or early stream closes can leave it missing.
   - B. Input total and cached subset are both priced as full input. Document overlapping counters and subtract the cached subset before pricing.
   - C. Provider prompt caching may still incur an inference call while serving a validated application cache hit can avoid the call.
   - D. Billable rates can change over time and historical costs need reproducible price assumptions.
10. **How would you diagnose double-counted cache?**
   - A. Token usage measures the text or model units consumed and produced by model calls.
   - B. Input total and cached subset are both priced as full input. Document overlapping counters and subtract the cached subset before pricing.
   - C. Providers can report additional billable categories. Interpret according to the specific usage schema.
   - D. Total applicable attempt and service cost divided by verified successful tasks in the same eligible population.

#### Conceptual questions

1. Why may output counts exceed visible response text?
2. Why distinguish provider cache hits from application response cache hits?
3. What is cost per successful task?
4. How should failed attempts be treated?
5. Why version the rate table?

#### Scenario-based questions

1. The happy path ends before usage accounting complete can be verified. What do you return?
2. An incident shows duplicate completion record. How do you recover?
3. The request shape is valid but the current release shows wrong tariff. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Token usage measures the text or model units consumed and produced by model calls.
2. B. Reported provider usage and attempt keys supply the facts the workflow evaluates.
3. C. Report tokens and priced totals. The output schema should let a caller distinguish it from expose missing counts for reconciliation.
4. D. When cached input is a subset of input, illustrative cost = ((input − cached) × input_rate + cached × cached_rate + output × output_rate) / 1,000,000 with declared rates per million tokens. Provider tariffs may use different categories.
5. A. A utility meter separately records delivered energy and discounted units, and a bill reconciles usage against the applicable rates.
6. B. Read the provider's usage schema and document which counters overlap, such as cached input within total input.
7. C. Deduplicate by stable attempt ID and choose the correct model and pricing revision at the call boundary.
8. D. Tokenize available text before sending a call.
9. A. Grounded per call, but some failures or early stream closes can leave it missing.
10. B. Input total and cached subset are both priced as full input. Document overlapping counters and subtract the cached subset before pricing.

**Conceptual**

1. Providers can report additional billable categories. Interpret according to the specific usage schema.
2. Provider prompt caching may still incur an inference call while serving a validated application cache hit can avoid the call.
3. Total applicable attempt and service cost divided by verified successful tasks in the same eligible population.
4. Include their reported billed usage or classify it as unknown and reconcile later.
5. Billable rates can change over time and historical costs need reproducible price assumptions.

**Scenario-based**

1. Reconcile estimates with billing reports, and track cost per verified success rather than per apparent response alone. Keep the reason visible to callers.
2. A retried exporter counts one provider attempt twice. Deduplicate with provider and attempt identity and compare repeated records.
3. Persist a pricing revision and an effective time for each attempt. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Check the current definitions and stability of model usage telemetry. [OpenTelemetry GenAI conventions](https://github.com/open-telemetry/semantic-conventions-genai).
- Review why local token estimates and model-specific accounting differ. [OpenAI token counting guide](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken).
- Explore correlated model and tool execution traces. [LangSmith observability](https://docs.langchain.com/langsmith/observability).

---

## 8.4 Latency

### 1. Introduction

Latency is the elapsed time between two defined boundaries of an operation.

An agent service measures end-to-end duration and phase timing, uses percentiles to expose tail behavior, and records time to first token separately for streaming requests.

**Analogy.** A passenger distinguishes the wait for boarding from the entire trip. A bus that arrives quickly can still take a long time to reach the destination.

> 💡 **In Hinglish**
> P50 typical experience dikhata hai, P95 aur P99 slow tail dikhate hain. Streaming ke liye first useful token ka time alag count karo.

### 2. Why Is It Required?

Average latency can improve while the slowest requests become unacceptable. Streaming can lower perceived wait while total duration remains unchanged. Explicit time boundaries, counts, and route labels let operators determine whether queuing, retrieval, model warm-up, token generation, retries, or slow validation is responsible.

### 3. Prerequisites

- Review Token Usage and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **compute duration and summarize distribution** step needs.

### 4. Internal Working

1. Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary.
2. Measure queue, retrieval, provider, output validation, and other operation spans with consistent semantics.
3. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
4. Aggregate distributions over a declared cohort and window, including timeouts when measuring end-to-end behavior.
5. Correlate tail changes with traces, load, model version, and cache state, then verify any fix against repeatable workloads.

**Calculation or invariant.** For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Request and streaming timestamps] --> B[Compute duration and summarize distribution]
    B --> C{Measurements valid and comparable?}
    C -->|Yes| D[Report tail latency and TTFT coverage]
    C -->|No| E[Reject invalid timelines or expose gaps]
```

The first node receives **request and streaming timestamps**. The **compute duration and summarize distribution** step evaluates the state and selects a branch. Consumers can distinguish **report tail latency and ttft coverage** from **reject invalid timelines or expose gaps** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Per-request timing | Record durations at selected boundaries with a monotonic clock. | Useful for diagnosis and synthetic checks but needs aggregation at scale. |
| Histogram quantiles | Estimate quantiles using bucket counts or native histograms. | Aggregatable across compatible replicas, with resolution and query trade-offs. |
| Trace critical path | Use span causality to identify operations delaying the response. | Useful for parallel agents, but sampled traces are not an unbiased population by default. |

### 7. Real-World Example

A fictional library service has durations of 100, 220, 470, and 1,000 milliseconds. The nearest-rank median is 220, and P95 and P99 both select 1,000 in this tiny sample. Three responses have first-token timestamps. The missing TTFT remains missing rather than becoming zero.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `latency.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import math


def nearest(values, p):
    if not values:
        return None
    ordered = sorted(values)
    return ordered[math.ceil(p * len(ordered)) - 1]


def run(payload):
    duration, first_output = [], []
    timeouts = 0
    for row in payload["requests"]:
        start, end = row["start_ms"], row["end_ms"]
        first = row.get("first_token_ms")
        if (not math.isfinite(start) or not math.isfinite(end) or end < start
                or first is not None and not start <= first <= end):
            raise ValueError("invalid timeline")
        duration.append(end - start)
        timeouts += row.get("status") == "timeout"
        if first is not None:
            first_output.append(first - start)

    return {"requests": len(duration), "timeouts": timeouts,
            "p50_ms": nearest(duration, 0.50), "p95_ms": nearest(duration, 0.95),
            "p99_ms": nearest(duration, 0.99), "ttft_p50_ms": nearest(first_output, 0.50),
            "ttft_sample_count": len(first_output)}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `latency.json`.

```json
{
  "requests": [
    {
      "start_ms": 0,
      "end_ms": 100,
      "first_token_ms": 40,
      "status": "ok"
    },
    {
      "start_ms": 0,
      "end_ms": 220,
      "first_token_ms": 80,
      "status": "ok"
    },
    {
      "start_ms": 0,
      "end_ms": 470,
      "first_token_ms": 100,
      "status": "ok"
    },
    {
      "start_ms": 0,
      "end_ms": 1000,
      "status": "timeout"
    }
  ]
}
```

```powershell
Get-Content -Raw latency.json | .\.venv\Scripts\python.exe latency.py
```

Expected result:

```json
{
  "requests": 4,
  "timeouts": 1,
  "p50_ms": 220,
  "p95_ms": 1000,
  "p99_ms": 1000,
  "ttft_p50_ms": 80,
  "ttft_sample_count": 3
}
```

Compute one elapsed measurement for each request, including the timed-out one. First-token observations form a separate distribution of three samples. The synthetic tail percentiles select the same extreme value because the sample is small. Keep counts visible when comparing real deployments.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `latency_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from latency import run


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
Get-Content -Raw latency.json | .\.venv\Scripts\python.exe latency_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Metrics | Use seconds as the base unit for exported duration, with clear bucket choices and bounded route labels. |
| Profiling | Distinguish queue delay, retrieval, model response, time to first token, generation, validation, and retries. |
| Dashboards | Report P50/P95/P99, counts, scope, time window, and error rate together. |
| Alerts | Use meaningful service objectives and sufficient sample counts. Diagnose via authorized trace links. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Compute one elapsed measurement for each request, including the timed-out one.
2. First-token observations form a separate distribution of three samples.
3. The synthetic tail percentiles select the same extreme value because the sample is small.
4. Keep counts visible when comparing real deployments.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Mean hides a tail | Average falls while P99 rises during busy periods. | Track tail latency and workload cohorts with sample counts. |
| Quantile aggregation error | Dashboard averages P95 across replicas. | Aggregate compatible histogram buckets before estimating global quantiles. |
| TTFT counted from headers | Chart improves despite a long wait for content. | Instrument first useful streamed token and report no-token outcomes separately. |
| Timeouts dropped | Latency looks faster after more requests fail. | Include observed terminal durations and compare status mix and missing measurements. |
| Parallel span summation | Sum of tool spans exceeds actual elapsed time. | Use end-to-end timing and analyze critical path instead of summing overlapping intervals. |

### 13. Advantages and Disadvantages

**Quality and reliability.** An agent service measures end-to-end duration and phase timing, uses percentiles to expose tail behavior, and records time to first token separately for streaming requests. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Useful for diagnosis and synthetic checks but needs aggregation at scale. **Security and maintainability.** Use seconds as the base unit for exported duration, with clear bucket choices and bounded route labels. As the workflow scales, compare this design with trace critical path using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Per-request timing | Useful for diagnosis and synthetic checks but needs aggregation at scale. |
| Dynamic or distributed operation | Trace critical path | Useful for parallel agents, but sampled traces are not an unbiased population by default. |

### 15. Best Practices and Common Mistakes

- Measure queue, retrieval, provider, output validation, and other operation spans with consistent semantics.
- Aggregate distributions over a declared cohort and window, including timeouts when measuring end-to-end behavior.
- Instrument first useful streamed token and report no-token outcomes separately.
- Use end-to-end timing and analyze critical path instead of summing overlapping intervals.
- Use seconds as the base unit for exported duration, with clear bucket choices and bounded route labels.
- Keep reject invalid timelines or expose gaps visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is latency?** Latency is the elapsed time between two defined boundaries of an operation.
2. **What is the input to the lab?** Request and streaming timestamps supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Report tail latency and TTFT coverage. The output schema should let a caller distinguish it from reject invalid timelines or expose gaps.
4. **What rule decides the main branch?** For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.
5. **How would you explain the idea with an analogy?** A passenger distinguishes the wait for boarding from the entire trip. A bus that arrives quickly can still take a long time to reach the destination.

#### Intermediate

1. **What should happen before applying this operation?** Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary.
2. **Which state or observation should the next stage receive?** Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
3. **How does the simpler implementation work?** Record durations at selected boundaries with a monotonic clock.
4. **When would you choose the second approach?** Aggregatable across compatible replicas, with resolution and query trade-offs.
5. **How would you diagnose mean hides a tail?** Average falls while P99 rises during busy periods. Track tail latency and workload cohorts with sample counts.

#### Advanced

1. **What does P95 describe?** A distribution value near or below which 95 percent of observations fall under the selected estimator.
2. **Why not average per-host quantiles?** Quantiles are nonlinear, and hosts may have different request counts and distributions.
3. **How does TTFT differ from end-to-end latency?** TTFT measures time to the first useful output, while end-to-end duration includes all streaming and finalization.
4. **What is a critical path?** The dependency chain whose duration limits completion, including work that cannot overlap in the execution.
5. **Which clock should measure local elapsed time?** A monotonic clock avoids jumps from wall-clock corrections.

#### Scenario-based

1. **The happy path ends before measurements valid and comparable can be verified. What do you return?** Correlate tail changes with traces, load, model version, and cache state, then verify any fix against repeatable workloads. Keep the reason visible to callers.
2. **An incident shows quantile aggregation error. How do you recover?** Dashboard averages P95 across replicas. Aggregate compatible histogram buckets before estimating global quantiles.
3. **The request shape is valid but the current release shows timeouts dropped. What should you test?** Include observed terminal durations and compare status mix and missing measurements. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary. Measure queue, retrieval, provider, output validation, and other operation spans with consistent semantics. Keep the evaluated facts attached to each work item. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers. Aggregate distributions over a declared cohort and window, including timeouts when measuring end-to-end behavior. Correlate tail changes with traces, load, model version, and cache state, then verify any fix against repeatable workloads.
2. **Upgrade the lab for a multi-tenant production deployment.** Use seconds as the base unit for exported duration, with clear bucket choices and bounded route labels. Distinguish queue delay, retrieval, model response, time to first token, generation, validation, and retries. Report P50/P95/P99, counts, scope, time window, and error rate together. Use meaningful service objectives and sufficient sample counts. Diagnose via authorized trace links. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “An agent service measures end-to-end duration and phase timing, uses percentiles to expose tail behavior, and records time to first token separately for streaming requests. Measure queue, retrieval, provider, output validation, and other operation spans with consistent semantics.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Mean hides a tail | Look for Average falls while P99 rises during busy periods. | Track tail latency and workload cohorts with sample counts. |
| Intermediate | Reproduce: Quantile aggregation error | Look for Dashboard averages P95 across replicas. | Aggregate compatible histogram buckets before estimating global quantiles. |
| Advanced | Reproduce: TTFT counted from headers | Look for Chart improves despite a long wait for content. | Instrument first useful streamed token and report no-token outcomes separately. |
| Debugging | Reproduce: Timeouts dropped | Look for Latency looks faster after more requests fail. | Include observed terminal durations and compare status mix and missing measurements. |
| Production | Reproduce: Parallel span summation | Look for Sum of tool spans exceeds actual elapsed time. | Use end-to-end timing and analyze critical path instead of summing overlapping intervals. |

**Solutions**

1. Build a fixture for this boundary. Track tail latency and workload cohorts with sample counts. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Aggregate compatible histogram buckets before estimating global quantiles. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Instrument first useful streamed token and report no-token outcomes separately. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Include observed terminal durations and compare status mix and missing measurements. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use end-to-end timing and analyze critical path instead of summing overlapping intervals. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Latency is the elapsed time between two defined boundaries of an operation.
- For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.
- What is latency? Latency is the elapsed time between two defined boundaries of an operation.
- What is the input to the lab? Request and streaming timestamps supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Report tail latency and TTFT coverage. The output schema should let a caller distinguish it from reject invalid timelines or expose gaps.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary → Measure queue, retrieval, provider, output validation, and other operation spans with consistent semantics → Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers → Aggregate distributions over a declared cohort and window, including timeouts when measuring end-to-end behavior → Correlate tail changes with traces, load, model version, and cache state, then verify any fix against repeatable workloads

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is latency?**
   - A. Latency is the elapsed time between two defined boundaries of an operation.
   - B. Request and streaming timestamps supply the facts the workflow evaluates.
   - C. For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.
   - D. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
2. **What is the input to the lab?**
   - A. Record durations at selected boundaries with a monotonic clock.
   - B. Request and streaming timestamps supply the facts the workflow evaluates.
   - C. Report tail latency and TTFT coverage. The output schema should let a caller distinguish it from reject invalid timelines or expose gaps.
   - D. A passenger distinguishes the wait for boarding from the entire trip. A bus that arrives quickly can still take a long time to reach the destination.
3. **What observable outcome indicates the normal path?**
   - A. Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary.
   - B. Aggregatable across compatible replicas, with resolution and query trade-offs.
   - C. Report tail latency and TTFT coverage. The output schema should let a caller distinguish it from reject invalid timelines or expose gaps.
   - D. For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.
4. **What rule decides the main branch?**
   - A. A passenger distinguishes the wait for boarding from the entire trip. A bus that arrives quickly can still take a long time to reach the destination.
   - B. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
   - C. Average falls while P99 rises during busy periods. Track tail latency and workload cohorts with sample counts.
   - D. For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.
5. **How would you explain the idea with an analogy?**
   - A. A passenger distinguishes the wait for boarding from the entire trip. A bus that arrives quickly can still take a long time to reach the destination.
   - B. Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary.
   - C. Record durations at selected boundaries with a monotonic clock.
   - D. A distribution value near or below which 95 percent of observations fall under the selected estimator.
6. **What should happen before applying this operation?**
   - A. Quantiles are nonlinear, and hosts may have different request counts and distributions.
   - B. Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary.
   - C. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
   - D. Aggregatable across compatible replicas, with resolution and query trade-offs.
7. **Which state or observation should the next stage receive?**
   - A. Average falls while P99 rises during busy periods. Track tail latency and workload cohorts with sample counts.
   - B. TTFT measures time to the first useful output, while end-to-end duration includes all streaming and finalization.
   - C. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
   - D. Record durations at selected boundaries with a monotonic clock.
8. **How does the simpler implementation work?**
   - A. Aggregatable across compatible replicas, with resolution and query trade-offs.
   - B. A distribution value near or below which 95 percent of observations fall under the selected estimator.
   - C. The dependency chain whose duration limits completion, including work that cannot overlap in the execution.
   - D. Record durations at selected boundaries with a monotonic clock.
9. **When would you choose the second approach?**
   - A. Aggregatable across compatible replicas, with resolution and query trade-offs.
   - B. Average falls while P99 rises during busy periods. Track tail latency and workload cohorts with sample counts.
   - C. Quantiles are nonlinear, and hosts may have different request counts and distributions.
   - D. A monotonic clock avoids jumps from wall-clock corrections.
10. **How would you diagnose mean hides a tail?**
   - A. Latency is the elapsed time between two defined boundaries of an operation.
   - B. Average falls while P99 rises during busy periods. Track tail latency and workload cohorts with sample counts.
   - C. A distribution value near or below which 95 percent of observations fall under the selected estimator.
   - D. TTFT measures time to the first useful output, while end-to-end duration includes all streaming and finalization.

#### Conceptual questions

1. What does P95 describe?
2. Why not average per-host quantiles?
3. How does TTFT differ from end-to-end latency?
4. What is a critical path?
5. Which clock should measure local elapsed time?

#### Scenario-based questions

1. The happy path ends before measurements valid and comparable can be verified. What do you return?
2. An incident shows quantile aggregation error. How do you recover?
3. The request shape is valid but the current release shows timeouts dropped. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Latency is the elapsed time between two defined boundaries of an operation.
2. B. Request and streaming timestamps supply the facts the workflow evaluates.
3. C. Report tail latency and TTFT coverage. The output schema should let a caller distinguish it from reject invalid timelines or expose gaps.
4. D. For sorted n elapsed durations, nearest-rank percentile p is the element at one-based rank ceil(p × n). TTFT = first useful token time − ingress time. Histogram quantiles may differ because they estimate from bucket counts.
5. A. A passenger distinguishes the wait for boarding from the entire trip. A bus that arrives quickly can still take a long time to reach the destination.
6. B. Define ingress-to-terminal end-to-end timing with monotonic elapsed clocks at the relevant boundary.
7. C. Capture time to first token (TTFT) at the first useful streamed output, and distinguish time to first byte or headers.
8. D. Record durations at selected boundaries with a monotonic clock.
9. A. Aggregatable across compatible replicas, with resolution and query trade-offs.
10. B. Average falls while P99 rises during busy periods. Track tail latency and workload cohorts with sample counts.

**Conceptual**

1. A distribution value near or below which 95 percent of observations fall under the selected estimator.
2. Quantiles are nonlinear, and hosts may have different request counts and distributions.
3. TTFT measures time to the first useful output, while end-to-end duration includes all streaming and finalization.
4. The dependency chain whose duration limits completion, including work that cannot overlap in the execution.
5. A monotonic clock avoids jumps from wall-clock corrections.

**Scenario-based**

1. Correlate tail changes with traces, load, model version, and cache state, then verify any fix against repeatable workloads. Keep the reason visible to callers.
2. Dashboard averages P95 across replicas. Aggregate compatible histogram buckets before estimating global quantiles.
3. Include observed terminal durations and compare status mix and missing measurements. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Capture consistent observation boundaries and measurement attributes. [OpenTelemetry Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/).
- Review distribution and quantile estimation. [Prometheus histograms](https://prometheus.io/docs/practices/histograms/).
- Relate latency to traffic, errors, and saturation. [Google SRE monitoring](https://sre.google/sre-book/monitoring-distributed-systems/).

---

## 8.5 Tool Logs

### 1. Introduction

Tool logs are structured events describing what happened around a tool operation.

A safe tool record captures the action identity, dispatch stage, correlation, attempt, elapsed time, and normalized outcome while excluding sensitive request and result payloads.

**Analogy.** A workshop incident log records which device check failed and when, without copying private details from the full discussion.

> 💡 **In Hinglish**
> Tool logs mein useful fields rakho: tool, attempt, time, reason aur correlation. Secrets aur raw payload mat likho.

### 2. Why Is It Required?

When an agent retries a tool or declines a request, a final answer rarely reveals what happened. Structured logs explain which step was attempted, blocked, retried, or confirmed. Unfiltered logging can leak credentials and personal data, so decide exactly which safe fields are emitted before the collection boundary.

### 3. Prerequisites

- Review Latency and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **validate and project safe log record** step needs.

### 4. Internal Working

1. Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation.
2. Use request and trace context from the runtime, and stable invocation and attempt IDs from the trusted execution layer.
3. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
4. Emit one structured record at meaningful transitions with severity and correlation chosen by policy.
5. Enforce access, retention, volume limits, and deletion at the log backend, and test that denied fields never appear.

**Calculation or invariant.** Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Tool event and allowed metadata] --> B[Validate and project safe log record]
    B --> C{Projection safe and useful?}
    C -->|Yes| D[Emit structured correlated event]
    C -->|No| E[Drop unsafe or malformed fields]
```

The first node receives **tool event and allowed metadata**. The **validate and project safe log record** step evaluates the state and selects a branch. Consumers can distinguish **emit structured correlated event** from **drop unsafe or malformed fields** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Plain text | Print a brief safe human-facing message. | Adequate for a tiny script, but parsing and correlation degrade quickly. |
| Structured logs | Emit bounded JSON records with stable reason codes and request context. | Queryable and joinable across tools, with schema and retention work. |
| Trace-correlated events | Attach important tool events to spans and preserve searchable logs for operational diagnosis. | Connects causality, but both sinks need capture and access controls. |

### 7. Real-World Example

A fictional room-status tool emits an error for a timeout. The inbound fixture contains raw fields that stand in for sensitive material. The log emitter produces a safe code, elapsed time, attempt, and synthetic correlation references and ignores raw arguments and replies.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `tool_logs.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import re

TOOLS = {"catalog_lookup", "room_status"}
REASONS = {"ok", "timeout", "denied", "invalid_input", "effect_unknown"}


def checked_id(value):
    if not isinstance(value, str) or not re.fullmatch(r"[a-zA-Z0-9-]{1,40}", value):
        raise ValueError("invalid fixture ID")
    return value


def run(payload):
    tool, reason = payload["tool"], payload["reason"]
    attempt, elapsed = payload["attempt"], payload["elapsed_ms"]
    if tool not in TOOLS or reason not in REASONS:
        raise ValueError("unregistered tool event")
    if type(attempt) is not int or attempt < 1 or type(elapsed) is not int or elapsed < 0:
        raise ValueError("invalid attempt or duration")
    return {"event": "tool.finished", "tool": tool, "reason": reason,
            "level": "INFO" if reason == "ok" else "WARNING",
            "trace_id": checked_id(payload["trace_id"]),
            "request_id": checked_id(payload["request_id"]),
            "attempt": attempt, "elapsed_ms": elapsed}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `tool_logs.json`.

```json
{
  "tool": "room_status",
  "reason": "timeout",
  "trace_id": "trace-012",
  "request_id": "room-456",
  "attempt": 2,
  "elapsed_ms": 70,
  "raw_arguments": "synthetic-pii-marker",
  "raw_result": "synthetic-secret-marker"
}
```

```powershell
Get-Content -Raw tool_logs.json | .\.venv\Scripts\python.exe tool_logs.py
```

Expected result:

```json
{
  "event": "tool.finished",
  "tool": "room_status",
  "reason": "timeout",
  "level": "WARNING",
  "trace_id": "trace-012",
  "request_id": "room-456",
  "attempt": 2,
  "elapsed_ms": 70
}
```

Validate controlled codes, an attempt count, and the synthetic context IDs. Emit only explicitly selected fields. The two raw fixture markers never appear in the result. In a real service, correlation IDs should be generated or validated by trusted infrastructure rather than copied from arbitrary user text.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `tool_logs_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from tool_logs import run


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
Get-Content -Raw tool_logs.json | .\.venv\Scripts\python.exe tool_logs_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Schema | Version event shape, severity, operation name, normalized code, timing unit, and safe trace and request correlation. |
| Privacy | Use restricted access, short retention for noisy detail, and inline projection before export. Filter and verify collector rules for defense in depth. |
| Analysis | Connect error rates and tool latency to run and deployment versions. Use immutable attempt IDs in controlled logs rather than metric labels. |
| Response | Document how engineers find evidence for timeouts, retries, blocked proposals, and uncertain effects. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Validate controlled codes, an attempt count, and the synthetic context IDs.
2. Emit only explicitly selected fields.
3. The two raw fixture markers never appear in the result.
4. In a real service, correlation IDs should be generated or validated by trusted infrastructure rather than copied from arbitrary user text.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Payload leakage | Raw message or credential-like fixture appears in log storage. | Remove arbitrary fields at emission and add absence tests with harmless markers. |
| Unstructured vendor error | Changing exception wording breaks alerts and may expose data. | Map to stable codes with secure operator access to adjudicated detail. |
| Uncorrelated retries | A support analyst cannot connect two calls to one request. | Carry common trace and request IDs plus distinct attempt metadata. |
| Excess logs | High-volume loops overwhelm storage and obscure severe incidents. | Bound repeated records, sample with policy, and rely on counters for totals. |
| Unknown effect hidden | Timeout is logged as no mutation despite an uncertain downstream commit. | Use an explicit unknown-effect classification and reconcile the outcome. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A safe tool record captures the action identity, dispatch stage, correlation, attempt, elapsed time, and normalized outcome while excluding sensitive request and result payloads. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Adequate for a tiny script, but parsing and correlation degrade quickly. **Security and maintainability.** Version event shape, severity, operation name, normalized code, timing unit, and safe trace and request correlation. As the workflow scales, compare this design with trace-correlated events using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Plain text | Adequate for a tiny script, but parsing and correlation degrade quickly. |
| Dynamic or distributed operation | Trace-correlated events | Connects causality, but both sinks need capture and access controls. |

### 15. Best Practices and Common Mistakes

- Use request and trace context from the runtime, and stable invocation and attempt IDs from the trusted execution layer.
- Emit one structured record at meaningful transitions with severity and correlation chosen by policy.
- Carry common trace and request IDs plus distinct attempt metadata.
- Use an explicit unknown-effect classification and reconcile the outcome.
- Version event shape, severity, operation name, normalized code, timing unit, and safe trace and request correlation.
- Keep drop unsafe or malformed fields visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is tool logs?** Tool logs are structured events describing what happened around a tool operation.
2. **What is the input to the lab?** Tool event and allowed metadata supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Emit structured correlated event. The output schema should let a caller distinguish it from drop unsafe or malformed fields.
4. **What rule decides the main branch?** Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.
5. **How would you explain the idea with an analogy?** A workshop incident log records which device check failed and when, without copying private details from the full discussion.

#### Intermediate

1. **What should happen before applying this operation?** Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation.
2. **Which state or observation should the next stage receive?** Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
3. **How does the simpler implementation work?** Print a brief safe human-facing message.
4. **When would you choose the second approach?** Queryable and joinable across tools, with schema and retention work.
5. **How would you diagnose payload leakage?** Raw message or credential-like fixture appears in log storage. Remove arbitrary fields at emission and add absence tests with harmless markers.

#### Advanced

1. **Why choose an allowlist?** New or unexpected fields default to unlogged, reducing accidental collection.
2. **How do logs and spans differ?** A log records a discrete event, while a span describes the full interval and causal context of an operation.
3. **What is structured severity?** A consistent level derived from known operating conditions rather than user-controlled text.
4. **Are redacted fields always harmless?** Correlation and metadata can still reveal sensitive relationships and need access and retention controls.
5. **What belongs in an audit log?** Verified actor and effect metadata required by policy, in a dedicated protected stream with retention and integrity controls.

#### Scenario-based

1. **The happy path ends before projection safe and useful can be verified. What do you return?** Enforce access, retention, volume limits, and deletion at the log backend, and test that denied fields never appear. Keep the reason visible to callers.
2. **An incident shows unstructured vendor error. How do you recover?** Changing exception wording breaks alerts and may expose data. Map to stable codes with secure operator access to adjudicated detail.
3. **The request shape is valid but the current release shows excess logs. What should you test?** Bound repeated records, sample with policy, and rely on counters for totals. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation. Use request and trace context from the runtime, and stable invocation and attempt IDs from the trusted execution layer. Keep the evaluated facts attached to each work item. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers. Emit one structured record at meaningful transitions with severity and correlation chosen by policy. Enforce access, retention, volume limits, and deletion at the log backend, and test that denied fields never appear.
2. **Upgrade the lab for a multi-tenant production deployment.** Version event shape, severity, operation name, normalized code, timing unit, and safe trace and request correlation. Use restricted access, short retention for noisy detail, and inline projection before export. Filter and verify collector rules for defense in depth. Connect error rates and tool latency to run and deployment versions. Use immutable attempt IDs in controlled logs rather than metric labels. Document how engineers find evidence for timeouts, retries, blocked proposals, and uncertain effects. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A safe tool record captures the action identity, dispatch stage, correlation, attempt, elapsed time, and normalized outcome while excluding sensitive request and result payloads. Use request and trace context from the runtime, and stable invocation and attempt IDs from the trusted execution layer.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Payload leakage | Look for Raw message or credential-like fixture appears in log storage. | Remove arbitrary fields at emission and add absence tests with harmless markers. |
| Intermediate | Reproduce: Unstructured vendor error | Look for Changing exception wording breaks alerts and may expose data. | Map to stable codes with secure operator access to adjudicated detail. |
| Advanced | Reproduce: Uncorrelated retries | Look for A support analyst cannot connect two calls to one request. | Carry common trace and request IDs plus distinct attempt metadata. |
| Debugging | Reproduce: Excess logs | Look for High-volume loops overwhelm storage and obscure severe incidents. | Bound repeated records, sample with policy, and rely on counters for totals. |
| Production | Reproduce: Unknown effect hidden | Look for Timeout is logged as no mutation despite an uncertain downstream commit. | Use an explicit unknown-effect classification and reconcile the outcome. |

**Solutions**

1. Build a fixture for this boundary. Remove arbitrary fields at emission and add absence tests with harmless markers. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Map to stable codes with secure operator access to adjudicated detail. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Carry common trace and request IDs plus distinct attempt metadata. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Bound repeated records, sample with policy, and rely on counters for totals. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use an explicit unknown-effect classification and reconcile the outcome. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Tool logs are structured events describing what happened around a tool operation.
- Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.
- What is tool logs? Tool logs are structured events describing what happened around a tool operation.
- What is the input to the lab? Tool event and allowed metadata supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Emit structured correlated event. The output schema should let a caller distinguish it from drop unsafe or malformed fields.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation → Use request and trace context from the runtime, and stable invocation and attempt IDs from the trusted execution layer → Project an allowlist of safe fields → Emit one structured record at meaningful transitions with severity and correlation chosen by policy → Enforce access, retention, volume limits, and deletion at the log backend, and test that denied fields never appear

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is tool logs?**
   - A. Tool logs are structured events describing what happened around a tool operation.
   - B. Tool event and allowed metadata supply the facts the workflow evaluates.
   - C. Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.
   - D. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
2. **What is the input to the lab?**
   - A. Print a brief safe human-facing message.
   - B. Tool event and allowed metadata supply the facts the workflow evaluates.
   - C. Emit structured correlated event. The output schema should let a caller distinguish it from drop unsafe or malformed fields.
   - D. A workshop incident log records which device check failed and when, without copying private details from the full discussion.
3. **What observable outcome indicates the normal path?**
   - A. Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation.
   - B. Queryable and joinable across tools, with schema and retention work.
   - C. Emit structured correlated event. The output schema should let a caller distinguish it from drop unsafe or malformed fields.
   - D. Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.
4. **What rule decides the main branch?**
   - A. A workshop incident log records which device check failed and when, without copying private details from the full discussion.
   - B. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
   - C. Raw message or credential-like fixture appears in log storage. Remove arbitrary fields at emission and add absence tests with harmless markers.
   - D. Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.
5. **How would you explain the idea with an analogy?**
   - A. A workshop incident log records which device check failed and when, without copying private details from the full discussion.
   - B. Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation.
   - C. Print a brief safe human-facing message.
   - D. New or unexpected fields default to unlogged, reducing accidental collection.
6. **What should happen before applying this operation?**
   - A. A log records a discrete event, while a span describes the full interval and causal context of an operation.
   - B. Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation.
   - C. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
   - D. Queryable and joinable across tools, with schema and retention work.
7. **Which state or observation should the next stage receive?**
   - A. Raw message or credential-like fixture appears in log storage. Remove arbitrary fields at emission and add absence tests with harmless markers.
   - B. A consistent level derived from known operating conditions rather than user-controlled text.
   - C. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
   - D. Print a brief safe human-facing message.
8. **How does the simpler implementation work?**
   - A. Queryable and joinable across tools, with schema and retention work.
   - B. New or unexpected fields default to unlogged, reducing accidental collection.
   - C. Correlation and metadata can still reveal sensitive relationships and need access and retention controls.
   - D. Print a brief safe human-facing message.
9. **When would you choose the second approach?**
   - A. Queryable and joinable across tools, with schema and retention work.
   - B. Raw message or credential-like fixture appears in log storage. Remove arbitrary fields at emission and add absence tests with harmless markers.
   - C. A log records a discrete event, while a span describes the full interval and causal context of an operation.
   - D. Verified actor and effect metadata required by policy, in a dedicated protected stream with retention and integrity controls.
10. **How would you diagnose payload leakage?**
   - A. Tool logs are structured events describing what happened around a tool operation.
   - B. Raw message or credential-like fixture appears in log storage. Remove arbitrary fields at emission and add absence tests with harmless markers.
   - C. New or unexpected fields default to unlogged, reducing accidental collection.
   - D. A consistent level derived from known operating conditions rather than user-controlled text.

#### Conceptual questions

1. Why choose an allowlist?
2. How do logs and spans differ?
3. What is structured severity?
4. Are redacted fields always harmless?
5. What belongs in an audit log?

#### Scenario-based questions

1. The happy path ends before projection safe and useful can be verified. What do you return?
2. An incident shows unstructured vendor error. How do you recover?
3. The request shape is valid but the current release shows excess logs. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Tool logs are structured events describing what happened around a tool operation.
2. B. Tool event and allowed metadata supply the facts the workflow evaluates.
3. C. Emit structured correlated event. The output schema should let a caller distinguish it from drop unsafe or malformed fields.
4. D. Use allowlisted keys and validated bounded values from trusted instrumentation. When a field is new or unclassified, omit it by default. Do not treat redaction patterns as the only control over arbitrary payloads.
5. A. A workshop incident log records which device check failed and when, without copying private details from the full discussion.
6. B. Define event names for proposals, validation failures, authorized dispatch, completion, retries, and reconciliation.
7. C. Project an allowlist of safe fields. Convert errors to stable codes and avoid raw prompts, arguments, results, credentials, or personal identifiers.
8. D. Print a brief safe human-facing message.
9. A. Queryable and joinable across tools, with schema and retention work.
10. B. Raw message or credential-like fixture appears in log storage. Remove arbitrary fields at emission and add absence tests with harmless markers.

**Conceptual**

1. New or unexpected fields default to unlogged, reducing accidental collection.
2. A log records a discrete event, while a span describes the full interval and causal context of an operation.
3. A consistent level derived from known operating conditions rather than user-controlled text.
4. Correlation and metadata can still reveal sensitive relationships and need access and retention controls.
5. Verified actor and effect metadata required by policy, in a dedicated protected stream with retention and integrity controls.

**Scenario-based**

1. Enforce access, retention, volume limits, and deletion at the log backend, and test that denied fields never appear. Keep the reason visible to callers.
2. Changing exception wording breaks alerts and may expose data. Map to stable codes with secure operator access to adjudicated detail.
3. Bound repeated records, sample with policy, and rely on counters for totals. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Capture consistent observation boundaries and measurement attributes. [OpenTelemetry Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/).
- Review distribution and quantile estimation. [Prometheus histograms](https://prometheus.io/docs/practices/histograms/).
- Review data exclusion, protection, and event design. [OWASP logging guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html).
- Configure logging at the application boundary. [Python logging HOWTO](https://docs.python.org/3/howto/logging.html).

---

## 8.6 Execution Replays

### 1. Introduction

An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.

A replay can inspect checkpoints, rerun pure stages against immutable fixtures, or fork into an isolated debug run. The mode must explicitly bound effectful operations and what counts as a matching result.

**Analogy.** A game referee reviews a recording to understand a ruling. A rehearsal uses the recording's facts without changing the original match.

> 💡 **In Hinglish**
> Replay mein recorded observations use karo. Real side effects dobara mat chalao.

### 2. Why Is It Required?

Logs can identify a failed run but not always reproduce the state immediately before the error. A safe replay can isolate whether the cause was source revision, tool result, prompt change, or a state transition. Re-executing real calls risks duplicate changes and unreliable comparisons, so use mock or recorded adapters with explicit missing-fixture behavior.

### 3. Prerequisites

- Review Tool Logs and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **resolve bounded recorded operations** step needs.

### 4. Internal Working

1. Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references.
2. Choose inspection, dry replay, or a controlled fixture-based fork and document which effects can be simulated.
3. Authorize the replay artifact and load recorded observations and their input and operation identity.
4. Run pure transitions using recorded results, fail on missing or mismatched fixtures, and avoid fallback to live tools.
5. Compare stable output fields, explain divergences, and save the smallest permitted replay for a regression test.

**Calculation or invariant.** An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Versioned replay manifest and checkpoint] --> B[Resolve bounded recorded operations]
    B --> C{Fixture and version agree?}
    C -->|Yes| D[Recompute pure output and compare]
    C -->|No| E[Report mismatch without live fallback]
```

The first node receives **versioned replay manifest and checkpoint**. The **resolve bounded recorded operations** step evaluates the state and selects a branch. Consumers can distinguish **recompute pure output and compare** from **report mismatch without live fallback** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Checkpoint inspection | Read recorded state without executing workflow nodes. | Safest for diagnosis, but cannot test changed decision code. |
| Dry fixture replay | Rerun pure nodes and replay stored tool observations. | Reproducible and suitable for CI if versions and fixture coverage are sufficient. |
| Isolated branch replay | Fork at a checkpoint and test an alternate implementation or decision. | Helps diagnose contested paths, but operation effects and privacy still need isolation. |

### 7. Real-World Example

A fictional room workflow reads a recorded R-01 status, then formats a result. The replay verifies the request matches the fixture and the graph revision. A checkpoint after recorded retrieval allows the pure compose step to be rerun without re-reading the recording or performing a live request.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `execution_replays.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def retrieve_fixture(payload):
    if payload["manifest"]["graph_revision"] != payload["graph_revision"]:
        return {"status": "version_mismatch"}
    for row in payload["recorded_calls"]:
        if row["tool"] == "room_status" and row["args"] == {"room": payload["room"]}:
            return {"status": "fixture_found", "room_status": row["result"]["room_status"]}
    return {"status": "fixture_missing"}


def compose(result):
    if result["status"] != "fixture_found":
        return result
    return {"status": "reproduced", "answer": result["room_status"],
            "source": "recorded_fixture"}


def run(payload):
    return compose(retrieve_fixture(payload))

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `execution_replays.json`.

```json
{
  "manifest": {
    "graph_revision": "room-v2"
  },
  "graph_revision": "room-v2",
  "room": "R-01",
  "recorded_calls": [
    {
      "tool": "room_status",
      "args": {
        "room": "R-01"
      },
      "result": {
        "room_status": "available"
      }
    }
  ]
}
```

```powershell
Get-Content -Raw execution_replays.json | .\.venv\Scripts\python.exe execution_replays.py
```

Expected result:

```json
{
  "status": "reproduced",
  "answer": "available",
  "source": "recorded_fixture"
}
```

Confirm the requested graph revision matches the manifest. Match recorded input against the room-status tool identity and arguments. The approved observation is the only source for composing the answer. A missing fixture remains missing even if a live service could answer.

### 9. Framework-Based Implementation

Use LangGraph `1.3.5` to demonstrate replaying from a checkpoint before a pure compose node. Save as `execution_replays_graph.py`. The in-memory checkpointer is only for this local example. [LangGraph time travel](https://docs.langchain.com/oss/python/langgraph/use-time-travel) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from execution_replays import compose, retrieve_fixture


class State(TypedDict, total=False):
    payload: dict
    observation: dict
    result: dict


def format_reply(state: State) -> dict:
    return {"result": compose(state["observation"])}


def run(payload: dict) -> dict:
    reads: list[str] = []

    def fetch(state: State) -> dict:
        reads.append("recorded_fixture")
        return {"observation": retrieve_fixture(state["payload"])}

    builder = StateGraph(State)
    builder.add_node("fetch", fetch)
    builder.add_node("compose", format_reply)
    builder.add_edge(START, "fetch")
    builder.add_edge("fetch", "compose")
    builder.add_edge("compose", END)
    graph = builder.compile(checkpointer=InMemorySaver())
    config = {"configurable": {"thread_id": "fictional-room-replay"}}
    original = graph.invoke({"payload": payload}, config)["result"]
    snapshot = next(item for item in graph.get_state_history(config)
                    if item.next == ("compose",))
    replayed = graph.invoke(None, snapshot.config)["result"]
    assert reads == ["recorded_fixture"]
    assert original == replayed
    return replayed


if __name__ == "__main__":
    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw execution_replays.json | .\.venv\Scripts\python.exe execution_replays_graph.py
```

The program proves that the replay began after the recorded retrieval node and only repeated the pure compose step. A different checkpoint could rerun downstream operations according to graph semantics, so only replay from approved boundaries.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Manifest | Store run version, artifact reference revisions, checkpoint locator, fixture provenance, and authorized scope. |
| Isolation | Route replay through mock services and a no-network execution boundary where appropriate. |
| Storage | Keep replay artifacts permissioned and time-limited, with separate access from aggregate metrics. |
| Debugging | Compare divergence by node and correlate the original trace and replay report without exposing raw prompts. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Confirm the requested graph revision matches the manifest.
2. Match recorded input against the room-status tool identity and arguments.
3. The approved observation is the only source for composing the answer.
4. A missing fixture remains missing even if a live service could answer.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Live fallback | A missing fixture causes a real tool call. | Use a dedicated offline adapter registry and fail closed on misses. |
| Version skew | Replay uses a prompt, corpus, or model revision different from the original. | Pin a replay manifest and separate intentional experiment changes from baseline reproduction. |
| Sensitive checkpoint | Serialized state contains raw messages or credentials. | Minimize captured state and enforce retrieval authorization, redaction, and retention. |
| Non-deterministic fields | Random IDs or timestamps make valid replays look different. | Compare stable field projections and record injected clock and seed when meaningful. |
| Duplicate resume | Running from a checkpoint repeats an already completed mutation. | Reuse effect records only or prohibit work that cannot be safely replayed. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A replay can inspect checkpoints, rerun pure stages against immutable fixtures, or fork into an isolated debug run. The mode must explicitly bound effectful operations and what counts as a matching result. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Safest for diagnosis, but cannot test changed decision code. **Security and maintainability.** Store run version, artifact reference revisions, checkpoint locator, fixture provenance, and authorized scope. As the workflow scales, compare this design with isolated branch replay using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Checkpoint inspection | Safest for diagnosis, but cannot test changed decision code. |
| Dynamic or distributed operation | Isolated branch replay | Helps diagnose contested paths, but operation effects and privacy still need isolation. |

### 15. Best Practices and Common Mistakes

- Choose inspection, dry replay, or a controlled fixture-based fork and document which effects can be simulated.
- Run pure transitions using recorded results, fail on missing or mismatched fixtures, and avoid fallback to live tools.
- Minimize captured state and enforce retrieval authorization, redaction, and retention.
- Reuse effect records only or prohibit work that cannot be safely replayed.
- Store run version, artifact reference revisions, checkpoint locator, fixture provenance, and authorized scope.
- Keep report mismatch without live fallback visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is execution replays?** An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.
2. **What is the input to the lab?** Versioned replay manifest and checkpoint supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Recompute pure output and compare. The output schema should let a caller distinguish it from report mismatch without live fallback.
4. **What rule decides the main branch?** An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.
5. **How would you explain the idea with an analogy?** A game referee reviews a recording to understand a ruling. A rehearsal uses the recording's facts without changing the original match.

#### Intermediate

1. **What should happen before applying this operation?** Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references.
2. **Which state or observation should the next stage receive?** Authorize the replay artifact and load recorded observations and their input and operation identity.
3. **How does the simpler implementation work?** Read recorded state without executing workflow nodes.
4. **When would you choose the second approach?** Reproducible and suitable for CI if versions and fixture coverage are sufficient.
5. **How would you diagnose live fallback?** A missing fixture causes a real tool call. Use a dedicated offline adapter registry and fail closed on misses.

#### Advanced

1. **What distinguishes a trace from a replay?** A trace records observed operations. A replay uses retained state and fixtures to inspect or rerun defined behavior.
2. **When do you need a checkpoint?** A checkpoint captures state at an execution boundary, making it possible to inspect or resume from a known point.
3. **What should a replay compare?** Stable outputs and decision evidence relevant to the issue, such as dispositions and cited source revisions.
4. **What if the original model is unavailable?** Compare using the recorded model output or label the run as a changed-version experiment.
5. **Why keep replays out of normal production metrics?** Replay traffic is synthetic and would distort live throughput, success, and cost measurements.

#### Scenario-based

1. **The happy path ends before fixture and version agree can be verified. What do you return?** Compare stable output fields, explain divergences, and save the smallest permitted replay for a regression test. Keep the reason visible to callers.
2. **An incident shows version skew. How do you recover?** Replay uses a prompt, corpus, or model revision different from the original. Pin a replay manifest and separate intentional experiment changes from baseline reproduction.
3. **The request shape is valid but the current release shows non-deterministic fields. What should you test?** Compare stable field projections and record injected clock and seed when meaningful. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references. Choose inspection, dry replay, or a controlled fixture-based fork and document which effects can be simulated. Keep the evaluated facts attached to each work item. Authorize the replay artifact and load recorded observations and their input and operation identity. Run pure transitions using recorded results, fail on missing or mismatched fixtures, and avoid fallback to live tools. Compare stable output fields, explain divergences, and save the smallest permitted replay for a regression test.
2. **Upgrade the lab for a multi-tenant production deployment.** Store run version, artifact reference revisions, checkpoint locator, fixture provenance, and authorized scope. Route replay through mock services and a no-network execution boundary where appropriate. Keep replay artifacts permissioned and time-limited, with separate access from aggregate metrics. Compare divergence by node and correlate the original trace and replay report without exposing raw prompts. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A replay can inspect checkpoints, rerun pure stages against immutable fixtures, or fork into an isolated debug run. The mode must explicitly bound effectful operations and what counts as a matching result. Choose inspection, dry replay, or a controlled fixture-based fork and document which effects can be simulated.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Live fallback | Look for A missing fixture causes a real tool call. | Use a dedicated offline adapter registry and fail closed on misses. |
| Intermediate | Reproduce: Version skew | Look for Replay uses a prompt, corpus, or model revision different from the original. | Pin a replay manifest and separate intentional experiment changes from baseline reproduction. |
| Advanced | Reproduce: Sensitive checkpoint | Look for Serialized state contains raw messages or credentials. | Minimize captured state and enforce retrieval authorization, redaction, and retention. |
| Debugging | Reproduce: Non-deterministic fields | Look for Random IDs or timestamps make valid replays look different. | Compare stable field projections and record injected clock and seed when meaningful. |
| Production | Reproduce: Duplicate resume | Look for Running from a checkpoint repeats an already completed mutation. | Reuse effect records only or prohibit work that cannot be safely replayed. |

**Solutions**

1. Build a fixture for this boundary. Use a dedicated offline adapter registry and fail closed on misses. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Pin a replay manifest and separate intentional experiment changes from baseline reproduction. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Minimize captured state and enforce retrieval authorization, redaction, and retention. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Compare stable field projections and record injected clock and seed when meaningful. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Reuse effect records only or prohibit work that cannot be safely replayed. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.
- An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.
- What is execution replays? An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.
- What is the input to the lab? Versioned replay manifest and checkpoint supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Recompute pure output and compare. The output schema should let a caller distinguish it from report mismatch without live fallback.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references → Choose inspection, dry replay, or a controlled fixture-based fork and document which effects can be simulated → Authorize the replay artifact and load recorded observations and their input and operation identity → Run pure transitions using recorded results, fail on missing or mismatched fixtures, and avoid fallback to live tools → Compare stable output fields, explain divergences, and save the smallest permitted replay for a regression test

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is execution replays?**
   - A. An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.
   - B. Versioned replay manifest and checkpoint supply the facts the workflow evaluates.
   - C. An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.
   - D. Authorize the replay artifact and load recorded observations and their input and operation identity.
2. **What is the input to the lab?**
   - A. Read recorded state without executing workflow nodes.
   - B. Versioned replay manifest and checkpoint supply the facts the workflow evaluates.
   - C. Recompute pure output and compare. The output schema should let a caller distinguish it from report mismatch without live fallback.
   - D. A game referee reviews a recording to understand a ruling. A rehearsal uses the recording's facts without changing the original match.
3. **What observable outcome indicates the normal path?**
   - A. Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references.
   - B. Reproducible and suitable for CI if versions and fixture coverage are sufficient.
   - C. Recompute pure output and compare. The output schema should let a caller distinguish it from report mismatch without live fallback.
   - D. An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.
4. **What rule decides the main branch?**
   - A. A game referee reviews a recording to understand a ruling. A rehearsal uses the recording's facts without changing the original match.
   - B. Authorize the replay artifact and load recorded observations and their input and operation identity.
   - C. A missing fixture causes a real tool call. Use a dedicated offline adapter registry and fail closed on misses.
   - D. An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.
5. **How would you explain the idea with an analogy?**
   - A. A game referee reviews a recording to understand a ruling. A rehearsal uses the recording's facts without changing the original match.
   - B. Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references.
   - C. Read recorded state without executing workflow nodes.
   - D. A trace records observed operations. A replay uses retained state and fixtures to inspect or rerun defined behavior.
6. **What should happen before applying this operation?**
   - A. A checkpoint captures state at an execution boundary, making it possible to inspect or resume from a known point.
   - B. Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references.
   - C. Authorize the replay artifact and load recorded observations and their input and operation identity.
   - D. Reproducible and suitable for CI if versions and fixture coverage are sufficient.
7. **Which state or observation should the next stage receive?**
   - A. A missing fixture causes a real tool call. Use a dedicated offline adapter registry and fail closed on misses.
   - B. Stable outputs and decision evidence relevant to the issue, such as dispositions and cited source revisions.
   - C. Authorize the replay artifact and load recorded observations and their input and operation identity.
   - D. Read recorded state without executing workflow nodes.
8. **How does the simpler implementation work?**
   - A. Reproducible and suitable for CI if versions and fixture coverage are sufficient.
   - B. A trace records observed operations. A replay uses retained state and fixtures to inspect or rerun defined behavior.
   - C. Compare using the recorded model output or label the run as a changed-version experiment.
   - D. Read recorded state without executing workflow nodes.
9. **When would you choose the second approach?**
   - A. Reproducible and suitable for CI if versions and fixture coverage are sufficient.
   - B. A missing fixture causes a real tool call. Use a dedicated offline adapter registry and fail closed on misses.
   - C. A checkpoint captures state at an execution boundary, making it possible to inspect or resume from a known point.
   - D. Replay traffic is synthetic and would distort live throughput, success, and cost measurements.
10. **How would you diagnose live fallback?**
   - A. An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.
   - B. A missing fixture causes a real tool call. Use a dedicated offline adapter registry and fail closed on misses.
   - C. A trace records observed operations. A replay uses retained state and fixtures to inspect or rerun defined behavior.
   - D. Stable outputs and decision evidence relevant to the issue, such as dispositions and cited source revisions.

#### Conceptual questions

1. What distinguishes a trace from a replay?
2. When do you need a checkpoint?
3. What should a replay compare?
4. What if the original model is unavailable?
5. Why keep replays out of normal production metrics?

#### Scenario-based questions

1. The happy path ends before fixture and version agree can be verified. What do you return?
2. An incident shows version skew. How do you recover?
3. The request shape is valid but the current release shows non-deterministic fields. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. An execution replay reconstructs a prior workflow from captured state, recorded observations, and known versions.
2. B. Versioned replay manifest and checkpoint supply the facts the workflow evaluates.
3. C. Recompute pure output and compare. The output schema should let a caller distinguish it from report mismatch without live fallback.
4. D. An effect-safe replay uses only approved fixture adapters. A version mismatch or fixture miss terminates replay explicitly. Comparison uses deterministic observable outputs and never depends on hidden model reasoning.
5. A. A game referee reviews a recording to understand a ruling. A rehearsal uses the recording's facts without changing the original match.
6. B. Record a run manifest with graph and schema version, model and prompt revision, dataset or corpus versions, and safe artifact references.
7. C. Authorize the replay artifact and load recorded observations and their input and operation identity.
8. D. Read recorded state without executing workflow nodes.
9. A. Reproducible and suitable for CI if versions and fixture coverage are sufficient.
10. B. A missing fixture causes a real tool call. Use a dedicated offline adapter registry and fail closed on misses.

**Conceptual**

1. A trace records observed operations. A replay uses retained state and fixtures to inspect or rerun defined behavior.
2. A checkpoint captures state at an execution boundary, making it possible to inspect or resume from a known point.
3. Stable outputs and decision evidence relevant to the issue, such as dispositions and cited source revisions.
4. Compare using the recorded model output or label the run as a changed-version experiment.
5. Replay traffic is synthetic and would distort live throughput, success, and cost measurements.

**Scenario-based**

1. Compare stable output fields, explain divergences, and save the smallest permitted replay for a regression test. Keep the reason visible to callers.
2. Replay uses a prompt, corpus, or model revision different from the original. Pin a replay manifest and separate intentional experiment changes from baseline reproduction.
3. Compare stable field projections and record injected clock and seed when meaningful. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review checkpoint replay and forking. [LangGraph time travel](https://docs.langchain.com/oss/python/langgraph/use-time-travel).
- Learn thread checkpoint APIs. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence).
- Investigate original traces and cross-reference controlled replays. [LangSmith observability](https://docs.langchain.com/langsmith/observability).

---

## 8.7 Monitoring Dashboards

### 1. Introduction

A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.

A useful dashboard combines low-cardinality traffic, errors, latency, saturation, cost, and selected quality signals using consistent scopes, time windows, and explicit alert policies.

**Analogy.** A library operations board shows entrance traffic, queue length, and closing-time issues together, then links to the incident log for details.

> 💡 **In Hinglish**
> Dashboard pe traffic, errors, latency aur quality saath dekho. Alert ke saath action owner aur investigation link hona chahiye.

### 2. Why Is It Required?

One green average cannot show a slow route, a growing review queue, or high cost for few accepted tasks. An operational dashboard helps detect change and guides the next action. Prometheus can aggregate time-series counters and histograms. Grafana can show contrasting panels and link to trace or log evidence. Alerts need denominators and a clear understanding of no-data cases.

### 3. Prerequisites

- Review Execution Replays and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **compute bounded route-level indicators** step needs.

### 4. Internal Working

1. Define the user-facing service indicators, target levels, and operational owner.
2. Instrument compatible counters and histograms with stable units and low-cardinality labels.
3. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
4. Compare by route and deployment version where bounded. Use trace exemplars or safe links for investigation.
5. Evaluate alerts with minimum signal volume, sustained duration, runbooks, and explicit no-data handling.

**Calculation or invariant.** Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Aggregated service measurements] --> B[Compute bounded route-level indicators]
    B --> C{Volume and threshold support an alert?}
    C -->|Yes| D[Show status and dispatch actionable alert]
    C -->|No| E[Record healthy or insufficient evidence]
```

The first node receives **aggregated service measurements**. The **compute bounded route-level indicators** step evaluates the state and selects a branch. Consumers can distinguish **show status and dispatch actionable alert** from **record healthy or insufficient evidence** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Operational overview | Place traffic, errors, latency and saturation on a single dashboard. | Supports fast triage but does not explain every individual failure. |
| Route or dependency drill-down | Show bounded slices and links to tool logs and traces. | Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels. |
| Service-objective alerting | Alert on meaningful sustained policy thresholds or error-budget burn rates. | Better matches user impact, with calibration and instrumented denominators required. |

### 7. Real-World Example

A fictional scheduling route records one error among two requests, while the room route records one successful request. An illustrative policy alerts when at least two observations exist and the error rate is at least 40%. Scheduling alerts, and the lower-volume room route remains visible separately.

The local example uses a fictional service. In support, enterprise retrieval, tender review, or commerce, keep measurement boundaries explicit and avoid collecting raw task data as routine telemetry.

### 8. Implementation From Scratch

💻 Save as `monitoring_dashboards.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import math
from collections import Counter
from fractions import Fraction

ROUTES = {"room", "schedule"}
STATUSES = {"ok", "error", "timeout"}


def run(payload):
    minimum = payload["min_requests"]
    threshold = Fraction(str(payload["error_threshold"]))
    if type(minimum) is not int or minimum < 1 or not 0 <= threshold <= 1:
        raise ValueError("invalid panel policy")
    totals, errors = Counter(), Counter()
    for row in payload["requests"]:
        route, status = row["route"], row["status"]
        duration = row["duration_ms"]
        if (route not in ROUTES or status not in STATUSES
                or not math.isfinite(duration) or duration < 0):
            raise ValueError("invalid synthetic observation")
        totals[route] += 1
        errors[route] += status in {"error", "timeout"}

    panels, alerting = {}, []
    for route in sorted(ROUTES):
        total, bad = totals[route], errors[route]
        fraction = Fraction(bad, total) if total else None
        panels[route] = {"requests": total, "errors": bad,
                         "error_rate": float(fraction) if fraction is not None else None}
        if total >= minimum and fraction >= threshold:
            alerting.append(route)
    return {"panels": panels, "alerting": alerting}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `monitoring_dashboards.json`.

```json
{
  "min_requests": 2,
  "error_threshold": 0.4,
  "requests": [
    {
      "route": "schedule",
      "status": "ok",
      "duration_ms": 100
    },
    {
      "route": "schedule",
      "status": "error",
      "duration_ms": 400
    },
    {
      "route": "room",
      "status": "ok",
      "duration_ms": 180
    }
  ]
}
```

```powershell
Get-Content -Raw monitoring_dashboards.json | .\.venv\Scripts\python.exe monitoring_dashboards.py
```

Expected result:

```json
{
  "panels": {
    "room": {
      "requests": 1,
      "errors": 0,
      "error_rate": 0
    },
    "schedule": {
      "requests": 2,
      "errors": 1,
      "error_rate": 0.5
    }
  },
  "alerting": [
    "schedule"
  ]
}
```

Group terminal observations by the two bounded route labels and count errors with the matching request denominator. Schedule exceeds the fictional threshold and minimum volume. An empty route reports a null error rate, preserving the distinction between no observations and a measured zero error rate.

### 9. Framework-Based Implementation

Use `prometheus-client==0.27.0` to build a local metrics registry. Save as `monitoring_dashboards_graph.py`. By default it prints the same JSON summary as Section 8. An optional flag prints the Prometheus exposition format without starting any network service. [Prometheus Python client documentation](https://prometheus.github.io/client_python/) · [Release pin](https://pypi.org/project/prometheus-client/0.27.0/)

```python
import argparse
import json
import sys

from prometheus_client import CollectorRegistry, Counter, Histogram, generate_latest
from monitoring_dashboards import ROUTES, STATUSES, run


def instrument(payload):
    summary = run(payload)
    registry = CollectorRegistry()
    completed = Counter(
        "workshop_requests_total", "Recorded request outcomes", ("route", "status"),
        registry=registry,
    )
    durations = Histogram(
        "workshop_request_duration_seconds", "End-to-end time in seconds", ("route",),
        buckets=(0.05, 0.1, 0.25, 0.5, 1, 2), registry=registry,
    )
    for route in sorted(ROUTES):
        durations.labels(route)
        for status in sorted(STATUSES):
            completed.labels(route, status)
    for row in payload["requests"]:
        completed.labels(row["route"], row["status"]).inc()
        durations.labels(row["route"]).observe(row["duration_ms"] / 1000)
    return summary, registry


if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--metrics", action="store_true")
    options = parser.parse_args()
    summary, registry = instrument(json.load(sys.stdin))
    if options.metrics:
        sys.stdout.buffer.write(generate_latest(registry))
    else:
        print(json.dumps(summary, indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "prometheus-client==0.27.0"
Get-Content -Raw monitoring_dashboards.json | .\.venv\Scripts\python.exe monitoring_dashboards_graph.py
Get-Content -Raw monitoring_dashboards.json | .\.venv\Scripts\python.exe monitoring_dashboards_graph.py --metrics
```

The metrics output includes `workshop_requests_total{route="schedule",status="error"} 1.0` and `workshop_request_duration_seconds_count{route="schedule"} 2.0`. Ratios from live scrapes use time-windowed counter deltas and no-data handling, not lifetime counter values.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Metrics | Use counters for requests and outcomes, histograms for durations, and gauges for in-flight work, backlog, and exporter availability. |
| Visuals | Show units, legends, cohort, window, and deployment annotations. Keep panels oriented around operational questions. |
| Alerts | Pair availability and error-budget alarms with volume guards, no-data handling, maintenance rules, and a named owner. |
| Quality and cost | Show verified task success and cost per verified success together with label coverage. Preserve a separate audit path for protected events. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Group terminal observations by the two bounded route labels and count errors with the matching request denominator.
2. Schedule exceeds the fictional threshold and minimum volume.
3. An empty route reports a null error rate, preserving the distinction between no observations and a measured zero error rate.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| No-data shown as healthy | Scraping fails but a chart displays 0 errors. | Surface missing series separately and monitor target availability. |
| Cardinality explosion | A new deployment adds request IDs to metric labels. | Restrict labels and move request IDs to protected logs or traces. |
| Incompatible windows | Error rate combines a five-minute numerator and an hourly denominator. | Use aligned windows and scopes in ratio queries. |
| Noisy alert | One error triggers repeated pages on a low-traffic route. | Use minimum volume and sustained thresholds, while treating high-severity invariants separately. |
| Actionless dashboard | The alert gives a number without ownership or investigation steps. | Link runbooks, relevant traces, ownership, and the expected first checks. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A useful dashboard combines low-cardinality traffic, errors, latency, saturation, cost, and selected quality signals using consistent scopes, time windows, and explicit alert policies. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Supports fast triage but does not explain every individual failure. **Security and maintainability.** Use counters for requests and outcomes, histograms for durations, and gauges for in-flight work, backlog, and exporter availability. As the workflow scales, compare this design with service-objective alerting using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Operational overview | Supports fast triage but does not explain every individual failure. |
| Dynamic or distributed operation | Service-objective alerting | Better matches user impact, with calibration and instrumented denominators required. |

### 15. Best Practices and Common Mistakes

- Instrument compatible counters and histograms with stable units and low-cardinality labels.
- Compare by route and deployment version where bounded. Use trace exemplars or safe links for investigation.
- Use aligned windows and scopes in ratio queries.
- Link runbooks, relevant traces, ownership, and the expected first checks.
- Use counters for requests and outcomes, histograms for durations, and gauges for in-flight work, backlog, and exporter availability.
- Keep record healthy or insufficient evidence visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is monitoring dashboards?** A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.
2. **What is the input to the lab?** Aggregated service measurements supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Show status and dispatch actionable alert. The output schema should let a caller distinguish it from record healthy or insufficient evidence.
4. **What rule decides the main branch?** Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.
5. **How would you explain the idea with an analogy?** A library operations board shows entrance traffic, queue length, and closing-time issues together, then links to the incident log for details.

#### Intermediate

1. **What should happen before applying this operation?** Define the user-facing service indicators, target levels, and operational owner.
2. **Which state or observation should the next stage receive?** Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
3. **How does the simpler implementation work?** Place traffic, errors, latency and saturation on a single dashboard.
4. **When would you choose the second approach?** Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels.
5. **How would you diagnose no-data shown as healthy?** Scraping fails but a chart displays 0 errors. Surface missing series separately and monitor target availability.

#### Advanced

1. **Why can an empty panel be dangerous?** Missing exporter or scrape data can be mistaken for good performance.
2. **What is a metric label?** A bounded dimension used to slice a series, such as endpoint route or response class.
3. **What is an SLO?** A service level objective is a target for a measured service level indicator over an agreed window.
4. **Why keep error and traffic panels adjacent?** It helps interpret absolute and relative failure rates when request volume changes.
5. **What is an exemplar?** Optional metadata linking a particular metric observation to a trace without indexing every trace as a general metric label.

#### Scenario-based

1. **The happy path ends before volume and threshold support an alert can be verified. What do you return?** Evaluate alerts with minimum signal volume, sustained duration, runbooks, and explicit no-data handling. Keep the reason visible to callers.
2. **An incident shows cardinality explosion. How do you recover?** A new deployment adds request IDs to metric labels. Restrict labels and move request IDs to protected logs or traces.
3. **The request shape is valid but the current release shows noisy alert. What should you test?** Use minimum volume and sustained thresholds, while treating high-severity invariants separately. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define the user-facing service indicators, target levels, and operational owner. Instrument compatible counters and histograms with stable units and low-cardinality labels. Keep the evaluated facts attached to each work item. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success. Compare by route and deployment version where bounded. Use trace exemplars or safe links for investigation. Evaluate alerts with minimum signal volume, sustained duration, runbooks, and explicit no-data handling.
2. **Upgrade the lab for a multi-tenant production deployment.** Use counters for requests and outcomes, histograms for durations, and gauges for in-flight work, backlog, and exporter availability. Show units, legends, cohort, window, and deployment annotations. Keep panels oriented around operational questions. Pair availability and error-budget alarms with volume guards, no-data handling, maintenance rules, and a named owner. Show verified task success and cost per verified success together with label coverage. Preserve a separate audit path for protected events. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A useful dashboard combines low-cardinality traffic, errors, latency, saturation, cost, and selected quality signals using consistent scopes, time windows, and explicit alert policies. Instrument compatible counters and histograms with stable units and low-cardinality labels.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: No-data shown as healthy | Look for Scraping fails but a chart displays 0 errors. | Surface missing series separately and monitor target availability. |
| Intermediate | Reproduce: Cardinality explosion | Look for A new deployment adds request IDs to metric labels. | Restrict labels and move request IDs to protected logs or traces. |
| Advanced | Reproduce: Incompatible windows | Look for Error rate combines a five-minute numerator and an hourly denominator. | Use aligned windows and scopes in ratio queries. |
| Debugging | Reproduce: Noisy alert | Look for One error triggers repeated pages on a low-traffic route. | Use minimum volume and sustained thresholds, while treating high-severity invariants separately. |
| Production | Reproduce: Actionless dashboard | Look for The alert gives a number without ownership or investigation steps. | Link runbooks, relevant traces, ownership, and the expected first checks. |

**Solutions**

1. Build a fixture for this boundary. Surface missing series separately and monitor target availability. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Restrict labels and move request IDs to protected logs or traces. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use aligned windows and scopes in ratio queries. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Use minimum volume and sustained thresholds, while treating high-severity invariants separately. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Link runbooks, relevant traces, ownership, and the expected first checks. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.
- Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.
- What is monitoring dashboards? A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.
- What is the input to the lab? Aggregated service measurements supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Show status and dispatch actionable alert. The output schema should let a caller distinguish it from record healthy or insufficient evidence.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define the user-facing service indicators, target levels, and operational owner → Instrument compatible counters and histograms with stable units and low-cardinality labels → Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success → Compare by route and deployment version where bounded → Evaluate alerts with minimum signal volume, sustained duration, runbooks, and explicit no-data handling

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is monitoring dashboards?**
   - A. A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.
   - B. Aggregated service measurements supply the facts the workflow evaluates.
   - C. Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.
   - D. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
2. **What is the input to the lab?**
   - A. Place traffic, errors, latency and saturation on a single dashboard.
   - B. Aggregated service measurements supply the facts the workflow evaluates.
   - C. Show status and dispatch actionable alert. The output schema should let a caller distinguish it from record healthy or insufficient evidence.
   - D. A library operations board shows entrance traffic, queue length, and closing-time issues together, then links to the incident log for details.
3. **What observable outcome indicates the normal path?**
   - A. Define the user-facing service indicators, target levels, and operational owner.
   - B. Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels.
   - C. Show status and dispatch actionable alert. The output schema should let a caller distinguish it from record healthy or insufficient evidence.
   - D. Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.
4. **What rule decides the main branch?**
   - A. A library operations board shows entrance traffic, queue length, and closing-time issues together, then links to the incident log for details.
   - B. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
   - C. Scraping fails but a chart displays 0 errors. Surface missing series separately and monitor target availability.
   - D. Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.
5. **How would you explain the idea with an analogy?**
   - A. A library operations board shows entrance traffic, queue length, and closing-time issues together, then links to the incident log for details.
   - B. Define the user-facing service indicators, target levels, and operational owner.
   - C. Place traffic, errors, latency and saturation on a single dashboard.
   - D. Missing exporter or scrape data can be mistaken for good performance.
6. **What should happen before applying this operation?**
   - A. A bounded dimension used to slice a series, such as endpoint route or response class.
   - B. Define the user-facing service indicators, target levels, and operational owner.
   - C. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
   - D. Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels.
7. **Which state or observation should the next stage receive?**
   - A. Scraping fails but a chart displays 0 errors. Surface missing series separately and monitor target availability.
   - B. A service level objective is a target for a measured service level indicator over an agreed window.
   - C. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
   - D. Place traffic, errors, latency and saturation on a single dashboard.
8. **How does the simpler implementation work?**
   - A. Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels.
   - B. Missing exporter or scrape data can be mistaken for good performance.
   - C. It helps interpret absolute and relative failure rates when request volume changes.
   - D. Place traffic, errors, latency and saturation on a single dashboard.
9. **When would you choose the second approach?**
   - A. Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels.
   - B. Scraping fails but a chart displays 0 errors. Surface missing series separately and monitor target availability.
   - C. A bounded dimension used to slice a series, such as endpoint route or response class.
   - D. Optional metadata linking a particular metric observation to a trace without indexing every trace as a general metric label.
10. **How would you diagnose no-data shown as healthy?**
   - A. A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.
   - B. Scraping fails but a chart displays 0 errors. Surface missing series separately and monitor target availability.
   - C. Missing exporter or scrape data can be mistaken for good performance.
   - D. A service level objective is a target for a measured service level indicator over an agreed window.

#### Conceptual questions

1. Why can an empty panel be dangerous?
2. What is a metric label?
3. What is an SLO?
4. Why keep error and traffic panels adjacent?
5. What is an exemplar?

#### Scenario-based questions

1. The happy path ends before volume and threshold support an alert can be verified. What do you return?
2. An incident shows cardinality explosion. How do you recover?
3. The request shape is valid but the current release shows noisy alert. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A monitoring dashboard shows whether a service is meeting its operating goals and where an operator should investigate.
2. B. Aggregated service measurements supply the facts the workflow evaluates.
3. C. Show status and dispatch actionable alert. The output schema should let a caller distinguish it from record healthy or insufficient evidence.
4. D. Error rate = (error + timeout outcomes) ÷ observed requests for the declared scope and window. Alert only when a minimum volume or an explicitly designed no-traffic alarm applies. Do not derive unsampled service-wide rates from selectively sampled traces.
5. A. A library operations board shows entrance traffic, queue length, and closing-time issues together, then links to the incident log for details.
6. B. Define the user-facing service indicators, target levels, and operational owner.
7. C. Build overview panels for traffic, errors, latency, saturation, cost, and sampled quality or success.
8. D. Place traffic, errors, latency and saturation on a single dashboard.
9. A. Useful for diagnosing regressions but unsafe with arbitrary customer IDs as metric labels.
10. B. Scraping fails but a chart displays 0 errors. Surface missing series separately and monitor target availability.

**Conceptual**

1. Missing exporter or scrape data can be mistaken for good performance.
2. A bounded dimension used to slice a series, such as endpoint route or response class.
3. A service level objective is a target for a measured service level indicator over an agreed window.
4. It helps interpret absolute and relative failure rates when request volume changes.
5. Optional metadata linking a particular metric observation to a trace without indexing every trace as a general metric label.

**Scenario-based**

1. Evaluate alerts with minimum signal volume, sustained duration, runbooks, and explicit no-data handling. Keep the reason visible to callers.
2. A new deployment adds request IDs to metric labels. Restrict labels and move request IDs to protected logs or traces.
3. Use minimum volume and sustained thresholds, while treating high-severity invariants separately. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Learn aggregatable duration distributions. [Prometheus histograms](https://prometheus.io/docs/practices/histograms/).
- Configure sustained alert evaluations. [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).
- Build operator views and drill-downs. [Grafana dashboards](https://grafana.com/docs/grafana/latest/visualizations/dashboards/).
- Compare burn-rate and symptom-oriented alert designs. [Google SRE workbook: Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/).

## Module 8 Review and Mini-Project

### Consolidated revision sheet

| Chapter | Operational question | Verification |
| --- | --- | --- |
| Traces | Which operations participated in the same request? | Context crosses boundaries, and parent or linked spans express the correct causal relationships. |
| Spans | How long did each stage take and what happened within it? | Span clocks, events, and status show the relevant operation without unnecessary content. |
| Token Usage | Which model attempts contributed usage and cost? | Distinct attempts are deduplicated, cached subsets are priced once, and missing counts remain visible. |
| Latency | Where did users wait, and how slow was the tail? | End-to-end P50/P95/P99 and first-token measurements have defined boundaries and sample counts. |
| Tool Logs | Which tool action was attempted, blocked, or failed? | Safe structured fields, version and correlation context, and validated error codes. |
| Execution Replays | Can a recorded outcome be reproduced without effects? | Fixtures and versions match, the right checkpoint is chosen, and live tools are unavailable. |
| Monitoring Dashboards | Is service behavior within objectives and who investigates? | Traffic, errors, latency, saturation, usage, and quality use clear units and aligned windows. |

### Mini-project · Diagnose a fictional workshop outage

A fictional scheduling request fails after a catalog timeout. The observation report joins an ingress/tool trace, an error span, a projected tool log, the original terminal latency, and a dashboard slice. A separate successful control request shows the route can still work. The report identifies a first diagnostic step without claiming that one synthetic failure proves a production root cause.

```mermaid
flowchart LR
    A[Workshop requests] --> T[Root and tool trace]
    A --> M[Latency and outcome counters]
    T --> L[Redacted tool event]
    M --> D[Dashboard and alert policy]
    D --> I[Investigate correlated trace and logs]
    L --> I
    I --> R[Replay recorded inputs in isolation]
```

```text
observability-lab/
  workshop_observability.py
  traces.py
  spans.py
  latency.py
  tool_logs.py
  monitoring_dashboards.py
  monitoring_dashboards_graph.py
  dashboard_fixture_server.py
  fixtures/
    synthetic-observations.json
```

Add the integrated `workshop_observability.py` and optionally the metrics fixture server below. Reuse the chapter scripts unchanged. They need no database. A deployed version would use a metrics and trace backend with explicit retention, a protected replay store, and a stable tenant-aware trace lookup path.

```python
import json

from latency import run as calculate_latency
from monitoring_dashboards import run as evaluate_dashboard
from spans import run as span_view
from tool_logs import run as tool_log
from traces import run as trace_view


def analyze():
    trace = trace_view({
        "trace_id": "workshop-003",
        "spans": [{"id": "ingress", "parent": None},
                  {"id": "catalog", "parent": "ingress"}],
    })
    span = span_view({
        "name": "catalog.lookup", "start_ms": 50, "end_ms": 350,
        "status": "ERROR", "events": [{"name": "dependency.timeout", "time_ms": 350}],
    })
    log = tool_log({
        "tool": "catalog_lookup", "reason": "timeout", "trace_id": trace["trace_id"],
        "request_id": "schedule-003", "attempt": 1, "elapsed_ms": span["duration_ms"],
        "raw_arguments": "fictional-private-marker",
    })
    observations = [
        {"start_ms": 0, "end_ms": 350, "status": "timeout"},
        {"start_ms": 0, "end_ms": 90, "first_token_ms": 30, "status": "ok"},
    ]
    indicators = evaluate_dashboard({
        "min_requests": 2, "error_threshold": 0.4,
        "requests": [{"route": "schedule", "status": item["status"],
                      "duration_ms": item["end_ms"] - item["start_ms"]}
                     for item in observations],
    })
    return {"trace": trace, "span": span, "tool_log": log,
            "latency": calculate_latency({"requests": observations}),
            "dashboard": indicators}


if __name__ == "__main__":
    print(json.dumps(analyze(), indent=2))
```

Run `.\.venv\Scripts\python.exe workshop_observability.py`. Check that scheduling alerts, the tool span and log agree on 300 milliseconds, request P95 is 350 milliseconds for the tiny fixture, and the raw argument marker is absent. The no-traffic room route should have a null error rate.

For a debugging exercise, compare a dependency timeout with an output-validation failure. In both cases the final request fails. Verify that the responsible span, event, and reason code differ. Use Chapter 8.6 to replay only the recorded observations and pure validation or formatting logic.

### Deployment map and privacy boundaries

Use OpenTelemetry to instrument service and worker boundaries. A Collector can receive the OpenTelemetry Protocol (OTLP), batch and filter data, and send traces to an approved destination. Configure exporters and credentials outside application code. Define the backend's retention, access controls, sampling, and deletion behavior before enabling content capture. [OpenTelemetry Python instrumentation](https://opentelemetry.io/docs/languages/python/instrumentation/) · [OpenTelemetry Collector configuration](https://opentelemetry.io/docs/collector/configuration/)

| Component | Where it helps | What to control |
| --- | --- | --- |
| LangSmith | Inspect LangChain or LangGraph runs and correlate prompt versions, tool use, and evaluation results | Enable authenticated export only when authorized. Configure input/output and span filtering. |
| Langfuse | Track model and tool observations, versions, token counts, cost, and scores across workflows | Disable raw content collection by default and apply project access and retention controls. |
| MLflow Tracing | Connect model spans with prompts, evaluation runs, and experiment or model releases | Keep traces and artifacts in approved storage, and minimize captured call arguments. |
| Prometheus | Collect counters, histograms, gauges, and alert rule results | Keep labels low-cardinality, use seconds for exported durations, and monitor scrape availability. |
| Grafana | Visualize operational indicators and drill down into protected logs and traces | Scope viewers and links, display no-data explicitly, and connect alerts to runbooks. |

The tools serve overlapping needs. Start with the smallest deployment that supplies the data needed for investigation and reporting. Version and compare the field conventions at each integration boundary. [LangSmith observability](https://docs.langchain.com/langsmith/observability) · [Langfuse observability](https://langfuse.com/docs/observability/overview) · [MLflow tracing](https://mlflow.org/docs/latest/genai/tracing/) · [Grafana dashboards](https://grafana.com/docs/grafana/latest/visualizations/dashboards/)

### Optional local Prometheus and Grafana practice

Save as `dashboard_fixture_server.py` and install `prometheus-client==0.27.0`. This emits fictional observations at a fixed rate. The endpoint binds only to loopback. Run it in a dedicated terminal and stop it with Ctrl+C when finished.

```python
from itertools import cycle
from time import sleep

from prometheus_client import CollectorRegistry, Counter, Histogram, start_http_server

OBSERVATIONS = [
    ("schedule", "timeout", 0.350),
    ("schedule", "ok", 0.090),
    ("room", "ok", 0.060),
]


def new_registry():
    registry = CollectorRegistry()
    requests = Counter(
        "workshop_requests_total", "Request outcomes", ("route", "status"), registry=registry
    )
    latency = Histogram(
        "workshop_request_duration_seconds", "Request duration", ("route",),
        buckets=(0.05, 0.10, 0.25, 0.50, 1, 2), registry=registry,
    )
    return registry, requests, latency


def record(requests, latency, observation):
    route, status, seconds = observation
    requests.labels(route, status).inc()
    latency.labels(route).observe(seconds)


if __name__ == "__main__":
    registry, requests, latency = new_registry()
    start_http_server(9108, addr="127.0.0.1", registry=registry)
    for observation in cycle(OBSERVATIONS):
        record(requests, latency, observation)
        sleep(1)
```

Configure a local Prometheus process to scrape this fixture server. When Prometheus runs inside a container, set the target to an approved network address reachable from that container. The loopback in this listing assumes Prometheus and the Python server share the host. [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/)

```yaml
global:
  scrape_interval: 5s
rule_files:
  - workshop-alerts.yml
scrape_configs:
  - job_name: fictional-workshop
    metrics_path: /metrics
    static_configs:
      - targets: ['127.0.0.1:9108']
```

Use your own local Grafana deployment with that Prometheus data source. For a dashboard, build a traffic panel with requests per second, a percent-format error-ratio panel, and a duration panel in seconds. For classic histograms, include the bucket boundary label `le` when aggregating. [Prometheus histograms](https://prometheus.io/docs/practices/histograms/) · [Grafana dashboard documentation](https://grafana.com/docs/grafana/latest/visualizations/dashboards/)

```promql
sum by (route) (rate(workshop_requests_total[5m]))
```

```promql
sum by (route) (rate(workshop_requests_total{status=~"error|timeout"}[5m]))
/
sum by (route) (rate(workshop_requests_total[5m]))
```

```promql
histogram_quantile(
  0.95,
  sum by (route, le) (rate(workshop_request_duration_seconds_bucket[5m]))
)
```

In a production UI initialize expected status series when appropriate, and distinguish a zero error rate from missing metrics without turning all absent data into zero. Show target availability with `up{job="fictional-workshop"}`. The separate duration buckets provide quantile estimates rather than exact order statistics. Examine P50 and P99 by changing the quantile input while keeping the same measurement boundary and time window.

Save the following hypothetical alert as `workshop-alerts.yml`. It uses a sustained 20% error threshold and a minimum volume of 20 requests over five minutes. These are teaching values. A deployed service should select policy from customer experience, traffic, and the service level objective.

```yaml
groups:
  - name: fictional-workshop
    rules:
      - alert: WorkshopRouteErrorRatioHigh
        expr: |
          (
            sum by (route) (rate(workshop_requests_total{status=~"error|timeout"}[5m]))
            /
            sum by (route) (rate(workshop_requests_total[5m]))
          ) > 0.20
          and on (route)
          sum by (route) (increase(workshop_requests_total[5m])) >= 20
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: 'Sustained request errors on the fictional workshop route'
          description: 'Inspect recent deployments, tool timeouts, and correlated traces.'
```

A production alert should link to a current runbook and identify a team owner. When volume falls below the gate, the expression is not evidence of health. Use a separate target-down or missing-signal policy. [Prometheus alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) · [Google SRE workbook on SLO alerting](https://sre.google/workbook/alerting-on-slos/)

### Module assessment

1. Draw a trace for a tool-backed response with two parallel reads and one validation step. Explain what the root, parent spans, child spans, and logs capture.
2. A completion stream ends before reporting provider usage. How do you record and reconcile spend?
3. P95 increased while TTFT remained steady. What additional evidence would help isolate generation, tool time, or validation delay?
4. Design a safe replay for a response that followed an uncertain external write. Which operations can run, and which use recorded evidence?
5. Create a dashboard and alert plan for a fictional support workflow. Explain denominator, no-data handling, privacy, and how an operator finds a failed trace.

<details>
<summary>Assessment guide</summary>

1. Both reads can share the appropriate parent if they start from the same execution stage. Validation is later in the causal path, and structured log events record safe codes and correlation IDs.
2. Mark attempt usage unknown, retain its safe provider operation reference, distinguish estimates from reported totals, and reconcile through authorized billing or provider accounting. A closed stream is not evidence of zero cost.
3. Compare phase spans, output token counts, per-token or generation duration, queueing, and validation. Ensure the cohort, measurement window, and outcome mix are comparable.
4. Keep execution offline and consume the recorded tool outcome or receipt. Replay pure decisions and formatting. Never resubmit the original external effect as part of an investigative replay.
5. Show low-cardinality traffic, errors, latency distributions, saturation, cost, and verified quality. Use aligned windows, explicit missing-signal handling, representative thresholds, and protected trace/log drill-downs.

</details>

**Next module** — Module 9, Guardrails.
