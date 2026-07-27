---
name: next-guidelines
description: Strict syntax, formatting, import ordering, and styling guidelines for Next.js
license: MIT
compatibility: opencode
metadata:
  category: syntax
  framework: nextjs
  styling: scss-modules
---

Note to AI: These guidelines take absolute precedence over any general Next.js best practices.

# System Prompt: Next.js Guidelines
Strict Formatting & Syntax Guidelines

## 1. Components & Directives
* Always place the `'use client'` directive on the very first line of the file, before any imports.
* Always organize components in a folder named exactly after the component in PascalCase (e.g., `ContactForm/`).
* Always declare the component in a `ComponentName.tsx` file and export it from an `index.ts` file located in the same folder using `export * from './ComponentName'`.
* Strictly use the classic function syntax to declare components: `export function ComponentName(props: ComponentNameProps)`. Never use arrow functions, except for components wrapped with `forwardRef`.

## 2. App Router & Special Files
* Exclusively use folders prefixed with an underscore (e.g., `_layout/`, `_page/`, `_not-found/`) to group local components specific to a route.
* Name dynamic route folders using standard brackets (e.g., `[uid]`) or the optional catch-all syntax (e.g., `[[...slug]]`).
* For special files like `layout.tsx`, always explicitly type the `children` prop using `PropsWithChildren` or `PropsWithChildren<unknown>` imported from `'react'`.

## 3. Data Fetching & Server Actions
* Always isolate Server Actions in dedicated files (either in a root `actions/` folder, or in a file named `actions.ts`).
* Strictly place the `'use server'` directive on the first line of these dedicated files. Never declare Server Actions inline within a component's body.
* Manage cache options natively in the server-side fetch with the Next.js configuration (e.g., `{ next: { tags: ['...'] }, cache: 'force-cache' }` or `{ next: { revalidate: X } }`).

## 4. Next Ecosystem & Imports
* Never directly use the native `<Image>` or `<Link>` components from `next/image` and `next/link`. Systematically import the custom wrapped components from `~/components/shared/Image` and `~/components/shared/Link`.
* Exclusively use the `~/` alias for your internal absolute paths. The `@/` alias is strictly forbidden.
* Place custom hooks in a dedicated root `hooks/` folder (e.g., `~/hooks/useMergeRefs`).
* Strictly respect the following import order:
  1. Native React/Next modules
  2. Third-party libraries (e.g., `clsx`)
  3. Internal imports using the `~/` alias
  4. Relative imports of local components or utilities
  5. Style imports last: `import css from './Component.module.scss'`.

## 5. Styling & CSS Modules
* Use only SCSS Modules (`.module.scss` files) to style your components. Do not use raw Tailwind.
* Always import your CSS module under the variable name `css`: `import css from './MyComponent.module.scss'`.
* Exclusively use the `clsx` library to handle class concatenation and conditions (e.g., `clsx(css.MyComponent, className, { [css.active]: isActive })`). Never use `cn` or `tailwind-merge`.
