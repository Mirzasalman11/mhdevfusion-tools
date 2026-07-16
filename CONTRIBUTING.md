# Contributing to the MHDevFusion Showcase

Thank you for helping improve the MHDevFusion tools website or its GitHub showcase. Contributions should be accurate, focused, accessible, and easy to review.

## Before you begin

1. Search existing issues and pull requests to avoid duplicate work.
2. Open an issue for a large feature, new tool, major content change, or architectural proposal.
3. Do not disclose security vulnerabilities publicly; use the process in [SECURITY.md](SECURITY.md).
4. Keep changes within the agreed scope. Unrelated cleanup should use a separate pull request.

## Local setup

```bash
git clone https://github.com/Mirzasalman11/MHtool-site.git
cd MHtool-site
npm install
npm run dev
```

Before submitting:

```bash
npm run build
```

## Contribution standards

### Code

- Use TypeScript and follow the existing React component patterns.
- Preserve responsive behavior, keyboard access, readable labels, and visible focus states.
- Prefer browser-side processing when practical and document any network transfer clearly.
- Avoid adding heavy dependencies when a small, maintained solution already exists.
- Keep route-level loading and bundle size in mind.

### Tools

- A new tool must perform the advertised task; do not submit an empty SEO landing page.
- Explain accepted input, generated output, limitations, and privacy behavior.
- Include useful instructions and FAQs.
- Validate error states and test on mobile and desktop viewports.
- Never claim that processing is local if data is sent to a remote service.

### Documentation and blog content

- Write original, factual content for a clear reader need.
- Check names, routes, dates, formulas, and technical claims against the implementation.
- Use natural language; avoid keyword stuffing, copied text, and repetitive filler.
- Link to relevant tools or policies only when the link genuinely helps the reader.
- Add descriptive alternative text for meaningful images.

### Showcase files

- Keep tool and article inventories synchronized with the live project.
- Use real assets and screenshots only.
- Do not add placeholder social profiles, unsupported badges, or unverified performance claims.
- Each tool description should explain a distinct workflow rather than repeat page metadata.

## Commit and pull request guidance

- Use a short, imperative commit subject, such as `Add image crop tool documentation`.
- Explain what changed, why it was needed, and how it was verified.
- Include screenshots for visible interface changes.
- List any SEO, accessibility, privacy, or compatibility impact.
- Keep pull requests small enough to review without unrelated context.

## Review checklist

- [ ] The production build passes.
- [ ] New links and routes work.
- [ ] Claims match actual behavior.
- [ ] Mobile and keyboard interaction were checked where relevant.
- [ ] No private keys, credentials, personal data, or generated build output were committed.
- [ ] Documentation and changelog entries are updated when needed.

By participating, you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
