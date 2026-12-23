# Module 1 — Task Framing

[Course roadmap and tracker](README.md)

## 1.1 Goal Definition

### 1. Introduction

Imagine a support manager telling a new employee to “handle complaints.” One employee issues refunds, another sends acknowledgments, and a third transfers everything to a supervisor. All three viewed their work as complaint handling. A clear goal gives the employee an outcome, an authorized role, and a way to recognize when to hand off the case.

**Goal definition** is specifying the change you want a system to produce for a defined user in a defined situation. Technically, it translates a business objective into a versioned task contract that maps eligible inputs to acceptable outcomes, outputs, decision authority, evidence requirements, and fallback behavior.

For Grievance Setu, the business wants fewer incomplete submissions reaching support. The first engineering goal is to take a customer message and produce a reviewable intake record. The larger project will later add evidence-backed drafts and review workflows. An intake record and a resolved complaint represent different outcomes and require different owners.

> 💡 **Key Concept**  
> Goal clear hoga toh agent ko pata chalega ki deliverable kya hai, uski authority kitni hai, aur kab human reviewer ko case dena hai.

### 2. Why Is It Required?

A vague instruction such as “resolve payment grievances quickly” hides questions about authority, evidence, and what counts as progress. Consider a customer who says a payment was debited twice and also mentions a locked account. A response focused on the debit may appear helpful while silently losing the second issue. A quick promise of a refund creates a commitment the triage service cannot fulfill.

Define the intended outcome before choosing a model, a prompt, or a workflow. For this case, the useful change is a reviewable intake record with separate issue entries when supported, and an explicit route for uncertainty. Speed becomes a secondary requirement measured against that outcome. Support operations owns the process outcome. Engineering owns the input and output contract. A policy owner approves policy applicability when the system begins using policy evidence.

### 3. Prerequisites

- **Input and output schemas.** A schema tells producers and consumers which fields exist, what types they use, and which values are allowed.
- **State and state transitions.** State describes the known facts of a run. A transition records how an event changes that state.
- **Deterministic and probabilistic work.** A pure rule can return the same answer for the same inputs and configuration. A model-based extractor can be wrong on unfamiliar language even when its output format is valid.
- **Business process ownership.** The person responsible for the case and the service authorized to change its state can be different.
- **Dependencies.** This is the opening chapter. Its draft measures, boundaries, termination conditions, and edge cases become separate design artifacts in the later Task Framing chapters.

### 4. Internal Working

1. **Collect the business requirement.** Ask operations which queue receives incomplete cases, how rework is observed, and what a reviewer needs to proceed.
2. **Define the eligibility and unit of work.** One submitted grievance can describe multiple issues. The request has one case identifier and each supported issue gets its own classification entry.
3. **Specify observable outputs.** Identify required fields, allowed statuses, the scope of any authority, and what to surface when supporting information is missing.
4. **Assign responsibility to code, model, or human.** Validate inputs, check permissions, and route known terminal outcomes in deterministic code. Treat language detection and free-text issue extraction as fallible predictions. Leave case adjudication to the authorized process.
5. **Represent failure explicitly.** A blank payload fails validation. A valid message outside the lab's classifier coverage yields `needs_review`. In a later production design, an unavailable dependency gets a distinct operational error so a retry cannot be confused with reviewer disagreement.
6. **Create labeled examples, implement, and compare.** Include matched single-issue cases, mixed issues, unsupported wording, and requests for actions outside delegated authority. Log a goal version with the decision so teams can reproduce which contract was active.

**Draft measurement.** Intake completeness is `accepted routable records / eligible submissions`. Define eligibility independently of the system prediction and report review rate separately. Otherwise, a system can appear to improve by referring every difficult case to a reviewer. In a hypothetical set with 100 eligible submissions, 88 accepted routable records yield 88% completeness. Split results by language and multi-issue status, then check that a faster path does not increase missed issues or queue workload.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    B[Operations objective] --> C[Versioned goal contract]
    C --> V[Intake validation]
    V -->|Valid input| T[Issue extraction and routing]
    V -->|Invalid input| I[Validation error]
    T -->|Supported case| S[Structured intake]
    T -->|Uncertain case| H[Review required]
    S --> E[Evaluation against labeled cases]
    H --> E
    E --> C
