# Sitecore MVC Patterns

These patterns describe reusable implementation choices without replacing repository-specific coding standards.

## Pattern 1 — Thin Controller

```text
Controller -> Service or Data Access -> View Model -> View
```

Let the controller coordinate the request, handle invalid context, map the result, and select the view. Put business or reusable data behavior behind an existing service or repository boundary when justified.

## Pattern 2 — Explicit View Model

Expose a presentation contract rather than the full Sitecore item:

```csharp
public sealed class PromoCardViewModel
{
    public string Heading { get; set; }
    public string Summary { get; set; }
    public string LinkUrl { get; set; }
    public bool IsEditing { get; set; }
}
```

Use repository conventions for immutability, nullable reference handling, field-rendering metadata, and mapping.

## Pattern 3 — Safe Datasource Handling

Treat a missing datasource, an unresolved datasource item, and missing fields as expected states. Define whether the component returns an empty result, a safe default, or an Experience Editor message. Never dereference an item or field without applying the repository's safety pattern.

## Pattern 4 — Repository Pattern Where Needed

A repository or service adds value when it isolates nontrivial queries, data-source selection, mapping, caching, or behavior used by more than one caller. Direct Sitecore access may be acceptable for a small component when repository conventions allow it and the controller remains focused. Avoid interfaces that merely wrap one property access without a meaningful boundary.

## Pattern 5 — Experience Editor Friendly Rendering

Use the established field-rendering approach for editable fields. Provide a useful authoring empty state when content is missing, keep datasource selection understandable, and verify both normal and editing modes manually when required.

## Pattern 6 — Configuration by Patch

Register services and configuration through include patches following [Custom Instructions](../../copilot/CUSTOM_INSTRUCTIONS.md#configuration). Never edit Sitecore product configuration directly; preserve naming, patch order, and CM/CD role applicability.

## Pattern 7 — Structural Items with Code

Version templates, rendering definitions, datasource templates, placeholder settings, and other structural items with their implementation when repository ownership requires it. Keep serialization scope narrow, preserve item IDs and parents, and exclude accidental editorial content.

## Anti-Patterns

- Exposing `Sitecore.Data.Items.Item` as the View Model everywhere
- Placing business logic in `.cshtml`
- Using service locator access in controllers
- Hard-coding item paths or IDs without an established constants convention
- Creating large, multi-purpose controllers
- Creating unnecessary Foundation modules
- Treating build success as feature completion
