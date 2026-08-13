# Enterprise Engineering Workflows

Enterprise workflows compose the toolkit's existing [Context Engineering](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md), [Agents](../ai-engineering/AGENT_SPECIFICATION.md), [Skills](../ai-engineering/SKILL_SPECIFICATION.md), Tools, [Validation](../ai-engineering/VALIDATION_SPECIFICATION.md), and Human Approval into delivery sequences.

```text
Engineering Requirement
        ↓
Context Discovery
        ↓
Planner Agent
        ↓
Applicable Skills
        ↓
Implementation Agent
        ↓
Validation Agent
        ↓
Architecture Reviewer
        ↓
Human Approval
        ↓
Delivery
```

Workflows orchestrate existing assets; they do not duplicate Skill procedures. Agents select and invoke only the Skills justified by discovered repository context, remain within their declared Decision Authority, and escalate when the next action exceeds it. Completion requires Validation evidence. Humans retain approval at repository, shared-environment, production, and other high-impact boundaries.

The sequence is adaptable: stages or Skills that are demonstrably not applicable may be omitted when that decision and its evidence are recorded. The governing pattern remains **Context → Plan → Implement → Validate → Review → Human Approval** where applicable.

| Workflow | Purpose | Typical Risk | Primary Agents |
| --- | --- | --- | --- |
| [Feature Development](FEATURE_DEVELOPMENT.md) | Deliver a new Sitecore capability end to end | Cross-domain design and regression impact | Planner, Implementation, Validation, Architecture Reviewer |
| [Bug Fix](BUG_FIX.md) | Correct a confirmed defect with the smallest safe change | Treating symptoms or changing unrelated behavior | Planner, Implementation, Validation; Architecture Reviewer when relevant |
| [Production Hotfix](PRODUCTION_HOTFIX.md) | Contain and correct an urgent production issue | Operational impact under time pressure | Planner, Implementation, Validation, Architecture Reviewer, with explicit human gates |
| [Release Readiness](RELEASE_READINESS.md) | Determine whether a bounded release is safe to deploy | Missing, inconsistent, or unreviewed release evidence | Planner, Validation, Architecture Reviewer; Implementation for approved local remediation |

Use the [Skills library](../skills/README.md) to select established procedures and the toolkit's [four existing Agents](../README.md#agents) for bounded orchestration.
