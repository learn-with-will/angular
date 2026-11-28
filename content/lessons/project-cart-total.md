---
slug: project-cart-total
title: "Project: the cart total"
topic: signals
kind: build
summary: "Build a working cart with signals: add and remove drinks, a live count and total, a promo code, and the count in the browser tab."
goal: "Build a cart that stores its data in signals, derives every number with computed() and syncs the tab title with effect()."
requires: [effects]
aliases: [build-cart-total]
tags: [signals, computed, effect, project]
related: [signals, immutable-updates, computed-signals, effects]
---
## What you'll build

> **Key idea:** store **only what the user changes**; calculate **everything else**.

A cart for the café's menu, in the `Menu` component:

```text
Espresso $3 [Add]   Cappuccino $4 [Add]   Latte $4 [Add]   Mocha $5 [Add]

Your order
Cappuccino $4 [Remove]
Latte $4      [Remove]
Mocha $5      [Remove]
Drinks in your order: 3
Total $13
Code SPRING -$1
To pay $12

[Promo code____] [Apply] [Clear order]          browser tab: Corner Café (3)
```

- **Add** puts a drink in the cart; **Remove** takes that one line out.
- The count, the total, the discount and the amount to pay are always correct.
- The promo code *SPRING* takes $1 off a non-empty order.
- The browser tab shows the number of drinks.
- An empty cart says *Nothing yet. Pick a drink.*

## Steps

**Step 1. The source signals.** In `menu.ts`, keep the `drinks` array (Espresso $3, Cappuccino $4,
Latte $4, Mocha $5). Add two signals: `cart`, a typed list of drinks that starts empty, and `promo`,
text that starts as `''`.

**Step 2. The computed signals.** Add four: `count` for the number of drinks, and `total` for the
sum of their prices. Then add `discount` (`1` when `promo` is `'SPRING'` and the cart is not empty,
otherwise `0`) and `toPay` (`total` minus `discount`).

**Step 3. The effect.** In the constructor, create an effect that sets `document.title` to
`Corner Café (` + the count + `)`.

**Step 4. The methods.** `add(drink)` adds a drink with an immutable update. `remove(index)` removes
the line at that position with `filter`. `clear()` empties the cart. `applyPromo(code)` stores the
code without spaces, in capitals.

**Step 5. The template.** List the drinks with an **Add** button each. Under a heading *Your order*,
list the cart with a **Remove** button per line (track by `$index`) and an `@empty` message. Show the
count, the total, the discount line only when there is a discount, and *To pay* in bold. Finish with
a promo field named with `#code` that applies on Enter, an **Apply** button, and **Clear order**.

## Check your work

1. The tab says *Corner Café (0)*, and the order says *Nothing yet. Pick a drink.*
2. Add Cappuccino, Latte and Mocha: *Drinks in your order: 3*, *Total $13*, *To pay $13*, tab
   *Corner Café (3)*.
3. Type *spring* and press Enter: *Code SPRING -$1* and *To pay $12* appear.
4. Remove Latte: *Total $9*, *To pay $8*, tab *Corner Café (2)*.
5. Click **Clear order**: the empty message is back, *To pay $0*, and the discount line is gone,
   although the code is still *SPRING*.

## Solution

```typescript
// src/app/menu/menu.ts
import { Component, computed, effect, signal } from '@angular/core';
import { Drink } from '../drink';

@Component({ selector: 'app-menu', templateUrl: './menu.html' })
export class Menu {
  protected readonly drinks: Drink[] = [
    { id: 1, name: 'Espresso', price: 3 },
    { id: 2, name: 'Cappuccino', price: 4 },
    { id: 3, name: 'Latte', price: 4 },
    { id: 4, name: 'Mocha', price: 5 },
  ];
  protected readonly cart = signal<Drink[]>([]);
  protected readonly promo = signal('');

  protected readonly count = computed(() => this.cart().length);
  protected readonly total = computed(() => this.cart().reduce((sum, d) => sum + d.price, 0));
  protected readonly discount = computed(() => (this.promo() === 'SPRING' && this.count() > 0 ? 1 : 0));
  protected readonly toPay = computed(() => this.total() - this.discount());
```

```typescript
// src/app/menu/menu.ts (the rest of the class)
  constructor() {
    effect(() => {
      document.title = `Corner Café (${this.count()})`;
    });
  }

  add(drink: Drink): void {
    this.cart.update((items) => [...items, drink]);
  }

  remove(index: number): void {
    this.cart.update((items) => items.filter((_, i) => i !== index));
  }

  clear(): void {
    this.cart.set([]);
  }

  applyPromo(code: string): void {
    this.promo.set(code.trim().toUpperCase());
  }
}
```

```html
<!-- src/app/menu/menu.html -->
<ul>
  @for (drink of drinks; track drink.id) {
    <li>{{ drink.name }} ${{ drink.price }} <button (click)="add(drink)">Add</button></li>
  }
</ul>

<h2>Your order</h2>
@for (item of cart(); track $index) {
  <p>{{ item.name }} ${{ item.price }} <button (click)="remove($index)">Remove</button></p>
} @empty {
  <p>Nothing yet. Pick a drink.</p>
}
<p>Drinks in your order: {{ count() }}</p>
<p>Total ${{ total() }}</p>
@if (discount() > 0) {
  <p>Code {{ promo() }} -${{ discount() }}</p>
}
<p><strong>To pay ${{ toPay() }}</strong></p>

<input #code placeholder="Promo code" (keyup.enter)="applyPromo(code.value)" />
<button (click)="applyPromo(code.value)">Apply</button>
<button (click)="clear()">Clear order</button>
```

`toPay` depends on `total` and `discount`, which depend on `cart`, `promo` and `count`. Nothing in
the methods mentions the totals, yet they are always right.

## Recap

- Source data that the user changes, `cart` and `promo`, lives in signals.
- Every number on the page is a `computed()`, so no method has to remember to update it.
- An `effect()` carries the count to the browser tab, which no binding can reach.

**You have finished chapter 6.** Next, chapter 7 splits this page into components that pass data to
each other.
