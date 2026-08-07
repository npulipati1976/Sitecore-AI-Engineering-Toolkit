# Security Policy

## Reporting a vulnerability privately

Report suspected vulnerabilities through GitHub's private vulnerability reporting feature for this repository when it is available. Open the repository's **Security** tab, choose **Report a vulnerability**, and provide a concise description, affected files or workflows, reproduction steps, impact, and any suggested mitigation.

If private vulnerability reporting is unavailable, contact the project maintainer through the contact method listed on the maintainer's GitHub profile. State that the message concerns a security report and share sensitive technical details only through a private channel agreed with the maintainer.

Allow reasonable time for acknowledgment and investigation before public disclosure. The project will coordinate disclosure based on severity, available mitigations, and risk to users, but cannot guarantee a specific response or remediation timeline.

## Do not report publicly

Do not open a public issue, discussion, or pull request containing:

- an unpatched vulnerability or working exploit;
- production credentials, tokens, keys, certificates, or connection strings;
- client, customer, employee, or other personal data;
- confidential infrastructure details or private repository content; or
- proprietary client or employer code.

If sensitive data is exposed, revoke or rotate the affected secret through its owning system. Deleting a GitHub comment or commit is not sufficient remediation.

## Scope

Security reports should concern content maintained in this repository, including unsafe behavior in scripts or workflows, insecure example configurations, dependency or supply-chain risks introduced by the toolkit, accidental disclosure of sensitive data, or guidance that creates a credible security vulnerability when followed as documented.

General Sitecore product vulnerabilities, GitHub Copilot behavior, IDE vulnerabilities, cloud platform incidents, and issues in third-party dependencies should be reported to their respective vendors unless this repository introduces or materially worsens the risk. Questions, feature requests, and non-security defects belong in the public issue templates.

## Safe evidence

Use synthetic, minimal reproduction data. Never send production credentials, tokens, connection strings, private keys, client data, production database copies, or proprietary source code. Redact logs and screenshots before sharing them. The maintainer may request additional sanitized information during investigation.

This policy covers the current repository content. It does not promise support for production Sitecore environments or third-party products.
