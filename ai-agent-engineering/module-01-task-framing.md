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

---

## 1.2 Success Criteria

### 1. Introduction

Imagine marking an exam. “Understand the material” describes the goal. A rubric states what evidence earns credit, which mistakes invalidate an answer, and how the results determine readiness.

**Success criteria** are observable, measurable conditions that an outcome must satisfy. In an artificial intelligence (AI) workflow, define the unit being judged, the eligible population, the evidence source, the measurement method, the threshold, and the action when evidence is missing or a threshold fails.

Chapter 1.1 defined Grievance Setu's goal: produce a reviewable intake record or route uncertainty to a reviewer. Here we define success for one grievance and for a release candidate. Chapter 1.4 will address when a running workflow should end.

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

1. Grievance Setu receives the synthetic text for `G-104`, and the lab runs the existing deterministic intake function.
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

**Project checkpoint.** Grievance Setu now has a companion offline evaluation flow for its existing intake contract. Save the two new Python listings beside `goal_definition.py` and run both to reproduce the blocked candidate. The lab uses an in-memory manifest and does not require a database migration. Durable evaluation storage and automated pipelines arrive in Module 7.

**Next chapter** — 1.3 Scope Limits.
