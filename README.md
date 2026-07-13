# Tailwind BEM Logic

[![skills.sh](https://skills.sh/b/m-narbutas/tailwind-bem-logic)](https://skills.sh/m-narbutas/tailwind-bem-logic)

An agent skill that applies BEM's ownership principles to reusable Tailwind CSS components without requiring BEM class names.

## Install

```sh
npx skills add m-narbutas/tailwind-bem-logic
```

## When to use it

Use it when creating, refactoring, or reviewing reusable Tailwind components. It helps decide:

- which styles the component should own and which its parent should own
- when to use semantic variants or state-driven styles
- how the root `className` should support contextual layout

**Core rule:** Components render themselves. Parents arrange them.

See [SKILL.md](SKILL.md) for the complete methodology and workflow.