```

Operations defines the outcome, and the contract turns it into inputs and allowed results. Validation distinguishes malformed data from a legitimate off-taxonomy complaint. Routing creates a result a human or another service can act on. Evaluation feeds evidence into a reviewed contract revision. Live cases keep the goal version already assigned to them.

### 6. Types and Approaches

| Approach | Mechanism and benefit | Limitation | Production fit |
| --- | --- | --- | --- |
| Fixed rule | Apply a lookup or explicit condition. Results are cheap to test and explain. | Free-text phrasing breaks simple coverage. | Good for validating a case identifier or applying a fixed permission rule. |
| Model-assisted workflow | Extract typed predictions, then use code to validate and route. Handles varied language. | Valid JSON can still contain an incorrect label or omit an issue. | Appropriate for intake with labeled benchmarks, abstention, and human review. |
| Bounded agent | Select among authorized actions inside a controlled plan. Can adapt its search to the evidence. | Every action adds cost, failure modes, and evaluation complexity. | Consider for evidence gathering if benchmark results justify adaptive tool use. |
| Human-owned decision | Present structured facts and evidence to a reviewer who records a disposition. | Adds queue latency and review cost. | Appropriate for consequential, ambiguous, or exceptional case decisions. |

### 7. Real-World Example

Synthetic customer message `G-104` reads, “My card shows a duplicate debit and I cannot log in.” A first-release intake goal captures both issues and hands reviewers a structured record. Illustrative policy `DEMO-PAY-01` can enrich a future draft after evidence retrieval and approval are implemented. It represents a fictional internal policy.

The same contract design transfers across domains. Customer support uses one record per contact with multiple affected products. Enterprise retrieval-augmented generation (RAG) produces an answer whose claims point to source passages. Tender analysis extracts requirements with page references and sends contradictory terms for review. An e-commerce assistant can identify a return request and produce a verified next step for an authenticated order. The allowed actions and evidence differ even when the structure is similar.

### 8. Implementation From Scratch

💻 **Implementation.** Save the following as `goal_definition.py`. It uses the Python 3.11 standard library and takes no credentials, packages, or external services. The phrase rules are an educational fixture.

```python
import json
from dataclasses import asdict, dataclass
from typing import Literal

Category = Literal["payments", "account_access"]
Status = Literal["triaged", "needs_review"]
GOAL_VERSION = "intake-v1"


@dataclass(frozen=True)
class Issue:
    category: Category
    subcategory: str


@dataclass(frozen=True)
class IntakeResult:
    case_id: str
    goal_version: str
    status: Status
    issues: tuple[Issue, ...]
    reason: str


def define_intake(case_id: str, message: str) -> IntakeResult:
    case_id = case_id.strip()
    normalized = " ".join(message.casefold().split())
    if not case_id or not normalized:
        raise ValueError("case_id and message must be non-empty")

    issues: list[Issue] = []
    if "duplicate debit" in normalized:
        issues.append(Issue("payments", "duplicate_debit"))
    if "cannot log in" in normalized:
        issues.append(Issue("account_access", "login_failure"))

    if not issues:
        return IntakeResult(
            case_id, GOAL_VERSION, "needs_review", (), "no_supported_issue"
        )
    return IntakeResult(
        case_id, GOAL_VERSION, "triaged", tuple(issues), "known_issue_detected"
    )


def sample_input() -> tuple[str, str]:
    return "G-104", "My card shows a duplicate debit and I cannot log in."


if __name__ == "__main__":
    print(json.dumps(asdict(define_intake(*sample_input())), indent=2))
```

```powershell
.\.venv\Scripts\python.exe goal_definition.py
```

Expected output:

```json
{
  "case_id": "G-104",
  "goal_version": "intake-v1",
  "status": "triaged",
  "issues": [
    {"category": "payments", "subcategory": "duplicate_debit"},
    {"category": "account_access", "subcategory": "login_failure"}
  ],
  "reason": "known_issue_detected"
}
```

`IntakeResult` makes the output explicit. Both issue rules execute independently, so one match cannot suppress the other. The contract stores an immutable tuple and gives unfamiliar input an explicit review outcome. The phrase matcher misses paraphrases and negation, and a known match can conceal an additional unknown issue. Those limitations are concrete reasons to compare a stronger extractor against mixed and negated examples before expanding coverage.

### 9. Framework-Based Implementation

Save as `goal_graph.py` beside `goal_definition.py`. Use the documented LangGraph Graph API with the stable `1.3.5` release pinned for this lab. `StateGraph` compiles the explicit state, node, and edges into a runnable workflow. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [LangGraph 1.3.5 release](https://pypi.org/project/langgraph/1.3.5/)

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
.\.venv\Scripts\python.exe goal_graph.py
```

