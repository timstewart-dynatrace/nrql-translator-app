# Dynatrace SDK Integration

## App Configuration

Version in `app.config.json` must match `APP_VERSION` in `Translator.tsx`.

## Authentication

Dynatrace SDKs automatically use the environment's authentication context. No manual token management.

## Required Scopes (in app.config.json)

- `storage:logs:read` — DQL query execution
- `document:documents:write` — notebook creation
- `document:documents:read` — notebook listing

## dt-app Bundler Notes

- Vite-based bundler may not resolve npm packages the same way as Node.js
- If direct engine import fails, check that `@timstewart-dynatrace/nrql-engine` is in `dependencies`
- Always test with `npm run start` after changing imports
