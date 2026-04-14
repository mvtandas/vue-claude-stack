# Copilot Instructions — Vue/Nuxt Project

## Framework
- Vue 3 with Composition API and `<script setup lang="ts">`
- Nuxt 3 for full-stack features
- TypeScript strict mode — never use `any`
- Pinia with setup stores for state management
- Tailwind CSS for styling

## Generate code that:
- Uses `defineProps<T>()` and `defineEmits<T>()` with TypeScript
- Uses `defineModel()` for v-model (Vue 3.4+)
- Extracts logic into `use___` composables in `composables/`
- Uses `useFetch`/`useAsyncData` for data fetching in Nuxt
- Handles errors with `createError()` in server routes
- Validates input with Zod schemas in API routes

## Never generate:
- Options API or mixins
- `any` types
- `var` declarations
- `v-html` with user input
- Direct prop mutation
- `this` keyword in `<script setup>`