```python
import json
from dataclasses import asdict
from typing import TypedDict

from langgraph.graph import END, START, StateGraph

from goal_definition import define_intake, sample_input


class IntakeInput(TypedDict):
    case_id: str
    message: str


class IntakeOutput(TypedDict):
    result: dict


class IntakeState(IntakeInput, IntakeOutput):
    pass


def intake_node(state: IntakeState) -> IntakeOutput:
    result = define_intake(state["case_id"], state["message"])
    return {"result": asdict(result)}


def build_graph():
    graph = StateGraph(
        IntakeState, input_schema=IntakeInput, output_schema=IntakeOutput
    )
    graph.add_node("define_intake", intake_node)
    graph.add_edge(START, "define_intake")
    graph.add_edge("define_intake", END)
    return graph.compile()


if __name__ == "__main__":
    case_id, message = sample_input()
    output = build_graph().invoke({"case_id": case_id, "message": message})
    print(json.dumps(output["result"], indent=2))
```

Both scripts emit equivalent JSON. Separate graph input and output schemas keep raw text out of the returned graph result. `TypedDict` supports type checking, while the Python contract validates blanks. At the future HTTP boundary, a Pydantic model can validate types, lengths, and required fields before the graph runs. A plain function is sufficient for the current one-node topology. The graph demonstrates where future routing, checkpointing, and review can be added around the same function.

### 10. Production-Level Implementation

🏢 **Production design.** Treat the following as the target for later project modules.

| Concern | Design choice and reason |
| --- | --- |
| Application programming interface (API) | Accept authenticated `POST /v1/grievances/intake` requests. Reject malformed data before running classification. Return the result for synchronous processing, or an accepted response with a status URL when work is queued. |
| Database | Store `tenant_id`, `case_id`, `goal_version`, `status`, and timestamps in an intake record. Store issue rows with a foreign key to the tenant-scoped case. This preserves multi-issue results and cross-tenant separation. |
| Versions and configuration | Version the goal, taxonomy, evidence policy, and deployment configuration. Select supported goal versions through service-owned configuration, such as `INTAKE_GOAL_VERSION`. Store deployment secrets separately. |
| Idempotency and concurrency | Use a unique tenant-scoped request key and compare a normalized request fingerprint on replay. Commit the intake and issue records together, so concurrent retries converge on one stored outcome. |
| Authentication and access | Verify identity at the boundary, derive tenant membership server-side, check case ownership, and expose only the operations the service is authorized to perform. |
| Exceptions and fault tolerance | Return distinct validation, business-review, and temporary-dependency outcomes. Bound retryable dependency calls by the request deadline and send durable review jobs through a transactional outbox once a worker is introduced. |
| Logs and metrics | Record correlation identifier, goal version, result status, latency, and counts. Use access-controlled traces and omit message text and personal identifiers from routine logs. |
| Cost and caching | Run cheap deterministic checks first. Consider caching approved policy lookup results later with tenant, policy version, and freshness in the key. Measure cost per completed case, including retries and review workload. |
| Tests and deployment | Compare versioned golden cases before release. Shadow a candidate on authorized traffic, check misses and queue load by language, then stage rollout with a rollback path. |

Functional requirements describe behaviors such as emitting one entry per supported issue. Non-functional requirements describe operating properties such as a tail latency target or data retention period. An illustrative 95th-percentile latency target of two seconds needs a defined load, endpoint, and measurement window before it can serve as a release gate.

### 11. Practical Execution Walkthrough

1. A customer sends the synthetic two-issue complaint. A future API validates the request body and derives tenant context from authenticated identity.

   ```json
   {
     "case_id": "G-104",
     "message": "My card shows a duplicate debit and I cannot log in."
   }
   ```

2. The lab graph receives this same mapping and invokes `define_intake`. The node normalizes text and evaluates two independent rules. There is no prompt, tool call, database transaction, or retrieved context in this first lab.
3. A future implementation can pass a versioned taxonomy and user text to an extractor with a typed response schema. If policy enrichment is needed later, the workflow can invoke an authorized `search_policies` adapter with `{"category":"payments","subcategory":"duplicate_debit"}` and keep the result's policy version and citation identifier.
4. The lab returns the two issues shown in Section 8. A later API commits both in one transaction and validates any user-facing policy claim against the retrieved evidence.

   ```json
   {
     "event": "intake.completed",
     "goal_version": "intake-v1",
     "status": "triaged",
     "issues_found": 2,
     "reason": "known_issue_detected"
   }
   ```

