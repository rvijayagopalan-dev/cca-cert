According to the uploaded CCA-F blueprint, **Domain 5** focuses on making agentic systems **reliable over long-running, multi-agent interactions**. It covers preserving important context, designing escalation policies, propagating structured errors, exploring large codebases, calibrating human review, and maintaining provenance for synthesized information. The common thread is **trustworthy execution** rather than simply producing an answer. 

# Domain 5 — Context Persistence, Provenance, Reliability & Human Escalation

## Blueprint Structure

| Topic | Blueprint Area                      |
| ----- | ----------------------------------- |
| 5.1   | Context Persistence                 |
| 5.2   | Escalation & Ambiguity              |
| 5.3   | Error Propagation                   |
| 5.4   | Large Codebase Context              |
| 5.5   | Human Review & Confidence           |
| 5.6   | Provenance & Multi-source Synthesis |

---

# Topic 5.1 — Context Persistence

The blueprint highlights risks such as progressive summarization, "lost in the middle," and accumulating verbose tool outputs. It recommends maintaining structured "case facts" and trimming tool results to only relevant fields. 

## Interview Questions

### Q1. Why is conversation summarization dangerous?

### Answer

Summaries often lose:

* Order IDs
* Dates
* Dollar amounts
* Customer expectations
* Tool outputs

Once omitted, downstream agents may make incorrect decisions.

---

### Q2. What information should never be summarized away?

### Answer

Persist structured transactional facts such as:

* IDs
* Dates
* Money
* Status
* User constraints
* Case ownership

---

### Example

Bad

```text
Customer requested refund.
```

Good

```json
{
  "customer_id":"C1023",
  "order_id":"ORD-9182",
  "refund_amount":149.95,
  "delivery_status":"Delivered",
  "requested_date":"2026-07-12"
}
```

---

### Q3. Why trim tool outputs?

### Answer

Tool outputs consume context. Keeping only relevant fields improves context efficiency and reduces the risk of important information being displaced. 

---

### Coding Exercise

```python
def extract_case_facts(order):

    return {
        "order_id": order.id,
        "status": order.status,
        "refund": order.refund_amount,
        "customer": order.customer
    }
```

---

# Topic 5.2 — Human Escalation & Ambiguity

The blueprint recommends immediate escalation when a user explicitly requests a human, when policy is ambiguous, or when meaningful progress cannot be made. It also distinguishes these cases from situations where a straightforward issue can be resolved automatically. 

## Interview Questions

### Q1. When should an AI escalate?

### Answer

Escalate when:

* Customer explicitly asks for a human
* Policy is unclear or silent
* Multiple valid interpretations exist
* Required information cannot be obtained

---

### Q2. Should sentiment alone trigger escalation?

### Answer

No.

Frustration should be acknowledged, but escalation should follow the explicit criteria defined in policy.

---

### Scenario

Customer says:

> "I want to speak to a human."

Correct behavior?

Immediate handoff.

---

### Coding

```python
if request.human_requested:

    return {

        "action":"handoff",

        "reason":"Customer requested human",

        "priority":"high"
    }
```

---

### Scenario

Two customers have the same name.

What should the agent do?

Answer

Ask for an additional identifier rather than guessing. 

---

# Topic 5.3 — Error Propagation

The blueprint recommends returning structured error context—including what was attempted, partial results, and potential alternatives—rather than generic failures or silent suppression. 

## Interview Questions

### Q1. Why shouldn't a subagent return "Search failed"?

### Answer

The coordinator cannot determine:

* What failed
* Whether retrying is appropriate
* Whether partial data is usable
* Which alternative path to take

---

### Example

```json
{
  "failure":"timeout",

  "attempted":"github search",

  "partial_results":15,

  "retryable":true,

  "alternative":"cached search"
}
```

---

### Q2. Should subagents retry internally?

### Answer

Yes.

Transient failures should be recovered locally. Only unrecoverable failures should be propagated to the coordinator. 

---

### Coding

```python
for attempt in range(3):

    try:
        return search()

    except TimeoutError:
        continue

return StructuredFailure(...)
```

---

# Topic 5.4 — Large Codebase Context

The blueprint discusses context degradation during extended exploration, recommending subagents, scratchpad files, structured state manifests, summaries between phases, and `/compact` to manage context size. 

## Interview Questions

### Q1. Why does context degrade?

### Answer

As sessions grow, the model increasingly relies on generalized patterns instead of earlier, specific findings.

---

### Q2. What are scratchpad files?

### Answer

Persistent notes that capture important discoveries across exploration phases.

---

