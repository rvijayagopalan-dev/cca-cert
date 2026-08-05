According to the uploaded CCA-F blueprint, **Domain 4** evaluates whether you can build **high-precision prompting systems** that reliably produce structured, machine-consumable outputs. The emphasis is on **explicit review criteria, few-shot prompting, tool-based JSON extraction, schema design, validation and retry loops, batch processing, and independent review architectures**, rather than on general prompt-writing tips. 

# Domain 4 — Prompt Engineering, Tool Use, JSON Schema & Validation Loops

## Blueprint Structure

| Topic | Weight                                     |
| ----- | ------------------------------------------ |
| 4.1   | Prompt Design                              |
| 4.2   | Few-shot Prompting                         |
| 4.3   | Structured Output (Tool Use + JSON Schema) |
| 4.4   | Validation & Retry Loops                   |
| 4.5   | Batch Processing                           |
| 4.6   | Multi-pass Review                          |

---

# Topic 4.1 — Prompt Design

The blueprint stresses that **specific review criteria outperform vague instructions**. Statements such as "be conservative" are less effective than explicit rules defining what should and should not be reported. 

---

## Interview Questions

### Q1. Why are explicit criteria better than general instructions?

### Answer

General prompts like

> "Review this code."

allow the model to choose its own evaluation criteria.

Instead, explicitly specify:

* Bugs
* Security
* Performance
* Ignore formatting
* Ignore style

This reduces false positives and improves consistency.

---

### Bad Prompt

```text
Review this code.
```

---

### Good Prompt

```text
Review this PR.

Report ONLY

• Logic bugs

• Security issues

• Race conditions

Do NOT report

• Formatting

• Naming

• Minor style issues
```

---

### Q2

How do you reduce hallucinated findings?

### Answer

Use

* explicit criteria
* examples
* severity definitions
* exclusions

---

### Coding Exercise

Write a prompt that reviews

* API Security
* SQL Injection
* Authentication

while ignoring

* formatting
* comments
* documentation

---

# Topic 4.2 — Few-shot Prompting

The blueprint identifies **few-shot examples** as the most effective technique for consistent formatting, ambiguous-case handling, and reducing hallucinations. 

---

## Interview Questions

### Q1

Why are examples superior to prose?

### Answer

Examples demonstrate the desired behavior directly, enabling the model to generalize more reliably than lengthy instructions.

---

### Example

```text
Input

deleteUser()

Output

Severity: Critical

Reason

Deletes without authorization.

-------------------

Input

console.log()

Output

No Finding
```

---

### Q2

How many examples are ideal?

Answer

Usually

```text
2–4
```

targeted examples are sufficient.

---

### Scenario

Model confuses

* warnings
* errors

How do you fix it?

Answer

Add examples illustrating both categories.

---

### Coding Exercise

Create three examples for

* SQL Injection
* XSS
* Safe parameterized query

---

# Topic 4.3 — Tool Use + JSON Schema

The blueprint recommends **tool use with JSON schemas** as the most reliable way to produce structured output, noting that schemas prevent syntax errors but not semantic mistakes. It also discusses `tool_choice` strategies and schema design. 

---

## Interview Questions

### Q1

Why prefer Tool Use over plain JSON prompting?

### Answer

Tool use enforces schema compliance.

Benefits

* no malformed JSON
* guaranteed structure
* easier downstream automation

---

### Example Tool

```python
tools = [

{

"name":"extract_invoice",

"input_schema":{

"type":"object",

"properties":{

"invoice_number":{"type":"string"},

"amount":{"type":"number"}

},

"required":[

"invoice_number"

]

}

}

]
```

---

### Q2

Difference between

```text
tool_choice

auto

any

forced
```

### Answer

**auto**

Model may answer without calling a tool.

**any**

Must call a tool.

**forced**

Must call a specific named tool.

---

### Q3

When should fields be optional?

### Answer

When source documents may legitimately omit the information. This reduces fabrication. 

---

### Example

```json
{

"customer":{

"type":["string","null"]

}
}
```

---

### Scenario

Invoices sometimes omit

```text
Purchase Order
```

Should it be required?

Answer

No.

Optional.

---

### Coding Exercise

Design

```text
extract_contract()
```

Schema including

* vendor
* start date
* end date
* termination clause
* governing law

---

# Topic 4.4 — Validation & Retry Loops