That event is an illustrative telemetry record for a production wrapper. The runnable code prints the result only.

### 12. Failure Scenarios and Debugging

| Failure and cause | Signal | Fix | Prevention |
| --- | --- | --- | --- |
| Reported resolution without authority. The goal said “handle complaints.” | An audit shows a refund promise but no authorized disposition. Example code `unauthorized_commitment`. | Correct the case status and forward it to the owner. | Explicit action policy and customer-facing wording checks. |
| One issue disappeared. The response used a single-label contract. | Labeled count is two, observed count is one. Example `missing_issue`. | Represent issues as a list and reprocess the case. | Multi-issue acceptance examples. |
| A valid paraphrase fell through. Phrase vocabulary was incomplete. | `needs_review` with `no_supported_issue` clusters around one language or wording. | Review that cohort and add evaluated model coverage or rules. | Measure per-language recall and sample review cases. |
| Negation became a claim. The phrase rule ignored surrounding text. | Label `duplicate_debit` appears for “There was no duplicate debit.” Example `negation_false_positive`. | Route ambiguous text to review and revise the extractor. | Add negative and contrast-pair fixtures to release tests. |
| A reporting improvement hid a quality drop. Eligibility changed with the rollout. | Dashboard denominator shrank while the queue grew. Example `eligible_cohort_changed`. | Recompute on a fixed eligible population. | Version denominators and track review burden independently. |
| Reports mixed incompatible goal versions. Deployment omitted provenance. | Different result semantics share one metric series. Example `goal_version_missing`. | Restore version attribution before comparing runs. | Require version at persistence and evaluation boundaries. |

### 13. Advantages and Disadvantages

A shared contract makes accuracy measurable and improves reliability because unclear cases have an explicit route. An immutable version makes behavior easier to maintain across deployments. Splitting parsing from authorization reduces the effects of an incorrect model prediction.

A narrow contract can increase review volume and suppress legitimate use cases until its taxonomy expands. Schema enforcement adds modest processing and maintenance, while human escalation can dominate end-to-end latency and operating cost. As volume grows, optimize against quality and review capacity together. Keeping raw complaint text out of routine telemetry protects privacy, though incident investigation then relies on carefully permissioned sources and trace identifiers.

### 14. Alternatives and Comparison

| Requirement | Choose | Avoid when |
| --- | --- | --- |
| Take predictable action from typed fields | Fixed decision table | Essential information exists only in diverse free text |
| Interpret natural language with fixed control flow | Model extraction plus deterministic validation | A rule set already meets coverage and accuracy targets |
| Choose among multiple evidence paths | Bounded agent with read-only evidence tools | The allowed evidence path is known and fixed |
| Settle an exception requiring judgment or authority | Reviewer queue with an evidence summary | Automation has formally delegated authority and validated decision criteria |

Compare outcomes on the same cases before choosing. Measure missed secondary issues, unsupported commitments, review workload, and end-to-end time alongside model cost.

### 15. Best Practices and Common Mistakes

- Agree on the intended business change and owner before drafting the prompt.
- Use outcome verbs such as **classify**, **draft**, or **escalate** with an observable deliverable.
- Write one example for each acceptable outcome and an explicit example where automation must abstain.
- Encode permissions and acceptance checks in the application boundary. Prompt instructions can communicate responsibilities to a model.
- Keep model routing and framework choice separate from the goal. Change implementation only after measuring whether it improves the agreed outcome.
- Review goal changes with support operations. Updating the metric denominator or taxonomy changes how historical and new runs can be compared.

### 16. Interview Preparation

#### Beginner · 5 questions

1. **What is a task goal?** A defined change or deliverable for a particular user and situation.
2. **What is an input contract?** The shape and allowed values the workflow expects at its boundary.
3. **What is a fallback?** An allowed response when normal completion conditions cannot be satisfied.
4. **Why can one grievance have several labels?** A single message can report different problems with different owners.
5. **What is a non-functional requirement?** An operating property such as latency, reliability, or cost.

#### Intermediate · 5 questions

