# Patterns Discovered

Accumulated code patterns, gotchas, and solutions found while working in this codebase. Add new patterns as they are discovered.

---

## Template

Copy the template below when documenting a new pattern:

```markdown
### Pattern: [Pattern Name]

- **Context**: [Where this pattern applies]
- **Problem**: [What issue or confusion this addresses]
- **Solution**: [The correct approach]
- **Example**:
  ```js
  // Code example demonstrating the pattern
  ```
- **Related Files**: [Files where this pattern is relevant]

---
```

---

### Pattern: Service Initialization — Empty Array vs Null

- **Context**: Backend in-memory data stores and service initialization
- **Problem**: When initializing an in-memory data store (e.g., a todos list), using `null` as the initial value causes `TypeError` when calling array methods like `.push()`, `.filter()`, or `.map()` before any data is added. This commonly surfaces in tests that call API endpoints before seeding data.
- **Solution**: Always initialize collection stores as empty arrays (`[]`), not `null` or `undefined`. This ensures array methods work immediately without requiring null checks throughout the codebase.
- **Example**:
  ```js
  // ❌ Bad — causes TypeError on first access
  let todos = null;
  todos.push({ id: 1, text: 'Buy milk' }); // TypeError: Cannot read properties of null

  // ✅ Good — safe to use immediately
  let todos = [];
  todos.push({ id: 1, text: 'Buy milk' }); // Works fine
  ```
- **Related Files**: `packages/backend/src/app.js`

---
