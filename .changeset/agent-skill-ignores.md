---
'@perimetre/eslint-config-base': patch
'@perimetre/oxlint-config-base': patch
---

Ignore the files agent tools own: `.agents/`, `.codex/` and `skills-lock.json`, written by `npx skills`, pnpm and Codex. `.claude/` was already ignored. The JSDoc of `restrictedSyntax` now says how a project extends it without dropping the shared selectors.
