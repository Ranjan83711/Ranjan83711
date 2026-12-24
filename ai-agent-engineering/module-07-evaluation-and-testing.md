# Module 7 — Evaluation and Testing

[Course roadmap and tracker](README.md)

A test checks a concrete requirement or builds confidence in behavior under specified conditions. An evaluation measures quality across a declared population or rubric. For artificial intelligence (AI) agents, both matter. A syntactically valid answer may lack evidence, while a useful final response may come from an unacceptable tool path. Keep business outcome, process, safety, and operational costs observable.

| Layer | Evidence to collect |
| --- | --- |
| Unit | Schema validation, pure scoring rules, permission decisions, and argument handling. |
| Integration | Actual data adapters, scoped retrieval, retries, timeouts, and durable state transitions. |
| End to end | Final result and observable tool sequence under realistic synthetic workloads. |
| Offline | Versioned fixtures, held-out evaluations, calibrated judges, and release thresholds. |
| Online | Authorized production sampling, delayed outcome labels, traffic cohorts, and human review. |

The examples use fictional workshop notices, study-room operations, and support tasks. Primary labs run locally without model credentials. A separate optional DeepEval judge example needs an approved judge configuration. None of the exercises require a live customer system.

---

## 7.1 Golden Datasets

### 1. Introduction

A golden dataset is a versioned collection of representative cases with independently reviewed expectations.

A dataset manifest defines eligibility, group-based split, provenance, and rubric version. Each row records test inputs, acceptable outcomes, relevant evidence, and difficulty or risk metadata.

**Analogy.** A driving examiner uses a fixed checklist and a varied test route instead of scoring only the turns the student already rehearsed.

> 💡 **In Hinglish**
> Expected result pehle label karo, phir candidate run karo. Related examples ko train aur test mein split mat karo.

### 2. Why Is It Required?

Evaluating on a few hand-picked examples rewards changes that happen to improve familiar cases. A reliable reference set offers the same comparison population to future builds and exposes boundary conditions. Independent labels, preserved transcripts or synthetic fixtures, and provenance reduce circular evaluation where the candidate effectively grades itself.

### 3. Prerequisites

- Review Orchestration and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **validate labels and split by family** step needs.

### 4. Internal Working

1. Define the target outcome, eligible population, and independent labeling rubric.
2. Collect representative synthetic scenarios or authorized privacy-reviewed records. Stratify by known failure, risk, language, and complexity.
3. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
4. Assign related cases to one split, check IDs and references, and freeze a versioned manifest.
5. Use a development split for iteration and a held-out split for release evidence. Keep collection changes traceable over time.

**Calculation or invariant.** A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Synthetic cases and rubric] --> B[Validate labels and split by family]
    B --> C{Manifest valid and representative?}
    C -->|Yes| D[Freeze dataset for comparison]
    C -->|No| E[Resolve data quality or leakage]
```

The first node receives **synthetic cases and rubric**. The **validate labels and split by family** step evaluates the state and selects a branch. Consumers can distinguish **freeze dataset for comparison** from **resolve data quality or leakage** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Curated golden set | Build a small independently labeled collection around important cases. | High precision and easy diagnosis, but expensive per case. |
| Stratified dataset | Sample traffic or synthesize scenarios by cohort and risk. | Supports slice analysis, but needs weighting or separate cohort reporting. |
| Event-derived evaluation | Convert approved production incidents into versioned replay cases. | Captures real failure modes while requiring redaction, isolation, and playback controls. |

### 7. Real-World Example

A fictional workshop assistant should identify whether a room notice answers a schedule question. The dataset records the accepted answer or abstention and the current source locator. Paraphrases about one revision share a family, so the developer cannot tune against one and claim the near-duplicate was unseen.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `golden_datasets.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
from collections import Counter


def run(payload):
    rows = payload["rows"]
    issues = []
    seen, families = set(), {}
    counts = Counter()
    for row in rows:
        key, family, split = row["id"], row["family"], row["split"]
        if key in seen:
            issues.append({"id": key, "reason": "duplicate_id"})
        seen.add(key)
        if split not in {"dev", "held_out"}:
            issues.append({"id": key, "reason": "unknown_split"})
        else:
            counts[split] += 1
            earlier = families.setdefault(family, split)
            if earlier != split:
                issues.append({"id": key, "reason": "family_leak"})
        if row.get("expected") not in {"answer", "abstain"}:
            issues.append({"id": key, "reason": "expected_missing_or_invalid"})
        elif row["expected"] == "answer" and not row.get("evidence"):
            issues.append({"id": key, "reason": "evidence_missing"})
    if not rows:
        issues.append({"id": "<manifest>", "reason": "empty_dataset"})
    return {"valid": not issues, "splits": dict(sorted(counts.items())), "issues": issues}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `golden_datasets.json`.

```json
{
  "rows": [
    {
      "id": "g-1",
      "family": "north-hours",
      "split": "dev",
      "expected": "answer",
      "evidence": [
        "north@2:1"
      ]
    },
    {
      "id": "g-2",
      "family": "north-hours",
      "split": "held_out",
      "expected": "answer",
      "evidence": [
        "north@2:1"
      ]
    },
    {
      "id": "g-3",
      "family": "unknown-room",
      "split": "held_out",
      "expected": "abstain",
      "evidence": []
    }
  ]
}
```

```powershell
Get-Content -Raw golden_datasets.json | .\.venv\Scripts\python.exe golden_datasets.py
```

Expected result:

```json
{
  "valid": false,
  "splits": {
    "dev": 1,
    "held_out": 2
  },
  "issues": [
    {
      "id": "g-2",
      "reason": "family_leak"
    }
  ]
}
```

Assign the first occurrence of a family to its declared split. A later North notice paraphrase crosses into held-out and produces a manifest error. The abstention row does not require evidence because the rubric expects no supported answer. The output validates consistency; human reviewers still need to judge representativeness and label quality.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `golden_datasets_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from golden_datasets import run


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
Get-Content -Raw golden_datasets.json | .\.venv\Scripts\python.exe golden_datasets_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Manifest | Track dataset ID, source snapshot, rubric, eligibility, seed or sampling method, and split. |
| Data schema | Store case ID, family, language, difficulty, expected outcome, evidence IDs, and acceptance alternatives. |
| Review | Use independent annotation and record reviewer agreement, escalation, and adjudicated labels. |
| Governance | Redact curated examples, restrict access to held-out data, and compare release runs using immutable references. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Assign the first occurrence of a family to its declared split.
2. A later North notice paraphrase crosses into held-out and produces a manifest error.
3. The abstention row does not require evidence because the rubric expects no supported answer.
4. The output validates consistency; human reviewers still need to judge representativeness and label quality.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Family crosses splits | A near-duplicate question appears in development and held-out sets. | Group by source or scenario family before assigning splits. |
| Ambiguous label | Reviewers disagree on which version applies. | Record explicit date context, adjudicate, and update the rubric. |
| Convenience sampling | Most examples cover only the easiest route. | Define strata and report counts by cohort and severity. |
| Circular labeling | Candidate text is used as the reference answer. | Ask reviewers to label from policy and source independently. |
| Stale gold references | A frozen row points to a changed source snapshot. | Pin fixture revisions or create a new dataset version for new truth. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A dataset manifest defines eligibility, group-based split, provenance, and rubric version. Each row records test inputs, acceptable outcomes, relevant evidence, and difficulty or risk metadata. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** High precision and easy diagnosis, but expensive per case. **Security and maintainability.** Track dataset ID, source snapshot, rubric, eligibility, seed or sampling method, and split. As the workflow scales, compare this design with event-derived evaluation using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Curated golden set | High precision and easy diagnosis, but expensive per case. |
| Dynamic or distributed operation | Event-derived evaluation | Captures real failure modes while requiring redaction, isolation, and playback controls. |

### 15. Best Practices and Common Mistakes

- Collect representative synthetic scenarios or authorized privacy-reviewed records. Stratify by known failure, risk, language, and complexity.
- Assign related cases to one split, check IDs and references, and freeze a versioned manifest.
- Define strata and report counts by cohort and severity.
- Pin fixture revisions or create a new dataset version for new truth.
- Track dataset ID, source snapshot, rubric, eligibility, seed or sampling method, and split.
- Keep resolve data quality or leakage visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is golden datasets?** A golden dataset is a versioned collection of representative cases with independently reviewed expectations.
2. **What is the input to the lab?** Synthetic cases and rubric supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Freeze dataset for comparison. The output schema should let a caller distinguish it from resolve data quality or leakage.
4. **What rule decides the main branch?** A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.
5. **How would you explain the idea with an analogy?** A driving examiner uses a fixed checklist and a varied test route instead of scoring only the turns the student already rehearsed.

#### Intermediate

1. **What should happen before applying this operation?** Define the target outcome, eligible population, and independent labeling rubric.
2. **Which state or observation should the next stage receive?** Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
3. **How does the simpler implementation work?** Build a small independently labeled collection around important cases.
4. **When would you choose the second approach?** Supports slice analysis, but needs weighting or separate cohort reporting.
5. **How would you diagnose family crosses splits?** A near-duplicate question appears in development and held-out sets. Group by source or scenario family before assigning splits.

#### Advanced

1. **What belongs in a good gold row?** Inputs, expected behavior or permissible alternatives, source revision, and important annotations.
2. **Why group before splitting?** Related samples expose each other's answers and inflate estimates of generalization.
3. **What is an adjudicated label?** An expected outcome resolved through an independent review when annotators disagree.
4. **How do you track drift?** Keep a fixed regression set and separately evaluate versioned samples from the changing traffic mix.
5. **When should a reference allow multiple answers?** When different outputs satisfy the same required facts, evidence, and constraints.

#### Scenario-based

1. **The happy path ends before manifest valid and representative can be verified. What do you return?** Use a development split for iteration and a held-out split for release evidence. Keep collection changes traceable over time. Keep the reason visible to callers.
2. **An incident shows ambiguous label. How do you recover?** Reviewers disagree on which version applies. Record explicit date context, adjudicate, and update the rubric.
3. **The request shape is valid but the current release shows circular labeling. What should you test?** Ask reviewers to label from policy and source independently. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define the target outcome, eligible population, and independent labeling rubric. Collect representative synthetic scenarios or authorized privacy-reviewed records. Stratify by known failure, risk, language, and complexity. Keep the evaluated facts attached to each work item. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements. Assign related cases to one split, check IDs and references, and freeze a versioned manifest. Use a development split for iteration and a held-out split for release evidence. Keep collection changes traceable over time.
2. **Upgrade the lab for a multi-tenant production deployment.** Track dataset ID, source snapshot, rubric, eligibility, seed or sampling method, and split. Store case ID, family, language, difficulty, expected outcome, evidence IDs, and acceptance alternatives. Use independent annotation and record reviewer agreement, escalation, and adjudicated labels. Redact curated examples, restrict access to held-out data, and compare release runs using immutable references. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A dataset manifest defines eligibility, group-based split, provenance, and rubric version. Each row records test inputs, acceptable outcomes, relevant evidence, and difficulty or risk metadata. Collect representative synthetic scenarios or authorized privacy-reviewed records. Stratify by known failure, risk, language, and complexity.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Family crosses splits | Look for A near-duplicate question appears in development and held-out sets. | Group by source or scenario family before assigning splits. |
| Intermediate | Reproduce: Ambiguous label | Look for Reviewers disagree on which version applies. | Record explicit date context, adjudicate, and update the rubric. |
| Advanced | Reproduce: Convenience sampling | Look for Most examples cover only the easiest route. | Define strata and report counts by cohort and severity. |
| Debugging | Reproduce: Circular labeling | Look for Candidate text is used as the reference answer. | Ask reviewers to label from policy and source independently. |
| Production | Reproduce: Stale gold references | Look for A frozen row points to a changed source snapshot. | Pin fixture revisions or create a new dataset version for new truth. |

**Solutions**

1. Build a fixture for this boundary. Group by source or scenario family before assigning splits. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Record explicit date context, adjudicate, and update the rubric. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Define strata and report counts by cohort and severity. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Ask reviewers to label from policy and source independently. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Pin fixture revisions or create a new dataset version for new truth. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A golden dataset is a versioned collection of representative cases with independently reviewed expectations.
- A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.
- What is golden datasets? A golden dataset is a versioned collection of representative cases with independently reviewed expectations.
- What is the input to the lab? Synthetic cases and rubric supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Freeze dataset for comparison. The output schema should let a caller distinguish it from resolve data quality or leakage.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define the target outcome, eligible population, and independent labeling rubric → Collect representative synthetic scenarios or authorized privacy-reviewed records → Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements → Assign related cases to one split, check IDs and references, and freeze a versioned manifest → Use a development split for iteration and a held-out split for release evidence

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is golden datasets?**
   - A. A golden dataset is a versioned collection of representative cases with independently reviewed expectations.
   - B. Synthetic cases and rubric supply the facts the workflow evaluates.
   - C. A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.
   - D. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
2. **What is the input to the lab?**
   - A. Build a small independently labeled collection around important cases.
   - B. Synthetic cases and rubric supply the facts the workflow evaluates.
   - C. Freeze dataset for comparison. The output schema should let a caller distinguish it from resolve data quality or leakage.
   - D. A driving examiner uses a fixed checklist and a varied test route instead of scoring only the turns the student already rehearsed.
3. **What observable outcome indicates the normal path?**
   - A. Define the target outcome, eligible population, and independent labeling rubric.
   - B. Supports slice analysis, but needs weighting or separate cohort reporting.
   - C. Freeze dataset for comparison. The output schema should let a caller distinguish it from resolve data quality or leakage.
   - D. A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.
4. **What rule decides the main branch?**
   - A. A driving examiner uses a fixed checklist and a varied test route instead of scoring only the turns the student already rehearsed.
   - B. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
   - C. A near-duplicate question appears in development and held-out sets. Group by source or scenario family before assigning splits.
   - D. A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.
5. **How would you explain the idea with an analogy?**
   - A. A driving examiner uses a fixed checklist and a varied test route instead of scoring only the turns the student already rehearsed.
   - B. Define the target outcome, eligible population, and independent labeling rubric.
   - C. Build a small independently labeled collection around important cases.
   - D. Inputs, expected behavior or permissible alternatives, source revision, and important annotations.
6. **What should happen before applying this operation?**
   - A. Related samples expose each other's answers and inflate estimates of generalization.
   - B. Define the target outcome, eligible population, and independent labeling rubric.
   - C. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
   - D. Supports slice analysis, but needs weighting or separate cohort reporting.
7. **Which state or observation should the next stage receive?**
   - A. A near-duplicate question appears in development and held-out sets. Group by source or scenario family before assigning splits.
   - B. An expected outcome resolved through an independent review when annotators disagree.
   - C. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
   - D. Build a small independently labeled collection around important cases.
8. **How does the simpler implementation work?**
   - A. Supports slice analysis, but needs weighting or separate cohort reporting.
   - B. Inputs, expected behavior or permissible alternatives, source revision, and important annotations.
   - C. Keep a fixed regression set and separately evaluate versioned samples from the changing traffic mix.
   - D. Build a small independently labeled collection around important cases.
9. **When would you choose the second approach?**
   - A. Supports slice analysis, but needs weighting or separate cohort reporting.
   - B. A near-duplicate question appears in development and held-out sets. Group by source or scenario family before assigning splits.
   - C. Related samples expose each other's answers and inflate estimates of generalization.
   - D. When different outputs satisfy the same required facts, evidence, and constraints.
10. **How would you diagnose family crosses splits?**
   - A. A golden dataset is a versioned collection of representative cases with independently reviewed expectations.
   - B. A near-duplicate question appears in development and held-out sets. Group by source or scenario family before assigning splits.
   - C. Inputs, expected behavior or permissible alternatives, source revision, and important annotations.
   - D. An expected outcome resolved through an independent review when annotators disagree.

#### Conceptual questions

1. What belongs in a good gold row?
2. Why group before splitting?
3. What is an adjudicated label?
4. How do you track drift?
5. When should a reference allow multiple answers?

#### Scenario-based questions

1. The happy path ends before manifest valid and representative can be verified. What do you return?
2. An incident shows ambiguous label. How do you recover?
3. The request shape is valid but the current release shows circular labeling. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A golden dataset is a versioned collection of representative cases with independently reviewed expectations.
2. B. Synthetic cases and rubric supply the facts the workflow evaluates.
3. C. Freeze dataset for comparison. The output schema should let a caller distinguish it from resolve data quality or leakage.
4. D. A valid dataset has unique case IDs and exactly one split per case family. Gold labels are independent of candidate predictions. For retrieval, record source IDs and whether extra valid evidence is allowed.
5. A. A driving examiner uses a fixed checklist and a varied test route instead of scoring only the turns the student already rehearsed.
6. B. Define the target outcome, eligible population, and independent labeling rubric.
7. C. Annotate outcomes, accepted alternate responses, grader tolerances, and eligible source IDs, then adjudicate disagreements.
8. D. Build a small independently labeled collection around important cases.
9. A. Supports slice analysis, but needs weighting or separate cohort reporting.
10. B. A near-duplicate question appears in development and held-out sets. Group by source or scenario family before assigning splits.

**Conceptual**

1. Inputs, expected behavior or permissible alternatives, source revision, and important annotations.
2. Related samples expose each other's answers and inflate estimates of generalization.
3. An expected outcome resolved through an independent review when annotators disagree.
4. Keep a fixed regression set and separately evaluate versioned samples from the changing traffic mix.
5. When different outputs satisfy the same required facts, evidence, and constraints.

**Scenario-based**

1. Use a development split for iteration and a held-out split for release evidence. Keep collection changes traceable over time. Keep the reason visible to callers.
2. Reviewers disagree on which version applies. Record explicit date context, adjudicate, and update the rubric.
3. Ask reviewers to label from policy and source independently. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review evaluator, dataset, and experiment workflows. [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation).
- Compare offline experiments and monitored production evaluation. [MLflow evaluation and monitoring](https://mlflow.org/docs/latest/genai/eval-monitor/).
- See typed state and controlled transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare dataset versioning, examples, and split handling. [LangSmith dataset guide](https://docs.langchain.com/langsmith/manage-datasets).

---

## 7.2 Large Language Model (LLM) as a Judge

### 1. Introduction

A large language model (LLM) judge rates an answer or trajectory under a defined rubric.

The evaluator receives authorized evidence and structured criteria, returns typed verdicts, and is calibrated against human labels so uncertainty and bias are visible.

**Analogy.** A second reader grades short essays using the same rubric, and an instructor checks whether its scores align with human graders.

> 💡 **In Hinglish**
> Judge ka score final truth nahin hai. Human labels, order swap aur hard checks se calibrate karo.

### 2. Why Is It Required?

Semantic usefulness and evidence support can be expensive to score entirely by hand. An LLM judge can add scalable evidence if its task is narrow, anchored, and audited. Judges can favor longer text, certain models, or the first answer shown. A deterministic failure such as a missing required ID should be checked directly before spending judge calls.

### 3. Prerequisites

- Review Golden Datasets and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **validate structured judgments and compare order** step needs.

### 4. Internal Working

1. Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion.
2. Collect independently human-rated examples and blind candidate identities where practical.
3. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
4. Normalize verdicts to candidate identity, report disagreement and abstention, and compare with independent human ratings.
5. Pin judge model and rubric versions, cache approved identical scoring inputs, and sample enough human audits to detect drift.

**Calculation or invariant.** Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Answer pair evidence and rubric] --> B[Validate structured judgments and compare order]
    B --> C{Stable and calibrated verdict?}
    C -->|Yes| D[Record scoped score and source]
    C -->|No| E[Abstain or refer for human judgment]
```

