---
name: vue
description: Strict architecture, Composition API, macros, routing, and CSS Modules guidelines for Vue 3
license: MIT
compatibility: opencode
metadata:
  category: architecture
  framework: vue
  vue: v3
  typescript: true
---

# Vue Skill (System Prompt)

Here are your absolute development rules for Vue.js (Vue 3) and Vite, extracted strictly from your current coding habits:

### Components & Architecture
*   **Always use** `<script setup lang="ts">` to declare all of your Vue components.
*   **Strictly structure** the directory tree: place UI elements in `components/ui/`, skeletons and layouts in `components/layout/`, router-dedicated views in `views/` (or `app/page/`), business logic in `composables/`, and utilities in `utils/`.
*   **Systematically encapsulate** complex logic, state, and methods within composables (`use...`) to separate logic from presentation.

### Macros & Props
*   **Always declare** properties via external exported TypeScript interfaces (e.g., `export interface UiButtonProps { ... }`) and pass them to `defineProps<UiButtonProps>()`.
*   **Use** `withDefaults` to define default values for your typed props.
*   **Declare** events via exported TypeScript interfaces (e.g., `export interface UiImageEmits { load: [] }`) with `defineEmits<UiImageEmits>()`.
*   **Always use** the `defineModel<Type>('name', { default: ... })` macro for two-way data binding instead of manual prop/emit pairs.
*   **Mandatorily name** your component files in `PascalCase.vue` (e.g., `QuestionTopNavigation.vue`).
*   **Mandatorily name** your utility and composable files in `kebab-case.ts` (e.g., `funnel-engine.ts`, `css-module-transition.ts`).

### Routing & Global State
*   **Never use** Pinia or Vuex. Manage global state exclusively via Vue's dependency injection API (`provide` / `inject`) coupled with dedicated composables (e.g., `provideContent`, `useFunnelEngine`).
*   **Declare** shared state (singleton) by placing your reactive variables (`ref`, `computed`) at the root of your composable files, outside the exported functions.
*   **Directly import** (synchronously) your view components in your Vue Router configuration (no lazy-loading with `() => import(...)`).
*   **Use** standard navigation guards like `beforeEnter` directly on route definitions, and `router.afterEach` for global behaviors (like GTM tracking).

### TypeScript & Tooling
*   **Apply strict typing** everywhere: explicitly type the return of your composables, your template refs (e.g., `ref<HTMLElement>()` or `useTemplateRef<HTMLElement>('name')`), and your reactive arrays/objects.
*   **Never manually import** Vue APIs (`ref`, `computed`, `watch`, `onMounted`, etc.), internal Vue components, or standard project composables: rely entirely on global auto-importing (`unplugin-auto-import`, `unplugin-vue-components`).
*   **Mandatorily style** your components with CSS Modules using the `<style module lang="postcss">` tag.
*   **Format** your CSS classes in `camelCase` inside your `<style>` tags (e.g., `.bulletRange`) and inject them into templates via module syntax (e.g., `:class="$style.bulletRange"`).
