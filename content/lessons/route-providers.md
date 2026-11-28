---
slug: route-providers
title: "Route-level providers"
topic: architecture
kind: task
summary: "Give a feature its own service instances with the providers array of a route, shared by all its pages, and decide when they should be destroyed."
goal: "Provide a feature store on a route, share it between the feature's pages, and clean it up when the customer leaves."
requires: [layers]
aliases: []
api: ["Route.providers", "withAutoCleanupInjectors()"]
tags: [architecture, dependency-injection, routing]
related: [injector-hierarchy, nested-and-lazy-routes, application-state]
---
## Why you need it

> **Key idea:** `providers` on a route create services that **belong to that feature**, shared by all its pages.

The staff area has two pages, *Orders* and *Stock*, and both use a `StaffStore`. As a root service it
would exist for every customer of the app, staff or not. Provided in each page component, the two pages
would get two separate stores. A route's `providers` give the whole staff area **one** store of its own,
which the rest of the app never sees.

## Try it

```typescript
// src/app/staff/staff.routes.ts
import { Routes } from '@angular/router';
import { StaffOrders } from './staff-orders';
import { StaffStock } from './staff-stock';
import { StaffStore } from './staff-store';

export const STAFF_ROUTES: Routes = [
  {
    path: '',
    providers: [StaffStore],                           // ①
    children: [
      { path: 'orders', component: StaffOrders },       // ②
      { path: 'stock', component: StaffStock },
    ],
  },
];
```

```typescript
// src/app/staff/staff-store.ts
import { Service, signal } from '@angular/core';

@Service({ autoProvided: false })                       // ③
export class StaffStore {
  readonly selected = signal<number | null>(null);
}
```

① The route gets its own injector, holding one `StaffStore`.
② Both child pages, and anything inside them, inject that same instance.
③ `autoProvided: false` (lesson 11.3): the store exists only where a route or component provides it.

In `app.routes.ts`, load the area lazily (lesson 12.3):

```typescript
// src/app/app.routes.ts (one entry)
{ path: 'staff', loadChildren: () => import('./staff/staff.routes').then((m) => m.STAFF_ROUTES) },
```

**Result:** setting a counter in `StaffStore` to `2` on the *Orders* page shows the same instance—still
holding `2`—when you navigate to *Stock*.

## How long it lives

> **Key idea:** by default a route's services **stay alive** after leaving; `withAutoCleanupInjectors()` destroys them.

If the user leaves the staff area and comes back, the counter still says `2`: it is the **same
instance**. By default, the router keeps a route's injector alive after navigating away.

To get a fresh store on every visit, turn on automatic cleanup:

```typescript
// src/app/app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter, withAutoCleanupInjectors } from '@angular/router';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [provideRouter(routes, withAutoCleanupInjectors())],
};
```

With this option enabled (available since Angular 22.2), leaving the area destroys the route injector—running
the service's `ngOnDestroy` along with any `DestroyRef.onDestroy` callbacks and `takeUntilDestroyed()`
subscriptions—so returning creates a fresh instance starting at 0.

Keep in mind that `withAutoCleanupInjectors()` is **router-wide**: it affects every route injector in
the app, not just `/staff`. Make sure no other feature relies on its route-provided services retaining
state across visits.

| Provided in | Instances | Destroyed |
|---|---|---|
| root (`@Service()`) | one for the app | never |
| a route's `providers` | one for the route and its children | never by default; on leaving with `withAutoCleanupInjectors()` |
| a component's `providers` | one per component instance | with the component |

> **You might think:** route providers work like component providers, destroyed when the page goes.
>
> **Actually:** without `withAutoCleanupInjectors()`, the instance survives leaving and returning. Do
> not rely on a route service to reset its state by itself.

## When to use which

- **Root:** state the whole app shares, such as the signed-in customer or the cart.
- **Route:** state one feature's pages share, such as the staff area's selected order.
- **Component:** state one widget owns, such as a filter that each instance keeps separately.

Route providers also keep the dependency rules of lesson 21.2: the store lives in the feature's folder
and is provided by the feature's routes, so no other feature can reach it.

## Common mistakes

- **NG0201: No provider found for `StaffStore`.** A page outside the route injects it. Use it only
  inside the area, or move it to `core/`.
- **Two pages show different data.** The store is also listed in one page's `providers`, creating a
  second instance. Remove that entry.
- **Old data appears on the next visit.** The route injector was kept. Reset the state on entry, or
  enable `withAutoCleanupInjectors()`.

## Recap

- `providers` on a route create one instance for that route and its child routes.
- Mark such services `@Service({ autoProvided: false })`, so they exist only where provided.
- By default the instance survives navigation away; `withAutoCleanupInjectors()` destroys it on leaving.
- Use route providers for state one feature's pages share.

**You can now scope services to a feature.** Next, lesson 21.4 looks at splitting an app between teams.