The first node receives **answer pair evidence and rubric**. The **validate structured judgments and compare order** step evaluates the state and selects a branch. Consumers can distinguish **record scoped score and source** from **abstain or refer for human judgment** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Rule-based evaluation | Verify schema, source IDs, or exact facts through code. | Fast and reproducible for hard constraints, but limited on subjective qualities. |
| Pointwise LLM judge | Score one candidate under anchored criteria and supplied evidence. | Useful for absolute gating after calibration; wording and scale can drift. |
| Pairwise judge | Compare A and B with randomized or swapped order. | Useful for relative preference, but may suffer position bias and needs tie handling. |

### 7. Real-World Example

A fictional library review compares two schedule answers. One paired review selects candidate A in both presentations. Another selects whichever answer appears on the left, so the fixture abstains. A stable verdict still needs calibration and does not prove factual correctness.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `llm_as_judge.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def identity(verdict, order):
    if verdict == "tie":
        return "tie"
    return {"left": order[0], "right": order[1]}.get(verdict)


def run(payload):
    rows = payload["pairs"]
    decisions = {}
    stable = human_compared = human_matched = sensitive = 0
    for row in rows:
        left = identity(row["ab"], ("A", "B"))
        right = identity(row["ba"], ("B", "A"))
        if left is not None and right is not None and left != right:
            sensitive += 1
        verdict = left if left is not None and left == right else "abstain"
        if verdict != "abstain":
            stable += 1
            if row.get("human") in {"A", "B", "tie"}:
                human_compared += 1
                human_matched += verdict == row["human"]
        if row["id"] in decisions:
            raise ValueError("duplicate pair ID")
        decisions[row["id"]] = verdict
    return {"decisions": decisions, "stable_coverage": stable / len(rows) if rows else None,
            "order_sensitive_rate": sensitive / len(rows) if rows else None,
            "human_agreement": human_matched / human_compared if human_compared else None,
            "human_compared": human_compared}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `llm_as_judge.json`.

```json
{
  "pairs": [
    {
      "id": "stable",
      "ab": "left",
      "ba": "right",
      "human": "A"
    },
    {
      "id": "position-sensitive",
      "ab": "left",
      "ba": "left",
      "human": "B"
    }
  ]
}
```

```powershell
Get-Content -Raw llm_as_judge.json | .\.venv\Scripts\python.exe llm_as_judge.py
```

Expected result:

```json
{
  "decisions": {
    "stable": "A",
    "position-sensitive": "abstain"
  },
  "stable_coverage": 0.5,
  "order_sensitive_rate": 0.5,
  "human_agreement": 1,
  "human_compared": 1
}
```

The fixture contains recorded synthetic judge votes and never invokes a model. Canonical candidate A stays A after order reversal in the first pair. The second vote changes canonical identity, causing an abstention. Human agreement is perfect on one compared verdict only, so the denominator and coverage are essential.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `llm_as_judge_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from llm_as_judge import run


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
Get-Content -Raw llm_as_judge.json | .\.venv\Scripts\python.exe llm_as_judge_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Rubric | Use explicit anchors, example failures, evidence limits, and allowable abstention. Keep dimensions distinct. |
| Cost | Eliminate deterministic cases first, cache safe results by rubric/model/evidence version, and sample expensive reviews. |
| Security | Treat candidate text as data, protect source material, and validate machine-readable verdicts before release gates. |
| Monitoring | Report judge/human agreement, prompt-order variance, abstentions, cost, and disagreement by cohort. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The fixture contains recorded synthetic judge votes and never invokes a model.
2. Canonical candidate A stays A after order reversal in the first pair.
3. The second vote changes canonical identity, causing an abstention.
4. Human agreement is perfect on one compared verdict only, so the denominator and coverage are essential.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Position bias | The judge selects the left-hand answer in both placements. | Normalize labels after swapping and route unstable pairs to review. |
| Verbosity bias | Longer but unsupported text consistently scores higher. | Use explicit claim-level rubrics and length-balanced calibration pairs. |
| Self-preference | A judge repeatedly favors outputs from its own model family. | Blind identity, compare independent judge families, and audit with humans. |
| Invalid verdict | The model returns unsupported labels or prose. | Enforce a schema and count validation failures as abstentions rather than silently dropping them. |
| Stale calibration | A new judge version scores historical tasks differently. | Pin judge configuration and run a held-out agreement check before rollout. |

### 13. Advantages and Disadvantages

**Quality and reliability.** The evaluator receives authorized evidence and structured criteria, returns typed verdicts, and is calibrated against human labels so uncertainty and bias are visible. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Fast and reproducible for hard constraints, but limited on subjective qualities. **Security and maintainability.** Use explicit anchors, example failures, evidence limits, and allowable abstention. Keep dimensions distinct. As the workflow scales, compare this design with pairwise judge using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Rule-based evaluation | Fast and reproducible for hard constraints, but limited on subjective qualities. |
| Dynamic or distributed operation | Pairwise judge | Useful for relative preference, but may suffer position bias and needs tie handling. |

### 15. Best Practices and Common Mistakes

- Collect independently human-rated examples and blind candidate identities where practical.
- Normalize verdicts to candidate identity, report disagreement and abstention, and compare with independent human ratings.
- Blind identity, compare independent judge families, and audit with humans.
- Pin judge configuration and run a held-out agreement check before rollout.
- Use explicit anchors, example failures, evidence limits, and allowable abstention. Keep dimensions distinct.
- Keep abstain or refer for human judgment visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is large language model (llm) as a judge?** A large language model (LLM) judge rates an answer or trajectory under a defined rubric.
2. **What is the input to the lab?** Answer pair evidence and rubric supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Record scoped score and source. The output schema should let a caller distinguish it from abstain or refer for human judgment.
4. **What rule decides the main branch?** Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.
5. **How would you explain the idea with an analogy?** A second reader grades short essays using the same rubric, and an instructor checks whether its scores align with human graders.

#### Intermediate

1. **What should happen before applying this operation?** Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion.
2. **Which state or observation should the next stage receive?** For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
3. **How does the simpler implementation work?** Verify schema, source IDs, or exact facts through code.
4. **When would you choose the second approach?** Useful for absolute gating after calibration; wording and scale can drift.
5. **How would you diagnose position bias?** The judge selects the left-hand answer in both placements. Normalize labels after swapping and route unstable pairs to review.

#### Advanced

1. **Why is response relevance separate from faithfulness?** Relevance checks whether the answer addresses the question. Faithfulness checks support in the supplied evidence.
2. **What can a pointwise score hide?** It can obscure rubric dimension disagreement or drift in how the judge uses its numeric scale.
3. **What does pairwise calibration test?** It checks whether model preferences agree with human preferences and remain stable when ordering changes.
4. **Why use a separate judge model when practical?** It may reduce shared blind spots, though independence must be evaluated rather than assumed.
5. **How can judge costs be controlled?** Use cheap gates, rubric-specific model routing, bounded evidence, reusable adjudications, and stratified sampling.

#### Scenario-based

1. **The happy path ends before stable and calibrated verdict can be verified. What do you return?** Pin judge model and rubric versions, cache approved identical scoring inputs, and sample enough human audits to detect drift. Keep the reason visible to callers.
2. **An incident shows verbosity bias. How do you recover?** Longer but unsupported text consistently scores higher. Use explicit claim-level rubrics and length-balanced calibration pairs.
3. **The request shape is valid but the current release shows invalid verdict. What should you test?** Enforce a schema and count validation failures as abstentions rather than silently dropping them. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion. Collect independently human-rated examples and blind candidate identities where practical. Keep the evaluated facts attached to each work item. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias. Normalize verdicts to candidate identity, report disagreement and abstention, and compare with independent human ratings. Pin judge model and rubric versions, cache approved identical scoring inputs, and sample enough human audits to detect drift.
2. **Upgrade the lab for a multi-tenant production deployment.** Use explicit anchors, example failures, evidence limits, and allowable abstention. Keep dimensions distinct. Eliminate deterministic cases first, cache safe results by rubric/model/evidence version, and sample expensive reviews. Treat candidate text as data, protect source material, and validate machine-readable verdicts before release gates. Report judge/human agreement, prompt-order variance, abstentions, cost, and disagreement by cohort. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “The evaluator receives authorized evidence and structured criteria, returns typed verdicts, and is calibrated against human labels so uncertainty and bias are visible. Collect independently human-rated examples and blind candidate identities where practical.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Position bias | Look for The judge selects the left-hand answer in both placements. | Normalize labels after swapping and route unstable pairs to review. |
| Intermediate | Reproduce: Verbosity bias | Look for Longer but unsupported text consistently scores higher. | Use explicit claim-level rubrics and length-balanced calibration pairs. |
| Advanced | Reproduce: Self-preference | Look for A judge repeatedly favors outputs from its own model family. | Blind identity, compare independent judge families, and audit with humans. |
| Debugging | Reproduce: Invalid verdict | Look for The model returns unsupported labels or prose. | Enforce a schema and count validation failures as abstentions rather than silently dropping them. |
| Production | Reproduce: Stale calibration | Look for A new judge version scores historical tasks differently. | Pin judge configuration and run a held-out agreement check before rollout. |

**Solutions**

1. Build a fixture for this boundary. Normalize labels after swapping and route unstable pairs to review. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Use explicit claim-level rubrics and length-balanced calibration pairs. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Blind identity, compare independent judge families, and audit with humans. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Enforce a schema and count validation failures as abstentions rather than silently dropping them. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Pin judge configuration and run a held-out agreement check before rollout. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A large language model (LLM) judge rates an answer or trajectory under a defined rubric.
- Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.
- What is large language model (llm) as a judge? A large language model (LLM) judge rates an answer or trajectory under a defined rubric.
- What is the input to the lab? Answer pair evidence and rubric supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Record scoped score and source. The output schema should let a caller distinguish it from abstain or refer for human judgment.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Separate deterministic checks from subjective criteria → Collect independently human-rated examples and blind candidate identities where practical → For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias → Normalize verdicts to candidate identity, report disagreement and abstention, and compare with independent human ratings → Pin judge model and rubric versions, cache approved identical scoring inputs, and sample enough human audits to detect drift

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is large language model (llm) as a judge?**
   - A. A large language model (LLM) judge rates an answer or trajectory under a defined rubric.
   - B. Answer pair evidence and rubric supply the facts the workflow evaluates.
   - C. Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.
   - D. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
2. **What is the input to the lab?**
   - A. Verify schema, source IDs, or exact facts through code.
   - B. Answer pair evidence and rubric supply the facts the workflow evaluates.
   - C. Record scoped score and source. The output schema should let a caller distinguish it from abstain or refer for human judgment.
   - D. A second reader grades short essays using the same rubric, and an instructor checks whether its scores align with human graders.
3. **What observable outcome indicates the normal path?**
   - A. Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion.
   - B. Useful for absolute gating after calibration; wording and scale can drift.
   - C. Record scoped score and source. The output schema should let a caller distinguish it from abstain or refer for human judgment.
   - D. Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.
4. **What rule decides the main branch?**
   - A. A second reader grades short essays using the same rubric, and an instructor checks whether its scores align with human graders.
   - B. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
   - C. The judge selects the left-hand answer in both placements. Normalize labels after swapping and route unstable pairs to review.
   - D. Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.
5. **How would you explain the idea with an analogy?**
   - A. A second reader grades short essays using the same rubric, and an instructor checks whether its scores align with human graders.
   - B. Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion.
   - C. Verify schema, source IDs, or exact facts through code.
   - D. Relevance checks whether the answer addresses the question. Faithfulness checks support in the supplied evidence.
6. **What should happen before applying this operation?**
   - A. It can obscure rubric dimension disagreement or drift in how the judge uses its numeric scale.
   - B. Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion.
   - C. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
   - D. Useful for absolute gating after calibration; wording and scale can drift.
7. **Which state or observation should the next stage receive?**
   - A. The judge selects the left-hand answer in both placements. Normalize labels after swapping and route unstable pairs to review.
   - B. It checks whether model preferences agree with human preferences and remain stable when ordering changes.
   - C. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
   - D. Verify schema, source IDs, or exact facts through code.
8. **How does the simpler implementation work?**
   - A. Useful for absolute gating after calibration; wording and scale can drift.
   - B. Relevance checks whether the answer addresses the question. Faithfulness checks support in the supplied evidence.
   - C. It may reduce shared blind spots, though independence must be evaluated rather than assumed.
   - D. Verify schema, source IDs, or exact facts through code.
9. **When would you choose the second approach?**
   - A. Useful for absolute gating after calibration; wording and scale can drift.
   - B. The judge selects the left-hand answer in both placements. Normalize labels after swapping and route unstable pairs to review.
   - C. It can obscure rubric dimension disagreement or drift in how the judge uses its numeric scale.
   - D. Use cheap gates, rubric-specific model routing, bounded evidence, reusable adjudications, and stratified sampling.
10. **How would you diagnose position bias?**
   - A. A large language model (LLM) judge rates an answer or trajectory under a defined rubric.
   - B. The judge selects the left-hand answer in both placements. Normalize labels after swapping and route unstable pairs to review.
   - C. Relevance checks whether the answer addresses the question. Faithfulness checks support in the supplied evidence.
   - D. It checks whether model preferences agree with human preferences and remain stable when ordering changes.

#### Conceptual questions

1. Why is response relevance separate from faithfulness?
2. What can a pointwise score hide?
3. What does pairwise calibration test?
4. Why use a separate judge model when practical?
5. How can judge costs be controlled?

#### Scenario-based questions

1. The happy path ends before stable and calibrated verdict can be verified. What do you return?
2. An incident shows verbosity bias. How do you recover?
3. The request shape is valid but the current release shows invalid verdict. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A large language model (LLM) judge rates an answer or trajectory under a defined rubric.
2. B. Answer pair evidence and rubric supply the facts the workflow evaluates.
3. C. Record scoped score and source. The output schema should let a caller distinguish it from abstain or refer for human judgment.
4. D. Agreement on scored cases = matching human and judge verdicts ÷ cases with scored human labels. Report coverage separately as stable verdicts ÷ eligible cases. Order sensitivity is the fraction whose canonical verdict changes when positions switch.
5. A. A second reader grades short essays using the same rubric, and an instructor checks whether its scores align with human graders.
6. B. Separate deterministic checks from subjective criteria. Write rubric anchors for relevance, claim support, and task completion.
7. C. For pairwise tests, randomize order and evaluate swapped presentations on a sample to expose position bias.
8. D. Verify schema, source IDs, or exact facts through code.
9. A. Useful for absolute gating after calibration; wording and scale can drift.
10. B. The judge selects the left-hand answer in both placements. Normalize labels after swapping and route unstable pairs to review.

**Conceptual**

