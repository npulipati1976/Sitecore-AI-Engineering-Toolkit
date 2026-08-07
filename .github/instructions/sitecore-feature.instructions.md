---
applyTo: "**/Feature/**"
---

# Sitecore Feature Layer Instructions

Apply these rules to files owned by Helix Feature modules.

- Keep each module centered on one business capability. Do not add unrelated behavior because the module is convenient.
- Depend on Foundation modules and platform APIs where practical. Avoid unrelated Feature-to-Feature dependencies. Before changing an established cross-feature reference, inspect the solution's conventions and ownership; escalate any new cross-feature contract or material boundary change for architectural review.
- Never depend on Project modules.
- Keep public contracts small and intentional. Do not expose implementation details to enable another Feature module.
- Put reusable technical abstractions in Foundation only when they are genuinely shared and have received architectural review.
- Keep controllers thin, use explicit view models, resolve services through dependency injection, and keep business logic out of Razor.
- Align code, configuration patches, views, templates, renderings, and serialization modules under the same feature ownership.
- Validate the affected Feature project and tests, then verify consuming Project composition where practical.
