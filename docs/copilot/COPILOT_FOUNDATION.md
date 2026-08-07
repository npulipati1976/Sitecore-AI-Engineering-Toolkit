# GitHub Copilot Foundation

The Copilot Foundation release establishes durable repository context for GitHub Copilot in Visual Studio Code and Visual Studio. The instructions describe architectural constraints and review expectations; they do not replace engineering judgment, tests, or runtime validation.

## How repository instructions are used

GitHub Copilot can use [repository-wide instructions](../../.github/copilot-instructions.md) as context on supported surfaces. The instructions should influence suggestions, but they are not an enforcement mechanism. Developers and CI pipelines must still validate every result.

Files under [`.github/instructions/`](../../.github/instructions/) provide additional guidance on supported surfaces when a target path matches the file's `applyTo` pattern. A Razor change in Copilot Chat for Visual Studio or Visual Studio Code, for example, can receive the repository rules plus the Razor-specific rules.

Support differs by environment and Copilot feature:

| Environment and feature | Repository-wide | Path-specific | Agent instructions |
| --- | --- | --- | --- |
| Visual Studio Code: Copilot Chat | Yes | Yes | Yes |
| Visual Studio Code: Copilot code review | Yes | No | No |
| Visual Studio: Copilot Chat | Yes | Yes | No |
| Visual Studio: Copilot code review | Yes | No | No |
| GitHub.com: Copilot Chat | Yes | No | No |
| GitHub.com: Copilot cloud agent | Yes | Yes | Yes |
| GitHub.com: Copilot code review | Yes | Yes | Yes |

This matrix reflects GitHub's current [custom-instructions support reference](https://docs.github.com/en/copilot/reference/custom-instructions-support) and can change. Keep the IDE and Copilot extension current, confirm relevant settings are enabled, and inspect response references or generated results rather than assuming instructions were applied. Visual Studio supports repository-wide and path-specific instructions for Copilot Chat, but it does not support every agent customization available to Visual Studio Code or GitHub.com agents.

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

The Copilot Foundation release creates instructions only. Skills and agents are planned for later release phases and must not be simulated by adding hidden workflows to instruction files.

## Sitecore example

Consider a request to add a promotional rendering in a Feature module. Repository instructions establish the Sitecore version, Helix direction, safe MVC practices, serialization boundaries, validation, and escalation rules. Feature instructions keep the capability self-contained; Razor instructions require a presentation-only view; serialization instructions keep the rendering and template items in a narrow module scope.

A responsible loop would:

1. Inspect the existing Feature module, conventions, templates, and rendering definitions.
2. Define the controller, service contract, explicit view model, view, and structural items.
3. Generate a bounded change without adding an unrelated Feature dependency; preserve reviewed existing conventions and escalate a new cross-feature contract.
4. Build the affected project and run relevant tests.
5. Verify controller, action, view, template, field, rendering, and serialized item alignment.
6. Review the Git diff and list separate manual page and Experience Editor checks.

The instructions shape the work; build tools, tests, diff review, and human runtime checks provide evidence.

## Related guidance

- [Custom instructions](CUSTOM_INSTRUCTIONS.md)
- [Getting started](../getting-started/README.md)
- [Project roadmap](../overview/ROADMAP.md)
- [Contribution guide](../../CONTRIBUTING.md)
