# File Structure

This page describes the target directory structure for the project. The goal is
a layout where you can always answer two questions without guessing: "where do
I put this file?" and "what does this folder contain?"

The structure follows Next.js App Router conventions, moves all code into a
`src/` directory, and separates the customer-facing shop from the product
administration using route groups.

## Table of Contents

1. [Target Structure](#1-target-structure)
2. [Rules](#2-rules)
3. [Migration Checklist](#3-migration-checklist)

---

## 1. Target Structure

```text
├── src/
│   ├── app/                    # Next.js App Router: routes, layouts, actions
│   │   ├── (shop)/             # Customer-facing shop (public)
│   │   │   ├── layout.tsx      # Shop layout: header with search, footer
│   │   │   ├── page.tsx        # Product catalog (FR-1)
│   │   │   ├── product/
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx            # Product detail (FR-2)
│   │   │   │       └── components/         # Page-specific components
│   │   │   │           ├── product-gallery.tsx
│   │   │   │           └── ...
│   │   │   ├── cart/
│   │   │   │   └── page.tsx                # Cart overview (FR-5)
│   │   │   └── not-found.tsx
│   │   ├── (admin)/            # Product administration (internal)
│   │   │   ├── layout.tsx      # Admin layout: sidebar/nav for staff
│   │   │   ├── inventory/
│   │   │   │   ├── page.tsx            # Inventory table (list + search + pagination)
│   │   │   │   ├── components/         # Page-specific components
│   │   │   │   │   ├── product-table.tsx
│   │   │   │   │   ├── product-table-columns.ts
│   │   │   │   │   ├── search-bar.tsx
│   │   │   │   │   ├── pagination.tsx
│   │   │   │   │   └── summary-card.tsx
│   │   │   │   ├── new/
│   │   │   │   │   ├── page.tsx        # Add product
│   │   │   │   │   └── components/
│   │   │   │   │       └── add-product-form.tsx
│   │   │   │   └── [id]/
│   │   │   │       └── edit/
│   │   │   │           ├── page.tsx    # Edit product
│   │   │   │           └── components/
│   │   │   │               └── edit-product-form.tsx
│   │   │   └── actions/
│   │   │       └── product-actions.ts  # Server actions for admin mutations
│   │   ├── api/                # Route handlers, if any
│   │   ├── layout.tsx          # Root layout: html/body, global metadata
│   │   └── globals.css
│   ├── components/             # Global components (used by 2+ routes)
│   │   ├── header/
│   │   │   └── header.tsx      # Shared header/nav (used by 2+ routes)
│   │   └── product/
│   │       └── product-card.tsx
│   ├── lib/                    # Non-UI logic, no React
│   │   ├── api.ts              # Fetching from the mock server / data source
│   │   ├── validation.ts       # zod schemas for all external data
│   │   └── utils.ts            # Small pure helpers (formatPrice, etc.)
│   └── types/                  # Shared domain types
│       └── product.ts
├── server/                     # Mock API (json-server), dev only
│   ├── products.json
│   └── middleware.js
├── public/                     # Static assets, referenced by absolute URL
├── .env.example
├── next.config.ts
├── eslint.config.mjs
└── tsconfig.json
```

### What goes where

| Location | Put here | Never put here |
| :--- | :--- | :--- |
| `src/app/(shop)/...` | Customer routes and their page-level components | Admin logic, server actions for mutations |
| `src/app/(admin)/...` | Staff routes and their server actions | Customer-facing UI |
| `<page>/components/` | Components used by exactly one page | Components needed by a second page (move them to `src/components/`) |
| `src/components/` | Global components reused by 2+ routes | Components used by a single page (keep those in the page's `components/` folder) |
| `src/lib/` | Data access, validation, pure helpers | React components, route-specific logic |
| `src/types/` | Domain types shared across the app | Types only used by one file (define them in that file) |
| `public/` | Images, fonts, and other assets served as-is | Anything the app imports in code |

Page-specific components live in a `components/` folder inside the page's
folder, next to the `page.tsx` that uses them
(e.g. `src/app/(admin)/inventory/components/product-table.tsx`). Layouts and
route group chrome (header/nav, sidebar) live in the `layout.tsx` of the route
group that renders them, with the component itself placed in the page's
`components/` folder or in `src/components/` if it is shared. Global
components live in `src/components/`. When a second route needs a component,
it moves to `src/components/` and all routes import it from there.

## 2. Rules

- All application code lives under `src/`. The `tsconfig` path alias `@/*`
  points to `src/*`.
- File and folder names follow the kebab-case rules in
  [Coding Standards](Coding-Standards.md#1-file-naming).
- One route group per audience. `(shop)` is public, `(admin)` is internal.
  Adding a new audience means a new route group with its own `layout.tsx`.
- Page-specific components live in a `components/` folder inside the page's
  folder; global components live in `src/components/`. A component moves to
  `src/components/` only when a second route needs it.
- Server actions are colocated with the route group they serve.
- `src/lib/` contains no JSX and no `"use client"`.
- Data shapes are defined once as zod schemas in `src/lib/validation.ts`;
  everything else imports the inferred types.
- Screenshots and documentation images go in `public/docs/` with descriptive
  kebab-case names (e.g. `inventory-main-page.png`).

## 3. Migration Checklist

Existing files that do not match the target structure. Each item is a small,
separate `refactor:` or `chore:` PR so reviews stay short.

| # | Current | Target | Type |
| :--- | :--- | :--- | :--- |
| 1 | `app/` (all code) | `src/app/` | refactor |
| 2 | `app/product/[id]/` (detail) | `src/app/(shop)/product/[id]/` | refactor |
| 3 | `app/product/add/` | `src/app/(admin)/inventory/new/` | refactor |
| 4 | `app/product/edit/[id]/` | `src/app/(admin)/inventory/[id]/edit/` | refactor |
| 5 | `app/page.tsx` (catalog) | `src/app/(shop)/page.tsx` | refactor |
| 6 | `app/actions/productActions.ts` | `src/app/(admin)/actions/product-actions.ts` | refactor |
| 7 | `app/components/` | Page-specific: each page's `components/` folder; global: `src/components/` (kebab-case, see below) | refactor |
| 8 | `app/lib/` | `src/lib/` | refactor |
| 9 | `app/types.ts` | `src/types/product.ts` (+ more as types grow) | refactor |
| 10 | `components/AddProductform.tsx` | `src/app/(admin)/inventory/new/components/add-product-form.tsx` | refactor |
| 11 | `components/Header/button.tsx` | `src/app/(admin)/components/menu-button.tsx` (rename `button` to something meaningful) | refactor |
| 12 | `components/Summary-card/SummaryCard.tsx` | `src/app/(admin)/inventory/components/summary-card.tsx` (drop the wrapper folder) | refactor |
| 13 | `components/ProductDetail/actions.ts` | merge into `src/app/(admin)/actions/product-actions.ts` | refactor |
| 14 | `components/productUtils.ts` | `src/lib/utils.ts` (it is a helper, not a component) | refactor |
| 15 | `public/after addimng Product.png` | `public/docs/after-adding-product.png` | chore |
| 16 | `public/after_click_delete_button.png` | `public/docs/after-click-delete-button.png` | chore |
| 17 | `public/Header_page.png` | `public/docs/header-page.png` | chore |
| 18 | `public/Product_summary.png` | `public/docs/product-summary.png` | chore |
| 19 | `public/inventory_main_page.png` | `public/docs/inventory-main-page.png` | chore |
| 20 | `public/addProductform.png` | `public/docs/add-product-form.png` | chore |

Notes:

- Items 1 to 9 are moves with import path updates; no logic changes. If a move
  and a rename land in the same PR, keep them in the same commit so history
  stays readable.
- Do not mix migration commits with feature work. A `refactor:` PR that only
  moves and renames files is the easiest thing to review.
- After each migration PR, `npm run lint` and `npm run build` must pass and all
  existing routes must still work.
