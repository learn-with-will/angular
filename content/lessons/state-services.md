---
slug: state-services
title: "State services with signals"
topic: dependency-injection
kind: task
summary: "Keep shared app state in a service: private writable signals, public read-only signals and computed values, and methods that change the state."
goal: "Build a cart service whose state only its own methods can change, and use it from several components."
requires: [injection-tokens]
aliases: [signal-state-service, as-readonly]
api: ["asReadonly()"]
tags: [services, signals, state]
related: [services, application-state]
---
## Why you need it

> **Key idea:** if **anyone** can change the state, **no one** knows who changed it.

The cart service from lesson 11.1 exposes `items`, a writable signal. Any component may write
`cart.items.set([])`, and one day a "clear filters" button empties the customer's cart by mistake.
Finding which of twenty components did it takes hours. A state service lets everyone **read** the
state but only its own methods **change** it.

> **State:** the data an app remembers while it runs, such as the cart, the logged-in customer or the
> chosen filter.

## Try it

```typescript
// src/app/cart.ts
import { Service, computed, signal } from '@angular/core';
import { Drink } from './drink';

@Service()
export class Cart {
  private readonly items = signal<Drink[]>([]);                // ①
  readonly drinks = this.items.asReadonly();                   // ②
  readonly count = computed(() => this.items().length);        // ③
  readonly total = computed(() => this.items().reduce((sum, d) => sum + d.price, 0));

  add(drink: Drink): void {                                    // ④
    this.items.update((list) => [...list, drink]);
  }

  remove(index: number): void {
    this.items.update((list) => list.filter((_, i) => i !== index));
  }

  clear(): void {
    this.items.set([]);
  }
}
```

① The writable signal is `private`: only the service's own code can call `set()` or `update()`.
② `asReadonly()` gives a view of the same signal that can be read but not changed.
③ Derived values are computed signals, read-only by nature.
④ Methods describe what may happen to the cart, in the café's words: add, remove, clear.

Components read the public signals and call the methods:

```typescript
// src/app/cart-panel/cart-panel.ts (inside the class)
protected readonly cart = inject(Cart);
```

```html
<!-- src/app/cart-panel/cart-panel.html -->
@for (item of cart.drinks(); track $index) {
  <p>{{ item.name }} ${{ item.price }} <button (click)="cart.remove($index)">Remove</button></p>
}
<p>Total ${{ cart.total() }}</p>
<button (click)="cart.clear()">Clear order</button>
```

**Result:** the menu adds drinks with `cart.add(drink)`, the panel lists them and shows the total, and
the header badge shows `cart.count()`. All three read the one cart, and all update together.

Try to empty the cart from outside: `this.cart.drinks.set([])` fails with
`TS2339: Property 'set' does not exist on type 'Signal<Drink[]>'`. Typing the signal as
`signal<readonly Drink[]>([])` goes one step further and prevents callers from mutating the returned
array with `.push()` at compile time as well.

## The shape of a state service

> **Key idea:** **private** writable state, **public** read-only signals, **methods** for every change.

```flow
methods: add, remove, clear | the only way in @amber
state: items | private writable signal @primary
read: drinks, count, total | public, read-only @green
methods -> state: update()
state -> read: asReadonly(), computed()
```

| Part | Visibility | Kind |
|---|---|---|
| the data | `private` | `signal()` |
| what components read | public | `asReadonly()` and `computed()` |
| what components may do | public | methods |

When something goes wrong, you now look in one file: every change to the cart passes through
`add`, `remove` or `clear`.

> **You might think:** `asReadonly()` makes a copy of the cart.
>
> **Actually:** it is the same signal, seen through a read-only window. When `add()` updates `items`,
> `drinks()` returns the new list at once.

## When to use one

> **Key idea:** start with **component state**; move to a service when **two or more** components need it.

| State | Where it lives |
|---|---|
| whether a dropdown is open | the component |
| the text in a search field, used by one list | the component |
| the cart, the logged-in customer | a state service |
| data from the server, used by several pages | a state service (chapter 14 adds the HTTP part) |

Chapter 16 compares this pattern with libraries such as NgRx, for apps with a lot of shared state.

## Common mistakes

- **`TS2339: Property 'set' does not exist on type 'Signal<Drink[]>'`.** A component tries to change a
  read-only signal. Call one of the service's methods, or add a method if the change is legitimate.
- **The cart updates in one component but not in another.** One of them has `Cart` in its
  `providers` and got its own instance (lesson 11.3). Remove that entry.
- **A component changes a drink inside the list: `cart.drinks()[0].price = 5`.** That changes the
  object behind the signal's back (lesson 6.2). Add a method to the service that makes a new list.

## Recap

- Keep the writable signal `private`; expose `asReadonly()` and `computed()` signals.
- Every change goes through a method of the service, named in the café's words.
- Components read signals and call methods; all of them see the same state.
- Keep state in a component until a second component needs it.

**You have finished chapter 11.** Next, chapter 12 turns the café page into an app with several pages.
