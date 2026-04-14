# Vue/Nuxt Project — Claude Code Instructions

## Stack
- Vue 3.5+ with Composition API (`<script setup>`)
- Nuxt 3 (if applicable)
- TypeScript (strict mode)
- Pinia for state management
- Vue Router / Nuxt file-based routing
- VueUse for composables
- Tailwind CSS
- Vitest + Vue Test Utils for testing

## Code Style

### Components
- Always use `<script setup lang="ts">` — never Options API
- One component per file, PascalCase filename matching component name
- Props: use `defineProps<T>()` with TypeScript interface, not runtime declaration
- Emits: use `defineEmits<T>()` with typed events
- Use `defineModel()` for v-model bindings
- Template order: `<script>`, `<template>`, `<style>`

### Composables
- Prefix with `use` (e.g. `useAuth`, `useCart`)
- Return reactive refs and functions, not raw values
- Accept `MaybeRef` params for flexibility
- Place in `composables/` directory

### State (Pinia)
- Use `defineStore` with setup syntax (not options)
- Name stores with `use___Store` pattern
- Keep stores focused — one domain per store
- Use `storeToRefs()` when destructuring

### TypeScript
- No `any` — use `unknown` and narrow
- Define interfaces in `types/` directory
- Use `satisfies` for type checking object literals
- Prefer `type` over `interface` unless extending

### File Structure (Nuxt)
```
├── components/     # Auto-imported components
│   ├── ui/         # Base UI components
│   └── feature/    # Feature-specific components
├── composables/    # Auto-imported composables
├── stores/         # Pinia stores
├── types/          # TypeScript types/interfaces
├── utils/          # Pure utility functions
├── pages/          # File-based routing
├── layouts/        # Page layouts
├── middleware/      # Route middleware
├── server/         # Nitro server routes
│   ├── api/        # API endpoints
│   └── middleware/  # Server middleware
└── plugins/        # Nuxt plugins
```

## Testing
- Use Vitest with `@vue/test-utils`
- Test file next to source: `Component.vue` → `Component.test.ts`
- Use `mount()` for component tests, not `shallowMount()` (unless testing isolation)
- Mock API calls with `vi.mock()`, never hit real endpoints
- Test behavior, not implementation

## Naming Conventions
| What | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `UserProfile.vue` |
| Composables | camelCase with `use` | `useAuth.ts` |
| Stores | camelCase with `useStore` | `useCartStore.ts` |
| Utils | camelCase | `formatDate.ts` |
| Types | PascalCase | `UserProfile.ts` |
| API routes | kebab-case | `user-profile.get.ts` |
| Pages | kebab-case | `user-profile.vue` |
| CSS classes | kebab-case (Tailwind) | `text-primary` |

## Common Patterns

### API Calls (Nuxt)
```ts
// Use useFetch for SSR-compatible data fetching
const { data, error, refresh } = await useFetch('/api/users')

// Use useAsyncData for custom async logic
const { data } = await useAsyncData('user', () => $fetch(`/api/users/${id}`))
```

### Error Handling
```ts
// Use createError for Nuxt error pages
throw createError({ statusCode: 404, message: 'Not found' })

// Use try/catch in composables, return error state
const { data, error } = useAsyncData(...)
```

## Do NOT
- Use Options API or mixins
- Use `this` in `<script setup>`
- Mutate props directly
- Use `v-html` with user input
- Put business logic in components — extract to composables
- Use `any` type
- Skip TypeScript on new files
- Write tests that test Vue internals instead of behavior
