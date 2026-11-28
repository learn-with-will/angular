---
slug: computed-signals
title: "Computed signals"
topic: signals
kind: task
summary: "Calculate values such as a count and a total from other signals, and let Angular keep them correct and cached."
goal: "Create computed signals, chain them, and explain when they run and why they are read-only."
requires: [immutable-updates]
aliases: [computed]
api: ["computed()"]
tags: [signals, computed, derived-state]
related: [effects, project-cart-total]
---
## Why you need it

> **Key idea:** describe **how** a value is calculated once, and it is **always** right.

The cart lists the drinks, and the customer wants to know what it costs. You could add a `total`
signal and change it in `add()`. But then every method that changes the cart must also remember to
change the total. Forget it once, and the price on the page is wrong.

A better way: describe how to calculate the total from the cart, and let Angular do the rest.

> **Computed signal:** a signal whose value is calculated from other signals. Angular calculates it
> again whenever one of those signals changes.

## Try it

**Step 1. Add two computed signals.** In `menu.ts`, import `computed` next to `signal`, and add:

```typescript
// src/app/menu/menu.ts (inside the class, below cart)
protected readonly count = computed(() => this.cart().length);       // ①
protected readonly total = computed(() =>
  this.cart().reduce((sum, drink) => sum + drink.price, 0),          // ②
);
```

① `count` is the length of the cart.
② `reduce` walks through the list and adds each drink's price to `sum`, which starts at `0`.

**Step 2. Show them.**

```html
<!-- src/app/menu/menu.html -->
<p>Drinks in your order: {{ count() }}</p>
<p>Total ${{ total() }}</p>
```

**Result:** add Espresso, Cappuccino and Latte. The page shows *Drinks in your order: 3* and *Total $11*.

You read a computed signal like any signal: `count()`, `total()`.

## Dependencies

> **Key idea:** a computed signal **knows** which signals it read, and updates when they change.

When `total` runs its function, it reads `this.cart()`. Angular notes that `total` depends on `cart`.
When `cart` gets a new list, `total` is marked out of date, and the next read calculates it again.

```flow
cart: cart | signal: the list of drinks @primary
count: count | computed @blue
total: total | computed @blue
cart -> count
cart -> total
```

Computed signals can read other computed signals. A promo code that takes $1 off a non-empty order:

```typescript
// src/app/menu/menu.ts (inside the class)
protected readonly promo = signal('');
protected readonly discount = computed(() => (this.promo() === 'SPRING' && this.count() > 0 ? 1 : 0));
protected readonly toPay = computed(() => this.total() - this.discount());
```

`toPay` depends on `total` and `discount`, which depend on `cart`, `promo` and `count`. Change any of
them, and everything downstream of it in the chain stays correct. Dependencies are tracked
dynamically: while `promo()` is not `'SPRING'`, `&&` short-circuits before reading `count()`, so
`discount` does not even recalculate on cart changes until the promo matches.

## Lazy and cached

> **Key idea:** a computed signal runs **only when read**, and **reuses** its last answer until a
> dependency changes.

Step through what happens:

```sequence
@steps
actor page: The template
actor total: total | computed @blue
actor cart: cart | signal @primary
page -> total: Reads total()
= The first read runs the function. Before that, it has never run.
total -> cart: Reads cart()
= While running, it reads `cart()`, and Angular records the dependency.
page -> total: Reads total() again
= Nothing changed, so `total` returns the stored answer without running the function.
note cart: A new list | cart.update(…) @amber
= A click adds a drink. `cart` holds a new list, and `total` is marked out of date.
page -> total: Reads total()
= This read runs the function again and stores the new answer.
```

That is why heavy work, such as filtering a long list, is fine inside `computed()`: it runs only when
the data really changed. A method called from the template would run on every check instead.

> **You might think:** a computed signal recalculates every time you read it.
>
> **Actually:** it recalculates only after a signal it depends on has changed. A computed signal that
> nothing reads never runs at all.

## Read-only

> **Key idea:** you **never** `set()` a computed signal; change its sources instead.

A computed signal has no `set()` or `update()`. Its value always comes from its function. To show a
total of 0, empty the cart: `this.cart.set([])`.

Keep the function **pure**: it should only read signals and return a value. Writing to another signal
inside `computed()` throws runtime error `NG0600`. Side effects such as logging or saving belong in
an `effect()` (lesson 6.4); changing state in response to user actions belongs in your methods.

## Common mistakes

- **The list grows, but *Drinks in your order: 0* and *Total $0* stay the same.** `add()` uses
  `this.cart().push(drink)`, so `cart` never announced a change and the computed signals keep their old
  values. Use `this.cart.update((items) => [...items, drink])` (lesson 6.2).
- **`TS2339: Property 'set' does not exist on type 'Signal<number>'`.** The code tries to set a
  computed signal, such as `this.total.set(0)`. Change the signal it is calculated from instead.

## Recap

- `computed(() => …)` creates a read-only signal calculated from other signals.
- It tracks the signals it reads, and recalculates only after one of them changes.
- It is lazy and cached, so heavy calculations belong in `computed()`, not in template methods.
- Computed signals can depend on other computed signals.

**You can now derive any value from your signals.** Next, lesson 6.4 runs code that must *do*
something when a signal changes, such as saving the cart.
