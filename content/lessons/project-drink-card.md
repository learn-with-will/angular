---
slug: project-drink-card
title: "Project: the drink card"
topic: components
kind: build
summary: "Build a styled DrinkCard component and show it in the menu, using everything from chapter 3."
goal: "Build a DrinkCard component with its own fields, template and scoped styles, and place it in the menu."
requires: [component-styles]
tags: [components, project]
related: [component-anatomy, component-composition, component-styles]
---
## What you'll build

> **Key idea:** one component, written once, **used many times**.

A card for one drink: its name, a short description and its price, inside a rounded box. The menu
shows three of these cards below its heading.

```text
Corner Café menu

┌──────────────────────────────┐
│ Latte                        │
│ Espresso with steamed milk.  │
│ $4                           │
└──────────────────────────────┘
┌──────────────────────────────┐
│ Latte                        │
│ …                            │
```

All three cards show a latte for now. A card cannot yet be told *which* drink to show: that needs an
input, which chapter 7 teaches. Here you practise the parts of a component, its place in the tree,
and its styles.

## Steps

**Step 1. Start from the menu.** You need the `Menu` component from lesson 3.1, used in `App`, and
`ng serve` running. If you generated `drink-card` in lesson 3.2, keep it; otherwise run
`ng g c drink-card`.

**Step 2. Give the card its data.** In `drink-card.ts`, add three `protected readonly` fields to the
class: `name` with the value `'Latte'`, `price` with `4`, and `description` with
`'Espresso with steamed milk.'`.

**Step 3. Write the template.** Replace the placeholder in `drink-card.html` with a heading for the
name, a paragraph for the description and a paragraph with the class `price` for the price. Show
each field with `{{ }}`, and put a `$` in front of the price.

**Step 4. Style the card.** In `drink-card.css`:

- with `:host`, make the card a block with a maximum width of `16rem`, some padding, a light border
  and rounded corners, and a little space below it;
- make `.price` bold and coffee-brown (`#6f4e37`).

**Step 5. Show three cards.** In the menu: import `DrinkCard`, add it to `imports`, and write
`<app-drink-card />` three times below the heading.

## Check your work

- The page shows the menu heading and three boxed cards, each with *Latte*, the description and
  *$4* in bold brown.
- The terminal shows no error and no warning.
- In the developer tools, each `<app-drink-card>` tag carries the card's `_nghost-…` attribute.
- Change the colour in `.price` and save: only the price lines change.
- Add `p { color: red; }` to `menu.css`: the card's paragraphs stay as they were. Remove the rule
  again.

## Solution

```typescript
// src/app/drink-card/drink-card.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-drink-card',
  templateUrl: './drink-card.html',
  styleUrl: './drink-card.css',
})
export class DrinkCard {
  protected readonly name = 'Latte';
  protected readonly price = 4;
  protected readonly description = 'Espresso with steamed milk.';
}
```

```html
<!-- src/app/drink-card/drink-card.html -->
<h3>{{ name }}</h3>
<p>{{ description }}</p>
<p class="price">${{ price }}</p>
```

```css
/* src/app/drink-card/drink-card.css */
:host {
  display: block;
  max-width: 16rem;
  margin-bottom: 0.75rem;
  padding: 1rem;
  border: 1px solid #d8c8b8;
  border-radius: 0.75rem;
}
h3 {
  margin: 0 0 0.25rem;
}
.price {
  font-weight: bold;
  color: #6f4e37;
}
```

```typescript
// src/app/menu/menu.ts
import { Component } from '@angular/core';
import { DrinkCard } from '../drink-card/drink-card';

@Component({
  selector: 'app-menu',
  imports: [DrinkCard],
  templateUrl: './menu.html',
  styleUrl: './menu.css',
})
export class Menu {
  protected readonly cafeName = 'Corner Café';
}
```

```html
<!-- src/app/menu/menu.html -->
<h2>{{ cafeName }} menu</h2>
<app-drink-card />
<app-drink-card />
<app-drink-card />
```

## Recap

- A component's fields hold its data, its template shows them, and its CSS styles only that template.
- `:host` styles the component's own tag; `display: block` makes it behave like a box.
- A parent shows a child by importing it and writing its tag, as many times as it needs.

**You have finished chapter 3.** Next, chapter 4 shows everything a template can do with the data in
its class.
