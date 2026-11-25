---
slug: signal-lists
title: "Update lists and objects in a signal"
topic: interactive
kind: task
summary: "Turn the order counter into a real cart that lists every drink the customer added."
goal: "Keep a list in a signal and add items by replacing the list."
requires: [signal, for-block]
aliases: [pitfall-mutating-signal-array]
tags: [signals, arrays]
related: [computed]
---
## Why you need it

The page says *Drinks in your order: 2*, but which two? The barista needs the list: *Cappuccino,
Latte*. So instead of a number, the signal should hold the list of drinks in the cart.

## Try it

**Step 1. Replace the counter with a cart.** In `menu.ts`, remove `count` and add `cart`. Change
`add()` so it adds the drink to the cart:

```typescript
// src/app/menu/menu.ts (inside the Menu class)
protected readonly cart = signal<Drink[]>([]);             // ①

add(drink: Drink): void {
  this.cart.update((items) => [...items, drink]);          // ②
}
```

① The cart starts empty. `<Drink[]>` tells TypeScript that the box will hold a list of drinks. An
empty list on its own cannot say that.
② `update()` gives you the current list as `items`. You return a **new** list: the old items, then
the new drink.

> **Spread (`...`):** copies every item of a list into a new list. `[...items, drink]` is a new
> list with all the old items and `drink` at the end.

**Step 2. Show the cart.** Replace the counter line in the template:

```html
<!-- src/app/menu/menu.html -->
<p>Drinks in your order: {{ cart().length }}</p>
@for (item of cart(); track $index) {
  <p>{{ item.name }} ${{ item.price }}</p>
}
```

The same drink can be in the cart twice, so `track $index` tracks each row by its position.

**Result:** click **Add** next to Cappuccino, then Latte. The page shows *Drinks in your order: 2*,
then *Cappuccino $4* and *Latte $4*.

## How it works

A signal knows that its value changed only when you call `set()` or `update()`. Changing the list
inside the box does not count. Compare:

```typescript
// Before: changes the list in place; the signal is not told
this.cart().push(drink);

// After: gives the signal a new list
this.cart.update((items) => [...items, drink]);
```

Always hand the signal a new list. The same rule holds for objects: create a new object instead of
changing a field of the old one.

## Common mistakes

- **You used `push()`, and the page seems fine.** With `this.cart().push(drink)`, the list on the page
  still grows after a click. That hides the mistake. It shows up in the next lesson, when a total
  calculated from the cart stops updating. Use `update()` with a new list from the
  start.

## Recap

- `signal<Drink[]>([])` holds a list; the type in `< >` says what the list contains.
- Add an item with `update((items) => [...items, drink])`, which builds a new list.
- Never change the list inside a signal with `push()`: give the signal a new list.
