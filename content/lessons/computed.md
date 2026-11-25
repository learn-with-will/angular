---
slug: computed
title: "Calculate values from other values: computed()"
topic: interactive
kind: task
summary: "Show the number of drinks and the total price, and let Angular keep them correct."
goal: "Create values such as a count and a total that update by themselves."
requires: [signal-lists]
tags: [signals, computed]
related: [build-cart-total]
---
## Why you need it

The cart lists the drinks, and now the customer wants to know what it costs. You could add a
`total` signal and change it in `add()`. But then every method that changes the cart must also
remember to change the total. Forget it once, and the price is wrong.

A better way: describe *how* to calculate the total from the cart, and let Angular do the rest.

> **Computed signal:** a signal whose value is calculated from other signals. Angular calculates it
> again whenever one of those signals changes.

## Try it

**Step 1. Add two computed signals.** In `menu.ts`, import `computed` and add `count` and `total`:

```typescript
// src/app/menu/menu.ts (changed parts)
import { Component, computed, signal } from '@angular/core';

// inside the Menu class, below cart:
protected readonly count = computed(() => this.cart().length);         // ①
protected readonly total = computed(() =>
  this.cart().reduce((sum, drink) => sum + drink.price, 0),            // ②
);
```

① `count` is the length of the cart.
② `reduce` adds each drink's price to `sum`, starting from `0`.

**Step 2. Show them.** Replace the counter line in the template:

```html
<!-- src/app/menu/menu.html -->
<p>Drinks in your order: {{ count() }}</p>
<p>Total ${{ total() }}</p>
```

**Result:** add Cappuccino, Latte and Mocha. The page shows *Drinks in your order: 3* and
*Total $13*.

## How it works

You read a computed signal like any signal: `count()`, `total()`. You never `set()` it. Its value
always comes from the function you gave it.

```flow
cart: cart | signal: the list of drinks @primary
count: count | computed: cart().length @blue
total: total | computed: sum of prices @blue
page: The page | shows the count and the total @green
cart -> count
cart -> total
count -> page
total -> page
```

When `cart` gets a new list, Angular knows that `count` and `total` depend on it, because they read
`this.cart()`. It calculates them again, and the page shows the new values.

## Common mistakes

- **The drinks appear in the list, but the page still says *Drinks in your order: 0* and *Total $0*.**
  `add()` uses `this.cart().push(drink)`. The list changed inside the box, but the signal was never
  told, so `count` and `total` keep their old values. Use `this.cart.update((items) => [...items, drink])`
  (lesson 5.5).
- **TypeScript says `TS2339: Property 'set' does not exist on type 'Signal<number>'`.** You tried to
  set a computed signal, for example `this.total.set(0)`. Change the signal it is calculated from
  instead: `this.cart.set([])` makes the total `0`.

## Recap

- `computed(() => …)` creates a value calculated from other signals.
- Angular calculates it again when those signals change; you never set it yourself.
- Keep one source of truth, the cart, and calculate everything else from it.
