---
applyTo: "**/App_Config/Include/**/*.config"
---

# Sitecore Configuration Instructions

- Use include patch files. Never edit or reproduce Sitecore product configuration directly.
- Match the repository's folder, file-name, patch-order, role, environment, and namespace conventions.
- Use the narrowest patch operation that expresses the change. Avoid replacing complete nodes when an attribute or child patch is sufficient.
- Determine whether the change applies to Content Management, Content Delivery, or both. Include role predicates using the solution's established approach.
- Preserve ordering dependencies between processors, pipelines, services, events, agents, settings, and sites.
- Do not place secrets or environment-specific production values in source control.
- Escalate authentication or security changes, global platform modules, pipelines, schema changes, shared-environment effects, publishing, and index rebuild behavior.
- Validate XML syntax, patch placement, role applicability, and the resulting effective configuration in an appropriate runtime when available. Report runtime inspection as a manual check.
