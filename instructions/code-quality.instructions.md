---
applyTo: "**"
---

# Code quality rules

- Before writing code, search the repo for existing components, utilities, helpers, and patterns. Reuse or refactor them instead of duplicating.
- If similar logic already exists in two places, extract it rather than adding a third copy.
- Follow the conventions already present in the repo (structure, naming, error handling, formatting).
- Detect the stack from manifests, lockfiles, config files, and CI before choosing libraries or tools. Do not introduce new frameworks or dependencies without need.
- Run the repo's own linter, formatter, type-checker, and tests; fix issues you introduce.
- Keep changes small, focused, and covered by tests where behavior changes.
