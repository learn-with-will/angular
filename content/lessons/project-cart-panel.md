---
slug: project-cart-panel
title: "Project: the cart panel"
topic: component-communication
kind: build
summary: "Split the cart page into a smart Menu and two presentational components, DrinkCard and CartPanel, connected by inputs and outputs."
goal: "Refactor one big component into a smart parent and presentational children that talk through inputs and outputs."
requires: [smart-and-presentational]
tags: [components, inputs, outputs, project]
related: [inputs, outputs, smart-and-presentational]
---
## What you'll build

> **Key idea:** the page **looks the same**; the code is split by **responsibility**.

At the end of chapter 6, the `Menu` component did everything: the list of drinks, the buttons, the
cart and its total. Now you split it:

```tree
Menu | smart: owns drinks and cart @primary
  DrinkCard | one per drink: shows it, emits added @blue
  CartPanel | shows the cart and its total, emits removed and cleared @blue
```

- `DrinkCard` receives a drink through an input and emits `added` when **Add** is clicked.
- `CartPanel` receives the cart's items, shows them with their total, and emits `removed` (with the
  line's position) and `cleared`.
- `Menu` owns the `drinks` array and the `cart` signal, changes the cart in response to the outputs,
  and keeps the count in the browser tab.

## Steps

**Step 1. The drink card.** Give `DrinkCard` a required `drink` input and an `added` output that
carries a `Drink`. Its template shows the name and the price, and its **Add** button emits the drink.

**Step 2. The cart panel.** Generate `ng g c cart-panel`. Give it a required `items` input (a list of
drinks), a `removed` output that carries a number, and a `cleared` output with no value. Add a
computed `total` from `items`. Its template shows a heading *Your order*, one line per item with a
**Remove** button that emits `$index`, an `@empty` message, the total, and a **Clear order** button.

**Step 3. The smart menu.** In `Menu`, keep `drinks`, `cart`, `count`, the title effect, and the
methods `add`, `remove` and `clear`. Remove everything else that the children now do (the promo code
from chapter 6 is intentionally omitted here to keep this refactor focused on component
communication). Import `DrinkCard` and `CartPanel`.

**Step 4. Connect them.** In the menu's template, place one `<app-drink-card>` per drink with its input
and output, and one `<app-cart-panel>` with `[items]="cart()"` and both outputs. Put the cards and the
panel side by side with a flex layout.

## Check your work

- The page shows four cards and *Your order* with *Nothing yet. Pick a drink.*
- Add Cappuccino, Latte and Mocha: *Total $13*, and the tab says *Corner Café (3)*.
- Remove Latte: *Total $9*, tab *Corner Café (2)*.
- **Clear order** empties the cart, and the tab says *Corner Café (0)*.
- `DrinkCard` and `CartPanel` contain no `signal()` and never change data; only `Menu` does.

## Solution

```typescript
// src/app/drink-card/drink-card.ts
import { Component, input, output } from '@angular/core';
import { Drink } from '../drink';

@Component({
  selector: 'app-drink-card',
  templateUrl: './drink-card.html',
  styleUrl: './drink-card.css',
})
export class DrinkCard {
  readonly drink = input.required<Drink>();
  readonly added = output<Drink>();
}
```

```html
<!-- src/app/drink-card/drink-card.html -->
<h3>{{ drink().name }}</h3>
<p class="price">${{ drink().price }}</p>
<button (click)="added.emit(drink())">Add</button>
```

```typescript
// src/app/cart-panel/cart-panel.ts
import { Component, computed, input, output } from '@angular/core';
import { Drink } from '../drink';

@Component({ selector: 'app-cart-panel', templateUrl: './cart-panel.html' })
export class CartPanel {
  readonly items = input.required<Drink[]>();
  readonly removed = output<number>();
  readonly cleared = output<void>();
  protected readonly total = computed(() => this.items().reduce((sum, d) => sum + d.price, 0));
}
```

```html
<!-- src/app/cart-panel/cart-panel.html -->
<h2>Your order</h2>
@for (item of items(); track $index) {
  <p>{{ item.name }} ${{ item.price }} <button (click)="removed.emit($index)">Remove</button></p>
} @empty {
  <p>Nothing yet. Pick a drink.</p>
}
<p>Total ${{ total() }}</p>
<button (click)="cleared.emit()">Clear order</button>
```

```typescript
// src/app/menu/menu.ts
import { Component, computed, effect, signal } from '@angular/core';
import { Drink } from '../drink';
import { DrinkCard } from '../drink-card/drink-card';
import { CartPanel } from '../cart-panel/cart-panel';

@Component({ selector: 'app-menu', imports: [DrinkCard, CartPanel], templateUrl: './menu.html', styleUrl: './menu.css' })
export class Menu {
  protected readonly drinks: Drink[] = [
    { id: 1, name: 'Espresso', price: 3 }, { id: 2, name: 'Cappuccino', price: 4 },
    { id: 3, name: 'Latte', price: 4 }, { id: 4, name: 'Mocha', price: 5 },
  ];
  protected readonly cart = signal<Drink[]>([]);
  protected readonly count = computed(() => this.cart().length);

  constructor() {
    effect(() => { document.title = `Corner Café (${this.count()})`; });
  }

  add(drink: Drink): void { this.cart.update((items) => [...items, drink]); }
  remove(index: number): void { this.cart.update((items) => items.filter((_, i) => i !== index)); }
  clear(): void { this.cart.set([]); }
}
```

```html
<!-- src/app/menu/menu.html -->
<div class="layout">
  <div class="cards">
    @for (drink of drinks; track drink.id) {
      <app-drink-card [drink]="drink" (added)="add($event)" />
    }
  </div>
  <app-cart-panel [items]="cart()" (removed)="remove($event)" (cleared)="clear()" />
</div>
```

```css
/* src/app/menu/menu.css */
.layout {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem;
}
```

## Recap

- `Menu` is the smart component: it owns `drinks` and `cart`, and only it changes them.
- `DrinkCard` and `CartPanel` are presentational: inputs in, outputs out, values derived with `computed()`.
- The `cart()` value flows down to the panel; `added`, `removed` and `cleared` flow up to the menu.

**You have finished chapter 7.** Next, chapter 8 looks at a component's life from creation to removal.
