According to the uploaded CCA-F blueprint, **Domain 2** evaluates your ability to **design effective MCP tools, implement structured error handling, distribute tools across agents, integrate MCP servers, and correctly use built-in Claude Code tools**. The emphasis is on **tool interfaces, clear contracts, deterministic behavior, and production-ready integrations**, not simply writing functions. 

---

# Domain 2 — MCP Tools & Structured Tool Interfaces

## Domain Map

| Topic | Blueprint Focus            |
| ----- | -------------------------- |
| 2.1   | Tool Design                |
| 2.2   | Structured Error Handling  |
| 2.3   | Tool Distribution          |
| 2.4   | MCP Integration            |
| 2.5   | Built-in Claude Code Tools |

---

# Topic 2.1 — Designing Effective MCP Tools

The blueprint states that **tool descriptions are the primary mechanism the LLM uses for tool selection**, and that weak or overlapping descriptions reduce selection reliability. 

---

## Interview Questions

### Q1. Why are tool descriptions more important than tool names?

### Answer

The LLM primarily decides whether to invoke a tool based on its description. A descriptive contract that specifies purpose, inputs, outputs, edge cases, and boundaries improves selection accuracy, whereas vague names or minimal descriptions increase the likelihood of incorrect tool use. 

---

### Q2. What should a good MCP tool description include?

### Answer

* Purpose
* Input schema
* Output schema
* Examples
* Limitations
* Boundary conditions
* When **not** to use the tool

---

### Poor Example

```python
@mcp.tool
def analyze(data):
    ...
```

Problems

* ambiguous
* unknown input
* unknown output
* overlaps other tools

---

### Good Example

```python
@mcp.tool(
description="""
Extract invoice metadata.

Use this tool only for PDF invoices.

Inputs
-------
invoice_pdf

Returns
-------
Invoice Number
Invoice Date
Vendor
Total Amount

Do NOT use for receipts or contracts.
"""
)

def extract_invoice(pdf):
    ...
```

---

## Scenario Question

You have

```
search()
lookup()
find()
query()
```

The model frequently chooses the wrong one.

How would you redesign them?

### Expected Answer

Replace with

```
search_jira()

search_docs()

search_sql()

search_code()
```

with explicit descriptions.

---

## Coding Exercise

Design

```
search_policy_documents()
```

Requirements

* clear boundaries
* examples
* schema
* edge cases

---

# Topic 2.2 — Structured Errors

The blueprint emphasizes returning structured metadata such as `errorCategory`, `isRetryable`, and human-readable explanations so the agent can make recovery decisions. 

---

## Interview Questions

### Q1. Why shouldn't tools simply return

```
Operation Failed
```

### Answer

Because the coordinator cannot determine:

* whether the error is transient
* whether retrying is useful
* whether permissions are missing
* whether the request itself is invalid

---

### Q2. What metadata should every error include?

### Answer

```
errorCategory

isRetryable

message

details
```

---

### Example

```python
return {

"isError": True,

"errorCategory": "validation",

"isRetryable": False,

"message":
"Invoice number missing."
}
```

---

### Retry Example

```python
return {

"isError": True,

"errorCategory":"transient",

"isRetryable":True,

"message":"Database timeout."
}
```

---

## Scenario Question

A REST API returns

```
503
```

Should the coordinator retry?

Answer

Yes

because

```
Transient
Retryable
```

---

Another API returns

```
401
```

Should it retry?

No

Need credentials.

---

## Coding Exercise

Implement

```
ToolError
```

supporting

* retry
* validation
* permissions
* business rules

---

# Topic 2.3 — Tool Distribution

The blueprint warns that giving an agent too many tools reduces tool-selection reliability and recommends limiting each agent to the tools required for its role. 

---

## Interview Questions

### Q1. Why shouldn't every agent receive every tool?

### Answer

More tools increase decision complexity, raise the chance of incorrect tool selection, and encourage cross-specialization misuse.

