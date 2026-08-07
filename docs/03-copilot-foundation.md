# GitHub Copilot Foundation

Milestone 2 establishes durable repository context for GitHub Copilot in Visual Studio Code and Visual Studio. The instructions describe architectural constraints and review expectations; they do not replace engineering judgment, tests, or runtime validation.

## How repository instructions are used

GitHub Copilot can use [repository-wide instructions](../.github/copilot-instructions.md) as context when it generates chat responses or code changes in the repository. The instructions should influence suggestions consistently, but they are not an enforcement mechanism. Developers and CI pipelines must still validate every result.

Files under [`.github/instructions/`](../.github/instructions/) provide additional guidance when a target path matches the file's `applyTo` pattern. A Razor change, for example, receives the repository rules plus the Razor-specific rules.

Support for instruction files can vary by IDE version and Copilot feature. Keep both Visual Studio and Visual Studio Code current, confirm the relevant custom-instructions setting is enabled, and inspect generated results rather than assuming instructions were applied.

## Repository-wide content

Use `.github/copilot-instructions.md` for concise, durable rules that apply broadly:

- supported platform and architectural assumptions;
- Helix dependency direction;
- security and intellectual-property boundaries;
- validation expectations; and
- operations that require escalation.

Do not put these items in the repository-wide file:

- task-specific acceptance criteria;
- temporary migration notes;
- long tutorials or large code samples;
- credentials, internal URLs, client details, or proprietary code;
- instructions that apply to only one path or file type; or
- commands that imply permission to change shared environments.

Put path-specific rules in `.github/instructions/`, explanatory material in `docs/`, and task details in the issue or working request.

## Instructions, skills, agents, tools, and loops

These concepts have separate responsibilities:

| Concept | Responsibility |
| --- | --- |
| Instructions | Persistent constraints and conventions for a repository or path |
| Skills | Future reusable knowledge and procedures for a bounded kind of task |
| Agents | Future coordination of multi-step work, tools, checkpoints, and handoffs |
| Tools | Concrete capabilities such as reading files, building projects, running tests, or inspecting diffs |
| Loops | Iteration through context, change, validation evidence, and refinement |

Milestone 2 creates instructions only. Skills and agents are planned for later milestones and must not be simulated by adding hidden workflows to instruction files.

## Sitecore example

Consider a request to add a promotional rendering in a Feature module. Repository instructions establish the Sitecore version, Helix direction, safe MVC practices, serialization boundaries, validation, and escalation rules. Feature instructions keep the capability self-contained; Razor instructions require a presentation-only view; serialization instructions keep the rendering and template items in a narrow module scope.

A responsible loop would:

1. Inspect the existing Feature module, conventions, templates, and rendering definitions.
2. Define the controller, service contract, explicit view model, view, and structural items.
3. Generate a bounded change without creating a dependency on another Feature module.
4. Build the affected project and run relevant tests.
5. Verify controller, action, view, template, field, rendering, and serialized item alignment.
6. Review the Git diff and list separate manual page and Experience Editor checks.

The instructions shape the work; build tools, tests, diff review, and human runtime checks provide evidence.

## Related guidance

- [Custom instructions](04-custom-instructions.md)
- [Getting started](01-getting-started.md)
- [Project roadmap](02-project-roadmap.md)
- [Contribution guide](../CONTRIBUTING.md)
