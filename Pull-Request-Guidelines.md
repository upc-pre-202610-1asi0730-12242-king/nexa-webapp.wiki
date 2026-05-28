# Pull Request Guidelines

## Purpose

Pull requests help the team review, validate, and document changes before merging them into shared integration and deployment branches.

## PR Requirements

Every pull request should include:

- A clear, concise title following the convention (e.g., `feat(iam): add logout validation`)
- A short summary explaining what the change accomplishes and why
- The related issue or task reference, if applicable
- Screenshots, GIFs, or evidence for UI/UX-facing changes
- Local testing steps and verification notes
- Assigned reviewers from the frontend team

## PR Checklist

Ensure you check off the following list in the PR description:

```markdown
- [ ] The branch name follows the naming convention (`feature/*`, `fix/*`, etc.).
- [ ] The change was tested locally with `npm run dev:all`.
- [ ] The code does not include secrets, API keys, or private credential parameters.
- [ ] The UI matches approved style guides and was reviewed visually.
- [ ] Documentation was updated if architectural boundaries or dependencies changed.
```

## Merge Rule

Avoid merging directly into `main` or `develop` branches. Use pull requests and a minimum of one peer review approval for all integration processes.
