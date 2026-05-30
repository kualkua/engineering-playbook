# Comments

## Function Comments

Every function should have a short comment when the project requires public or internal behavior documentation.

Use Go-style comments for TypeScript exports: the comment starts with the function, class, const, type, or method name it documents.

Comments should describe behavior and important guarantees, not obvious syntax.

Function comments should describe what the function returns. If it returns nothing, say it returns void.

Examples:

```ts
// createUser validates input and persists one user. Returns the created user.
export const createUser = (...) => { ... };

// validateInput rejects unsafe payloads. Returns void.
const validateInput = (...) => { ... };
```

## Export Comments

Exported constants, classes, interfaces, and types should also have Go-style comments.

Constructor comments are only required when the constructor has behavior beyond assigning fields.