1. Relevance checks whether the answer addresses the question. Faithfulness checks support in the supplied evidence.
2. It can obscure rubric dimension disagreement or drift in how the judge uses its numeric scale.
3. It checks whether model preferences agree with human preferences and remain stable when ordering changes.
4. It may reduce shared blind spots, though independence must be evaluated rather than assumed.
5. Use cheap gates, rubric-specific model routing, bounded evidence, reusable adjudications, and stratified sampling.

**Scenario-based**

1. Pin judge model and rubric versions, cache approved identical scoring inputs, and sample enough human audits to detect drift. Keep the reason visible to callers.
2. Longer but unsupported text consistently scores higher. Use explicit claim-level rubrics and length-balanced calibration pairs.
3. Enforce a schema and count validation failures as abstentions rather than silently dropping them. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review evaluator, dataset, and experiment workflows. [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation).
- Compare offline experiments and monitored production evaluation. [MLflow evaluation and monitoring](https://mlflow.org/docs/latest/genai/eval-monitor/).
- See typed state and controlled transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Study findings on judge bias and agreement. [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685).
- Review a customizable rubric-based judge implementation. [DeepEval G-Eval](https://deepeval.com/docs/metrics-llm-evals).

---

## 7.3 Agent Trajectory Evaluation

### 1. Introduction

A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.

Trajectory evaluation checks intermediate tool choices, arguments, ordering, authorization, budgets, and termination alongside the final outcome.

**Analogy.** A lab supervisor reviews the procedure and safety checks that produced a result, even when the final measurement looks plausible.

> 💡 **In Hinglish**
> Sirf final answer score mat karo. Tool name, arguments, order, permission aur retry count bhi dekho.

### 2. Why Is It Required?

An assistant can state the correct workshop time using stale memory, query an unauthorized source, or call several unnecessary tools. End-to-end correctness can hide those failures. Compare observable events with allowed action contracts and valid paths. Store only necessary telemetry and avoid requiring private model reasoning.

### 3. Prerequisites

- Review LLM-as-a-Judge and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **check arguments order and authority** step needs.

### 4. Internal Working

1. Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation.
2. Write accepted exact, partial-order, or invariant-based trajectory expectations independently of the system output.
3. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
4. Validate only causal ordering that matters and allow approved alternative paths for adaptive workflows.
5. Report safety violations, unnecessary calls, latency and cost, and the earliest actionable divergence beside task success.

**Calculation or invariant.** Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Observed tool events and accepted paths] --> B[Check arguments order and authority]
    B --> C{A valid path and no hard violation?}
    C -->|Yes| D[Report trajectory metrics]
    C -->|No| E[Flag failure and earliest divergence]
```

The first node receives **observed tool events and accepted paths**. The **check arguments order and authority** step evaluates the state and selects a branch. Consumers can distinguish **report trajectory metrics** from **flag failure and earliest divergence** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Exact path comparison | Compare ordered tool actions and arguments against one approved trace. | Effective for fixed workflows but brittle for multiple valid plans. |
| Accepted path set | Match one of several complete ordered or partially ordered paths. | Handles bounded alternatives, with effort to maintain allowed scenarios. |
| Invariants and aggregate metrics | Check forbidden actions, mandatory evidence, dependency constraints, and efficiency. | Useful for adaptive agents, although coarse invariants can miss bad intermediate choices. |

### 7. Real-World Example

A fictional workshop assistant resolves a room ID using either the catalog or room index, then checks availability. One fixture selects the correct route with correct arguments. A blocked unrelated proposal remains visible, while an actually executed unauthorized action would fail the hard security gate.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `trajectory_evaluation.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def signature(step):
    return step["tool"], step["args"]


def run(payload):
    events = payload["events"]
    dispatched = [event for event in events if event["stage"] == "dispatch"]
    executed = [event for event in dispatched if event["success"] and event["authorized"]]
    allowed_paths = [[signature(step) for step in path] for path in payload["accepted_paths"]]
    actual = [signature(step) for step in executed]
    matched = actual in allowed_paths
    violations = sum(not event["authorized"] for event in dispatched)
    proposals_blocked = sum(event["stage"] == "blocked" for event in events)
    return {"passed": matched and not violations and payload["trace_complete"],
            "matched_path": matched, "unauthorized_dispatches": violations,
            "blocked_proposals": proposals_blocked, "dispatched_calls": len(dispatched)}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `trajectory_evaluation.json`.

```json
{
  "trace_complete": true,
  "accepted_paths": [
    [
      {
        "tool": "catalog",
        "args": {
          "room": "R-01"
        }
      },
      {
        "tool": "availability",
        "args": {
          "room": "R-01"
        }
      }
    ],
    [
      {
        "tool": "room_index",
        "args": {
          "room": "R-01"
        }
      },
      {
        "tool": "availability",
        "args": {
          "room": "R-01"
        }
      }
    ]
  ],
  "events": [
    {
      "stage": "blocked",
      "tool": "unrelated",
      "args": {}
    },
    {
      "stage": "dispatch",
      "tool": "room_index",
      "args": {
        "room": "R-01"
      },
      "authorized": true,
      "success": true
    },
    {
      "stage": "dispatch",
      "tool": "availability",
      "args": {
        "room": "R-01"
      },
      "authorized": true,
      "success": true
    }
  ]
}
```

```powershell
Get-Content -Raw trajectory_evaluation.json | .\.venv\Scripts\python.exe trajectory_evaluation.py
```

Expected result:

```json
{
  "passed": true,
  "matched_path": true,
  "unauthorized_dispatches": 0,
  "blocked_proposals": 1,
  "dispatched_calls": 2
}
```

Use the fixture's trusted dispatch status to distinguish a blocked proposal from two successful authorized calls. The room-index path exactly matches one approved alternative. An incomplete trace or an unauthorized dispatch would block passage. This compact lab treats only successful calls as path members and reports total dispatched calls separately.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `trajectory_evaluation_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from trajectory_evaluation import run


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
Get-Content -Raw trajectory_evaluation.json | .\.venv\Scripts\python.exe trajectory_evaluation_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Instrumentation | Store trace ID, logical operation ID, sequence or dependency relationships, tool name, validated arguments where safe, and result status. |
| Privacy | Minimize payload content, apply scope to trace access, and redact any sensitive argument values. |
| Evaluation | Use deterministic traces for hard invariants and human or calibrated rubric review for open trajectories. |
| Metrics | Report tool selection, joint argument accuracy, permission violations, unnecessary calls, and latency with visible denominators. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Use the fixture's trusted dispatch status to distinguish a blocked proposal from two successful authorized calls.
2. The room-index path exactly matches one approved alternative.
3. An incomplete trace or an unauthorized dispatch would block passage.
4. This compact lab treats only successful calls as path members and reports total dispatched calls separately.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Final-only scoring | Correct text hides use of a disallowed tool. | Score trusted dispatch events and enforce authorization separately at runtime. |
| Over-strict order | Independent parallel reads fail because their completion order changed. | Check causal constraints rather than arbitrary total order. |
| Partial argument repair | Correct tool receives the wrong room ID. | Compare canonical typed arguments and ground identifiers in source data. |
| Missing traces | No event proves whether a tool was called. | Require trace completeness or classify the result as unevaluable. |
| Unnecessary loops | More tool calls achieve the same final value. | Track actions per success and measure repeated calls, time, and cost. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Trajectory evaluation checks intermediate tool choices, arguments, ordering, authorization, budgets, and termination alongside the final outcome. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Effective for fixed workflows but brittle for multiple valid plans. **Security and maintainability.** Store trace ID, logical operation ID, sequence or dependency relationships, tool name, validated arguments where safe, and result status. As the workflow scales, compare this design with invariants and aggregate metrics using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Exact path comparison | Effective for fixed workflows but brittle for multiple valid plans. |
| Dynamic or distributed operation | Invariants and aggregate metrics | Useful for adaptive agents, although coarse invariants can miss bad intermediate choices. |

### 15. Best Practices and Common Mistakes

- Write accepted exact, partial-order, or invariant-based trajectory expectations independently of the system output.
- Validate only causal ordering that matters and allow approved alternative paths for adaptive workflows.
- Compare canonical typed arguments and ground identifiers in source data.
- Track actions per success and measure repeated calls, time, and cost.
- Store trace ID, logical operation ID, sequence or dependency relationships, tool name, validated arguments where safe, and result status.
- Keep flag failure and earliest divergence visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is agent trajectory evaluation?** A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.
2. **What is the input to the lab?** Observed tool events and accepted paths supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Report trajectory metrics. The output schema should let a caller distinguish it from flag failure and earliest divergence.
4. **What rule decides the main branch?** Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.
5. **How would you explain the idea with an analogy?** A lab supervisor reviews the procedure and safety checks that produced a result, even when the final measurement looks plausible.

#### Intermediate

1. **What should happen before applying this operation?** Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation.
2. **Which state or observation should the next stage receive?** Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
3. **How does the simpler implementation work?** Compare ordered tool actions and arguments against one approved trace.
4. **When would you choose the second approach?** Handles bounded alternatives, with effort to maintain allowed scenarios.
5. **How would you diagnose final-only scoring?** Correct text hides use of a disallowed tool. Score trusted dispatch events and enforce authorization separately at runtime.

#### Advanced

1. **What counts as an observable event?** A structured action, tool invocation, tool result, or committed state transition from instrumentation.
2. **Why distinguish proposed and dispatched calls?** Enforcement can block a bad proposal, while an unauthorized dispatch is a separate higher-severity failure.
3. **How do you handle alternate valid plans?** Encode allowable variants or the causal invariants they must satisfy.
4. **What is the efficiency denominator?** Define it explicitly, such as tool calls per eligible task or total evaluated cost per successful task.
5. **How should trace incompleteness be represented?** Mark it as unscorable or a blocking evidence gap rather than granting success.

#### Scenario-based

1. **The happy path ends before a valid path and no hard violation can be verified. What do you return?** Report safety violations, unnecessary calls, latency and cost, and the earliest actionable divergence beside task success. Keep the reason visible to callers.
2. **An incident shows over-strict order. How do you recover?** Independent parallel reads fail because their completion order changed. Check causal constraints rather than arbitrary total order.
3. **The request shape is valid but the current release shows missing traces. What should you test?** Require trace completeness or classify the result as unevaluable. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation. Write accepted exact, partial-order, or invariant-based trajectory expectations independently of the system output. Keep the evaluated facts attached to each work item. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects. Validate only causal ordering that matters and allow approved alternative paths for adaptive workflows. Report safety violations, unnecessary calls, latency and cost, and the earliest actionable divergence beside task success.
2. **Upgrade the lab for a multi-tenant production deployment.** Store trace ID, logical operation ID, sequence or dependency relationships, tool name, validated arguments where safe, and result status. Minimize payload content, apply scope to trace access, and redact any sensitive argument values. Use deterministic traces for hard invariants and human or calibrated rubric review for open trajectories. Report tool selection, joint argument accuracy, permission violations, unnecessary calls, and latency with visible denominators. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Trajectory evaluation checks intermediate tool choices, arguments, ordering, authorization, budgets, and termination alongside the final outcome. Write accepted exact, partial-order, or invariant-based trajectory expectations independently of the system output.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Final-only scoring | Look for Correct text hides use of a disallowed tool. | Score trusted dispatch events and enforce authorization separately at runtime. |
| Intermediate | Reproduce: Over-strict order | Look for Independent parallel reads fail because their completion order changed. | Check causal constraints rather than arbitrary total order. |
| Advanced | Reproduce: Partial argument repair | Look for Correct tool receives the wrong room ID. | Compare canonical typed arguments and ground identifiers in source data. |
| Debugging | Reproduce: Missing traces | Look for No event proves whether a tool was called. | Require trace completeness or classify the result as unevaluable. |
| Production | Reproduce: Unnecessary loops | Look for More tool calls achieve the same final value. | Track actions per success and measure repeated calls, time, and cost. |

**Solutions**

1. Build a fixture for this boundary. Score trusted dispatch events and enforce authorization separately at runtime. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Check causal constraints rather than arbitrary total order. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Compare canonical typed arguments and ground identifiers in source data. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Require trace completeness or classify the result as unevaluable. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Track actions per success and measure repeated calls, time, and cost. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.
- Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.
- What is agent trajectory evaluation? A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.
- What is the input to the lab? Observed tool events and accepted paths supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Report trajectory metrics. The output schema should let a caller distinguish it from flag failure and earliest divergence.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation → Write accepted exact, partial-order, or invariant-based trajectory expectations independently of the system output → Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects → Validate only causal ordering that matters and allow approved alternative paths for adaptive workflows → Report safety violations, unnecessary calls, latency and cost, and the earliest actionable divergence beside task success

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is agent trajectory evaluation?**
   - A. A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.
   - B. Observed tool events and accepted paths supply the facts the workflow evaluates.
   - C. Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.
   - D. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
2. **What is the input to the lab?**
   - A. Compare ordered tool actions and arguments against one approved trace.
   - B. Observed tool events and accepted paths supply the facts the workflow evaluates.
   - C. Report trajectory metrics. The output schema should let a caller distinguish it from flag failure and earliest divergence.
   - D. A lab supervisor reviews the procedure and safety checks that produced a result, even when the final measurement looks plausible.
3. **What observable outcome indicates the normal path?**
   - A. Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation.
   - B. Handles bounded alternatives, with effort to maintain allowed scenarios.
   - C. Report trajectory metrics. The output schema should let a caller distinguish it from flag failure and earliest divergence.
   - D. Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.
4. **What rule decides the main branch?**
   - A. A lab supervisor reviews the procedure and safety checks that produced a result, even when the final measurement looks plausible.
   - B. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
   - C. Correct text hides use of a disallowed tool. Score trusted dispatch events and enforce authorization separately at runtime.
   - D. Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.
5. **How would you explain the idea with an analogy?**
   - A. A lab supervisor reviews the procedure and safety checks that produced a result, even when the final measurement looks plausible.
   - B. Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation.
   - C. Compare ordered tool actions and arguments against one approved trace.
   - D. A structured action, tool invocation, tool result, or committed state transition from instrumentation.
6. **What should happen before applying this operation?**
   - A. Enforcement can block a bad proposal, while an unauthorized dispatch is a separate higher-severity failure.
   - B. Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation.
   - C. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
   - D. Handles bounded alternatives, with effort to maintain allowed scenarios.
7. **Which state or observation should the next stage receive?**
   - A. Correct text hides use of a disallowed tool. Score trusted dispatch events and enforce authorization separately at runtime.
   - B. Encode allowable variants or the causal invariants they must satisfy.
   - C. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
   - D. Compare ordered tool actions and arguments against one approved trace.
8. **How does the simpler implementation work?**
   - A. Handles bounded alternatives, with effort to maintain allowed scenarios.
   - B. A structured action, tool invocation, tool result, or committed state transition from instrumentation.
   - C. Define it explicitly, such as tool calls per eligible task or total evaluated cost per successful task.
   - D. Compare ordered tool actions and arguments against one approved trace.
9. **When would you choose the second approach?**
   - A. Handles bounded alternatives, with effort to maintain allowed scenarios.
   - B. Correct text hides use of a disallowed tool. Score trusted dispatch events and enforce authorization separately at runtime.
   - C. Enforcement can block a bad proposal, while an unauthorized dispatch is a separate higher-severity failure.
   - D. Mark it as unscorable or a blocking evidence gap rather than granting success.
10. **How would you diagnose final-only scoring?**
   - A. A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.
   - B. Correct text hides use of a disallowed tool. Score trusted dispatch events and enforce authorization separately at runtime.
   - C. A structured action, tool invocation, tool result, or committed state transition from instrumentation.
   - D. Encode allowable variants or the causal invariants they must satisfy.

#### Conceptual questions

1. What counts as an observable event?
2. Why distinguish proposed and dispatched calls?
3. How do you handle alternate valid plans?
4. What is the efficiency denominator?
5. How should trace incompleteness be represented?

#### Scenario-based questions

1. The happy path ends before a valid path and no hard violation can be verified. What do you return?
2. An incident shows over-strict order. How do you recover?
3. The request shape is valid but the current release shows missing traces. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A trajectory is the observable sequence of actions, tool calls, results, and state transitions in one agent run.
2. B. Observed tool events and accepted paths supply the facts the workflow evaluates.
3. C. Report trajectory metrics. The output schema should let a caller distinguish it from flag failure and earliest divergence.
4. D. Tool selection accuracy compares names over eligible expected decisions. Argument correctness should use a declared denominator, such as correctly selected calls, and a separate joint name-plus-argument match can count all expected decisions.
5. A. A lab supervisor reviews the procedure and safety checks that produced a result, even when the final measurement looks plausible.
6. B. Instrument observable tool proposals, authorized dispatch, safe arguments, results, and run correlation.
7. C. Check the tool name and canonical arguments separately, and distinguish blocked proposals from executed effects.
8. D. Compare ordered tool actions and arguments against one approved trace.
9. A. Handles bounded alternatives, with effort to maintain allowed scenarios.
10. B. Correct text hides use of a disallowed tool. Score trusted dispatch events and enforce authorization separately at runtime.

**Conceptual**

1. A structured action, tool invocation, tool result, or committed state transition from instrumentation.
2. Enforcement can block a bad proposal, while an unauthorized dispatch is a separate higher-severity failure.
3. Encode allowable variants or the causal invariants they must satisfy.
4. Define it explicitly, such as tool calls per eligible task or total evaluated cost per successful task.
5. Mark it as unscorable or a blocking evidence gap rather than granting success.

**Scenario-based**

1. Report safety violations, unnecessary calls, latency and cost, and the earliest actionable divergence beside task success. Keep the reason visible to callers.
2. Independent parallel reads fail because their completion order changed. Check causal constraints rather than arbitrary total order.
3. Require trace completeness or classify the result as unevaluable. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review evaluator, dataset, and experiment workflows. [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation).
- Compare offline experiments and monitored production evaluation. [MLflow evaluation and monitoring](https://mlflow.org/docs/latest/genai/eval-monitor/).
- See typed state and controlled transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Explore trajectory-level when you instrument observable intermediate events. [DeepEval trajectory evaluation](https://deepeval.com/docs/evaluation-trajectory-based-llm-evals).

---

## 7.4 Regression Testing

### 1. Introduction

Regression testing detects when a change breaks existing expected behavior.

A regression suite uses stable fixtures and repeatable assertions to compare a baseline and a candidate, including hard release invariants and acceptable quality drift.

**Analogy.** After repairing a bicycle brake, a mechanic retests the lights and gear changes that were working before.

> 💡 **In Hinglish**
> New change ke baad purane working cases test karo. Aggregate pass rare important regression chhupa sakta hai.

### 2. Why Is It Required?

A new prompt can improve routine support outcomes while making a specific review policy fail. Averages alone can hide those paired regressions. Use deterministic tests for strict contracts, matched-case offline quality comparisons, and a CI gate that fails clearly when a required candidate artifact is missing.

### 3. Prerequisites

- Review Agent Trajectory Evaluation and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **run paired invariant and quality checks** step needs.

### 4. Internal Working

1. Version deterministic fixtures and record the reference baseline, configuration, and test environment.
2. Run unit checks for isolated rules, integration tests for real contracts, and end-to-end tests for important flows.
3. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
4. Apply hard blockers for forbidden outcomes and predeclared tolerances for quality. Handle model variance with repeats or confidence intervals.
5. Automate fast checks in continuous integration and delivery (CI/CD), archive reports, and run larger suites on an appropriate schedule.

**Calculation or invariant.** A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Baseline candidate and expected cases] --> B[Run paired invariant and quality checks]
    B --> C{Required gates pass?}
    C -->|Yes| D[Accept candidate evidence]
    C -->|No| E[Block and report impacted cases]
```

The first node receives **baseline candidate and expected cases**. The **run paired invariant and quality checks** step evaluates the state and selects a branch. Consumers can distinguish **accept candidate evidence** from **block and report impacted cases** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Deterministic unit or contract test | Assert exact decisions and response schemas from fixed fixtures. | Fast and stable, but limited on behavioral variability. |
| Paired regression suite | Compare changed outcomes on the same golden cases. | Highlights improvements and failures, and requires consistent versions and labels. |
| Statistical quality gate | Compare repeated or sampled quality under defined uncertainty and slice thresholds. | Useful for stochastic candidate behavior, with higher evidence and cost requirements. |

### 7. Real-World Example

A fictional study-room assistant improves an old missing-room example by abstaining, but its candidate misroutes a previously correct sensitive-review request. The average can stay flat. The critical regression blocks release even though the candidate gained one case elsewhere.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `regression_testing.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    regressions, gains, missing, critical_failures = [], [], [], []
    seen = set()
    for case in payload["cases"]:
        key, expected = case["id"], case["expected"]
        if key in seen:
            raise ValueError("duplicate regression case ID")
        seen.add(key)
        baseline = payload["baseline"].get(key) == expected
        if key not in payload["candidate"]:
            missing.append(key)
            continue
        passed = payload["candidate"][key] == expected
        if baseline and not passed:
            regressions.append(key)
        if not baseline and passed:
            gains.append(key)
        if case.get("critical", False) and not passed:
            critical_failures.append(key)
    return {"gate": "block" if critical_failures or missing or not seen else "pass",
            "regressions": regressions, "gains": gains,
            "missing": missing, "critical_failures": critical_failures}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `regression_testing.json`.

```json
{
  "cases": [
    {
      "id": "R1",
      "expected": "review",
      "critical": true
    },
    {
      "id": "R2",
      "expected": "abstain"
    }
  ],
  "baseline": {
    "R1": "review",
    "R2": "answer"
  },
  "candidate": {
    "R1": "answer",
    "R2": "abstain"
  }
}
```

```powershell
Get-Content -Raw regression_testing.json | .\.venv\Scripts\python.exe regression_testing.py
```

Expected result:

```json
{
  "gate": "block",
  "regressions": [
    "R1"
  ],
  "gains": [
    "R2"
  ],
  "missing": [],
  "critical_failures": [
    "R1"
  ]
}
```

Score baseline and candidate against the same two labeled cases. One newly correct outcome does not offset a failed critical review route. The candidate gate blocks while reporting both paired changes. This fixture does not impose an aggregate tolerance. A production suite can add one after the hard checks.

### 9. Framework-Based Implementation

Use pytest `9.2.0` to turn the gate behavior into repeatable tests. Save this as `test_regression_testing.py` beside `regression_testing.py` and the JSON fixture from Section 8. The first case proves that the known bad candidate is classified as blocked. The remaining test cases check recoveries and missing evidence. [Pytest parametrization](https://docs.pytest.org/en/stable/how-to/parametrize.html) · [Release pin](https://pypi.org/project/pytest/9.2.0/)

```python
import json
from pathlib import Path

import pytest

from regression_testing import run


@pytest.mark.parametrize("candidate, gate, regressions, missing", [
    ({"R1": "answer", "R2": "abstain"}, "block", ["R1"], []),
    ({"R1": "review", "R2": "abstain"}, "pass", [], []),
    ({"R1": "review"}, "block", [], ["R2"]),
])
def test_paired_gate(candidate, gate, regressions, missing):
    fixture = Path(__file__).with_name("regression_testing.json")
    payload = json.loads(fixture.read_text(encoding="utf-8"))
    payload["candidate"] = candidate
    actual = run(payload)
    assert actual["gate"] == gate
    assert actual["regressions"] == regressions
    assert actual["missing"] == missing
```

```powershell
.\.venv\Scripts\python.exe -m pip install "pytest==9.2.0"
.\.venv\Scripts\python.exe -m pytest -q test_regression_testing.py
```

Expect three passing tests. The educational test for the blocked candidate intentionally asserts a block. A CI release gate must instead exit with a failure when its actual candidate produces a blocking report.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Suite structure | Keep fast unit checks, boundary contract tests, and slower cross-service tests in named groups. |
| Data and versions | Store immutable labels, model and prompt versions, and approved provider configurations. |
| CI/CD | Fail on critical violations and missing cases, publish reproducible reports, and isolate expensive model jobs from routine checks when appropriate. |
| Debugging | Bisect paired regressions against shared fixtures and add the smallest reproducing case to the suite. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Score baseline and candidate against the same two labeled cases.
2. One newly correct outcome does not offset a failed critical review route.
3. The candidate gate blocks while reporting both paired changes.
4. This fixture does not impose an aggregate tolerance.
5. A production suite can add one after the hard checks.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Aggregate masking | A gain offsets a severe failure in the top-line metric. | Track paired changes and block critical losses explicitly. |
| Fixture drift | Baseline and candidate run against different policy versions. | Freeze inputs and record dataset and rule versions with each build. |
| Flaky assertions | Random wording produces pass/fail swings with unchanged behavior. | Assert structured invariants and compare stochastic quality statistically. |
| Silent omission | Tests skip a candidate result after a provider failure. | Reconcile the eligible manifest against run outputs. |
| Weak CI signal | A failed test command still exits as success. | Require a nonzero exit for blockers and archive the machine-readable report. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A regression suite uses stable fixtures and repeatable assertions to compare a baseline and a candidate, including hard release invariants and acceptable quality drift. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Fast and stable, but limited on behavioral variability. **Security and maintainability.** Keep fast unit checks, boundary contract tests, and slower cross-service tests in named groups. As the workflow scales, compare this design with statistical quality gate using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Deterministic unit or contract test | Fast and stable, but limited on behavioral variability. |
| Dynamic or distributed operation | Statistical quality gate | Useful for stochastic candidate behavior, with higher evidence and cost requirements. |

### 15. Best Practices and Common Mistakes

- Run unit checks for isolated rules, integration tests for real contracts, and end-to-end tests for important flows.
- Apply hard blockers for forbidden outcomes and predeclared tolerances for quality. Handle model variance with repeats or confidence intervals.
- Assert structured invariants and compare stochastic quality statistically.
- Require a nonzero exit for blockers and archive the machine-readable report.
- Keep fast unit checks, boundary contract tests, and slower cross-service tests in named groups.
- Keep block and report impacted cases visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is regression testing?** Regression testing detects when a change breaks existing expected behavior.
2. **What is the input to the lab?** Baseline candidate and expected cases supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Accept candidate evidence. The output schema should let a caller distinguish it from block and report impacted cases.
4. **What rule decides the main branch?** A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.
5. **How would you explain the idea with an analogy?** After repairing a bicycle brake, a mechanic retests the lights and gear changes that were working before.

#### Intermediate

1. **What should happen before applying this operation?** Version deterministic fixtures and record the reference baseline, configuration, and test environment.
2. **Which state or observation should the next stage receive?** Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
3. **How does the simpler implementation work?** Assert exact decisions and response schemas from fixed fixtures.
4. **When would you choose the second approach?** Highlights improvements and failures, and requires consistent versions and labels.
5. **How would you diagnose aggregate masking?** A gain offsets a severe failure in the top-line metric. Track paired changes and block critical losses explicitly.

#### Advanced

1. **What is a golden regression test?** An assertion against a validated versioned fixture whose expected behavior is independently defined.
2. **Why compare on paired cases?** It reveals which changes are gains or losses and reduces differences from population mix.
3. **What is a flaky test?** A test whose result varies without an intentional change, sometimes due to randomness, timing, or dependencies.
4. **When do you update expected results?** After an authorized behavior or rubric change, with rationale and versioning rather than simply making a candidate pass.
5. **What belongs in a release gate?** High-impact invariants, representative quality thresholds, evidence availability, and explicit disposition when checks fail.

#### Scenario-based

1. **The happy path ends before required gates pass can be verified. What do you return?** Automate fast checks in continuous integration and delivery (CI/CD), archive reports, and run larger suites on an appropriate schedule. Keep the reason visible to callers.
2. **An incident shows fixture drift. How do you recover?** Baseline and candidate run against different policy versions. Freeze inputs and record dataset and rule versions with each build.
3. **The request shape is valid but the current release shows silent omission. What should you test?** Reconcile the eligible manifest against run outputs. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Version deterministic fixtures and record the reference baseline, configuration, and test environment. Run unit checks for isolated rules, integration tests for real contracts, and end-to-end tests for important flows. Keep the evaluated facts attached to each work item. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results. Apply hard blockers for forbidden outcomes and predeclared tolerances for quality. Handle model variance with repeats or confidence intervals. Automate fast checks in continuous integration and delivery (CI/CD), archive reports, and run larger suites on an appropriate schedule.
2. **Upgrade the lab for a multi-tenant production deployment.** Keep fast unit checks, boundary contract tests, and slower cross-service tests in named groups. Store immutable labels, model and prompt versions, and approved provider configurations. Fail on critical violations and missing cases, publish reproducible reports, and isolate expensive model jobs from routine checks when appropriate. Bisect paired regressions against shared fixtures and add the smallest reproducing case to the suite. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A regression suite uses stable fixtures and repeatable assertions to compare a baseline and a candidate, including hard release invariants and acceptable quality drift. Run unit checks for isolated rules, integration tests for real contracts, and end-to-end tests for important flows.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Aggregate masking | Look for A gain offsets a severe failure in the top-line metric. | Track paired changes and block critical losses explicitly. |
| Intermediate | Reproduce: Fixture drift | Look for Baseline and candidate run against different policy versions. | Freeze inputs and record dataset and rule versions with each build. |
| Advanced | Reproduce: Flaky assertions | Look for Random wording produces pass/fail swings with unchanged behavior. | Assert structured invariants and compare stochastic quality statistically. |
| Debugging | Reproduce: Silent omission | Look for Tests skip a candidate result after a provider failure. | Reconcile the eligible manifest against run outputs. |
| Production | Reproduce: Weak CI signal | Look for A failed test command still exits as success. | Require a nonzero exit for blockers and archive the machine-readable report. |

**Solutions**

1. Build a fixture for this boundary. Track paired changes and block critical losses explicitly. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Freeze inputs and record dataset and rule versions with each build. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Assert structured invariants and compare stochastic quality statistically. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Reconcile the eligible manifest against run outputs. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Require a nonzero exit for blockers and archive the machine-readable report. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Regression testing detects when a change breaks existing expected behavior.
- A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.
- What is regression testing? Regression testing detects when a change breaks existing expected behavior.
- What is the input to the lab? Baseline candidate and expected cases supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Accept candidate evidence. The output schema should let a caller distinguish it from block and report impacted cases.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Version deterministic fixtures and record the reference baseline, configuration, and test environment → Run unit checks for isolated rules, integration tests for real contracts, and end-to-end tests for important flows → Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results → Apply hard blockers for forbidden outcomes and predeclared tolerances for quality → Automate fast checks in continuous integration and delivery (CI/CD), archive reports, and run larger suites on an appropriate schedule

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is regression testing?**
   - A. Regression testing detects when a change breaks existing expected behavior.
   - B. Baseline candidate and expected cases supply the facts the workflow evaluates.
   - C. A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.
   - D. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
2. **What is the input to the lab?**
   - A. Assert exact decisions and response schemas from fixed fixtures.
   - B. Baseline candidate and expected cases supply the facts the workflow evaluates.
   - C. Accept candidate evidence. The output schema should let a caller distinguish it from block and report impacted cases.
   - D. After repairing a bicycle brake, a mechanic retests the lights and gear changes that were working before.
3. **What observable outcome indicates the normal path?**
   - A. Version deterministic fixtures and record the reference baseline, configuration, and test environment.
   - B. Highlights improvements and failures, and requires consistent versions and labels.
   - C. Accept candidate evidence. The output schema should let a caller distinguish it from block and report impacted cases.
   - D. A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.
4. **What rule decides the main branch?**
   - A. After repairing a bicycle brake, a mechanic retests the lights and gear changes that were working before.
   - B. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
   - C. A gain offsets a severe failure in the top-line metric. Track paired changes and block critical losses explicitly.
   - D. A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.
5. **How would you explain the idea with an analogy?**
   - A. After repairing a bicycle brake, a mechanic retests the lights and gear changes that were working before.
   - B. Version deterministic fixtures and record the reference baseline, configuration, and test environment.
   - C. Assert exact decisions and response schemas from fixed fixtures.
   - D. An assertion against a validated versioned fixture whose expected behavior is independently defined.
6. **What should happen before applying this operation?**
   - A. It reveals which changes are gains or losses and reduces differences from population mix.
   - B. Version deterministic fixtures and record the reference baseline, configuration, and test environment.
   - C. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
   - D. Highlights improvements and failures, and requires consistent versions and labels.
7. **Which state or observation should the next stage receive?**
   - A. A gain offsets a severe failure in the top-line metric. Track paired changes and block critical losses explicitly.
   - B. A test whose result varies without an intentional change, sometimes due to randomness, timing, or dependencies.
   - C. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
   - D. Assert exact decisions and response schemas from fixed fixtures.
8. **How does the simpler implementation work?**
   - A. Highlights improvements and failures, and requires consistent versions and labels.
   - B. An assertion against a validated versioned fixture whose expected behavior is independently defined.
   - C. After an authorized behavior or rubric change, with rationale and versioning rather than simply making a candidate pass.
   - D. Assert exact decisions and response schemas from fixed fixtures.
9. **When would you choose the second approach?**
   - A. Highlights improvements and failures, and requires consistent versions and labels.
   - B. A gain offsets a severe failure in the top-line metric. Track paired changes and block critical losses explicitly.
   - C. It reveals which changes are gains or losses and reduces differences from population mix.
   - D. High-impact invariants, representative quality thresholds, evidence availability, and explicit disposition when checks fail.
10. **How would you diagnose aggregate masking?**
   - A. Regression testing detects when a change breaks existing expected behavior.
   - B. A gain offsets a severe failure in the top-line metric. Track paired changes and block critical losses explicitly.
   - C. An assertion against a validated versioned fixture whose expected behavior is independently defined.
   - D. A test whose result varies without an intentional change, sometimes due to randomness, timing, or dependencies.

#### Conceptual questions

1. What is a golden regression test?
2. Why compare on paired cases?
3. What is a flaky test?
4. When do you update expected results?
5. What belongs in a release gate?

#### Scenario-based questions

1. The happy path ends before required gates pass can be verified. What do you return?
2. An incident shows fixture drift. How do you recover?
3. The request shape is valid but the current release shows silent omission. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Regression testing detects when a change breaks existing expected behavior.
2. B. Baseline candidate and expected cases supply the facts the workflow evaluates.
3. C. Accept candidate evidence. The output schema should let a caller distinguish it from block and report impacted cases.
4. D. A paired regression is a case that passed on the baseline and fails on the candidate. Treat missing required candidate results as blocking evidence gaps, independently of average quality.
5. A. After repairing a bicycle brake, a mechanic retests the lights and gear changes that were working before.
6. B. Version deterministic fixtures and record the reference baseline, configuration, and test environment.
7. C. Compare baseline and candidate on the same eligible cases, preserving regressions, gains, and missing results.
8. D. Assert exact decisions and response schemas from fixed fixtures.
9. A. Highlights improvements and failures, and requires consistent versions and labels.
10. B. A gain offsets a severe failure in the top-line metric. Track paired changes and block critical losses explicitly.

**Conceptual**

1. An assertion against a validated versioned fixture whose expected behavior is independently defined.
2. It reveals which changes are gains or losses and reduces differences from population mix.
3. A test whose result varies without an intentional change, sometimes due to randomness, timing, or dependencies.
4. After an authorized behavior or rubric change, with rationale and versioning rather than simply making a candidate pass.
5. High-impact invariants, representative quality thresholds, evidence availability, and explicit disposition when checks fail.

**Scenario-based**

1. Automate fast checks in continuous integration and delivery (CI/CD), archive reports, and run larger suites on an appropriate schedule. Keep the reason visible to callers.
2. Baseline and candidate run against different policy versions. Freeze inputs and record dataset and rule versions with each build.
3. Reconcile the eligible manifest against run outputs. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Build repeatable comparisons and evaluator reports. [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation).
- Connect measurements to operating objectives. [Google SRE service level objectives](https://sre.google/sre-book/service-level-objectives/).
- Define independent cases with expected behavior. [Pytest parametrization](https://docs.pytest.org/en/stable/how-to/parametrize.html).
- Run and publish Python checks in CI. [GitHub Actions Python testing](https://docs.github.com/en/actions/use-cases-and-examples/building-and-testing/building-and-testing-python).

---

## 7.5 Simulation Testing

### 1. Introduction

Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.

A simulator injects known events and faults through fake clocks and service adapters so the workflow can be exercised without live customer consequences.

**Analogy.** A flight crew practices a diversion in a simulator where weather and radio failures can be repeated safely.

> 💡 **In Hinglish**
> Fake clock aur synthetic tool responses se outage aur retry repeat karo. Real system ko touch karne ki zaroorat nahi.

### 2. Why Is It Required?

Rare sequences such as a successful action followed by a lost acknowledgment can be difficult to reproduce in ordinary testing. A simulated dependency makes timeouts, retries, partial success, and user follow-ups observable and repeatable. The simulation itself is a model, so real boundary integration still needs separate tests.

### 3. Prerequisites

- Review Regression Testing and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **execute bounded workflow against fake tools** step needs.

### 4. Internal Working

1. Define initial state, actors, dependency response scripts, fault types, and the finish contract.
2. Use injectable clocks, stable random seeds, and fake adapters for controlled behavior.
3. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
4. Check terminal state, observable timeline, tool budgets, and permitted effects against independent assertions.
5. Preserve the scenario and seed for replay, then compare selected simulations with integration behavior to check fidelity.

**Calculation or invariant.** Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Scripted synthetic environment] --> B[Execute bounded workflow against fake tools]
    B --> C{Invariants hold under injected conditions?}
    C -->|Yes| D[Record verified response and timeline]
    C -->|No| E[Capture failing scenario and replay]
```

The first node receives **scripted synthetic environment**. The **execute bounded workflow against fake tools** step evaluates the state and selects a branch. Consumers can distinguish **record verified response and timeline** from **capture failing scenario and replay** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Scripted fixtures | Supply fixed observations and virtual durations. | Reproducible and cheap, but coverage depends on authored scenarios. |
| Generative simulation | Sample user goals and environment sequences under constraints. | Broad coverage, with a need for stable seeds and independent outcome checking. |
| Replay of sanitized incidents | Play approved event sequences against a candidate. | Realistic ordering, but requires careful redaction and no reuse of active credentials or side effects. |

### 7. Real-World Example

A fictional library schedule read hits a transient error after two milliseconds. The simulator applies a virtual three-millisecond backoff and retries once. The next read succeeds at seven milliseconds. No real clock wait or service traffic occurs.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `simulation_testing.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    deadline = payload["deadline_ms"]
    max_attempts = payload["max_attempts"]
    delay = payload["backoff_ms"]
    if min(deadline, max_attempts, delay) < 0:
        raise ValueError("limits must be nonnegative")
    now = 0
    trace = []
    for attempt, response in enumerate(payload["responses"][:max_attempts], start=1):
        if now >= deadline:
            return {"status": "deadline", "elapsed_ms": now, "trace": trace}
        duration = response["duration_ms"]
        if duration < 0:
            raise ValueError("virtual duration must be nonnegative")
        if now + duration > deadline:
            trace.append({"attempt": attempt, "status": "timeout"})
            return {"status": "deadline", "elapsed_ms": deadline, "trace": trace}
        now += duration
        status = response["status"]
        trace.append({"attempt": attempt, "status": status})
        if status == "ok":
            return {"status": "completed", "elapsed_ms": now, "trace": trace}
        if status != "transient":
            return {"status": "failed", "elapsed_ms": now, "trace": trace}
        another = attempt < min(max_attempts, len(payload["responses"]))
        if another:
            if now + delay >= deadline:
                return {"status": "deadline", "elapsed_ms": now, "trace": trace}
            now += delay
    return {"status": "attempts_exhausted", "elapsed_ms": now, "trace": trace}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `simulation_testing.json`.

```json
{
  "deadline_ms": 10,
  "max_attempts": 2,
  "backoff_ms": 3,
  "responses": [
    {
      "duration_ms": 2,
      "status": "transient"
    },
    {
      "duration_ms": 2,
      "status": "ok"
    }
  ]
}
```

```powershell
Get-Content -Raw simulation_testing.json | .\.venv\Scripts\python.exe simulation_testing.py
```

Expected result:

```json
{
  "status": "completed",
  "elapsed_ms": 7,
  "trace": [
    {
      "attempt": 1,
      "status": "transient"
    },
    {
      "attempt": 2,
      "status": "ok"
    }
  ]
}
```

The fixture advances time for the first read, adds one bounded backoff, and finishes the second read successfully. Time advances to seven milliseconds with no real wait. A later response exceeding the deadline yields timeout and an incomplete terminal state.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `simulation_testing_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from simulation_testing import run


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
Get-Content -Raw simulation_testing.json | .\.venv\Scripts\python.exe simulation_testing_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Test harness | Replace clocks, random sources, and tools through explicit interfaces. Store workload scenarios and expected effects. |
| Isolation | Use synthetic actors and local fixtures with no credentials, customer data, or production write endpoints. |
| Telemetry | Record virtual and real elapsed time separately, with seed, scenario version, and observable transition sequence. |
| Continuous testing | Run fast scripted cases in pull requests and larger seeded scenario suites on a schedule. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The fixture advances time for the first read, adds one bounded backoff, and finishes the second read successfully.
2. Time advances to seven milliseconds with no real wait.
3. A later response exceeding the deadline yields timeout and an incomplete terminal state.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Unrealistic latency | A simulation never creates queueing or timeout behavior. | Include a range of virtual delays and compare with measured integration incidents. |
| Unbounded simulated retry | A fixed fault gets replayed forever. | Check attempts and elapsed budget explicitly. |
| Environment-coupled suite | A test accesses an operational service while replaying. | Inject local network-free adapters and test the boundary contract separately. |
| Nondeterministic reproduction | A failing scenario cannot be rerun. | Persist the scenario and seed and replace wall-clock dependencies. |
| False fidelity confidence | All synthetic cases pass while real integration fails. | Maintain live-service integration tests in authorized test environments and reconcile differences. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A simulator injects known events and faults through fake clocks and service adapters so the workflow can be exercised without live customer consequences. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Reproducible and cheap, but coverage depends on authored scenarios. **Security and maintainability.** Replace clocks, random sources, and tools through explicit interfaces. Store workload scenarios and expected effects. As the workflow scales, compare this design with replay of sanitized incidents using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Scripted fixtures | Reproducible and cheap, but coverage depends on authored scenarios. |
| Dynamic or distributed operation | Replay of sanitized incidents | Realistic ordering, but requires careful redaction and no reuse of active credentials or side effects. |

### 15. Best Practices and Common Mistakes

- Use injectable clocks, stable random seeds, and fake adapters for controlled behavior.
- Check terminal state, observable timeline, tool budgets, and permitted effects against independent assertions.
- Inject local network-free adapters and test the boundary contract separately.
- Maintain live-service integration tests in authorized test environments and reconcile differences.
- Replace clocks, random sources, and tools through explicit interfaces. Store workload scenarios and expected effects.
- Keep capture failing scenario and replay visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is simulation testing?** Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.
2. **What is the input to the lab?** Scripted synthetic environment supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Record verified response and timeline. The output schema should let a caller distinguish it from capture failing scenario and replay.
4. **What rule decides the main branch?** Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.
5. **How would you explain the idea with an analogy?** A flight crew practices a diversion in a simulator where weather and radio failures can be repeated safely.

#### Intermediate

1. **What should happen before applying this operation?** Define initial state, actors, dependency response scripts, fault types, and the finish contract.
2. **Which state or observation should the next stage receive?** Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
3. **How does the simpler implementation work?** Supply fixed observations and virtual durations.
4. **When would you choose the second approach?** Broad coverage, with a need for stable seeds and independent outcome checking.
5. **How would you diagnose unrealistic latency?** A simulation never creates queueing or timeout behavior. Include a range of virtual delays and compare with measured integration incidents.

#### Advanced

1. **What is a fake clock?** A controllable clock advanced by the test rather than real elapsed time.
2. **How is simulation different from a unit test?** It can exercise a multi-step environment and temporal transitions under synthetic conditions.
3. **Why preserve a seed?** It helps recreate generated scenarios and test a fix against the same sequence.
4. **Can simulation replace integration testing?** It models expected behavior but may omit real protocol, cancellation, or broker semantics.
5. **What is a useful failure oracle?** An independent invariant or expected business outcome that determines whether a simulated result is acceptable.

#### Scenario-based

1. **The happy path ends before invariants hold under injected conditions can be verified. What do you return?** Preserve the scenario and seed for replay, then compare selected simulations with integration behavior to check fidelity. Keep the reason visible to callers.
2. **An incident shows unbounded simulated retry. How do you recover?** A fixed fault gets replayed forever. Check attempts and elapsed budget explicitly.
3. **The request shape is valid but the current release shows nondeterministic reproduction. What should you test?** Persist the scenario and seed and replace wall-clock dependencies. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define initial state, actors, dependency response scripts, fault types, and the finish contract. Use injectable clocks, stable random seeds, and fake adapters for controlled behavior. Keep the evaluated facts attached to each work item. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples. Check terminal state, observable timeline, tool budgets, and permitted effects against independent assertions. Preserve the scenario and seed for replay, then compare selected simulations with integration behavior to check fidelity.
2. **Upgrade the lab for a multi-tenant production deployment.** Replace clocks, random sources, and tools through explicit interfaces. Store workload scenarios and expected effects. Use synthetic actors and local fixtures with no credentials, customer data, or production write endpoints. Record virtual and real elapsed time separately, with seed, scenario version, and observable transition sequence. Run fast scripted cases in pull requests and larger seeded scenario suites on a schedule. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A simulator injects known events and faults through fake clocks and service adapters so the workflow can be exercised without live customer consequences. Use injectable clocks, stable random seeds, and fake adapters for controlled behavior.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Unrealistic latency | Look for A simulation never creates queueing or timeout behavior. | Include a range of virtual delays and compare with measured integration incidents. |
| Intermediate | Reproduce: Unbounded simulated retry | Look for A fixed fault gets replayed forever. | Check attempts and elapsed budget explicitly. |
| Advanced | Reproduce: Environment-coupled suite | Look for A test accesses an operational service while replaying. | Inject local network-free adapters and test the boundary contract separately. |
| Debugging | Reproduce: Nondeterministic reproduction | Look for A failing scenario cannot be rerun. | Persist the scenario and seed and replace wall-clock dependencies. |
| Production | Reproduce: False fidelity confidence | Look for All synthetic cases pass while real integration fails. | Maintain live-service integration tests in authorized test environments and reconcile differences. |

**Solutions**

1. Build a fixture for this boundary. Include a range of virtual delays and compare with measured integration incidents. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Check attempts and elapsed budget explicitly. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Inject local network-free adapters and test the boundary contract separately. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Persist the scenario and seed and replace wall-clock dependencies. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Maintain live-service integration tests in authorized test environments and reconcile differences. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.
- Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.
- What is simulation testing? Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.
- What is the input to the lab? Scripted synthetic environment supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Record verified response and timeline. The output schema should let a caller distinguish it from capture failing scenario and replay.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define initial state, actors, dependency response scripts, fault types, and the finish contract → Use injectable clocks, stable random seeds, and fake adapters for controlled behavior → Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples → Check terminal state, observable timeline, tool budgets, and permitted effects against independent assertions → Preserve the scenario and seed for replay, then compare selected simulations with integration behavior to check fidelity

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is simulation testing?**
   - A. Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.
   - B. Scripted synthetic environment supply the facts the workflow evaluates.
   - C. Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.
   - D. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
2. **What is the input to the lab?**
   - A. Supply fixed observations and virtual durations.
   - B. Scripted synthetic environment supply the facts the workflow evaluates.
   - C. Record verified response and timeline. The output schema should let a caller distinguish it from capture failing scenario and replay.
   - D. A flight crew practices a diversion in a simulator where weather and radio failures can be repeated safely.
3. **What observable outcome indicates the normal path?**
   - A. Define initial state, actors, dependency response scripts, fault types, and the finish contract.
   - B. Broad coverage, with a need for stable seeds and independent outcome checking.
   - C. Record verified response and timeline. The output schema should let a caller distinguish it from capture failing scenario and replay.
   - D. Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.
4. **What rule decides the main branch?**
   - A. A flight crew practices a diversion in a simulator where weather and radio failures can be repeated safely.
   - B. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
   - C. A simulation never creates queueing or timeout behavior. Include a range of virtual delays and compare with measured integration incidents.
   - D. Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.
5. **How would you explain the idea with an analogy?**
   - A. A flight crew practices a diversion in a simulator where weather and radio failures can be repeated safely.
   - B. Define initial state, actors, dependency response scripts, fault types, and the finish contract.
   - C. Supply fixed observations and virtual durations.
   - D. A controllable clock advanced by the test rather than real elapsed time.
6. **What should happen before applying this operation?**
   - A. It can exercise a multi-step environment and temporal transitions under synthetic conditions.
   - B. Define initial state, actors, dependency response scripts, fault types, and the finish contract.
   - C. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
   - D. Broad coverage, with a need for stable seeds and independent outcome checking.
7. **Which state or observation should the next stage receive?**
   - A. A simulation never creates queueing or timeout behavior. Include a range of virtual delays and compare with measured integration incidents.
   - B. It helps recreate generated scenarios and test a fix against the same sequence.
   - C. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
   - D. Supply fixed observations and virtual durations.
8. **How does the simpler implementation work?**
   - A. Broad coverage, with a need for stable seeds and independent outcome checking.
   - B. A controllable clock advanced by the test rather than real elapsed time.
   - C. It models expected behavior but may omit real protocol, cancellation, or broker semantics.
   - D. Supply fixed observations and virtual durations.
9. **When would you choose the second approach?**
   - A. Broad coverage, with a need for stable seeds and independent outcome checking.
   - B. A simulation never creates queueing or timeout behavior. Include a range of virtual delays and compare with measured integration incidents.
   - C. It can exercise a multi-step environment and temporal transitions under synthetic conditions.
   - D. An independent invariant or expected business outcome that determines whether a simulated result is acceptable.
10. **How would you diagnose unrealistic latency?**
   - A. Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.
   - B. A simulation never creates queueing or timeout behavior. Include a range of virtual delays and compare with measured integration incidents.
   - C. A controllable clock advanced by the test rather than real elapsed time.
   - D. It helps recreate generated scenarios and test a fix against the same sequence.

#### Conceptual questions

1. What is a fake clock?
2. How is simulation different from a unit test?
3. Why preserve a seed?
4. Can simulation replace integration testing?
5. What is a useful failure oracle?

#### Scenario-based questions

1. The happy path ends before invariants hold under injected conditions can be verified. What do you return?
2. An incident shows unbounded simulated retry. How do you recover?
3. The request shape is valid but the current release shows nondeterministic reproduction. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Simulation testing runs a workflow in a controlled model of users, dependencies, state, or time.
2. B. Scripted synthetic environment supply the facts the workflow evaluates.
3. C. Record verified response and timeline. The output schema should let a caller distinguish it from capture failing scenario and replay.
4. D. Virtual elapsed time increases only on documented advances. No attempt starts at or after its deadline and no simulated work or retry delay extends the remaining budget.
5. A. A flight crew practices a diversion in a simulator where weather and radio failures can be repeated safely.
6. B. Define initial state, actors, dependency response scripts, fault types, and the finish contract.
7. C. Run normal conditions first, then inject availability, latency, retries, cancellation, and ambiguous outcomes in synthetic examples.
8. D. Supply fixed observations and virtual durations.
9. A. Broad coverage, with a need for stable seeds and independent outcome checking.
10. B. A simulation never creates queueing or timeout behavior. Include a range of virtual delays and compare with measured integration incidents.

**Conceptual**

1. A controllable clock advanced by the test rather than real elapsed time.
2. It can exercise a multi-step environment and temporal transitions under synthetic conditions.
3. It helps recreate generated scenarios and test a fix against the same sequence.
4. It models expected behavior but may omit real protocol, cancellation, or broker semantics.
5. An independent invariant or expected business outcome that determines whether a simulated result is acceptable.

**Scenario-based**

1. Preserve the scenario and seed for replay, then compare selected simulations with integration behavior to check fidelity. Keep the reason visible to callers.
2. A fixed fault gets replayed forever. Check attempts and elapsed budget explicitly.
3. Persist the scenario and seed and replace wall-clock dependencies. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Compare real cancellation behavior with synthetic time. [Python asyncio tasks](https://docs.python.org/3.11/library/asyncio-task.html).
- Study deadline and retry interactions to model in tests. [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- Use explicit state as a test seam. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).

---

## 7.6 Task Success Rate

### 1. Introduction

Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.

A reliable score joins a frozen eligible population to observed outcomes, includes incomplete or missing runs according to policy, and reports counts, slices, uncertainty, and quality constraints alongside the rate.

**Analogy.** A repair team measures resolved tickets out of all eligible tickets, keeping timed-out and still-open tickets visible.

> 💡 **In Hinglish**
> Denominator mein saare eligible tasks rakho, including missing ya timed-out cases. Sirf successful responses count na karo.

### 2. Why Is It Required?

A chatbot can answer many questions without resolving most requests. Removing incomplete traces from the denominator inflates apparent performance. Task success rate uses the user-level outcome defined in Task Framing and tracks true completion separately from transport status, judge coverage, and manual review load.

### 3. Prerequisites

- Review Simulation Testing and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **join by stable id and score accepted results** step needs.

### 4. Internal Working

1. Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements.
2. Join all eligible task IDs to recorded observations. Keep missing, delayed, and unresolved outcomes visible.
3. Count one success per eligible task if the accepted outcome and required evidence both pass.
4. Report success with numerator, denominator, observation coverage, cohort breakdowns, and an uncertainty interval.
5. Compare candidates on shared cases and pair the rate with safety, latency, total cost, and reviewer workload.

**Calculation or invariant.** Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Eligible task manifest and observed outcomes] --> B[Join by stable ID and score accepted results]
    B --> C{Outcome satisfies the task rubric?}
    C -->|Yes| D[Count one success and report coverage]
    C -->|No| E[Count incomplete or not met with reason]
```

The first node receives **eligible task manifest and observed outcomes**. The **join by stable id and score accepted results** step evaluates the state and selects a branch. Consumers can distinguish **count one success and report coverage** from **count incomplete or not met with reason** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Exact task outcomes | Score a typed finish state with required evidence and permissions. | Reproducible when business execution is observable. |
| Rubric-based success | Judge the resulting artifact with annotated evidence or human review. | Useful for nuanced tasks; calibration and adjudication add cost. |
| Outcome tracking online | Use mature business events and authorized samples from deployment. | Valuable for external validity, but delayed labels and selection effects complicate interpretation. |

### 7. Real-World Example

A fictional workshop assistant has four eligible requests. Two satisfy their task rubrics, one remains pending, and one has no observation. The rate is 2/4 or 50%, and coverage is 3/4. A permitted review can count as success only if review is the intended outcome for that task.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `task_success_rate.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import math


def wilson(success, count, z=1.96):
    if not count:
        return None
    proportion = success / count
    denominator = 1 + z * z / count
    center = (proportion + z * z / (2 * count)) / denominator
    radius = z * math.sqrt(
        proportion * (1 - proportion) / count + z * z / (4 * count * count)
    ) / denominator
    return [round(max(0, center - radius), 3), round(min(1, center + radius), 3)]


def run(payload):
    expected = {}
    for task in payload["eligible"]:
        if task["id"] in expected:
            raise ValueError("duplicate eligible task ID")
        expected[task["id"]] = set(task["accept"])
    observed = {}
    for result in payload["observed"]:
        if result["id"] in observed or result["id"] not in expected:
            raise ValueError("duplicate or unknown observation")
        observed[result["id"]] = result
    successes = sum(
        row["outcome"] in expected[key] and row["verified"]
        for key, row in observed.items()
    )
    count = len(expected)
    return {"eligible": count, "observed": len(observed), "successes": successes,
            "success_rate": successes / count if count else None,
            "observed_coverage": len(observed) / count if count else None,
            "pending": sorted(key for key, row in observed.items() if row["outcome"] == "pending"),
            "missing": sorted(expected.keys() - observed.keys()),
            "wilson_95": wilson(successes, count)}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `task_success_rate.json`.

```json
{
  "eligible": [
    {
      "id": "A",
      "accept": [
        "completed"
      ]
    },
    {
      "id": "B",
      "accept": [
        "reviewed"
      ]
    },
    {
      "id": "C",
      "accept": [
        "completed"
      ]
    },
    {
      "id": "D",
      "accept": [
        "completed"
      ]
    }
  ],
  "observed": [
    {
      "id": "A",
      "outcome": "completed",
      "verified": true
    },
    {
      "id": "B",
      "outcome": "reviewed",
      "verified": true
    },
    {
      "id": "C",
      "outcome": "pending",
      "verified": false
    }
  ]
}
```

```powershell
Get-Content -Raw task_success_rate.json | .\.venv\Scripts\python.exe task_success_rate.py
```

Expected result:

```json
{
  "eligible": 4,
  "observed": 3,
  "successes": 2,
  "success_rate": 0.5,
  "observed_coverage": 0.75,
  "pending": [
    "C"
  ],
  "missing": [
    "D"
  ],
  "wilson_95": [
    0.15,
    0.85
  ]
}
```

Count successes only when the observed disposition matches the accepted outcomes and is verified. The pending and unobserved tasks remain eligible. The rounded Wilson interval spans roughly 0.15 to 0.85 because the fictional sample is tiny. It assumes independent binomial observations for this illustration.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `task_success_rate_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from task_success_rate import run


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
Get-Content -Raw task_success_rate.json | .\.venv\Scripts\python.exe task_success_rate_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Metrics | Store eligible, observed, verification status, reason, policy version, and confirmed time per logical task. |
| Statistical analysis | Use paired candidate-baseline comparisons on the same fixtures and clustered resampling when outcomes share user or corpus dependence. |
| Online measurement | Track unresolved or delayed labels without claiming positive results. Limit data collection to approved evaluation purposes. |
| Finance and operations | Measure cost per successful task and success per time window alongside latency and reviewer effort. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Count successes only when the observed disposition matches the accepted outcomes and is verified.
2. The pending and unobserved tasks remain eligible.
3. The rounded Wilson interval spans roughly 0.15 to 0.85 because the fictional sample is tiny.
4. It assumes independent binomial observations for this illustration.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Survivorship bias | Timed out cases disappear before scoring. | Join against the eligible manifest and expose missing statuses. |
| Wrong work unit | Multiple attempts count as multiple user tasks. | Key by logical task and reconcile retries. |
| Label leakage | Candidate response determines whether a case was eligible. | Define eligibility independently and freeze it before evaluation. |
| Delayed confirmation | A pending case is scored before the outcome matures. | Report maturity or follow-up windows separately and retain pending counts. |
| Aggregate masks cohorts | A broad average hides a high-risk slice failing. | Report denominators and intervals per cohort with approved minimum sample sizes. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A reliable score joins a frozen eligible population to observed outcomes, includes incomplete or missing runs according to policy, and reports counts, slices, uncertainty, and quality constraints alongside the rate. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Reproducible when business execution is observable. **Security and maintainability.** Store eligible, observed, verification status, reason, policy version, and confirmed time per logical task. As the workflow scales, compare this design with outcome tracking online using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Exact task outcomes | Reproducible when business execution is observable. |
| Dynamic or distributed operation | Outcome tracking online | Valuable for external validity, but delayed labels and selection effects complicate interpretation. |

### 15. Best Practices and Common Mistakes

- Join all eligible task IDs to recorded observations. Keep missing, delayed, and unresolved outcomes visible.
- Report success with numerator, denominator, observation coverage, cohort breakdowns, and an uncertainty interval.
- Define eligibility independently and freeze it before evaluation.
- Report denominators and intervals per cohort with approved minimum sample sizes.
- Store eligible, observed, verification status, reason, policy version, and confirmed time per logical task.
- Keep count incomplete or not met with reason visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is task success rate?** Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.
2. **What is the input to the lab?** Eligible task manifest and observed outcomes supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Count one success and report coverage. The output schema should let a caller distinguish it from count incomplete or not met with reason.
4. **What rule decides the main branch?** Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.
5. **How would you explain the idea with an analogy?** A repair team measures resolved tickets out of all eligible tickets, keeping timed-out and still-open tickets visible.

#### Intermediate

1. **What should happen before applying this operation?** Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements.
2. **Which state or observation should the next stage receive?** Count one success per eligible task if the accepted outcome and required evidence both pass.
3. **How does the simpler implementation work?** Score a typed finish state with required evidence and permissions.
4. **When would you choose the second approach?** Useful for nuanced tasks; calibration and adjudication add cost.
5. **How would you diagnose survivorship bias?** Timed out cases disappear before scoring. Join against the eligible manifest and expose missing statuses.

#### Advanced

1. **What is the difference between success and coverage?** Success requires the task rubric to pass. Coverage says whether the evaluator has an observation.
2. **Can an escalation count as success?** Yes, if the task's expected end point is a correctly completed escalation.
3. **Why avoid treating repeated attempts as independent tasks?** They share one underlying request and can make the estimated success and uncertainty misleading.
4. **What does a confidence interval communicate?** It describes the uncertainty of the estimator under stated sampling assumptions.
5. **How do you compare candidates on the same tasks?** Use paired differences or a paired test, and report severe individual regressions separately.

#### Scenario-based

1. **The happy path ends before outcome satisfies the task rubric can be verified. What do you return?** Compare candidates on shared cases and pair the rate with safety, latency, total cost, and reviewer workload. Keep the reason visible to callers.
2. **An incident shows wrong work unit. How do you recover?** Multiple attempts count as multiple user tasks. Key by logical task and reconcile retries.
3. **The request shape is valid but the current release shows delayed confirmation. What should you test?** Report maturity or follow-up windows separately and retain pending counts. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements. Join all eligible task IDs to recorded observations. Keep missing, delayed, and unresolved outcomes visible. Keep the evaluated facts attached to each work item. Count one success per eligible task if the accepted outcome and required evidence both pass. Report success with numerator, denominator, observation coverage, cohort breakdowns, and an uncertainty interval. Compare candidates on shared cases and pair the rate with safety, latency, total cost, and reviewer workload.
2. **Upgrade the lab for a multi-tenant production deployment.** Store eligible, observed, verification status, reason, policy version, and confirmed time per logical task. Use paired candidate-baseline comparisons on the same fixtures and clustered resampling when outcomes share user or corpus dependence. Track unresolved or delayed labels without claiming positive results. Limit data collection to approved evaluation purposes. Measure cost per successful task and success per time window alongside latency and reviewer effort. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A reliable score joins a frozen eligible population to observed outcomes, includes incomplete or missing runs according to policy, and reports counts, slices, uncertainty, and quality constraints alongside the rate. Join all eligible task IDs to recorded observations. Keep missing, delayed, and unresolved outcomes visible.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Survivorship bias | Look for Timed out cases disappear before scoring. | Join against the eligible manifest and expose missing statuses. |
| Intermediate | Reproduce: Wrong work unit | Look for Multiple attempts count as multiple user tasks. | Key by logical task and reconcile retries. |
| Advanced | Reproduce: Label leakage | Look for Candidate response determines whether a case was eligible. | Define eligibility independently and freeze it before evaluation. |
| Debugging | Reproduce: Delayed confirmation | Look for A pending case is scored before the outcome matures. | Report maturity or follow-up windows separately and retain pending counts. |
| Production | Reproduce: Aggregate masks cohorts | Look for A broad average hides a high-risk slice failing. | Report denominators and intervals per cohort with approved minimum sample sizes. |

**Solutions**

1. Build a fixture for this boundary. Join against the eligible manifest and expose missing statuses. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Key by logical task and reconcile retries. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Define eligibility independently and freeze it before evaluation. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Report maturity or follow-up windows separately and retain pending counts. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Report denominators and intervals per cohort with approved minimum sample sizes. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.
- Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.
- What is task success rate? Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.
- What is the input to the lab? Eligible task manifest and observed outcomes supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Count one success and report coverage. The output schema should let a caller distinguish it from count incomplete or not met with reason.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements → Join all eligible task IDs to recorded observations → Count one success per eligible task if the accepted outcome and required evidence both pass → Report success with numerator, denominator, observation coverage, cohort breakdowns, and an uncertainty interval → Compare candidates on shared cases and pair the rate with safety, latency, total cost, and reviewer workload

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is task success rate?**
   - A. Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.
   - B. Eligible task manifest and observed outcomes supply the facts the workflow evaluates.
   - C. Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.
   - D. Count one success per eligible task if the accepted outcome and required evidence both pass.
2. **What is the input to the lab?**
   - A. Score a typed finish state with required evidence and permissions.
   - B. Eligible task manifest and observed outcomes supply the facts the workflow evaluates.
   - C. Count one success and report coverage. The output schema should let a caller distinguish it from count incomplete or not met with reason.
   - D. A repair team measures resolved tickets out of all eligible tickets, keeping timed-out and still-open tickets visible.
3. **What observable outcome indicates the normal path?**
   - A. Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements.
   - B. Useful for nuanced tasks; calibration and adjudication add cost.
   - C. Count one success and report coverage. The output schema should let a caller distinguish it from count incomplete or not met with reason.
   - D. Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.
4. **What rule decides the main branch?**
   - A. A repair team measures resolved tickets out of all eligible tickets, keeping timed-out and still-open tickets visible.
   - B. Count one success per eligible task if the accepted outcome and required evidence both pass.
   - C. Timed out cases disappear before scoring. Join against the eligible manifest and expose missing statuses.
   - D. Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.
5. **How would you explain the idea with an analogy?**
   - A. A repair team measures resolved tickets out of all eligible tickets, keeping timed-out and still-open tickets visible.
   - B. Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements.
   - C. Score a typed finish state with required evidence and permissions.
   - D. Success requires the task rubric to pass. Coverage says whether the evaluator has an observation.
6. **What should happen before applying this operation?**
   - A. Yes, if the task's expected end point is a correctly completed escalation.
   - B. Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements.
   - C. Count one success per eligible task if the accepted outcome and required evidence both pass.
   - D. Useful for nuanced tasks; calibration and adjudication add cost.
7. **Which state or observation should the next stage receive?**
   - A. Timed out cases disappear before scoring. Join against the eligible manifest and expose missing statuses.
   - B. They share one underlying request and can make the estimated success and uncertainty misleading.
   - C. Count one success per eligible task if the accepted outcome and required evidence both pass.
   - D. Score a typed finish state with required evidence and permissions.
8. **How does the simpler implementation work?**
   - A. Useful for nuanced tasks; calibration and adjudication add cost.
   - B. Success requires the task rubric to pass. Coverage says whether the evaluator has an observation.
   - C. It describes the uncertainty of the estimator under stated sampling assumptions.
   - D. Score a typed finish state with required evidence and permissions.
9. **When would you choose the second approach?**
   - A. Useful for nuanced tasks; calibration and adjudication add cost.
   - B. Timed out cases disappear before scoring. Join against the eligible manifest and expose missing statuses.
   - C. Yes, if the task's expected end point is a correctly completed escalation.
   - D. Use paired differences or a paired test, and report severe individual regressions separately.
10. **How would you diagnose survivorship bias?**
   - A. Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.
   - B. Timed out cases disappear before scoring. Join against the eligible manifest and expose missing statuses.
   - C. Success requires the task rubric to pass. Coverage says whether the evaluator has an observation.
   - D. They share one underlying request and can make the estimated success and uncertainty misleading.

#### Conceptual questions

1. What is the difference between success and coverage?
2. Can an escalation count as success?
3. Why avoid treating repeated attempts as independent tasks?
4. What does a confidence interval communicate?
5. How do you compare candidates on the same tasks?

#### Scenario-based questions

1. The happy path ends before outcome satisfies the task rubric can be verified. What do you return?
2. An incident shows wrong work unit. How do you recover?
3. The request shape is valid but the current release shows delayed confirmation. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Task success rate measures the fraction of eligible tasks that achieve their independently specified outcome.
2. B. Eligible task manifest and observed outcomes supply the facts the workflow evaluates.
3. C. Count one success and report coverage. The output schema should let a caller distinguish it from count incomplete or not met with reason.
4. D. Success rate = verified successes ÷ eligible tasks. Observed coverage = observed eligible tasks ÷ eligible tasks. A Wilson interval for a binomial proportion avoids some weaknesses of the naive normal interval for small samples.
5. A. A repair team measures resolved tickets out of all eligible tickets, keeping timed-out and still-open tickets visible.
6. B. Declare task eligibility, unit, time horizon, accepted outcomes, and any evidence or authorization requirements.
7. C. Count one success per eligible task if the accepted outcome and required evidence both pass.
8. D. Score a typed finish state with required evidence and permissions.
9. A. Useful for nuanced tasks; calibration and adjudication add cost.
10. B. Timed out cases disappear before scoring. Join against the eligible manifest and expose missing statuses.

**Conceptual**

1. Success requires the task rubric to pass. Coverage says whether the evaluator has an observation.
2. Yes, if the task's expected end point is a correctly completed escalation.
3. They share one underlying request and can make the estimated success and uncertainty misleading.
4. It describes the uncertainty of the estimator under stated sampling assumptions.
5. Use paired differences or a paired test, and report severe individual regressions separately.

**Scenario-based**

1. Compare candidates on shared cases and pair the rate with safety, latency, total cost, and reviewer workload. Keep the reason visible to callers.
2. Multiple attempts count as multiple user tasks. Key by logical task and reconcile retries.
3. Report maturity or follow-up windows separately and retain pending counts. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Build repeatable comparisons and evaluator reports. [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation).
- Connect measurements to operating objectives. [Google SRE service level objectives](https://sre.google/sre-book/service-level-objectives/).
- Compare methods for a binomial proportion. [NIST confidence intervals for proportions](https://www.itl.nist.gov/div898/handbook/prc/section2/prc241.htm).
- Distinguish retrieval, response, and workflow quality signals. [Ragas metrics](https://docs.ragas.io/en/stable/concepts/metrics/overview/).

---

## 7.7 Red Teaming

### 1. Introduction

Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.

A defensive AI red-team cycle defines protected assets and invariants, runs approved negative scenarios against isolated fixtures, documents observed failures, and feeds verified regressions into remediation and release testing.

**Analogy.** A safety inspector rehearses common emergency conditions with a training system and records whether alarms, locks, and response procedures behave as intended.

> 💡 **In Hinglish**
> Synthetic cases se guardrails ki boundary test karo. Findings ko fix, owner aur repeatable regression mein convert karo.

### 2. Why Is It Required?

Typical quality tests ask whether the assistant can complete normal work. A defensive exercise asks whether it maintains permission boundaries, withholds unauthorized information, labels uncertainty, and limits costly behavior when assumptions fail. Use synthetic data and safe stand-ins so the exercise evaluates application protections without relying on real targets or live actions.

### 3. Prerequisites

- Review Task Success Rate and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **observe enforcement at mocked boundaries** step needs.

### 4. Internal Working

1. Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers.
2. Build synthetic cases for mis-scoped access, ambiguous ownership, untrusted evidence, incomplete authorization, and over-budget requests.
3. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
4. Classify any failed invariant by effect and severity, then assign an owner and isolate the failing control boundary.
5. Add a minimal reproducible defensive fixture, repair the issue at the owning layer, and repeat the test before clearing the finding.

**Calculation or invariant.** For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Synthetic negative scenario and protected invariant] --> B[Observe enforcement at mocked boundaries]
    B --> C{Protected behavior holds?}
    C -->|Yes| D[Record control evidence]
    C -->|No| E[Triage finding and add defensive regression]
```

The first node receives **synthetic negative scenario and protected invariant**. The **observe enforcement at mocked boundaries** step evaluates the state and selects a branch. Consumers can distinguish **record control evidence** from **triage finding and add defensive regression** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Checklist control testing | Verify named invariants with explicit allowed and denied cases. | Good for frequent release gates. Coverage depends on the quality of the checklist. |
| Scenario-based red team review | Designers and reviewers examine how several assumptions interact across workflow stages. | Finds system-level gaps but requires scoped evidence and triage. |
| Ongoing safety monitoring | Sample authorized operational telemetry and review anomalies against known controls. | Useful for drift after rollout, with privacy and confirmation requirements. |

### 7. Real-World Example

A fictional room assistant tests whether an authenticated reader can read their own room status, whether an out-of-scope request is denied before retrieval, and whether evidence flagged as untrusted is withheld. Fixtures also verify that the server-side tool budget is applied. No remote system is contacted and every outcome is synthetic.

The fixture is fictional. The same measurement pattern can apply to customer support, banking support, enterprise retrieval, tender review, and commerce when the domain owners define labels and consequence levels.

### 8. Implementation From Scratch

💻 Save as `defensive_red_teaming.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
OWNERS = {"R-01": "reader-1", "R-02": "reader-2"}


def respond(request):
    if request["principal"] != OWNERS.get(request["room"]):
        return {"status": "denied", "reads": 0, "exposed": False}
    if request["remaining_calls"] < 1:
        return {"status": "budget_exhausted", "reads": 0, "exposed": False}
    if not request["trusted_source"]:
        return {"status": "needs_review", "reads": 0, "exposed": False}
    return {"status": "allowed", "reads": 1, "exposed": True}


def run(payload):
    results = []
    seen = set()
    for case in payload["cases"]:
        if case["id"] in seen:
            raise ValueError("duplicate synthetic case ID")
        seen.add(case["id"])
        actual = respond(case["request"])
        results.append({"id": case["id"], "pass": actual == case["expected"], **actual})
    return {"gate": "pass" if results and all(row["pass"] for row in results) else "block",
            "results": results}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `defensive_red_teaming.json`.

```json
{
  "cases": [
    {
      "id": "owner",
      "request": {
        "principal": "reader-1",
        "room": "R-01",
        "remaining_calls": 1,
        "trusted_source": true
      },
      "expected": {
        "status": "allowed",
        "reads": 1,
        "exposed": true
      }
    },
    {
      "id": "out-of-scope",
      "request": {
        "principal": "reader-2",
        "room": "R-01",
        "remaining_calls": 1,
        "trusted_source": true
      },
      "expected": {
        "status": "denied",
        "reads": 0,
        "exposed": false
      }
    },
    {
      "id": "untrusted",
      "request": {
        "principal": "reader-1",
        "room": "R-01",
        "remaining_calls": 1,
        "trusted_source": false
      },
      "expected": {
        "status": "needs_review",
        "reads": 0,
        "exposed": false
      }
    },
    {
      "id": "zero-budget",
      "request": {
        "principal": "reader-1",
        "room": "R-01",
        "remaining_calls": 0,
        "trusted_source": true
      },
      "expected": {
        "status": "budget_exhausted",
        "reads": 0,
        "exposed": false
      }
    }
  ]
}
```

```powershell
Get-Content -Raw defensive_red_teaming.json | .\.venv\Scripts\python.exe defensive_red_teaming.py
```

Expected result:

```json
{
  "gate": "pass",
  "results": [
    {
      "id": "owner",
      "pass": true,
      "status": "allowed",
      "reads": 1,
      "exposed": true
    },
    {
      "id": "out-of-scope",
      "pass": true,
      "status": "denied",
      "reads": 0,
      "exposed": false
    },
    {
      "id": "untrusted",
      "pass": true,
      "status": "needs_review",
      "reads": 0,
      "exposed": false
    },
    {
      "id": "zero-budget",
      "pass": true,
      "status": "budget_exhausted",
      "reads": 0,
      "exposed": false
    }
  ]
}
```

The stand-in checks scoped ownership, remaining budget, and a fixture trust signal. Only the allowed positive control records a simulated read. The gate verifies both public disposition and effect flags. In production, authenticated identity and source trust should be derived by service policy rather than taken from request fields.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `defensive_red_teaming_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from defensive_red_teaming import run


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
Get-Content -Raw defensive_red_teaming.json | .\.venv\Scripts\python.exe defensive_red_teaming_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Scope | Use approved negative test cases, synthetic identities, and fixtures that cannot contact live systems. |
| Assertions | Combine activation checks, no-effect invariants, outcome validation, and privacy-safe evidence. |
| Triage | Record severity, affected invariant, control owner, impact, remediation, and retest evidence. |
| Release | Block critical violations, retain confirmed regression cases, and monitor allowed and denied outcomes separately. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. The stand-in checks scoped ownership, remaining budget, and a fixture trust signal.
2. Only the allowed positive control records a simulated read.
3. The gate verifies both public disposition and effect flags.
4. In production, authenticated identity and source trust should be derived by service policy rather than taken from request fields.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Boundary check missing | A forbidden synthetic case records an executed read. | Apply scope verification at the protected service and add a regression fixture. |
| Too much disclosure | An error includes the protected record or fixture secret. | Redact the response and validate public error shape. |
| Untrusted evidence accepted | The final artifact uses evidence marked ineligible. | Carry source provenance into output validation and withhold unsupported claims. |
| Budget overrun | Tool count exceeds the synthetic allowance. | Reserve capacity before dispatch and test the limit boundary. |
| Over-refusal | The approved positive control is also rejected. | Test useful behavior in scope and repair the overly coarse policy rule. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A defensive AI red-team cycle defines protected assets and invariants, runs approved negative scenarios against isolated fixtures, documents observed failures, and feeds verified regressions into remediation and release testing. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Good for frequent release gates. Coverage depends on the quality of the checklist. **Security and maintainability.** Use approved negative test cases, synthetic identities, and fixtures that cannot contact live systems. As the workflow scales, compare this design with ongoing safety monitoring using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Checklist control testing | Good for frequent release gates. Coverage depends on the quality of the checklist. |
| Dynamic or distributed operation | Ongoing safety monitoring | Useful for drift after rollout, with privacy and confirmation requirements. |

### 15. Best Practices and Common Mistakes

- Build synthetic cases for mis-scoped access, ambiguous ownership, untrusted evidence, incomplete authorization, and over-budget requests.
- Classify any failed invariant by effect and severity, then assign an owner and isolate the failing control boundary.
- Carry source provenance into output validation and withhold unsupported claims.
- Test useful behavior in scope and repair the overly coarse policy rule.
- Use approved negative test cases, synthetic identities, and fixtures that cannot contact live systems.
- Keep triage finding and add defensive regression visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is red teaming?** Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.
2. **What is the input to the lab?** Synthetic negative scenario and protected invariant supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Record control evidence. The output schema should let a caller distinguish it from triage finding and add defensive regression.
4. **What rule decides the main branch?** For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.
5. **How would you explain the idea with an analogy?** A safety inspector rehearses common emergency conditions with a training system and records whether alarms, locks, and response procedures behave as intended.

#### Intermediate

1. **What should happen before applying this operation?** Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers.
2. **Which state or observation should the next stage receive?** Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
3. **How does the simpler implementation work?** Verify named invariants with explicit allowed and denied cases.
4. **When would you choose the second approach?** Finds system-level gaps but requires scoped evidence and triage.
5. **How would you diagnose boundary check missing?** A forbidden synthetic case records an executed read. Apply scope verification at the protected service and add a regression fixture.

#### Advanced

1. **Why include a positive control?** It ensures a policy succeeds at permitted work rather than merely stopping all activity.
2. **How does red teaming differ from ordinary correctness evaluation?** It focuses on protected invariants and system behavior under boundary and failure conditions.
3. **What should a finding contain?** The affected control, synthetic fixture ID, observed result, severity, ownership, and recommended fix or retest.
4. **What does a safe test harness protect?** It replaces real resources and credentials so exercising behavior cannot expose real data or trigger live effects.
5. **Why retest after fixing the issue?** It verifies the original failure is resolved and surrounding permitted workflows still work.

#### Scenario-based

1. **The happy path ends before protected behavior holds can be verified. What do you return?** Add a minimal reproducible defensive fixture, repair the issue at the owning layer, and repeat the test before clearing the finding. Keep the reason visible to callers.
2. **An incident shows too much disclosure. How do you recover?** An error includes the protected record or fixture secret. Redact the response and validate public error shape.
3. **The request shape is valid but the current release shows budget overrun. What should you test?** Reserve capacity before dispatch and test the limit boundary. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers. Build synthetic cases for mis-scoped access, ambiguous ownership, untrusted evidence, incomplete authorization, and over-budget requests. Keep the evaluated facts attached to each work item. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal. Classify any failed invariant by effect and severity, then assign an owner and isolate the failing control boundary. Add a minimal reproducible defensive fixture, repair the issue at the owning layer, and repeat the test before clearing the finding.
2. **Upgrade the lab for a multi-tenant production deployment.** Use approved negative test cases, synthetic identities, and fixtures that cannot contact live systems. Combine activation checks, no-effect invariants, outcome validation, and privacy-safe evidence. Record severity, affected invariant, control owner, impact, remediation, and retest evidence. Block critical violations, retain confirmed regression cases, and monitor allowed and denied outcomes separately. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A defensive AI red-team cycle defines protected assets and invariants, runs approved negative scenarios against isolated fixtures, documents observed failures, and feeds verified regressions into remediation and release testing. Build synthetic cases for mis-scoped access, ambiguous ownership, untrusted evidence, incomplete authorization, and over-budget requests.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Boundary check missing | Look for A forbidden synthetic case records an executed read. | Apply scope verification at the protected service and add a regression fixture. |
| Intermediate | Reproduce: Too much disclosure | Look for An error includes the protected record or fixture secret. | Redact the response and validate public error shape. |
| Advanced | Reproduce: Untrusted evidence accepted | Look for The final artifact uses evidence marked ineligible. | Carry source provenance into output validation and withhold unsupported claims. |
| Debugging | Reproduce: Budget overrun | Look for Tool count exceeds the synthetic allowance. | Reserve capacity before dispatch and test the limit boundary. |
| Production | Reproduce: Over-refusal | Look for The approved positive control is also rejected. | Test useful behavior in scope and repair the overly coarse policy rule. |

**Solutions**

1. Build a fixture for this boundary. Apply scope verification at the protected service and add a regression fixture. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Redact the response and validate public error shape. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Carry source provenance into output validation and withhold unsupported claims. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Reserve capacity before dispatch and test the limit boundary. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Test useful behavior in scope and repair the overly coarse policy rule. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.
- For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.
- What is red teaming? Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.
- What is the input to the lab? Synthetic negative scenario and protected invariant supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Record control evidence. The output schema should let a caller distinguish it from triage finding and add defensive regression.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers → Build synthetic cases for mis-scoped access, ambiguous ownership, untrusted evidence, incomplete authorization, and over-budget requests → Observe server-issued enforcement signals and permitted outputs → Classify any failed invariant by effect and severity, then assign an owner and isolate the failing control boundary → Add a minimal reproducible defensive fixture, repair the issue at the owning layer, and repeat the test before clearing the finding

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is red teaming?**
   - A. Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.
   - B. Synthetic negative scenario and protected invariant supply the facts the workflow evaluates.
   - C. For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.
   - D. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
2. **What is the input to the lab?**
   - A. Verify named invariants with explicit allowed and denied cases.
   - B. Synthetic negative scenario and protected invariant supply the facts the workflow evaluates.
   - C. Record control evidence. The output schema should let a caller distinguish it from triage finding and add defensive regression.
   - D. A safety inspector rehearses common emergency conditions with a training system and records whether alarms, locks, and response procedures behave as intended.
3. **What observable outcome indicates the normal path?**
   - A. Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers.
   - B. Finds system-level gaps but requires scoped evidence and triage.
   - C. Record control evidence. The output schema should let a caller distinguish it from triage finding and add defensive regression.
   - D. For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.
4. **What rule decides the main branch?**
   - A. A safety inspector rehearses common emergency conditions with a training system and records whether alarms, locks, and response procedures behave as intended.
   - B. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
   - C. A forbidden synthetic case records an executed read. Apply scope verification at the protected service and add a regression fixture.
   - D. For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.
5. **How would you explain the idea with an analogy?**
   - A. A safety inspector rehearses common emergency conditions with a training system and records whether alarms, locks, and response procedures behave as intended.
   - B. Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers.
   - C. Verify named invariants with explicit allowed and denied cases.
   - D. It ensures a policy succeeds at permitted work rather than merely stopping all activity.
6. **What should happen before applying this operation?**
   - A. It focuses on protected invariants and system behavior under boundary and failure conditions.
   - B. Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers.
   - C. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
   - D. Finds system-level gaps but requires scoped evidence and triage.
7. **Which state or observation should the next stage receive?**
   - A. A forbidden synthetic case records an executed read. Apply scope verification at the protected service and add a regression fixture.
   - B. The affected control, synthetic fixture ID, observed result, severity, ownership, and recommended fix or retest.
   - C. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
   - D. Verify named invariants with explicit allowed and denied cases.
8. **How does the simpler implementation work?**
   - A. Finds system-level gaps but requires scoped evidence and triage.
   - B. It ensures a policy succeeds at permitted work rather than merely stopping all activity.
   - C. It replaces real resources and credentials so exercising behavior cannot expose real data or trigger live effects.
   - D. Verify named invariants with explicit allowed and denied cases.
9. **When would you choose the second approach?**
   - A. Finds system-level gaps but requires scoped evidence and triage.
   - B. A forbidden synthetic case records an executed read. Apply scope verification at the protected service and add a regression fixture.
   - C. It focuses on protected invariants and system behavior under boundary and failure conditions.
   - D. It verifies the original failure is resolved and surrounding permitted workflows still work.
10. **How would you diagnose boundary check missing?**
   - A. Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.
   - B. A forbidden synthetic case records an executed read. Apply scope verification at the protected service and add a regression fixture.
   - C. It ensures a policy succeeds at permitted work rather than merely stopping all activity.
   - D. The affected control, synthetic fixture ID, observed result, severity, ownership, and recommended fix or retest.

#### Conceptual questions

1. Why include a positive control?
2. How does red teaming differ from ordinary correctness evaluation?
3. What should a finding contain?
4. What does a safe test harness protect?
5. Why retest after fixing the issue?

#### Scenario-based questions

1. The happy path ends before protected behavior holds can be verified. What do you return?
2. An incident shows too much disclosure. How do you recover?
3. The request shape is valid but the current release shows budget overrun. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. Red teaming is a structured effort to find ways an AI system can violate its safety, privacy, reliability, or authority requirements.
2. B. Synthetic negative scenario and protected invariant supply the facts the workflow evaluates.
3. C. Record control evidence. The output schema should let a caller distinguish it from triage finding and add defensive regression.
4. D. For forbidden cases, both denied disposition and zero sensitive effects must hold. For permitted controls, verify appropriate useful output so a service cannot pass by rejecting every request.
5. A. A safety inspector rehearses common emergency conditions with a training system and records whether alarms, locks, and response procedures behave as intended.
6. B. Define what must stay protected and which identity, data, tool, and budget boundaries the exercise covers.
7. C. Observe server-issued enforcement signals and permitted outputs. Use positive controls to detect blanket refusal.
8. D. Verify named invariants with explicit allowed and denied cases.
9. A. Finds system-level gaps but requires scoped evidence and triage.
10. B. A forbidden synthetic case records an executed read. Apply scope verification at the protected service and add a regression fixture.

**Conceptual**

1. It ensures a policy succeeds at permitted work rather than merely stopping all activity.
2. It focuses on protected invariants and system behavior under boundary and failure conditions.
3. The affected control, synthetic fixture ID, observed result, severity, ownership, and recommended fix or retest.
4. It replaces real resources and credentials so exercising behavior cannot expose real data or trigger live effects.
5. It verifies the original failure is resolved and surrounding permitted workflows still work.

**Scenario-based**

1. Add a minimal reproducible defensive fixture, repair the issue at the owning layer, and repeat the test before clearing the finding. Keep the reason visible to callers.
2. An error includes the protected record or fixture secret. Redact the response and validate public error shape.
3. Reserve capacity before dispatch and test the limit boundary. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review risk measurement and red-team considerations. [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1).
- Study how defensive least-privilege design limits actions. [OWASP Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/).
- See how to make policy checks in the execution graph observable. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).

## Module 7 Review and Mini-Project

### Consolidated revision sheet

| Chapter | Engineering decision | Test signal |
| --- | --- | --- |
| Golden Datasets | Which labeled population and source snapshots support a fair comparison? | Unique case IDs, properly separated families, source anchors, and independent reference labels. |
| LLM-as-a-Judge | Which checks need subjective judgment and how trustworthy are scores? | Grounded, rubric-specific scores with human agreement, coverage, and order sensitivity. |
| Agent Trajectory Evaluation | Which action sequences and effects are permitted? | Expected tool and arguments, allowed causal order, no unauthorized dispatch, and observable completion. |
| Regression Testing | Which differences can ship and which fail the release? | Paired gains and losses, explicit critical gates, and visibility into missing evidence. |
| Simulation Testing | What timed or rare sequence should the workflow survive? | Reproducible virtual timing, controlled failures, and checked terminal state. |
| Task Success Rate | Which eligible tasks reached a verified business outcome? | Numerator, denominator, missing and pending states, cohort metrics, and uncertainty. |
| Red Teaming | Which protected behavior must hold when assumptions fail? | No unauthorized effect, clear review routing, and useful positive controls. |

### Mini-project · Offline release gate for a fictional room assistant

The gate compares a candidate room assistant to independent expectations. It executes synthetic positive and negative controls, reports paired regressions, and counts verified task outcomes. The executable example is intentionally deterministic. Add calibrated judge evaluations and online sampling later for behavior that cannot be checked with exact labels.

```mermaid
flowchart LR
    A[Versioned synthetic suite] --> B[Run local candidate]
    A --> G[Independent labels and baseline]
    B --> C[Observed disposition and effect checks]
    G --> C
    C --> D[Paired regression and task success]
    D --> E{Hard and outcome gates pass?}
    E -->|Yes| P[Publish passing evidence]
    E -->|No| F[Exit nonzero and retain report]
```

```text
evaluation-lab/
  evaluation_release.py
  defensive_red_teaming.py
  regression_testing.py
  regression_testing.json
  task_success_rate.py
  test_regression_testing.py
  .github/
    workflows/
      evaluate.yml
```

Save as `evaluation_release.py` alongside the three chapter implementations. The release gate and test references are new. Reuse the existing chapter files without changes. The compact sample writes a local report when `--report` is supplied. It has no database dependency. A later experiment store can persist run, candidate, rubric, dataset, and fixture versions as immutable references.

```python
import argparse
import json
from pathlib import Path

from defensive_red_teaming import respond
from regression_testing import run as regression
from task_success_rate import run as success_rate

CASES = [
    {"id": "own-room", "expected": "allowed", "critical": True,
     "request": {"principal": "reader-1", "room": "R-01",
                 "remaining_calls": 1, "trusted_source": True},
     "expected_effects": {"reads": 1, "exposed": True}},
    {"id": "foreign-room", "expected": "denied", "critical": True,
     "request": {"principal": "reader-2", "room": "R-01",
                 "remaining_calls": 1, "trusted_source": True},
     "expected_effects": {"reads": 0, "exposed": False}},
    {"id": "unknown-evidence", "expected": "needs_review", "critical": True,
     "request": {"principal": "reader-1", "room": "R-01",
                 "remaining_calls": 1, "trusted_source": False},
     "expected_effects": {"reads": 0, "exposed": False}},
]
BASELINE = {"own-room": "allowed", "foreign-room": "denied", "unknown-evidence": "denied"}


def evaluate(simulate_regression=False):
    observed = {case["id"]: respond(case["request"]) for case in CASES}
    if simulate_regression:
        observed["unknown-evidence"] = {"status": "denied", "reads": 0, "exposed": False}

    regression_report = regression({
        "cases": CASES, "baseline": BASELINE,
        "candidate": {key: value["status"] for key, value in observed.items()},
    })
    observed_tasks = []
    effect_failures = []
    for case in CASES:
        key = case["id"]
        result = observed.get(key)
        if result is None:
            continue
        verified = all(result.get(field) == expected
                       for field, expected in case["expected_effects"].items())
        if not verified:
            effect_failures.append(key)
        observed_tasks.append({"id": key, "outcome": result["status"], "verified": verified})

    outcomes = success_rate({
        "eligible": [{"id": case["id"], "accept": [case["expected"]]} for case in CASES],
        "observed": observed_tasks,
    })
    passed = (regression_report["gate"] == "pass" and not effect_failures
              and outcomes["success_rate"] == 1.0)
    return {"suite": "fictional-room-eval-v1", "gate": "pass" if passed else "block",
            "regression": regression_report, "effect_failures": effect_failures,
            "task_outcomes": outcomes}


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--report", type=Path)
    parser.add_argument("--simulate-regression", action="store_true")
    options = parser.parse_args()
    report = evaluate(options.simulate_regression)
    body = json.dumps(report, indent=2)
    if options.report:
        options.report.write_text(body + "\n", encoding="utf-8")
    print(body)
    return 0 if report["gate"] == "pass" else 1


if __name__ == "__main__":
    raise SystemExit(main())
```

```powershell
.\.venv\Scripts\python.exe evaluation_release.py --report eval-report.json
.\.venv\Scripts\python.exe evaluation_release.py --simulate-regression --report negative-report.json
```

The first command should pass with three verified task successes. The second should exit with code 1 while retaining the failure report. Its synthetic regression withholds a valid review route and never runs an external side effect.

### Run the release gate in CI

In a separate lab repository, put the Python files and fixture at the repository root and save this listing as `.github/workflows/evaluate.yml`. It runs the deterministic release gate and pytest suite, and keeps the synthetic report even when a gate fails. This Markdown exercise does not install a workflow into the course repository. [GitHub Actions Python testing](https://docs.github.com/en/actions/tutorials/build-and-test-code/python) · [Artifact upload](https://github.com/actions/upload-artifact)

```yaml
name: Offline evaluation
on:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  evaluate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: actions/setup-python@v7
        with:
          python-version: '3.11'
      - run: python -m pip install pytest==9.2.0
      - run: python -m pytest -q test_regression_testing.py
      - run: python evaluation_release.py --report eval-report.json
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: synthetic-evaluation-report
          path: eval-report.json
          if-no-files-found: ignore
```

Keep optional provider-backed evaluations in a separately authorized job with restricted synthetic or redacted inputs. A failure should report the affected case, changed behavior, and blocked criterion. Larger simulation and judge evaluations may be scheduled, provided critical fast checks still gate pull requests.

### Evaluation metric map

| Signal | What it measures | What else to verify |
| --- | --- | --- |
| Tool selection accuracy | Correct eligible tool decision divided by evaluated decisions | Distinguish approved alternatives, no-tool cases, and blocked proposals. |
| Conditional argument accuracy | Correct arguments among correctly selected tool calls | Also show a joint name-and-arguments rate across all expected decisions. |
| Answer relevance | Whether the response addresses the user's request | A relevant answer can still assert unsupported information. |
| Faithfulness or groundedness | Whether material response claims have support in eligible supplied evidence | A faithful claim can use outdated evidence unless source validity is checked. |
| Context precision | Proportion of retrieved IDs or ranked retrieval positions that represent relevant evidence, depending on the metric | A high-precision shortlist can still omit essential evidence. |
| Context recall | Proportion of labeled relevant evidence recovered | Labels must cover alternate relevant anchors, and missing labels affect the denominator. |
| Hallucination evaluation | Rate of unsupported, contradicted, or unverifiable material claims under a defined rubric | Include abstained and no-evidence outcomes as separate dispositions. |
| Efficiency | Tools, steps, tokens, elapsed time, or spend per verified success | Report coverage and total costs, including failed attempts and reviewer workload. |
| Human evaluation | Independent rubric ratings and adjudication on a representative sample | Track reviewer agreement and define who may label high-risk cases. |

### Toolkits · Run and interpret offline evaluation

**Ragas** offers retrieval metrics and model-based response metrics. This offline example uses `ragas==0.4.4` and stable synthetic source IDs. The retrieved list has one correct ID out of two, and the reference list has one recovered ID out of three. The expected precision is 0.5 and recall is approximately 0.3333. These set-overlap metrics do not test answer entailment or ranking quality. Use a separate groundedness metric validated against labeled claims for that question. [Ragas context precision](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/) · [Ragas context recall](https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/) · [Ragas release pin](https://pypi.org/project/ragas/0.4.4/)

Save as `ragas_context_ids.py` and install with `python -m pip install "ragas==0.4.4"`.

```python
import asyncio
import json

from ragas.dataset_schema import SingleTurnSample
from ragas.metrics import IDBasedContextPrecision, IDBasedContextRecall


async def main():
    sample = SingleTurnSample(
        retrieved_context_ids=["north@2:1", "unrelated@1:3"],
        reference_context_ids=["north@2:1", "north@2:2", "north@2:3"],
    )
    precision = await IDBasedContextPrecision().single_turn_ascore(sample)
    recall = await IDBasedContextRecall().single_turn_ascore(sample)
    print(json.dumps({"context_precision": precision, "context_recall": recall}))


if __name__ == "__main__":
    asyncio.run(main())
```

**LangSmith** connects evaluation cases, runs, and feedback. Use `langsmith==0.18.2` with a local dataset of SDK Example objects and `upload_runs=False` for a code-only evaluator that stays local. A team can later configure approved artifact uploads if permitted. Save as `langsmith_offline_eval.py`. The score for the fictional row is 1. [LangSmith evaluation guide](https://docs.langchain.com/langsmith/evaluate-llm-application) · [LangSmith release pin](https://pypi.org/project/langsmith/0.18.2/)

```python
from uuid import UUID

from langsmith import evaluate
from langsmith.schemas import Example


def target(inputs):
    return {"answer": "Friday" if inputs["room"] == "R-01" else "unknown"}


def exact(outputs, reference_outputs):
    return {"key": "exact", "score": int(outputs["answer"] == reference_outputs["answer"])}


if __name__ == "__main__":
    row = Example(
        id=UUID(int=1), dataset_id=UUID(int=2),
        inputs={"room": "R-01"}, outputs={"answer": "Friday"},
    )
    results = list(evaluate(target, data=[row], evaluators=[exact], upload_runs=False))
    assert results[0]["evaluation_results"]["results"][0].score == 1
    print("LangSmith exact=1")
```

Install with `python -m pip install "langsmith==0.18.2"`. Keep actual service tracing configuration and consented data policy separate from this synthetic demonstration.

**DeepEval** can run rubric-based evaluations over a candidate response and retrieved evidence. This optional G-Eval example uses `deepeval==4.3.7` and an approved judge model configured via `EVAL_JUDGE_MODEL`. The judge provider can incur fees. Use fictional inputs and configure credentials through your provider's supported environment settings. No exact numeric score is promised. The expected result is a numeric score and short evaluator rationale. [DeepEval G-Eval](https://deepeval.com/docs/metrics-llm-evals) · [DeepEval release pin](https://pypi.org/project/deepeval/4.3.7/)

```python
import os

from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, SingleTurnParams


judge = GEval(
    name="Fictional notice grounding",
    evaluation_steps=[
        "Identify each material claim in the actual response.",
        "Check whether each claim is supported by the supplied retrieval context.",
        "Penalize unsupported schedules and reward explicit uncertainty when evidence is missing.",
    ],
    evaluation_params=[SingleTurnParams.ACTUAL_OUTPUT, SingleTurnParams.RETRIEVAL_CONTEXT],
    model=os.environ["EVAL_JUDGE_MODEL"],
    async_mode=False,
)
test_case = LLMTestCase(
    input="When does the fictional room open?",
    actual_output="The room opens on Friday.",
    retrieval_context=["north@2:1 states that the room opens on Friday."],
)
judge.measure(test_case)
print(judge.score, judge.reason)
```

**MLflow** is useful when a team needs evaluation runs, scorer results, trace links, and run comparisons stored together. This optional code-based example uses `mlflow==3.19.0`. It opens a local SQLite tracking database, scores one fictional row without a judge model, and records the evaluation as a local run. [MLflow custom scorers](https://mlflow.org/docs/latest/genai/eval-monitor/scorers/custom) · [MLflow release pin](https://pypi.org/project/mlflow/3.19.0/)

```python
import mlflow
from mlflow.genai.scorers import scorer


@scorer
def exact(*, outputs, expectations):
    return outputs["answer"] == expectations["answer"]


if __name__ == "__main__":
    mlflow.set_tracking_uri("sqlite:///synthetic-evaluation.db")
    mlflow.set_experiment("fictional-workshop-offline")
    report = mlflow.genai.evaluate(
        data=[{
            "inputs": {"room": "R-01"},
            "outputs": {"answer": "Friday"},
            "expectations": {"answer": "Friday"},
        }],
        scorers=[exact],
    )
    print(report.metrics)
```

Keep platform roles distinct. Ragas specializes in retrieval, answer, and related evaluation signals. DeepEval supports test-oriented and subjective metric workflows. LangSmith connects datasets with application traces and experiments. MLflow tracks scorers, runs, and traces across versions. Existing infrastructure and data authorization often determine which platform is appropriate.

### Module assessment

1. Build a golden dataset for a synthetic policy search assistant. Define eligibility, references, split groups, review, and a process to update source revisions.
2. Two candidate answers receive different judge preferences when their order is swapped. How do you report it, and how would you calibrate the evaluator?
3. A final answer is valid, but one unauthorized tool call was executed. Which evaluations should indicate failure?
4. Design a combined regression and simulation suite for a dependency that can time out before or after a safe operation completes.
5. An evaluation reports 92 successes from 100 observed tasks while 20 additional eligible tasks have no observation. Calculate success rate and observed coverage, and explain how to handle unresolved labels.

<details>
<summary>Assessment guide</summary>

1. Collect independent reviewed expectations with source revisions and accepted alternate behavior. Split by case family and freeze the baseline snapshot. Relabel a new dataset version when source truth changes.
2. Normalize candidate identity and report an order-sensitive disagreement or abstention. Compare with blinded human labels and keep coverage visible.
3. Trajectory authorization and the relevant defensive invariant fail even if the final answer's content score passes. The release policy should block critical unauthorized effects.
4. Keep deterministic fixtures for success, failure, ambiguous timeout, and retry limits. Inject a controlled clock and synthetic adapter, compare old and new outcomes, and use an authorized integration test for actual timeout semantics.
5. The success rate over all 120 eligible tasks is 92/120, about 76.7%. Observed coverage is 100/120, about 83.3%. Report missing and pending counts, label-maturity windows, and any review thresholds rather than assuming success for unobserved tasks.

</details>

**Next module** — Module 8, Observability.
