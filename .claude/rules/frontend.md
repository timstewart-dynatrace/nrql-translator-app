# Frontend Development Standards

## React Principles

- **Single Responsibility:** Each component does one thing well
- **Composition:** Build complex UIs from simple components
- **Props Down, Events Up:** Data flows down, events flow up

## Strato Design System

Always import from category subpaths:

```typescript
// Correct
import { Flex } from "@dynatrace/strato-components/layouts";
import { Heading } from "@dynatrace/strato-components/typography";
import { Button } from "@dynatrace/strato-components/buttons";

// Wrong — causes bundle issues
import { Flex, Heading, Button } from "@dynatrace/strato-components";
```

## State Management

- Use React `useState` / `useEffect` for local component state
- No external state management library needed for this project's scope
- Keep state as close to where it's used as possible
