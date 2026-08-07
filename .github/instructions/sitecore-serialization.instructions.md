---
applyTo: "**/*.module.json,**/items/**/*.yml,**/items/**/*.yaml"
---

# Sitecore Content Serialization Instructions

- Keep structural items with their owning code module. Typical candidates include templates, renderings, placeholders, and required settings items.
- Do not serialize editorial pages, media, or author-managed content unless an explicitly reviewed repository standard requires it.
- Keep each module scope narrow, deterministic, and aligned with Helix ownership. Avoid broad roots that capture unrelated descendants.
- Never recommend or perform unrestricted pull or push operations.
- Preserve item IDs, parent relationships, paths, language/version intent, and references. Review renames, moves, deletes, and parent changes carefully.
- Do not hand-edit serialized item data when the established workflow requires Sitecore tooling. Follow the repository's normalization and conflict-resolution conventions.
- Review the Git diff for unexpected content, orphaned children, ID churn, scope expansion, and credentials or client data.
- Escalate every push to a shared environment. State the exact modules, target, expected changes, rollback approach, and required approval.