The blueprint recommends retrying with **specific validation feedback**, while recognizing that retries cannot recover information that is absent from the source document. 

---

## Interview Questions

### Q1

Why validate model output?

### Answer

Because syntactically valid JSON can still contain incorrect values.

---

### Example

Invoice

```text
Total

$100
```

Extracted

```json
{

"total":1000
}
```

Schema

Valid

Semantically

Wrong

---

### Q2

What should a retry include?

### Answer

* Original document
* Previous extraction
* Validation errors
* Request for correction

---

### Retry Loop

```python
while True:

    extraction = extract()

    errors = validate(extraction)

    if not errors:
        break

    prompt += f"""

Validation Errors

{errors}

Please correct.

"""
```

---

### Q3

When should you stop retrying?

### Answer

When

* information is missing from the source
* repeated retries produce no improvement
* retry budget is exhausted

---

### Coding Exercise

Implement

```text
validate_invoice()
```

Checks

* totals
* dates
* tax
* invoice number

---

# Topic 4.5 — Batch Processing

The blueprint positions the Message Batches API for **latency-tolerant workloads** such as overnight analysis, while noting it is unsuitable for blocking workflows and does not support multi-turn tool use. 

---

## Interview Questions

### Q1

When should Batch API be used?

### Answer

* Overnight reports
* Large document processing
* Weekly audits

---

### Q2

When NOT to use Batch?

Answer

* Pull Request Review
* Interactive Chat
* Real-time systems

---

### Scenario

Process

```text
500,000

Invoices
```

Answer

Batch

---

### Scenario

Review

```text
Git Pull Request
```

Answer

Synchronous API

---

### Coding Exercise

Build

```text
Batch

↓

custom_id

↓

Extraction

↓

Validation

↓

Retry Failed
```

---

# Topic 4.6 — Multi-pass Review

The blueprint recommends independent review instances and multi-pass architectures because a model reviewing its own work is less likely to identify subtle issues. 

---

## Interview Questions

### Q1

Why shouldn't the same session review its own code?

### Answer

It retains its reasoning context, reducing its willingness to challenge earlier decisions.

---

### Better Architecture

```text
Generator

↓

Independent Reviewer

↓

Verifier
```

---

### Q2

How should large reviews be split?

Answer

Pass 1

```text
Per-file Review
```

Pass 2

```text
Cross-file Integration
```

---

### Scenario

Review

```text
600 Files
```

Answer

Split into

* Local reviews
* Integration review
* Security review
* Architecture review

---

### Coding Exercise

Implement

```python
ReviewPipeline(

LocalReview(),

CrossFileReview(),

SecurityReview(),

Summary()

)
```

---

# Architecture Design Question

Design a **Document Intelligence Pipeline** for contract extraction.

### Expected Architecture

```text
                 PDF

                  │

                  ▼

          Prompt Builder

                  │

                  ▼

        Tool Selection

                  │

                  ▼

         JSON Schema Tool

                  │

                  ▼

         Structured Output

                  │

                  ▼

       Validation Engine

                  │

      ┌───────────┴───────────┐

      ▼                       ▼

 Validation Passes       Retry Prompt

      │                       │

      └───────────┬───────────┘

                  ▼

         Final JSON Output
```

---

# End-to-End Coding Example

```python
tool = ContractExtractor()

schema = ContractSchema()

for contract in contracts:

    result = tool.extract(contract)

    errors = schema.validate(result)

    if errors:

        result = retry(contract, result, errors)

    save(result)
```

---

# Exam-Style Questions

1. Why does the blueprint recommend explicit review criteria instead of vague prompts like "be conservative"? 
2. When should few-shot examples be added to a prompt, and how many are typically sufficient? 
3. Compare `tool_choice: "auto"`, `"any"`, and a forced tool selection. When would you use each? 
4. Why should schema fields sometimes be nullable or optional instead of always required? 
5. A JSON response passes schema validation but the extracted invoice total is incorrect. What additional validation layer does the blueprint recommend? 
6. Why is the Message Batches API inappropriate for a blocking pull-request review workflow? 
7. Why is an independent review instance preferred over having the same Claude session review its own generated code? 

Together, these topics form a complete production workflow:

**Prompt Engineering → Few-Shot Examples → Tool Use → JSON Schema → Validation → Retry → Batch Processing (where appropriate) → Independent Review**, which is the architectural pattern emphasized throughout Domain 4.
