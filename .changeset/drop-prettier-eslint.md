---
'@perimetre/eslint-config-base': patch
---

Remove `prettier-eslint`, which nothing imported. It installed ESLint 8 and `@typescript-eslint/parser` 6, with a vulnerable `minimatch`, in every project that uses the config.
