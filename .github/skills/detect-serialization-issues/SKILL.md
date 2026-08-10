---
name: detect-serialization-issues
description: Identify evidence-supported structural and source-control problems in serialized Sitecore items, including identity, parents, moves, deletions, scope, ownership, format, missing items, accidental content, and broken code references. Use for static diagnosis without modifying files.
---

# Detect Sitecore Serialization Issues

## Name
Detect Sitecore Serialization Issues
## Purpose
Detect common serialization problems and identify the next safe correction or check.
## Use When
Use during diagnosis, pull request review, or investigation of unexpected serialized changes.
## Do Not Use When
Do not use to repair files automatically, mutate environments, or claim defects without evidence.
## Preconditions
- The scope, expected structure, ownership, and available evidence are known.
- Relevant files and consumers are available read-only.
- Any command execution is separately authorized.
## Required Context
Follow the [Context Engineering Specification](../../../docs/ai-engineering/CONTEXT_ENGINEERING_SPECIFICATION.md). Inspect serialization configuration, expected and actual items, IDs and parents, owning modules, comparison baseline, consuming constants and code, and intended change scope. Declare missing evidence.
## Procedure
1. Bound the modules, items, and expected change.
2. Check format and serialization structure.
3. Detect duplicate IDs and broken or missing parent references.
4. Detect unexpected moves, deletions, broad scopes, and unrelated modules.
5. Detect editorial content in structural modules and items without apparent owners.
6. Compare expected templates, fields, renderings, datasources, and placeholders with serialized items.
7. Check code references for missing fields or items where evidence is available.
8. Rank supported issues and identify the next safe check or correction.
## Constraints
- Typical Decision Authority is Level 0 — Read Only.
- Do not modify files, regenerate IDs, or run pull or push operations.
- Do not label an anomaly a defect without supporting evidence.
- Separate confirmed issues from uncertainty requiring review.
## Validation
Apply the [Validation Specification](../../../docs/ai-engineering/VALIDATION_SPECIFICATION.md). Validate the inspection boundary, format, identity, parents, ownership, expected structure, consuming references, unrelated changes, and Git diff; report unexecuted checks accurately.
## Escalation Conditions
Escalate duplicate or changed IDs, destructive deletes, unresolved parents, unknown ownership, broad cross-module impact, missing baseline, shared environments, or potentially irreversible correction.
## Completion Criteria
Complete when each supported issue has evidence and severity and uncertainties are identified as required next checks rather than asserted defects.
## Expected Output
For each result report Issue, Evidence, Severity (Blocker, High, Medium, or Low), Likely impact, and Recommended next check or correction; include inspected scope and gaps.
