---
slug: injector-hierarchy
title: "Providers and the injector hierarchy"
topic: dependency-injection
kind: concept
summary: "Why Angular has a tree of injectors, how inject() searches it, and how a component can get its own copy of a service."
goal: "Choose between an app-wide service and one per component, and explain how Angular finds a provider."
requires: [dependency-injection]
aliases: [provider-scopes, injector-tree, pitfall-second-instance, pitfall-token-override-below-root]
api: ["providers"]
tags: [dependency-injection, providers, injector]
related: [injection-tokens, route-providers]
---
## Why you need it

> **Key idea:** sometimes you want **one** shared object, sometimes **one per component**.

The café's cart must be shared by the whole app. But imagine an order form where each table of a
group order has its own small draft: three tables, three drafts. One shared object would mix them up.
Angular supports both, because it has not one injector but a **tree** of them.

## The tree of injectors

> **Key idea:** injectors are arranged **like the components**, with the app's injector at the top.

| Injector | What it holds | How a service gets there |
|---|---|---|
| **Root** (the app's injector) | one instance for the whole app | `@Service()`, or `providers` in `app.config.ts` |
| **Component** | one instance for that component **and its children** | `providers: [...]` in `@Component` |
| **Route** (lesson 21.3) | one instance for a group of pages | `providers` on a route |

## How inject() searches

> **Key idea:** Angular looks **from the component upwards**, and takes the **first** provider it finds.

```sequence
@steps
actor badge: CartBadge | inject(Cart)
actor table: TableOrder | providers: [Cart] @blue
actor root: Root injector | @Service() Cart @primary
badge -> table: Is there a Cart here?
= The badge sits inside a `TableOrder` component. Angular first checks the badge itself, then its parent.
note table: Yes: its own Cart @green
= `TableOrder` lists `Cart` in its `providers`, so it has its own instance. The search stops here.
badge -> root: (not reached)
= The root's shared cart is never asked. Badges outside any `TableOrder` would get the root's cart.
```

## A copy per component

> **Key idea:** `providers: [Cart]` on a component creates a **new** `Cart` for that part of the tree.

```typescript
// src/app/table-order/table-order.ts
import { Component, inject } from '@angular/core';
import { Cart } from '../cart';
import { CartBadge } from '../cart-badge/cart-badge';

@Component({
  selector: 'app-table-order',
  providers: [Cart],                          // ①
  imports: [CartBadge],
  template: `<app-cart-badge /> <button (click)="addEspresso()">Add espresso</button>`,
})
export class TableOrder {
  private readonly cart = inject(Cart);       // ②
  addEspresso(): void {
    this.cart.add({ id: 1, name: 'Espresso', price: 3 });
  }
}
```

① Each `<app-table-order>` gets its own `Cart`, created with the component and destroyed with it.
② The component and every child inside it, such as its badge, receive that local cart.

**Result:** with two badges outside any table and one `<app-table-order>`, the outside badges share
the app's cart (*Cart #1*) while the badge inside the table shows *Cart #2*. Clicking **Add
espresso** twice updates only the table's badge, to 2.

> **You might think:** adding `providers: [Cart]` to a component is a harmless way to "make sure" it
> can use the service.
>
> **Actually:** it creates a **second** cart for that component and its children. The header badge
> and that component then show different numbers. For a shared service, `inject(Cart)` alone is
> enough.

## Overriding a provider below root

> **Key idea:** a root service **ignores** component-level `providers` overrides.

Suppose `OrderService` is a root service (`@Service()`, or `providedIn: 'root'`) that injects a
`TAX_RATE` token. Putting `providers: [{ provide: TAX_RATE, useValue: 0.05 }]` on a component does
**not** change the `TAX_RATE` that `OrderService` receives.

> **You might think:** overriding a provider in a component changes what a root service injects while
> that component is on screen.
>
> **Actually:** a root service lives in the root/environment injector and resolves all of its own
> dependencies from there. Component `providers` only override dependencies for that component, its
> descendants, and services provided on that component.

## Resolution modifiers

> **Key idea:** options passed to `inject()` control **where** Angular searches and what happens if
> nothing is found.

| Option | Effect |
|---|---|
| `{ optional: true }` | return `null` instead of throwing `NG0201` if no provider exists |
| `{ self: true }` | check only the current component's injector; do not walk up |
| `{ skipSelf: true }` | skip the current injector and start searching in the parent |
| `{ host: true }` | stop searching at the component's host element |

Modifiers can be combined, for example `inject(Cart, { optional: true, skipSelf: true })` to check
for an ancestor's `Cart` without throwing if none exists.

## Services that are not provided automatically

> **Key idea:** `@Service({ autoProvided: false })` means "only where I **list** it".

Some services should never exist app-wide, only where you place them:

```typescript
// src/app/table-draft.ts
@Service({ autoProvided: false })
export class TableDraft {}
```

A component that injects it without any `providers` entry above it fails when it is created:
`NG0201: No provider found for '_TableDraft'.` Listing `TableDraft` in the `providers` of that
component, or of a parent, fixes it. (The `_` in front of the name comes from the build tool.)

## Common mistakes

- **Two parts of the page show different data from the "same" service.** One component in between
  has the service in its `providers`, so it and its children got their own instance. Remove that
  entry.
- **`NG0201: No provider found for …`.** No injector on the way up provides the service: it is
  `autoProvided: false`, or it is a token without a provider (lesson 11.4). Add a provider at the level
  where it should live.
- **A root service ignores a component's `providers` override.** Root services resolve their
  dependencies from the root injector. Provide the service on the component too if it must see that
  component's overrides.

## Recap

- Injectors form a tree: the root, then components (and routes) below it.
- `inject()` searches from the component upwards and uses the first provider it finds; modifiers
  (`optional`, `self`, `skipSelf`, `host`) refine that search.
- `providers: [X]` on a component creates a separate `X` for that component and its children, and
  does not override dependencies inside a root service.
- `@Service({ autoProvided: false })` exists only where you list it in `providers`.

**You now know where each service instance lives.** Next, lesson 11.4 provides values that are not
classes, and swaps one class for another.
