# NRQL Translator App

**ALWAYS** ask clarifying questions and **ALWAYS** provide a plan **BEFORE** making changes to ensure the end result matches intent.

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **DISCLAIMER**: This is an independent, community-driven project and **not supported by Dynatrace**. Refer to official [Dynatrace documentation](https://docs.dynatrace.com/docs) for authoritative DQL information.

## Project Summary

Dynatrace App for interactive translation of New Relic NRQL queries to Dynatrace DQL. Powered by the AST-based `@timstewart-dynatrace/nrql-engine` (292 compiled patterns). Provides a web UI within a Dynatrace tenant for ad-hoc query translation.

- **App ID:** `my.nrql.translator`
- **Version:** 1.1.0

**Last Updated:** 2026-04-10

## Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Runtime | Node.js 18+ | TypeScript support |
| Frontend | React 18 | Component-based, hooks |
| Language | TypeScript (strict) | Type safety |
| UI Library | Strato Design System | Dynatrace native components |
| Translation Engine | `@timstewart-dynatrace/nrql-engine` | AST-based, 292 patterns |
| Build Tool | dt-app (Vite-based) | Dynatrace app bundler |

## Architecture

```
nrql-translator-app/
├── ui/app/
│   ├── pages/
│   │   └── Translator.tsx       # Main page component
│   ├── utils/
│   │   ├── NRQLToDQLTranslator.ts  # Thin adapter (~65 lines)
│   │   └── types.ts                # TranslationResult interface
│   └── components/              # Header, Card components
├── app.config.json              # DT app config (version, scopes)
├── package.json
└── .claude/                     # AI assistant instructions
```

### Translation Flow

```
User types NRQL → Click Translate
  → NRQLToDQLTranslator.translate(nrql)
    → NRQLCompiler.compile(nrql)  [from engine]
    → CompileResult → adapter maps to TranslationResult
  → Display: DQL, confidence (score/100), notes, warnings, fixes
  → Optional: Open in Notebook / Open with...
```

## Essential Commands

```bash
npm install            # Setup
npm run start          # dt-app dev server (hot reload)
npm run build          # Production build
npm run deploy         # Deploy to Dynatrace tenant
```

## Related Projects

| Project | Repo | Relationship |
|---------|------|-------------|
| nrql-engine | `/Users/Shared/GitHub/nrql-engine/` | AST compiler (shared dependency) |
| nrql-translator | `/Users/Shared/GitHub/nrql-translator/` | CLI library (independent, same engine) |

## Rules

### Always active
@.claude/rules/core.md
@.claude/rules/development.md
@.claude/rules/frontend.md
@.claude/rules/typescript.md
@.claude/rules/dynatrace-sdk.md

## Quick Reference — Version Management

**CRITICAL:** Update version in **3 places** before deployment:

1. `app.config.json` → `"version"`
2. `ui/app/pages/Translator.tsx` → `APP_VERSION` constant
3. `.claude/CLAUDE.md` → Version above

All **MUST** match exactly.

## Key Rules

### Strato Imports
Always import from category subpaths:
```typescript
// Correct
import { Flex } from "@dynatrace/strato-components/layouts";
// Wrong
import { Flex } from "@dynatrace/strato-components";
```

### Engine Integration
- Translation logic belongs in `nrql-engine`, not here
- This repo is UI only — thin adapter + React components
- If a new NRQL pattern needs support, add it to nrql-engine

## Decision Log

See `.claude/DECISIONS.md` to track architectural and technical decisions.
