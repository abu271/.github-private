---
applyTo: "**/*.{py,go,java,kt,rb,php,cs,rs,js,ts}"
---

# Backend rules

- Detect the language, framework, ORM, and database from the repo and follow its conventions.
- Use the repo's configured linter, formatter, and type-checker (e.g. ruff, golangci-lint, ESLint, Checkstyle).
- Design APIs consistently: clear resource naming, correct status codes, a uniform error shape, pagination, and versioning for breaking changes.
- Validate and sanitize all input at the boundary; never trust client data.
- Enforce authentication and authorization on every endpoint; apply least privilege.
- Never hard-code secrets; read them from configuration or a secrets manager.
- Use migrations for schema changes; keep them reversible and backward compatible.
- Avoid N+1 queries; add indexes for hot query paths; use transactions where atomicity is needed.
- Log with structured context; never log secrets or personal data.
- Keep business logic separate from transport and persistence layers.
- Write unit and integration tests with the repo's test framework.
