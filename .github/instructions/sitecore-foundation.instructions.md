---
applyTo: "**/Foundation/**"
---

# Sitecore Foundation Layer Instructions

Apply these rules to files owned by Helix Foundation modules.

- Foundation provides shared technical capabilities and stable abstractions; it must not contain feature-specific business behavior.
- Never depend on Feature or Project modules.
- Minimize transitive dependencies and public surface area because changes can affect many consumers.
- Do not move code into Foundation solely to resolve a dependency violation. Confirm that the responsibility is genuinely shared.
- Preserve backward compatibility where practical and identify all known consumers before changing a public contract.
- Treat shared Foundation behavior, global platform modules, authentication, security, pipelines, schema, publishing, and indexing changes as escalation points.
- Validate the affected project and tests, review known consumers, and run a full solution build where practical.
