# Core & Workflow Rules

## Git Workflow

### Branching Strategy
Never commit directly to `main`. Every change requires a feature branch.

Branch naming — lowercase, hyphen-separated, max 50 characters:
```
feature/collapsible-notes
fix/strato-import-path
chore/update-engine-dependency
```

Delete branches after merge (both remote and local).

### Commit Messages — Conventional Commits [MUST]

Format: `<type>(<scope>): <short description>`

| Type | When |
|------|------|
| `feat` | New feature/capability |
| `fix` | Bug fix |
| `refactor` | Code change, no behavior change |
| `chore` | Dependencies, build, tooling |
| `docs` | Documentation only |

### Documentation — MANDATORY
- [ ] README.md — Update if user-facing changes
- [ ] CHANGELOG.md — Add entry
- [ ] Version incremented in all 3 locations

### Version Management
Follow Semantic Versioning. Update in **3 places**:
1. `app.config.json`
2. `ui/app/pages/Translator.tsx` (APP_VERSION)
3. `.claude/CLAUDE.md`
