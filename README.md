# vue-claude-stack

<p align="center">
  <img src="https://img.shields.io/badge/Vue_3-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Nuxt_3-00DC82?style=for-the-badge&logo=nuxtdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Cursor-000?style=for-the-badge&logo=cursor&logoColor=white" />
  <img src="https://img.shields.io/badge/Copilot-000?style=for-the-badge&logo=githubcopilot&logoColor=white" />
</p>

<p align="center">
  <b>Drop-in AI coding setup for Vue & Nuxt developers.</b><br/>
  CLAUDE.md + .cursorrules + Copilot instructions + generation skills — all in one.
</p>

---

## What's Inside

| File | For | What it does |
|------|-----|-------------|
| `CLAUDE.md` | Claude Code | Project conventions, stack rules, do's and don'ts |
| `.cursorrules` | Cursor IDE | AI assistant behavior rules for Vue/Nuxt |
| `.github/copilot-instructions.md` | GitHub Copilot | Code generation guidelines |
| `skills/generate-component.md` | Claude Code | `/generate-component UserCard` |
| `skills/generate-composable.md` | Claude Code | `/generate-composable useAuth` |
| `skills/generate-store.md` | Claude Code | `/generate-store cart` |
| `skills/generate-test.md` | Claude Code | `/generate-test UserCard.vue` |
| `skills/generate-api.md` | Claude Code | `/generate-api users --methods "get, post"` |

## Quick Start

### Option 1: Copy what you need

```bash
# Just the CLAUDE.md
curl -o CLAUDE.md https://raw.githubusercontent.com/mvtandas/vue-claude-stack/main/CLAUDE.md

# Just the Cursor rules
curl -o .cursorrules https://raw.githubusercontent.com/mvtandas/vue-claude-stack/main/.cursorrules

# Everything
npx degit mvtandas/vue-claude-stack ai-config
cp -r ai-config/{CLAUDE.md,.cursorrules,.github,skills} .
```

### Option 2: Clone and cherry-pick

```bash
git clone https://github.com/mvtandas/vue-claude-stack.git
cp vue-claude-stack/CLAUDE.md .
cp vue-claude-stack/.cursorrules .
cp -r vue-claude-stack/skills .
cp -r vue-claude-stack/.github .
```

## What Each AI Tool Gets

### Claude Code
Reads `CLAUDE.md` automatically. Knows your stack, conventions, file structure. Use the skills:

```
> /generate-component DataTable --props "columns, rows" --emits "select"
> /generate-composable useSearch
> /generate-store auth --actions "login, logout"
> /generate-test components/DataTable.vue
> /generate-api users/[id] --methods "get, put, delete"
```

### Cursor
Reads `.cursorrules` automatically. Every AI suggestion follows Vue 3 Composition API, TypeScript strict, Pinia setup stores.

### GitHub Copilot
Reads `.github/copilot-instructions.md`. Completions follow project conventions.

## Stack Covered

- **Vue 3.5+** — Composition API, `<script setup>`, `defineModel`
- **Nuxt 3** — File routing, `useFetch`, server API, middleware
- **TypeScript** — Strict mode, no `any`, proper generics
- **Pinia** — Setup stores, `storeToRefs`
- **VueUse** — `MaybeRef` pattern, composable conventions
- **Tailwind CSS** — Utility-first, dark mode
- **Vitest** — Component & composable testing
- **Zod** — API validation schemas

## Customizing

These files are starting points. Fork and customize:

- Add your team's naming conventions to `CLAUDE.md`
- Add project-specific patterns to `.cursorrules`
- Create new skills in `skills/` for your workflows
- Adjust the stack section to match your actual dependencies

## Why?

Every Vue/Nuxt developer using AI tools (Claude Code, Cursor, Copilot) needs to tell the AI about their project's conventions. Without it, you get:

- Options API code in a Composition API project
- JavaScript when you use TypeScript
- Vuex code when you use Pinia
- `any` everywhere

This repo gives you battle-tested defaults so AI tools generate **correct Vue/Nuxt code** from day one.

## Contributing

Found a pattern that should be included? Open a PR. Rules:

1. Must be a widely-adopted Vue/Nuxt convention
2. Must work with Vue 3.4+ and Nuxt 3
3. Skills must follow the existing format

## License

MIT — [Mustafa Vatandas](https://github.com/mvtandas)
