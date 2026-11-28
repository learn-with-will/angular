---
slug: nested-and-lazy-routes
title: "Nested routes and lazy loading"
topic: routing
kind: concept
summary: "Group pages under a shared frame with child routes and a nested outlet, and load a page's code only when someone opens it."
goal: "Build a section with child routes and its own outlet, and lazy-load a page with loadComponent."
requires: [route-parameters]
aliases: [child-routes, lazy-routes]
api: ["children", "loadComponent"]
tags: [routing, lazy-loading]
related: [route-guards, deferrable-views]
---
## Why you need it

> **Key idea:** pages that **share a frame** are children of one parent route.

The café staff have their own area at `/staff`, with a title and two tabs: **Orders** and **Stock**.
Both pages share the title and the tabs. Repeating them in each page would duplicate them, and
switching tabs would rebuild them. A parent route draws the frame once; its children fill the middle.

Customers, meanwhile, never open the staff pages. Their code should not slow down the first load of
the menu. Lazy loading fixes that.

## Child routes

> **Key idea:** each level of nesting has **its own outlet**.

```typescript
// src/app/app.routes.ts (in the routes list)
{
  path: 'staff',
  component: StaffLayout,                                  // ①
  children: [
    { path: '', redirectTo: 'orders', pathMatch: 'full' }, // ②
    { path: 'orders', component: StaffOrders },
    { path: 'stock', component: StaffStock },
  ],
},
```

① `StaffLayout` is the frame: drawn for every address under `/staff`.
② `/staff` alone forwards to `/staff/orders`. `pathMatch: 'full'` means "only when nothing follows".

The frame has its own outlet, where the child appears:

```html
<!-- src/app/staff-layout/staff-layout.html -->
<h2>Staff area</h2>
<nav>
  <a routerLink="orders" routerLinkActive="active">Orders</a>
  <a routerLink="stock" routerLinkActive="active">Stock</a>
</nav>
<router-outlet />
```

`routerLink="orders"` has no `/` at the start, so it is relative to the current route: from
`/staff`, it goes to `/staff/orders`. `StaffLayout` imports `RouterOutlet`, `RouterLink` and
`RouterLinkActive`.

**Result:** `/staff` opens *Staff area* with *Open orders* below it. Click **Stock**: the address is
`/staff/stock`, *Stock levels* replaces *Open orders*, and the title and tabs stay where they are.

If a parent route carries parameters and child pages need them as inputs, enable
`withRouterConfig({ paramsInheritanceStrategy: 'always' })` in `provideRouter()`. To scope feature
services to just a section's routes, use route-level `providers` (lesson 21.3).

```tree
router-outlet in App @primary
  StaffLayout | title and tabs @blue
    router-outlet in StaffLayout @primary
      StaffOrders | /staff/orders @green
      StaffStock | /staff/stock @green
```

## Lazy loading

> **Key idea:** `loadComponent` downloads a page's code **when someone navigates to it**.

```typescript
// src/app/app.routes.ts (in the routes list)
{
  path: 'orders',
  loadComponent: () => import('./order-history/order-history').then((m) => m.OrderHistory),
},
```

`import('…')` loads a file when the function runs; `.then((m) => m.OrderHistory)` picks the class out of
it. The page component itself does not change, and the routes file no longer imports it at the top.

**Result:** `ng build` lists the page separately:

```text
Lazy chunk files    | Names         |  Raw size
chunk-66DMSC7M.js   | order-history | 339 bytes
```

That file is downloaded the first time someone opens `/orders`, not when the app starts.

> **Lazy loading:** splitting the app's code so that parts of it are downloaded only when needed.

For a whole section with several pages, `loadChildren` loads a separate routes file (`staff.routes.ts`)
and all of its pages on demand:

```typescript
// src/app/app.routes.ts (lazy-loading staff.routes.ts)
{
  path: 'staff',
  loadChildren: () => import('./staff/staff.routes').then((m) => m.STAFF_ROUTES),
},
```

> **You might think:** lazy loading makes the lazy page itself faster.
>
> **Actually:** it makes the **first** load faster, because there is less code to download. The lazy
> page waits a moment for its file the first time it opens.

## What to make lazy

| Load at start | Load lazily |
|---|---|
| the home page, the shell (header, navigation) | pages many visitors never open |
| very small pages | big sections, such as the staff area |

## Common mistakes

- **The child page does not appear, only the frame.** The parent's template has no `<router-outlet />`,
  or the parent does not import `RouterOutlet`.
- **`/staff` shows the frame with an empty middle.** No child matches the empty path. Add
  `{ path: '', redirectTo: 'orders', pathMatch: 'full' }` or a child with `path: ''`.
- **A lazy page is still in the main bundle.** The routes file, or another file, still imports the
  page at the top. Remove that import; only the `import()` inside `loadComponent` may load it.

## Recap

- `children` puts routes under a parent; the parent's template has its own `<router-outlet />`.
- Relative `routerLink="orders"` builds addresses from the current route.
- `loadComponent: () => import(...)` downloads a page's code only when it is opened.
- `loadChildren` lazy-loads a whole list of routes.

**Your app now has sections and loads only what it needs.** Next, lesson 12.4 decides who may enter or
leave a page.
