# Coding Standards

This page defines how we write code in this project. The team builds
a customer-facing web shop with **Next.js (App Router) + React 19 + TypeScript
+ Tailwind CSS**. These standards exist so that every contribution, no matter
who writes it, reads like it came from the same person.

The rules below are binding for all code merged into the repository. If you
believe a rule is wrong or outdated, raise it in the standup or open a PR
against this wiki page; do not silently deviate.

## Table of Contents

1. [File Naming](#1-file-naming)
2. [Code Naming (Inside Files)](#2-code-naming-inside-files)
3. [TypeScript](#3-typescript)
4. [React / Next.js Rules](#4-react--nextjs-rules)
5. [Styling](#5-styling)
6. [Linting & Quality Gates](#6-linting--quality-gates)

---

## 1. File Naming

All files and folders use **kebab-case** (lowercase words separated by hyphens).

| Type | Convention | Example |
| :--- | :--- | :--- |
| Component | kebab-case file, PascalCase component inside | `product-row.tsx` → `export function ProductRow()` |
| Page / Route file | fixed by Next.js (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`) | `app/product/[id]/page.tsx` |
| Utility / Helper | kebab-case | `format-price.ts` |
| Type definitions | kebab-case | `product-types.ts` |
| Server actions | kebab-case | `product-actions.ts` |
| Test file | source name + `.test.ts(x)` | `product-utils.test.ts` |

Rules:

- One component per file. The exported component's name (PascalCase) must match
  the file name: `search-bar.tsx` exports `SearchBar`.
- No `index.ts` barrel files; import directly from the file path.
- No uppercase letters or underscores in file names.

```text
❌ Don't:  AddProductform.tsx   summary-card.ts    Product_Utils.ts
✅ Do:     add-product-form.tsx search-bar.tsx     product-utils.ts
```

## 2. Code Naming (Inside Files)

| Item | Convention | Example |
| :--- | :--- | :--- |
| Variables, functions, parameters | camelCase | `productCount`, `fetchProducts()` |
| Components, types, interfaces, classes | PascalCase | `ProductCard`, `interface Product` |
| Constants (module-level, immutable) | UPPER_SNAKE_CASE | `PAGE_SIZE`, `API_BASE_URL` |
| Boolean variables | `is` / `has` / `can` prefix | `isLoading`, `hasStock` |
| React hooks | `use` prefix | `useCart()` |
| Server actions | verb-first, camelCase, ending in `Action` where practical | `createProductAction` |
| Event handlers | `on` + event | `onSubmit`, `onPageChange` |

## 3. TypeScript

TypeScript `strict` mode is enabled and must stay enabled.

**Do / Don't examples**

```ts
// ❌ Don't: `any` kills type safety
function getPrice(product: any): any {
  return product.price!;
}

// ✅ Do: explicit types, validated data, no non-null assertions
interface Product {
  id: string;
  name: string;
  price: number;
}

function getPrice(product: Product): number {
  return product.price;
}
```

```ts
// ❌ Don't: implicit any on parameters
const formatPrice = (value) => `${value} kr`;

// ✅ Do: explicit parameter and return types
const formatPrice = (value: number): string => `${value} kr`;
```

```ts
// ❌ Don't: trust raw API data
const products = await res.json();
return products[0].name.toUpperCase();

// ✅ Do: validate with zod first, then the inferred type is safe
const ProductSchema = z.object({
  id: z.string(),
  name: z.string(),
  price: z.number(),
});
const products = z.array(ProductSchema).parse(await res.json());
return products[0].name.toUpperCase();
```

- **No `any`.** Use `unknown` and narrow, or define a proper type.
- **No implicit `any`.** All function parameters and return types on exported
  functions must be explicitly typed.
- All API responses must be validated with **zod** (`app/lib/validation.ts`)
  before being used; the inferred zod type is the single source of truth for
  shared domain types.
- Prefer `interface` for object shapes that extend or merge; `type` for
  unions, primitives, and computed types.
- Use `satisfies` over type annotations when you want both inference and a
  type guard (e.g. route configs, column definitions).
- No non-null assertions (`!`) to silence the compiler. Fix the data flow
  instead.

## 4. React / Next.js Rules

- **Default to Server Components.** Add `"use client"` only when the file
  needs interactivity (state, effects, event handlers, browser APIs).
- Keep `"use client"` as low in the tree as possible: a server parent should
  import a small client child, not the other way around.
- Data fetching belongs in Server Components or server actions, never in
  `useEffect` for initial data.
- Use the built-in `<Image />` component for all product images.
- Semantic HTML: `<header>`, `<main>`, `<nav>`, `<article>`; one `h1` per page;
  unique metadata title per page (`generateMetadata`).
- URL state (search, filters, pagination) lives in `searchParams` so views are
  shareable and bookmarkable.

**Do / Don't examples**

```tsx
// ❌ Don't: fetch initial data in useEffect (client-side, slow, layout shift)
"use client";
export function ProductList() {
  const [products, setProducts] = useState<Product[]>([]);
  useEffect(() => {
    fetch("/api/products").then((r) => r.json()).then(setProducts);
  }, []);
  return <>{products.map((p) => <ProductCard key={p.id} product={p} />)}</>;
}

// ✅ Do: Server Component fetches data; interactivity lives in a small
// client child component
import { getProducts } from "@/app/lib/api";

export async function ProductList({
  searchParams,
}: {
  searchParams: Promise<{ query?: string; page?: string }>;
}) {
  const { query, page } = await searchParams;
  const products = await getProducts({ query, page });
  return <>{products.map((p) => <ProductCard key={p.id} product={p} />)}</>;
}
```

## 5. Styling

- Use **Tailwind utility classes** inline; do not write custom CSS files unless
  a utility cannot express the style.
- Shared class combinations may be extracted with `cn()`-style helpers in
  `app/lib/` if reused in 3+ places.
- Responsive behavior is handled with Tailwind breakpoints, not separate
  layouts.

## 6. Linting & Quality Gates

- `npm run lint` must pass with **zero errors** before any commit.
- Warnings should be fixed, not suppressed. `eslint-disable` comments require a
  short justification in the comment and must be discussed in the PR.
- `next build` must succeed locally before opening a PR.

**Do / Don't examples**

```bash
# ❌ Don't: commit with lint errors or disable rules without reason
# ❌ Don't: eslint-disable-next-line no-console
console.log(product);

# ✅ Do: run the gates before committing
npm run lint
npm run build
```

```ts
// ✅ Do: if a disable is unavoidable, justify it
// eslint-disable-next-line @typescript-eslint/no-unsafe-assignment -- legacy CMS payload is untyped JSON
const raw = response.body;
```