### Architecture

```text
Main Agent

↓

Scratchpad.md

↓

Subagent

↓

Summary

↓

Coordinator
```

---

### Coding

```python
scratchpad.append({

"module":"Payments",

"entry":"refund_service.py",

"finding":"Duplicate retry logic"
})
```

---

### Scenario

You are analyzing

```text
25,000 files
```

Would you load every file?

Answer

No.

Use:

1. Grep
2. Summaries
3. Subagents
4. Scratchpads

---

# Topic 5.5 — Human Review & Confidence

The blueprint recommends field-level confidence scores, calibration with labeled data, stratified sampling, and routing ambiguous cases to humans. Aggregate accuracy alone is insufficient. 

## Interview Questions

### Q1. Why is 97% accuracy insufficient?

### Answer

Overall accuracy may hide poor performance on particular document types or fields.

---

### Q2. What should confidence be attached to?

### Answer

Individual extracted fields.

---

### Example

```json
{

"invoice":0.99,

"vendor":0.96,

"tax":0.42
}
```

---

### Q3. Which fields require human review?

Answer

Low-confidence

Ambiguous

Contradictory

Missing

---

### Coding

```python
if confidence < 0.8:

    route_to_human(field)
```

---

### Scenario

Extracted

```text
Vendor

Confidence

0.41
```

Action?

Human review.

---

# Topic 5.6 — Provenance & Multi-source Synthesis

The blueprint emphasizes preserving claim-source mappings, publication dates, and conflicting evidence throughout synthesis rather than discarding attribution. 

## Interview Questions

### Q1. Why preserve provenance?

### Answer

Without provenance:

* Claims cannot be verified
* Conflicts cannot be explained
* Auditing becomes difficult

---

### Example

```json
{

"claim":

"Revenue increased 14%",

"source":

"Annual Report",

"page":42,

"published":

"2026-03-14"
}
```

---

### Q2. Two trusted sources disagree.

Source A

```text
12%
```

Source B

```text
15%
```

What should the agent do?

Answer

Return both values with attribution and explain the disagreement instead of arbitrarily choosing one. 

---

### Coding

```python
report.claims.append({

"claim":"Revenue Growth",

"value":"12%",

"source":"SEC Filing",

"published":"2026-03-01"

})
```

---

### Scenario

Research agent

↓

Summarizer

↓

Writer

How do you preserve citations?

Answer

Pass structured claim-source mappings instead of free-form summaries.

---

# End-to-End Reliability Architecture

```text
                  User

                    │

                    ▼

          Coordinator Agent

                    │

        ┌───────────┼───────────┐

        ▼           ▼           ▼

   Search Agent  Database   Document Agent

        │           │           │

        └───────────┼───────────┘

                    ▼

          Structured Results

                    ▼

      Context Persistence Layer

                    ▼

         Validation & Confidence

                    ▼

      Provenance Preservation

                    ▼

      Escalation Decision Engine

                    ▼

         Human Review Queue

                    ▼

             Final Response
```

---

# Comprehensive Coding Example

```python
case = ContextStore()

case.save(transaction)

results = coordinator.run(case)

validated = validator.validate(results)

if validated.confidence < 0.80:

    escalate(results)

else:

    publish(results)
```

---

# Exam-Style Scenario Questions

1. Why does the blueprint recommend maintaining a separate **case facts** block instead of relying solely on conversation summaries? 
2. A customer explicitly requests a human agent, but the issue appears simple. According to the blueprint, how should the system respond? 
3. A search subagent times out after retrieving some results. What structured information should it return to the coordinator? 
4. During exploration of a large codebase, why are scratchpad files and intermediate summaries preferred over keeping everything in conversation context? 
5. An extraction pipeline reports 97% overall accuracy. Why is this insufficient to eliminate human review, and what additional evaluation does the blueprint recommend? 
6. Two authoritative reports provide conflicting revenue figures. How should the synthesized output present them? 

---

## Domain 5 Master Architecture

The six topics combine into a production-ready reliability pipeline:

```text
Context Persistence
        ↓
Structured Case Facts
        ↓
Multi-Agent Execution
        ↓
Structured Error Propagation
        ↓
Validation & Confidence Scoring
        ↓
Provenance Preservation
        ↓
Escalation Decision
        ↓
Human Review
        ↓
Trusted Final Response
```

This end-to-end flow captures the core engineering objective of Domain 5: **building AI systems that remain reliable, auditable, and trustworthy across long-running conversations, multi-agent workflows, and human-in-the-loop operations**, exactly as emphasized throughout the uploaded blueprint. 
