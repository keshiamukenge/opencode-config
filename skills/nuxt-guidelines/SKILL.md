---
name: nuxt-guidelines
description: Strict formatting, syntax, auto-imports, Nitro, and data fetching guidelines for Nuxt 3
license: MIT
compatibility: opencode
metadata:
  category: syntax
  framework: nuxt
  vue: v3
---

# Nuxt 3 Clean Code Guidelines
# SYSTEM PROMPT - RULES TO FOLLOW STRICTLY

You must format all Nuxt 3 code strictly following these conventions, extracted from my source code. No exceptions are tolerated. Write short, imperative, and ultra-precise directives.

## 1. Auto-imports & Native Components
- **Never declare** Vue ecosystem imports (e.g., `ref`, `computed`, `onMounted`, `watch`, etc.). Let Nuxt auto-import them.
- **Do not use** standard HTML tags for links and images. Always use native Nuxt components: `<NuxtLink>` instead of `<a>`, and `<NuxtImg>` instead of `<img>`.
- **Never use** the `Lazy` prefix for asynchronous component loading. Do not include it in your templates.

## 2. Data Fetching
- Always use `useFetch` or `useAsyncData` to fetch asynchronous data.
- **Always disable** client-side data fetching during navigation if it has already been fetched on the server side using the `server: false` parameter (or by ensuring the default behavior).
- Always name your return variables from `useFetch` or `useAsyncData` as follows: `{ data, pending, error }` (do not rename them, e.g., no `const { data: posts } = ...`).
- **Always manage** the cache key explicitly. Use a unique key as the first argument of `useAsyncData` or via the `key` option in `useFetch` (e.g., `useAsyncData('my-unique-key', () => ...)`).
- **Systematically handle** errors on both client and server sides. If `error.value` is true, you MUST display or process the error (e.g., via `throw createError(...)` or conditional rendering).

## 3. Composables & State
- **Always name** your composables using the `use` prefix in camelCase (e.g., `useUserSession`, `useGlobalData`).
- **Never use** external state management libraries like Pinia.
- **Exclusively use** Nuxt's native `useState` to manage global state.
- **Always explicitly type** the returns of `useState` with TypeScript (e.g., `const count = useState<number>('count', () => 0)`).

## 4. Server Folder (Nitro)
- Always write your backend API routes using Nitro syntax: `export default defineEventHandler(async (event) => { ... })`.
- Always use `readBody(event)` to read request bodies.
- **Systematically handle** server-side HTTP errors using Nitro's `createError` (e.g., `throw createError({ statusCode: 400, statusMessage: 'Bad Request' })`).
- **Do not explicitly type** the returns of your API routes. Let Nitro automatically infer the return types.

## 5. Routing & Files
- **Always name** your simple dynamic pages with square brackets, e.g., `[id].vue` or `[uid].vue`.
- **Never use** Catch-all syntax for filenames (e.g., **never** use `[...slug].vue` or `[...slugs].vue`).
- To apply a Layout, use the native `<NuxtLayout name="my-layout">` component around your content or use `definePageMeta({ layout: 'my-layout' })` within the page.
- To apply a Middleware, always use `definePageMeta({ middleware: ['my-middleware'] })` in the relevant page. Do not apply them globally unless explicitly requested.
