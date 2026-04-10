# Decisions

## 2026-04-10 — Split app from monorepo into standalone repo

**Chosen:** Separate nrql-translator-app into its own repo, fully independent of nrql-translator library
**Alternatives:** Keep monorepo; have app depend on published library package
**Why:** App and library are already functionally independent — app imports engine directly, not via library. Separate repos make ownership, versioning, and deployment clearer.
**Trade-offs:** types.ts is duplicated (also exists in nrql-translator). Changes to TranslationResult must be made in both places.
**Revisit if:** Types diverge significantly — consider publishing a shared types package from the engine.

## 2026-04-10 — App imports engine directly, not via library

**Chosen:** Import `@timstewart-dynatrace/nrql-engine` directly in the app adapter
**Alternatives:** Import via `@bhdynatrace/nrql-translator` library re-export
**Why:** Eliminates a dependency layer. The dt-app bundler has quirks with npm resolution — fewer indirections means fewer bundler issues. The adapter is only ~65 lines.
**Trade-offs:** Duplicate adapter code. If engine API changes, both adapters need updating.
**Revisit if:** Engine publishes breaking changes frequently, making dual maintenance painful.