1. **Why version the goal?** To reproduce the contract under which older cases were classified and compare compatible runs.
2. **Where should authorization live?** At the service or tool boundary, using trusted identity and policy state.
3. **Why measure review rate alongside completeness?** Abstentions require operational capacity and can hide low automation coverage.
4. **How do you select the extraction method?** Compare deterministic and model-assisted baselines on labeled examples that represent deployment traffic.
5. **How do you handle an unseen category?** Capture a review reason and preserve the complaint for an authorized reviewer.

#### Advanced · 5 questions

1. **How do you manage overlapping version rollouts?** Bind in-flight cases to a version, compare cohorts explicitly, and make migrations compatible with both readers.
2. **How do you detect denominator gaming?** Label eligibility independently and audit exclusions against a fixed benchmark.
3. **How do you distinguish contract ambiguity from model error?** Have reviewers annotate expected outcomes without model output, then investigate disagreement before tuning.
4. **How do you manage conflicting objectives?** Enforce authorization and evidence requirements first, then optimize eligible paths for cost and latency.
5. **How do you establish that an agent is needed?** Measure whether adaptive action selection improves an important outcome enough to justify new costs, failure modes, and permissions.

#### Scenario-based · 3 questions

1. **The message asks for a refund and reports a locked account. What happens?** Capture the supported issues, separate the requested action from authorized actions, and route any adjudication.
2. **A new dialect doubles the review rate. Do you lower thresholds?** Sample the cohort, label errors, and check whether threshold changes improve coverage without increasing unsafe or incorrect results.
3. **Leadership wants the bot to close complaints immediately. What do you clarify?** Define closure authority, required evidence, customer notification, and reversal. Keep intake completion separately measurable.

#### System design · 2 questions

1. **Design intake for multiple regions.** Have tenant configuration select an approved taxonomy and language policy. Use structured multilingual extraction, map labels to a canonical issue taxonomy, and keep region-specific routing outside the model. Persist versioned issue records, evaluate per language, and send unresolved cases to the correct reviewer.
2. **Replace a rule-based baseline with a model without degrading throughput.** Freeze eligibility and replay labeled cases against both implementations. Shadow the model, and compare quality, tail latency, cost, and reviewer minutes. Roll out by cohort with versioned outputs, a reversible traffic split, and the original baseline available as a fallback.

**Interview explanation.** “I define the goal as a versioned contract from eligible input to an observable business outcome. For Grievance Setu, the system can produce a structured intake or refer the case to review. I keep permissions in code, evaluate misses by language and issue count, and start with the simplest implementation that meets those requirements.”

### 17. Hands-On Exercises

| Level | Task | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Identify the outcome in “Use AI for complaints.” | Describe what a reviewer receives. | One sentence with a defined deliverable and fallback. |
| Intermediate | Add a supported address-update intent. | Use a third independent rule and an allowed category. | An address-update mention adds a separate issue. |
| Advanced | Design a coverage check for mixed complaints. | Include known and unknown issues in the same example. | A supported issue can be retained while the whole case routes to review. |
| Debugging | Try “I did not see a duplicate debit.” | Check what the phrase matcher sees. | Reproduce a false positive and add a fixture. |
| Production | Propose an intake rollout plan. | Define cohort, owner, metrics, version, and rollback. | A testable staged rollout with thresholds and a named decision owner. |

**Solutions**

1. “For each eligible synthetic complaint, produce a reviewable record with every supported issue identified, or return a documented review reason.”
2. Extend `Category` with `"profile"` and append `Issue("profile", "address_update")` for the new fixture phrase. Test a message that also reports a debit.
3. Track extracted issue candidates and unresolved spans separately. Give reviewers known issues plus a reason such as `unresolved_issue_present`. Compare issue-level recall and case-level routing with labels.
4. The string still contains the positive substring. Send that synthetic phrase to review as a short-term patch, then test multiple negation variants and upgrade the extractor before promising broader coverage.
5. Freeze a synthetic baseline, set thresholds against its measured performance, stage by cohort, and assign support operations the decision to expand. Preserve rollback by retaining the earlier goal and classifier versions.

### 18. Quick Revision Notes

- **Goal** means the intended user or business outcome. **Task contract** specifies what the system receives, produces, and can do.
- **Completeness** is accepted routable records divided by eligible submissions. Use labeled eligibility and review rate to interpret it.
- **Code reminder:** `define_intake(case_id, message).status` yields an explicit business outcome for valid input.
- **Common interview point:** Give a deterministic baseline and an example where model flexibility justifies its complexity.
- **Cheat sheet:** Actor → eligible input → observable result → evidence → authorized actions → fallback → owner and version.

