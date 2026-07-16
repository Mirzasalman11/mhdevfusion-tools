# Security Policy

MHDevFusion takes reports about website, tool, dependency, privacy, and content-security issues seriously.

## Supported version

Security fixes are applied to the current production version of [tools.mhdevfusion.com](https://tools.mhdevfusion.com) and the latest revision of the default repository branch. Historical deployments and third-party forks are not supported.

## Report a vulnerability

Please do **not** open a public GitHub issue for a vulnerability.

Email [mhdevfusion@gmail.com](mailto:mhdevfusion@gmail.com) with:

- A concise description of the issue and its possible impact
- The affected URL, tool, file, or dependency
- Reproduction steps or a minimal proof of concept
- Browser, operating system, and relevant versions
- Screenshots or logs with secrets and personal data removed
- Any suggested mitigation, if known

Use the subject line `Security report: <short description>`.

## Responsible disclosure

- Test only with accounts, files, and systems you own or have permission to use.
- Do not access, retain, alter, or disclose another person’s data.
- Avoid denial-of-service testing, automated traffic floods, spam, social engineering, and destructive actions.
- Give maintainers a reasonable opportunity to investigate and deploy a correction before publishing details.
- Stop testing and report immediately if you encounter private information.

## Response process

The team will aim to acknowledge a complete report within five business days. Validation, remediation, and disclosure timing depend on severity and complexity. A report may be closed when it cannot be reproduced, describes intended behavior, or falls outside the scope below.

## In scope

- Cross-site scripting, injection, or unsafe client-side rendering
- Exposure of secrets or personal data
- Tool behavior that contradicts documented local-processing guarantees
- Vulnerable production dependencies with a demonstrated impact
- Authentication or authorization issues if protected functionality is introduced
- Security-header, routing, or deployment flaws with a practical exploit

## Generally out of scope

- Missing headers without a demonstrated security impact
- Self-XSS that cannot affect another user
- Rate-limit observations that do not expose data or disrupt service
- Third-party websites linked from MHDevFusion
- Social engineering or physical security
- Automated scanner output without manual validation
- Content, formula, or SEO corrections that are not security vulnerabilities

Thank you for reporting issues responsibly.
