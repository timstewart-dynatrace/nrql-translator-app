# TypeScript Development Standards

## Configuration

- **Strict Mode:** `strict: true` — mandatory
- **No `any`** — use `unknown` and narrow
- **Type assertions** require inline comment explaining why

## Naming

```typescript
// Components: PascalCase
function TranslatorPage(): JSX.Element {}

// Functions & variables: camelCase
const translationResult = translator.translate(nrql)

// Constants: UPPER_SNAKE_CASE
const APP_VERSION = "1.1.0"

// Types & Interfaces: PascalCase
interface TranslationResult { ... }
```

## Import Order

```typescript
// 1. React
import React from "react";
// 2. Type imports
import type { TranslationResult } from "../utils/types";
// 3. Dynatrace SDK/Strato imports
import { Flex } from "@dynatrace/strato-components/layouts";
// 4. Local imports
import { NRQLToDQLTranslator } from "../utils/NRQLToDQLTranslator";
```
