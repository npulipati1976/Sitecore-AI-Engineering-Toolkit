# Contributing

Thank you for helping improve the Sitecore AI Engineering Toolkit. Contributions should be practical, reviewable, secure, and useful to the broader Sitecore engineering community.

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- Report reproducible bugs and documentation gaps.
- Propose capabilities or workflow improvements.
- Improve technical explanations, examples, and validation guidance.
- Review issues and pull requests.
- Validate guidance against supported Sitecore environments and share sanitized findings.

Use the repository issue templates before beginning substantial work. Discuss large or architectural changes in an issue so scope and acceptance criteria can be agreed upon.

## Branch naming

Create a focused branch from the repository's current default branch. Use a short, descriptive name with one of these prefixes:

- `feature/` for new capabilities;
- `fix/` for corrections;
- `docs/` for documentation; or
- `chore/` for repository maintenance.

For example: `docs/clarify-loop-validation`.

## Commit guidance

Keep commits small, coherent, and easy to review. Write imperative commit subjects that explain the outcome, such as `Document serialization validation boundaries`. Avoid unrelated formatting or generated-file changes. Reference an issue when one exists.

## Pull request expectations

A pull request should:

- explain the problem, approach, and affected scope;
- link the relevant issue;
- identify applicable Sitecore versions, topologies, IDEs, and tools;
- describe validation performed and its results;
- disclose limitations, risks, and follow-up work;
- contain no secrets, client data, telemetry exports, or proprietary material; and
- remain focused enough for a reviewer to evaluate confidently.

Authors should respond constructively to review feedback. Maintainers may request changes to protect quality, security, licensing, scope, or long-term maintainability.

## Markdown quality

Use concise headings, descriptive link text, consistent terminology, and fenced code blocks with language identifiers. Wrap commands and identifiers in backticks. Check spelling, relative links, formatting, and `git diff --check` before submitting. Documentation should distinguish tested facts from recommendations or assumptions.

## Sitecore examples and intellectual property

Only contribute material that you have the right to license under this project's MIT License. Examples must be original, minimal, and safe to publish. Do not copy licensed Sitecore product files, decompiled code, restricted documentation, customer implementations, or content covered by a nondisclosure agreement.

You must not contribute proprietary client or employer code, configuration, data, prompts, or internal documentation. Remove names, identifiers, URLs, credentials, connection strings, tokens, and business data from all examples and evidence. When demonstrating an integration, use synthetic values and explain any required licensed dependencies without redistributing them.

## Tool and vendor references

Guidance should remain vendor-neutral where practical. It may explicitly support GitHub Copilot, Visual Studio Code, Visual Studio, Sitecore products, and Azure DevOps when that support is relevant and clearly scoped. Avoid marketing claims and distinguish community guidance from vendor documentation.

## Licensing

By submitting a contribution, you agree that it may be distributed under the [MIT License](LICENSE). You retain responsibility for confirming that your contribution is legally shareable.
