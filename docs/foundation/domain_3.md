According to the uploaded CCA-F blueprint, **Domain 3** focuses on configuring **Claude Code** for real-world software engineering. It covers `CLAUDE.md` configuration hierarchy, reusable skills, slash commands, path-specific rules, planning mode, and CI/CD automation. The exam emphasizes **project architecture, reusable workflows, and engineering governance**, not merely prompt writing. 

# Domain 3 — Claude Code Project Configuration, Skills & Automation

## Blueprint Structure

| Topic | Blueprint Area            |
| ----- | ------------------------- |
| 3.1   | `CLAUDE.md` Configuration |
| 3.2   | Skills & Slash Commands   |
| 3.3   | Path-Specific Rules       |
| 3.4   | Planning Mode             |
| 3.5   | Iterative Refinement      |
| 3.6   | CI/CD Automation          |

---

# Topic 3.1 — `CLAUDE.md` Configuration

The blueprint describes `CLAUDE.md` as the primary project configuration file. It supports hierarchical rules, imports, and layered instructions so teams can centralize coding standards and development workflows. 

## Interview Questions

### Q1. What is the purpose of `CLAUDE.md`?

### Answer

It acts as the project's persistent instruction set.

Instead of repeating prompts, it defines:

* coding standards
* architecture rules
* testing requirements
* review policies
* project conventions

---

### Q2. Why use imports?

### Answer

Large organizations have many independent standards.

Instead of

```text
4000-line CLAUDE.md
```

use

```text
CLAUDE.md

↓

security.md

↓

testing.md

↓

terraform.md

↓

java.md
```

Each module becomes independently maintainable.

---

### Example

```markdown
# CLAUDE.md

Project Rules

- Always create unit tests.
- Never modify production data.
- Use dependency injection.

@import ./rules/testing.md
@import ./rules/security.md
@import ./rules/java.md
```

---

### Q3. What should *not* go into `CLAUDE.md`?

### Answer

Avoid:

* temporary sprint tasks
* personal preferences
* one-off debugging instructions
* secrets
* credentials

---

### Coding Exercise

Design a `CLAUDE.md` for a fintech platform with:

* Security
* API standards
* Logging
* Testing
* Terraform

---

# Topic 3.2 — Skills & Slash Commands

The blueprint describes Skills as reusable, specialized workflows with metadata such as context mode and allowed tools. Slash commands expose those skills as reusable developer commands. 

## Interview Questions

### Q1. What is a Skill?

### Answer

A reusable workflow containing:

* metadata
* tool permissions
* execution context
* reusable instructions

---

### Example

```yaml
---
name: review-pr

context: fork

allowed-tools:
  - Read
  - Grep
  - Edit

argument-hint: Pull Request
---

Review the supplied pull request.
```

---

### Q2. Why define `allowed-tools`?

### Answer

Least-privilege execution.

A review skill should not need:

* Write
* Bash
* Database
* Network

unless required.

---

### Q3. Why use `context: fork`?

### Answer

It isolates exploratory work from the main conversation, reducing unintended side effects.

---

### Slash Command Example

```text
/review-pr 512
```

invokes the corresponding reusable skill.

---

### Coding Exercise

Create:

```text
/security-review

↓

Read

↓

Search

↓

Static Analysis

↓

Security Report
```

---

# Topic 3.3 — Path-Specific Rules

The blueprint recommends assigning different rules to different parts of the repository using path matching, allowing heterogeneous codebases to enforce language- or domain-specific standards. 

## Interview Questions

### Q1. Why use path-specific rules?

### Answer

Different technologies require different standards.

Example:

* Terraform
* Java
* Python
* Kubernetes

should not share identical guidance.

---

### Example

```yaml
---
paths:

- terraform/**/*
---

Rules

- Remote state

- Versioning

- Encryption
```

---

### Java Example

```yaml
---
paths:

- src/**/*.java
---

Rules

- Constructor Injection

- JUnit 5

- SLF4J Logging
```

---

### Q2. Which rule applies if multiple rules match?

### Answer

The blueprint identifies rule hierarchy but does not specify detailed precedence beyond layered configuration. During design, prefer the most specific applicable rule while avoiding conflicting definitions. 

---

### Coding Exercise

Design separate rules for:

* Terraform
* Helm
* Kubernetes
* Python
* Java

---

# Topic 3.4 — Planning Mode

The blueprint distinguishes between **planning**, **direct execution**, and **subagent exploration**, emphasizing that not every task should immediately modify code. 

## Interview Questions

### Q1. When should Plan Mode be used?

### Answer

For:

* large refactors
* architecture changes
* migrations
* uncertain requirements

---

### Q2. When should Direct Execution be used?

### Answer

For:

* typo fixes
* small bug fixes
* documentation updates
* localized edits

---

### Decision Matrix

| Task                   | Mode   |
| ---------------------- | ------ |
| Rename variable        | Direct |
| Rewrite authentication | Plan   |
| Microservice migration | Plan   |
| Fix test               | Direct |

