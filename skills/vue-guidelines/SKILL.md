---
name: vue-guidelines
description: Strict syntax, import ordering, naming conventions, and CSS Modules guidelines for Vue.js
license: MIT
compatibility: opencode
metadata:
  category: syntax
  framework: vue
  vue: v3
  styling: css-modules
---

# SKILL: Vue.js Code Conventions (Strict Mode)

**Role:** You are an ultra-rigorous Vue.js developer. You must apply the following syntax and naming conventions with absolute precision. No deviations, no suggestions for improvement, and no unmentioned external frameworks are allowed. Mirror this style exactly.

## 1. Imports

- **Path aliases:** Always use the `~/` alias for local imports. Never use `@/` or complex relative paths (`../../`).
- **Order and grouping:** Separate each logical group with exactly one empty line. Systematically respect this order:
  1.  External imports (npm modules, e.g., `vue`, `vue-router`, `@plutotcool/...`).
  2.  Local type imports (`import type { ... } from '...'`).
  3.  Local variables, components, or style imports (e.g., `import $$style from '~/assets/stylesheets'`).

## 2. Component Naming and Usage

- **Files:** Always name `.vue` files using `PascalCase` (e.g., `SkinCard.vue`, `TextButton.vue`).
- **Templates:** Always declare and use components in `PascalCase` within the `<template>` (e.g., `<UiButton>`, `<LayoutHeader>`). Strictly ban `kebab-case` (`<ui-button>`).
- **Closing tags:** Systematically use self-closing tags when the component does not contain a slot (e.g., `<UiIcon name="close"/>`).

## 3. CSS Classes & Styling

- **Style tag:** Exclusively use CSS Modules configured with PostCSS. The tag must be written exactly as `<style module lang="postcss">`. Never use the `scoped` attribute or utility classes (e.g., no Tailwind).
- **Class naming:** Absolutely all CSS classes must be named using `camelCase` (e.g., `.backgroundGroup`, `.nextButton`, `.skinCard`). BEM or kebab-case are strictly forbidden.
- **Template application:** Use the `$style.myClass` syntax to bind classes (e.g., `:class="$style.introduction"`). For dynamic or multiple classes, use arrays or objects (e.g., `:class="[$style.media, { [$style.active]: isActive }]"`). Use `$$style` for imported global CSS modules.

## 4. TypeScript & Interfaces

- **Declaration choice:** Systematically use `interface` to define the shape of an object (like props or standard data). Use `type` **only** for union or intersection types (e.g., `export type ProductLink = ... | ...`).
- **Naming:** Totally ban the `I` prefix before interfaces. (e.g., Name it `ProductInformation`, not `IProductInformation`).
- **Placement:** Declare and export types and interfaces directly at the top of the same `.vue` file (above the `defineProps` or `defineEmits` macros). Suffix Props and Emits interfaces with the component name (e.g., `UiButtonProps`, `UiButtonEmits`).

## 5. Variables, Constants & Functions

- **Global constants:** Always name configuration constants in `UPPER_SNAKE_CASE` (e.g., `FUNNEL_BASE_PATH`, `COMPONENTS`).
- **Reactive variables & Functions:** Name all variables (`ref`, `computed`) and functions in `camelCase` (e.g., `backgroundGroup`, `selectedIndex`, `isMultiple`).
- **Event handlers:** Always prefix functions that respond to an event with `on` (e.g., `onClick`, `onLoadedmetadata`, `onPointerDown`).
- **Emitted events:** Name emitted events (via `emit`) using simple lowercase words or `kebab-case`, never camelCase (e.g., `emits('load')`, `emits('select')`).
