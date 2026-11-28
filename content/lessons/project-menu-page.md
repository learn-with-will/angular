---
slug: project-menu-page
title: "Project: the menu page"
topic: control-flow
kind: build
summary: "Build the café's menu page from an array: numbered, striped rows, sold-out drinks, an opening-hours message and an order counter."
goal: "Build a menu page that combines @for, @if, @switch, bindings and an event."
requires: [for-block]
tags: [templates, control-flow, project]
related: [conditional-blocks, for-block, event-binding]
---
## What you'll build

> **Key idea:** the page is **generated from data**: change the array, and the page follows.

The café's menu page, built entirely from the data in the `Menu` class:

```text
Corner Café menu
We're open
Drinks in your order: 2

1. Espresso $3      [Add]
2. Cappuccino $4    [Add]
3. Latte $4         [Add]
4. Mocha $5         sold out
```

- An opening-hours message chosen with `@switch`.
- One row per drink with `@for`, numbered, every other row striped.
- Sold-out drinks are greyed out and show *sold out* instead of an **Add** button.
- Each **Add** click raises the counter at the top.
- An empty list shows *No drinks today.*

Each row is a plain `<li>` here; in chapter 7, once components can accept inputs, you will switch
these rows back to `<app-drink-card />`.

## Steps

**Step 1. The data.** Make sure `drink.ts` has the optional property `soldOut?: boolean`. In
`menu.ts`, keep `cafeName`. Add `protected status = 'open';` (leave off `readonly`—otherwise
TypeScript narrows `status` to the literal type `'open'` and raises `TS2678` on
`@case ('closing-soon')`) and `protected count = 0;`. Then add a `drinks` array: Espresso ($3),
Cappuccino ($4), Latte ($4) and Mocha ($5, sold out), each with its own `id`.

**Step 2. The Add method.** Add a method `add(drink: Drink)` that raises `count` by one and logs
`Added` with the drink's name to the console.

**Step 3. Heading and status.** In `menu.html`, show the café's name in a heading. Below it, use
`@switch` on `status` to show *We're open*, *Closing in 30 minutes* or, by default, *Sorry, we're
closed*. Then show *Drinks in your order:* with the count.

**Step 4. The list.** Write a `<ul>` with a `@for` over `drinks`, tracked by `id`. Each `<li>` shows
the position (`$index + 1`), the name and the price. Give the row the class `striped` on even
positions and `sold-out` when the drink is sold out.

**Step 5. Sold out or Add.** Inside each row, use `@if` to show *sold out* for sold-out drinks, and an
**Add** button that calls `add(drink)` for the others. Add an `@empty` block.

**Step 6. Style it.** In `menu.css`, remove the list bullets, lay each row out with the price and the
button on one line, give `.striped` a light background and `.sold-out` a grey text colour.

## Check your work

- Four numbered rows; rows 1 and 3 have the light background.
- Mocha is grey and says *sold out*; it has no **Add** button.
- Two clicks on **Add** show *Drinks in your order: 2*, and the console logs the drinks' names.
- Set `status` to `'closing-soon'`: the message changes. Set it to anything else: *Sorry, we're closed*.
- Set `drinks` to `[]`: the list shows *No drinks today.*
- The terminal shows no error and no warning.

## Solution

```typescript
// src/app/menu/menu.ts
import { Component } from '@angular/core';
import { Drink } from '../drink';

@Component({
  selector: 'app-menu',
  templateUrl: './menu.html',
  styleUrl: './menu.css',
})
export class Menu {
  protected readonly cafeName = 'Corner Café';
  protected status = 'open';
  protected count = 0;
  protected readonly drinks: Drink[] = [
    { id: 1, name: 'Espresso', price: 3 },
    { id: 2, name: 'Cappuccino', price: 4 },
    { id: 3, name: 'Latte', price: 4 },
    { id: 4, name: 'Mocha', price: 5, soldOut: true },
  ];

  add(drink: Drink): void {
    this.count = this.count + 1;
    console.log('Added', drink.name);
  }
}
```

```html
<!-- src/app/menu/menu.html -->
<h2>{{ cafeName }} menu</h2>

@switch (status) {
  @case ('open') { <p class="status">We're open</p> }
  @case ('closing-soon') { <p class="status">Closing in 30 minutes</p> }
  @default { <p class="status">Sorry, we're closed</p> }
}

<p>Drinks in your order: {{ count }}</p>

<ul class="drinks">
  @for (drink of drinks; track drink.id) {
    <li [class.striped]="$even" [class.sold-out]="drink.soldOut">
      {{ $index + 1 }}. {{ drink.name }} ${{ drink.price }}
      @if (drink.soldOut) {
        <em>sold out</em>
      } @else {
        <button (click)="add(drink)">Add</button>
      }
    </li>
  } @empty {
    <li>No drinks today.</li>
  }
</ul>
```

```css
/* src/app/menu/menu.css */
.drinks {
  max-width: 22rem;
  padding: 0;
  list-style: none;
}
.drinks li {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.5rem 0.75rem;
}
.striped {
  background: #f6f0ea;
}
.sold-out {
  color: #999;
}
```

## Recap

- `@for` builds the rows from the array, and `$index` and `$even` number and stripe them.
- `@if` inside the loop chooses, per drink, between a label and a button.
- `@switch` picks one message for one value; `@empty` covers the empty list.

**You have finished chapter 5.** Next, chapter 6 introduces signals, so the page can follow data that
changes outside a click, such as a timer.
