# Development Setup

## Prerequisites

- Node.js 18+
- npm

## Setup

```bash
npm install
```

## Commands

| Task | Command |
|------|---------|
| Dev server | `npm run start` |
| Build | `npm run build` |
| Deploy | `npm run deploy` |
| Lint | `npm run lint` (if configured) |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Module not found after engine update | `npm install` to pull latest |
| dt-app bundler fails on engine import | Check import path; engine must be in dependencies |
| CORS error in dev | Use `npm run start` (dt-app proxy), not raw Vite |
| Strato component not rendering | Check import path (use subpath, not root) |
| `.npmrc` needed | GitHub Packages auth for `@timstewart-dynatrace/nrql-engine` |
