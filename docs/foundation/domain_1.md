According to the uploaded CCA-F blueprint, **Domain 1** is the largest and most heavily weighted section of the exam. It evaluates your ability to design **agentic systems** using coordinator–subagent architectures, iterative execution loops, workflow enforcement, hooks, session management, and dynamic orchestration. The focus is on architectural decision-making and reliable orchestration rather than individual API calls. 

# Domain 1 — Coordinator, Subagents & Orchestration

## Blueprint Topics

| Topic | Focus                   |
| ----- | ----------------------- |
| 1.1   | Agentic Loop            |
| 1.2   | Coordinator & Subagents |
| 1.3   | Context Passing         |
| 1.4   | Workflow Enforcement    |
| 1.5   | Hooks                   |
| 1.6   | Session Management      |

---

# Topic 1.1 — Agentic Loop

The blueprint emphasizes building a loop that continues until the model signals completion through `stop_reason`, rather than relying on heuristics or fixed iteration counts. 

## Interview Questions

### Q1. What is an Agentic Loop?

### Answer

An agentic loop repeatedly:

1. Sends context to the model.
2. Receives either a response or a tool request.
3. Executes requested tools.
4. Returns tool results.
5. Continues until `stop_reason == "end_turn"`.

This allows the model to reason over multiple tool interactions.

---

### Q2. Why should you never stop after the first tool call?

### Answer

Many workflows require multiple dependent tool invocations (for example: search → read → analyze → summarize). Stopping after one tool call prevents completion of the reasoning process. 

---

### Q3. What are the common `stop_reason` values?

### Answer

| Value        | Meaning                                     |
| ------------ | ------------------------------------------- |
| `tool_use`   | Execute requested tool(s) and continue      |
| `end_turn`   | Task is complete                            |
| `max_tokens` | Response truncated; continue if appropriate |

---

### Coding Example

```python
while True:

    response = client.messages.create(
        model="claude-sonnet-4",
        tools=TOOLS,
        messages=messages
    )

    messages.append({
        "role": "assistant",
        "content": response.content
    })

    if response.stop_reason == "tool_use":

        results = execute_tools(response.content)

        messages.append({
            "role": "user",
            "content": results
        })

        continue

    if response.stop_reason == "end_turn":
        break
```

---

### Scenario

Claude requests

```
Search

↓

Read

↓

Summarize
```

Should your application stop after **Search**?

**Answer:** No. Continue the loop until `end_turn`.

---

# Topic 1.2 — Coordinator & Subagents

The blueprint describes a **hub-and-spoke architecture** in which a coordinator delegates work to specialized subagents, collects results, and performs synthesis. Subagents do not communicate directly with one another. 

## Interview Questions

### Q1. What is the coordinator responsible for?

### Answer

* Task decomposition
* Agent selection
* Delegation
* Scheduling
* Aggregation
* Conflict resolution
* Final synthesis

---

### Q2. Why shouldn't subagents communicate directly?

### Answer

Direct communication creates:

* hidden dependencies
* duplicated work
* synchronization problems
* difficult debugging

The coordinator provides a single orchestration point. 

---

### Architecture

```text
              User

                │

                ▼

          Coordinator

      ┌────────┼────────┐

      ▼        ▼        ▼

 Search     Coding    Finance

 Agent       Agent      Agent

      └────────┼────────┘

               ▼

         Coordinator

               ▼

         Final Answer
```

---

### Coding Example

```python
class Coordinator:

    def dispatch(self, task):

        if task.kind == "research":
            return ResearchAgent().run(task)

        if task.kind == "code":
            return CodingAgent().run(task)

        return GeneralAgent().run(task)
```

---

### Scenario

User:

> Compare AWS, Azure, and GCP for regulated healthcare.

Recommended delegation:

* Research Agent
* Compliance Agent
* Cost Agent
* Synthesis Agent

Not a single "general" agent.

---

# Topic 1.3 — Context Passing

The blueprint notes that subagents should receive **only the explicit context required** rather than inheriting the full conversation history. 

## Interview Questions

### Q1. Why not pass the entire conversation?

### Answer

It increases:

* token usage
* latency
* irrelevant information
* risk of distracting the subagent

---

### Q2. What should be passed?

### Answer

* Current objective
* Relevant facts
* Required constraints
* Tool outputs needed for that task

---

### Good Example

```json
{
  "task":"Analyze contract risk",

  "customer":"Acme",

  "contract_version":"v4",

  "goals":[
      "Security",
      "Termination",
      "Liability"
  ]
}
```

---

### Poor Example

```
Entire conversation

Entire logs

All previous searches

All tool outputs
```

---

### Coding Example

