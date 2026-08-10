# Sitecore MVC Architecture

Use these principles with the repository's existing architecture decisions. Repository evidence takes precedence over generic examples.

## Module Ownership

In a typical Helix solution, Feature modules own business capabilities, Foundation modules own genuinely reusable technical infrastructure, and Project modules compose sites and applications. Existing repositories may refine these boundaries; inspect current ownership and dependencies before proposing a module or moving code. Avoid unrelated Feature-to-Feature dependencies and do not use Foundation as a default destination for shared-looking code.

## Typical MVC Component Structure

```text
Feature.Module
|-- Controllers
|-- Services
|-- Models or ViewModels
|-- Views
|-- Dependency Injection
|-- App_Config Include
|-- Serialization
`-- Tests
```

This structure is conceptual. Follow the repository's actual project and folder conventions.

## Rendering Types

A **Controller Rendering** is appropriate when a request needs orchestration, data aggregation, conditional behavior, dependency injection, or explicit mapping before rendering a view.

A **View Rendering** can be appropriate for a presentation-focused component whose model and datasource behavior are supplied by established Sitecore and repository conventions. It should not be used to hide substantial logic in Razor.

Neither rendering type is universally superior. Select the smallest type that satisfies the use case and repository conventions.

## Controller Responsibilities

Controllers should coordinate dependencies, obtain data, map it to an explicit View Model, handle invalid or missing datasources safely, and return the intended view or result. They should not contain large business rules, infrastructure implementation, or rendering markup.

## Services and Repositories

Introduce a service when behavior is reusable, independently testable, or would make the controller responsible for business or orchestration logic. Introduce a repository when data-access behavior benefits from an explicit boundary. Do not add abstractions for simple mapping or to imitate a pattern without a concrete responsibility.

## View Models

Explicit View Models define the presentation contract, limit data exposed to Razor, and make template-to-field-to-output alignment reviewable. Include only what the view needs and define safe default or missing-data behavior.

## Razor Views

Keep Razor focused on presentation. Handle null and missing values safely, preserve Experience Editor field editing and empty states, and encode untrusted output. Do not move business or repository access logic into `.cshtml` files.

## Sitecore Item Relationships

```text
Rendering Definition -> Controller or View -> Datasource Template -> Datasource Item -> Template Fields -> View Model -> Razor
```

Validate these relationships together. A compiling project does not prove that rendering items, datasource rules, fields, serialization, and code align.

## Dependency Injection

Prefer the repository-established dependency injection and include-patch patterns. Avoid service locator access from controllers and do not invent registration conventions without evidence.

## Experience Editor

Define expected datasource selection, editable fields, missing-datasource behavior, useful empty states, and authoring usability. Authoring behavior may require manual validation on an authorized CM environment.

## Caching

Configure caching intentionally. Vary-by choices depend on datasource, device, user, query, site, language, personalization, and component behavior. Do not invent caching settings without repository evidence and review runtime implications before changing them.

## Validation

Apply the [Validation Specification](../../ai-engineering/VALIDATION_SPECIFICATION.md). Validate syntax, builds, relevant tests, Helix ownership, code-to-item alignment, complete Git diff, and manual Sitecore runtime and Experience Editor behavior as applicable.
