# Branching and Commits

## Branch Naming Convention

Use short, readable, and scoped branch names. Avoid generic names like `fix-bug` or `my-feature`.

```txt
feature/<scope>-<description>
fix/<scope>-<description>
docs/<scope>-<description>
refactor/<scope>-<description>
```

### Examples

- `feature/inventory-dashboard`
- `feature/orders-status-view`
- `fix/login-validation`
- `docs/wiki-sidebar`
- `refactor/api-services`

---

## Commit Convention

We follow the **Conventional Commits** style to keep a clean, automated changelog and facilitate easy code inspection.

```txt
<type>(scope): message
```

### Commit Types

| Type | Use |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `style` | Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc.) |
| `refactor` | A code change that neither fixes a bug nor adds a feature |
| `test` | Adding missing tests or correcting existing tests |
| `chore` | Changes to the build process or auxiliary tools and libraries such as documentation generation |

### Examples

- `feat(inventory): add stock status cards`
- `fix(auth): validate empty login form`
- `docs(wiki): add custom sidebar`
- `style(dashboard): improve card spacing`
- `refactor(services): centralize api client`
