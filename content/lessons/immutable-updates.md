---
slug: immutable-updates
title: "Immutable updates: lists and objects in signals"
topic: signals
kind: task
summary: "Keep a list or an object in a signal, and change it by giving the signal a new list or object, never by changing the old one."
goal: "Create a typed list signal, add, remove and change items with new arrays and objects, and explain why push() is not enough."
requires: [signals]
aliases: [signal-lists, pitfall-mutating-signal-array]
api: ["signal<T>()"]
tags: [signals, arrays, immutability]
related: [computed-signals]
---
## Why you need it

> **Key idea:** a signal notices a **new** value, not a change **inside** the old one.

The page says *Drinks in your order: 2*, but which two? The barista needs the list: *Cappuccino,
Latte*. So the signal should hold the list of drinks in the cart, not only a number. Lists and
objects in signals follow one rule, and breaking it causes the most common signal bug.

## A list in a signal

> **Key idea:** an empty list needs its **type** in angle brackets.

An empty list `[]` says nothing about what it will hold, so tell TypeScript:

```typescript
// src/app/menu/menu.ts (inside the class)
protected readonly cart = signal<Drink[]>([]);
```

`signal<Drink[]>` reads "a signal that holds a list of `Drink`". Without the type, `signal([])` can
only ever hold an empty list, and adding a drink fails with
`TS2322: Type 'Drink' is not assignable to type 'never'`.

## Try it

**Step 1. Add drinks to the cart.** Replace the counter from lesson 6.1 with the cart, and change
`add()`:

```typescript
// src/app/menu/menu.ts (inside the class)
add(drink: Drink): void {
  this.cart.update((items) => [...items, drink]);   // ①
}
```

① `update()` gives you the current list as `items`. You return a **new** list: all the old items,
then the new drink.

> **Spread (`...`):** copies every item of a list into a new list. `[...items, drink]` is a new list
> with all the old items and `drink` at the end.

**Step 2. Show the cart.** Replace only the `<p>Drinks in your order: …</p>` line in `menu.html`
(keep the happy-hour banner and the drinks `@for` loop):

```html
<!-- src/app/menu/menu.html (replace the counter line; keep the drinks @for loop) -->
<p>Drinks in your order: {{ cart().length }}</p>
@for (item of cart(); track $index) {
  <p>{{ item.name }} ${{ item.price }}</p>
}
```

We use `track $index` instead of `track item.id` because the same drink can be added to the cart
twice—tracking by `id` would repeat keys, whereas `$index` tracks each row by its position.

**Result:** click **Add** next to Cappuccino, then Latte. The page shows *Drinks in your order: 2*,
then *Cappuccino $4* and *Latte $4*.

## New list or same list?

> **Key idea:** `set()` and `update()` notify consumers **only when given a new reference**.

Angular compares the old and new values with `Object.is`, so even mutating `items.push(drink)` inside
`update()` and returning the same array still fails to notify anything—you must return a **new** list:

```typescript
// Before: changes the list in place; the signal is not told
this.cart().push(drink);

// After: gives the signal a new list
this.cart.update((items) => [...items, drink]);
```

> **You might think:** `push()` works too, because the list on the page grows after each click.
>
> **Actually:** it grows only because the click makes Angular check the template again (lesson 6.1).
> The signal never heard about the change. Anything calculated from the cart, such as a total in the
> next lesson, keeps its old value.

Changing data only by creating a new copy is called an **immutable update**.

> **Immutable update:** changing data by building a new list or object with the change in it, and
> leaving the old one untouched.

## Removing and changing items

> **Key idea:** `filter` and `map` **build new lists** for you.

The array methods that return a new list fit signals well:

| Goal | Write |
|---|---|
| Add at the end | `cart.update((items) => [...items, drink])` |
| Remove the item at position `i` | `cart.update((items) => items.filter((_, index) => index !== i))` |
| Remove every latte | `cart.update((items) => items.filter((d) => d.name !== 'Latte'))` |
| Change one item | `cart.update((items) => items.map((d) => (d.id === 3 ? { ...d, price: 5 } : d)))` |
| Empty the cart | `cart.set([])` |

`filter` keeps the items for which your function returns true. `map` returns a new list with your
function's result for each item. The underscore in `(_, index)` names a value you do not use.

## Objects in signals

> **Key idea:** the same rule for objects: **copy, then change** the copy.

The order has a customer and a note for the barista:

```typescript
// src/app/menu/menu.ts (inside the class)
protected readonly order = signal({ customer: 'Mai', note: '' });

setNote(note: string): void {
  this.order.update((o) => ({ ...o, note }));   // ①
}
```

① `{ ...o, note }` (shorthand for `{ ...o, note: note }`) is a new object with all the properties of
`o`, and `note` replaced. The round brackets around it tell JavaScript that the braces are an object,
not a block of code.

Writing `this.order().note = note` would change the old object in place, with the same problem as
`push()`.

## Common mistakes

- **A total or count calculated from the cart stays at 0, although the list on the page grows.**
  The code uses `this.cart().push(drink)`. Give the signal a new list:
  `this.cart.update((items) => [...items, drink])`.
- **`TS2322: Type 'Drink' is not assignable to type 'never'`.** The signal was created as
  `signal([])`. Write `signal<Drink[]>([])`.
- **`TS2540: Cannot assign to 'cart' because it is a read-only property`.** The code replaces the
  field: `this.cart = signal([])`. Keep the box and change its value: `this.cart.set([])`.

## Recap

- `signal<Drink[]>([])` holds a typed list; the type in angle brackets says what the list contains.
- Change lists and objects with a new copy: `[...items, drink]`, `filter`, `map`, `{ ...o, note }`.
- `push()` and changing a property in place do not notify the signal.

**You can now keep whole lists in signals.** Next, lesson 6.3 calculates the count and the total from
the cart, and keeps them correct by themselves.
