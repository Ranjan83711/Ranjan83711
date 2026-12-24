# Module 5 — Context Engineering

[Course roadmap and tracker](README.md)

**Prompt engineering** focuses on instructions and examples that steer a model. **Context engineering** designs the entire input the model receives at each step. It includes instructions, user intent, tools and their schemas, recent state, retrieved evidence, and output constraints. Memory supplies candidates from earlier sessions. Retrieval supplies eligible evidence at request time. The context builder chooses a bounded, task-specific view of those inputs.

The module uses fictional workshop notices, study rooms, and library examples. Python labs run with synthetic data and no model credentials. The tokenizer demonstration may fetch a public vocabulary once. The production storage example is a separate, optional PostgreSQL and pgvector exercise.

| Stage | Engineering question |
| --- | --- |
| Ingest | What versions, chunk boundaries, and provenance make documents useful for retrieval? |
| Retrieve and rank | Which eligible passages can answer the question and which should be presented first? |
| Trim and compact | Which whole units can be dropped, and which state must be preserved in a smaller representation? |
| Count and render | Does the fully serialized request fit while leaving room for an answer and tool results? |
| Demonstrate behavior | Which approved examples clarify the output contract without leaking evaluation labels? |

---

## 5.1 Retrieval-Augmented Generation (RAG)

### 1. Introduction

Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.

A RAG system version-controls ingested material, retrieves candidates, validates and ranks them, drafts against the resulting evidence, and checks citations and unsupported claims.

**Analogy.** An open-book examiner expects an answer supported by the current handbook, with page references for each claim.

> 💡 **In Hinglish**
> Pehle relevant aur allowed evidence retrieve karo. Evidence insufficient ho toh clear uncertainty dikhao.

### 2. Why Is It Required?

A language model's training data can be stale and usually has no access to private approved handbooks. A fictional workshop wants visitors to use the current schedule and cite the revision. Retrieval can supply current, scoped evidence while keeping a traceable path to source. It does not automatically make each claim true: the wrong revision, an incomplete chunk, or an unsupported draft can still fail.

### 3. Prerequisites

- Review Memory Design and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **retrieve scoped versioned passages** step needs.

### 4. Internal Working

1. Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk.
2. Chunk by section boundaries where possible. Compare fixed size with overlap, recursive splitting, and parent-child retrieval. Keep table headings and qualifiers attached.
3. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
4. Fuse or rerank the candidates, then pack readable evidence and ask a constrained generator to cite each material claim or abstain.
5. Validate citations against the chosen revision and verify claim support separately. Log the bounded retrieval path and response disposition.

**Calculation or invariant.** Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[User query and eligible document corpus] --> B[Retrieve scoped versioned passages]
    B --> C{Enough evidence to answer?}
    C -->|Yes| D[Return grounded answer and citations]
    C -->|No| E[Abstain or make one authorized refinement]
```

The first node receives **user query and eligible document corpus**. The **retrieve scoped versioned passages** step evaluates the state and selects a branch. Consumers can distinguish **return grounded answer and citations** from **abstain or make one authorized refinement** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Keyword retrieval | Match lexical terms and identifiers using an inverted index. | Strong on codes and exact names. Misses synonym-only matches. |
| Dense retrieval | Embed query and chunks and retrieve nearby vectors. | Recovers paraphrases, but may blur exact identifiers and costs index storage and inference. |
| Hybrid or agentic RAG | Combine lexical and dense candidates. Optionally let a validated controller retry search when evidence is incomplete. | A fixed hybrid path is usually easier to evaluate. Adaptive retrieval adds latency, cost, and loop risks. |

### 7. Real-World Example

A fictional workshop stores the current North room schedule, a superseded North revision, and a South chapter schedule. The lab searches only the current authorized North chunks and returns a cited line. The fictional query rewrite replaces schedule with hours using a fixed word mapping. An empty eligible match yields insufficient evidence.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `rag_pipeline.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import re


def words(text):
    aliases = {"schedule": "hours"}
    return {aliases.get(word, word) for word in re.findall(r"[a-z0-9]+", text.casefold())}


def ingest(documents):
    rows = []
    for document in documents:
        for line_no, line in enumerate(document["text"].splitlines(), start=1):
            if line.strip():
                locator = f'{document["id"]}@{document["revision"]}:{line_no}'
                rows.append({**document, "chunk": line.strip(), "locator": locator})
    return rows


def retrieve(payload):
    if type(payload["limit"]) is not int or payload["limit"] < 0:
        raise ValueError("limit must be a nonnegative integer")
    query = words(payload["query"])
    rows = [
        (len(query & words(row["chunk"])), row)
        for row in ingest(payload["documents"])
        if row["scope"] == payload["fixture_scope"] and row["current"]
    ]
    rows.sort(key=lambda pair: (-pair[0], pair[1]["locator"]))
    return [row for score, row in rows if score > 0][:payload["limit"]]


def answer(evidence):
    if not evidence:
        return {"status": "insufficient_evidence", "claims": []}
    best = evidence[0]
    return {"status": "extractive_answer", "claims": [
        {"text": best["chunk"], "citation": best["locator"]}
    ]}


def run(payload):
    return answer(retrieve(payload))

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `rag_pipeline.json`.

```json
{
  "query": "north schedule",
  "fixture_scope": "north",
  "limit": 2,
  "documents": [
    {
      "id": "north-notice",
      "scope": "north",
      "revision": 2,
      "current": true,
      "text": "Workshop hours: open on Friday.\nBring a reusable mug."
    },
    {
      "id": "north-notice",
      "scope": "north",
      "revision": 1,
      "current": false,
      "text": "Workshop hours: open on Tuesday."
    },
    {
      "id": "south-notice",
      "scope": "south",
      "revision": 2,
      "current": true,
      "text": "South workshop hours: open on Saturday."
    }
  ]
}
```

```powershell
Get-Content -Raw rag_pipeline.json | .\.venv\Scripts\python.exe rag_pipeline.py
```

Expected result:

```json
{
  "status": "extractive_answer",
  "claims": [
    {
      "text": "Workshop hours: open on Friday.",
      "citation": "north-notice@2:1"
    }
  ]
}
```

Each fictional line becomes a chunk with a revision and line locator. The query mapping turns schedule into hours, while current and scope filters exclude the older and foreign results. The last stage quotes the best passage directly so the example runs without a model. A production generator needs claim-level support checks beyond this extractive baseline.

### 9. Framework-Based Implementation

Use a two-node LangGraph `1.3.5` application with observable retrieval and answer stages. Save as `rag_pipeline_graph.py`. The local lab uses the same extractive baseline. In production, a third validation node can reject or repair unsupported claims. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph

from rag_pipeline import answer, retrieve


class State(TypedDict, total=False):
    payload: dict
    evidence: list[dict]
    result: dict


def fetch(state: State) -> dict:
    return {"evidence": retrieve(state["payload"])}


def compose(state: State) -> dict:
    return {"result": answer(state["evidence"])}


