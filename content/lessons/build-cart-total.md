---
slug: build-cart-total
title: "Build it: add to cart with a live total"
topic: interactive
kind: build
summary: "Put this chapter together: a working café cart with a name, a promo code and a live total."
goal: "Build a working cart with a name field, a promo code, a live total and a Clear button."
requires: [event-binding, signal, key-event-modifiers, computed]
tags: [build, signals, events]
related: [signal-lists, computed]
---
## What you'll build

A complete order panel for the café, in the `Menu` component you have been building. When you finish,
the page has:

- a **Your name** field, and a heading *Your order for Mai* that follows what you type;
- a **Promo code** field: *SPRING* followed by Enter takes $1 off a non-empty order;
- the menu of four drinks, each with an **Add** button;
- the order: every drink added, the number of drinks, the subtotal, the discount and the total;
- a **Clear order** button that empties the cart.

Everything you need is in lessons 5.1 to 5.6. Try each step yourself first, then compare with the
solution.

## Steps

**Step 1. Hold the data in signals.** In `menu.ts`, create three signals: `cart` (a list of drinks,
starting empty), `customer` and `promo` (both starting as `''`).

**Step 2. Calculate the rest.** Add four computed signals:

- `count`: the number of drinks in the cart;
- `subtotal`: the sum of their prices;
- `discount`: `1` when `promo` is `'SPRING'` and the cart is not empty, otherwise `0`;
- `total`: `subtotal` minus `discount`.

**Step 3. Write the methods.** `add(drink)` adds a drink with `update()`. `clear()` sets the cart to
`[]`. `setCustomer(event)` and `applyPromo(event)` read the input field, as in lessons 5.3 and 5.4.

**Step 4. Write the template.** Bind `(input)` on the name field, `(keyup.enter)` on the promo
field and `(click)` on each button. Show the order with `@for`, and use `@empty` for an empty cart.

## Check your work

1. Type *Mai* in **Your name**. The heading says *Your order for Mai*.
2. Type *spring* in **Promo code** and press Enter.
3. Add Cappuccino, Latte and Mocha. The page shows *Drinks in your order: 3*, *Subtotal $13*,
   *Code SPRING -$1* and *Total $12*.
4. Click **Clear order**. The page shows *Nothing yet. Pick a drink.* and *Total $0*.

## Solution

The class, in three parts:

```typescript
// src/app/menu/menu.ts (part 1 of 3)
import { Component, computed, signal } from '@angular/core';
import { Drink } from '../drink';

@Component({
  selector: 'app-menu',
  templateUrl: './menu.html',
})
export class Menu {
  protected readonly drinks: Drink[] = [
    { id: 1, name: 'Espresso', price: 3 },
    { id: 2, name: 'Cappuccino', price: 4 },
    { id: 3, name: 'Latte', price: 4 },
    { id: 4, name: 'Mocha', price: 5 },
  ];

  protected readonly cart = signal<Drink[]>([]);
  protected readonly customer = signal('');
  protected readonly promo = signal('');
```

```typescript
// src/app/menu/menu.ts (part 2 of 3, still inside the class)
  protected readonly count = computed(() => this.cart().length);
  protected readonly subtotal = computed(() =>
    this.cart().reduce((sum, drink) => sum + drink.price, 0),
  );
  protected readonly discount = computed(() =>
    this.promo() === 'SPRING' && this.count() > 0 ? 1 : 0,
  );
  protected readonly total = computed(() => this.subtotal() - this.discount());
```

```typescript
// src/app/menu/menu.ts (part 3 of 3, the end of the class)
  add(drink: Drink): void {
    this.cart.update((items) => [...items, drink]);
  }

  clear(): void {
    this.cart.set([]);
  }

  setCustomer(event: Event): void {
    const input = event.target as HTMLInputElement;
    this.customer.set(input.value);
  }

  applyPromo(event: Event): void {
    const input = event.target as HTMLInputElement;
    this.promo.set(input.value.trim().toUpperCase());
  }
}
```

The template, in two parts:

```html
<!-- src/app/menu/menu.html (part 1 of 2) -->
<label>Your name <input (input)="setCustomer($event)" /></label>
<label>Promo code <input (keyup.enter)="applyPromo($event)" /></label>

<ul>
  @for (drink of drinks; track drink.id) {
    <li>
      {{ drink.name }} ${{ drink.price }}
      <button (click)="add(drink)">Add</button>
    </li>
  }
</ul>
```

```html
<!-- src/app/menu/menu.html (part 2 of 2) -->
<section>
  @if (customer()) {
    <h2>Your order for {{ customer() }}</h2>
  } @else {
    <h2>Your order</h2>
  }
  @for (item of cart(); track $index) {
    <p>{{ item.name }} ${{ item.price }}</p>
  } @empty {
    <p>Nothing yet. Pick a drink.</p>
  }
  <p>Drinks in your order: {{ count() }}</p>
  <p>Subtotal ${{ subtotal() }}</p>
  @if (discount() > 0) {
    <p>Code {{ promo() }} -${{ discount() }}</p>
  }
  <p><strong>Total ${{ total() }}</strong></p>
  <button (click)="clear()">Clear order</button>
</section>
```

`discount` reads `count`, which reads `cart`. Computed signals can depend on other computed signals,
and Angular keeps the whole chain up to date.

## Recap

- Store what the user changes (`cart`, `customer`, `promo`) in signals.
- Calculate everything else (`count`, `subtotal`, `discount`, `total`) with `computed()`.
- Connect the page with `(click)`, `(input)` and `(keyup.enter)`, each calling one method.
