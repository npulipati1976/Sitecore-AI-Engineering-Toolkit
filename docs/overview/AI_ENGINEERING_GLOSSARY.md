# AI Engineering Glossary

This glossary defines the terms used by the Sitecore AI Engineering Toolkit. Definitions are tool-neutral unless a product-specific meaning is identified explicitly.

## Core terms

### AI-assisted engineering

The disciplined use of AI systems to support architecture, planning, implementation, testing, review, delivery, and maintenance. In this toolkit, engineers remain accountable for decisions and evidence.

### Prompt

The instructions and context supplied for one AI interaction. A prompt can be informal or structured, but it is not a substitute for persistent repository rules or validation.

### Prompt Template

Reusable wording for a recurring AI interaction, usually with defined inputs and an expected response shape. Use this term only when the reusable artifact is specifically a prompt.

### Engineering Template

A reusable engineering artifact such as a checklist, decision record, workflow outline, validation plan, or implementation skeleton. It may contain prompts, but its purpose is broader than prompting.

### Repository Instruction

Persistent guidance that applies across a repository. It captures durable architecture, quality, safety, and validation expectations. **GitHub Copilot-specific:** `.github/copilot-instructions.md` is GitHub's repository-wide instruction format on supported Copilot surfaces.

### Path-specific Instruction

Persistent guidance applied to matching repository paths or file types. **GitHub Copilot-specific:** files under `.github/instructions/` use `applyTo` front matter on supported Copilot surfaces.

### Context Engineering

The intentional selection, organization, and maintenance of the information an AI system needs for a task. The toolkit uses context engineering to expose Sitecore conventions, dependencies, constraints, and acceptance criteria without flooding every interaction with unrelated material.

### Skill

Reusable knowledge and a procedure for a bounded type of engineering task. A Skill explains how to perform work consistently, including prerequisites, decisions, validation, and stopping conditions. Product-specific Skill formats may differ.

### Agent

A defined role that coordinates multi-step work, tools, checks, and handoffs. An Agent may plan or review, but it does not replace accountable human approval. Product-specific agent capabilities and formats differ.

### Tool

An executable capability used to inspect, change, build, test, deploy, or validate. Tools act; instructions and Skills guide how and when they should be used.

### MCP

Model Context Protocol, an open protocol for connecting AI applications to tools and contextual data. The toolkit may add MCP integration guidance where supported; no universal MCP compatibility is implied.

### Workflow

An ordered set of activities, roles, handoffs, and checks that produces an engineering outcome. A workflow can be performed by humans, Agents, automation, or a controlled combination.

### Loop

An iteration through context, action, evidence, refinement, and a stopping or escalation decision.

### Loop Engineering

The deliberate use of engineering loops to improve an AI-assisted result until acceptance criteria are met or escalation is required. It combines probabilistic assistance with repeatable evidence and human judgment.

### Validation

Evidence-producing checks used to evaluate correctness and risk. Validation can include automated tests, builds, static analysis, diff review, serialization review, and clearly separated manual Sitecore runtime checks.

### Guardrail

A constraint or control intended to prevent, detect, or limit unsafe or out-of-scope behavior. Guardrails can be procedural, architectural, technical, or organizational; they are not guarantees.

### Human approval gate

An explicit point where an accountable person must authorize a decision or operation. The toolkit uses approval gates for high-impact architecture, security, shared environments, serialization pushes, publishing, indexing, and releases.

### Planner

A person or future Agent role that decomposes an outcome into bounded work, dependencies, risks, validation, and stopping conditions. A plan remains subject to engineering review.

### Reviewer

A person or future Agent role that evaluates work against architecture, quality, security, evidence, and acceptance criteria. AI review supports but does not replace human accountability.

### Reference architecture

A reviewed model showing recommended structures, boundaries, responsibilities, and decisions for a class of solutions. It guides implementation without claiming to fit every Sitecore environment unchanged.

## Capability comparison

| Capability | Primary purpose | Executes work? | Typical scope |
| --- | --- | --- | --- |
| Instruction | Persist rules and context | No | Repository or matching paths |
| Skill | Package reusable knowledge and procedure | Not by itself | Bounded task type |
| Agent | Coordinate work, tools, checks, and handoffs | Through authorized tools | Multi-step role or outcome |
| Tool | Perform a concrete operation | Yes | Specific capability |
| Loop | Organize iteration and evidence | Coordinates execution | Task or lifecycle phase |

## Usage guidance

Choose the narrowest accurate term. Use **Prompt Template** for reusable prompt wording and **Engineering Template** for broader reusable engineering assets. Label product-specific behavior and link to current official documentation when capabilities can change.

See the [toolkit architecture](ARCHITECTURE.md) for how these concepts interact and the [project vision](PROJECT_VISION.md) for their intended outcomes.
