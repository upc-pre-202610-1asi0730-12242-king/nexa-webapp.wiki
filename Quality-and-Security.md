# Quality and Security

## Quality Practices

The frontend team should follow these minimum quality practices to maintain codebase health:

- **Keep commits small and meaningful**: Avoid huge "everything-changed" commits.
- **Use pull requests for shared branches**: No pushing directly to `develop` or `main`.
- **Review UI changes visually**: Cross-check designs across standard B2B desktop screen resolutions.
- **Keep dependencies updated**: Monitor outdated dependencies with `npm outdated` regularly.
- **Avoid duplicated logic**: Centralize shared formatters, validators, and base clients under `src/shared/`.
- **Document major architectural decisions**: Update this Wiki when adding new architectural libraries or bounded contexts.

## Security Practices

- **Zero credential leaks**: Never commit `.env` files with real secrets, API keys, or operational passwords. Use `.env.example` as a template and save real keys locally.
- **Strict HTTPS protocol**: Ensure frontend infrastructure services configuration routes traffic securely.
- **Graceful error handling**: Avoid exposing backend traceback errors inside UI notifications or console warnings.
- **Input sanitation**: Validate and sanitize user inputs to prevent injection and form corruption.
- **Dependency monitoring**: Review and fix critical vulnerabilities reported by GitHub Dependabot alerts or `npm audit`.

## Repository Hygiene

The repository must always maintain:

- An updated `.gitignore` preventing build directories (`dist/`, `node_modules/`) and env keys from being committed.
- An up-to-date `.env.example` mapping out necessary environment variable keys.
- A standardized pull request template.
- An informative, developer-friendly `README.md` at the root.

## Review Rule

Security-sensitive changes (such as authentication flow, session duration configurations, or route navigation guards) must undergo strict manual reviews before merge.
