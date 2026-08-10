# Sitecore Search Architecture

## Indexes and Crawlers

Confirm index purpose, database, role, root, crawler, strategy, and ownership from effective configuration. Do not assume an index exists across every environment or role.

## Computed Fields

Use computed fields for index-time derivation when justified. Review type, field mapping, assembly registration, null behavior, rebuild need, performance, and consumers.

## Search Configuration

Use include patches and repository naming, field-map, index, role, and environment conventions. Avoid hard-coded index names when established configuration or abstractions exist.

## Rendering and Search Interaction

Keep querying and mapping outside Razor. Define paging, sorting, filtering, security, empty results, Experience Editor behavior, and datasource influence explicitly.

## Performance

Bound queries, select required fields, use appropriate filters and paging, review caching, and measure relevant behavior. Avoid broad result materialization and unbounded queries.

## Rebuild Considerations

A rebuild may affect availability, load, shared environments, and release sequencing. Determine whether configuration or schema changes require one, but never execute it without authorization.

## Validation

Validate configuration, index and field mappings, computed fields, consuming code, query behavior, performance evidence, roles, deployment, and manual environment checks under the [Validation Specification](../../ai-engineering/VALIDATION_SPECIFICATION.md).
