---
'@perimetre/eslint-config-nextjs': minor
---

Remove `eslint-plugin-react-compiler`. Its last release requires `zod` 3, which has a vulnerability with no fix in 3.x, and its rule repeats the React Compiler rules `@perimetre/eslint-config-react` already turns on through `eslint-plugin-react-hooks`.

An app with `eslint-disable` comments for `react-compiler/react-compiler` now gets "Definition for rule was not found". Replace each with the `react-hooks/*` rule the code breaks, or remove it.