if __name__ == "__main__":
    builder = StateGraph(State)
    builder.add_node("fetch", fetch)
    builder.add_node("compose", compose)
    builder.add_edge(START, "fetch")
    builder.add_edge("fetch", "compose")
    builder.add_edge("compose", END)
    result = builder.compile().invoke({"payload": json.load(sys.stdin)})
    print(json.dumps(result["result"], indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
Get-Content -Raw rag_pipeline.json | .\.venv\Scripts\python.exe rag_pipeline_graph.py
```

Both implementations return the same quoted answer and citation. The final output projects the result. A real tracing integration needs policy for retrieved content, even when that content is absent from the final result.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Ingestion | Use a queue, validated parsers, and a unique document revision key. Store canonical text, page or section locators, checks, and embedding revision. Build indexes then atomically activate a ready corpus version. |
| Retrieval | Use PostgreSQL full-text search and pgvector or equivalent. Keep tenant, collection, document version, language, and date filters in server-resolved scope. Cache by authorized scope and corpus revision. |
| Serving | Route simple lookups deterministically. For agentic RAG, budget query rewrites and retrieval rounds, preserve source provenance, and require a no-progress stop rule. |
| Quality | Tag retrieved spans and measure retrieval hit rate, citation validity, claim faithfulness, abstention, P95 latency, and cost separately. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Each fictional line becomes a chunk with a revision and line locator.
2. The query mapping turns schedule into hours, while current and scope filters exclude the older and foreign results.
3. The last stage quotes the best passage directly so the example runs without a model.
4. A production generator needs claim-level support checks beyond this extractive baseline.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Outdated revision | A source citation points to a superseded schedule. | Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries. |
| Lost condition | A chunk says visitors may enter while the adjacent exception is missing. | Split by headings or use parent-child retrieval and preserve conditions in the selected evidence. |
| Wrong tenant | A neighboring chapter's private snippet enters the prompt. | Enforce eligibility before ranking and recheck every citation at final assembly. |
| Query drift | A rewrite drops the room name or date. | Keep identifiers and constraints fixed and compare against the original query when merging. |
| Unsupported answer | A citation is present but does not entail the claim. | Check claim-to-evidence support and abstain or request more authorized evidence. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A RAG system version-controls ingested material, retrieves candidates, validates and ranks them, drafts against the resulting evidence, and checks citations and unsupported claims. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Strong on codes and exact names. Misses synonym-only matches. **Security and maintainability.** Use a queue, validated parsers, and a unique document revision key. Store canonical text, page or section locators, checks, and embedding revision. Build indexes then atomically activate a ready corpus version. As the workflow scales, compare this design with hybrid or agentic rag using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Keyword retrieval | Strong on codes and exact names. Misses synonym-only matches. |
| Dynamic or distributed operation | Hybrid or agentic RAG | A fixed hybrid path is usually easier to evaluate. Adaptive retrieval adds latency, cost, and loop risks. |

### 15. Best Practices and Common Mistakes

- Chunk by section boundaries where possible. Compare fixed size with overlap, recursive splitting, and parent-child retrieval. Keep table headings and qualifiers attached.
- Fuse or rerank the candidates, then pack readable evidence and ask a constrained generator to cite each material claim or abstain.
- Enforce eligibility before ranking and recheck every citation at final assembly.
- Check claim-to-evidence support and abstain or request more authorized evidence.
- Use a queue, validated parsers, and a unique document revision key. Store canonical text, page or section locators, checks, and embedding revision. Build indexes then atomically activate a ready corpus version.
- Keep abstain or make one authorized refinement visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is retrieval-augmented generation (rag)?** Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.
2. **What is the input to the lab?** User query and eligible document corpus supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return grounded answer and citations. The output schema should let a caller distinguish it from abstain or make one authorized refinement.
4. **What rule decides the main branch?** Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.
5. **How would you explain the idea with an analogy?** An open-book examiner expects an answer supported by the current handbook, with page references for each claim.

#### Intermediate

1. **What should happen before applying this operation?** Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk.
2. **Which state or observation should the next stage receive?** Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
3. **How does the simpler implementation work?** Match lexical terms and identifiers using an inverted index.
4. **When would you choose the second approach?** Recovers paraphrases, but may blur exact identifiers and costs index storage and inference.
5. **How would you diagnose outdated revision?** A source citation points to a superseded schedule. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries.

#### Advanced

1. **What does ingestion produce?** Versioned chunks and their keyword, vector, and metadata representations linked to the canonical source.
2. **What is query rewriting?** Changing search wording while preserving identifying constraints and intent. The original user request remains available for validation.
3. **How do RAG and memory differ?** RAG retrieves material to support a request, while memory decides which prior facts or experiences the application keeps over time.
4. **Why keep stable chunk locators?** It lets a reader verify a citation and lets evaluations compare evidence across revisions.
5. **When is agentic RAG worth evaluating?** When a fixed retrieval path cannot handle useful follow-up searches and bounded adaptation improves measured outcomes.

#### Scenario-based

1. **The happy path ends before enough evidence to answer can be verified. What do you return?** Validate citations against the chosen revision and verify claim support separately. Log the bounded retrieval path and response disposition. Keep the reason visible to callers.
2. **An incident shows lost condition. How do you recover?** A chunk says visitors may enter while the adjacent exception is missing. Split by headings or use parent-child retrieval and preserve conditions in the selected evidence.
3. **The request shape is valid but the current release shows query drift. What should you test?** Keep identifiers and constraints fixed and compare against the original query when merging. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk. Chunk by section boundaries where possible. Compare fixed size with overlap, recursive splitting, and parent-child retrieval. Keep table headings and qualifiers attached. Keep the evaluated facts attached to each work item. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope. Fuse or rerank the candidates, then pack readable evidence and ask a constrained generator to cite each material claim or abstain. Validate citations against the chosen revision and verify claim support separately. Log the bounded retrieval path and response disposition.
2. **Upgrade the lab for a multi-tenant production deployment.** Use a queue, validated parsers, and a unique document revision key. Store canonical text, page or section locators, checks, and embedding revision. Build indexes then atomically activate a ready corpus version. Use PostgreSQL full-text search and pgvector or equivalent. Keep tenant, collection, document version, language, and date filters in server-resolved scope. Cache by authorized scope and corpus revision. Route simple lookups deterministically. For agentic RAG, budget query rewrites and retrieval rounds, preserve source provenance, and require a no-progress stop rule. Tag retrieved spans and measure retrieval hit rate, citation validity, claim faithfulness, abstention, P95 latency, and cost separately. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A RAG system version-controls ingested material, retrieves candidates, validates and ranks them, drafts against the resulting evidence, and checks citations and unsupported claims. Chunk by section boundaries where possible. Compare fixed size with overlap, recursive splitting, and parent-child retrieval. Keep table headings and qualifiers attached.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Outdated revision | Look for A source citation points to a superseded schedule. | Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries. |
| Intermediate | Reproduce: Lost condition | Look for A chunk says visitors may enter while the adjacent exception is missing. | Split by headings or use parent-child retrieval and preserve conditions in the selected evidence. |
| Advanced | Reproduce: Wrong tenant | Look for A neighboring chapter's private snippet enters the prompt. | Enforce eligibility before ranking and recheck every citation at final assembly. |
| Debugging | Reproduce: Query drift | Look for A rewrite drops the room name or date. | Keep identifiers and constraints fixed and compare against the original query when merging. |
| Production | Reproduce: Unsupported answer | Look for A citation is present but does not entail the claim. | Check claim-to-evidence support and abstain or request more authorized evidence. |

**Solutions**

1. Build a fixture for this boundary. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Split by headings or use parent-child retrieval and preserve conditions in the selected evidence. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Enforce eligibility before ranking and recheck every citation at final assembly. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Keep identifiers and constraints fixed and compare against the original query when merging. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Check claim-to-evidence support and abstain or request more authorized evidence. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.
- Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.
- What is retrieval-augmented generation (rag)? Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.
- What is the input to the lab? User query and eligible document corpus supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return grounded answer and citations. The output schema should let a caller distinguish it from abstain or make one authorized refinement.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Ingest verified inputs → Chunk by section boundaries where possible → Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope → Fuse or rerank the candidates, then pack readable evidence and ask a constrained generator to cite each material claim or abstain → Validate citations against the chosen revision and verify claim support separately

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is retrieval-augmented generation (rag)?**
   - A. Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.
   - B. User query and eligible document corpus supply the facts the workflow evaluates.
   - C. Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.
   - D. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
2. **What is the input to the lab?**
   - A. Match lexical terms and identifiers using an inverted index.
   - B. User query and eligible document corpus supply the facts the workflow evaluates.
   - C. Return grounded answer and citations. The output schema should let a caller distinguish it from abstain or make one authorized refinement.
   - D. An open-book examiner expects an answer supported by the current handbook, with page references for each claim.
3. **What observable outcome indicates the normal path?**
   - A. Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk.
   - B. Recovers paraphrases, but may blur exact identifiers and costs index storage and inference.
   - C. Return grounded answer and citations. The output schema should let a caller distinguish it from abstain or make one authorized refinement.
   - D. Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.
4. **What rule decides the main branch?**
   - A. An open-book examiner expects an answer supported by the current handbook, with page references for each claim.
   - B. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
   - C. A source citation points to a superseded schedule. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries.
   - D. Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.
5. **How would you explain the idea with an analogy?**
   - A. An open-book examiner expects an answer supported by the current handbook, with page references for each claim.
   - B. Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk.
   - C. Match lexical terms and identifiers using an inverted index.
   - D. Versioned chunks and their keyword, vector, and metadata representations linked to the canonical source.
6. **What should happen before applying this operation?**
   - A. Changing search wording while preserving identifying constraints and intent. The original user request remains available for validation.
   - B. Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk.
   - C. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
   - D. Recovers paraphrases, but may blur exact identifiers and costs index storage and inference.
7. **Which state or observation should the next stage receive?**
   - A. A source citation points to a superseded schedule. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries.
   - B. RAG retrieves material to support a request, while memory decides which prior facts or experiences the application keeps over time.
   - C. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
   - D. Match lexical terms and identifiers using an inverted index.
8. **How does the simpler implementation work?**
   - A. Recovers paraphrases, but may blur exact identifiers and costs index storage and inference.
   - B. Versioned chunks and their keyword, vector, and metadata representations linked to the canonical source.
   - C. It lets a reader verify a citation and lets evaluations compare evidence across revisions.
   - D. Match lexical terms and identifiers using an inverted index.
9. **When would you choose the second approach?**
   - A. Recovers paraphrases, but may blur exact identifiers and costs index storage and inference.
   - B. A source citation points to a superseded schedule. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries.
   - C. Changing search wording while preserving identifying constraints and intent. The original user request remains available for validation.
   - D. When a fixed retrieval path cannot handle useful follow-up searches and bounded adaptation improves measured outcomes.
10. **How would you diagnose outdated revision?**
   - A. Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.
   - B. A source citation points to a superseded schedule. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries.
   - C. Versioned chunks and their keyword, vector, and metadata representations linked to the canonical source.
   - D. RAG retrieves material to support a request, while memory decides which prior facts or experiences the application keeps over time.

#### Conceptual questions

1. What does ingestion produce?
2. What is query rewriting?
3. How do RAG and memory differ?
4. Why keep stable chunk locators?
5. When is agentic RAG worth evaluating?

#### Scenario-based questions

1. The happy path ends before enough evidence to answer can be verified. What do you return?
2. An incident shows lost condition. How do you recover?
3. The request shape is valid but the current release shows query drift. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Retrieval-augmented generation (RAG) supplies a model with relevant, authorized evidence retrieved for a request.
2. B. User query and eligible document corpus supply the facts the workflow evaluates.
3. C. Return grounded answer and citations. The output schema should let a caller distinguish it from abstain or make one authorized refinement.
4. D. Retrieval recall@k = relevant passages retrieved in the top k divided by all labeled relevant eligible passages. Measure claim support separately because a retrieved relevant passage does not validate every generated claim.
5. A. An open-book examiner expects an answer supported by the current handbook, with page references for each claim.
6. B. Ingest verified inputs. Parse layout, preserve section and page anchors, deduplicate revisions, and record the visibility and lineage of each chunk.
7. C. Derive the search query under policy, generate embeddings with a versioned model, and retrieve from lexical and vector indexes filtered to eligible corpus scope.
8. D. Match lexical terms and identifiers using an inverted index.
9. A. Recovers paraphrases, but may blur exact identifiers and costs index storage and inference.
10. B. A source citation points to a superseded schedule. Filter by the active corpus revision and retain historical versions only for explicit date-scoped queries.

**Conceptual**

1. Versioned chunks and their keyword, vector, and metadata representations linked to the canonical source.
2. Changing search wording while preserving identifying constraints and intent. The original user request remains available for validation.
3. RAG retrieves material to support a request, while memory decides which prior facts or experiences the application keeps over time.
4. It lets a reader verify a citation and lets evaluations compare evidence across revisions.
5. When a fixed retrieval path cannot handle useful follow-up searches and bounded adaptation improves measured outcomes.

**Scenario-based**

1. Validate citations against the chosen revision and verify claim support separately. Log the bounded retrieval path and response disposition. Keep the reason visible to callers.
2. A chunk says visitors may enter while the adjacent exception is missing. Split by headings or use parent-child retrieval and preserve conditions in the selected evidence.
3. Keep identifiers and constraints fixed and compare against the original query when merging. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study typed graph state and boundaries. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Review reported sensitivity to evidence position in long inputs. [Lost in the Middle](https://arxiv.org/abs/2307.03172).
- Read the original retrieval-augmented generation formulation. [RAG paper](https://arxiv.org/abs/2005.11401).
- Learn document parsing, query construction, and text-search ranking. [PostgreSQL full-text search controls](https://www.postgresql.org/docs/current/textsearch-controls.html).
- Review vector indexes and filtered similarity search. [pgvector](https://github.com/pgvector/pgvector).

---

## 5.2 Ranking and Reranking

### 1. Introduction

Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.

Use recall-oriented candidate generation, fuse heterogeneous results when appropriate, then rerank the shortlist by query-document relevance under an explicit budget.

**Analogy.** A recruiter screens many resumes by basic criteria, then reads the short list more carefully against the job description.

> 💡 **In Hinglish**
> Pehle broad candidates lao, phir shortlist ko query ke saath deeper check karke reorder karo.

### 2. Why Is It Required?

Keyword retrieval can over-rank repeated terms, while dense similarity can return text about the right domain but the wrong answer. A second-stage cross-encoder can evaluate the query and a candidate together. It cannot recover evidence removed before reranking, and processing every corpus chunk jointly is usually too expensive.

### 3. Prerequisites

- Review Retrieval-Augmented Generation and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **fuse ranks and score shortlisted pairs** step needs.

### 4. Internal Working

1. Collect bounded ranked outputs from independently scoped keyword and vector searches.
2. Deduplicate by stable chunk revision ID and fuse ranks when raw scores are not calibrated.
3. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
4. Select a top-k set that preserves necessary evidence and avoids near-duplicate chunks.
5. Evaluate stage-specific candidate recall and final ranking quality, along with pair count and tail latency.

**Calculation or invariant.** Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Keyword and vector candidates] --> B[Fuse ranks and score shortlisted pairs]
    B --> C{Relevant evidence in shortlist?}
    C -->|Yes| D[Return reranked passages]
    C -->|No| E[Increase eligible recall or abstain]
```

The first node receives **keyword and vector candidates**. The **fuse ranks and score shortlisted pairs** step evaluates the state and selects a branch. Consumers can distinguish **return reranked passages** from **increase eligible recall or abstain** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Direct rank | Use scores from a single retriever with minimal processing. | Low latency when the domain is simple and measured recall is sufficient. |
| Reciprocal rank fusion | Sum inverse rank contributions from lexical and vector runs. | Combines incompatible numerical scores, but ignores score magnitude. |
| Cross-encoder reranking | Run a model jointly over each query-passage input. | Can improve precision on close candidates, at the cost of additional inference and input length constraints. |

### 7. Real-World Example

A fictional library search for “Friday closing time” has overlapping lexical and semantic candidate IDs. Fusion promotes a general opening notice because both lists rank it well. A second scoring step identifies the exact closing-time passage and promotes it. The educational reranker uses term matching; a real cross-encoder encodes query and passage jointly.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `ranking_reranking.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import re
from collections import defaultdict


def fuse(rankings, k=10):
    if k <= 0:
        raise ValueError("k must be positive")
    scores = defaultdict(float)
    for ranking in rankings:
        for position, key in enumerate(dict.fromkeys(ranking), start=1):
            scores[key] += 1 / (k + position)
    return sorted(scores, key=lambda key: (-scores[key], key))


def rerank(query, candidates, passages, limit):
    terms = set(re.findall(r"[a-z]+", query.casefold()))
    position = {key: index for index, key in enumerate(candidates)}
    def priority(key):
        text = set(re.findall(r"[a-z]+", passages[key].casefold()))
        return -len(terms & text), position[key]
    if type(limit) is not int or limit < 0:
        raise ValueError("limit must be a nonnegative integer")
    return sorted(candidates, key=priority)[:limit]


def run(payload):
    passages = payload["passages"]
    rankings = [[key for key in ranking if key in passages]
                for ranking in payload["rankings"]]
    fused = fuse(rankings)
    return {"fused": fused,
            "reranked": rerank(payload["query"], fused, passages, payload["limit"])}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `ranking_reranking.json`.

```json
{
  "query": "Friday closing time",
  "rankings": [
    [
      "general",
      "closing"
    ],
    [
      "general",
      "location",
      "closing"
    ]
  ],
  "passages": {
    "general": "Friday opening notice.",
    "closing": "Friday closing time is five.",
    "location": "Visit the east desk."
  },
  "limit": 2
}
```

```powershell
Get-Content -Raw ranking_reranking.json | .\.venv\Scripts\python.exe ranking_reranking.py
```

Expected result:

```json
{
  "fused": [
    "general",
    "closing",
    "location"
  ],
  "reranked": [
    "closing",
    "general"
  ]
}
```

Limit supplied rank entries to IDs in the trusted local passage map. Reciprocal rank fusion puts the overlap-heavy general notice first, then the closing passage. The educational pair scorer reorders the shortlist by query-term evidence, with original fused rank used as a tie-breaker. Production candidates should already be visibility-filtered before they enter this stage.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `ranking_reranking_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from ranking_reranking import run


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
Get-Content -Raw ranking_reranking.json | .\.venv\Scripts\python.exe ranking_reranking_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Index | Record candidate channel, document revision, filters, and sort rank to trace failures. |
| Reranker | Pin the model revision and input limit. Batch bounded pairs and use timeouts with an explicit fallback. |
| Evaluation | Track recall@k before reranking, mean reciprocal rank (MRR), normalized discounted cumulative gain (nDCG), claim support, and latency. |
| Serving | Cache only approved reusable results with scope, query, corpus revision, and reranker version. Preserve stable tie-breaking. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Limit supplied rank entries to IDs in the trusted local passage map.
2. Reciprocal rank fusion puts the overlap-heavy general notice first, then the closing passage.
3. The educational pair scorer reorders the shortlist by query-term evidence, with original fused rank used as a tie-breaker.
4. Production candidates should already be visibility-filtered before they enter this stage.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Candidate starvation | The relevant passage is absent before the second stage. | Raise or diversify retrieval cutoffs and measure candidate recall. |
| Double-counted duplicate | One result appears twice in a channel and gets extra credit. | Deduplicate within each rank list before scoring. |
| Uncalibrated score fusion | High lexical numerical values dominate dense cosine scores. | Use rank fusion or validate score normalization on labeled queries. |
| Input truncation | A closing exception at the end is dropped in the cross-encoder. | Inspect pair limits and preserve critical spans or use smaller evidence chunks. |
| Reranker overload | Tail latency spikes with a wide candidate set. | Cap pair counts, batch where appropriate, and define a measured fallback to first-stage ranking. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Use recall-oriented candidate generation, fuse heterogeneous results when appropriate, then rerank the shortlist by query-document relevance under an explicit budget. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Low latency when the domain is simple and measured recall is sufficient. **Security and maintainability.** Record candidate channel, document revision, filters, and sort rank to trace failures. As the workflow scales, compare this design with cross-encoder reranking using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Direct rank | Low latency when the domain is simple and measured recall is sufficient. |
| Dynamic or distributed operation | Cross-encoder reranking | Can improve precision on close candidates, at the cost of additional inference and input length constraints. |

### 15. Best Practices and Common Mistakes

- Deduplicate by stable chunk revision ID and fuse ranks when raw scores are not calibrated.
- Select a top-k set that preserves necessary evidence and avoids near-duplicate chunks.
- Use rank fusion or validate score normalization on labeled queries.
- Cap pair counts, batch where appropriate, and define a measured fallback to first-stage ranking.
- Record candidate channel, document revision, filters, and sort rank to trace failures.
- Keep increase eligible recall or abstain visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is ranking and reranking?** Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.
2. **What is the input to the lab?** Keyword and vector candidates supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return reranked passages. The output schema should let a caller distinguish it from increase eligible recall or abstain.
4. **What rule decides the main branch?** Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.
5. **How would you explain the idea with an analogy?** A recruiter screens many resumes by basic criteria, then reads the short list more carefully against the job description.

#### Intermediate

1. **What should happen before applying this operation?** Collect bounded ranked outputs from independently scoped keyword and vector searches.
2. **Which state or observation should the next stage receive?** Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
3. **How does the simpler implementation work?** Use scores from a single retriever with minimal processing.
4. **When would you choose the second approach?** Combines incompatible numerical scores, but ignores score magnitude.
5. **How would you diagnose candidate starvation?** The relevant passage is absent before the second stage. Raise or diversify retrieval cutoffs and measure candidate recall.

#### Advanced

1. **Why use one-based ranks?** The first candidate is position one in the stated fusion formula.
2. **What does a cross-encoder score?** It jointly encodes a query-passage pair and outputs a relevance score used to reorder an eligible shortlist.
3. **Why can't reranking improve candidate recall?** It reorders candidates already retrieved. Missing candidates require improved retrieval.
4. **What does MRR emphasize?** It averages the inverse rank of the first relevant result, rewarding early discovery.
5. **What does nDCG add?** It measures graded relevance across positions and normalizes against the ideal ranking.

#### Scenario-based

1. **The happy path ends before relevant evidence in shortlist can be verified. What do you return?** Evaluate stage-specific candidate recall and final ranking quality, along with pair count and tail latency. Keep the reason visible to callers.
2. **An incident shows double-counted duplicate. How do you recover?** One result appears twice in a channel and gets extra credit. Deduplicate within each rank list before scoring.
3. **The request shape is valid but the current release shows input truncation. What should you test?** Inspect pair limits and preserve critical spans or use smaller evidence chunks. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Collect bounded ranked outputs from independently scoped keyword and vector searches. Deduplicate by stable chunk revision ID and fuse ranks when raw scores are not calibrated. Keep the evaluated facts attached to each work item. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings. Select a top-k set that preserves necessary evidence and avoids near-duplicate chunks. Evaluate stage-specific candidate recall and final ranking quality, along with pair count and tail latency.
2. **Upgrade the lab for a multi-tenant production deployment.** Record candidate channel, document revision, filters, and sort rank to trace failures. Pin the model revision and input limit. Batch bounded pairs and use timeouts with an explicit fallback. Track recall@k before reranking, mean reciprocal rank (MRR), normalized discounted cumulative gain (nDCG), claim support, and latency. Cache only approved reusable results with scope, query, corpus revision, and reranker version. Preserve stable tie-breaking. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Use recall-oriented candidate generation, fuse heterogeneous results when appropriate, then rerank the shortlist by query-document relevance under an explicit budget. Deduplicate by stable chunk revision ID and fuse ranks when raw scores are not calibrated.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Candidate starvation | Look for The relevant passage is absent before the second stage. | Raise or diversify retrieval cutoffs and measure candidate recall. |
| Intermediate | Reproduce: Double-counted duplicate | Look for One result appears twice in a channel and gets extra credit. | Deduplicate within each rank list before scoring. |
| Advanced | Reproduce: Uncalibrated score fusion | Look for High lexical numerical values dominate dense cosine scores. | Use rank fusion or validate score normalization on labeled queries. |
| Debugging | Reproduce: Input truncation | Look for A closing exception at the end is dropped in the cross-encoder. | Inspect pair limits and preserve critical spans or use smaller evidence chunks. |
| Production | Reproduce: Reranker overload | Look for Tail latency spikes with a wide candidate set. | Cap pair counts, batch where appropriate, and define a measured fallback to first-stage ranking. |

**Solutions**

1. Build a fixture for this boundary. Raise or diversify retrieval cutoffs and measure candidate recall. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Deduplicate within each rank list before scoring. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Use rank fusion or validate score normalization on labeled queries. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Inspect pair limits and preserve critical spans or use smaller evidence chunks. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Cap pair counts, batch where appropriate, and define a measured fallback to first-stage ranking. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.
- Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.
- What is ranking and reranking? Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.
- What is the input to the lab? Keyword and vector candidates supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return reranked passages. The output schema should let a caller distinguish it from increase eligible recall or abstain.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Collect bounded ranked outputs from independently scoped keyword and vector searches → Deduplicate by stable chunk revision ID and fuse ranks when raw scores are not calibrated → Apply a reranker to eligible query-chunk pairs → Select a top-k set that preserves necessary evidence and avoids near-duplicate chunks → Evaluate stage-specific candidate recall and final ranking quality, along with pair count and tail latency

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is ranking and reranking?**
   - A. Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.
   - B. Keyword and vector candidates supply the facts the workflow evaluates.
   - C. Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.
   - D. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
2. **What is the input to the lab?**
   - A. Use scores from a single retriever with minimal processing.
   - B. Keyword and vector candidates supply the facts the workflow evaluates.
   - C. Return reranked passages. The output schema should let a caller distinguish it from increase eligible recall or abstain.
   - D. A recruiter screens many resumes by basic criteria, then reads the short list more carefully against the job description.
3. **What observable outcome indicates the normal path?**
   - A. Collect bounded ranked outputs from independently scoped keyword and vector searches.
   - B. Combines incompatible numerical scores, but ignores score magnitude.
   - C. Return reranked passages. The output schema should let a caller distinguish it from increase eligible recall or abstain.
   - D. Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.
4. **What rule decides the main branch?**
   - A. A recruiter screens many resumes by basic criteria, then reads the short list more carefully against the job description.
   - B. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
   - C. The relevant passage is absent before the second stage. Raise or diversify retrieval cutoffs and measure candidate recall.
   - D. Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.
5. **How would you explain the idea with an analogy?**
   - A. A recruiter screens many resumes by basic criteria, then reads the short list more carefully against the job description.
   - B. Collect bounded ranked outputs from independently scoped keyword and vector searches.
   - C. Use scores from a single retriever with minimal processing.
   - D. The first candidate is position one in the stated fusion formula.
6. **What should happen before applying this operation?**
   - A. It jointly encodes a query-passage pair and outputs a relevance score used to reorder an eligible shortlist.
   - B. Collect bounded ranked outputs from independently scoped keyword and vector searches.
   - C. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
   - D. Combines incompatible numerical scores, but ignores score magnitude.
7. **Which state or observation should the next stage receive?**
   - A. The relevant passage is absent before the second stage. Raise or diversify retrieval cutoffs and measure candidate recall.
   - B. It reorders candidates already retrieved. Missing candidates require improved retrieval.
   - C. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
   - D. Use scores from a single retriever with minimal processing.
8. **How does the simpler implementation work?**
   - A. Combines incompatible numerical scores, but ignores score magnitude.
   - B. The first candidate is position one in the stated fusion formula.
   - C. It averages the inverse rank of the first relevant result, rewarding early discovery.
   - D. Use scores from a single retriever with minimal processing.
9. **When would you choose the second approach?**
   - A. Combines incompatible numerical scores, but ignores score magnitude.
   - B. The relevant passage is absent before the second stage. Raise or diversify retrieval cutoffs and measure candidate recall.
   - C. It jointly encodes a query-passage pair and outputs a relevance score used to reorder an eligible shortlist.
   - D. It measures graded relevance across positions and normalizes against the ideal ranking.
10. **How would you diagnose candidate starvation?**
   - A. Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.
   - B. The relevant passage is absent before the second stage. Raise or diversify retrieval cutoffs and measure candidate recall.
   - C. The first candidate is position one in the stated fusion formula.
   - D. It reorders candidates already retrieved. Missing candidates require improved retrieval.

#### Conceptual questions

1. Why use one-based ranks?
2. What does a cross-encoder score?
3. Why can't reranking improve candidate recall?
4. What does MRR emphasize?
5. What does nDCG add?

#### Scenario-based questions

1. The happy path ends before relevant evidence in shortlist can be verified. What do you return?
2. An incident shows double-counted duplicate. How do you recover?
3. The request shape is valid but the current release shows input truncation. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Ranking orders retrieved candidates by relevance. Reranking re-scores a manageable candidate set with a more discriminating signal.
2. B. Keyword and vector candidates supply the facts the workflow evaluates.
3. C. Return reranked passages. The output schema should let a caller distinguish it from increase eligible recall or abstain.
4. D. Reciprocal rank fusion score for a document is Σ 1/(k + rank_i), using one-based positions and ignoring lists where it is absent. k dampens rank differences. The lab uses k=10 for easy inspection.
5. A. A recruiter screens many resumes by basic criteria, then reads the short list more carefully against the job description.
6. B. Collect bounded ranked outputs from independently scoped keyword and vector searches.
7. C. Apply a reranker to eligible query-chunk pairs. A cross-encoder reads both texts jointly and differs from precomputed bi-encoder embeddings.
8. D. Use scores from a single retriever with minimal processing.
9. A. Combines incompatible numerical scores, but ignores score magnitude.
10. B. The relevant passage is absent before the second stage. Raise or diversify retrieval cutoffs and measure candidate recall.

**Conceptual**

1. The first candidate is position one in the stated fusion formula.
2. It jointly encodes a query-passage pair and outputs a relevance score used to reorder an eligible shortlist.
3. It reorders candidates already retrieved. Missing candidates require improved retrieval.
4. It averages the inverse rank of the first relevant result, rewarding early discovery.
5. It measures graded relevance across positions and normalizes against the ideal ranking.

**Scenario-based**

1. Evaluate stage-specific candidate recall and final ranking quality, along with pair count and tail latency. Keep the reason visible to callers.
2. One result appears twice in a channel and gets extra credit. Deduplicate within each rank list before scoring.
3. Inspect pair limits and preserve critical spans or use smaller evidence chunks. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study typed graph state and boundaries. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Review reported sensitivity to evidence position in long inputs. [Lost in the Middle](https://arxiv.org/abs/2307.03172).
- Compare bi-encoder candidate search with cross-encoder reranking. [Sentence Transformers retrieve and rerank](https://sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html).
- Read the original rank-combination approach. [Reciprocal Rank Fusion paper](https://cormack.uwaterloo.ca/cormack/cormacksigir09-rrf.pdf).

---

## 5.3 Context Trimming

### 1. Introduction

Context trimming removes whole context items to fit an input budget while preserving required material.

A context selector assigns roles, priority, group boundaries, and costs to eligible blocks, then drops lower-value units before serialization.

**Analogy.** A reporter packing a brief leaves out duplicate pages while keeping the assignment, primary evidence, and latest instructions.

> 💡 **In Hinglish**
> Budget tight ho toh low-value blocks hatao. Tool call aur result ki pair saath rakho.

### 2. Why Is It Required?

Simply slicing the last tokens of a conversation can drop system policy or leave a tool result without its call. Keeping every candidate increases cost and can bury the strongest evidence in irrelevant text. Trimming makes evaluation possible by declaring protected items, disposable groups, priorities, and a failure path when protected context alone cannot fit.

### 3. Prerequisites

- Review Ranking and Reranking and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **reserve required groups and pack optional blocks** step needs.

### 4. Internal Working

1. Label each block by role, source, required flag, grouping, and estimated cost.
2. Pin governing instructions, the current request, and any necessary schemas or tool state.
3. Group coherent tool call and response units and reject invalid dependencies before selection.
4. Pack optional blocks by measured value and integrate them in their safe logical order.
5. Recount serialized context and report omitted groups or an explicit overflow outcome.

**Calculation or invariant.** After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Authorized context groups and slot budget] --> B[Reserve required groups and pack optional blocks]
    B --> C{Required minimum fits?}
    C -->|Yes| D[Emit coherent selected groups]
    C -->|No| E[Reject or compact eligible material]
```

The first node receives **authorized context groups and slot budget**. The **reserve required groups and pack optional blocks** step evaluates the state and selects a branch. Consumers can distinguish **emit coherent selected groups** from **reject or compact eligible material** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Recent-tail trimming | Keep a bounded number of recent complete turns. | Cheap for basic chat but early constraints and evidence may be lost. |
| Priority packing | Keep required groups and sort optional blocks by relevance and freshness. | Flexible and auditable, but greedy order may be suboptimal. |
| Budget optimization | Formulate optional selection as a constrained subset problem with dependencies. | Higher utilization for complex tasks, at the cost of estimation and computation. |

### 7. Real-World Example

A fictional workshop assistant has nine context units. System policy and the question use four. A complete tool-call/result group costs four and fits. Old history costs three and is dropped. The run keeps display order for retained groups, which can differ from selection order.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `context_trimming.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    groups = payload["groups"]
    budget = payload["budget"]
    ids = [group["id"] for group in groups]
    if type(budget) is not int or budget < 0 or len(ids) != len(set(ids)):
        raise ValueError("invalid budget or duplicate group")
    if any(type(group["cost"]) is not int or group["cost"] < 0 for group in groups):
        raise ValueError("group costs must be nonnegative integers")

    selected = {group["id"] for group in groups if group["required"]}
    used = sum(group["cost"] for group in groups if group["id"] in selected)
    if used > budget:
        return {"status": "required_overflow", "required_cost": used}

    optional = [group for group in groups if not group["required"]]
    optional.sort(key=lambda item: (-item["priority"], item["id"]))
    for group in optional:
        if used + group["cost"] <= budget:
            selected.add(group["id"])
            used += group["cost"]
    return {"status": "packed", "kept": [key for key in ids if key in selected],
            "dropped": [key for key in ids if key not in selected], "used": used}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `context_trimming.json`.

```json
{
  "budget": 9,
  "groups": [
    {
      "id": "policy",
      "required": true,
      "cost": 2,
      "priority": 0
    },
    {
      "id": "old-history",
      "required": false,
      "cost": 3,
      "priority": 1
    },
    {
      "id": "tool-pair",
      "required": false,
      "cost": 4,
      "priority": 5
    },
    {
      "id": "question",
      "required": true,
      "cost": 2,
      "priority": 0
    }
  ]
}
```

```powershell
Get-Content -Raw context_trimming.json | .\.venv\Scripts\python.exe context_trimming.py
```

Expected result:

```json
{
  "status": "packed",
  "kept": [
    "policy",
    "tool-pair",
    "question"
  ],
  "dropped": [
    "old-history"
  ],
  "used": 8
}
```

Reserve the required items first. Rank the optional groups, retain the whole four-unit tool pair, and skip the old history when it cannot fit. Emit retained IDs in the original order. The inputs describe groups already validated by a caller; the example does not parse provider tool messages.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `context_trimming_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from context_trimming import run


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
Get-Content -Raw context_trimming.json | .\.venv\Scripts\python.exe context_trimming_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Context policy | Keep required-role ordering and tool protocol invariants explicit. Log omitted group IDs rather than sensitive content. |
| Selection | Assign relevance and trust separately. Filter restricted content before trimming. |
| Model serving | Fit the final rendered request within provider limits and reserve answer capacity. |
| Quality | Measure task accuracy, omitted-support rate, and latency by context-length cohort. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Reserve the required items first.
2. Rank the optional groups, retain the whole four-unit tool pair, and skip the old history when it cannot fit.
3. Emit retained IDs in the original order.
4. The inputs describe groups already validated by a caller; the example does not parse provider tool messages.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Pinned policy lost | Trimming changes an authorization or output rule. | Mark governing roles as required and fail if they do not fit. |
| Broken tool pair | A result appears without its call. | Group messages and validate final ordering against provider requirements. |
| One giant optional block | A high-priority large passage blocks all smaller ones. | Skip oversized optional units and consider smaller evidence chunks. |
| Middle burying | The decisive citation is surrounded by duplicated snippets. | Deduplicate and test evidence placement on representative questions. |
| Hidden overflow | The estimated input fits but serialized schemas exceed the cap. | Count the serialized request or maintain measured overhead and a margin. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A context selector assigns roles, priority, group boundaries, and costs to eligible blocks, then drops lower-value units before serialization. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Cheap for basic chat but early constraints and evidence may be lost. **Security and maintainability.** Keep required-role ordering and tool protocol invariants explicit. Log omitted group IDs rather than sensitive content. As the workflow scales, compare this design with budget optimization using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Recent-tail trimming | Cheap for basic chat but early constraints and evidence may be lost. |
| Dynamic or distributed operation | Budget optimization | Higher utilization for complex tasks, at the cost of estimation and computation. |

### 15. Best Practices and Common Mistakes

- Pin governing instructions, the current request, and any necessary schemas or tool state.
- Pack optional blocks by measured value and integrate them in their safe logical order.
- Skip oversized optional units and consider smaller evidence chunks.
- Count the serialized request or maintain measured overhead and a margin.
- Keep required-role ordering and tool protocol invariants explicit. Log omitted group IDs rather than sensitive content.
- Keep reject or compact eligible material visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is context trimming?** Context trimming removes whole context items to fit an input budget while preserving required material.
2. **What is the input to the lab?** Authorized context groups and slot budget supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Emit coherent selected groups. The output schema should let a caller distinguish it from reject or compact eligible material.
4. **What rule decides the main branch?** After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.
5. **How would you explain the idea with an analogy?** A reporter packing a brief leaves out duplicate pages while keeping the assignment, primary evidence, and latest instructions.

#### Intermediate

1. **What should happen before applying this operation?** Label each block by role, source, required flag, grouping, and estimated cost.
2. **Which state or observation should the next stage receive?** Group coherent tool call and response units and reject invalid dependencies before selection.
3. **How does the simpler implementation work?** Keep a bounded number of recent complete turns.
4. **When would you choose the second approach?** Flexible and auditable, but greedy order may be suboptimal.
5. **How would you diagnose pinned policy lost?** Trimming changes an authorization or output rule. Mark governing roles as required and fail if they do not fit.

#### Advanced

1. **How is trimming different from compaction?** Trimming removes whole units. Compaction rewrites or extracts a smaller representation of selected information.
2. **Why keep tool messages grouped?** Request protocols and future reasoning can require the original call and its response together.
3. **What is the lost-in-the-middle problem?** Some models use crucial evidence less effectively in the middle of long inputs, even if it fits.
4. **Is greedy priority packing globally optimal?** No. It can miss a higher-value combination of smaller items.
5. **What does a protected group mean?** It is required for valid operation or correct interpretation and cannot be silently dropped.

#### Scenario-based

1. **The happy path ends before required minimum fits can be verified. What do you return?** Recount serialized context and report omitted groups or an explicit overflow outcome. Keep the reason visible to callers.
2. **An incident shows broken tool pair. How do you recover?** A result appears without its call. Group messages and validate final ordering against provider requirements.
3. **The request shape is valid but the current release shows middle burying. What should you test?** Deduplicate and test evidence placement on representative questions. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Label each block by role, source, required flag, grouping, and estimated cost. Pin governing instructions, the current request, and any necessary schemas or tool state. Keep the evaluated facts attached to each work item. Group coherent tool call and response units and reject invalid dependencies before selection. Pack optional blocks by measured value and integrate them in their safe logical order. Recount serialized context and report omitted groups or an explicit overflow outcome.
2. **Upgrade the lab for a multi-tenant production deployment.** Keep required-role ordering and tool protocol invariants explicit. Log omitted group IDs rather than sensitive content. Assign relevance and trust separately. Filter restricted content before trimming. Fit the final rendered request within provider limits and reserve answer capacity. Measure task accuracy, omitted-support rate, and latency by context-length cohort. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A context selector assigns roles, priority, group boundaries, and costs to eligible blocks, then drops lower-value units before serialization. Pin governing instructions, the current request, and any necessary schemas or tool state.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Pinned policy lost | Look for Trimming changes an authorization or output rule. | Mark governing roles as required and fail if they do not fit. |
| Intermediate | Reproduce: Broken tool pair | Look for A result appears without its call. | Group messages and validate final ordering against provider requirements. |
| Advanced | Reproduce: One giant optional block | Look for A high-priority large passage blocks all smaller ones. | Skip oversized optional units and consider smaller evidence chunks. |
| Debugging | Reproduce: Middle burying | Look for The decisive citation is surrounded by duplicated snippets. | Deduplicate and test evidence placement on representative questions. |
| Production | Reproduce: Hidden overflow | Look for The estimated input fits but serialized schemas exceed the cap. | Count the serialized request or maintain measured overhead and a margin. |

**Solutions**

1. Build a fixture for this boundary. Mark governing roles as required and fail if they do not fit. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Group messages and validate final ordering against provider requirements. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Skip oversized optional units and consider smaller evidence chunks. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Deduplicate and test evidence placement on representative questions. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Count the serialized request or maintain measured overhead and a margin. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Context trimming removes whole context items to fit an input budget while preserving required material.
- After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.
- What is context trimming? Context trimming removes whole context items to fit an input budget while preserving required material.
- What is the input to the lab? Authorized context groups and slot budget supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Emit coherent selected groups. The output schema should let a caller distinguish it from reject or compact eligible material.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Label each block by role, source, required flag, grouping, and estimated cost → Pin governing instructions, the current request, and any necessary schemas or tool state → Group coherent tool call and response units and reject invalid dependencies before selection → Pack optional blocks by measured value and integrate them in their safe logical order → Recount serialized context and report omitted groups or an explicit overflow outcome

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is context trimming?**
   - A. Context trimming removes whole context items to fit an input budget while preserving required material.
   - B. Authorized context groups and slot budget supply the facts the workflow evaluates.
   - C. After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.
   - D. Group coherent tool call and response units and reject invalid dependencies before selection.
2. **What is the input to the lab?**
   - A. Keep a bounded number of recent complete turns.
   - B. Authorized context groups and slot budget supply the facts the workflow evaluates.
   - C. Emit coherent selected groups. The output schema should let a caller distinguish it from reject or compact eligible material.
   - D. A reporter packing a brief leaves out duplicate pages while keeping the assignment, primary evidence, and latest instructions.
3. **What observable outcome indicates the normal path?**
   - A. Label each block by role, source, required flag, grouping, and estimated cost.
   - B. Flexible and auditable, but greedy order may be suboptimal.
   - C. Emit coherent selected groups. The output schema should let a caller distinguish it from reject or compact eligible material.
   - D. After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.
4. **What rule decides the main branch?**
   - A. A reporter packing a brief leaves out duplicate pages while keeping the assignment, primary evidence, and latest instructions.
   - B. Group coherent tool call and response units and reject invalid dependencies before selection.
   - C. Trimming changes an authorization or output rule. Mark governing roles as required and fail if they do not fit.
   - D. After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.
5. **How would you explain the idea with an analogy?**
   - A. A reporter packing a brief leaves out duplicate pages while keeping the assignment, primary evidence, and latest instructions.
   - B. Label each block by role, source, required flag, grouping, and estimated cost.
   - C. Keep a bounded number of recent complete turns.
   - D. Trimming removes whole units. Compaction rewrites or extracts a smaller representation of selected information.
6. **What should happen before applying this operation?**
   - A. Request protocols and future reasoning can require the original call and its response together.
   - B. Label each block by role, source, required flag, grouping, and estimated cost.
   - C. Group coherent tool call and response units and reject invalid dependencies before selection.
   - D. Flexible and auditable, but greedy order may be suboptimal.
7. **Which state or observation should the next stage receive?**
   - A. Trimming changes an authorization or output rule. Mark governing roles as required and fail if they do not fit.
   - B. Some models use crucial evidence less effectively in the middle of long inputs, even if it fits.
   - C. Group coherent tool call and response units and reject invalid dependencies before selection.
   - D. Keep a bounded number of recent complete turns.
8. **How does the simpler implementation work?**
   - A. Flexible and auditable, but greedy order may be suboptimal.
   - B. Trimming removes whole units. Compaction rewrites or extracts a smaller representation of selected information.
   - C. No. It can miss a higher-value combination of smaller items.
   - D. Keep a bounded number of recent complete turns.
9. **When would you choose the second approach?**
   - A. Flexible and auditable, but greedy order may be suboptimal.
   - B. Trimming changes an authorization or output rule. Mark governing roles as required and fail if they do not fit.
   - C. Request protocols and future reasoning can require the original call and its response together.
   - D. It is required for valid operation or correct interpretation and cannot be silently dropped.
10. **How would you diagnose pinned policy lost?**
   - A. Context trimming removes whole context items to fit an input budget while preserving required material.
   - B. Trimming changes an authorization or output rule. Mark governing roles as required and fail if they do not fit.
   - C. Trimming removes whole units. Compaction rewrites or extracts a smaller representation of selected information.
   - D. Some models use crucial evidence less effectively in the middle of long inputs, even if it fits.

#### Conceptual questions

1. How is trimming different from compaction?
2. Why keep tool messages grouped?
3. What is the lost-in-the-middle problem?
4. Is greedy priority packing globally optimal?
5. What does a protected group mean?

#### Scenario-based questions

1. The happy path ends before required minimum fits can be verified. What do you return?
2. An incident shows broken tool pair. How do you recover?
3. The request shape is valid but the current release shows middle burying. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Context trimming removes whole context items to fit an input budget while preserving required material.
2. B. Authorized context groups and slot budget supply the facts the workflow evaluates.
3. C. Emit coherent selected groups. The output schema should let a caller distinguish it from reject or compact eligible material.
4. D. After reserving required tokens, each optional group must fit wholly in the remaining budget. A hard dependency is satisfied only if all required groups needed for that block are retained.
5. A. A reporter packing a brief leaves out duplicate pages while keeping the assignment, primary evidence, and latest instructions.
6. B. Label each block by role, source, required flag, grouping, and estimated cost.
7. C. Group coherent tool call and response units and reject invalid dependencies before selection.
8. D. Keep a bounded number of recent complete turns.
9. A. Flexible and auditable, but greedy order may be suboptimal.
10. B. Trimming changes an authorization or output rule. Mark governing roles as required and fail if they do not fit.

**Conceptual**

1. Trimming removes whole units. Compaction rewrites or extracts a smaller representation of selected information.
2. Request protocols and future reasoning can require the original call and its response together.
3. Some models use crucial evidence less effectively in the middle of long inputs, even if it fits.
4. No. It can miss a higher-value combination of smaller items.
5. It is required for valid operation or correct interpretation and cannot be silently dropped.

**Scenario-based**

1. Recount serialized context and report omitted groups or an explicit overflow outcome. Keep the reason visible to callers.
2. A result appears without its call. Group messages and validate final ordering against provider requirements.
3. Deduplicate and test evidence placement on representative questions. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study how state becomes model-facing context. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Consider position sensitivity when assembling long prompts. [Lost in the Middle](https://arxiv.org/abs/2307.03172).
- Review roles, content blocks, and tool-call/result message boundaries. [LangChain messages](https://docs.langchain.com/oss/python/langchain/messages).

---

## 5.4 Context Compaction

### 1. Introduction

Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.

A compactor builds auditable, source-linked state from a stable slice, preserves open work and critical qualifiers, then validates the result before using it as model context.

**Analogy.** An editor condenses a long repair log into current status, unresolved tasks, and references to the original entries.

> 💡 **In Hinglish**
> Context chhota karo, lekin date, condition, negation aur citation ko mat badlo.

### 2. Why Is It Required?

Dropping old messages can remove a promise, condition, or open tool action. Copying all of them into every prompt is expensive. A compact snapshot keeps selected state without passing the full stream to the model. Over-aggressive summary prose can change “not confirmed” to “confirmed” or discard the exception defining applicability. Use structural validation before trusting the result.

### 3. Prerequisites

- Review Context Trimming and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **project facts and open items** step needs.

### 4. Internal Working

1. Freeze the active task and choose a stable event prefix with an explicit cursor.
2. Separate exact obligations and claims from compressible explanatory or historical prose.
3. Project latest state per key while retaining evidence references and version ordering.
4. Validate values, negation, deadlines, quantities, open tasks, and citation provenance.
5. Use the compact snapshot as a derived view and rehydrate original authorized source when precision or revalidation is needed.

**Calculation or invariant.** For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Ordered source events with revision] --> B[Project facts and open items]
    B --> C{Required evidence retained?}
    C -->|Yes| D[Return compact state and cursor]
    C -->|No| E[Declare insufficient state or reload source]
```

The first node receives **ordered source events with revision**. The **project facts and open items** step evaluates the state and selects a branch. Consumers can distinguish **return compact state and cursor** from **declare insufficient state or reload source** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Structured projection | Select stable fields and actions by sequence. | Deterministic and easy to verify, but cannot summarize arbitrary explanations. |
| Extractive compression | Keep selected source spans without rewriting them. | Preserves wording and citation anchors, with less compression. |
| Abstractive compression | Generate a concise view using a constrained model and validate it against source. | Can save tokens on narrative, but may invent or invert important details. |

### 7. Real-World Example

A fictional studio booking initially has a 6 PM slot and later gets corrected to 5 PM. The compact view preserves only the latest slot, its source event, and a still-open accessibility check. An unrelated note is ignored. The snapshot is a temporary context projection rather than a policy to retain the transcript indefinitely.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `context_compaction.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    events = payload["events"]
    ids = [row["id"] for row in events]
    if ids != sorted(set(ids)):
        raise ValueError("events must have unique increasing IDs")
    by_field, pending = {}, {}
    for event in events:
        kind = event["kind"]
        if kind == "fact":
            by_field[event["key"]] = {"value": event["value"], "source": event["id"]}
        elif kind == "open":
            pending[event["key"]] = event["id"]
        elif kind == "close":
            pending.pop(event["key"], None)
    missing = sorted(set(payload["required_fields"]) - by_field.keys())
    return {"status": "ready" if not missing else "missing_required",
            "through": ids[-1] if ids else None,
            "facts": by_field, "open": pending, "missing": missing}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `context_compaction.json`.

```json
{
  "required_fields": [
    "start"
  ],
  "events": [
    {
      "id": 1,
      "kind": "fact",
      "key": "start",
      "value": "18:00"
    },
    {
      "id": 2,
      "kind": "note",
      "value": "Bring examples"
    },
    {
      "id": 3,
      "kind": "open",
      "key": "accessibility-check"
    },
    {
      "id": 4,
      "kind": "fact",
      "key": "start",
      "value": "17:00"
    }
  ]
}
```

```powershell
Get-Content -Raw context_compaction.json | .\.venv\Scripts\python.exe context_compaction.py
```

Expected result:

```json
{
  "status": "ready",
  "through": 4,
  "facts": {
    "start": {
      "value": "17:00",
      "source": 4
    }
  },
  "open": {
    "accessibility-check": 3
  },
  "missing": []
}
```

Validate event order, replace superseded values by key, and preserve the open action with its source. The newest accepted event sets the meeting time. The result carries a cursor and reports missing required facts, so a later step can decide whether it has sufficient context.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `context_compaction_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from context_compaction import run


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
Get-Content -Raw context_compaction.json | .\.venv\Scripts\python.exe context_compaction_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Schema | Store version, source cursor, source record IDs, retained facts, unresolved work, and reason for discarded material. |
| Concurrency | Freeze a prefix and compare-and-set output on its version. Merge the later tail separately. |
| Cost | Measure token savings from compaction against compactor calls and errors. Prefer deterministic projection for typed state. |
| Validation | Maintain labeled counterexamples covering negation, dates, quantities, conflict, and provenance. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Validate event order, replace superseded values by key, and preserve the open action with its source.
2. The newest accepted event sets the meeting time.
3. The result carries a cursor and reports missing required facts, so a later step can decide whether it has sufficient context.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Change inversion | A negative or tentative source becomes a positive claim. | Preserve qualifiers structurally and check them against event text. |
| Lost open action | The next run fails to verify an outstanding task. | Keep open obligations as explicit structured entries. |
| Stale snapshot | Updated booking is absent from compacted context. | Bind compaction to current source revision and rebuild on change. |
| Invalid citation | The summary references an event absent from authorized material. | Retain immutable source locators and validate visibility and revision. |
| Compaction replay | A retry imports the same prefix twice. | Use a cursor and version-guarded state writes if persisting snapshots. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A compactor builds auditable, source-linked state from a stable slice, preserves open work and critical qualifiers, then validates the result before using it as model context. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Deterministic and easy to verify, but cannot summarize arbitrary explanations. **Security and maintainability.** Store version, source cursor, source record IDs, retained facts, unresolved work, and reason for discarded material. As the workflow scales, compare this design with abstractive compression using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Structured projection | Deterministic and easy to verify, but cannot summarize arbitrary explanations. |
| Dynamic or distributed operation | Abstractive compression | Can save tokens on narrative, but may invent or invert important details. |

### 15. Best Practices and Common Mistakes

- Separate exact obligations and claims from compressible explanatory or historical prose.
- Validate values, negation, deadlines, quantities, open tasks, and citation provenance.
- Bind compaction to current source revision and rebuild on change.
- Use a cursor and version-guarded state writes if persisting snapshots.
- Store version, source cursor, source record IDs, retained facts, unresolved work, and reason for discarded material.
- Keep declare insufficient state or reload source visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is context compaction?** Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.
2. **What is the input to the lab?** Ordered source events with revision supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return compact state and cursor. The output schema should let a caller distinguish it from declare insufficient state or reload source.
4. **What rule decides the main branch?** For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.
5. **How would you explain the idea with an analogy?** An editor condenses a long repair log into current status, unresolved tasks, and references to the original entries.

#### Intermediate

1. **What should happen before applying this operation?** Freeze the active task and choose a stable event prefix with an explicit cursor.
2. **Which state or observation should the next stage receive?** Project latest state per key while retaining evidence references and version ordering.
3. **How does the simpler implementation work?** Select stable fields and actions by sequence.
4. **When would you choose the second approach?** Preserves wording and citation anchors, with less compression.
5. **How would you diagnose change inversion?** A negative or tentative source becomes a positive claim. Preserve qualifiers structurally and check them against event text.

#### Advanced

1. **How does context compaction differ from memory summarization?** Compaction targets the current request and context limit. Memory summarization can create a retained record with its own lifecycle and eligibility policy.
2. **What is rehydration?** Re-fetch the authorized original spans to recover details that the compact snapshot omits.
3. **Why keep an event cursor?** It identifies the frozen prefix included in the snapshot and supports safe incremental updates.
4. **When is extractive compression attractive?** When wording and citations must remain exact or when an abstractive model introduces unacceptable errors.
5. **What if required state cannot fit after compaction?** Use an approved larger context or split the task. Otherwise surface an explicit capacity failure.

#### Scenario-based

1. **The happy path ends before required evidence retained can be verified. What do you return?** Use the compact snapshot as a derived view and rehydrate original authorized source when precision or revalidation is needed. Keep the reason visible to callers.
2. **An incident shows lost open action. How do you recover?** The next run fails to verify an outstanding task. Keep open obligations as explicit structured entries.
3. **The request shape is valid but the current release shows invalid citation. What should you test?** Retain immutable source locators and validate visibility and revision. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Freeze the active task and choose a stable event prefix with an explicit cursor. Separate exact obligations and claims from compressible explanatory or historical prose. Keep the evaluated facts attached to each work item. Project latest state per key while retaining evidence references and version ordering. Validate values, negation, deadlines, quantities, open tasks, and citation provenance. Use the compact snapshot as a derived view and rehydrate original authorized source when precision or revalidation is needed.
2. **Upgrade the lab for a multi-tenant production deployment.** Store version, source cursor, source record IDs, retained facts, unresolved work, and reason for discarded material. Freeze a prefix and compare-and-set output on its version. Merge the later tail separately. Measure token savings from compaction against compactor calls and errors. Prefer deterministic projection for typed state. Maintain labeled counterexamples covering negation, dates, quantities, conflict, and provenance. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A compactor builds auditable, source-linked state from a stable slice, preserves open work and critical qualifiers, then validates the result before using it as model context. Separate exact obligations and claims from compressible explanatory or historical prose.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Change inversion | Look for A negative or tentative source becomes a positive claim. | Preserve qualifiers structurally and check them against event text. |
| Intermediate | Reproduce: Lost open action | Look for The next run fails to verify an outstanding task. | Keep open obligations as explicit structured entries. |
| Advanced | Reproduce: Stale snapshot | Look for Updated booking is absent from compacted context. | Bind compaction to current source revision and rebuild on change. |
| Debugging | Reproduce: Invalid citation | Look for The summary references an event absent from authorized material. | Retain immutable source locators and validate visibility and revision. |
| Production | Reproduce: Compaction replay | Look for A retry imports the same prefix twice. | Use a cursor and version-guarded state writes if persisting snapshots. |

**Solutions**

1. Build a fixture for this boundary. Preserve qualifiers structurally and check them against event text. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Keep open obligations as explicit structured entries. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Bind compaction to current source revision and rebuild on change. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Retain immutable source locators and validate visibility and revision. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Use a cursor and version-guarded state writes if persisting snapshots. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.
- For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.
- What is context compaction? Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.
- What is the input to the lab? Ordered source events with revision supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return compact state and cursor. The output schema should let a caller distinguish it from declare insufficient state or reload source.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Freeze the active task and choose a stable event prefix with an explicit cursor → Separate exact obligations and claims from compressible explanatory or historical prose → Project latest state per key while retaining evidence references and version ordering → Validate values, negation, deadlines, quantities, open tasks, and citation provenance → Use the compact snapshot as a derived view and rehydrate original authorized source when precision or revalidation is needed

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is context compaction?**
   - A. Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.
   - B. Ordered source events with revision supply the facts the workflow evaluates.
   - C. For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.
   - D. Project latest state per key while retaining evidence references and version ordering.
2. **What is the input to the lab?**
   - A. Select stable fields and actions by sequence.
   - B. Ordered source events with revision supply the facts the workflow evaluates.
   - C. Return compact state and cursor. The output schema should let a caller distinguish it from declare insufficient state or reload source.
   - D. An editor condenses a long repair log into current status, unresolved tasks, and references to the original entries.
3. **What observable outcome indicates the normal path?**
   - A. Freeze the active task and choose a stable event prefix with an explicit cursor.
   - B. Preserves wording and citation anchors, with less compression.
   - C. Return compact state and cursor. The output schema should let a caller distinguish it from declare insufficient state or reload source.
   - D. For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.
4. **What rule decides the main branch?**
   - A. An editor condenses a long repair log into current status, unresolved tasks, and references to the original entries.
   - B. Project latest state per key while retaining evidence references and version ordering.
   - C. A negative or tentative source becomes a positive claim. Preserve qualifiers structurally and check them against event text.
   - D. For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.
5. **How would you explain the idea with an analogy?**
   - A. An editor condenses a long repair log into current status, unresolved tasks, and references to the original entries.
   - B. Freeze the active task and choose a stable event prefix with an explicit cursor.
   - C. Select stable fields and actions by sequence.
   - D. Compaction targets the current request and context limit. Memory summarization can create a retained record with its own lifecycle and eligibility policy.
6. **What should happen before applying this operation?**
   - A. Re-fetch the authorized original spans to recover details that the compact snapshot omits.
   - B. Freeze the active task and choose a stable event prefix with an explicit cursor.
   - C. Project latest state per key while retaining evidence references and version ordering.
   - D. Preserves wording and citation anchors, with less compression.
7. **Which state or observation should the next stage receive?**
   - A. A negative or tentative source becomes a positive claim. Preserve qualifiers structurally and check them against event text.
   - B. It identifies the frozen prefix included in the snapshot and supports safe incremental updates.
   - C. Project latest state per key while retaining evidence references and version ordering.
   - D. Select stable fields and actions by sequence.
8. **How does the simpler implementation work?**
   - A. Preserves wording and citation anchors, with less compression.
   - B. Compaction targets the current request and context limit. Memory summarization can create a retained record with its own lifecycle and eligibility policy.
   - C. When wording and citations must remain exact or when an abstractive model introduces unacceptable errors.
   - D. Select stable fields and actions by sequence.
9. **When would you choose the second approach?**
   - A. Preserves wording and citation anchors, with less compression.
   - B. A negative or tentative source becomes a positive claim. Preserve qualifiers structurally and check them against event text.
   - C. Re-fetch the authorized original spans to recover details that the compact snapshot omits.
   - D. Use an approved larger context or split the task. Otherwise surface an explicit capacity failure.
10. **How would you diagnose change inversion?**
   - A. Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.
   - B. A negative or tentative source becomes a positive claim. Preserve qualifiers structurally and check them against event text.
   - C. Compaction targets the current request and context limit. Memory summarization can create a retained record with its own lifecycle and eligibility policy.
   - D. It identifies the frozen prefix included in the snapshot and supports safe incremental updates.

#### Conceptual questions

1. How does context compaction differ from memory summarization?
2. What is rehydration?
3. Why keep an event cursor?
4. When is extractive compression attractive?
5. What if required state cannot fit after compaction?

#### Scenario-based questions

1. The happy path ends before required evidence retained can be verified. What do you return?
2. An incident shows lost open action. How do you recover?
3. The request shape is valid but the current release shows invalid citation. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Context compaction rewrites selected context into a smaller representation while retaining facts needed for the task.
2. B. Ordered source events with revision supply the facts the workflow evaluates.
3. C. Return compact state and cursor. The output schema should let a caller distinguish it from declare insufficient state or reload source.
4. D. For each mutable fact, choose the latest authorized accepted event in the frozen order. Compression ratio is input tokens divided by compacted tokens, measured with the same tokenizer. Higher compression is useful only if required facts and citations survive.
5. A. An editor condenses a long repair log into current status, unresolved tasks, and references to the original entries.
6. B. Freeze the active task and choose a stable event prefix with an explicit cursor.
7. C. Project latest state per key while retaining evidence references and version ordering.
8. D. Select stable fields and actions by sequence.
9. A. Preserves wording and citation anchors, with less compression.
10. B. A negative or tentative source becomes a positive claim. Preserve qualifiers structurally and check them against event text.

**Conceptual**

1. Compaction targets the current request and context limit. Memory summarization can create a retained record with its own lifecycle and eligibility policy.
2. Re-fetch the authorized original spans to recover details that the compact snapshot omits.
3. It identifies the frozen prefix included in the snapshot and supports safe incremental updates.
4. When wording and citations must remain exact or when an abstractive model introduces unacceptable errors.
5. Use an approved larger context or split the task. Otherwise surface an explicit capacity failure.

**Scenario-based**

1. Use the compact snapshot as a derived view and rehydrate original authorized source when precision or revalidation is needed. Keep the reason visible to callers.
2. The next run fails to verify an outstanding task. Keep open obligations as explicit structured entries.
3. Retain immutable source locators and validate visibility and revision. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study how state becomes model-facing context. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Consider position sensitivity when assembling long prompts. [Lost in the Middle](https://arxiv.org/abs/2307.03172).
- Review research on task-agnostic prompt compression and fidelity. [LLMLingua-2 paper](https://arxiv.org/abs/2403.12968).
- Compare message trimming and summarizing state. [LangGraph memory guide](https://docs.langchain.com/oss/python/langgraph/add-memory).

---

## 5.5 Token Budget Management

### 1. Introduction

Token budget management determines how much input can be sent while reserving capacity for the expected output.

Budget enforcement uses model-specific token accounting and the provider's actual limits to fit required roles, tool schemas, evidence, context, and output into an allowed request.

**Analogy.** A backpack has a fixed capacity. Reserve room for required gear first, then add optional items that fit.

> 💡 **In Hinglish**
> Context window mein prompt aur answer dono ke liye jagah chahiye. Tools aur formatting ka overhead bhi count karo.

### 2. Why Is It Required?

Rough character counts can fail on code, multilingual data, or identifiers. The user's question might fit alone while a large tool registry or chat history exceeds the context window. A request can also fit yet leave too little room for a valid answer. Compute explicit reserves and verify actual usage to tune the estimator.

### 3. Prerequisites

- Review Context Compaction and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **reserve output and validate pinned input** step needs.

### 4. Internal Working

1. Read the model's documented context, input, and maximum output constraints for the chosen API.
2. Reserve expected output, separate protocol overhead where necessary, and keep a measured safety margin.
3. Count required input using the matching tokenizer or supported provider accounting.
4. Pack optional evidence as complete chunks and recount the fully assembled request.
5. Record actual usage, input overflow, truncation outcome, and per-stage token cost. Update assumptions if model or schema versions change.

**Calculation or invariant.** Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Model limits and candidate request] --> B[Reserve output and validate pinned input]
    B --> C{Input fits operational budget?}
    C -->|Yes| D[Pack eligible evidence]
    C -->|No| E[Compact or fail explicitly]
```

The first node receives **model limits and candidate request**. The **reserve output and validate pinned input** step evaluates the state and selects a branch. Consumers can distinguish **pack eligible evidence** from **compact or fail explicitly** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Static allowance | Assign fixed budgets to roles, evidence, and output. | Simple and predictable, but wastes capacity on short inputs. |
| Dynamic packing | Recompute remaining allowance for each request before adding optional context. | More efficient and resilient, with additional counting and tests. |
| Model-aware delegation | Use provider count endpoints or response usage to calibrate speculative local estimates. | Better alignment with deployed limits, but may add latency or provider dependence. |

### 7. Real-World Example

A fictional schedule assistant has an illustrative 16-token context budget. It reserves four output tokens, one margin token, and two framing tokens. The policy and question use five text tokens, leaving four for optional evidence. The first passage fits exactly and the second is omitted under the demonstration counts.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `token_budget.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    values = [payload[key] for key in ("window", "output_reserve", "safety", "framing")]
    if any(type(value) is not int or value < 0 for value in values):
        raise ValueError("limits and reservations must be nonnegative integers")
    window, output, safety, framing = values
    cap = window - output - safety
    blocks = payload["required"] + payload["candidates"]
    if any(type(block["tokens"]) is not int or block["tokens"] < 0 for block in blocks):
        raise ValueError("block token costs must be nonnegative integers")
    used = framing + sum(block["tokens"] for block in payload["required"])
    if used > cap:
        return {"status": "required_overflow", "input_capacity": cap, "required_input": used}
    kept = []
    for block in payload["candidates"]:
        if used + block["tokens"] <= cap:
            used += block["tokens"]
            kept.append(block["id"])
    return {"status": "packed", "input_capacity": cap, "used_input": used,
            "remaining": cap - used, "kept": kept}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `token_budget.json`.

```json
{
  "window": 16,
  "output_reserve": 4,
  "safety": 1,
  "framing": 2,
  "required": [
    {
      "id": "policy",
      "text": "Use sources.",
      "tokens": 3
    },
    {
      "id": "question",
      "text": "When?",
      "tokens": 2
    }
  ],
  "candidates": [
    {
      "id": "notice",
      "text": "Open on Friday.",
      "tokens": 4
    },
    {
      "id": "hours",
      "text": "Closing time: 5 PM.",
      "tokens": 7
    }
  ]
}
```

```powershell
Get-Content -Raw token_budget.json | .\.venv\Scripts\python.exe token_budget.py
```

Expected result:

```json
{
  "status": "packed",
  "input_capacity": 11,
  "used_input": 11,
  "remaining": 0,
  "kept": [
    "notice"
  ]
}
```

Subtract output reservation and margin from the illustrative window, then charge framing and required messages. Four units remain, so the first evidence block fits exactly. The scratch example consumes supplied counts. The tokenizer example computes those counts from payload text and still treats framing as a configured fixture.

### 9. Framework-Based Implementation

Use `tiktoken==0.14.0` for the `o200k_base` text encoding in this fixture. Save as `token_budget_graph.py` beside the scratch program. On first use, the tokenizer can fetch its public vocabulary. The example sends no user content or model calls to an external service. A production request must also account for message formatting, tool schemas, and multimodal units using the deployed provider's supported accounting. [OpenAI token counting guide](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken) · [Release pin](https://pypi.org/project/tiktoken/0.14.0/)

```python
import json
import sys

import tiktoken

from token_budget import run


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    encoding = tiktoken.get_encoding("o200k_base")
    for key in ("required", "candidates"):
        payload[key] = [
            {**block, "tokens": len(encoding.encode_ordinary(block["text"]))}
            for block in payload[key]
        ]
    print(json.dumps(run(payload), indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "tiktoken==0.14.0"
Get-Content -Raw token_budget.json | .\.venv\Scripts\python.exe token_budget_graph.py
```

The example yields the same result as Section 8. The four text blocks count as 3, 2, 4, and 7 tokens. The two framing tokens are hypothetical and do not promise compatibility with any particular chat provider.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Configuration | Version limits, model identifiers, tokenizer revision, and per-route output reserve. |
| Serving | Recompute count for retries and dynamically delegated tool calls. Fail clearly when required context alone cannot fit. |
| Telemetry | Compare estimated and actual input and output usage by model. Record cost and overflow without logging raw sensitive text. |
| Testing | Cover exact fits, one-unit overflow, long tool descriptions, multilingual input, and provider-visible context caps. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Subtract output reservation and margin from the illustrative window, then charge framing and required messages.
2. Four units remain, so the first evidence block fits exactly.
3. The scratch example consumes supplied counts.
4. The tokenizer example computes those counts from payload text and still treats framing as a configured fixture.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Family mismatch | Local counts differ from provider usage after model routing. | Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model. |
| Uncounted overhead | Adding tools causes request rejection even though message text fits. | Include structured schema serialization and account for provider framing. |
| Answer cut off | A successful response ends mid-JSON. | Reserve sufficient output tokens and validate completion status and structure. |
| Repeated expansion | Retry appends additional context and exceeds the original limit. | Recompute remaining budget with the same context policy on every attempt. |
| Non-English undercount | Regional traffic has more overflows. | Test representative languages, code, and special tokens with the deployed tokenizer. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Budget enforcement uses model-specific token accounting and the provider's actual limits to fit required roles, tool schemas, evidence, context, and output into an allowed request. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Simple and predictable, but wastes capacity on short inputs. **Security and maintainability.** Version limits, model identifiers, tokenizer revision, and per-route output reserve. As the workflow scales, compare this design with model-aware delegation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Static allowance | Simple and predictable, but wastes capacity on short inputs. |
| Dynamic or distributed operation | Model-aware delegation | Better alignment with deployed limits, but may add latency or provider dependence. |

### 15. Best Practices and Common Mistakes

- Reserve expected output, separate protocol overhead where necessary, and keep a measured safety margin.
- Pack optional evidence as complete chunks and recount the fully assembled request.
- Reserve sufficient output tokens and validate completion status and structure.
- Test representative languages, code, and special tokens with the deployed tokenizer.
- Version limits, model identifiers, tokenizer revision, and per-route output reserve.
- Keep compact or fail explicitly visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is token budget management?** Token budget management determines how much input can be sent while reserving capacity for the expected output.
2. **What is the input to the lab?** Model limits and candidate request supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Pack eligible evidence. The output schema should let a caller distinguish it from compact or fail explicitly.
4. **What rule decides the main branch?** Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.
5. **How would you explain the idea with an analogy?** A backpack has a fixed capacity. Reserve room for required gear first, then add optional items that fit.

#### Intermediate

1. **What should happen before applying this operation?** Read the model's documented context, input, and maximum output constraints for the chosen API.
2. **Which state or observation should the next stage receive?** Count required input using the matching tokenizer or supported provider accounting.
3. **How does the simpler implementation work?** Assign fixed budgets to roles, evidence, and output.
4. **When would you choose the second approach?** More efficient and resilient, with additional counting and tests.
5. **How would you diagnose family mismatch?** Local counts differ from provider usage after model routing. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model.

#### Advanced

1. **What is a context window?** A model-dependent capacity for input and output as defined by the deployed API and model.
2. **Why reserve output separately?** A prompt that takes the available capacity may leave insufficient completion space.
3. **Do character counts reliably approximate tokens?** Only loosely. Encodings vary across scripts, punctuation, code, and model families.
4. **What does tokenizing individual text blocks miss?** For an actual request it can miss framing, roles, delimiters, tool schemas, or cross-boundary tokenization.
5. **How do you set a margin?** Monitor error between estimated and actual usage for the model and route, then choose a margin from observed variance and risk.

#### Scenario-based

1. **The happy path ends before input fits operational budget can be verified. What do you return?** Record actual usage, input overflow, truncation outcome, and per-stage token cost. Update assumptions if model or schema versions change. Keep the reason visible to callers.
2. **An incident shows uncounted overhead. How do you recover?** Adding tools causes request rejection even though message text fits. Include structured schema serialization and account for provider framing.
3. **The request shape is valid but the current release shows repeated expansion. What should you test?** Recompute remaining budget with the same context policy on every attempt. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Read the model's documented context, input, and maximum output constraints for the chosen API. Reserve expected output, separate protocol overhead where necessary, and keep a measured safety margin. Keep the evaluated facts attached to each work item. Count required input using the matching tokenizer or supported provider accounting. Pack optional evidence as complete chunks and recount the fully assembled request. Record actual usage, input overflow, truncation outcome, and per-stage token cost. Update assumptions if model or schema versions change.
2. **Upgrade the lab for a multi-tenant production deployment.** Version limits, model identifiers, tokenizer revision, and per-route output reserve. Recompute count for retries and dynamically delegated tool calls. Fail clearly when required context alone cannot fit. Compare estimated and actual input and output usage by model. Record cost and overflow without logging raw sensitive text. Cover exact fits, one-unit overflow, long tool descriptions, multilingual input, and provider-visible context caps. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Budget enforcement uses model-specific token accounting and the provider's actual limits to fit required roles, tool schemas, evidence, context, and output into an allowed request. Reserve expected output, separate protocol overhead where necessary, and keep a measured safety margin.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Family mismatch | Look for Local counts differ from provider usage after model routing. | Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model. |
| Intermediate | Reproduce: Uncounted overhead | Look for Adding tools causes request rejection even though message text fits. | Include structured schema serialization and account for provider framing. |
| Advanced | Reproduce: Answer cut off | Look for A successful response ends mid-JSON. | Reserve sufficient output tokens and validate completion status and structure. |
| Debugging | Reproduce: Repeated expansion | Look for Retry appends additional context and exceeds the original limit. | Recompute remaining budget with the same context policy on every attempt. |
| Production | Reproduce: Non-English undercount | Look for Regional traffic has more overflows. | Test representative languages, code, and special tokens with the deployed tokenizer. |

**Solutions**

1. Build a fixture for this boundary. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Include structured schema serialization and account for provider framing. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Reserve sufficient output tokens and validate completion status and structure. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Recompute remaining budget with the same context policy on every attempt. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Test representative languages, code, and special tokens with the deployed tokenizer. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Token budget management determines how much input can be sent while reserving capacity for the expected output.
- Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.
- What is token budget management? Token budget management determines how much input can be sent while reserving capacity for the expected output.
- What is the input to the lab? Model limits and candidate request supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Pack eligible evidence. The output schema should let a caller distinguish it from compact or fail explicitly.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Read the model's documented context, input, and maximum output constraints for the chosen API → Reserve expected output, separate protocol overhead where necessary, and keep a measured safety margin → Count required input using the matching tokenizer or supported provider accounting → Pack optional evidence as complete chunks and recount the fully assembled request → Record actual usage, input overflow, truncation outcome, and per-stage token cost

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is token budget management?**
   - A. Token budget management determines how much input can be sent while reserving capacity for the expected output.
   - B. Model limits and candidate request supply the facts the workflow evaluates.
   - C. Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.
   - D. Count required input using the matching tokenizer or supported provider accounting.
2. **What is the input to the lab?**
   - A. Assign fixed budgets to roles, evidence, and output.
   - B. Model limits and candidate request supply the facts the workflow evaluates.
   - C. Pack eligible evidence. The output schema should let a caller distinguish it from compact or fail explicitly.
   - D. A backpack has a fixed capacity. Reserve room for required gear first, then add optional items that fit.
3. **What observable outcome indicates the normal path?**
   - A. Read the model's documented context, input, and maximum output constraints for the chosen API.
   - B. More efficient and resilient, with additional counting and tests.
   - C. Pack eligible evidence. The output schema should let a caller distinguish it from compact or fail explicitly.
   - D. Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.
4. **What rule decides the main branch?**
   - A. A backpack has a fixed capacity. Reserve room for required gear first, then add optional items that fit.
   - B. Count required input using the matching tokenizer or supported provider accounting.
   - C. Local counts differ from provider usage after model routing. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model.
   - D. Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.
5. **How would you explain the idea with an analogy?**
   - A. A backpack has a fixed capacity. Reserve room for required gear first, then add optional items that fit.
   - B. Read the model's documented context, input, and maximum output constraints for the chosen API.
   - C. Assign fixed budgets to roles, evidence, and output.
   - D. A model-dependent capacity for input and output as defined by the deployed API and model.
6. **What should happen before applying this operation?**
   - A. A prompt that takes the available capacity may leave insufficient completion space.
   - B. Read the model's documented context, input, and maximum output constraints for the chosen API.
   - C. Count required input using the matching tokenizer or supported provider accounting.
   - D. More efficient and resilient, with additional counting and tests.
7. **Which state or observation should the next stage receive?**
   - A. Local counts differ from provider usage after model routing. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model.
   - B. Only loosely. Encodings vary across scripts, punctuation, code, and model families.
   - C. Count required input using the matching tokenizer or supported provider accounting.
   - D. Assign fixed budgets to roles, evidence, and output.
8. **How does the simpler implementation work?**
   - A. More efficient and resilient, with additional counting and tests.
   - B. A model-dependent capacity for input and output as defined by the deployed API and model.
   - C. For an actual request it can miss framing, roles, delimiters, tool schemas, or cross-boundary tokenization.
   - D. Assign fixed budgets to roles, evidence, and output.
9. **When would you choose the second approach?**
   - A. More efficient and resilient, with additional counting and tests.
   - B. Local counts differ from provider usage after model routing. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model.
   - C. A prompt that takes the available capacity may leave insufficient completion space.
   - D. Monitor error between estimated and actual usage for the model and route, then choose a margin from observed variance and risk.
10. **How would you diagnose family mismatch?**
   - A. Token budget management determines how much input can be sent while reserving capacity for the expected output.
   - B. Local counts differ from provider usage after model routing. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model.
   - C. A model-dependent capacity for input and output as defined by the deployed API and model.
   - D. Only loosely. Encodings vary across scripts, punctuation, code, and model families.

#### Conceptual questions

1. What is a context window?
2. Why reserve output separately?
3. Do character counts reliably approximate tokens?
4. What does tokenizing individual text blocks miss?
5. How do you set a margin?

#### Scenario-based questions

1. The happy path ends before input fits operational budget can be verified. What do you return?
2. An incident shows uncounted overhead. How do you recover?
3. The request shape is valid but the current release shows repeated expansion. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Token budget management determines how much input can be sent while reserving capacity for the expected output.
2. B. Model limits and candidate request supply the facts the workflow evaluates.
3. C. Pack eligible evidence. The output schema should let a caller distinguish it from compact or fail explicitly.
4. D. Available input = min(provider input cap, context window − output reservation) − safety margin, where the provider uses a combined window. Charge actual serialized roles, tool schemas, multimodal content, and protocol framing against that input allowance.
5. A. A backpack has a fixed capacity. Reserve room for required gear first, then add optional items that fit.
6. B. Read the model's documented context, input, and maximum output constraints for the chosen API.
7. C. Count required input using the matching tokenizer or supported provider accounting.
8. D. Assign fixed budgets to roles, evidence, and output.
9. A. More efficient and resilient, with additional counting and tests.
10. B. Local counts differ from provider usage after model routing. Pin the tokenizer or use the provider's supported counting mechanism and calibrate by model.

**Conceptual**

1. A model-dependent capacity for input and output as defined by the deployed API and model.
2. A prompt that takes the available capacity may leave insufficient completion space.
3. Only loosely. Encodings vary across scripts, punctuation, code, and model families.
4. For an actual request it can miss framing, roles, delimiters, tool schemas, or cross-boundary tokenization.
5. Monitor error between estimated and actual usage for the model and route, then choose a margin from observed variance and risk.

**Scenario-based**

1. Record actual usage, input overflow, truncation outcome, and per-stage token cost. Update assumptions if model or schema versions change. Keep the reason visible to callers.
2. Adding tools causes request rejection even though message text fits. Include structured schema serialization and account for provider framing.
3. Recompute remaining budget with the same context policy on every attempt. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study how state becomes model-facing context. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Consider position sensitivity when assembling long prompts. [Lost in the Middle](https://arxiv.org/abs/2307.03172).
- Review tokenizer selection and model-specific message accounting. [OpenAI token counting guide](https://cookbook.openai.com/examples/how_to_count_tokens_with_tiktoken).
- Explore byte-pair encoding and supported tokenizers. [tiktoken](https://github.com/openai/tiktoken).

---

## 5.6 Prompt Templates

### 1. Introduction

A prompt template defines stable instructions and typed places for request-specific data.

Versioned templates assemble role-separated messages from trusted policy, dynamic application state, and untrusted user or retrieved content, then validate the response contract separately.

**Analogy.** A shipping form has fixed operating instructions and labeled places for a destination and contents. Filling in a field cannot rewrite the shipping policy.

> 💡 **In Hinglish**
> System rules fixed aur versioned rakho. User aur retrieved text ko data slots mein daalo.

### 2. Why Is It Required?

String concatenation makes it difficult to tell whether a paragraph is policy, evidence, or the user's request. Copying retrieved instructions into the highest-authority role can turn untrusted material into apparent control. Explicit slots and structured roles preserve intended boundaries and make contract changes testable. A template influences model behavior, while application checks enforce security and output validity.

### 3. Prerequisites

- Review Token Budget Management and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **render role-separated messages** step needs.

### 4. Internal Working

1. Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results.
2. Version fixed system policy and choose dynamic fragments by trusted task configuration.
3. Validate required values and serialize untrusted fields as data in a lower-authority message.
4. Count the fully rendered request and request a typed output with citations where needed.
5. Validate output schema, citation presence, claim support, and tool permissions through application logic.

**Calculation or invariant.** Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Owned template and typed evidence] --> B[Render role-separated messages]
    B --> C{Inputs and output contract valid?}
    C -->|Yes| D[Send assembled context to model]
    C -->|No| E[Correct input or abstain]
```

The first node receives **owned template and typed evidence**. The **render role-separated messages** step evaluates the state and selects a branch. Consumers can distinguish **send assembled context to model** from **correct input or abstain** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Static template | Use one fixed trusted instruction set and typed placeholders. | Predictable and easy to regression test for a single route. |
| Route-specific template | Choose variants for approved tasks such as answer versus extract. | Reduces ambiguous instructions, but variants require version management and evaluation. |
| Composable message template | Assemble role-labeled instructions, tools, and data from controlled components. | Useful at scale, with more proxy, ordering, and budget tests. |

### 7. Real-World Example

A fictional library assistant receives a question and two retrieved notes. Roles keep policy in a fixed system message and put evidence in a JSON user message. A source can contain braces or text that looks like instructions. It remains a value inside the evidence object.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `prompt_templates.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import json

POLICY = {
    "answer": "Answer using the evidence fields. Cite source IDs. If insufficient, say so.",
    "extract": "Extract requested fields from evidence. Cite source IDs. Use null for missing fields.",
}


def prepare(payload):
    mode = payload["fixture_mode"]
    if mode not in POLICY:
        raise ValueError("unsupported application mode")
    question = payload["question"]
    if not isinstance(question, str) or not question.strip():
        raise ValueError("question must be nonempty")
    evidence = [{"id": row["id"], "text": row["text"]} for row in payload["evidence"]]
    body = json.dumps({"question": question, "evidence": evidence}, ensure_ascii=False)
    return POLICY[mode], body


def run(payload):
    policy, body = prepare(payload)
    return {"messages": [{"role": "system", "content": policy},
                        {"role": "user", "content": body}]}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `prompt_templates.json`.

```json
{
  "fixture_mode": "answer",
  "question": "When does the studio open?",
  "evidence": [
    {
      "id": "N1",
      "text": "Friday at 09:00."
    },
    {
      "id": "N2",
      "text": "A format illustration: {room}."
    }
  ]
}
```

```powershell
Get-Content -Raw prompt_templates.json | .\.venv\Scripts\python.exe prompt_templates.py
```

Expected result:

```json
{
  "messages": [
    {
      "role": "system",
      "content": "Answer using the evidence fields. Cite source IDs. If insufficient, say so."
    },
    {
      "role": "user",
      "content": "{\"question\": \"When does the studio open?\", \"evidence\": [{\"id\": \"N1\", \"text\": \"Friday at 09:00.\"}, {\"id\": \"N2\", \"text\": \"A format illustration: {room}.\"}]}"
    }
  ]
}
```

Select the application-owned policy based on a fixture mode. Serialize the text and evidence as data in the user message. Literal braces remain unchanged inside the evidence value. In a service, resolve mode from application policy rather than from a caller-controlled request field.

### 9. Framework-Based Implementation

Use LangChain Core `1.9.6` and `ChatPromptTemplate` to render the same role separation. Save as `prompt_templates_graph.py`. This is template rendering only, so no provider or credentials are required. [LangChain Core reference](https://reference.langchain.com/python/langchain_core/) · [Release pin](https://pypi.org/project/langchain-core/1.9.6/)

```python
import json
import sys

from langchain_core.prompts import ChatPromptTemplate

from prompt_templates import prepare


if __name__ == "__main__":
    policy, body = prepare(json.load(sys.stdin))
    template = ChatPromptTemplate.from_messages([
        ("system", "{owned_policy}"), ("human", "{data_json}")
    ])
    value = template.invoke({"owned_policy": policy, "data_json": body})
    roles = {"system": "system", "human": "user"}
    messages = [
        {"role": roles[message.type], "content": message.content}
        for message in value.to_messages()
    ]
    print(json.dumps({"messages": messages}, indent=2, ensure_ascii=False))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langchain-core==1.9.6"
Get-Content -Raw prompt_templates.json | .\.venv\Scripts\python.exe prompt_templates_graph.py
```

The expected result matches Section 8. The template structure is application-owned and only the data slot carries caller or retrieved values. When binding an output schema, still validate that citations exist and support their claims.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Versioning | Record template, schema, allowed mode, and deployment version. Compare output reliability on a locked evaluation set. |
| Trust | Keep policy fragments application-owned and authorize actual capability use independently. |
| Serialization | Use structured roles, controlled delimiters or JSON, input-size bounds, and final schema validation. |
| Tracing | Capture prompt template ID, selected evidence IDs, and token counts. Protect user text and secrets from routine logs. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Select the application-owned policy based on a fixture mode.
2. Serialize the text and evidence as data in the user message.
3. Literal braces remain unchanged inside the evidence value.
4. In a service, resolve mode from application policy rather than from a caller-controlled request field.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Role confusion | A provider trace shows document text rendered into the system message. | Keep evidence in typed lower-authority input and test roles. |
| Missing placeholder | Rendering fails or emits literal placeholder text. | Validate required inputs at the boundary and smoke-test every registered template. |
| Double interpolation | Content containing braces gets interpreted a second time. | Render owned templates once and treat inserted strings as opaque values. |
| Schema drift | Prompt requests renamed fields while validation expects old ones. | Version template and schema together and compare compatibility in CI. |
| Overlong render | Template examples and evidence exceed route limits. | Count the final request and reduce optional blocks before invocation. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Versioned templates assemble role-separated messages from trusted policy, dynamic application state, and untrusted user or retrieved content, then validate the response contract separately. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Predictable and easy to regression test for a single route. **Security and maintainability.** Record template, schema, allowed mode, and deployment version. Compare output reliability on a locked evaluation set. As the workflow scales, compare this design with composable message template using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Static template | Predictable and easy to regression test for a single route. |
| Dynamic or distributed operation | Composable message template | Useful at scale, with more proxy, ordering, and budget tests. |

### 15. Best Practices and Common Mistakes

- Version fixed system policy and choose dynamic fragments by trusted task configuration.
- Count the fully rendered request and request a typed output with citations where needed.
- Render owned templates once and treat inserted strings as opaque values.
- Count the final request and reduce optional blocks before invocation.
- Record template, schema, allowed mode, and deployment version. Compare output reliability on a locked evaluation set.
- Keep correct input or abstain visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is prompt templates?** A prompt template defines stable instructions and typed places for request-specific data.
2. **What is the input to the lab?** Owned template and typed evidence supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Send assembled context to model. The output schema should let a caller distinguish it from correct input or abstain.
4. **What rule decides the main branch?** Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.
5. **How would you explain the idea with an analogy?** A shipping form has fixed operating instructions and labeled places for a destination and contents. Filling in a field cannot rewrite the shipping policy.

#### Intermediate

1. **What should happen before applying this operation?** Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results.
2. **Which state or observation should the next stage receive?** Validate required values and serialize untrusted fields as data in a lower-authority message.
3. **How does the simpler implementation work?** Use one fixed trusted instruction set and typed placeholders.
4. **When would you choose the second approach?** Reduces ambiguous instructions, but variants require version management and evaluation.
5. **How would you diagnose role confusion?** A provider trace shows document text rendered into the system message. Keep evidence in typed lower-authority input and test roles.

#### Advanced

1. **What does versioning a template enable?** Reproduction of model inputs and controlled rollout comparisons across template changes.
2. **Why use explicit message roles?** The API can distinguish application instructions, user content, assistant turns, and tool observations.
3. **What is a dynamic prompt fragment?** An application-controlled instruction or slot chosen for a particular route or state.
4. **Are delimiters a security boundary?** They clarify interpretation but do not provide authorization or guarantee instruction separation.
5. **What remains after a template renders correctly?** Model output still requires schema, claim, and capability validation.

#### Scenario-based

1. **The happy path ends before inputs and output contract valid can be verified. What do you return?** Validate output schema, citation presence, claim support, and tool permissions through application logic. Keep the reason visible to callers.
2. **An incident shows missing placeholder. How do you recover?** Rendering fails or emits literal placeholder text. Validate required inputs at the boundary and smoke-test every registered template.
3. **The request shape is valid but the current release shows schema drift. What should you test?** Version template and schema together and compare compatibility in CI. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results. Version fixed system policy and choose dynamic fragments by trusted task configuration. Keep the evaluated facts attached to each work item. Validate required values and serialize untrusted fields as data in a lower-authority message. Count the fully rendered request and request a typed output with citations where needed. Validate output schema, citation presence, claim support, and tool permissions through application logic.
2. **Upgrade the lab for a multi-tenant production deployment.** Record template, schema, allowed mode, and deployment version. Compare output reliability on a locked evaluation set. Keep policy fragments application-owned and authorize actual capability use independently. Use structured roles, controlled delimiters or JSON, input-size bounds, and final schema validation. Capture prompt template ID, selected evidence IDs, and token counts. Protect user text and secrets from routine logs. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Versioned templates assemble role-separated messages from trusted policy, dynamic application state, and untrusted user or retrieved content, then validate the response contract separately. Version fixed system policy and choose dynamic fragments by trusted task configuration.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Role confusion | Look for A provider trace shows document text rendered into the system message. | Keep evidence in typed lower-authority input and test roles. |
| Intermediate | Reproduce: Missing placeholder | Look for Rendering fails or emits literal placeholder text. | Validate required inputs at the boundary and smoke-test every registered template. |
| Advanced | Reproduce: Double interpolation | Look for Content containing braces gets interpreted a second time. | Render owned templates once and treat inserted strings as opaque values. |
| Debugging | Reproduce: Schema drift | Look for Prompt requests renamed fields while validation expects old ones. | Version template and schema together and compare compatibility in CI. |
| Production | Reproduce: Overlong render | Look for Template examples and evidence exceed route limits. | Count the final request and reduce optional blocks before invocation. |

**Solutions**

1. Build a fixture for this boundary. Keep evidence in typed lower-authority input and test roles. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Validate required inputs at the boundary and smoke-test every registered template. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Render owned templates once and treat inserted strings as opaque values. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Version template and schema together and compare compatibility in CI. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Count the final request and reduce optional blocks before invocation. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A prompt template defines stable instructions and typed places for request-specific data.
- Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.
- What is prompt templates? A prompt template defines stable instructions and typed places for request-specific data.
- What is the input to the lab? Owned template and typed evidence supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Send assembled context to model. The output schema should let a caller distinguish it from correct input or abstain.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results → Version fixed system policy and choose dynamic fragments by trusted task configuration → Validate required values and serialize untrusted fields as data in a lower-authority message → Count the fully rendered request and request a typed output with citations where needed → Validate output schema, citation presence, claim support, and tool permissions through application logic

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is prompt templates?**
   - A. A prompt template defines stable instructions and typed places for request-specific data.
   - B. Owned template and typed evidence supply the facts the workflow evaluates.
   - C. Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.
   - D. Validate required values and serialize untrusted fields as data in a lower-authority message.
2. **What is the input to the lab?**
   - A. Use one fixed trusted instruction set and typed placeholders.
   - B. Owned template and typed evidence supply the facts the workflow evaluates.
   - C. Send assembled context to model. The output schema should let a caller distinguish it from correct input or abstain.
   - D. A shipping form has fixed operating instructions and labeled places for a destination and contents. Filling in a field cannot rewrite the shipping policy.
3. **What observable outcome indicates the normal path?**
   - A. Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results.
   - B. Reduces ambiguous instructions, but variants require version management and evaluation.
   - C. Send assembled context to model. The output schema should let a caller distinguish it from correct input or abstain.
   - D. Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.
4. **What rule decides the main branch?**
   - A. A shipping form has fixed operating instructions and labeled places for a destination and contents. Filling in a field cannot rewrite the shipping policy.
   - B. Validate required values and serialize untrusted fields as data in a lower-authority message.
   - C. A provider trace shows document text rendered into the system message. Keep evidence in typed lower-authority input and test roles.
   - D. Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.
5. **How would you explain the idea with an analogy?**
   - A. A shipping form has fixed operating instructions and labeled places for a destination and contents. Filling in a field cannot rewrite the shipping policy.
   - B. Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results.
   - C. Use one fixed trusted instruction set and typed placeholders.
   - D. Reproduction of model inputs and controlled rollout comparisons across template changes.
6. **What should happen before applying this operation?**
   - A. The API can distinguish application instructions, user content, assistant turns, and tool observations.
   - B. Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results.
   - C. Validate required values and serialize untrusted fields as data in a lower-authority message.
   - D. Reduces ambiguous instructions, but variants require version management and evaluation.
7. **Which state or observation should the next stage receive?**
   - A. A provider trace shows document text rendered into the system message. Keep evidence in typed lower-authority input and test roles.
   - B. An application-controlled instruction or slot chosen for a particular route or state.
   - C. Validate required values and serialize untrusted fields as data in a lower-authority message.
   - D. Use one fixed trusted instruction set and typed placeholders.
8. **How does the simpler implementation work?**
   - A. Reduces ambiguous instructions, but variants require version management and evaluation.
   - B. Reproduction of model inputs and controlled rollout comparisons across template changes.
   - C. They clarify interpretation but do not provide authorization or guarantee instruction separation.
   - D. Use one fixed trusted instruction set and typed placeholders.
9. **When would you choose the second approach?**
   - A. Reduces ambiguous instructions, but variants require version management and evaluation.
   - B. A provider trace shows document text rendered into the system message. Keep evidence in typed lower-authority input and test roles.
   - C. The API can distinguish application instructions, user content, assistant turns, and tool observations.
   - D. Model output still requires schema, claim, and capability validation.
10. **How would you diagnose role confusion?**
   - A. A prompt template defines stable instructions and typed places for request-specific data.
   - B. A provider trace shows document text rendered into the system message. Keep evidence in typed lower-authority input and test roles.
   - C. Reproduction of model inputs and controlled rollout comparisons across template changes.
   - D. An application-controlled instruction or slot chosen for a particular route or state.

#### Conceptual questions

1. What does versioning a template enable?
2. Why use explicit message roles?
3. What is a dynamic prompt fragment?
4. Are delimiters a security boundary?
5. What remains after a template renders correctly?

#### Scenario-based questions

1. The happy path ends before inputs and output contract valid can be verified. What do you return?
2. An incident shows missing placeholder. How do you recover?
3. The request shape is valid but the current release shows schema drift. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A prompt template defines stable instructions and typed places for request-specific data.
2. B. Owned template and typed evidence supply the facts the workflow evaluates.
3. C. Send assembled context to model. The output schema should let a caller distinguish it from correct input or abstain.
4. D. Application-owned mode → trusted system template. User query and retrieved evidence → lower-authority fields. Authorize actions and validate outputs independently of this message arrangement.
5. A. A shipping form has fixed operating instructions and labeled places for a destination and contents. Filling in a field cannot rewrite the shipping policy.
6. B. Define the role hierarchy and owner for instructions, user input, evidence, examples, and tool results.
7. C. Validate required values and serialize untrusted fields as data in a lower-authority message.
8. D. Use one fixed trusted instruction set and typed placeholders.
9. A. Reduces ambiguous instructions, but variants require version management and evaluation.
10. B. A provider trace shows document text rendered into the system message. Keep evidence in typed lower-authority input and test roles.

**Conceptual**

1. Reproduction of model inputs and controlled rollout comparisons across template changes.
2. The API can distinguish application instructions, user content, assistant turns, and tool observations.
3. An application-controlled instruction or slot chosen for a particular route or state.
4. They clarify interpretation but do not provide authorization or guarantee instruction separation.
5. Model output still requires schema, claim, and capability validation.

**Scenario-based**

1. Validate output schema, citation presence, claim support, and tool permissions through application logic. Keep the reason visible to callers.
2. Rendering fails or emits literal placeholder text. Validate required inputs at the boundary and smoke-test every registered template.
3. Version template and schema together and compare compatibility in CI. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review message roles and provider adapters. [LangChain messages](https://docs.langchain.com/oss/python/langchain/messages).
- See the template and message interfaces. [LangChain Core reference](https://reference.langchain.com/python/langchain_core/).
- Compare explicit prompting and workflow designs. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).

---

## 5.7 Few-Shot Learning

### 1. Introduction

Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.

In-context demonstrations contain approved input-output pairs. Selection balances relevance, label coverage, diversity, prompt budget, stable format, and isolation from held-out evaluations.

**Analogy.** A teacher shows two solved examples with different outcomes before handing out a new problem.

> 💡 **In Hinglish**
> Chhote approved examples se desired output dikhao. Test answer ya near-duplicate prompt mein mat daalo.

### 2. Why Is It Required?

A policy might say “classify support requests” while leaving ambiguous output labels and edge cases. A few well-designed examples clarify the format and when to abstain without changing model weights. Irrelevant examples consume context and can bias results. Including near-duplicates of the evaluation cases creates misleading apparent gains.

### 3. Prerequisites

- Review Prompt Templates and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **filter split and family then choose under budget** step needs.

### 4. Internal Working

1. Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool.
2. Filter to the permitted demonstration split and exclude the current case family and known near-duplicates.
3. Rank examples for task relevance and optionally impose diversity across labels or types.
4. Pack complete input-output pairs within the available budget and order them intentionally.
5. Compare zero-shot and few-shot performance on a frozen held-out set, including examples of refusal, abstention, and difficult labels.

**Calculation or invariant.** Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Candidate demonstrations and current query] --> B[Filter split and family then choose under budget]
    B --> C{Useful examples fit?}
    C -->|Yes| D[Render examples before real request]
    C -->|No| E[Use zero-shot policy]
```

The first node receives **candidate demonstrations and current query**. The **filter split and family then choose under budget** step evaluates the state and selects a branch. Consumers can distinguish **render examples before real request** from **use zero-shot policy** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Static demonstrations | Include a small curated set for all requests. | Consistent and simple, but uses tokens even when the examples are irrelevant. |
| Dynamic selection | Retrieve relevant examples from an approved split under a budget. | Improves topical fit, while requiring secure data access and leakage controls. |
| Diverse selection | Spread examples across distinct families, labels, or failure patterns. | Better coverage for ambiguous decisions, with trade-offs against local relevance. |

### 7. Real-World Example

A fictional library helper receives “Reserve a room.” The demo pool includes a room booking example, a room-hours question, a duplicate from the same scenario family, and a held-out answer. The selector keeps the two distinct approved examples and excludes evaluation material before ranking.

The example uses fictional source data. Transfer the same decisions about relevance, authority, and context cost to the sources and constraints of the target application.

### 8. Implementation From Scratch

💻 Save as `few_shot_learning.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import re

POLICY = "Classify library requests using the demonstrated labels."


def tokens(text):
    return set(re.findall(r"[a-z]+", text.casefold())) - {"a", "the", "to"}


def select(payload):
    query_terms = tokens(payload["query"])
    candidates = [
        row for row in payload["examples"]
        if row["split"] == "demo" and row["family"] != payload["family"]
    ]
    order = sorted(candidates,
                   key=lambda row: (-len(tokens(row["input"]) & query_terms), row["id"]))
    kept, labels, families = [], set(), set()
    remaining = payload["demo_budget"]
    if type(remaining) is not int or remaining < 0:
        raise ValueError("demonstration budget must be a nonnegative integer")
    for row in order:
        if type(row["cost"]) is not int or row["cost"] < 0:
            raise ValueError("invalid example cost")
        if (row["cost"] > remaining or row["label"] in labels
                or row["family"] in families):
            continue
        kept.append(row)
        remaining -= row["cost"]
        labels.add(row["label"])
        families.add(row["family"])
    return kept


def run(payload):
    selected = select(payload)
    messages = [{"role": "system", "content": POLICY}]
    for row in selected:
        messages.extend([{"role": "user", "content": row["input"]},
                         {"role": "assistant", "content": row["label"]}])
    messages.append({"role": "user", "content": payload["query"]})
    return {"selected": [row["id"] for row in selected], "messages": messages}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `few_shot_learning.json`.

```json
{
  "query": "Reserve a room.",
  "family": "current-room",
  "demo_budget": 12,
  "examples": [
    {
      "id": "booking",
      "input": "Reserve a study room.",
      "label": "booking",
      "family": "study",
      "split": "demo",
      "cost": 6
    },
    {
      "id": "hours",
      "input": "What are room hours?",
      "label": "hours",
      "family": "library-hours",
      "split": "demo",
      "cost": 6
    },
    {
      "id": "same",
      "input": "Reserve a room.",
      "label": "booking",
      "family": "current-room",
      "split": "demo",
      "cost": 5
    },
    {
      "id": "held-out",
      "input": "Reserve a room.",
      "label": "booking",
      "family": "private-test",
      "split": "test",
      "cost": 5
    }
  ]
}
```

```powershell
Get-Content -Raw few_shot_learning.json | .\.venv\Scripts\python.exe few_shot_learning.py
```

Expected result:

```json
{
  "selected": [
    "booking",
    "hours"
  ],
  "messages": [
    {
      "role": "system",
      "content": "Classify library requests using the demonstrated labels."
    },
    {
      "role": "user",
      "content": "Reserve a study room."
    },
    {
      "role": "assistant",
      "content": "booking"
    },
    {
      "role": "user",
      "content": "What are room hours?"
    },
    {
      "role": "assistant",
      "content": "hours"
    },
    {
      "role": "user",
      "content": "Reserve a room."
    }
  ]
}
```

Exclude the held-out split and the current scenario family before ranking. Select the most relevant eligible pair first, then a second distinct label and family that fits. Render demonstration messages in pairs before the current query. The lab ends at prompt construction and does not claim improved model performance without evaluation.

### 9. Framework-Based Implementation

Use `MessagesPlaceholder` and typed message pairs from LangChain Core `1.9.6`. Save as `few_shot_learning_graph.py`. Selection stays in the tested Python function; the framework renders the ordered messages. [LangChain Core reference](https://reference.langchain.com/python/langchain_core/) · [Release pin](https://pypi.org/project/langchain-core/1.9.6/)

```python
import json
import sys

from langchain_core.messages import AIMessage, HumanMessage
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

from few_shot_learning import POLICY, select


if __name__ == "__main__":
    payload = json.load(sys.stdin)
    selected = select(payload)
    examples = []
    for row in selected:
        examples.extend([HumanMessage(content=row["input"]),
                         AIMessage(content=row["label"])])
    template = ChatPromptTemplate.from_messages([
        ("system", "{policy}"), MessagesPlaceholder("examples"), ("human", "{request}")
    ])
    result = template.invoke({
        "policy": POLICY, "examples": examples, "request": payload["query"]
    })
    roles = {"system": "system", "human": "user", "ai": "assistant"}
    messages = [{"role": roles[message.type], "content": message.content}
                for message in result.to_messages()]
    print(json.dumps({"selected": [row["id"] for row in selected],
                      "messages": messages}, indent=2))
```

```powershell
.\.venv\Scripts\python.exe -m pip install "langchain-core==1.9.6"
Get-Content -Raw few_shot_learning.json | .\.venv\Scripts\python.exe few_shot_learning_graph.py
```

The rendered transcript matches Section 8. Dynamic demonstrations should have a provider-aware effective cost, including their message wrappers.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Dataset | Version approved examples and immutable held-out splits. Label related cases with group IDs for leakage detection. |
| Selection | Log example IDs, family exclusion, cost, and order. Do not log sensitive raw examples by default. |
| Evaluation | Compare zero-shot, static few-shot, and dynamic few-shot using the same frozen cohort and output validator. |
| Cost | Use compact examples, keep the real request clear, and require enough observed benefit to justify added input tokens. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Exclude the held-out split and the current scenario family before ranking.
2. Select the most relevant eligible pair first, then a second distinct label and family that fits.
3. Render demonstration messages in pairs before the current query.
4. The lab ends at prompt construction and does not claim improved model performance without evaluation.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Held-out leakage | Evaluation accuracy jumps when near-duplicates are selected as examples. | Split data by source or scenario family and remove duplicates before selection. |
| Label bias | Most examples share one output label. | Sample alternatives and evaluate per-label confusion. |
| Inconsistent contracts | Demonstrations serialize answers differently from the requested schema. | Generate or validate example outputs against the same schema version. |
| Over-budget examples | Demonstrations cause evidence or output reserve to be dropped. | Allocate the example sub-budget last after required context and evidence. |
| Bad example provenance | User or retrieved text is silently accepted as a trusted demonstration. | Curate approved pairs and preserve pool version and allowable sources. |

### 13. Advantages and Disadvantages

**Quality and reliability.** In-context demonstrations contain approved input-output pairs. Selection balances relevance, label coverage, diversity, prompt budget, stable format, and isolation from held-out evaluations. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Consistent and simple, but uses tokens even when the examples are irrelevant. **Security and maintainability.** Version approved examples and immutable held-out splits. Label related cases with group IDs for leakage detection. As the workflow scales, compare this design with diverse selection using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Static demonstrations | Consistent and simple, but uses tokens even when the examples are irrelevant. |
| Dynamic or distributed operation | Diverse selection | Better coverage for ambiguous decisions, with trade-offs against local relevance. |

### 15. Best Practices and Common Mistakes

- Filter to the permitted demonstration split and exclude the current case family and known near-duplicates.
- Pack complete input-output pairs within the available budget and order them intentionally.
- Generate or validate example outputs against the same schema version.
- Curate approved pairs and preserve pool version and allowable sources.
- Version approved examples and immutable held-out splits. Label related cases with group IDs for leakage detection.
- Keep use zero-shot policy visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is few-shot learning?** Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.
2. **What is the input to the lab?** Candidate demonstrations and current query supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Render examples before real request. The output schema should let a caller distinguish it from use zero-shot policy.
4. **What rule decides the main branch?** Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.
5. **How would you explain the idea with an analogy?** A teacher shows two solved examples with different outcomes before handing out a new problem.

#### Intermediate

1. **What should happen before applying this operation?** Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool.
2. **Which state or observation should the next stage receive?** Rank examples for task relevance and optionally impose diversity across labels or types.
3. **How does the simpler implementation work?** Include a small curated set for all requests.
4. **When would you choose the second approach?** Improves topical fit, while requiring secure data access and leakage controls.
5. **How would you diagnose held-out leakage?** Evaluation accuracy jumps when near-duplicates are selected as examples. Split data by source or scenario family and remove duplicates before selection.

#### Advanced

1. **Does few-shot prompting change model weights?** No. It changes the inputs the deployed model receives for the request.
2. **Why can label diversity help?** It presents boundaries between classes and gives the model representative alternative outcomes.
3. **What does dataset leakage mean here?** Test examples or near-duplicates influence the demonstrations and inflate measured results.
4. **When can zero-shot prompts be preferable?** When a clear instruction and schema already meet quality targets or when extra examples cost more than they help.
5. **Why track demonstration order?** Model outputs can depend on ordering, so reproducibility and evaluation require knowing the exact sequence.

#### Scenario-based

1. **The happy path ends before useful examples fit can be verified. What do you return?** Compare zero-shot and few-shot performance on a frozen held-out set, including examples of refusal, abstention, and difficult labels. Keep the reason visible to callers.
2. **An incident shows label bias. How do you recover?** Most examples share one output label. Sample alternatives and evaluate per-label confusion.
3. **The request shape is valid but the current release shows over-budget examples. What should you test?** Allocate the example sub-budget last after required context and evidence. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool. Filter to the permitted demonstration split and exclude the current case family and known near-duplicates. Keep the evaluated facts attached to each work item. Rank examples for task relevance and optionally impose diversity across labels or types. Pack complete input-output pairs within the available budget and order them intentionally. Compare zero-shot and few-shot performance on a frozen held-out set, including examples of refusal, abstention, and difficult labels.
2. **Upgrade the lab for a multi-tenant production deployment.** Version approved examples and immutable held-out splits. Label related cases with group IDs for leakage detection. Log example IDs, family exclusion, cost, and order. Do not log sensitive raw examples by default. Compare zero-shot, static few-shot, and dynamic few-shot using the same frozen cohort and output validator. Use compact examples, keep the real request clear, and require enough observed benefit to justify added input tokens. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “In-context demonstrations contain approved input-output pairs. Selection balances relevance, label coverage, diversity, prompt budget, stable format, and isolation from held-out evaluations. Filter to the permitted demonstration split and exclude the current case family and known near-duplicates.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Held-out leakage | Look for Evaluation accuracy jumps when near-duplicates are selected as examples. | Split data by source or scenario family and remove duplicates before selection. |
| Intermediate | Reproduce: Label bias | Look for Most examples share one output label. | Sample alternatives and evaluate per-label confusion. |
| Advanced | Reproduce: Inconsistent contracts | Look for Demonstrations serialize answers differently from the requested schema. | Generate or validate example outputs against the same schema version. |
| Debugging | Reproduce: Over-budget examples | Look for Demonstrations cause evidence or output reserve to be dropped. | Allocate the example sub-budget last after required context and evidence. |
| Production | Reproduce: Bad example provenance | Look for User or retrieved text is silently accepted as a trusted demonstration. | Curate approved pairs and preserve pool version and allowable sources. |

**Solutions**

1. Build a fixture for this boundary. Split data by source or scenario family and remove duplicates before selection. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Sample alternatives and evaluate per-label confusion. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Generate or validate example outputs against the same schema version. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Allocate the example sub-budget last after required context and evidence. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Curate approved pairs and preserve pool version and allowable sources. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.
- Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.
- What is few-shot learning? Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.
- What is the input to the lab? Candidate demonstrations and current query supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Render examples before real request. The output schema should let a caller distinguish it from use zero-shot policy.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool → Filter to the permitted demonstration split and exclude the current case family and known near-duplicates → Rank examples for task relevance and optionally impose diversity across labels or types → Pack complete input-output pairs within the available budget and order them intentionally → Compare zero-shot and few-shot performance on a frozen held-out set, including examples of refusal, abstention, and difficult labels

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is few-shot learning?**
   - A. Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.
   - B. Candidate demonstrations and current query supply the facts the workflow evaluates.
   - C. Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.
   - D. Rank examples for task relevance and optionally impose diversity across labels or types.
2. **What is the input to the lab?**
   - A. Include a small curated set for all requests.
   - B. Candidate demonstrations and current query supply the facts the workflow evaluates.
   - C. Render examples before real request. The output schema should let a caller distinguish it from use zero-shot policy.
   - D. A teacher shows two solved examples with different outcomes before handing out a new problem.
3. **What observable outcome indicates the normal path?**
   - A. Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool.
   - B. Improves topical fit, while requiring secure data access and leakage controls.
   - C. Render examples before real request. The output schema should let a caller distinguish it from use zero-shot policy.
   - D. Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.
4. **What rule decides the main branch?**
   - A. A teacher shows two solved examples with different outcomes before handing out a new problem.
   - B. Rank examples for task relevance and optionally impose diversity across labels or types.
   - C. Evaluation accuracy jumps when near-duplicates are selected as examples. Split data by source or scenario family and remove duplicates before selection.
   - D. Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.
5. **How would you explain the idea with an analogy?**
   - A. A teacher shows two solved examples with different outcomes before handing out a new problem.
   - B. Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool.
   - C. Include a small curated set for all requests.
   - D. No. It changes the inputs the deployed model receives for the request.
6. **What should happen before applying this operation?**
   - A. It presents boundaries between classes and gives the model representative alternative outcomes.
   - B. Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool.
   - C. Rank examples for task relevance and optionally impose diversity across labels or types.
   - D. Improves topical fit, while requiring secure data access and leakage controls.
7. **Which state or observation should the next stage receive?**
   - A. Evaluation accuracy jumps when near-duplicates are selected as examples. Split data by source or scenario family and remove duplicates before selection.
   - B. Test examples or near-duplicates influence the demonstrations and inflate measured results.
   - C. Rank examples for task relevance and optionally impose diversity across labels or types.
   - D. Include a small curated set for all requests.
8. **How does the simpler implementation work?**
   - A. Improves topical fit, while requiring secure data access and leakage controls.
   - B. No. It changes the inputs the deployed model receives for the request.
   - C. When a clear instruction and schema already meet quality targets or when extra examples cost more than they help.
   - D. Include a small curated set for all requests.
9. **When would you choose the second approach?**
   - A. Improves topical fit, while requiring secure data access and leakage controls.
   - B. Evaluation accuracy jumps when near-duplicates are selected as examples. Split data by source or scenario family and remove duplicates before selection.
   - C. It presents boundaries between classes and gives the model representative alternative outcomes.
   - D. Model outputs can depend on ordering, so reproducibility and evaluation require knowing the exact sequence.
10. **How would you diagnose held-out leakage?**
   - A. Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.
   - B. Evaluation accuracy jumps when near-duplicates are selected as examples. Split data by source or scenario family and remove duplicates before selection.
   - C. No. It changes the inputs the deployed model receives for the request.
   - D. Test examples or near-duplicates influence the demonstrations and inflate measured results.

#### Conceptual questions

1. Does few-shot prompting change model weights?
2. Why can label diversity help?
3. What does dataset leakage mean here?
4. When can zero-shot prompts be preferable?
5. Why track demonstration order?

#### Scenario-based questions

1. The happy path ends before useful examples fit can be verified. What do you return?
2. An incident shows label bias. How do you recover?
3. The request shape is valid but the current release shows over-budget examples. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Few-shot learning shows a model a small set of demonstrations in its current input so it can infer the intended task behavior.
2. B. Candidate demonstrations and current query supply the facts the workflow evaluates.
3. C. Render examples before real request. The output schema should let a caller distinguish it from use zero-shot policy.
4. D. Select only approved prompt examples with a different evaluation family, subject to a sum of pair costs below the demonstration budget. A diversity constraint can favor one example per label or family when useful.
5. A. A teacher shows two solved examples with different outcomes before handing out a new problem.
6. B. Create labeled demonstrations from approved synthetic or appropriately permissioned material and version the example pool.
7. C. Rank examples for task relevance and optionally impose diversity across labels or types.
8. D. Include a small curated set for all requests.
9. A. Improves topical fit, while requiring secure data access and leakage controls.
10. B. Evaluation accuracy jumps when near-duplicates are selected as examples. Split data by source or scenario family and remove duplicates before selection.

**Conceptual**

1. No. It changes the inputs the deployed model receives for the request.
2. It presents boundaries between classes and gives the model representative alternative outcomes.
3. Test examples or near-duplicates influence the demonstrations and inflate measured results.
4. When a clear instruction and schema already meet quality targets or when extra examples cost more than they help.
5. Model outputs can depend on ordering, so reproducibility and evaluation require knowing the exact sequence.

**Scenario-based**

1. Compare zero-shot and few-shot performance on a frozen held-out set, including examples of refusal, abstention, and difficult labels. Keep the reason visible to callers.
2. Most examples share one output label. Sample alternatives and evaluate per-label confusion.
3. Allocate the example sub-budget last after required context and evidence. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review message roles and provider adapters. [LangChain messages](https://docs.langchain.com/oss/python/langchain/messages).
- See the template and message interfaces. [LangChain Core reference](https://reference.langchain.com/python/langchain_core/).
- Compare explicit prompting and workflow designs. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Read the original in-context demonstration setup. [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165).
- Review research on how demonstration format and label space contribute. [Rethinking the Role of Demonstrations](https://arxiv.org/abs/2202.12837).

## Module 5 Review and Mini-Project

### Consolidated revision sheet

| Chapter | Engineering decision | Test signal |
| --- | --- | --- |
| Retrieval-Augmented Generation | Which current authorized source supports each claim? | Superseded and foreign documents are filtered, and absent evidence leads to abstention. |
| Ranking and Reranking | Which candidate cutoffs retain evidence and what improves the order? | Fusion deduplicates ranks and the reranker can promote a more relevant candidate already in the set. |
| Context Trimming | Which whole units must survive the context budget? | Required groups remain intact and tool pairs are retained or dropped together. |
| Context Compaction | Which facts, versions, and open obligations must survive compression? | The current value, pending work, source references, and cursor appear in the compact view. |
| Token Budget Management | What can fit after protecting output and protocol overhead? | Exact fits pass and required overflow produces a typed failure. |
| Prompt Templates | Which portions of the request are owned instructions and which are data? | Roles remain stable and inserted braces stay literal. |
| Few-Shot Learning | Which approved demonstrations clarify behavior without leaking test data? | Held-out and same-family items remain absent from rendered messages. |

### Mini-project · Evidence-backed fictional workshop schedule

Build an offline context builder for a fictional workshop. The input question asks for a visitor schedule. The workflow derives eligibility from application scope, selects only current notices, fuses lexical and toy semantic candidates, and reranks them within a small cap. It returns an extractive draft with a citation, validates that its evidence fits, and renders role-separated messages for a future model invocation.

```mermaid
flowchart LR
    A[Versioned workshop notices] --> B[Scoped revision and chunk filter]
    Q[Current user question] --> C[Lexical and semantic retrieval]
    B --> C
    C --> D[Fusion and reranking]
    D --> E{Verified evidence fits?}
    E -->|Yes| F[Render instructions and evidence]
    E -->|No| N[Abstain or report context overflow]
    F --> G[Validate citation and answer]
```

Save the following as `workshop_context.py` beside the chapter listings. The two semantic dimensions are a synthetic fixture. Word counts stand in for token costs in this integrated example, so use the tokenizer lab for actual text counting. The fixture quotes evidence directly. It does not make a language model call.

```python
import json

from prompt_templates import run as render
from rag_pipeline import answer, ingest, words
from ranking_reranking import fuse, rerank
from token_budget import run as pack_budget

CONCEPTS = (
    {"schedule", "hours", "open", "closing"},
    {"supplies", "tools", "brushes"},
)


def representation(text: str) -> tuple[bool, ...]:
    query_terms = words(text)
    return tuple(bool(concept & query_terms) for concept in CONCEPTS)


def prepare_context(question: str, notices: list[dict], scope: str, window: int) -> dict:
    eligible = {row["locator"]: row for row in ingest(notices)
                if row["scope"] == scope and row["current"]}
    query_terms = words(question)
    vector = representation(question)
    lexical, semantic = [], []
    for key, row in eligible.items():
        count = len(query_terms & words(row["chunk"]))
        if count:
            lexical.append((-count, key))
        overlap = sum(a and b for a, b in zip(vector, representation(row["chunk"])))
        if overlap:
            semantic.append((-overlap, key))

    rankings = [[key for _, key in sorted(channel)] for channel in (lexical, semantic)]
    shortlist = fuse(rankings)[:4]
    texts = {key: eligible[key]["chunk"] for key in shortlist}
    ordered = rerank(question, shortlist, texts, limit=2)

    budget = pack_budget({
        "window": window, "output_reserve": 12, "safety": 2, "framing": 4,
        "required": [{"tokens": 20 + len(question.split())}],
        "candidates": [{"id": key, "tokens": len(texts[key].split()) + 4}
                       for key in ordered],
    })
    if budget["status"] != "packed":
        return {"status": budget["status"], "claims": []}

    evidence = [eligible[key] for key in budget["kept"]]
    result = answer(evidence)
    if result["status"] == "insufficient_evidence":
        return result
    messages = render({
        "fixture_mode": "answer", "question": question,
        "evidence": [{"id": row["locator"], "text": row["chunk"]} for row in evidence],
    })
    return {**result, **messages}


if __name__ == "__main__":
    documents = [
        {"id":"studio", "revision":2, "scope":"fictional-north", "current":True,
         "text":"Workshop hours: open on Friday.\nSupplies: bring a brush."},
        {"id":"studio", "revision":1, "scope":"fictional-north", "current":False,
         "text":"Workshop hours: open on Tuesday."},
        {"id":"other", "revision":1, "scope":"fictional-south", "current":True,
         "text":"Workshop hours: open on Saturday."},
    ]
    output = prepare_context("Workshop schedule", documents, "fictional-north", 64)
    print(json.dumps(output, indent=2))
```

```text
context-lab/
  workshop_context.py
  rag_pipeline.py
  ranking_reranking.py
  token_budget.py
  prompt_templates.py
  fixtures/
    notices.json
```

The integrated entry point is new. No earlier chapter files need changes. There is no database requirement for the local mini-project. Add the production extension below when experimenting with persistent corpus versions. Run `.\.venv\Scripts\python.exe workshop_context.py`. It should cite `studio@2:1`, omit the superseded Tuesday and foreign Saturday notices, and return a system policy plus a user data message. Reduce the budget so the required prompt fits without an evidence item, then verify that the workflow abstains.

To extend the project, use Chapter 5.3 to drop optional history in complete groups, Chapter 5.4 to project unresolved constraints from event state, and Chapter 5.7 to add approved examples only after reserving space for evidence. Evaluate each change independently against a frozen set of support questions.

### Production extension · PostgreSQL and pgvector

A production retrieval service can keep two independent access paths over the same canonical chunk identity. PostgreSQL full-text search indexes normalized words. pgvector ranks compatible nonzero embeddings. Bind tenant scope, corpus revision, and embedding revision in each channel. Fuse stable IDs and attach canonical text and locators for citation validation. [PostgreSQL full-text search](https://www.postgresql.org/docs/current/textsearch-controls.html) · [pgvector](https://github.com/pgvector/pgvector)

Run this optional listing in a dedicated lab database with pgvector already installed on the server. Extension creation must be authorized. The fixture uses two-dimensional vectors only to initialize a reproducible exercise. In a deployment store vectors of the configured dimension and generation revision. The query's scope must come from authenticated service state.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE lab_context_chunk (
    tenant_id text NOT NULL,
    corpus_revision bigint NOT NULL,
    locator text NOT NULL,
    source_text text NOT NULL,
    embedding vector(2) NOT NULL,
    embedding_revision text NOT NULL,
    body_fts tsvector GENERATED ALWAYS AS (
        to_tsvector('english', source_text)
    ) STORED,
    PRIMARY KEY (tenant_id, corpus_revision, locator)
);

CREATE INDEX lab_context_chunk_fts
ON lab_context_chunk USING gin (body_fts);

INSERT INTO lab_context_chunk
    (tenant_id, corpus_revision, locator, source_text, embedding, embedding_revision)
VALUES
    ('north', 2, 'studio@2:1', 'Workshop hours: open on Friday.', '[1,0]', 'toy-v1'),
    ('north', 2, 'studio@2:2', 'Supplies: bring a brush.', '[0,1]', 'toy-v1'),
    ('north', 1, 'studio@1:1', 'Workshop hours: open on Tuesday.', '[1,0]', 'toy-v1'),
    ('south', 2, 'other@2:1', 'Workshop hours: open on Saturday.', '[1,0]', 'toy-v1');

PREPARE lab_hybrid(text, bigint, text, vector, text) AS
WITH eligible AS (
    SELECT locator, source_text, body_fts, embedding
    FROM lab_context_chunk
    WHERE tenant_id = $1 AND corpus_revision = $2 AND embedding_revision = $5
),
keyword AS (
    SELECT locator,
           row_number() OVER (
               ORDER BY ts_rank_cd(body_fts, websearch_to_tsquery('english', $3)) DESC,
                        locator
           ) AS rank
    FROM eligible
    WHERE body_fts @@ websearch_to_tsquery('english', $3)
    ORDER BY rank
    LIMIT 20
),
dense AS (
    SELECT locator,
           row_number() OVER (ORDER BY embedding <=> $4, locator) AS rank
    FROM eligible
    WHERE embedding <=> $4 < 1
    ORDER BY rank
    LIMIT 20
),
candidate_ranks AS (
    SELECT * FROM keyword
    UNION ALL
    SELECT * FROM dense
),
fused AS (
    SELECT locator, sum(1.0 / (60 + rank)) AS score
    FROM candidate_ranks
    GROUP BY locator
)
SELECT fused.locator, eligible.source_text, fused.score
FROM fused JOIN eligible USING (locator)
ORDER BY fused.score DESC, fused.locator
LIMIT 5;

EXECUTE lab_hybrid('north', 2, 'workshop hours', '[1,0]', 'toy-v1');
```

The North revision 2 fixture has one match. The historical and foreign rows cannot enter either candidate channel. The exact-distance predicate drops the orthogonal supplies vector in this fixture. Choose distance cutoffs and candidate sizes through measured recall and search performance. For an approximate index, optimize each channel's bounded distance query and benchmark filtered recall. The SQL is a starting design. Production should additionally enforce authorized database roles or row-level policy, publish a corpus revision only after ingestion and indexing are ready, and invalidate cached retrieval on revision changes.

### Optional cross-encoder adapter

For a neural second stage, use `sentence-transformers==6.3.0` with the documented MS MARCO (Microsoft Machine Reading Comprehension) MiniLM cross-encoder. This optional adapter downloads public weights on first use and scores synthetic query-passage pairs locally. Enable a pinned reviewed model revision for a deployment. Call it only on an authorized shortlist and compare its ranking with the lightweight baseline. [CrossEncoder API](https://sbert.net/docs/package_reference/cross_encoder/model.html) · [Model card](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2) · [Package release](https://pypi.org/project/sentence-transformers/6.3.0/)

```python
from sentence_transformers import CrossEncoder


def neural_rerank(model, query: str, candidates: list[tuple[str, str]], limit: int):
    if limit < 0:
        raise ValueError("limit must be nonnegative")
    if not candidates or limit == 0:
        return []
    scores = model.predict([(query, text) for _, text in candidates], batch_size=8)
    scored = [(key, float(score)) for (key, _), score in zip(candidates, scores, strict=True)]
    return sorted(scored, key=lambda item: (-item[1], item[0]))[:limit]


if __name__ == "__main__":
    reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L6-v2", device="cpu")
    results = neural_rerank(reranker, "What is the Friday closing time?", [
        ("general", "This is the Friday opening notice."),
        ("closing", "The fictional library closes at five on Friday."),
    ], 2)
    print([key for key, _ in results])
```

Install with `.\.venv\Scripts\python.exe -m pip install "sentence-transformers==6.3.0"` and save and run as `cross_encoder_example.py`. The expected output shape is a list of two ranked identifiers. Validate the ranking on labeled domain cases before relying on it. Logits and their numerical scale are model-specific. Jointly encoding the pair is the architectural difference from the independent embeddings used in first-stage retrieval.

### Module assessment

1. Design an ingestion and retrieval pipeline for two revisions of a fictional workshop handbook. How do citations stay useful across revisions?
2. Explain why first-stage recall can decline even when a reranker improves the order. What do you measure at each stage?
3. A selected tool result has lost its matching call after trimming. How would you redesign the context selector?
4. Compare trimming with compaction for a long session that contains an unresolved deadline and a revised room number.
5. An application compares static and dynamic demonstrations while changing model family. How would you preserve an interpretable experiment and a valid context budget?

<details>
<summary>Assessment guide</summary>

1. Parse and preserve stable source, revision, and location identifiers. Chunk within document structure, store separate indexes, publish an eligible active corpus version, and validate citations against the source snapshot used for the response.
2. Candidate cutoffs or filters can omit relevant passages. A reranker orders the remaining set. Measure candidate recall before reranking and ranking metrics, claim support, coverage, and abstention after it.
3. Treat coherent tool messages as atomic groups, declare dependencies, preserve logical order, and validate the resulting provider message sequence and budget before dispatch.
4. Trimming drops eligible irrelevant turns. Compaction preserves the current room value, its source, and the unresolved deadline in structured context. Rehydrate exact text when required.
5. Change one variable per comparison or use controlled factorial assignments. Keep the same held-out families, report overlap and costs, and count serialized input using each provider's documented limits and model-aware tooling.

</details>

**Next module** — Module 6, Orchestration.
