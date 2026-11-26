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

**Result:** in a test, a counter in a route-provided service was set to 2 on the first page, and the
second page showed the same instance with the value 2.

## How long it lives

> **Key idea:** by default a route's services **stay alive** after leaving; `withAutoCleanupInjectors()` destroys them.

In the same test, the customer left the staff area and came back. The counter still said 2: it was the
**same instance**. The router keeps a route's injector after navigating away.

To get a fresh store on every visit, turn on automatic cleanup:

```typescript
// src/app/app.config.ts (in providers)
provideRouter(routes, withAutoCleanupInjectors()),
```

With this option, leaving the area ran the service's `ngOnDestroy`, and coming back created a new
instance starting at 0. The option exists since Angular 22.2.

| Provided in | Instances | Destroyed |
|---|---|---|
| root (`@Service()`) | one for the app | never |
| a route's `providers` | one for the route and its children | never by default; on leaving with `withAutoCleanupInjectors()` |
| a component's `providers` | one per component instance | with the component |

> **You might think:** route providers work like component providers, destroyed when the page goes.
>
> **Actually:** without `withAutoCleanupInjectors()`, the instance survived leaving and returning. Do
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
