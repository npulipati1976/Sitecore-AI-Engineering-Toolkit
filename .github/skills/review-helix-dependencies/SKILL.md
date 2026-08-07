---
name: review-helix-dependencies
description: Perform a read-only review of Sitecore Helix module ownership, project references, dependency direction, cohesion, and shared-module impact. Use for proposed or implemented changes that may cross Project, Feature, or Foundation boundaries and require severity-ranked findings.
---

# Review Helix Dependencies

## Name

Review Helix Dependencies

## Purpose

Identify Helix architecture violations and ownership risks, then recommend the smallest safe correction without modifying code by default.

## Use When

Use during planning, implementation review, pull request review, or investigation of module dependency changes.

## Do Not Use When

Do not use as a general code-quality review, to approve an architecture exception, or to modify dependencies without explicit authority.

## Preconditions

- The affected change or proposal is available.
- The repository's Helix layout and project files can be inspected.
- Existing architecture decisions and known exceptions are available.
- Review scope is explicit.

## Required Context

Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Identify:

- Affected Project, Feature, and Foundation modules
- Project and package references
- Namespace and service-contract usage
- Module ownership and cohesion
- Existing related Feature-to-Feature conventions
- Consumers of shared Foundation behavior
- Relevant architecture decisions and proposed intent

## Procedure

1. Determine every affected module and its Helix layer.
2. Inspect direct and material transitive references and dependencies.
3. Determine the intended owner of each responsibility and contract.
4. Apply these rules:
   - Project MAY reference Feature and Foundation.
   - Feature MAY reference Foundation.
   - Foundation MUST NOT reference Feature or Project.
   - Feature MUST NOT reference Project.
   - Unrelated Feature-to-Feature references SHOULD be avoided; evaluate established related conventions rather than prohibiting every reference blindly.
   - Foundation SHOULD contain genuinely shared technical capabilities, not displaced Feature behavior.
5. Identify violations, ambiguous ownership, cohesion problems, and shared-module impact.
6. Classify each finding as Blocker, High, Medium, or Low.
7. Recommend the smallest safe correction and required architectural review.

## Constraints

- Default Decision Authority is Level 0 - Read Only.
- Do not modify project files, code, configuration, or architecture records by default.
- Do not invent module ownership or approved exceptions.
- Do not recommend moving code to Foundation solely to silence a dependency violation.
- Do not treat a compiling solution as proof of valid Helix architecture.

## Validation

Apply V4 and V7 of the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md), plus V2 or V3 evidence when already available.

Verify:

- Module classification and ownership evidence
- Direct and transitive dependency direction
- Shared-module consumers
- Complete Git diff or proposal scope
- Existing architecture decisions and exceptions

## Escalation Conditions

Escalate a new cross-Feature contract, shared Foundation change, global-platform impact, unclear ownership, security boundary, architecture exception, or incomplete critical repository evidence.

## Completion Criteria

Complete when all affected modules and dependencies were inspected, every finding has evidence and severity, the smallest safe correction is stated, and unresolved architecture decisions are escalated.

## Expected Output

For each finding report:

- **Severity:** Blocker, High, Medium, or Low
- **Affected module/file:** Exact evidence location
- **Issue:** Dependency or ownership problem
- **Why it matters:** Architectural impact
- **Recommended correction:** Smallest safe change
- **Approval needed:** Human or architecture decision

Conclude with reviewed scope, evidence, assumptions, and overall status.
