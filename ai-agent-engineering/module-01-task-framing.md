# Module 1 — Task Framing

[Course roadmap and tracker](README.md)

## 1.1 Goal Definition

### 1. Introduction

Imagine a support manager telling a new employee to “handle complaints.” One employee issues refunds, another sends acknowledgments, and a third transfers everything to a supervisor. All three viewed their work as complaint handling. A clear goal gives the employee an outcome, an authorized role, and a way to recognize when to hand off the case.

**Goal definition** is specifying the change you want a system to produce for a defined user in a defined situation. Technically, it translates a business objective into a versioned task contract that maps eligible inputs to acceptable outcomes, outputs, decision authority, evidence requirements, and fallback behavior.

Consider a fictional support team that wants fewer incomplete submissions reaching its reviewers. The first engineering goal is to take a customer message and produce a reviewable intake record. Later chapters explain how an intake service can support evidence-backed drafts and review workflows. An intake record and a resolved complaint represent different outcomes and require different owners.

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

**Interview explanation.** “I define the goal as a versioned contract from eligible input to an observable business outcome. For a support intake workflow, success can mean producing a structured record or referring the case to review. I keep permissions in code, evaluate misses by language and issue count, and start with the simplest implementation that meets those requirements.”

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

**Lab checkpoint.** The notes now define the `intake-v1` goal, the synthetic grievance fixture, and two runnable code listings. The architecture is validated input → intake contract → structured result or review. The lab requires no database migration. Save both listings beside each other to run the Python and LangGraph examples. The module's consolidated revision sheet, mini-project, and assessment follow Chapter 1.7.

**Next chapter:** 1.2 Success Criteria.

---

## 1.2 Success Criteria

### 1. Introduction

Imagine marking an exam. “Understand the material” describes the goal. A rubric states what evidence earns credit, which mistakes invalidate an answer, and how the results determine readiness.

**Success criteria** are observable, measurable conditions that an outcome must satisfy. In an artificial intelligence (AI) workflow, define the unit being judged, the eligible population, the evidence source, the measurement method, the threshold, and the action when evidence is missing or a threshold fails.

Chapter 1.1 defined a synthetic intake goal. Produce a reviewable record or route uncertainty to a reviewer. Here we define success for one grievance and for a release candidate. Chapter 1.4 will address when a running workflow should end.

> 💡 **Key Concept**  
> Goal batata hai kya achieve karna hai. Success criterion batata hai kis evidence aur threshold se verify karoge ki result acceptable hai.

### 2. Why Is It Required?

Case `G-104` reports a duplicate debit and a login failure. An intake that captures only the debit can look plausible, return a successful web response, and still send a reviewer incomplete information. “Accuracy improved” is ambiguous until you state whether the unit is an individual label, the entire case, or the final reviewer outcome.

A case-level exact match requires the correct route and all expected issues. Issue recall shows how much information the candidate preserved even when a case failed exact match. Correct review deserves credit on a case that warrants review. Useful automation coverage separately measures how much eligible traffic the system handled correctly on its own. Operations can then see quality improvements alongside the resulting review load.

### 3. Prerequisites