---

### Q2. How many tools should a specialized agent ideally expose?

Expected answer

Only the minimal set needed for its responsibilities.

---

### Scenario

Search Agent

Should it have

```
SQL

GitHub

Slack

Jira

Email

Filesystem

Browser
```

No.

Only

```
Browser

Search

Documents
```

---

### Coding

```python
SearchAgent(

tools=[

WebSearch,

LoadDocument,

SearchDocs

]
)
```

---

### Question

Should a synthesis agent perform web search?

Answer

No.

Its role is synthesis, not retrieval. 

---

# Topic 2.4 — MCP Integration

The blueprint covers project-level and user-level MCP configuration, environment-variable expansion, MCP resources, and choosing community servers where appropriate. 

---

## Interview Questions

### Q1

Difference between

```
.mcp.json

~/.claude.json
```

### Answer

Project

```
shared

version controlled
```

User

```
personal

local only
```

---

### Example

```json
{

"servers":{

"github":{

"command":"github-mcp",

"env":{

"GITHUB_TOKEN":

"${GITHUB_TOKEN}"

}

}

}

}
```

---

### Q2

Why use

```
${TOKEN}
```

instead of hardcoding?

Answer

Security

Version control

Credential rotation

---

### Q3

When should you build your own MCP server?

Answer

Only when no suitable community server exists or the workflow is organization-specific. 

---

## Scenario

Need

* Jira
* GitHub
* Slack

Should you implement three custom servers?

Expected

No.

Use existing community servers when appropriate.

---

## Coding Exercise

Build

```
GitHub MCP

↓

Issue Search

↓

PR Search

↓

Repository Lookup
```

---

# Topic 2.5 — Built-in Claude Code Tools

The blueprint differentiates the purposes of Grep, Glob, Read, Write, and Edit, and recommends fallback strategies when Edit cannot uniquely identify text. 

---

## Interview Questions

### Q1

Difference between

```
Glob

Grep
```

Answer

Glob

```
Find files
```

Example

```
**/*.ts
```

Grep

```
Search content
```

Example

```
find "createUser"
```

---

### Q2

When should Edit be replaced with Write?

Answer

When

```
Edit

↓

Cannot uniquely identify text
```

---

### Example

```python
Read(file)

↓

Modify

↓

Write(file)
```

---

### Q3

How do you understand a new codebase?

Expected approach

```
Grep

↓

Read

↓

Follow imports

↓

Understand architecture
```

rather than reading every file. 

---

# Architecture Design Question

Design an Enterprise MCP Architecture.

### Expected Components

```
                  Claude

                     │

         Coordinator Agent

                     │

     ┌───────────────┼───────────────┐

     ▼               ▼               ▼

 GitHub MCP      Jira MCP      SQL MCP

     ▼               ▼               ▼

   GitHub API      Jira API     PostgreSQL

                     │

              Document MCP

                     ▼

          Enterprise Knowledge
```

### Discussion Points

* Why separate MCP servers by domain?
* How are credentials managed?
* How are errors propagated?
* How are tool descriptions written?
* How does the coordinator choose among available tools?
* How do MCP resources reduce exploratory tool calls?

---

# Exam-Style Scenario Questions

1. Two tools have nearly identical descriptions. Which blueprint principle is being violated, and how would you redesign them? 
2. An agent has access to 18 tools but consistently selects the wrong one. What architectural change is recommended? 
3. An MCP tool returns only `"Operation failed"`. Why is this insufficient, and what structured fields should be returned? 
4. A GitHub token is committed directly into `.mcp.json`. What security issue does this create, and what does the blueprint recommend instead? 
5. You need to find every caller of a function in a large repository. Which built-in Claude Code tool should you use first, and why? 

Mastering these patterns will prepare you for Domain 2 questions that test **architectural judgment**—choosing the right tool design, structuring interfaces, handling failures predictably, and integrating MCP servers into production-grade agentic systems.