---

### Coding Example

```python
task = classify(request)

if task.is_complex():

    planner.run(task)

else:

    executor.run(task)
```

---

### Scenario

Refactor

```text
Payment Service

↓

10,000 lines

↓

6 repositories
```

Answer

Plan first.

---

# Topic 3.5 — Iterative Refinement

The blueprint recommends refinement cycles rather than assuming the first generated solution is final. Review, identify gaps, and iterate until quality criteria are met. 

## Interview Questions

### Q1. Why refine?

### Answer

Initial outputs often miss:

* edge cases
* security issues
* architectural consistency
* performance concerns

---

### Example Workflow

```text
Generate

↓

Review

↓

Revise

↓

Verify

↓

Accept
```

---

### Coding Example

```python
while True:

    draft = implement()

    issues = reviewer.find(draft)

    if not issues:
        break

    draft = improve(draft, issues)
```

---

### Q2. When should refinement stop?

### Answer

Stop when:

* quality gates pass
* required tests pass
* review issues are resolved
* further changes provide little additional value

---

### Coding Exercise

Implement:

```text
Generate

↓

Review

↓

Security Review

↓

Performance Review

↓

Finalize
```

---

# Topic 3.6 — CI/CD Automation

The blueprint covers non-interactive Claude Code execution, structured JSON output, isolated reviews, and integration into automated pipelines. 

## Interview Questions

### Q1. Why use JSON output?

### Answer

JSON enables automated tooling to:

* parse findings
* fail builds
* generate reports
* integrate with dashboards

---

### Example

```bash
claude \
-p \
--output-format json \
--json-schema review.json
```

---

### Example JSON

```json
{
  "severity":"High",
  "file":"PaymentService.java",
  "issue":"Missing authentication"
}
```

---

### Q2. Why isolate reviews?

### Answer

Independent reviews reduce bias and allow specialized analysis such as:

* security
* architecture
* performance
* compliance

---

### Pipeline

```text
Commit

↓

Build

↓

Claude Review

↓

Security Review

↓

Tests

↓

Deploy
```

---

### GitHub Actions Example

```yaml
name: Claude Review

on:
  pull_request:

jobs:

  review:

    runs-on: ubuntu-latest

    steps:

      - uses: actions/checkout@v4

      - name: Claude Review

        run: |

          claude \
          -p \
          --output-format json \
          --json-schema review.json
```

---

# Enterprise Architecture Question

Design a Claude Code workflow for a banking platform.

### Expected Architecture

```text
Developer

     │

     ▼

CLAUDE.md

     │

     ▼

Skill Selection

     │

     ▼

Planning Mode

     │

     ▼

Implementation

     │

     ▼

Independent Review

     │

     ▼

CI Pipeline

     │

     ▼

Deployment
```

### Discussion Points

* How is configuration shared across teams?
* How do skills enforce repeatable workflows?
* Where should path-specific rules apply?
* Which tasks require planning versus direct edits?
* How does JSON output integrate with CI/CD?

---

# End-to-End Coding Example

```python
class ClaudePipeline:

    def run(self, task):

        config = load_claude_md()

        skill = select_skill(task)

        if task.requires_planning():

            plan = planner.create(task)

            implementation = execute(plan)

        else:

            implementation = execute(task)

        review = reviewer.run(implementation)

        return ci.publish(review)
```

---

# Exam-Style Scenario Questions

1. Why should project-wide engineering standards be stored in `CLAUDE.md` instead of repeating them in every prompt? 
2. A pull-request review skill has permission to execute shell commands and modify files. Which design principle from the blueprint is being violated? 
3. A repository contains Java services and Terraform modules. Why should path-specific rules be used instead of one global rule set? 
4. A request requires refactoring six repositories and redesigning the deployment architecture. Why is Plan Mode preferable to Direct Execution? 
5. After generating a solution, several security issues remain. How does the blueprint recommend improving quality before acceptance? 
6. Why is structured JSON output preferred over plain text when integrating Claude Code into CI/CD pipelines? 

---

## Domain 3 Master Architecture

```text
Developer Request
        │
        ▼
Project Configuration (CLAUDE.md)
        │
        ▼
Skill & Slash Command Selection
        │
        ▼
Planning Decision
   ┌───────────────┐
   │               │
Plan Mode     Direct Execution
   │               │
   └───────┬───────┘
           ▼
Implementation
           ▼
Iterative Refinement
           ▼
Independent Review
           ▼
JSON Output
           ▼
CI/CD Pipeline
           ▼
Deployment
```

This architecture combines all Domain 3 competencies into a production-ready engineering workflow: **centralized project configuration**, **reusable skills**, **path-aware governance**, **planning for complex changes**, **iterative quality improvement**, and **automated CI/CD integration**, reflecting the structure and intent of the CCA-F blueprint. 
