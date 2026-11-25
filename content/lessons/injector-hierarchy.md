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
| **Route** (chapter 12) | one instance for a group of pages | `providers` on a route |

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

**Result:** in a test with two badges outside any table and one table order, the badges outside
showed the app's cart (*Cart #1*) and the badge inside the table showed *Cart #2*. Clicking **Add
espresso** twice changed only the table's badge, to 2.

> **You might think:** adding `providers: [Cart]` to a component is a harmless way to "make sure" it
> can use the service.
>
> **Actually:** it creates a **second** cart for that component and its children. The header badge
> and that component then show different numbers. For a shared service, `inject(Cart)` alone is
> enough.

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

## Recap

- Injectors form a tree: the root, then components (and routes) below it.
- `inject()` searches from the component upwards and uses the first provider it finds.
- `providers: [X]` on a component creates a separate `X` for that component and its children.
- `@Service({ autoProvided: false })` exists only where you list it in `providers`.

**You now know where each service instance lives.** Next, lesson 11.4 provides values that are not
classes, and swaps one class for another.
