---
applyTo: "**/Project/**"
---

# Sitecore Project Layer Instructions

Apply these rules to Helix Project modules and solution-composition code.

- Use Project modules for site composition, branding, tenant-specific assembly, and application entry points.
- Project may depend on Feature and Foundation modules. Feature and Foundation modules must not depend on Project.
- Do not place reusable feature behavior or shared technical services in Project modules.
- Prefer composition and configuration over copying or overriding Feature implementations.
- Keep site-specific controllers and views thin and explicit when they are genuinely owned by the composition layer.
- Confirm CM/CD role behavior, configuration patch order, rendering definitions, presentation details, and serialization ownership.
- Validate affected projects and tests, then build the complete composed solution where practical.
