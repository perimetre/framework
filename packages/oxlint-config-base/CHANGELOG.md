# @perimetre/oxlint-config-base

## 0.1.1

### Patch Changes

- 96e2f64: Ignore the files agent tools own: `.agents/`, `.codex/` and `skills-lock.json`, written by `npx skills`, pnpm and Codex. `.claude/` was already ignored. The JSDoc of `restrictedSyntax` now says how a project extends it without dropping the shared selectors.

## 0.1.0

### Minor Changes

- 22bc81d: Add Oxlint and Oxfmt counterparts of the ESLint, Prettier and lint-staged configs, with type-aware rules on tsrs
