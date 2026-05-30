# Database Rules

- Use migrations for all schema changes.
- Add indexes for high-selectivity filters and joins.
- Avoid N+1 queries; prefer batch fetching.
- Use transactions for multi-step writes.
- Store secrets in env vars, never in code.
