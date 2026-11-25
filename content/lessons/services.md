---
slug: services
title: "Services"
topic: dependency-injection
kind: concept
summary: "Move data and logic that several components need into a service, created with @Service and shared by the whole app."
goal: "Create a service with ng generate service, use it from several components with inject(), and explain why they share one instance."
requires: [directive-composition]
aliases: [injectable-service]
api: ["@Service", "inject()"]
tags: [services, dependency-injection, state]
related: [dependency-injection, state-services]
---
## Why you need it

> **Key idea:** data that **many components** need belongs in a **service**, not in one component.

The cart lives in the `Menu` component. Now the café wants a small badge in the page header,
*Cart: 2*, far away from the menu in the component tree. Passing the cart from `Menu` up to `App` and
down to the header would be prop drilling (lesson 7.5). The cart is not really the menu's data: the
menu, the header and, later, the checkout page all need it.

> **Service:** a class that holds data or logic for several parts of the app. Components ask Angular
> for it instead of creating it themselves.

## Try it

**Step 1. Generate the service.**

```bash
ng generate service cart
```

**Result:** the CLI creates `src/app/cart.ts` (and a test) with:

```typescript
// src/app/cart.ts
import { Service } from '@angular/core';

@Service()
export class Cart {}
```

`@Service()` tells Angular that this class is a service, and that Angular should create it and hand
it out whenever someone asks.

**Step 2. Give it the cart.** Move the cart's data and methods from the menu into the service:

```typescript
// src/app/cart.ts
import { Service, computed, signal } from '@angular/core';
import { Drink } from './drink';

@Service()
export class Cart {
  readonly items = signal<Drink[]>([]);
  readonly count = computed(() => this.items().length);

  add(drink: Drink): void {
    this.items.update((list) => [...list, drink]);
  }
}
```

**Step 3. Use it in two components.** Each one asks for the service with `inject()`:

```typescript
// src/app/cart-badge/cart-badge.ts
import { Component, inject } from '@angular/core';
import { Cart } from '../cart';

@Component({
  selector: 'app-cart-badge',
  template: `<span>Cart: {{ cart.count() }}</span>`,
})
export class CartBadge {
  protected readonly cart = inject(Cart);   // ①
}
```

```typescript
// src/app/menu/menu.ts (inside the class; import inject and Cart)
private readonly cart = inject(Cart);

add(drink: Drink): void {
  this.cart.add(drink);
}
```

① `inject(Cart)` asks Angular for the cart service. You never write `new Cart()`.

**Result:** put `<app-cart-badge />` in the app's header. Click **Add** on two drinks in the menu: the
badge says *Cart: 2*, although the menu and the badge never talk to each other.

## One shared instance

> **Key idea:** by default the whole app gets **the same** service object.

> **You might think:** each component that calls `inject(Cart)` gets its own cart.
>
> **Actually:** Angular creates the service **once**, the first time someone asks, and gives every
> component that same object. In a test, a service that counted how often it was created logged
> `Cart created #1` once, and two badges showed the same count.

That is exactly what makes the badge work: the menu adds to *the* cart, and the badge reads *the*
cart. Because the cart holds signals, every component that reads them updates by itself.

```flow
menu: Menu | inject(Cart) @blue
cart: Cart service | one instance, shared @primary
badge: CartBadge | inject(Cart) @blue
menu -> cart: add(drink)
cart -> badge: count()
```

## Components or services?

> **Key idea:** components **show** things; services **hold and change** shared data.

| Put it in a component | Put it in a service |
|---|---|
| what this piece of the page looks like | data that several components read |
| state only this component uses, such as "is the menu open" | rules about that data, such as "how to add a drink" |
| reactions to clicks, which then call the service | talking to a server (chapter 14) |

A good sign: when a component's class grows long with logic that has nothing to do with its
template, that logic wants to be in a service.

## @Service and @Injectable

> **Key idea:** `@Service()` is the **new** way; `@Injectable` is the way you will see in **older** code.

Angular 22 generates services with `@Service()`. Code written for earlier versions uses:

```typescript
// src/app/cart.ts (the older form)
@Injectable({ providedIn: 'root' })
export class Cart {}
```

Both create one shared instance for the whole app, and both still work. This course uses
`@Service()`.

## Common mistakes

- **Two parts of the page show different carts.** Each component creates its own: `new Cart()`, or a
  `providers: [Cart]` entry in one of them (lesson 11.3). Use `inject(Cart)` and remove the extra
  `providers`.
- **`NG0203: The '_Cart' token injection failed. 'inject()' function must be called from an injection context…`.**
  `inject()` was called inside a method. Call it in a field initializer or the constructor, and keep
  the result in a field.

## Recap

- A service holds data and logic that several components need; `ng generate service` creates one.
- `@Service()` makes Angular create it once and share it with the whole app.
- Components get it with `inject(Cart)`, never with `new`.
- Signals in a service update every component that reads them.

**You can now share data across the whole app.** Next, lesson 11.2 explains how `inject()` finds what
you ask for.
