# Sitecore Search Patterns

## Search Component

Use an injected search service to validate inputs, select the configured index, construct a bounded query, map results to an explicit View Model, and return a presentation-only view.

## Computed Field

Create a computed field only when index-time derivation improves a known query contract. Keep ownership, type mapping, registration, and rebuild implications explicit.

## Search Result Rendering

Define paging, sorting, filtering, no-results behavior, encoding, and Experience Editor behavior without exposing search documents directly to Razor.

## Search Performance

Use filters, projections, paging, appropriate caching, and measured evidence. Review personalization and security implications before caching results.

## Index Ownership

Assign configuration and computed fields to the module that owns the search capability; treat shared index changes as platform impact.

## Anti-Patterns

- Querying the wrong index
- Rebuilding without evidence or approval
- Hard-coded index names
- Bypassing an established search abstraction
- Ignoring caching, paging, security, or performance
