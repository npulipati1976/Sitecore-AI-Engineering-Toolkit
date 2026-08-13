# Security Review Workflow

This workflow structures an engineering review of Sitecore implementation changes for security risk. It does not replace organizational security processes, formal threat modeling, vendor guidance, compliance review, or professional penetration testing.

## Entry Criteria

- The change set, repository, supported Sitecore version/topology, and review objective are identified.
- Security, engineering, and risk-acceptance owners are known.
- Sensitive evidence can be handled through approved channels.

## Context Required

Discover relevant implementation, configuration and role patches, authentication/authorization integration, Sitecore item security, rendering/content flows, external integrations, dependencies, logging/error handling, deployment topology, tests, and applicable organizational controls under the [Context Engineering Specification](../ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Never infer configuration, secrets, access, or exploitability that evidence does not establish.

## Workflow Stages

| Stage | Responsible | Applicable Skills | Required evidence | Escalation conditions |
| --- | --- | --- | --- | --- |
| 1. Define Review Scope | Human security owner + [Sitecore Planner Agent](../../.github/agents/sitecore-planner.agent.md) | None required | Candidate, assets, environments, data classes, objectives, exclusions, owners | Scope omits a material boundary or requires specialist/legal review |
| 2. Context Discovery | Planner (Level 0) | Prerequisites from applicable Skills | Relevant code/config/content structure, topology, dependencies, tests, evidence gaps | Secrets/sensitive data exposure or inaccessible critical context |
| 3. Identify Trust Boundaries | Planner + human security owner | [Architecture Impact Assessment](../../.github/skills/architecture-impact-assessment/SKILL.md) | Actors, roles, systems, privilege transitions, administrative surfaces | Boundary or security architecture is ambiguous |
| 4. Identify Data/Input Flows | Planner | Architecture Impact Assessment, applicable MVC/template reviews | Sources, validation/transformation, storage, rendering, logging, external destinations | Sensitive-data classification or flow is unknown |
| 5. Review Implementation | Planner or [Sitecore Architecture Reviewer Agent](../../.github/agents/sitecore-architecture-reviewer.agent.md) (Level 0) | [Review Sitecore MVC Component](../../.github/skills/review-mvc-component/SKILL.md), [Review Test Coverage](../../.github/skills/review-test-coverage/SKILL.md) as applicable | Evidence for input validation, output encoding/Razor use, errors, logging, dependencies, admin behavior | Exploit testing, credential use, or unsupported specialist analysis is required |
| 6. Review Configuration | Reviewer | [Review Sitecore Configuration Patch](../../.github/skills/review-sitecore-configuration-patch/SKILL.md), [Review Sitecore Role Configuration](../../.github/skills/review-sitecore-role-configuration/SKILL.md), [Validate Sitecore Configuration](../../.github/skills/validate-sitecore-configuration/SKILL.md) | Patch scope/order, role exposure, secret references, unsafe settings and evidence gaps | Production configuration or credential access/change is requested |
| 7. Review Authentication/Authorization Impact | Reviewer + human security specialist | No dedicated security Skill | Auth flow and policy impact, authorization checks, Sitecore item-security evidence | Any authentication/authorization strategy change or uncertain control effectiveness |
| 8. Review Content/Rendering Security | Reviewer | Review Sitecore MVC Component, [Validate Sitecore Template Usage](../../.github/skills/validate-template-usage/SKILL.md) | Rendering inputs/outputs, datasource and item-security assumptions, authoring/admin exposure | Content-security behavior requires runtime or specialist validation |
| 9. Review External Integrations | Reviewer | Architecture Impact Assessment, configuration reviews | Endpoints, trust, authentication references, validation, failures, sensitive logging | Unknown third-party control, secret, data-transfer, or vendor risk |
| 10. Classify Findings | Reviewer; human security owner confirms disposition | None | Severity, confidence state, location, evidence, risk, remediation, Validation requirement | Potential Blocker/High issue or specialist verification is required |
| 11. Remediation Planning | Planner | Applicable existing Skills | Bounded plan, ownership, priority, Validation and approval needs | Security architecture/auth strategy change or unresolved risk acceptance |
| 12. Implementation where approved | [Sitecore Implementation Agent](../../.github/agents/sitecore-implementation.agent.md) (maximum Level 2) | Applicable implementation Skills | Approved local diff and implementation evidence | Production credential/configuration, shared environment, destructive action, scope drift |
| 13. Validation | [Sitecore Validation Agent](../../.github/agents/sitecore-validation.agent.md) (maximum Level 2) | [Validate Regression Impact](../../.github/skills/validate-regression-impact/SKILL.md), Review Test Coverage, applicable configuration/template Skills | Finding-specific checks, build/tests, regression and manual requirements with statuses | Agent would need to repair implementation, perform penetration testing, or exceed Level 2 |
| 14. Independent Review | Architecture Reviewer or qualified human not responsible for implementation | Applicable read-only review Skills | Re-tested finding, residual risk, severity-ranked independent findings | Independence unavailable or evidence remains inconclusive |
| 15. Human Security Approval | Authorized human security/risk owner | None | Approved remediation/risk disposition and release conditions | Blocker/High risk is unresolved or acceptance authority is absent |

## Review Areas

Assess input validation, output encoding and Razor rendering, authentication, authorization, Sitecore item security, secrets/configuration, external service calls, sensitive logging, error handling, dependency risk, unsafe configuration, and administrative functionality only where relevant to scope and evidence.

## Finding Classification

Use **Blocker**, **High**, **Medium**, or **Low**. Every finding must contain:

- location;
- evidence;
- risk;
- recommended remediation; and
- Validation requirement.

Label confidence as **confirmed issue**, **suspected risk**, or **requires specialist review**. Do not claim a vulnerability without supporting evidence. Severity and confidence are separate: a potentially severe concern may still require specialist confirmation.

## Validation

Use **PASS**, **FAIL**, **BLOCKED**, **NOT RUN**, and **MANUAL VALIDATION REQUIRED** under the [Validation Specification](../ai-engineering/VALIDATION_SPECIFICATION.md). Validation must map to each finding and cannot be performed by silently repairing the implementation.

## Human Approval Boundaries

The toolkit may assist with engineering review. It must not independently approve security architecture, change authentication or authorization strategy, rotate production credentials, modify production security configuration, approve production security risk, or perform production actions. Acceptance of unresolved Blocker/High risk requires an explicitly authorized human and applicable organizational process; toolkit Agents cannot grant it.

## Capability Gap

The toolkit has no dedicated security-review, dependency-vulnerability, threat-modeling, or penetration-testing Skill. Existing Skills support bounded engineering evidence only. Specialist security assessment and organizational risk acceptance remain external human responsibilities.

## Exit Criteria

- Scope, trust boundaries, data/input flows, and applicable review areas are documented.
- Every finding has severity, confidence, required fields, owner, and disposition.
- Approved remediation is validated and independently reviewed.
- Unresolved risks and specialist/manual requirements are explicit.
- Required human security approval is recorded.

```mermaid
flowchart TD
    A["Define Scope and Discover Context"] --> B["Trust Boundaries and Data Flows"]
    B --> C["Implementation, Configuration, Access, Content, Integration Review"]
    C --> D["Classify Evidence-Based Findings"]
    D --> E["Sitecore Planner Agent: Remediation Plan"]
    E --> G1{"Human Approval Required?"}
    G1 -- Approve --> F["Sitecore Implementation Agent: Approved Local Remediation"]
    G1 -- Specialist review --> S["Human Security Process"]
    F --> V["Sitecore Validation Agent"]
    V --> R["Independent Review"]
    R --> G2{"Human Security Approval"}
```

See the [Agent Specification](../ai-engineering/AGENT_SPECIFICATION.md), [Skill Specification](../ai-engineering/SKILL_SPECIFICATION.md), and [Skills library](../skills/README.md).
