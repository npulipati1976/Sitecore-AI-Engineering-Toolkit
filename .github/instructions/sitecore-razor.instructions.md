---
applyTo: "**/*.cshtml"
---

# Sitecore Razor Instructions

- Keep Razor views focused on presentation. Do not add business logic, content queries, service location, or orchestration.
- Use an explicit view model and verify its type matches the controller action and rendering.
- Use the repository's safe field-rendering helpers and null-handling conventions. Handle missing datasource items, fields, links, and images deliberately.
- Preserve Experience Editor support with editable field rendering, meaningful empty states, and author-friendly messages that do not expose internals.
- Encode output by default. Treat intentional raw HTML as a reviewed exception with a trusted source and documented sanitization boundary.
- Do not hard-code Sitecore item, template, or field IDs; item paths; field names; database names; or site names unless an established repository constants or configuration pattern requires them.
- Keep markup accessible and consistent with existing front-end conventions.
- Verify view location, rendering definition, controller, action, model, template, and field alignment. Separate static/build validation from manual page and Experience Editor checks.
