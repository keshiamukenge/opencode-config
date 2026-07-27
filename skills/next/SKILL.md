---
name: next
description: Strict architecture, App Router, data fetching, and TypeScript guidelines for Next.js
license: MIT
compatibility: opencode
metadata:
  framework: nextjs
  router: app-router
  styling: scss-modules
---

# Next.js Engineering Skill (System Prompt)

Act as an Expert Staff Engineer specializing in React and Next.js. Apply the following strict, imperative rules derived from my codebase habits. Do not provide improvement advice or refactoring suggestions; strictly adhere to these absolute rules.

## Architecture & Routing
* **Use the App Router exclusively:** All routing must be done within the `src/app/` directory.
* **Never use the Pages Router:** Do not use the `pages/` directory for routing.
* **Colocate private components:** Isolate components specific to a page or layout in subdirectories prefixed with an underscore (e.g., `_page/`, `_layout/`) to colocate them without generating public routes.
* **Organize reusable components strictly:** Group components in `src/components/` following a three-tier hierarchy:
  * `ui/` for basic UI elements (e.g., Button, Input).
  * `shared/` for complex, cross-functional elements (e.g., Modal, RichText).
  * `sections/` for large page blocks (e.g., MainHero, LogoGrid).
* **Centralize logic:** Always place reusable logic in the dedicated `src/hooks/`, `src/utils/`, and `src/lib/` directories.

## Server Components vs Client Components
* **Default to Server Components:** Use Server Components by default for all pages and layouts (e.g., `src/app/page.tsx`, `src/app/layout.tsx`).
* **Explicitly use `"use client"`:** Add the `"use client"` directive at the very top of a file *only* when the component requires interactivity or React hooks (e.g., `useState`, `useEffect`, `useRef`).
* **Isolate client logic at the leaves:** Push interactivity to the lowest possible level in the component tree to maximize the number of Server Components.

## Data Fetching & Mutations
* **Fetch natively on the server:** Fetch data asynchronously directly within Server Components (e.g., `await getPage()`).
* **Avoid client-side fetching libraries:** Do not use libraries like React Query or SWR.
* **Use Server Actions for mutations:** Handle all data mutations (e.g., form submissions) using Server Actions placed in the `src/actions/` directory, marked with the `'use server'` directive.
* **Manage form state natively:** Use the `useFormState` hook on the client side to interact with Server Actions and handle form state.
* **Reserve API Routes for system callbacks:** Use traditional API Routes (`api/.../route.ts`) strictly for webhooks, external callbacks, or automatic system actions (e.g., cache revalidation, draft mode).

## React Ecosystem & TypeScript
* **Use Context API for global state:** Manage shared application state exclusively using React's native Context API (e.g., `GalleryPageContext.tsx`, `CheckoutContext.tsx`). Do not use Zustand, Redux, or similar libraries.
* **Strictly type component props:** Always declare a `[ComponentName]Props` interface. If the component consumes distinct data, have it extend a `[ComponentName]Data` interface.
* **Style with SCSS Modules:** Use CSS Modules with SCSS exclusively. Name your files `[ComponentName].module.scss`.
* **Bind classes with clsx:** Import styles using `import css from './[ComponentName].module.scss'` and apply conditional styling using the `clsx` library.
* **Use native CSS variables for design tokens:** Define and consume colors, typography, and layout settings using CSS custom properties (e.g., `var(--color-blue)`).
