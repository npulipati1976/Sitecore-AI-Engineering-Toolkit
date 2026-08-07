# Path-Specific Custom Instructions

Path-specific instructions add focused rules when GitHub Copilot works with matching files. They complement the [repository-wide instructions](../../.github/copilot-instructions.md) and keep specialized guidance out of the global context.

## Instruction format

Each file in [`.github/instructions/`](../../.github/instructions/) uses Markdown with YAML front matter:

```markdown
---
applyTo: "**/*.cshtml"
---

# Razor Instructions

- Keep views focused on presentation.
```

The `applyTo` value is a glob pattern evaluated against repository-relative paths. Use forward slashes and quote the value. `**` matches across directories, `*` matches within one path segment, and comma-separated patterns can cover related file types.

Examples in this repository include:

| Concern | Pattern | Purpose |
| --- | --- | --- |
| C# by Helix layer | `**/Feature/**`, `**/Foundation/**`, `**/Project/**` | Apply dependency and ownership rules to all files in each layer, including C# |
| Razor | `**/*.cshtml` | Apply presentation, model, safety, and Experience Editor rules |
| Configuration | `**/App_Config/Include/**/*.config` | Apply Sitecore include-patch and role rules |
| Serialization | `**/*.module.json,**/items/**/*.yml,**/items/**/*.yaml` | Apply SCS scope and item-integrity rules |

Patterns must reflect the repository's actual layout. If a solution uses a different convention, update the patterns deliberately and test representative paths.

## Combining instructions without conflict

A file can match more than one instruction set. A Razor view under a Feature module, for example, should follow repository-wide, Feature-layer, and Razor rules.

To avoid conflicts:

- keep architecture and safety invariants in repository-wide instructions;
- let path-specific files narrow those invariants for one layer or file type;
- use consistent terms for Helix layers, Sitecore roles, and validation;
- avoid duplicating long passages that can drift independently;
- do not use a path-specific rule to reverse a repository-wide rule; and
- surface unresolved conflicts for human review rather than defining an arbitrary precedence rule.

## Applied examples

### C# in a Feature module

A file at `src/Feature/Navigation/code/Controllers/NavigationController.cs` matches the Feature pattern. Copilot should keep the controller thin, inject services, return an explicit view model, avoid Project dependencies, and avoid unrelated Feature dependencies.

### Razor

A file at `src/Feature/Navigation/code/Views/Navigation/Navigation.cshtml` matches both Feature and Razor patterns. It should contain presentation logic only, use safe field rendering, encode output, and preserve Experience Editor behavior.

### Configuration

A file at `src/Foundation/Indexing/code/App_Config/Include/Foundation/Foundation.Indexing.config` matches Foundation and configuration patterns. It must remain a patch include, respect CM/CD applicability and patch order, and receive escalation review if it changes global indexing behavior.

### Serialization

A file at `src/Feature/Navigation/items/Navigation.module.json` matches Feature and serialization patterns. Its scope should include only structural items owned by Navigation. A pull should be bounded to reviewed modules, and a push to a shared environment requires explicit approval.

## Maintenance

Review instructions when repository layout, supported Sitecore versions, IDE behavior, build tooling, or architecture standards change. For each update:

1. Confirm the rule is durable and belongs at repository or path scope.
2. Test `applyTo` patterns against representative matching and nonmatching paths.
3. Compare overlapping instruction files for contradictions.
4. Keep wording concise and testable.
5. Review relative links and the complete Git diff.
6. Document changes that affect contributor workflow or validation expectations.

Remove obsolete guidance rather than layering exceptions indefinitely. Changes to architectural or security rules should receive maintainer review.

## Boundaries

Custom instructions provide context; they are not future skills or agents. They do not execute tools, grant operational approval, or prove that a build, test, serialization operation, publish, or index rebuild succeeded.

See the [Copilot foundation](COPILOT_FOUNDATION.md) for the broader model and the [contribution guide](../../CONTRIBUTING.md) for repository quality expectations.
