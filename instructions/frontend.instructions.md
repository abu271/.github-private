---
applyTo: "**/*.{js,jsx,ts,tsx,css,scss,html,vue}"
---

# Frontend rules

- Follow the Rules of React when React is used: https://react.dev/reference/rules (pure components and hooks, rules of hooks, never mutate props or state).
- Follow the idioms of whichever framework the repo uses (Vue, Angular, React Native/Expo, etc.).
- Lint with ESLint (including `eslint-plugin-react-hooks` for React) and format with the repo's formatter (e.g. Prettier). Use the repo's config; do not disable rules to silence errors.
- Prefer TypeScript types if the repo uses TypeScript.
- Build accessible UI (semantic HTML, labels, keyboard support, WCAG contrast).
- Reuse existing components, hooks, and design-system tokens before creating new ones.
- Keep components small; avoid unnecessary re-renders; lazy-load heavy routes and code.
- Handle loading, empty, and error states for every API call.
- Write component tests with the repo's test tooling (e.g. Testing Library).