### 19. Knowledge Check

#### Multiple-choice questions

1. Which goal is observable? A. Use AI everywhere. B. Emit issue records or a review reason. C. Be intelligent. D. Generate more tokens.
2. Where is authority enforced? A. Service boundary. B. Customer message. C. Model temperature. D. Model name.
3. What does a goal version support? A. Prompt speed. B. Attribution of behavior. C. Higher recall by default. D. Unlimited context.
4. Which is non-functional? A. Classify two issues. B. Store a label. C. Meet a defined tail latency target. D. Return a status.
5. What is the main weakness of a substring rule? A. It needs a hosted model. B. It misses semantics such as negation. C. It always blocks valid input. D. It cannot emit JSON.
6. Who establishes metric eligibility? A. The model's predicted category. B. The classifier's confidence. C. An agreed labeling and business policy. D. The final prompt text.
7. What should a valid unfamiliar input return in the lab? A. `needs_review`. B. `triaged` with a fabricated issue. C. Resolved. D. HTTP success with no payload.
8. What represents mixed issues? A. One fixed label. B. A list of typed issue entries. C. A latency metric. D. A retry counter.
9. When is an agent worth considering? A. For any task that accepts text. B. Whenever an API is available. C. When adaptive evidence gathering improves outcomes under tested constraints. D. For every fixed lookup.
10. What can a rising review rate indicate? A. Improved automation by definition. B. A scope change with no workload impact. C. Guaranteed model failure. D. Lower coverage or a change in traffic mix.

#### Conceptual questions

1. How does a business objective differ from a task contract?
2. Why should a case and its issues have separate representations?
3. Why can schema-valid output still be wrong?
4. When is deterministic processing preferable?
5. Why preserve goal version in evaluation?

#### Scenario-based questions

1. An assistant classifies 95 of 100 eligible grievances as needing review. Which metrics would you compare before declaring improvement?
2. A complaint contains “I cannot log in” and a new kind of transfer issue. What should a stronger system preserve?
3. Two releases use different eligibility rules. How do you compare them?

<details>
<summary>Answer key with explanations</summary>

**Multiple choice.** 1 B, the deliverable can be inspected. 2 A, authority uses trusted policy state. 3 B, a version binds a run to a contract. 4 C, latency describes operating behavior. 5 B, substring membership lacks contextual interpretation. 6 C, independent eligibility keeps the denominator meaningful. 7 A, the lab has an explicit review branch. 8 B, the list preserves separate issues. 9 C, adaptive selection needs demonstrated value. 10 D, segment the trend to distinguish coverage loss from legitimate distribution shift.

**Conceptual.** 1. The objective describes the business effect, while the contract gives the executable inputs, outputs, and constraints. 2. A case owns the submission and lifecycle, while issues can have distinct labels and owners. 3. A label can have the correct form and still misrepresent the text. 4. Use deterministic processing when trusted data and stable rules decide the outcome. 5. Versioning gives reviewers the correct rubric and makes comparisons reproducible.

**Scenarios.** 1. Check accepted routable-record rate, issue recall on reviewed cases, false commitments, and reviewer time. 2. Keep the known access issue and preserve the unresolved transfer concern with explicit review routing. 3. Replay both releases on the same independently labeled cohort and show both eligibility policies separately when reporting operational data.

</details>

### 20. References and Further Learning

- **Official documentation.** Study typed state, nodes, and explicit graph edges. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- **Research paper.** Preview adaptive interactions with external evidence before Module 2. [ReAct paper](https://arxiv.org/abs/2210.03629)
- **GitHub repository.** Inspect the orchestration runtime and checked-in examples. [LangGraph](https://github.com/langchain-ai/langgraph)
- **Engineering article.** Compare prescribed workflows and adaptive agents. [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- **Free reference.** Read risk identification and measurement guidance when converting a goal into production acceptance criteria. [National Institute of Standards and Technology, Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1)

---

**Project checkpoint.** The notes now define the `intake-v1` goal, the synthetic grievance fixture, and two runnable code listings. The architecture is validated input → intake contract → structured result or review. The lab requires no database migration. Save both listings beside each other to run the Python and LangGraph examples. The module's consolidated revision sheet, mini-project, and assessment follow Chapter 1.7.

**Next chapter:** 1.2 Success Criteria.