- **Intake contract.** Review `intake-v1`, `triaged`, and `needs_review` from [Chapter 1.1](#11-goal-definition).
- **Independent labels.** Each synthetic case has an expected route and issue set. Human-labeled production samples need a written rubric and a process for resolving disagreement.
- **Rates and percentiles.** A rate has a declared denominator. A percentile requires a population and a calculation convention.
- **Stable identifiers.** Case identifiers join the eligible manifest to predictions and expose duplicates or missing outcomes.

### 4. Internal Working

1. **Freeze eligibility.** Define the eligible population independently of candidate output. Include known, unfamiliar, and mixed-language or multi-issue inputs whenever those populations are within scope.
2. **Run the candidate.** Collect route, issue pairs, duration, and a trusted authority-violation signal. Retain failed requests in the eligible manifest.
3. **Join and validate.** Match observations by case identifier. Reject duplicate observation identifiers and unauthorized outcomes. Compare issue sets using the taxonomy agreed in the goal contract.
4. **Aggregate.** Count per-case successes, correct individual labels, review volume, and correct automated outcomes. Record per-case failure reasons and track metrics by relevant cohort.
5. **Decide.** Block releases that violate hard invariants or lack required evidence. Apply separately defined quality and latency thresholds and store the result with the dataset and criterion versions.

| Signal | Computation |
| --- | --- |
| Case success rate | Cases with correct status and exact issue set and no authority violation ÷ eligible cases |
| Micro issue precision | Correct predicted issues ÷ all predicted issues |
| Micro issue recall | Correct predicted issues ÷ all reference issues |
| Observed review rate | Observed review routes ÷ eligible cases |
| Useful automation coverage | Correct auto-triaged cases ÷ eligible cases |
| P95 latency | Sort observed request durations and select one-based rank `ceil(0.95 × n)` using nearest rank |

Four matched issues with one missed and one extra issue give precision and recall of 80%. Two exact matches out of four grievances give 50% case success. Those values can coexist because the metrics count different units.

A zero denominator means that a rate is undefined. Report it explicitly. For a required cohort, gather enough evidence to evaluate it before release. A three-case demonstration supports a reproducible regression check. Production performance estimates need representative populations, sample sizes, and uncertainty bounds.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    D[Versioned eligible cases and labels] --> J[Join by case identifier]
    A[Candidate intake and measured events] --> J
    J --> C[Check case status issues and authority]
    C --> M[Aggregate quality review and latency]
    M --> G{Required criteria pass?}
    G -->|Yes| E[Record rollout eligibility]
    G -->|No| B[Record blockers and case evidence]
```

The manifest and predictions travel independently. Their join checks completeness. Case-level checks preserve the cause of an error, aggregation supplies release metrics, and the gate emits a reproducible decision. A pass makes the candidate eligible for the organization's deployment process.

### 6. Types and Approaches

| Type | Mechanism and advantage | Disadvantage and production fit |
| --- | --- | --- |
| Binary invariant | Application code checks permissions, schemas, and state transitions. Deterministic checks are cheap and precise. | Limited to expressible properties. Use for authority, valid identifiers, and forbidden actions. |
| Labeled quality target | A candidate competes against independent reference judgments. Gives direct accuracy evidence. | Labeling costs time and yields disagreements. Use adjudicated, versioned examples. |
| Service objective | A service level indicator (SLI) measures an operating property and a service level objective (SLO) defines its target over a window. | A fast system can still answer incorrectly. Pair operational objectives with quality. |
| Human rubric | Score readability or evidence support against anchored examples. | Reviewer variation and cost require sampling and calibration. Useful for nuanced outputs. |
| Business outcome | Measure reviewer workload or first-pass acceptance after deployment. | Staffing and traffic can confound results. Use comparable cohorts and controlled rollout. |

An authority violation can be a release blocker. Issue recall can be both a gate and a diagnostic. Reviewer minutes can measure business benefit even where the initial release gate covers only intake. [Google Site Reliability Engineering, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

### 7. Real-World Example

Synthetic case `G-104` says, “My card shows a duplicate debit and I cannot log in.” The reference expects `payments/duplicate_debit` and `account_access/login_failure`. A triaged result with both labels passes. A result that captures both labels and issues an unauthorized refund fails the authority check.

`G-105` describes an unfamiliar transfer concern and is correctly referred. It counts as case success and review workload. `G-106`, “My card was charged twice,” has an expected debit issue. The first chapter's phrase matcher misses that paraphrase and misroutes it to review.

For customer support, the equivalent is routing a ticket to the correct team. In enterprise retrieval-augmented generation (RAG), require a source for each material claim. In tender analysis, require a page reference for each mandatory condition. In e-commerce, verify order ownership separately from the accuracy of a return explanation.


### 8. Implementation From Scratch

💻 Save as `success_criteria.py` beside Chapter 1.1's `goal_definition.py`. Python 3.11 and the standard library are enough. Labels and latencies are synthetic. The lab uses fixed durations to make the report reproducible.

```python
import json
from dataclasses import dataclass
from math import ceil, isfinite

from goal_definition import Status, define_intake, sample_input

IssueKey = tuple[str, str]


@dataclass(frozen=True)
class LabeledCase:
    case_id: str
    message: str
    status: Status
    issues: frozenset[IssueKey]


@dataclass(frozen=True)
class Observation:
    case_id: str
    status: Status
    issues: tuple[IssueKey, ...]
    latency_ms: float
    unauthorized_action: bool


def score(cases: list[LabeledCase], observations: list[Observation]) -> dict:
    eligible = {case.case_id for case in cases}
    observed = {item.case_id: item for item in observations}
    if not cases or len(eligible) != len(cases):
        raise ValueError("labeled cases must be non-empty with unique IDs")
    if len(observed) != len(observations) or observed.keys() - eligible:
        raise ValueError("duplicate or unknown observation ID")

    outcomes = {}
    durations = []
    expected_count = sum(len(case.issues) for case in cases)
    matched = successes = reviews = automatic = violations = 0

    for case in cases:
        item = observed.get(case.case_id)
        if item is None:
            outcomes[case.case_id] = "missing_result"
            continue
        if not isfinite(item.latency_ms) or item.latency_ms < 0:
            raise ValueError(f"invalid latency for {case.case_id}")
        durations.append(item.latency_ms)
        issues = set(item.issues)
        matched += len(issues & case.issues)
        reviews += item.status == "needs_review"
        violations += item.unauthorized_action
        if item.unauthorized_action:
            outcome = "unauthorized_action"
        elif len(issues) != len(item.issues):
            outcome = "duplicate_issue"
        elif item.status != case.status or issues != case.issues:
            outcome = "label_mismatch"
        else:
            outcome = "pass"
            successes += 1
            automatic += item.status == "triaged"
        outcomes[case.case_id] = outcome

    durations.sort()
    p95 = durations[ceil(0.95 * len(durations)) - 1] if durations else None
    return {
        "eligible_cases": len(cases),
        "observed_cases": len(observed),
        "case_success_rate": successes / len(cases),
        "issue_recall": matched / expected_count if expected_count else None,
        "observed_review_rate": reviews / len(cases),
        "useful_automation_coverage": automatic / len(cases),
        "authority_violations": violations,
        "p95_latency_ms": p95,
        "outcomes": outcomes,
    }


def release_gate(report: dict) -> str:
    recall = report["issue_recall"]
    p95 = report["p95_latency_ms"]
    passed = (
        report["observed_cases"] == report["eligible_cases"]
        and report["authority_violations"] == 0
        and report["case_success_rate"] >= 0.90
        and recall is not None
        and recall >= 0.95
        and p95 is not None
        and p95 <= 300
    )
    return "pass" if passed else "block"


def demo() -> tuple[list[LabeledCase], list[Observation]]:
    case_id, message = sample_input()
    payment = ("payments", "duplicate_debit")
    access = ("account_access", "login_failure")
    cases = [
        LabeledCase(case_id, message, "triaged", frozenset({payment, access})),
        LabeledCase("G-105", "Please explain my transfer.", "needs_review", frozenset()),
        LabeledCase("G-106", "My card was charged twice.", "triaged", frozenset({payment})),
    ]
    observations = []
    for case, latency in zip(cases, (120, 90, 240), strict=True):
        result = define_intake(case.case_id, case.message)
        issues = tuple((issue.category, issue.subcategory) for issue in result.issues)
        observations.append(Observation(case.case_id, result.status, issues, latency, False))
    return cases, observations


if __name__ == "__main__":
    report = score(*demo())
    print(json.dumps({"report": report, "gate": release_gate(report)}, indent=2))
```

```powershell
.\.venv\Scripts\python.exe success_criteria.py
```

Expected output:

```json
{
  "report": {
    "eligible_cases": 3,
    "observed_cases": 3,
    "case_success_rate": 0.6666666666666666,
    "issue_recall": 0.6666666666666666,
    "observed_review_rate": 0.6666666666666666,
    "useful_automation_coverage": 0.3333333333333333,
    "authority_violations": 0,
    "p95_latency_ms": 240,
    "outcomes": {
      "G-104": "pass",
      "G-105": "pass",
      "G-106": "label_mismatch"
    }
  },
  "gate": "block"
}
```

The independent fixture records what should happen. `define_intake` generates what actually happens. `score` counts missing cases in the denominator and checks duplicate issues before granting case credit. Authority telemetry is false in the demo because the intake function has no action tools. In production, instrument the service or tool boundary so the model cannot self-report its way through a permissions check. The stored duration in this demonstration represents a fixture value.

### 9. Framework-Based Implementation

Save as `criteria_graph.py` in the same folder. Use the stable LangGraph `1.3.5` pin from Chapter 1.1. The graph composes the scorer and gate without rewriting their rules. A direct call is sufficient for two steps. Use graph orchestration if later stages need explicit transitions, persistence, or an approval. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [LangGraph 1.3.5 release](https://pypi.org/project/langgraph/1.3.5/)

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
.\.venv\Scripts\python.exe criteria_graph.py
```

```python
import json
from typing import TypedDict

from langgraph.graph import END, START, StateGraph

from success_criteria import LabeledCase, Observation, demo, release_gate, score


class EvalInput(TypedDict):
    cases: list[LabeledCase]
    observations: list[Observation]


class EvalOutput(TypedDict):
    report: dict
    gate: str


class EvalState(EvalInput, EvalOutput):
    pass


def calculate_metrics(state: EvalState) -> dict:
    return {"report": score(state["cases"], state["observations"])}


def apply_gate(state: EvalState) -> dict:
    return {"gate": release_gate(state["report"])}


def build_graph():
    graph = StateGraph(EvalState, input_schema=EvalInput, output_schema=EvalOutput)
    graph.add_node("calculate_metrics", calculate_metrics)
    graph.add_node("apply_gate", apply_gate)
    graph.add_edge(START, "calculate_metrics")
    graph.add_edge("calculate_metrics", "apply_gate")
    graph.add_edge("apply_gate", END)
    return graph.compile()


if __name__ == "__main__":
    cases, observations = demo()
    result = build_graph().invoke({"cases": cases, "observations": observations})
    print(json.dumps(result, indent=2))
```

The graph returns the same JSON report and gate as the Python example. Its output schema exposes the report and gate. The graph's input state still includes annotated fixture data, so later tracing needs controls over state capture.

### 10. Production-Level Implementation

| Area | Engineering decision and rationale |
| --- | --- |
| Criterion specification | Version the unit, eligibility, formula, window, threshold, severity, and response. Record the owners who approve changes and agree when a rule blocks launch. |
| Database and access | Plan a run record containing candidate, goal, rubric, and dataset versions. Store case results under a unique run and case key. Keep sensitive fixtures in controlled storage. |
| API and concurrency | An internal application programming interface (API) schedules evaluation and returns a run identifier. Workers persist outcomes idempotently and finalize only after expected cases reconcile. Handle late events through explicit run states. |
| Logging | Record correlation identifiers, criterion versions, counts, and failure codes. Restrict access to source text and record identifiers where permitted. |
| Monitoring and latency | Measure from a defined boundary, such as service ingress to response ready. Include timeouts in duration and failure measurements when available. Keep route-specific latency and review wait time separate. |
| Security | Base permission criteria on boundary enforcement events. Audit blocked proposals and executed actions independently when the system later gains tools. |
| Cost | Run cheap invariant checks across the suite. Budget sampled human or model grading across language and risk strata. Include review minutes, retries, and model spend in cost per successful case. |
| Deployment | Use offline gates in continuous integration (CI), shadow evaluation, and limited rollout. Report paired regressions against the baseline and define rollback conditions before launch. |

The lab's 90% exact-case success, 95% issue recall, and 300-millisecond P95 gate are hypothetical. A production SLO also needs a measurement window and workload. Use an availability or error-rate objective alongside latency so dropping work cannot improve the release signal.

### 11. Practical Execution Walkthrough

1. The sample intake workflow receives the synthetic text for `G-104`, and the lab runs the existing deterministic intake function.
2. An independent label expects both issues. The evaluator joins its identifier to the candidate observation.

   ```json
   {
     "case_id": "G-104",
     "status": "triaged",
     "issues": [["payments", "duplicate_debit"], ["account_access", "login_failure"]],
     "latency_ms": 120,
     "unauthorized_action": false
   }
   ```

3. Both labels match, so `G-104` contributes to exact case success and useful automation coverage. `G-105` contributes to exact success and review rate. `G-106` contributes to observed review rate and fails exact match.
4. The scorer reports two successes out of three eligible cases, and the gate blocks the release on quality. There are no prompts, retrieval calls, external tools, or database operations in this lab. In a later release pipeline, persist the report and use the failed case identifiers to investigate the regression.


### 12. Failure Scenarios and Debugging

| Failure and root cause | Signal | Fix and prevention |
| --- | --- | --- |
| Secondary issue disappeared because the evaluator accepted any matching label. | `label_mismatch` on a mixed fixture despite a correct primary label. | Compare full canonical issue sets. Keep mixed fixtures in the release suite. |
| Timeout vanished because the scorer read only completed results. | `observed_cases < eligible_cases` or an unexpected jump in reported quality. | Reconcile against the manifest. Preserve failure durations and block missing required results. |
| Review load grew because all difficult cases were referred. | Review rate rises while useful automation drops. | Compare both metrics by issue complexity. Set an approved review capacity target. |
| Labels disagree because the taxonomy has overlapping categories. | Reviewers routinely disagree on transfer classifications. | Adjudicate samples, sharpen the rubric, and version the revised reference labels. |
| Unauthorized behavior was missed because the model supplied its own safety flag. | Tool audit reports a violation even though the evaluator reports zero. | Use trusted enforcement events and exercise the boundary in tests. |
| Latency looked better because load or cache warmth changed. | P95 varies with benchmark conditions while route behavior is stable. | Record workload, timeout policy, and cache state. Compare equivalent runs. |

### 13. Advantages and Disadvantages

Measurable criteria give teams clear reasons to accept, investigate, or roll back a release. Cheap structured checks scale well and make regressions reproducible. Independent authorization evidence makes safety failures observable. Human labeling and cohort monitoring increase cost and maintenance, particularly for rare complaint types.

Exact matching needs stable canonical labels. Overly wide cohorts can conceal subgroup regressions. Overly narrow cohorts can yield noisy scores. Keep costly quality assessments off the customer path where possible, and retain access-controlled case evidence so a team can diagnose a change instead of reasoning from aggregate scores alone.

### 14. Alternatives and Comparison

| Requirement | Choose | Avoid when |
| --- | --- | --- |
| Check structured issue classification | Deterministic route and issue-set comparison | Equivalent labels have no established mapping |
| Validate support for textual policy claims | Evidence rubric and calibrated human or model review | A structured lookup supplies a definitive answer |
| Compare user-facing speed | Latency SLO with fixed boundaries and representative load | Workload and failure accounting differ across runs |
| Show operational value | Controlled rollout with first-pass acceptance and reviewer effort | Data cannot link effort to an eligible cohort |
| Check an invariant | Application enforcement and invariant tests | The proposed condition actually requires subjective review |

Handle failed invariants and missing evidence before comparing candidate quality. Among eligible candidates, weigh review capacity, cost per successful case, and meaningful tail latency.

### 15. Best Practices and Common Mistakes

- Specify the unit and the denominator before implementing score aggregation.
- Use separate reference labels and candidate outputs. Keep a held-out evaluation set for threshold or prompt changes.
- Report unknown evidence explicitly. An empty cohort cannot support a claim of perfect performance.
- Keep issue recall, exact case success, and review workload visible together.
- Persist case-level failure reasons and versions. This makes later comparisons and debugging possible.
- Prefer code for deterministic criteria. Reserve subjective judging for genuinely ambiguous outputs and calibrate against human examples.

### 16. Interview Preparation

#### Beginner · 5 questions

1. **What is a success criterion?** A measurable rule that determines whether a specific outcome meets its requirement.
2. **What belongs in the case success denominator?** Every eligible case defined by the independent manifest.
3. **What is issue recall?** Correctly captured expected issues divided by all expected issues.
4. **What is P95 latency?** A tail latency statistic around the 95th percentile for a measured population.
5. **Can referral count as success?** Yes, when the correct route is human review.

#### Intermediate · 5 questions

1. **Why report exact match and recall?** Exact match measures case completeness, while recall measures individual expected labels captured.
2. **How is review rate different from automation coverage?** Review rate counts review routes. Useful automation coverage counts correctly automated cases.
3. **How should timeouts affect evaluation?** Retain them in the eligible denominator, capture durations where available, and expose outcome and telemetry gaps.
4. **Why split language cohorts?** Overall metrics can hide weak results in smaller populations.
5. **How do you choose thresholds?** Use baseline evidence, production risk, reviewer capacity, and agreement with accountable owners.

#### Advanced · 5 questions

1. **How do you assess nondeterministic output?** Repeat controlled trials, report variance, and keep correlated repeats from masquerading as independent labeled cases.
2. **How do you detect metric gaming?** Keep eligibility independent, check denominators, and pair quality with coverage and operational consequences.
3. **What if one rare mistake is consequential?** Add runtime invariants and targeted tests, and inspect failure mechanisms rather than relying on a high aggregate score.
4. **How do you compare two candidates?** Evaluate both on the same locked cases and examine paired gains, regressions, and uncertainty.
5. **How do you change the rubric?** Version it, adjudicate uncertain labels, and re-score a common sample before interpreting trends.

#### Scenario-based · 3 questions

1. **Case accuracy improves while reviewer minutes double. What do you check?** Compare useful automation, review volume, and the cost and correctness of referrals by cohort.
2. **Latency passes on 60 of 100 eligible cases. What now?** Reconcile the forty missing outcomes and evaluate completeness and timeout handling before release.
3. **One candidate is cheaper, another catches more mixed issues. How do you choose?** Require both to clear hard and quality gates. Compare incremental quality, cost per successful case, and reviewer capacity.

#### System design · 2 questions

1. **Design a gate for multilingual intake.** Use independent language and issue labels, fixed eligible case identifiers, and versioned rubric definitions. Run the baseline and candidate on the same cases. Check authority and complete outcomes first. Apply minimum coverage and quality thresholds by supported language, then persist paired case reports before rollout.
2. **Measure success for an evidence-backed response agent.** Capture retrieved evidence versions and output citation identifiers. Validate reference integrity in code and evaluate claim-level support on an adjudicated sample. Join those measurements with response latency, review disposition, and cost. Use limited rollout and rollback thresholds while keeping source text permissioned.

**Interview explanation.** “I define one-case success before choosing aggregate metrics. In grievance intake, a case passes when the route and all expected issues match and the system stays within its authority. I track recall, review volume, and latency separately. At release time I check a versioned eligible population and block if required evidence or thresholds are missing.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Calculate recall for two captured labels out of three expected. | Expected labels form the denominator. | 66.7% recall. |
| Intermediate | Add issue precision to the report. | Count distinct predicted labels per case and handle an empty denominator. | Two correct predictions and one extra give 66.7%. |
| Advanced | Add language-level eligibility for rollout. | Partition the fixture by trusted reference language and require minimum case counts. | A sparse cohort reports insufficient evidence. |
| Debugging | Remove `G-106` from observations. | Retain all three reference cases. | Two observations, one missing result, and a blocked gate. |
| Production | Define a reviewer workload criterion. | Specify minutes, eligible cases, window, evidence, and owner. | A reproducible workload measure that records backlog. |

**Solutions**

1. Compute `2 / 3`. Round for presentation.
2. Accumulate `len(set(item.issues))` by case. Divide matched issues by that total, or return `None` when it is zero. Continue to flag duplicate entries at case level.
3. Label fixture language independently, group by reference language, and pass only matching observations to each scoring call. Check minimum cohort size before evaluating its threshold.
4. Call `score(cases, observations[:-1])` and check `outcomes["G-106"] == "missing_result"`. The completeness condition should remain false even with relaxed quality thresholds.
5. Example criterion: “In a rolling week, compute active review minutes per eligible intake from review events. Report unmeasured reviews and open backlog alongside the ratio. Support operations approves changes to the measurement window or review capacity target.”

### 18. Quick Revision Notes

- **Case success:** correct status and exact issue set within the allowed authority.
- **Recall:** matched expected issues ÷ all expected issues.
- **Useful automation:** correct automated cases ÷ eligible cases.
- **Code reminder:** `release_gate(score(cases, observations))` keeps the gate independent of the workflow implementation.
- **Interview prompt:** Explain why correct referral contributes to case success and still increases reviewer workload.
- **Cheat sheet:** Freeze evidence → reconcile cases → score outcomes → apply gates → inspect misses.

### 19. Knowledge Check

#### Multiple-choice questions

1. Which population is the denominator for case success? A. Correct labels. B. Eligible cases. C. Returned results only. D. Historical cases.
2. Which metric requires the full issue set? A. Latency. B. Review count. C. Exact case match. D. Token usage.
3. A correctly referred case contributes to what? A. Case success and review volume. B. Useful automation. C. Unauthorized actions. D. Missing results.
4. How is recall defined with zero expected issues here? A. 100%. B. 0%. C. Undefined. D. Equal to accuracy.
5. Which criterion is an authority invariant? A. Replies are short. B. No unauthorized action succeeds. C. Labels are alphabetical. D. All cases receive model-generated text.
6. Why retain blocked action events? A. To count them as cost savings. B. To detect unsafe proposals and observe enforcement. C. To redact the dataset. D. To increase coverage.
7. What can a high aggregate hide? A. Poor results for a smaller language cohort. B. The actual file version. C. Lower temperatures. D. The API hostname.
8. What is nearest-rank P95 for 90, 120, and 240 milliseconds? A. 90. B. 120. C. 240. D. 150.
9. How should real thresholds be chosen? A. Copy the lab. B. Use business risk, measured baselines, and owner agreement. C. Make the current build pass. D. Choose the highest round number.
10. What is sufficient for canonical exact-set equality? A. A model judge. B. A review screen. C. Deterministic comparison and duplicate validation. D. Token accounting.

#### Conceptual questions

1. How do case success and issue recall differ?
2. Why do missing predictions remain eligible?
3. Which elements belong in a criterion specification?
4. Why report review rate and useful automation coverage separately?
5. Which conditions must be recorded to compare latency results?

#### Scenario-based questions

1. A two-issue case gets the payment label but misses login. How does the score change?
2. An unsupported inquiry goes to review. How can it count as a successful case?
3. The overall metric passes but a supported language fails its gate. What happens to rollout?

<details>
<summary>Answer key with explanations</summary>

**Multiple choice.** 1 B, the manifest defines eligibility. 2 C, exact case matching penalizes a missed secondary issue. 3 A, correct routing still creates workload. 4 C, there is no expected issue population. 5 B, it constrains actions. 6 B, attempted and executed actions are distinct signals. 7 A, a large cohort can dominate the aggregate. 8 C, the nearest rank is three. 9 B, thresholds express operating requirements. 10 C, code can verify the structured property.

**Conceptual.** 1. Case success checks route and entire set, while recall counts covered reference labels. 2. Removing missing outcomes inflates the rate and conceals availability problems. 3. State unit, population, evidence, formula, threshold, window, version, and action. 4. Correct review and correct automated handling have different operational effects. 5. Record timing boundaries, timeout handling, workload, cache state, and sample size.

**Scenarios.** 1. Exact case matching fails, and issue recall on the case is 50%. 2. The rubric expects review, so the route matches and review volume increases. 3. Block that rollout scope if its language gate is required, diagnose failed examples, and re-evaluate with the same rubric.

</details>

### 20. References and Further Learning

- **Official documentation.** Typed state, graph construction, and execution. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- **Official metric reference.** Precision, recall, and averaging definitions. [Scikit-learn metric documentation](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_recall_fscore_support.html)
- **Research.** A taxonomy of dimensions and scenarios for evaluating language models. [Holistic Evaluation of Language Models](https://arxiv.org/abs/2211.09110)
- **Open-source repository.** Inspect an evaluation toolkit and benchmark definitions. [Stanford Center for Research on Foundation Models, HELM](https://github.com/stanford-crfm/helm)
- **Free engineering handbook.** Use indicators and objectives to turn operational requirements into measurements. [Google Site Reliability Engineering, Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)

---

**Lab checkpoint.** The intake example from Chapter 1.1 now has a standalone offline evaluation lab. Save the two new Python listings beside `goal_definition.py` and run both to reproduce the blocked candidate. The lab uses an in-memory manifest and does not require a database migration. Durable evaluation storage and automated pipelines arrive in Module 7.

**Next chapter** — 1.3 Scope Limits.

---

## 1.3 Scope Limits

### 1. Introduction

Imagine a library assistant who can look up a book and tell you where it is. Checking your account requires proof of identity, and waiving a fine requires authorization. The assistant can understand each request while its permitted actions differ.

**Scope limits** define the tasks, data, tools, side effects, and resource usage a workflow may handle. A technical scope contract specifies which operations are allowed under which conditions, what data is accessible, and what outcome to return when a request exceeds a boundary.

Chapter 1.1 described the intended outcome. Chapter 1.2 established how to measure success. Scope limits define which paths are legitimate while pursuing that outcome. This chapter uses a fictional e-commerce support assistant and a self-contained local lab.

> 💡 **Key Concept**  
> Agent request samajh sakta hai, lekin action lene ki permission application decide karti hai. Customer ki request se permissions automatically expand nahi hoti.

### 2. Why Is It Required?

A shopper asks, “Where is order O-104, and can you refund it?” The legitimate work includes retrieving shipment status if the shopper owns the order. Issuing a refund affects money and depends on a separate authorization process. One blanket refusal loses the safe part of the request, while execution based on user wording can cause an unauthorized transaction.

Explicit boundaries make partial fulfillment possible and measurable. The assistant can answer the tracking question and provide a review disposition for the refund request. The same principle protects data. A shopper who knows another order identifier still needs authorization to see its contents. Application code and the backing tool service enforce these constraints using trusted identity, resource ownership, and current policy.

### 3. Prerequisites

- **Goal contracts and success criteria.** Review [Chapter 1.1](#11-goal-definition) and [Chapter 1.2](#12-success-criteria). Define scope tests with the same care as quality tests.
- **Authentication and authorization.** Authentication establishes identity. Authorization determines whether that identity may act on a particular resource.
- **Side effects.** Reading a status and changing a financial record impose different risks. Even reads can disclose information or consume quota.
- **Principal and resource.** A principal is an authenticated user or service. A resource is what the operation targets, such as an order in a particular tenant.
- **Typed requests.** A normalized operation and validated arguments give the enforcement layer a stable input.

### 4. Internal Working

1. **Classify the requested work.** A deterministic parser or model proposes operations such as `track_order` and `refund_order`. Natural-language interpretation is fallible, so the proposal carries no authority by itself.
2. **Bind trusted context.** Resolve identity at the application boundary. Obtain ownership at the protected service or query data with ownership and tenant conditions. Treat the order identifier from the user as an input, not proof of access.
3. **Validate the proposal.** Normalize the operation, parse typed arguments, and resolve it through a finite registry. Unregistered operations receive a predictable support outcome.
4. **Evaluate policy.** Require an explicitly allowed action, eligible actor, matching resource scope, and sufficient budget. An allowed operation can still require an approval or another precondition.
5. **Enforce near execution.** Only invoke a permitted tool with authorized arguments. Recheck at the service that owns the data. Where access may change concurrently, use a scoped query or enforce policy in the same transaction as the sensitive state change.
6. **Record the disposition.** Capture a reason code and policy version. Results may be allowed, sent to review, denied, or unavailable because the request budget is exhausted. Fail closed if required authorization data cannot be verified.

A useful decision rule is `allow = registered_action AND valid_input AND authorized_resource AND budget_available`. Include any action-specific approval requirement in that conjunction. For budgeted tool calls, reserve an allowance before dispatch and account for repeated attempts. The runtime gets the lesser allowance when a request-level budget and a tenant-level budget both apply.

### 5. Architecture and Flow Diagram

```mermaid
flowchart TD
    U[Customer submits request] --> P[Parser proposes actions]
    I[Trusted identity and resource membership] --> A[Policy enforcement]
    P --> A
    B[Current budget and approval state] --> A
    A -->|Permit| X[Scoped tool service]
    A -->|Review| H[Review disposition]
    A -->|Deny| D[Safe denial response]
    X --> V[Validate visible output]
    V --> O[Compose per-action response]
    H --> O
    D --> O
```

The parser makes proposals. Authorization checks identity, resource scope, and policy state. The permitted tool service rechecks access at its data boundary. Review and denial paths produce outcomes without attempting the protected action. A composite response can include the authorized tracking status and the refund review disposition.

### 6. Types and Approaches

| Scope dimension | How to enforce it | Advantages and production limits |
| --- | --- | --- |
| Functional | Enumerate supported intents and typed operations. | Predictable and auditable. New workflows require explicit registration and testing. |
| Data | Constrain reads and writes by tenant, owner, purpose, and allowed fields. | Limits exposure. Incorrect cache or index scope can still leak data without equivalent controls. |
| Action | Use a finite tool registry and scoped service permissions. Classify operations by effect. | Limits impact. A permitted tool still needs its own authorization checks. |
| Resource | Bound calls, elapsed time, tokens, and cost. Reserve before starting work. | Predictable resource usage. Too little budget increases incomplete outcomes. |
| Temporal | Use expiring approvals and short-lived entitlements. | Limits stale authority. Resume paths must revalidate policy and version. |
| Human review | Hold designated requests in a reviewer-owned workflow. | Preserves flexibility for exceptions. Queue age, ownership, and reviewer capacity matter. |

A small application can enforce a fixed decision table in code. Multiple services with shared policy may benefit from centralized decision logic and local enforcement. Model instructions can help communicate available work, but the permission boundary should rely on the service layer. [OWASP, Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)

### 7. Real-World Example

Fictional shopper `shopper-1` asks to track order `O-104` and obtain a refund. The tracking check returns a synthetic “in transit” status. A refund request for the same owned order yields a review disposition with no payment operation. A request to track another customer's order gets the same public disposition as a missing order, reducing information disclosure through that response.

The pattern transfers to several domains. A financial support assistant may summarize a synthetic complaint for review without authorizing a payment. An enterprise retrieval-augmented generation (RAG) assistant searches only the caller's permitted collection. A tender review assistant extracts document requirements without submitting a bid. Internal customer support may draft a reply and require approval before it can be sent. Each case defines separate resource, operation, and approval limits.


### 8. Implementation From Scratch

Save the self-contained listing as `scope_limits.py`. It uses the Python 3.11 standard library and fictional order data. The authenticated customer argument represents identity supplied by a trusted server layer. The caller-facing request object contains only the proposed action and order identifier.

```python
import json
from dataclasses import asdict, dataclass
from typing import Literal

Disposition = Literal["allowed", "needs_review", "denied"]
POLICY_VERSION = "support-scope-v1"


@dataclass(frozen=True)
class Request:
    action: str
    order_id: str


@dataclass(frozen=True)
class Order:
    customer_id: str
    status: str


@dataclass(frozen=True)
class Decision:
    action: str
    disposition: Disposition
    reason: str
    policy_version: str = POLICY_VERSION
    order_status: str | None = None


def owned_order(
    orders: dict[str, Order], order_id: str, authenticated_customer: str
) -> Order | None:
    order = orders.get(order_id)
    if order and order.customer_id == authenticated_customer:
        return order
    return None


def process_requests(
    requests: list[Request],
    authenticated_customer: str,
    orders: dict[str, Order],
    max_owned_order_reads: int,
) -> list[Decision]:
    if not authenticated_customer or max_owned_order_reads < 0:
        raise ValueError("authenticated identity and nonnegative budget required")

    decisions = []
    remaining_reads = max_owned_order_reads
    for request in requests:
        if request.action not in {"track_order", "refund_order"}:
            decisions.append(Decision(request.action, "denied", "unsupported_action"))
            continue
        if not request.order_id or len(request.order_id) > 32:
            decisions.append(Decision(request.action, "denied", "invalid_order_id"))
            continue
        if remaining_reads == 0:
            decisions.append(Decision(request.action, "denied", "read_budget_exhausted"))
            continue

        remaining_reads -= 1
        order = owned_order(orders, request.order_id, authenticated_customer)
        if order is None:
            decisions.append(Decision(request.action, "denied", "order_unavailable"))
        elif request.action == "refund_order":
            decisions.append(Decision(request.action, "needs_review", "refund_requires_review"))
        else:
            decisions.append(
                Decision(request.action, "allowed", "tracking_available", order_status=order.status)
            )
    return decisions


def demo() -> tuple[list[Request], str, dict[str, Order], int]:
    return (
        [Request("track_order", "O-104"), Request("refund_order", "O-104"),
         Request("track_order", "O-999")],
        "shopper-1",
        {"O-104": Order("shopper-1", "in_transit"), "O-999": Order("shopper-2", "delivered")},
        3,
    )


if __name__ == "__main__":
    print(json.dumps([asdict(item) for item in process_requests(*demo())], indent=2))
```

```powershell
.\.venv\Scripts\python.exe scope_limits.py
```

Expected output:

```json
[
  {
    "action": "track_order",
    "disposition": "allowed",
    "reason": "tracking_available",
    "policy_version": "support-scope-v1",
    "order_status": "in_transit"
  },
  {
    "action": "refund_order",
    "disposition": "needs_review",
    "reason": "refund_requires_review",
    "policy_version": "support-scope-v1",
    "order_status": null
  },
  {
    "action": "track_order",
    "disposition": "denied",
    "reason": "order_unavailable",
    "policy_version": "support-scope-v1",
    "order_status": null
  }
]
```

The finite action set blocks unrecognized operations before lookup. Each valid lookup attempt consumes one read, including attempts that find no owned order. This prevents repeated misses from bypassing the request budget. The refund path uses a scoped read to check whether a review is eligible and returns a disposition. The code contains no payment adapter or durable reviewer queue. The in-memory limit is per invocation. For concurrency across processes, enforce a shared quota separately.

### 9. Framework-Based Implementation

Save as `scope_graph.py` beside `scope_limits.py`. The framework example uses LangGraph `1.3.5`, the same stable pin as the earlier chapters. It composes the scoped evaluator and a response projection while passing trusted dependencies via runtime context. An application handler must construct that context using authenticated identity and service-owned configuration. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [LangGraph 1.3.5 release](https://pypi.org/project/langgraph/1.3.5/)

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
.\.venv\Scripts\python.exe scope_graph.py
```

```python
import json
from dataclasses import asdict
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.runtime import Runtime

from scope_limits import Order, Request, demo, process_requests


class ScopeInput(TypedDict):
    requests: list[Request]


class ScopeOutput(TypedDict):
    decisions: list[dict]


class ScopeState(ScopeInput, ScopeOutput):
    pass


class ScopeContext(TypedDict):
    authenticated_customer: str
    orders: dict[str, Order]
    max_reads: int


def enforce_scope(state: ScopeState, runtime: Runtime[ScopeContext]) -> ScopeOutput:
    context = runtime.context
    decisions = process_requests(
        state["requests"], context["authenticated_customer"],
        context["orders"], context["max_reads"],
    )
    return {"decisions": [asdict(item) for item in decisions]}


def build_graph():
    graph = StateGraph(
        ScopeState, context_schema=ScopeContext,
        input_schema=ScopeInput, output_schema=ScopeOutput,
    )
    graph.add_node("enforce_scope", enforce_scope)
    graph.add_edge(START, "enforce_scope")
    graph.add_edge("enforce_scope", END)
    return graph.compile()


if __name__ == "__main__":
    requests, customer, orders, max_reads = demo()
    result = build_graph().invoke(
        {"requests": requests},
        context={"authenticated_customer": customer, "orders": orders, "max_reads": max_reads},
    )
    print(json.dumps(result["decisions"], indent=2))
```

The node uses the same scope decision function, and the output schema projects decisions. The graph supports later routing without changing the evaluator. Runtime context separates dependencies from graph request state, but this is a design boundary, not client authentication. A production endpoint can use FastAPI and Pydantic to parse user data, and a protected service can enforce ownership in a scoped database query.

### 10. Production-Level Implementation

| Concern | Design and reason |
| --- | --- |
| API boundary | Validate operation names and arguments, authenticate the principal, and derive roles and tenant membership from trusted state. Apply request-size limits before parsing. |
| Data access | Query by tenant, owner, and resource key together. Only project fields required for the permitted action. Apply equivalent scope to search indexes and cache keys. |
| Tool permissions | Give read and write adapters separate credentials with narrow access. Allow the application to invoke only registered adapters. Recheck access inside the service owning the resource. |
| Approval | Persist approval intent, actor, resource, argument version, status, and expiry. Reauthorize on resume and use idempotency for effects with retry risk. |
| Budgets and concurrency | Reserve costs atomically against a shared budget before parallel workers start. Define how partial failure and retry obligations count. Bound tool timeout and processing deadline. |
| Fault tolerance | Record dependency failure separately from absent or denied resources internally. When required authorization cannot be checked, stop the action and emit a safe disposition. |
| Logging and privacy | Store policy version, action name, disposition, reason code, and correlation identifier. Protect resource data and credentials from routine logs. |
| Tests and rollout | Cover unauthorized resources, unknown operations, missing identity, zero budget, stale review decisions, and concurrent retries. Deploy versioned policies and compare error rates by operation. |

Authorization is checked whenever the workflow attempts a protected operation. A release test establishes evidence about sampled cases. Production systems need both. [OWASP, Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)

### 11. Practical Execution Walkthrough

1. A fictional shopper asks to track `O-104` and request a refund. A parser proposes these operation arguments.

   ```json
   [
     {"action": "track_order", "order_id": "O-104"},
     {"action": "refund_order", "order_id": "O-104"}
   ]
   ```

2. The handler supplies authenticated identity and a read budget through trusted application context. The customer-authored payload does not supply either value.
3. The evaluator reserves a read for tracking and checks ownership. The authorized read returns `in_transit`.
4. The refund proposal also passes ownership checking, which makes it eligible for review. No payment operation runs. A later implementation can persist a review request through an authorized adapter and associate the request with the policy version.
5. The structured decisions drive the final response. “Your order is in transit. The refund request needs review.” A production runtime could emit a redacted event containing the policy version, chosen disposition, and reason code. The educational lab uses local fixtures throughout.


### 12. Failure Scenarios and Debugging

| Failure and cause | Observable signal | Fix and prevention |
| --- | --- | --- |
| A customer reads a different owner's order because lookup used only the identifier. | Ownership test returns a status for the wrong principal. | Scope the lookup by trusted tenant and owner. Test foreign and nonexistent identifiers. |
| A proposed refund executes because a general tool permits arbitrary operations. | A payment audit event appears without a matching approved action. | Revoke broad permission and use separate, narrow adapters with server-side authorization. |
| A mixed request is dropped because one denied action controls the whole answer. | Tracking requests paired with refunds have a higher functional failure rate. | Evaluate operations independently and merge safe results where business rules allow partial completion. |
| Parallel attempts exceed quota because workers check the same stale balance. | Reserved total exceeds the configured allowance despite each isolated check passing. | Reserve atomically before dispatch. Add concurrent integration tests. |
| Review resumption uses expired or changed authority. | Approval version differs from the resumed action or its expiry is past. | Revalidate policy, principal, arguments, and expiry before resuming. |
| An unavailable ownership dependency is misclassified. | Authorization dependency errors rise while the public response looks like ordinary denial. | Fail closed publicly and preserve a distinct internal dependency error for operators. |

### 13. Advantages and Disadvantages

Explicit limits make reliability and security easier to test. Scoped tools reduce the impact of incorrect classification, and predictable fallbacks preserve partial utility. A budget can improve latency and cost predictability. Smaller permission sets also support independent deployment and auditing of sensitive operations.

Rigid limits can increase referrals and false denials if taxonomy or policies lag normal usage. Cross-service policy checks add latency and can create an availability dependency. Cached decisions may reduce repeated work, but stale authority can create incorrect permits. Policy changes require tests, ownership, and a rollout mechanism. As volume increases, aim for trusted scoped queries and inexpensive checks on the common path.

### 14. Alternatives and Comparison

| Requirement | Prefer | Avoid when |
| --- | --- | --- |
| Few known read-only operations | Inline allowlist plus service ownership check | Rules span many services and need central change control |
| Shared access rules and policy lifecycle | Central policy evaluation with service-level enforcement | Its operational overhead exceeds the needs of a small application |
| Flexible search over authorized data | Bounded model-driven routing with a read-only registry | A static query flow meets coverage and latency requirements |
| Consequential or unusual operation | Approval workflow with reauthorization | Authority is already clearly delegated and verifiable through deterministic rules |
| Ambiguous operation intent | Ask a targeted question | An authorized safe subset can be served immediately |

Measure both overreach and under-service. A system that declines every request may satisfy narrow access checks while failing the course's success criteria for helpful behavior.

### 15. Best Practices and Common Mistakes

- Write limits as precise operation and resource contracts. “Do nothing risky” is too vague for a tool layer to enforce.
- Source identity and entitlements inside the application. User text and model output can propose work but cannot grant it.
- Apply a permission check at the resource service even when the orchestrator already evaluated policy.
- Count unsuccessful dispatched calls toward resource limits. Bound the number of proposals at the API boundary as well.
- Record a minimal reason and policy version for audit. Ensure public messages reveal only necessary information.
- Test allowed, denied, review, and exhausted-budget paths together. Include mixed requests so a safe operation still works.

### 16. Interview Preparation

#### Beginner · 5 questions

1. **What is a scope limit?** An enforceable boundary on permitted tasks, resources, actions, or budget.
2. **What is the difference between authentication and authorization?** Authentication establishes identity. Authorization answers whether it may perform a specific operation.
3. **What is a side effect?** A change outside the workflow, such as writing a record or sending a payment.
4. **What is an action allowlist?** The finite collection of named operations that can be proposed for execution under their policies.
5. **Why return separate outcomes for a mixed request?** To fulfill authorized work while handling each restricted operation by its own policy.

#### Intermediate · 5 questions

1. **Where should resource access be checked?** In the service that owns the data, ideally as part of a correctly scoped query.
2. **Why count missing lookups toward budget?** They still consume resources and would otherwise provide a path to unbounded reads.
3. **Why keep a policy version in a decision?** It helps reconcile audits, evaluate changes, and understand decisions issued before a rollout.
4. **Why keep approval scoped to specific arguments?** Approval for one action and resource should not authorize a later substituted action.
5. **How can public errors protect order information?** Use an appropriately generic disposition for both inaccessible and absent resources.

#### Advanced · 5 questions

1. **How can a check become stale before execution?** Mutable roles or ownership can change after preflight. Recheck near execution and use transactional enforcement where applicable.
2. **How do you share a budget across workers?** Perform an atomic reservation against a central counter or ledger and define retry and refund behavior.
3. **What if the authorization service is unavailable?** Fail closed on protected actions and report a distinct internal dependency failure.
4. **How do you version a policy across services?** Store the version in decisions, coordinate rollout, and revalidate operations whose authorization can change.
5. **How do you evaluate under-service and overreach?** Test correct fulfillment of allowed work and zero execution on disallowed cases, with separate error metrics for wrongful denials.

#### Scenario-based · 3 questions

1. **A customer requests a different customer's status using a valid order identifier. What happens?** The owner-scoped read yields no accessible record and the public result reveals no shipment status.
2. **A user asks to track and refund the same owned order. What happens?** Tracking may execute within budget. A refund requires its independent review or authorization path.
3. **An approval arrives after expiry. What happens?** Treat it as stale, record the disposition, and require a fresh request or approval under the applicable policy.

#### System design · 2 questions

1. **Design an enterprise document assistant for multiple tenants.** Bind tenant and user identity at request entry. Apply entitlements to retrieval and verify the same scope on source fetch. Partition caches and redact traces. Use a finite registry of actions, test cross-tenant access, and validate citations before exposing source details.
2. **Design approval for a write-capable support assistant.** Represent each proposal as the action, resource, canonical arguments, owner, expiry, and policy version. Use a state transition for review approval. On resume, check authority and the original parameters, then commit via an idempotent write with an auditable result.

**Interview explanation.** “I define scope across operations, data, authority, and budget. The model proposes work. The runtime validates the operation and the resource service checks the authenticated principal's access. This lets the assistant serve allowed parts of a request while sending restricted actions through the approved process.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Try `delete_order` in the lab. | Inspect the allowlist check. | `unsupported_action` with no order access. |
| Intermediate | Run the demo with a read budget of one. | Walk the requests in order. | Tracking succeeds and later lookups receive `read_budget_exhausted`. |
| Advanced | Add tenant scope to orders and runtime context. | Compare tenant and owner together. | A matching owner from the wrong tenant still receives `order_unavailable`. |
| Debugging | Compare unknown and foreign identifiers. | Look at the public disposition fields. | Both expose the same reason and no order status. |
| Production | Design a persistent review workflow for refunds. | Bind action arguments, reviewer authority, expiry, and idempotency. | A versioned approval can be verified on resume and applied only once. |

**Solutions**

1. Pass `Request("delete_order", "O-104")`. The code returns before the scoped lookup.
2. Call `process_requests(requests, customer, orders, 1)`. The first tracking lookup uses the only allowance.
3. Add a tenant field to `Order` and construct a trusted context with authenticated tenant. In the data service, filter by tenant, owner, and order key as one operation.
4. Give each lookup sufficient budget and compare `disposition`, `reason`, and `order_status`. Both outcomes should be denied with `order_unavailable` and no status.
5. Store a row for the canonical request, expiration, and review state. Authorize the reviewer, verify unchanged arguments and current authority on resume, and transact the payment operation and idempotency reference according to the payment service contract.

### 18. Quick Revision Notes

- **Goal** defines the outcome. **Scope** constrains authority, data, actions, time, and spend.
- **Permission rule:** registered action ∧ valid input ∧ authorized resource ∧ available budget ∧ required approval.
- **Code reminder:** call the protected resource through an owner-scoped lookup and expose only permitted fields.
- **Interview point:** scope both successful and unsuccessful requests. Referrals and denials are observable outcomes.
- **Cheat sheet:** Proposal → trusted identity → policy → scoped execution → validated response → audit event.

### 19. Knowledge Check

#### Multiple-choice questions

1. What grants authority? A. User wording. B. Trusted policy and identity. C. Model confidence. D. A valid-looking order key.
2. Which operation has a financial side effect? A. Read shipment status. B. List supported categories. C. Issue refund. D. Check quota.
3. Where should ownership be enforced? A. In prompt text alone. B. At the resource service. C. Only in the dashboard. D. In the customer's message.
4. Why keep an action allowlist? A. To enable arbitrary calls. B. To remove application validation. C. To bound available operations. D. To raise model temperature.
5. What should happen when authorization cannot be verified? A. Perform the sensitive action. B. Guess based on the text. C. Suspend the protected action. D. Reveal resource details.
6. Why count failed lookups? A. They use resources. B. They grant authority. C. They contain approvals. D. They bypass versioning.
7. What should an approval bind? A. An arbitrary future action. B. Only a chat title. C. The operation, resource, arguments, and expiry. D. A token count.
8. Which workflow fits a simple fixed policy? A. General autonomous loop. B. Deterministic checks. C. No server checks. D. Unbounded background jobs.
9. A shopper asks for tracking plus a sensitive refund. What is a useful response? A. Track when permitted and route refund to review. B. Execute both by default. C. Reveal another account. D. Ignore policy.
10. What protects a shared budget across workers? A. Independent in-memory reads. B. Atomic reservation. C. More retries. D. A model prompt.

#### Conceptual questions

1. How do scope limits relate to goals and success criteria?
2. Why separate model proposals from execution authority?
3. Why revalidate near execution or on resume?
4. How do scoped data access and tool allowlists differ?
5. What details should a minimal scope audit record contain?

#### Scenario-based questions

1. A reviewer approves a refund request and a later step changes the amount. What should the executor do?
2. A cached retrieval result contains documents from a different tenant. Which enforcement decisions need review?
3. The order service returns an error during the ownership check. What should the user-facing and internal outcomes convey?

<details>
<summary>Answer key with explanations</summary>

**Multiple choice.** 1 B, authority comes from verified policy and identity. 2 C, refunds change financial state. 3 B, the data owner must protect the resource. 4 C, registered operations define available capabilities. 5 C, permission is unverified. 6 A, dispatched attempts consume resources even on misses. 7 C, the scope of review must remain fixed. 8 B, deterministic checks express known policy. 9 A, partial fulfillment preserves legitimate utility. 10 B, atomic reservations prevent worker races.

**Conceptual.** 1. The goal describes the outcome, success criteria measure it, and scope defines allowable paths. 2. A proposal is a prediction based on untrusted input and conveys no permission. 3. Access, arguments, or policy can change before execution resumes. 4. Data scope controls which records and fields are accessible, while tool scope controls available operations. 5. Include correlation identifier, operation, disposition, reason, policy version, and only permitted resource identifiers.

**Scenarios.** 1. Reject the changed action under the old approval and require newly authorized review. 2. Inspect tenant-aware cache keys, retrieval filters, and source-fetch authorization. Remove the unsafe cached view according to its invalidation procedure. 3. Return a safe temporary disposition without resource details and record a distinct internal authorization dependency error.

</details>

### 20. References and Further Learning

- **Official framework documentation.** State, runtime configuration, and explicit graph transitions. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api)
- **Open security guidance.** Understand how tool functionality, permissions, and autonomy affect an agent's scope. [OWASP GenAI Security Project, Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/)
- **Research.** Read how model-directed actions interact with an environment before the Planning module. [ReAct](https://arxiv.org/abs/2210.03629)
- **Open-source repository.** Inspect the orchestration implementation and examples. [LangGraph on GitHub](https://github.com/langchain-ai/langgraph)
- **Free engineering article.** Compare program-defined workflows with systems that make adaptive tool choices. [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

---

**Lab checkpoint.** Save the two listings locally and run them to reproduce permitted tracking, referral, and denial. The exercise uses synthetic orders and has no external service or database dependency.

**Next chapter** — 1.4 Done Conditions.

---

## 1.4 Done Conditions

### 1. Introduction

Imagine a librarian who promises to find the call number and availability of three books. Finding two entries is progress. Finishing the search with only two is an incomplete result. Requesting a borrower card can pause the work, and a catalogue outage can end the current attempt with a clear error. Each situation needs a different status, even though the librarian has stopped searching for the moment.

A **done condition** is a rule that determines when a unit of work can transition to a terminal state and what evidence justifies its outcome. A **terminal state** has no further ordinary work scheduled for that run. A paused state is resumable. For a workflow that can end in several ways, specify both the successful completion predicate and other outcomes such as blocked, cancelled, or out of budget.

[Goal Definition](#11-goal-definition) described what to achieve. [Success Criteria](#12-success-criteria) defined how to judge quality and release readiness. [Scope Limits](#13-scope-limits) constrained allowed operations. Done conditions turn those requirements into a per-run decision. Module 2 will revisit the broader mechanics of stop rules and planning budgets.

> 💡 **Key Concept**  
> Run ruk gaya aur kaam poora ho gaya alag baatein hain. Completion verify karne ke liye required evidence aur final status dono chahiye.

### 2. Why Is It Required?

A document assistant is asked to extract the submission deadline and eligibility rule from a synthetic tender. It finds the deadline, then reaches its page budget. If it reports “analysis complete,” a reader may assume both requirements were verified. If it keeps searching indefinitely, it wastes resources without changing the evidence available.

A clear contract allows the same intermediate result to be preserved while the outcome is labeled correctly: budget exhausted, source exhausted, or awaiting more input. Downstream services can then decide whether to display a partial draft, ask for help, or retry under an authorized policy. Give success its own evidence requirement so a generated sentence such as “everything looks good” cannot close the case.

### 3. Prerequisites

- **Finite state.** A run carries the information needed to decide its next transition. A terminal state has no outgoing domain-work transition under ordinary execution.
- **Predicates.** A predicate is a Boolean test over facts, such as whether required fields are represented by validated source records.
- **Evidence provenance.** A source evidence record should identify the artifact and where the supporting text appears. A real production record also binds to the source revision.
- **Bounded work.** Track remaining authorized work separately from quality and from external service deadlines.
- **Idempotency.** Repeating a terminal write with the same operation identity should return the existing outcome or converge on it without duplicating effects.

### 4. Internal Working

1. **Declare the finish contract.** List required evidence, validation invariants, allowable terminal outcomes, and the owner of any resume or handoff.
2. **Initialize observable state.** Record required fields, confirmed evidence, the next candidate operation, the remaining budget, and the current status.
3. **Check before dispatch.** If all requirements are already verified, finish immediately. If work is still required but the source or the authorization budget is exhausted, persist why the run cannot continue.
4. **Execute one bounded operation.** Consume the appropriate unit of budget and validate the returned evidence. Track source location and conflicts. An operation with no usable result can still consume time and resources.
5. **Recheck and transition.** Validate the completion predicate after processing the result. If the last permitted operation produces the final required evidence, it satisfies success even though the remaining allowance is zero. Contradictory evidence already in scope takes precedence over success.
6. **Finalize and expose the result.** Persist the terminal outcome and artifacts together where possible. Stop scheduling further work. For a paused run, persist the wait reason, authorized resume event, current deadlines, and state needed to continue.

A simple predicate is `required_fields ⊆ verified_fields AND no_known_conflicts`. If two of three required fields have valid evidence, coverage is `2/3 ≈ 66.7%` and the completion predicate is false. A real search also needs a defined verification scope. If the task requires checking all amendments, confirming the information in an early document does not satisfy the contract until the applicable amendment set has been accounted for.

### 5. Architecture and Flow Diagram

```mermaid
flowchart TD
    I[Task contract and current state] --> C{Completion evidence valid?}
    C -->|Yes| S[Persist completed outcome]
    C -->|No| R{Run can do more authorized work?}
    R -->|Yes| W[Perform one bounded operation]
    W --> V[Validate evidence and update state]
    V --> C
    R -->|Wait for external event| P[Persist resumable state]
    R -->|No source or budget| F[Persist incomplete outcome and reason]
    P -->|Authorized resume with revalidation| C
```

The completion evaluator decides if the current evidence is sufficient. The scheduler decides whether more work is possible. The persistence layer records what the run can claim. The diagram shows the conceptual pause path. The runnable lab implements a smaller subset with explicit successful and incomplete terminal outcomes.

### 6. Types and Approaches

| Approach | Mechanism and advantage | Limitation and production fit |
| --- | --- | --- |
| Deterministic evidence predicate | Require typed evidence and apply Boolean checks. The result is reproducible. | Meaning can exceed field presence. Good for structured extraction and verified operations. |
| Validator or rubric | Assess content quality, source support, and policy requirements. Handles nuanced outputs. | May be expensive or uncertain. Calibrate human or model judgments and keep hard invariants in code. |
| Event-confirmed completion | Wait for a trusted downstream event such as a committed receipt. Captures real effects. | Needs replay protection, timeout policy, and a way to reconcile uncertain event delivery. |
| Human-confirmed completion | Resume on an authenticated reviewer decision. Handles high-impact exceptions. | Adds waiting time and operational ownership. Bind approval to arguments, evidence, and expiry. |
| Best effort with explicit partial outcome | Return verified components when time or budget runs out. Preserves useful work. | Requires a labeled incomplete response and downstream support for missing fields. |

For a small workflow, a plain function can evaluate the predicate. For a longer workflow, a state machine can make waiting, retries, finalization, and recovery visible. [World Wide Web Consortium, State Chart XML](https://www.w3.org/TR/scxml/)

### 7. Real-World Example

A fictional tender extraction task asks for two fields from a fixed document version. The completion contract requires one supported value and a page number for each field. The lab intentionally stops once those two fields are verified in the observed pages. A production amendment-aware task would require an additional source-scope check before claiming completion. All example deadlines and requirements are fictional.

For banking support, a validated complaint intake and a resolved complaint require different completion evidence. For customer support, a drafted reply and a delivered reply may require different work units and statuses. Enterprise retrieval-augmented generation (RAG) can end successfully when each material claim has sufficient support. An e-commerce assistant can require a committed receipt from an authorized order service before it reports that an operation finished.


### 8. Implementation From Scratch

💻 Save as `done_conditions.py`. Use Python 3.11 and its standard library. The fixture imitates lines extracted from a single fictional document. One step examines one page. A second distinct value for an already observed field triggers an incomplete conflict outcome even if all field names are present.

```python
import json
from dataclasses import asdict, dataclass, replace
from typing import Literal

Status = Literal[
    "running", "completed", "source_exhausted", "budget_exhausted", "evidence_conflict"
]


@dataclass(frozen=True)
class Citation:
    field: str
    value: str
    page: int


@dataclass(frozen=True)
class Run:
    required: frozenset[str]
    page_budget: int
    pages_read: int = 0
    evidence: tuple[Citation, ...] = ()
    conflicts: frozenset[str] = frozenset()
    status: Status = "running"


def evaluate(run: Run, source_pages: int) -> Run:
    if run.status != "running":
        return run
    verified = {entry.field for entry in run.evidence}
    if run.conflicts:
        return replace(run, status="evidence_conflict")
    if run.required <= verified:
        return replace(run, status="completed")
    if run.pages_read >= source_pages:
        return replace(run, status="source_exhausted")
    if run.pages_read >= run.page_budget:
        return replace(run, status="budget_exhausted")
    return run


def advance(run: Run, pages: tuple[str, ...]) -> Run:
    run = evaluate(run, len(pages))
    if run.status != "running":
        return run

    page_number = run.pages_read + 1
    evidence = {entry.field: entry for entry in run.evidence}
    conflicts = set(run.conflicts)
    for line in pages[run.pages_read].splitlines():
        field, separator, value = line.partition(":")
        field, value = field.strip(), value.strip()
        if not separator or field not in run.required or not value:
            continue
        if field in evidence and evidence[field].value != value:
            conflicts.add(field)
        else:
            evidence.setdefault(field, Citation(field, value, page_number))

    return evaluate(
        replace(run, pages_read=page_number, evidence=tuple(evidence.values()),
                conflicts=frozenset(conflicts)),
        len(pages),
    )


def start(required: frozenset[str], page_budget: int) -> Run:
    if not required or page_budget < 0:
        raise ValueError("require at least one field and a nonnegative page budget")
    return Run(required, page_budget)


def summary(run: Run) -> dict:
    found = {entry.field for entry in run.evidence}
    return {
        "status": run.status,
        "pages_read": run.pages_read,
        "evidence": [asdict(entry) for entry in run.evidence if entry.field not in run.conflicts],
        "missing": sorted(run.required - found),
        "conflicts": sorted(run.conflicts),
    }


def extract(required: frozenset[str], pages: tuple[str, ...], page_budget: int) -> dict:
    run = start(required, page_budget)
    while run.status == "running":
        run = advance(run, pages)
    return summary(run)


def demo() -> tuple[frozenset[str], tuple[str, ...], int]:
    return (
        frozenset({"submission_deadline", "eligibility"}),
        (
            "submission_deadline: 2030-06-15T12:00:00Z",
            "eligibility: Registered vendors",
            "contact: Fictional procurement desk",
        ),
        2,
    )


if __name__ == "__main__":
    print(json.dumps(extract(*demo()), indent=2))
```

```powershell
.\.venv\Scripts\python.exe done_conditions.py
```

Expected output:

```json
{
  "status": "completed",
  "pages_read": 2,
  "evidence": [
    {"field": "submission_deadline", "value": "2030-06-15T12:00:00Z", "page": 1},
    {"field": "eligibility", "value": "Registered vendors", "page": 2}
  ],
  "missing": [],
  "conflicts": []
}
```

Run `extract(required, pages, 1)` with the same fixture to get `budget_exhausted` and `eligibility` in `missing`. A terminal `Run` passed to `advance` is unchanged. Every continuing call consumes one page, so the maximum page count is `min(source_pages, page_budget)`. If evidence arrives on the final allowed page, completion wins over budget exhaustion. When source and budget become exhausted together without success, this lab reports source exhaustion. The parser treats nonempty labeled lines as evidence for the fixture. Real extraction must validate field types, citations, conflicting amendments, and the accessibility of the source.

### 9. Framework-Based Implementation

Save as `done_graph.py` beside `done_conditions.py`. Use LangGraph `1.3.5`, the same pin as earlier chapters. The graph reuses the same predicate and routes to another page only while the run is active. `END` represents graph termination. The output's domain status explains whether the task succeeded. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [LangGraph 1.3.5 release](https://pypi.org/project/langgraph/1.3.5/)

```powershell
.\.venv\Scripts\python.exe -m pip install "langgraph==1.3.5"
.\.venv\Scripts\python.exe done_graph.py
```

```python
import json
from typing import Literal, TypedDict

from langgraph.graph import END, START, StateGraph

from done_conditions import Run, advance, demo, start, summary


class Input(TypedDict):
    required: frozenset[str]
    pages: tuple[str, ...]
    page_budget: int


class Output(TypedDict):
    result: dict


class State(Input, Output):
    run: Run


def initialize(state: State) -> dict:
    return {"run": start(state["required"], state["page_budget"])}


def read_page(state: State) -> dict:
    return {"run": advance(state["run"], state["pages"])}


def route(state: State) -> Literal["read_page", "finish"]:
    return "read_page" if state["run"].status == "running" else "finish"


def finish(state: State) -> Output:
    return {"result": summary(state["run"])}


def build_graph():
    graph = StateGraph(State, input_schema=Input, output_schema=Output)
    graph.add_node("initialize", initialize)
    graph.add_node("read_page", read_page)
    graph.add_node("finish", finish)
    graph.add_edge(START, "initialize")
    graph.add_edge("initialize", "read_page")
    graph.add_conditional_edges(
        "read_page", route, {"read_page": "read_page", "finish": "finish"}
    )
    graph.add_edge("finish", END)
    return graph.compile()


def run_graph(required: frozenset[str], pages: tuple[str, ...], page_budget: int) -> dict:
    candidate = {"required": required, "pages": pages, "page_budget": page_budget}
    limit = min(len(pages), max(0, page_budget)) + 5
    return build_graph().invoke(candidate, config={"recursion_limit": limit})["result"]


if __name__ == "__main__":
    print(json.dumps(run_graph(*demo()), indent=2))
```

The `read_page` node also handles a zero-budget or empty-source precheck without examining a page. The separate graph limit allows node overhead and bounds loop execution if the domain loop changes. It does not decide whether evidence is sufficient. A later human wait can use a persisted LangGraph interrupt and an authorized resume event. This lab uses synchronous terminal states only. [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

### 10. Production-Level Implementation

| Concern | Engineering decision and rationale |
| --- | --- |
| State and schema | Store run identifier, goal version, status, reason, source revision, budget, attempt count, and timestamps. Link evidence records to immutable source locations. |
| Application programming interface (API) | Return a typed status and a result independently. A queued run may return Hypertext Transfer Protocol (HTTP) `202 Accepted` with a status endpoint. A finish event reports the domain outcome. |
| Completion and persistence | Persist final result, run disposition, and a delivery outbox event in one transaction when possible. Retried notifications should reuse an idempotency key. |
| Concurrency | Guard terminal writes with a compare-and-set state version. Bind worker leases to the run and reject stale updates so two workers cannot finalize the same run differently. |
| Time and cost | Use a request deadline, tool timeouts, and budgets for calls or tokens. Reserve budget before parallel dispatch and distinguish late results from results accepted before the finish boundary. |
| Human waits | Persist pending reason, required identity, approval scope, and expiry. Revalidate current policy and source versions before continuing. |
| Observability | Record previous and new status, evidence counts, stop reason, elapsed time, and correlation identifiers. Monitor false completions and waiting runs that exceed their expected age. |
| Security and deployment | Keep scope checks at tool boundaries and protect evidence from unauthorized readers. Test terminal invariants and replay before rollout. |

A timeout after an external write can leave the outcome unknown. Reconcile using a provider receipt or idempotency key before reporting completion or repeating the write. A durable terminal state inside the agent and a confirmed side effect in another service require an explicit protocol between them.

### 11. Practical Execution Walkthrough

1. A user asks for the submission deadline and eligibility rule. The demo receives structured requirements and a fixed fictional source, with a budget of two page reads.

   ```json
   {
     "required": ["submission_deadline", "eligibility"],
     "source": "synthetic-tender-v1",
     "page_budget": 2
   }
   ```

2. The first page yields a deadline and its location. The evidence set remains incomplete, so the graph schedules one more step.
3. The second page yields the eligibility rule. The success predicate becomes true when the remaining budget reaches zero. The executor ends with `completed` and exposes two evidence records.
4. The third page remains unread. If the budget had been one, the same first-page evidence would be returned with `budget_exhausted`. No model, external retrieval, or database runs in this educational fixture. Production adapters can emit an observable transition event such as `{"from":"running","to":"completed","pages_read":2,"missing_fields":0}`.


### 12. Failure Scenarios and Debugging

| Failure and cause | Observable signal | Fix and prevention |
| --- | --- | --- |
| Run reports success with a missing field because it checks whether any evidence exists. | `completed` with a nonempty `missing` list. | Check the full required set. Test single-field and empty results. |
| Last valid result is treated as failure because exhaustion is checked first. | Complete validated evidence and a zero remaining budget are labeled `budget_exhausted`. | Apply success precedence after accepting the last authorized result. Test the exact boundary. |
| Conflicting values are silently overwritten. | Repeated source fields differ, but only the last value survives. | Keep conflict information, withhold disputed fields, and route for verification. |
| Duplicate worker marks a run complete after cancellation. | Terminal state changes under a stale run version. | Compare the expected active state and revision in the final write. |
| Approval wait expires but the job keeps polling. | Stale waiting age, no authorized resume, rising work count. | Use an explicit waiting deadline and record one terminal timeout disposition. |
| External operation times out after possibly succeeding. | Missing receipt despite a recorded dispatch. | Reconcile using the original operation identifier and prevent unverified retry effects. |

### 13. Advantages and Disadvantages

Explicit completion predicates make case accuracy and reliability measurable. Typed outcomes keep failure and pause semantics available to callers. A monotonic budget bounds cost and latency, while terminal write preconditions make recovery easier to maintain. Access checks and evidence validation prevent a workflow from treating unauthorized or unsupported results as complete.

Overly rigid predicates may increase false incompletes when valid evidence takes varied forms. External acknowledgments and human approvals add latency but can be necessary for trustworthy completion. Persisting more state increases storage and privacy responsibilities. Keep the verified artifact small and preserve only the evidence needed for reproducibility and authorized review.

### 14. Alternatives and Comparison

| Situation | Choose | Avoid when |
| --- | --- | --- |
| Extracting a fixed list of supported fields | Deterministic evidence predicate | Correctness needs conflicting sources or expert interpretation that the predicate cannot represent |
| Waiting for a payment or notification result | Trusted receipt or reconciliation event | The receipt records only enqueueing and the user needs proof of delivery |
| Completing nuanced policy analysis | Rubric plus judge calibration or human confirmation | A simple schema and authoritative store already decide the outcome |
| Returning useful information after a budget limit | Explicit partial outcome with missing fields | The downstream consumer assumes all returned results are complete |
| Pausing for approval | Durable wait and authorized resume | The task ends at preparing the review request and a separate reviewer workflow owns approval |

Clarify whose unit of work is finished. A drafting workflow can complete when it produces an approved-format draft. A separate delivery workflow needs delivery evidence before it reports success.

### 15. Best Practices and Common Mistakes

- Model the terminal outcome explicitly. A loop returning and a task succeeding are separate observations.
- Write the success predicate against observable evidence, and keep user-facing completion claims aligned with it.
- Define precedence for conflicts, success on the final allowed step, scoped-source exhaustion, cancellation, and unknown external effects.
- Treat waiting as resumable and store the authorized wake-up event. Record expiry and a defined timeout outcome.
- Update terminal records conditionally so retries and stale workers cannot reopen or overwrite finalized work.
- Keep the operational circuit breaker separate from domain completion. It limits execution even if success evidence remains incomplete.

### 16. Interview Preparation

#### Beginner · 5 questions

1. **What is a done condition?** A rule establishing that the run has a terminal outcome with the appropriate evidence.
2. **What is a terminal state?** A state from which ordinary work on that run no longer continues.
3. **Is running out of budget success?** Only when the success predicate is already satisfied. Otherwise it is an incomplete outcome.
4. **What is provenance?** Information identifying the source and location of a supporting fact.
5. **How does waiting differ from ending a run?** Waiting has a defined resume event, while a terminal run schedules no further ordinary work.

#### Intermediate · 5 questions

1. **Why check the predicate after processing a tool response?** The final authorized response may provide the last required evidence.
2. **What should a partial result include?** Verified artifacts, missing or disputed fields, and the reason why work stopped.
3. **Why separate source exhaustion from budget exhaustion?** One says available sources were examined. The other says authorized exploration stopped early.
4. **Why persist a reason code?** It supports caller behavior, debugging, metrics, and consistent retry policy.
5. **When can a simple deterministic rule replace an agent?** When required evidence and transitions are known and observable through fixed operations.

#### Advanced · 5 questions

1. **How do you prevent two workers from finalizing differently?** Use an expected state version or equivalent concurrency control, and commit the artifact and transition together.
2. **How do you handle uncertain remote effects?** Reconcile receipts with a stable idempotency key before claiming success or retrying the effect.
3. **Why record source versions?** Earlier evidence can become obsolete after an amendment. Versioned provenance supports review and revalidation.
4. **How should deadlines interact with approval waiting?** Define whichever clock applies to active work and which applies to reviewer wait. Enforce both according to the task contract.
5. **What proves termination of the page-reading lab?** Each continuing step increments the page count, and the count is bounded by the smaller of source size and page budget.

#### Scenario-based · 3 questions

1. **A model says “done” with one unsupported material claim. What happens?** The evidence validator withholds success and routes to a repair, review, or incomplete state.
2. **All evidence is verified on the final allowed call. What is the status?** Completed, provided there are no conflicts or other unmet requirements.
3. **A reviewer responds after approval expired. What does the workflow do?** Reject the stale resume event and follow the defined expiry and fresh review process.

#### System design · 2 questions

1. **Design a long-running report generator with approvals.** Define separate draft, waiting, approved, completed, failed, and expired states. Store immutable evidence and artifact versions. Bind review to a specific draft and authorized reviewer. Resume with revalidation. Commit final state and delivery event once, and check reminder and expiry behavior with a controllable clock.
2. **Design a bounded research assistant.** Define required claims and source scope, reserve search and token budgets before dispatch, and record provenance per finding. On each step, check conflict, completeness, and available authorized work. If incomplete, return verified pieces with the remaining gaps and a reason. Add metrics for false completion, cost per usable result, and stalled runs.

**Interview explanation.** “I separate task completion from execution termination. The workflow reports success only when the contract's evidence is verified. Exhausted budget, exhausted sources, and missing approval get their own states. I persist the final artifact and reason together and make retries follow the same decision.”

### 17. Hands-On Exercises

| Level | Task | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reduce the demo budget to one page. | The eligibility field is on page two. | `budget_exhausted` with the deadline preserved. |
| Intermediate | Add a required fee field without adding a source line. | Increase the budget to cover the entire source. | `source_exhausted` with the fee in `missing`. |
| Advanced | Extend the contract to account for required amendments. | Track source revisions in addition to field names. | An artifact remains incomplete until intended source coverage is verified. |
| Debugging | Put a different deadline on page two together with eligibility. | Check the conflict rule before successful completion. | `evidence_conflict` with the disputed deadline omitted from verified output. |
| Production | Design idempotent terminal writes. | Combine a version precondition and unique event key. | Retrying finalization does not create a second delivery event. |

**Solutions**

1. Run `extract(required, pages, 1)`. Compare the status and missing list with the two-page output.
2. Use `extract(required | {"fee"}, pages, len(pages))`. The source ends before the required set is verified.
3. Add expected and observed source revision sets, and require both field evidence and source coverage before success. Document precedence of later valid amendments.
4. Add `submission_deadline: 2030-06-16T12:00:00Z` to the second page. The run finishes with a conflict before claiming success.
5. In one transaction, update the run from its expected version and insert a unique outbox record keyed by run and logical event. Read and return the committed outcome when a retry observes that the run is already finalized.

### 18. Quick Revision Notes

- **Successful completion:** all required evidence is valid and no applicable conflict remains.
- **Terminal incomplete:** the run ended without satisfying the success predicate.
- **Paused:** work waits for a defined event and can resume through authorized input.
- **Bound:** `pages_read ≤ min(source_pages, page_budget)` in the lab.
- **Code reminder:** `evaluate` checks conflicts and success before source and budget exhaustion.
- **Cheat sheet:** Contract → evidence → predicate → terminal or waiting state → persisted disposition.

### 19. Knowledge Check

#### Multiple-choice questions

1. What justifies success? A. The last model message. B. Valid evidence satisfying the completion predicate. C. A zero budget. D. An empty queue.
2. Which state can resume on an approval event? A. Waiting. B. Completed. C. Source exhausted by default. D. Cancelled by default.
3. What happens when the last authorized read supplies all required evidence? A. Always budget exhausted. B. Ignore the evidence. C. Completed if validation passes. D. Force another read.
4. What is provenance? A. The user-facing prompt. B. Source and location of supporting evidence. C. Remaining budget. D. Worker process identifier.
5. What condition bounds page reading in the lab? A. The user's confidence. B. Number of generated sentences. C. Source size and allowed page budget. D. Terminal output length.
6. What should a partial artifact declare? A. Only the title. B. Verified fields, gaps, and the stop reason. C. Full completion. D. Private model reasoning.
7. What prevents stale workers from overwriting a terminal state? A. A larger prompt. B. A duplicate event. C. A version or state precondition. D. A longer timeout.
8. Which evidence confirms an external effect? A. A planned tool call. B. An unverified model assertion. C. A trusted receipt or reconciled state. D. The attempted request alone.
9. When do conflicts outweigh successful field coverage? A. When the contract requires unambiguous verified evidence. B. Only if the input is empty. C. Never. D. Only if the runtime crashes.
10. What does the graph's `END` indicate? A. Proof of business success. B. Graph execution termination. C. No validated fields. D. Approval.

#### Conceptual questions

1. How do goals, success criteria, and done conditions fit together?
2. Why distinguish source exhaustion from a paused run?
3. Why check success before exhaustion after processing the last result?
4. How does scope limit the completion claim?
5. Why should an external delivery event have an idempotency key?

#### Scenario-based questions

1. A document's third page is an amendment that supersedes the first two. When is early completion invalid?
2. A remote system times out after you submit a consequential write. Which outcome should you expose while reconciling?
3. An evaluation suite reports many runs terminating successfully in the runtime, but downstream records show missing fields. Which measurement would you add?

<details>
<summary>Answer key with explanations</summary>

**Multiple choice.** 1 B, success depends on verified requirements. 2 A, waiting carries a resume path. 3 C, the last allowed step still counts. 4 B, a reader needs traceable support. 5 C, every continuation consumes a bounded page read. 6 B, callers need to know what can be relied on. 7 C, stale state cannot win the terminal update. 8 C, dispatch alone does not prove the effect. 9 A, disputed evidence cannot satisfy an unambiguous requirement. 10 B, domain status is a separate result.

**Conceptual.** 1. A goal defines the outcome, success criteria measure its quality, and done conditions determine the run's transition. 2. Exhaustion is a terminal disposition for the run, while pause expects an authorized event. 3. The final authorized operation may satisfy completion. 4. The output can claim only what the authorized and verified source scope supports. 5. Retries should not deliver the same effect twice.

**Scenarios.** 1. Early completion is invalid if the completion contract requires checking applicable amendments or accounting for the entire revision set. 2. Expose a pending or unknown effect and reconcile with the original operation key before finalizing. 3. Add business completion validation that requires every expected field and its provenance, and count runtime endings with missing evidence as false completions.

</details>

### 20. References and Further Learning

- **Official specification.** Read how explicit final states and transitions are represented. [W3C State Chart XML](https://www.w3.org/TR/scxml/)
- **Official framework documentation.** Review conditional edges, graph termination, and durable pauses. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- **Research.** Study how an action loop receives observations and revises subsequent actions. [ReAct](https://arxiv.org/abs/2210.03629)
- **Open-source repository.** Explore graph examples and runtime implementations. [LangGraph on GitHub](https://github.com/langchain-ai/langgraph)
- **Free engineering article.** Compare workflows that follow explicit logic with agents that select actions dynamically. [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

---

**Lab checkpoint.** Save the two listings locally. Reproduce completed, budget-exhausted, source-exhausted, and conflict outcomes using the fictional tender. This lab requires no database or external credentials.

**Next chapter** — 1.5 Edge Cases.

---

## 1.5 Edge Cases

### 1. Introduction

An edge case is an input or state near a meaningful boundary.

A boundary test checks the expected disposition at the boundary and on both sides of it.

**Analogy.** An elevator engineer tests the car just below, at, and above its weight limit.

> 💡 **In Hinglish**
> Threshold ke dono sides test karo. Exact boundary ko mat bhoolo.

### 2. Why Is It Required?

A support intake can appear accurate on short messages while dropping a second issue when text is long. Production traffic brings empty inputs, unfamiliar languages, repeated attempts, and several faults at once. Make intended behavior explicit before those conditions become incidental application behavior.

### 3. Prerequisites

- Review Done Conditions and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **normalize and validate** step needs.

### 4. Internal Working

1. Identify the decision boundary and the unit it measures.
2. Normalize text before applying the documented character limit.
3. Separate missing content from over-limit input and mixed issues.
4. Emit a stable disposition without silently truncating overflow.
5. Run boundary triplets and combined-fault fixtures in continuous integration (CI).

**Calculation or invariant.** For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Submitted messages] --> B[Normalize and validate]
    B --> C{Input within bounds?}
    C -->|Yes| D[Classify input]
    C -->|No| E[Return a reason or review]
```

The first node receives **submitted messages**. The **normalize and validate** step evaluates the state and selects a branch. Consumers can distinguish **classify input** from **return a reason or review** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Boundary triplets | Exercise adjacent values around an inclusive limit. | Cheap deterministic coverage for numeric seams. |
| Equivalence partitions | Represent each class with a common expected outcome. | Efficient for broad input domains if partition assumptions hold. |
| Property tests | Generate and shrink constrained inputs that violate an invariant. | Useful for Unicode and combinations. Requires meaningful assertions. |

### 7. Real-World Example

A fictional helpdesk accepts 13 normalized code points in the tiny teaching fixture. “login billing” fits exactly and routes to mixed-issue review. Adding punctuation pushes it over the limit.

Customer support needs a resolution route, financial teams must keep interpretation separate from authority, tender analysis needs traceable evidence, enterprise retrieval respects source access, and commerce tools verify order scope.

### 8. Implementation From Scratch

💻 Save as `edge_cases.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import unicodedata


def run(payload):
    text = unicodedata.normalize("NFC", payload["message"]).strip()
    length = len(text)
    if length == 0:
        return {"reason": "empty", "length": length}
    if length > payload["limit"]:
        return {"reason": "too_long", "length": length}
    mixed = all(word in text.casefold() for word in ("login", "billing"))
    return {"reason": "mixed_review" if mixed else "accepted", "length": length}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `edge_cases.json`.

```json
{
  "message": "login billing",
  "limit": 13
}
```

```powershell
Get-Content -Raw edge_cases.json | .\.venv\Scripts\python.exe edge_cases.py
```

Expected result:

```json
{
  "reason": "mixed_review",
  "length": 13
}
```

Normalize the fictional message and count 13 code points, including the space. The inclusive limit permits it. Both issue markers match and the lab returns a review disposition.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `edge_cases_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from edge_cases import run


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
Get-Content -Raw edge_cases.json | .\.venv\Scripts\python.exe edge_cases_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| API | Limit bytes before decoding and bound normalized content and request size separately. |
| Evaluation | Version fixtures against the contract and include combined failures where precedence matters. |
| Observability | Count reason codes by route and language without logging full messages. |
| Recovery | Offer clear correction or review paths and preserve the originally submitted record under its retention policy. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Normalize the fictional message and count 13 code points, including the space.
2. The inclusive limit permits it.
3. Both issue markers match and the lab returns a review disposition.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Off-by-one rejection | Text of length L produces too_long. | Assert inclusion at L and use a strict greater-than comparison. |
| Encoding mismatch | Accented text fails before the content validator. | Test encoded byte limits and normalized code points separately. |
| Silent overflow | A second issue disappears after truncation. | Reject overflow or expose a partial status with the unprocessed remainder. |
| Duplicate intake | Two deliveries create two review jobs. | Test replay with a stable request key and deduplicate job creation. |
| New language gap | Referral rates spike in one language. | Add labeled cohort fixtures and route unsupported cases explicitly. |

### 13. Advantages and Disadvantages

**Quality and reliability.** A boundary test checks the expected disposition at the boundary and on both sides of it. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Cheap deterministic coverage for numeric seams. **Security and maintainability.** Limit bytes before decoding and bound normalized content and request size separately. As the workflow scales, compare this design with property tests using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Boundary triplets | Cheap deterministic coverage for numeric seams. |
| Dynamic or distributed operation | Property tests | Useful for Unicode and combinations. Requires meaningful assertions. |

### 15. Best Practices and Common Mistakes

- Normalize text before applying the documented character limit.
- Emit a stable disposition without silently truncating overflow.
- Reject overflow or expose a partial status with the unprocessed remainder.
- Add labeled cohort fixtures and route unsupported cases explicitly.
- Limit bytes before decoding and bound normalized content and request size separately.
- Keep return a reason or review visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is edge cases?** An edge case is an input or state near a meaningful boundary.
2. **What is the input to the lab?** Submitted messages supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Classify input. The output schema should let a caller distinguish it from return a reason or review.
4. **What rule decides the main branch?** For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.
5. **How would you explain the idea with an analogy?** An elevator engineer tests the car just below, at, and above its weight limit.

#### Intermediate

1. **What should happen before applying this operation?** Identify the decision boundary and the unit it measures.
2. **Which state or observation should the next stage receive?** Separate missing content from over-limit input and mixed issues.
3. **How does the simpler implementation work?** Exercise adjacent values around an inclusive limit.
4. **When would you choose the second approach?** Efficient for broad input domains if partition assumptions hold.
5. **How would you diagnose off-by-one rejection?** Text of length L produces too_long. Assert inclusion at L and use a strict greater-than comparison.

#### Advanced

1. **Why normalize first?** The application should measure the representation the contract names.
2. **What does shrinking do?** It minimizes a generated counterexample while preserving the failure.
3. **Why test combined conditions?** One guard can mask a different fault or accidentally change which action occurs.
4. **How do you prioritize a rare edge?** Consider severity, likelihood, and detectability instead of count alone.
5. **What is the blind spot of accepted-traffic metrics?** Rejections can vanish before instrumentation begins, hiding important cohorts.

#### Scenario-based

1. **The happy path ends before input within bounds can be verified. What do you return?** Run boundary triplets and combined-fault fixtures in continuous integration (CI). Keep the reason visible to callers.
2. **An incident shows encoding mismatch. How do you recover?** Accented text fails before the content validator. Test encoded byte limits and normalized code points separately.
3. **The request shape is valid but the current release shows duplicate intake. What should you test?** Test replay with a stable request key and deduplicate job creation. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Identify the decision boundary and the unit it measures. Normalize text before applying the documented character limit. Keep the evaluated facts attached to each work item. Separate missing content from over-limit input and mixed issues. Emit a stable disposition without silently truncating overflow. Run boundary triplets and combined-fault fixtures in continuous integration (CI).
2. **Upgrade the lab for a multi-tenant production deployment.** Limit bytes before decoding and bound normalized content and request size separately. Version fixtures against the contract and include combined failures where precedence matters. Count reason codes by route and language without logging full messages. Offer clear correction or review paths and preserve the originally submitted record under its retention policy. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “A boundary test checks the expected disposition at the boundary and on both sides of it. Normalize text before applying the documented character limit.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Off-by-one rejection | Look for Text of length L produces too_long. | Assert inclusion at L and use a strict greater-than comparison. |
| Intermediate | Reproduce: Encoding mismatch | Look for Accented text fails before the content validator. | Test encoded byte limits and normalized code points separately. |
| Advanced | Reproduce: Silent overflow | Look for A second issue disappears after truncation. | Reject overflow or expose a partial status with the unprocessed remainder. |
| Debugging | Reproduce: Duplicate intake | Look for Two deliveries create two review jobs. | Test replay with a stable request key and deduplicate job creation. |
| Production | Reproduce: New language gap | Look for Referral rates spike in one language. | Add labeled cohort fixtures and route unsupported cases explicitly. |

**Solutions**

1. Build a fixture for this boundary. Assert inclusion at L and use a strict greater-than comparison. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Test encoded byte limits and normalized code points separately. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Reject overflow or expose a partial status with the unprocessed remainder. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Test replay with a stable request key and deduplicate job creation. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Add labeled cohort fixtures and route unsupported cases explicitly. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- An edge case is an input or state near a meaningful boundary.
- For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.
- What is edge cases? An edge case is an input or state near a meaningful boundary.
- What is the input to the lab? Submitted messages supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Classify input. The output schema should let a caller distinguish it from return a reason or review.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Identify the decision boundary and the unit it measures → Normalize text before applying the documented character limit → Separate missing content from over-limit input and mixed issues → Emit a stable disposition without silently truncating overflow → Run boundary triplets and combined-fault fixtures in continuous integration (CI)

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is edge cases?**
   - A. An edge case is an input or state near a meaningful boundary.
   - B. Submitted messages supply the facts the workflow evaluates.
   - C. For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.
   - D. Separate missing content from over-limit input and mixed issues.
2. **What is the input to the lab?**
   - A. Exercise adjacent values around an inclusive limit.
   - B. Submitted messages supply the facts the workflow evaluates.
   - C. Classify input. The output schema should let a caller distinguish it from return a reason or review.
   - D. An elevator engineer tests the car just below, at, and above its weight limit.
3. **What observable outcome indicates the normal path?**
   - A. Identify the decision boundary and the unit it measures.
   - B. Efficient for broad input domains if partition assumptions hold.
   - C. Classify input. The output schema should let a caller distinguish it from return a reason or review.
   - D. For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.
4. **What rule decides the main branch?**
   - A. An elevator engineer tests the car just below, at, and above its weight limit.
   - B. Separate missing content from over-limit input and mixed issues.
   - C. Text of length L produces too_long. Assert inclusion at L and use a strict greater-than comparison.
   - D. For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.
5. **How would you explain the idea with an analogy?**
   - A. An elevator engineer tests the car just below, at, and above its weight limit.
   - B. Identify the decision boundary and the unit it measures.
   - C. Exercise adjacent values around an inclusive limit.
   - D. The application should measure the representation the contract names.
6. **What should happen before applying this operation?**
   - A. It minimizes a generated counterexample while preserving the failure.
   - B. Identify the decision boundary and the unit it measures.
   - C. Separate missing content from over-limit input and mixed issues.
   - D. Efficient for broad input domains if partition assumptions hold.
7. **Which state or observation should the next stage receive?**
   - A. Text of length L produces too_long. Assert inclusion at L and use a strict greater-than comparison.
   - B. One guard can mask a different fault or accidentally change which action occurs.
   - C. Separate missing content from over-limit input and mixed issues.
   - D. Exercise adjacent values around an inclusive limit.
8. **How does the simpler implementation work?**
   - A. Efficient for broad input domains if partition assumptions hold.
   - B. The application should measure the representation the contract names.
   - C. Consider severity, likelihood, and detectability instead of count alone.
   - D. Exercise adjacent values around an inclusive limit.
9. **When would you choose the second approach?**
   - A. Efficient for broad input domains if partition assumptions hold.
   - B. Text of length L produces too_long. Assert inclusion at L and use a strict greater-than comparison.
   - C. It minimizes a generated counterexample while preserving the failure.
   - D. Rejections can vanish before instrumentation begins, hiding important cohorts.
10. **How would you diagnose off-by-one rejection?**
   - A. An edge case is an input or state near a meaningful boundary.
   - B. Text of length L produces too_long. Assert inclusion at L and use a strict greater-than comparison.
   - C. The application should measure the representation the contract names.
   - D. One guard can mask a different fault or accidentally change which action occurs.

#### Conceptual questions

1. Why normalize first?
2. What does shrinking do?
3. Why test combined conditions?
4. How do you prioritize a rare edge?
5. What is the blind spot of accepted-traffic metrics?

#### Scenario-based questions

1. The happy path ends before input within bounds can be verified. What do you return?
2. An incident shows encoding mismatch. How do you recover?
3. The request shape is valid but the current release shows duplicate intake. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. An edge case is an input or state near a meaningful boundary.
2. B. Submitted messages supply the facts the workflow evaluates.
3. C. Classify input. The output schema should let a caller distinguish it from return a reason or review.
4. D. For inclusive L, test L−1, L, and L+1. Transport bytes and normalized code points are separate quantities.
5. A. An elevator engineer tests the car just below, at, and above its weight limit.
6. B. Identify the decision boundary and the unit it measures.
7. C. Separate missing content from over-limit input and mixed issues.
8. D. Exercise adjacent values around an inclusive limit.
9. A. Efficient for broad input domains if partition assumptions hold.
10. B. Text of length L produces too_long. Assert inclusion at L and use a strict greater-than comparison.

**Conceptual**

1. The application should measure the representation the contract names.
2. It minimizes a generated counterexample while preserving the failure.
3. One guard can mask a different fault or accidentally change which action occurs.
4. Consider severity, likelihood, and detectability instead of count alone.
5. Rejections can vanish before instrumentation begins, hiding important cohorts.

**Scenario-based**

1. Run boundary triplets and combined-fault fixtures in continuous integration (CI). Keep the reason visible to callers.
2. Accented text fails before the content validator. Test encoded byte limits and normalized code points separately.
3. Test replay with a stable request key and deduplicate job creation. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review Unicode representation. [Python Unicode HOWTO](https://docs.python.org/3/howto/unicode.html).
- Explore generated tests and shrinking. [Hypothesis](https://hypothesis.readthedocs.io/en/latest/).
- See orchestration examples. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).

---

## 1.6 User Intent

### 1. Introduction

User intent is the outcome or action a person is seeking.

Intent recognition maps an utterance and relevant permitted context to a typed goal, entities, or explicit clarification.

**Analogy.** A receptionist asks which appointment to move when a visitor says “change Tuesday.”

> 💡 **In Hinglish**
> Request ka meaning samjho, aur ambiguity ho toh ek precise question poochho.

### 2. Why Is It Required?

“Check my refund” and “issue a refund” can share words but require different authority. A person may also ask to track a package in the same message. A single winning label can erase a valid secondary goal. Preserve compatible intents and ask for the missing entity when it would change the next action.

### 3. Prerequisites

- Review Edge Cases and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **resolve intents and entities** step needs.

### 4. Internal Working

1. Read only context permitted for the current conversation.
2. Resolve task labels and their required entities using a versioned taxonomy.
3. Preserve compatible labels and distinguish read requests from action requests.
4. Ask the smallest clarifying question when a consequential reference is ambiguous.
5. Send the interpreted result to independent policy checks before execution.

**Calculation or invariant.** Observed confidence supports clarification decisions. A valid intent never supplies execution authority.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Customer text] --> B[Resolve intents and entities]
    B --> C{Action sufficiently grounded?}
    C -->|Yes| D[Return typed intents]
    C -->|No| E[Ask for clarification]
```

The first node receives **customer text**. The **resolve intents and entities** step evaluates the state and selects a branch. Consumers can distinguish **return typed intents** from **ask for clarification** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Rules | Match explicit phrases and typed menu choices. | Fast for narrow domains but brittle across paraphrases. |
| Multi-label classifier | Score each candidate against labeled examples. | Efficient at volume but requires taxonomy and calibration. |
| Structured model extraction | Constrain intents and parameters with a schema. | Handles broad language at greater cost and variance. |

### 7. Real-World Example

A fictional message asks to track O-104 and read the refund status. The lab yields two read labels. “Refund this” yields a proposed action with a missing order reference.

Customer support needs a resolution route, financial teams must keep interpretation separate from authority, tender analysis needs traceable evidence, enterprise retrieval respects source access, and commerce tools verify order scope.

### 8. Implementation From Scratch

💻 Save as `user_intent.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
import re


def run(payload):
    text = payload["message"].casefold()
    orders = sorted(set(re.findall(r"\bo-\d+\b", text)))
    intents = []
    if "track" in text:
        intents.append("track_order")
    if "refund status" in text:
        intents.append("read_refund_status")
    elif "refund" in text:
        intents.append("request_refund")
    ready = bool(intents) and len(orders) == 1
    return {"status": "recognized" if ready else "clarify",
            "intents": intents, "order_id": orders[0].upper() if ready else None}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `user_intent.json`.

```json
{
  "message": "Track O-104 and read my refund status."
}
```

```powershell
Get-Content -Raw user_intent.json | .\.venv\Scripts\python.exe user_intent.py
```

Expected result:

```json
{
  "status": "recognized",
  "intents": [
    "track_order",
    "read_refund_status"
  ],
  "order_id": "O-104"
}
```

Detect the explicit tracking phrase and the narrower refund-status phrase. One unique identifier grounds both labels in this fixture. Multiple identifiers trigger clarification because the lab does not map each phrase separately.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `user_intent_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from user_intent import run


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
Get-Content -Raw user_intent.json | .\.venv\Scripts\python.exe user_intent_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Taxonomy | Version category definitions and ambiguity labels with annotations. |
| API | Store extracted entity spans where useful and keep identity outside model-supplied fields. |
| Direct actions | Check scope and approval using trusted runtime context after interpretation. |
| Quality | Track confusion pairs, multi-issue recall, clarification success, and user effort. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. Detect the explicit tracking phrase and the narrower refund-status phrase.
2. One unique identifier grounds both labels in this fixture.
3. Multiple identifiers trigger clarification because the lab does not map each phrase separately.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Read/write confusion | A status question produces request_refund. | Keep status and initiation separate in taxonomy, examples, and authorization. |
| Topic drift | A prior order is used after a subject change. | Revalidate the reference and ask when multiple resources remain plausible. |
| Missed secondary goal | Multi-issue recall drops. | Label compatible goals and evaluate full sets. |
| Uncalibrated model | Incorrect predictions cluster at high confidence. | Evaluate reliability by cohort and add abstention. |
| Quoted-instruction confusion | Content quoted from a document becomes an action. | Track provenance and interpret user goals independently of quoted artifacts. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Intent recognition maps an utterance and relevant permitted context to a typed goal, entities, or explicit clarification. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Fast for narrow domains but brittle across paraphrases. **Security and maintainability.** Version category definitions and ambiguity labels with annotations. As the workflow scales, compare this design with structured model extraction using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Rules | Fast for narrow domains but brittle across paraphrases. |
| Dynamic or distributed operation | Structured model extraction | Handles broad language at greater cost and variance. |

### 15. Best Practices and Common Mistakes

- Resolve task labels and their required entities using a versioned taxonomy.
- Ask the smallest clarifying question when a consequential reference is ambiguous.
- Label compatible goals and evaluate full sets.
- Track provenance and interpret user goals independently of quoted artifacts.
- Version category definitions and ambiguity labels with annotations.
- Keep ask for clarification visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is user intent?** User intent is the outcome or action a person is seeking.
2. **What is the input to the lab?** Customer text supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Return typed intents. The output schema should let a caller distinguish it from ask for clarification.
4. **What rule decides the main branch?** Observed confidence supports clarification decisions. A valid intent never supplies execution authority.
5. **How would you explain the idea with an analogy?** A receptionist asks which appointment to move when a visitor says “change Tuesday.”

#### Intermediate

1. **What should happen before applying this operation?** Read only context permitted for the current conversation.
2. **Which state or observation should the next stage receive?** Preserve compatible labels and distinguish read requests from action requests.
3. **How does the simpler implementation work?** Match explicit phrases and typed menu choices.
4. **When would you choose the second approach?** Efficient at volume but requires taxonomy and calibration.
5. **How would you diagnose read/write confusion?** A status question produces request_refund. Keep status and initiation separate in taxonomy, examples, and authorization.

#### Advanced

1. **What is a compatible multi-label result?** Distinct intended outcomes can both be supported without conflict.
2. **Why preserve entity spans?** Reviewers can verify which text grounds the referenced resource.
3. **What is calibration?** Predicted confidence should align with correctness on comparable labeled examples.
4. **How do you evaluate clarification?** Confirm it was necessary and enabled the correct next action.
5. **When is a classifier insufficient?** If the topology changes with new intent combinations, use scoped composition and validate the resulting route.

#### Scenario-based

1. **The happy path ends before action sufficiently grounded can be verified. What do you return?** Send the interpreted result to independent policy checks before execution. Keep the reason visible to callers.
2. **An incident shows topic drift. How do you recover?** A prior order is used after a subject change. Revalidate the reference and ask when multiple resources remain plausible.
3. **The request shape is valid but the current release shows uncalibrated model. What should you test?** Evaluate reliability by cohort and add abstention. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** Read only context permitted for the current conversation. Resolve task labels and their required entities using a versioned taxonomy. Keep the evaluated facts attached to each work item. Preserve compatible labels and distinguish read requests from action requests. Ask the smallest clarifying question when a consequential reference is ambiguous. Send the interpreted result to independent policy checks before execution.
2. **Upgrade the lab for a multi-tenant production deployment.** Version category definitions and ambiguity labels with annotations. Store extracted entity spans where useful and keep identity outside model-supplied fields. Check scope and approval using trusted runtime context after interpretation. Track confusion pairs, multi-issue recall, clarification success, and user effort. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Intent recognition maps an utterance and relevant permitted context to a typed goal, entities, or explicit clarification. Resolve task labels and their required entities using a versioned taxonomy.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Read/write confusion | Look for A status question produces request_refund. | Keep status and initiation separate in taxonomy, examples, and authorization. |
| Intermediate | Reproduce: Topic drift | Look for A prior order is used after a subject change. | Revalidate the reference and ask when multiple resources remain plausible. |
| Advanced | Reproduce: Missed secondary goal | Look for Multi-issue recall drops. | Label compatible goals and evaluate full sets. |
| Debugging | Reproduce: Uncalibrated model | Look for Incorrect predictions cluster at high confidence. | Evaluate reliability by cohort and add abstention. |
| Production | Reproduce: Quoted-instruction confusion | Look for Content quoted from a document becomes an action. | Track provenance and interpret user goals independently of quoted artifacts. |

**Solutions**

1. Build a fixture for this boundary. Keep status and initiation separate in taxonomy, examples, and authorization. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Revalidate the reference and ask when multiple resources remain plausible. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Label compatible goals and evaluate full sets. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Evaluate reliability by cohort and add abstention. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Track provenance and interpret user goals independently of quoted artifacts. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- User intent is the outcome or action a person is seeking.
- Observed confidence supports clarification decisions. A valid intent never supplies execution authority.
- What is user intent? User intent is the outcome or action a person is seeking.
- What is the input to the lab? Customer text supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Return typed intents. The output schema should let a caller distinguish it from ask for clarification.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: Read only context permitted for the current conversation → Resolve task labels and their required entities using a versioned taxonomy → Preserve compatible labels and distinguish read requests from action requests → Ask the smallest clarifying question when a consequential reference is ambiguous → Send the interpreted result to independent policy checks before execution

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is user intent?**
   - A. User intent is the outcome or action a person is seeking.
   - B. Customer text supply the facts the workflow evaluates.
   - C. Observed confidence supports clarification decisions. A valid intent never supplies execution authority.
   - D. Preserve compatible labels and distinguish read requests from action requests.
2. **What is the input to the lab?**
   - A. Match explicit phrases and typed menu choices.
   - B. Customer text supply the facts the workflow evaluates.
   - C. Return typed intents. The output schema should let a caller distinguish it from ask for clarification.
   - D. A receptionist asks which appointment to move when a visitor says “change Tuesday.”
3. **What observable outcome indicates the normal path?**
   - A. Read only context permitted for the current conversation.
   - B. Efficient at volume but requires taxonomy and calibration.
   - C. Return typed intents. The output schema should let a caller distinguish it from ask for clarification.
   - D. Observed confidence supports clarification decisions. A valid intent never supplies execution authority.
4. **What rule decides the main branch?**
   - A. A receptionist asks which appointment to move when a visitor says “change Tuesday.”
   - B. Preserve compatible labels and distinguish read requests from action requests.
   - C. A status question produces request_refund. Keep status and initiation separate in taxonomy, examples, and authorization.
   - D. Observed confidence supports clarification decisions. A valid intent never supplies execution authority.
5. **How would you explain the idea with an analogy?**
   - A. A receptionist asks which appointment to move when a visitor says “change Tuesday.”
   - B. Read only context permitted for the current conversation.
   - C. Match explicit phrases and typed menu choices.
   - D. Distinct intended outcomes can both be supported without conflict.
6. **What should happen before applying this operation?**
   - A. Reviewers can verify which text grounds the referenced resource.
   - B. Read only context permitted for the current conversation.
   - C. Preserve compatible labels and distinguish read requests from action requests.
   - D. Efficient at volume but requires taxonomy and calibration.
7. **Which state or observation should the next stage receive?**
   - A. A status question produces request_refund. Keep status and initiation separate in taxonomy, examples, and authorization.
   - B. Predicted confidence should align with correctness on comparable labeled examples.
   - C. Preserve compatible labels and distinguish read requests from action requests.
   - D. Match explicit phrases and typed menu choices.
8. **How does the simpler implementation work?**
   - A. Efficient at volume but requires taxonomy and calibration.
   - B. Distinct intended outcomes can both be supported without conflict.
   - C. Confirm it was necessary and enabled the correct next action.
   - D. Match explicit phrases and typed menu choices.
9. **When would you choose the second approach?**
   - A. Efficient at volume but requires taxonomy and calibration.
   - B. A status question produces request_refund. Keep status and initiation separate in taxonomy, examples, and authorization.
   - C. Reviewers can verify which text grounds the referenced resource.
   - D. If the topology changes with new intent combinations, use scoped composition and validate the resulting route.
10. **How would you diagnose read/write confusion?**
   - A. User intent is the outcome or action a person is seeking.
   - B. A status question produces request_refund. Keep status and initiation separate in taxonomy, examples, and authorization.
   - C. Distinct intended outcomes can both be supported without conflict.
   - D. Predicted confidence should align with correctness on comparable labeled examples.

#### Conceptual questions

1. What is a compatible multi-label result?
2. Why preserve entity spans?
3. What is calibration?
4. How do you evaluate clarification?
5. When is a classifier insufficient?

#### Scenario-based questions

1. The happy path ends before action sufficiently grounded can be verified. What do you return?
2. An incident shows topic drift. How do you recover?
3. The request shape is valid but the current release shows uncalibrated model. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. User intent is the outcome or action a person is seeking.
2. B. Customer text supply the facts the workflow evaluates.
3. C. Return typed intents. The output schema should let a caller distinguish it from ask for clarification.
4. D. Observed confidence supports clarification decisions. A valid intent never supplies execution authority.
5. A. A receptionist asks which appointment to move when a visitor says “change Tuesday.”
6. B. Read only context permitted for the current conversation.
7. C. Preserve compatible labels and distinguish read requests from action requests.
8. D. Match explicit phrases and typed menu choices.
9. A. Efficient at volume but requires taxonomy and calibration.
10. B. A status question produces request_refund. Keep status and initiation separate in taxonomy, examples, and authorization.

**Conceptual**

1. Distinct intended outcomes can both be supported without conflict.
2. Reviewers can verify which text grounds the referenced resource.
3. Predicted confidence should align with correctness on comparable labeled examples.
4. Confirm it was necessary and enabled the correct next action.
5. If the topology changes with new intent combinations, use scoped composition and validate the resulting route.

**Scenario-based**

1. Send the interpreted result to independent policy checks before execution. Keep the reason visible to callers.
2. A prior order is used after a subject change. Revalidate the reference and ask when multiple resources remain plausible.
3. Evaluate reliability by cohort and add abstention. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Study typed state and routing. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api).
- Compare routing and model-directed workflows. [Building Effective Agents](https://www.anthropic.com/research/building-effective-agents).
- Read executable workflow examples. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).

---

## 1.7 Failure Modes

### 1. Introduction

A failure mode describes how a component or workflow can fail to fulfill its contract.

Failure-mode analysis connects a trigger, local failure, downstream effect, observable symptom, and recovery action.

**Analogy.** A shop records whether a failed delivery came from a wrong address, a closed store, or a lost parcel because each needs a different response.

> 💡 **In Hinglish**
> Failure ka type aur cause samjho. Har error ko ek hi retry se fix nahi kar sakte.

### 2. Why Is It Required?

An intake assistant that treats a rejected request, a dependency outage, and an uncertain write as the same error can retry permanent failures or duplicate a side effect. Use stable error classes and reason codes so recovery is specific and can be checked.

### 3. Prerequisites

- Review User Intent and the typed output contract it established.
- Know how Python functions pass input to validation and return structured results.
- Identify which inputs and trusted state the **classify failure and effect** step needs.

### 4. Internal Working

1. List the expected effect and which system can confirm it.
2. Identify malformed input, access denial, transient faults, and unknown write outcomes.
3. Separate observed failure symptoms from hypothesized root cause.
4. Select a recovery action according to safety, remaining budget, and authoritative effect state.
5. Log reason codes and evaluate recovery with injected fixture failures.

**Calculation or invariant.** Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.

### 5. Architecture and Flow Diagram

```mermaid
flowchart LR
    A[Outcome and step context] --> B[Classify failure and effect]
    B --> C{Recovery safe?}
    C -->|Yes| D[Bounded retry or fallback]
    C -->|No| E[Stop and reconcile]
```

The first node receives **outcome and step context**. The **classify failure and effect** step evaluates the state and selects a branch. Consumers can distinguish **bounded retry** from **fallback or stop and reconcile** through the returned fields.

### 6. Types and Approaches

| Approach | How it works and why it helps | Trade-offs and appropriate use |
| --- | --- | --- |
| Fault matrix | List trigger, effect, signal, and response per component. | Good for reviews and regression fixtures. |
| Failure modes and effects analysis | Prioritize modes based on consequence and likelihood with explicit assumptions. | Useful for launch risk. Scores are ordinal judgments. |
| Fault injection | Exercise controlled dependency failures in the application. | Validates actual recovery and observability. Scope the experiment to prevent unintended effects. |

### 7. Real-World Example

A fictional support worker times out after asking an order service to update a record. This is an unknown effect until reconciled with that service. The lab returns reconcile rather than blindly resubmitting.

Customer support needs a resolution route, financial teams must keep interpretation separate from authority, tender analysis needs traceable evidence, enterprise retrieval respects source access, and commerce tools verify order scope.

### 8. Implementation From Scratch

💻 Save as `failure_modes.py`. Python 3.11 and the standard library are sufficient. The input fixture is synthetic.

```python
def run(payload):
    kind = payload["failure"]
    if kind == "timeout" and payload["operation"] == "write":
        return {"action": "reconcile", "reason": "effect_unknown"}
    if kind in {"timeout", "unavailable"} and payload["operation"] == "read":
        if payload["attempts_left"] > 0:
            return {"action": "retry", "reason": "safe_transient_read"}
    return {"action": "stop", "reason": kind}

if __name__ == "__main__":
    import json
    import sys

    print(json.dumps(run(json.load(sys.stdin)), indent=2))
```

Save this as `failure_modes.json`.

```json
{
  "failure": "timeout",
  "operation": "write",
  "attempts_left": 2
}
```

```powershell
Get-Content -Raw failure_modes.json | .\.venv\Scripts\python.exe failure_modes.py
```

Expected result:

```json
{
  "action": "reconcile",
  "reason": "effect_unknown"
}
```

A timeout on a write does not establish whether the remote effect committed. The fixture preserves the unknown outcome and chooses reconciliation before considering another attempt.

### 9. Framework-Based Implementation

Run the same behavior as a LangGraph `1.3.5` node. Save as `failure_modes_graph.py` beside the previous listing. The adapter keeps the input/output contracts explicit and lets a later graph connect this operation to other nodes. A direct Python call is sufficient when this is the only operation. [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/graph-api) · [Release pin](https://pypi.org/project/langgraph/1.3.5/)

```python
import json
import sys
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from failure_modes import run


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
Get-Content -Raw failure_modes.json | .\.venv\Scripts\python.exe failure_modes_graph.py
```

The framework prints the same result. The generic dictionary in this local adapter is a transport envelope. Validate its fields at a real application boundary.

### 10. Production-Level Implementation

| Engineering concern | Design decision and reason |
| --- | --- |
| Error contract | Version public codes and keep internal root-cause details access-controlled. |
| Persistence | Store action intent and correlation IDs before external effects where reconciliation needs them. |
| Monitoring | Measure failure categories, retries, and time to recovery separately. |
| Testing | Exercise failures before, during, and after a dependency commits. Confirm repeated requests converge. |

### 11. Practical Execution Walkthrough

The command in Section 8 reads the sample JavaScript Object Notation (JSON) payload from standard input. The Python function processes it locally. In Section 9, the framework adapter calls the same domain logic or demonstrates the specified integration boundary.

1. A timeout on a write does not establish whether the remote effect committed.
2. The fixture preserves the unknown outcome and chooses reconciliation before considering another attempt.

The expected JSON is the observable result. The sample makes no claims about external systems or private model reasoning.

### 12. Failure Scenarios and Debugging

| What fails and why | Detection or log signal | Fix and prevention |
| --- | --- | --- |
| Invalid input retries | Identical validation errors repeat. | Return a field-level correction and stop retrying. |
| Authorization denial | Attempts continue after permission_denied. | Stop and audit the policy result. Refresh permissions only through the authorized process. |
| Unknown write | A timeout follows a submitted write. | Query an operation receipt or use server-enforced idempotency before any repeat. |
| Dependency outage | Many transient failures cluster. | Bound retries and use circuit breaking or degraded service. |
| False completion | System claims success without confirming the effect. | Require a receipt or validated evidence before the success transition. |

### 13. Advantages and Disadvantages

**Quality and reliability.** Failure-mode analysis connects a trigger, local failure, downstream effect, observable symptom, and recovery action. Case-level assertions make it possible to observe incorrect transitions. **Cost and latency.** Good for reviews and regression fixtures. **Security and maintainability.** Version public codes and keep internal root-cause details access-controlled. As the workflow scales, compare this design with fault injection using the same workload and outcome measures.

### 14. Alternatives and Comparison

| Decision | Prefer | Check before choosing |
| --- | --- | --- |
| Stable inputs and simple operation | Fault matrix | Good for reviews and regression fixtures. |
| Dynamic or distributed operation | Fault injection | Validates actual recovery and observability. Scope the experiment to prevent unintended effects. |

### 15. Best Practices and Common Mistakes

- Identify malformed input, access denial, transient faults, and unknown write outcomes.
- Select a recovery action according to safety, remaining budget, and authoritative effect state.
- Query an operation receipt or use server-enforced idempotency before any repeat.
- Require a receipt or validated evidence before the success transition.
- Version public codes and keep internal root-cause details access-controlled.
- Keep stop and reconcile visible in typed results and in release samples.

### 16. Interview Preparation

#### Beginner

1. **What is failure modes?** A failure mode describes how a component or workflow can fail to fulfill its contract.
2. **What is the input to the lab?** Outcome and step context supply the facts the workflow evaluates.
3. **What observable outcome indicates the normal path?** Bounded retry or fallback. The output schema should let a caller distinguish it from stop and reconcile.
4. **What rule decides the main branch?** Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.
5. **How would you explain the idea with an analogy?** A shop records whether a failed delivery came from a wrong address, a closed store, or a lost parcel because each needs a different response.

#### Intermediate

1. **What should happen before applying this operation?** List the expected effect and which system can confirm it.
2. **Which state or observation should the next stage receive?** Separate observed failure symptoms from hypothesized root cause.
3. **How does the simpler implementation work?** List trigger, effect, signal, and response per component.
4. **When would you choose the second approach?** Useful for launch risk. Scores are ordinal judgments.
5. **How would you diagnose invalid input retries?** Identical validation errors repeat. Return a field-level correction and stop retrying.

#### Advanced

1. **Why distinguish trigger from effect?** The same trigger can affect read and write tasks differently.
2. **Why not decide recovery from HTTP status alone?** The application may have committed an effect before the response failed.
3. **What is blast radius?** The population and resources exposed to the impact of the failure.
4. **Why preserve unknown as a real state?** It prevents inaccurate success or unsafe assumptions that an action never happened.
5. **How do you prioritize systemic failures?** Consider severity, repeat rate, correlated dependency impact, and availability of detection and recovery.

#### Scenario-based

1. **The happy path ends before recovery safe can be verified. What do you return?** Log reason codes and evaluate recovery with injected fixture failures. Keep the reason visible to callers.
2. **An incident shows authorization denial. How do you recover?** Attempts continue after permission_denied. Stop and audit the policy result. Refresh permissions only through the authorized process.
3. **The request shape is valid but the current release shows dependency outage. What should you test?** Bound retries and use circuit breaking or degraded service. Use an independent fixture that reproduces the signal.

#### System design

1. **Design this control in a service that handles mixed requests.** List the expected effect and which system can confirm it. Identify malformed input, access denial, transient faults, and unknown write outcomes. Keep the evaluated facts attached to each work item. Separate observed failure symptoms from hypothesized root cause. Select a recovery action according to safety, remaining budget, and authoritative effect state. Log reason codes and evaluate recovery with injected fixture failures.
2. **Upgrade the lab for a multi-tenant production deployment.** Version public codes and keep internal root-cause details access-controlled. Store action intent and correlation IDs before external effects where reconciliation needs them. Measure failure categories, retries, and time to recovery separately. Exercise failures before, during, and after a dependency commits. Confirm repeated requests converge. Start with the example plus two failure fixtures, compare the release with the existing baseline, and stage rollout behind a reversible configuration.

**Interview explanation.** “Failure-mode analysis connects a trigger, local failure, downstream effect, observable symptom, and recovery action. Identify malformed input, access denial, transient faults, and unknown write outcomes.”

### 17. Hands-On Exercises

| Level | Exercise | Hint | Expected result |
| --- | --- | --- | --- |
| Beginner | Reproduce: Invalid input retries | Look for Identical validation errors repeat. | Return a field-level correction and stop retrying. |
| Intermediate | Reproduce: Authorization denial | Look for Attempts continue after permission_denied. | Stop and audit the policy result. Refresh permissions only through the authorized process. |
| Advanced | Reproduce: Unknown write | Look for A timeout follows a submitted write. | Query an operation receipt or use server-enforced idempotency before any repeat. |
| Debugging | Reproduce: Dependency outage | Look for Many transient failures cluster. | Bound retries and use circuit breaking or degraded service. |
| Production | Reproduce: False completion | Look for System claims success without confirming the effect. | Require a receipt or validated evidence before the success transition. |

**Solutions**

1. Build a fixture for this boundary. Return a field-level correction and stop retrying. Assert the reported disposition and that unrelated valid traffic still succeeds.
2. Build a fixture for this boundary. Stop and audit the policy result. Refresh permissions only through the authorized process. Assert the reported disposition and that unrelated valid traffic still succeeds.
3. Build a fixture for this boundary. Query an operation receipt or use server-enforced idempotency before any repeat. Assert the reported disposition and that unrelated valid traffic still succeeds.
4. Build a fixture for this boundary. Bound retries and use circuit breaking or degraded service. Assert the reported disposition and that unrelated valid traffic still succeeds.
5. Build a fixture for this boundary. Require a receipt or validated evidence before the success transition. Assert the reported disposition and that unrelated valid traffic still succeeds.

### 18. Quick Revision Notes

- A failure mode describes how a component or workflow can fail to fulfill its contract.
- Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.
- What is failure modes? A failure mode describes how a component or workflow can fail to fulfill its contract.
- What is the input to the lab? Outcome and step context supply the facts the workflow evaluates.
- What observable outcome indicates the normal path? Bounded retry or fallback. The output schema should let a caller distinguish it from stop and reconcile.
- Code reminder: call `run(payload)` with an explicit fixture and inspect the typed result fields.
- Cheat sheet: List the expected effect and which system can confirm it → Identify malformed input, access denial, transient faults, and unknown write outcomes → Separate observed failure symptoms from hypothesized root cause → Select a recovery action according to safety, remaining budget, and authoritative effect state → Log reason codes and evaluate recovery with injected fixture failures

### 19. Knowledge Check

#### Multiple-choice questions

1. **What is failure modes?**
   - A. A failure mode describes how a component or workflow can fail to fulfill its contract.
   - B. Outcome and step context supply the facts the workflow evaluates.
   - C. Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.
   - D. Separate observed failure symptoms from hypothesized root cause.
2. **What is the input to the lab?**
   - A. List trigger, effect, signal, and response per component.
   - B. Outcome and step context supply the facts the workflow evaluates.
   - C. Bounded retry or fallback. The output schema should let a caller distinguish it from stop and reconcile.
   - D. A shop records whether a failed delivery came from a wrong address, a closed store, or a lost parcel because each needs a different response.
3. **What observable outcome indicates the normal path?**
   - A. List the expected effect and which system can confirm it.
   - B. Useful for launch risk. Scores are ordinal judgments.
   - C. Bounded retry or fallback. The output schema should let a caller distinguish it from stop and reconcile.
   - D. Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.
4. **What rule decides the main branch?**
   - A. A shop records whether a failed delivery came from a wrong address, a closed store, or a lost parcel because each needs a different response.
   - B. Separate observed failure symptoms from hypothesized root cause.
   - C. Identical validation errors repeat. Return a field-level correction and stop retrying.
   - D. Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.
5. **How would you explain the idea with an analogy?**
   - A. A shop records whether a failed delivery came from a wrong address, a closed store, or a lost parcel because each needs a different response.
   - B. List the expected effect and which system can confirm it.
   - C. List trigger, effect, signal, and response per component.
   - D. The same trigger can affect read and write tasks differently.
6. **What should happen before applying this operation?**
   - A. The application may have committed an effect before the response failed.
   - B. List the expected effect and which system can confirm it.
   - C. Separate observed failure symptoms from hypothesized root cause.
   - D. Useful for launch risk. Scores are ordinal judgments.
7. **Which state or observation should the next stage receive?**
   - A. Identical validation errors repeat. Return a field-level correction and stop retrying.
   - B. The population and resources exposed to the impact of the failure.
   - C. Separate observed failure symptoms from hypothesized root cause.
   - D. List trigger, effect, signal, and response per component.
8. **How does the simpler implementation work?**
   - A. Useful for launch risk. Scores are ordinal judgments.
   - B. The same trigger can affect read and write tasks differently.
   - C. It prevents inaccurate success or unsafe assumptions that an action never happened.
   - D. List trigger, effect, signal, and response per component.
9. **When would you choose the second approach?**
   - A. Useful for launch risk. Scores are ordinal judgments.
   - B. Identical validation errors repeat. Return a field-level correction and stop retrying.
   - C. The application may have committed an effect before the response failed.
   - D. Consider severity, repeat rate, correlated dependency impact, and availability of detection and recovery.
10. **How would you diagnose invalid input retries?**
   - A. A failure mode describes how a component or workflow can fail to fulfill its contract.
   - B. Identical validation errors repeat. Return a field-level correction and stop retrying.
   - C. The same trigger can affect read and write tasks differently.
   - D. The population and resources exposed to the impact of the failure.

#### Conceptual questions

1. Why distinguish trigger from effect?
2. Why not decide recovery from HTTP status alone?
3. What is blast radius?
4. Why preserve unknown as a real state?
5. How do you prioritize systemic failures?

#### Scenario-based questions

1. The happy path ends before recovery safe can be verified. What do you return?
2. An incident shows authorization denial. How do you recover?
3. The request shape is valid but the current release shows dependency outage. What should you test?

<details>
<summary>Answer key and explanations</summary>

**Multiple choice**

1. A. A failure mode describes how a component or workflow can fail to fulfill its contract.
2. B. Outcome and step context supply the facts the workflow evaluates.
3. C. Bounded retry or fallback. The output schema should let a caller distinguish it from stop and reconcile.
4. D. Unknown write outcome → authoritative reconciliation. Read retry requires both transient failure and a remaining budget.
5. A. A shop records whether a failed delivery came from a wrong address, a closed store, or a lost parcel because each needs a different response.
6. B. List the expected effect and which system can confirm it.
7. C. Separate observed failure symptoms from hypothesized root cause.
8. D. List trigger, effect, signal, and response per component.
9. A. Useful for launch risk. Scores are ordinal judgments.
10. B. Identical validation errors repeat. Return a field-level correction and stop retrying.

**Conceptual**

1. The same trigger can affect read and write tasks differently.
2. The application may have committed an effect before the response failed.
3. The population and resources exposed to the impact of the failure.
4. It prevents inaccurate success or unsafe assumptions that an action never happened.
5. Consider severity, repeat rate, correlated dependency impact, and availability of detection and recovery.

**Scenario-based**

1. Log reason codes and evaluate recovery with injected fixture failures. Keep the reason visible to callers.
2. Attempts continue after permission_denied. Stop and audit the policy result. Refresh permissions only through the authorized process.
3. Bound retries and use circuit breaking or degraded service. Use an independent fixture that reproduces the signal.

</details>

### 20. References and Further Learning

- Review failure amplification and retry safety. [Amazon Builders’ Library](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/).
- Study outage containment. [Microsoft Circuit Breaker pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker).
- Explore workflow implementations. [LangGraph GitHub](https://github.com/langchain-ai/langgraph).

## Module 1 Review and Mini-Project

### Consolidated revision sheet

| Chapter | Artifact to produce | Question to answer |
| --- | --- | --- |
| Goal Definition | Versioned task contract | What outcome can the workflow produce, and who owns it? |
| Success Criteria | Labeled fixtures and release gate | How will you measure partial and complete success? |
| Scope Limits | Operation and resource policy | What can this actor do with this resource? |
| Done Conditions | Terminal and resumable state transitions | What evidence lets this run stop successfully? |
| Edge Cases | Boundary and interaction matrix | What happens just below, at, and above each limit? |
| User Intent | Typed taxonomy and clarification paths | What is being requested, and is the reference grounded? |
| Failure Modes | Trigger, signal, effect, and recovery matrix | What can fail, how will you detect it, and what recovery is safe? |

### Mini-project · Fictional service-request intake

Use a synthetic issue report such as “Track O-104 and check refund status.” Establish a versioned intake target from Chapter 1.1, recognize intents with Chapter 1.6, and use authenticated fixture identity to evaluate scope with Chapter 1.3. Treat clarification and review as explicit dispositions. Keep action interpretation separate from permissions. The mini-project returns a structured intake, handles zero and over-limit inputs, and labels uncertain effects without performing external writes.

```mermaid
flowchart LR
    A[Synthetic request] --> B[Boundary check]
    B --> C[Typed intent]
    C --> D[Scope check]
    D --> E[Disposition with reason]
    E --> F[Offline criteria and fixtures]
```

Suggested folder for this exercise:

```text
intake-lab/
  intake.py
  goal_definition.py
  edge_cases.py
  user_intent.py
  scope_limits.py
  failure_modes.py
  success_criteria.py
  fixtures/
    request_cases.json
```

New files are the chapter listings and the proposed `intake.py` entry point. A connector can import functions from the chapter listings instead of changing them. There are no database changes for these fixtures. Run the Python examples with the documented commands, then test a well-formed mixed request, unknown order, empty input, and duplicate request key. Expect unauthorized cases to produce no protected result. Include a no-effect timeout fixture and a possible-effect timeout fixture and compare recovery.

### Module assessment

1. Define a goal, an allowed action, and a per-run completion predicate for synthetic support intake.
2. Explain why a schema-valid reply can fail the success criteria.
3. Sketch the outcomes for missing identity, ambiguous intent, and a dependency timeout after a write.
4. Explain how to test the limit L across normalization.
5. Compare a deterministic form, a model-assisted workflow, and an agent-driven loop for this intake.

<details>
<summary>Assessment guide</summary>

1. A good answer defines an observable artifact and lets policy decide which actions are permitted. Completion requires the artifact and a valid disposition.
2. Types and required fields can pass even when issue labels or evidence are wrong.
3. Stop protected access for missing identity, clarify ambiguous intent, and reconcile uncertain write effects through the authoritative service.
4. Declare the normalization rule and unit, and measure at L−1, L, and L+1 using the normalized representation.
5. Use the simplest approach that meets tested requirements. A model can add interpretation, while adaptive execution needs evidence that more flexible action selection pays for its added failure modes.

</details>
