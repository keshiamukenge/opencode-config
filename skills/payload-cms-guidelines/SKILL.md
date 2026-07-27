---
name: payload-cms-guidelines
description: Strict architecture, collections, Lexical editor, access control, and TypeScript guidelines for Payload CMS
license: MIT
compatibility: opencode
metadata:
  category: architecture
  cms: payload
  editor: lexical
  typescript: true
---

# Payload CMS Architecture Guidelines

These are the absolute rules extracted from the current architecture. They must be strictly followed when creating schemas and APIs.

### 1. Collections & Globals
* Always name collection files in PascalCase (e.g., `Funnels.ts`, `Pages.ts`) and place them directly at the root of the `src/collections/` directory.
* Do not create subdirectories for each collection (no `index.ts` separation); maintain a flat structure in `/collections`.
* Always use lowercase and plural format for collection `slug`s (e.g., `slug: 'funnels'`, `slug: 'products'`).
* Always isolate global configurations in the `src/globals/` directory with a PascalCase file (e.g., `Global.ts`) and a singular `slug` (e.g., `slug: 'global'`).

### 2. Fields & Blocks
* Always exclusively use Lexical (`lexicalEditor`) to configure rich text fields (`type: 'richText'`); never use Slate.
* Always isolate reusable fields in the `src/fields/` directory with lowercase filenames (e.g., `link.ts`).
* Export these reusable fields as a function returning the typed field configuration (e.g., `export function linkField(name: string): GroupField`).
* Always group and structure the admin interface using `row` and `collapsible` fields instead of leaving fields flat in the collection.
* Keep the `src/blocks/` directory to place any future reusable blocks.

### 3. Hooks (Business Logic)
* Always write simple Hooks (basic transformations, formatting) inline directly within the collection file (in the global `hooks` key or at the specific field level).
* Never create a dedicated `/hooks` directory in the architecture.
* Externalize complex Hooks via generator functions imported from central configuration files (e.g., `src/funnel-builder.ts`) or external plugins.

### 4. Access Control (Security)
* Always strictly isolate all security and permission functions in the `src/access/` directory.
* Name your Access Control files descriptively according to the business criteria using `kebab-case` prefixed with `by-` (e.g., `by-role.ts`, `by-locale.ts`, `by-key.ts`, `by-question.ts`).
* Always declare your permission functions with the prefix `can` followed by the action and scope in CamelCase (e.g., `canAccessFunnel`, `canManageUsers`, `canReadUser`).
* Always type your access functions with the native `Access` or `FieldAccess` types imported from `payload`.

### 5. TypeScript & Custom Endpoints
* Always import generated Payload types for your documents (e.g., `User`, `Question`) exclusively from `src/payload-types`.
* Always strictly type the entire Payload API using native imports from `'payload'` (e.g., `CollectionConfig`, `GlobalConfig`, `PayloadRequest`, `Endpoint`, `Where`).
* Always isolate your custom API routes in the `src/endpoints/` directory (e.g., `deploy.ts`).
* Always type each endpoint file as an `Endpoint[]` array containing the custom route configuration (path, method, handler).
* Always gather and export all your custom routes through a central `src/endpoints/index.ts` file.
