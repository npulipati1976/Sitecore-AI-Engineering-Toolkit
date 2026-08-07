# Sitecore AI Engineering Toolkit Instructions

Apply these repository-wide instructions when proposing, generating, reviewing, or explaining changes in this repository.

## Supported context

Assume Sitecore XM/XP 10.x, Sitecore MVC on .NET Framework, Helix architecture, Sitecore Content Serialization (SCS), and development in Visual Studio or Visual Studio Code unless the task states otherwise. Keep guidance suitable for enterprise solutions and vendor-neutral where practical.

Inspect the solution structure and existing conventions before proposing code. Do not invent project names, template IDs, item paths, configuration roles, serialization modules, or deployment behavior. State assumptions when repository evidence is incomplete.

## Instruction boundaries

- This file contains durable rules that apply across the repository.
- Files in `.github/instructions/` add rules for matching paths through their `applyTo` front matter.
- Future skills will package reusable knowledge or procedures for a defined task.
- Future agents will coordinate multi-step work, tools, validation, and review.
- Do not treat instructions as executable validation or as permission for high-impact operations.

When repository-wide and path-specific guidance both apply, follow both. Prefer the more specific rule only when it narrows, rather than contradicts, the repository-wide rule. Surface a conflict instead of guessing.

## Helix architecture

Preserve layer direction and module boundaries:

- Project modules may depend on Feature and Foundation modules.
- Feature modules may depend on Foundation modules.
- Foundation modules must not depend on Feature or Project modules.
- Avoid unrelated Feature-to-Feature dependencies. Move genuinely shared abstractions to an appropriate Foundation module only after architectural review.
- Keep module ownership explicit. Do not bypass boundaries through copied implementations, service location, static access, or configuration indirection.

Prefer the smallest module and layer that correctly owns the behavior. Treat changes to shared Foundation modules and global platform modules as architectural changes requiring escalation.

## Sitecore MVC

- Keep controllers thin: coordinate input, services, mapping, and result selection.
- Use explicit, purpose-built view models. Do not expose broad Sitecore objects to views without a demonstrated repository convention.
- Keep business logic, querying, and service resolution out of Razor views.
- Use safe field access and handle missing items, fields, context, and optional content deliberately.
- Do not hard-code item, template, or field IDs; item paths; field names; database names; or site names unless an established repository constants or configuration pattern requires it. Reuse generated constants, settings, query abstractions, or injected configuration already used by the solution.
- Prefer constructor dependency injection over service locator access.
- Preserve Experience Editor behavior, including editable fields, rendering parameters, empty states, datasource validation, and author-friendly error handling.
- Keep rendering definitions, controller names, actions, views, templates, fields, and models aligned.

## Sitecore configuration

- Add changes through include patch files; never modify Sitecore product configuration directly.
- Determine whether a setting, service, processor, or pipeline applies to Content Management, Content Delivery, or both.
- Preserve the repository's patch order, role predicates, environment handling, and file-naming conventions.
- Make the narrowest configuration change and document assumptions about topology or deployment transforms.

## Sitecore Content Serialization

- Serialize structural items that belong with code, such as templates, renderings, placeholders, and required settings items.
- Do not capture editorial content accidentally.
- Keep module scopes narrow and aligned with module ownership.
- Never recommend or run an unrestricted serialization pull or push.
- Preserve item IDs, parent relationships, paths, and ownership. Review moves, deletes, and scope changes explicitly.
- Treat any serialization push to a shared environment as an escalated operation requiring approval and a reviewed scope.

## Validation

Select checks according to the change and report automated and manual evidence separately.

Automated or static checks should include, when the repository provides the required commands, tests, or tooling:

1. Build each affected project.
2. Run relevant automated tests.
3. Build the full solution where practical.
4. Run available tests or static review for rendering, controller, action, and view alignment.
5. Run available tests or static review for template, field, and model alignment.
6. Review serialization scopes and serialized item changes.
7. Review the complete Git diff for unintended files, secrets, generated output, and boundary violations.

Compilation and static review provide partial evidence only; they do not verify the Sitecore content tree, effective runtime configuration, dependency injection, presentation details, publishing behavior, or Experience Editor behavior.

Manual runtime checks should be listed separately and cover relevant page rendering, datasource and field behavior, Experience Editor behavior, authoring states, role-specific behavior, publishing effects, and operational impact. Never claim a manual or automated check was performed without evidence.

## Escalation and safety

Stop and request explicit review or approval before changes or operations involving:

- shared Foundation behavior or global platform modules;
- authentication, authorization, identity, secrets, or other security controls;
- build, release, deployment, or infrastructure pipelines;
- template, database, index, or other schema changes;
- shared environments or production-like data;
- serialization pushes;
- publishing operations; or
- index rebuilds.

Explain the proposed scope, impact, rollback approach, and validation plan. Do not execute an operational action merely because documentation or code describes it.

## Quality and intellectual property

Follow existing naming, formatting, error handling, and test conventions. Prefer focused changes over broad rewrites. Do not include credentials, client data, proprietary client or employer code, licensed Sitecore product files, or confidential configuration.

This is an independent community project and is not affiliated with or endorsed by Sitecore, GitHub, Microsoft, or OpenAI.