```python
context = {

    "goal": "Review PR",

    "repository": repo,

    "files": changed_files,

    "rules": security_rules

}

ReviewAgent().run(context)
```

---

# Topic 1.4 — Workflow Enforcement

The blueprint recommends encoding prerequisites and workflow gates programmatically so that required steps cannot be skipped. 

## Interview Questions

### Q1. Why enforce workflows?

### Answer

To ensure:

* required approvals
* prerequisite validation
* regulatory compliance
* deterministic execution

---

### Example

```text
Design Review

↓

Security Review

↓

Unit Tests

↓

Deploy
```

Skipping Security Review should not be possible.

---

### Coding Example

```python
if not security_review.completed:

    raise WorkflowViolation(
        "Security review required."
    )
```

---

### Scenario

Agent wants to deploy.

Security review missing.

Correct action?

Reject deployment and request the missing review.

---

# Topic 1.5 — Hooks

The blueprint introduces hooks that intercept tool execution to normalize data, enforce policies, or redirect workflows before or after a tool call. 

## Interview Questions

### Q1. What is a hook?

### Answer

A hook is an interception point that executes before or after a tool.

Typical uses:

* security checks
* logging
* normalization
* policy enforcement

---

### Example

```text
Tool Request

↓

Pre Hook

↓

Tool

↓

Post Hook

↓

Coordinator
```

---

### Coding Example

```python
def post_tool_use(result):

    result["timestamp"] = utc_now()

    result["source"] = "GitHub"

    return result
```

---

### Scenario

A tool returns:

```json
{

"name":"John"

}
```

Hook transforms it into:

```json
{

"name":"John",

"source":"CRM",

"retrieved_at":"2026-08-04T18:00Z"

}
```

---

# Topic 1.6 — Session Management

The blueprint discusses resuming sessions, forking for experimentation, refreshing stale state, and recovering after interruptions. 

## Interview Questions

### Q1. What is a forked session?

### Answer

A copy of the current conversation state that allows exploration without altering the original session.

---

### Q2. When should you fork?

### Answer

* Evaluate multiple designs
* Explore risky changes
* Compare implementation strategies

---

### Coding Example

```python
branch = session.fork()

branch.run("Explore caching strategy")

original.run("Continue production fix")
```

---

### Scenario

You want to compare:

* GraphRAG
* Vector RAG
* Hybrid RAG

Best approach?

Create three forked sessions rather than mixing experiments into one conversation.

---

# Advanced Architecture Question

Design an Enterprise Research Coordinator.

### Expected Architecture

```text
                    User

                      │

                      ▼

              Coordinator Agent

                      │

      ┌───────────────┼──────────────┐

      ▼               ▼              ▼

 Search Agent   Document Agent   SQL Agent

      │               │              │

      └───────────────┼──────────────┘

                      ▼

            Result Aggregator

                      ▼

          Validation Subagent

                      ▼

          Synthesis Subagent

                      ▼

             Final Response
```

---

# End-to-End Orchestration Example

```python
class Coordinator:

    def execute(self, request):

        tasks = self.plan(request)

        futures = [
            agent.run(task)
            for agent, task in tasks
        ]

        results = self.collect(futures)

        validated = Validator().run(results)

        return Synthesizer().run(validated)
```

---

# Exam-Style Scenario Questions

1. Why does the blueprint recommend using `stop_reason` instead of fixed loop counts to terminate an agentic workflow? 
2. A coordinator delegates a task to three subagents. Why should they return results to the coordinator instead of exchanging information directly? 
3. A subagent receives the entire conversation history, including unrelated tool outputs. What design principle from the blueprint has been violated? 
4. An agent attempts deployment before a required security review. How should workflow enforcement handle this? 
5. A post-tool hook needs to add provenance metadata to every search result. Where should this transformation occur, and why? 
6. You need to compare three architectural alternatives without disrupting the current investigation. Why is a forked session preferable to continuing in the same session? 

---

## Domain 1 Master Architecture

```text
User Request
      │
      ▼
Agentic Loop
      │
      ▼
Coordinator
      │
      ├── Task Planning
      ├── Agent Selection
      ├── Context Packaging
      ├── Parallel Delegation
      ├── Workflow Enforcement
      ├── Hook Processing
      ├── Result Aggregation
      ├── Validation
      └── Session Management
      │
      ▼
Final Synthesized Response
```

This architecture integrates all six Domain 1 topics into a single orchestration pipeline: an **agentic loop** drives execution, the **coordinator** manages specialized subagents, **context is explicitly packaged**, **workflow gates and hooks** enforce correctness, and **session management** supports reliable long-running interactions—all of which are core competencies identified in the CCA-F blueprint. 
