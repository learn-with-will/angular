---
slug: effects
title: "Effects"
topic: signals
kind: concept
summary: "Run code that does something outside the page's data, such as updating the browser tab or saving the cart, whenever signals change."
goal: "Create an effect for a side effect, clean up after it with onCleanup, and recognise when computed() is the right tool instead."
requires: [computed-signals]
aliases: [effect, effect-cleanup, pitfall-effect-derived-state]
api: ["effect()"]
tags: [signals, effect, side-effects]
related: [computed-signals, project-cart-total]
---
## Why you need it

> **Key idea:** some changes must **reach outside** the page's data: the browser tab, storage, a log.

The café wants the browser tab to say *Corner Café (3)* when three drinks are in the cart, so a
customer who switched tabs still sees the order. The tab title is not part of any template; it lives
in `document.title`. No binding can set it. You need code that **runs** whenever `count` changes.

> **Side effect:** anything code does besides returning a value: changing the tab title, writing to
> storage, logging, talking to a library that knows nothing about Angular.

> **Effect:** a function that Angular runs again whenever a signal it read has changed. It is for
> side effects.

## Try it

In `menu.ts`, import `effect` next to `computed` and `signal`, and create the effect in the
constructor:

```typescript
// src/app/menu/menu.ts (inside the class)
constructor() {
  effect(() => {
    document.title = `Corner Café (${this.count()})`;   // ①
  });
}
```

① The text between backticks is a template string: `${…}` puts a value into it.

**Result:** the tab says *Corner Café (0)*. Add two drinks: *Corner Café (2)*. Clear the cart:
*Corner Café (0)* again.

## When an effect runs

> **Key idea:** an effect runs **once at the start**, then **after** the signals it read change.

Like a computed signal, an effect records the signals it reads, here `count`. Unlike a computed
signal, it is not lazy: Angular runs it once, shortly after the component is created, and then each
time a signal it read has changed. When the component is destroyed, Angular automatically destroys
the `effect()` too so it stops running.

Effects run a little later than the change itself, together with Angular's update of the page. When
several changes happen at once, the effect runs once for all of them: a button that adds two drinks
in one click makes the effect run once, with a count of 2 more, not twice.

| | `computed()` | `effect()` |
|---|---|---|
| Returns a value | yes | no |
| Runs | only when read, then cached | at the start, then after changes |
| Good for | values the page shows | side effects outside the page's data |

## Good uses

> **Key idea:** use an effect to **sync a signal to something that is not a signal**.

Saving the cart, so it survives a page reload, is a typical effect:

```typescript
// src/app/menu/menu.ts (in the constructor, below the first effect)
effect(() => {
  localStorage.setItem('cart', JSON.stringify(this.cart()));
});
```

`localStorage` is storage that the browser keeps for your site. `JSON.stringify` turns the list into
text so it can be stored. Remember that `effect()` runs once at startup with the signal's initial
value. Initialize `cart` from `localStorage.getItem('cart')` (for example,
`signal<Drink[]>(JSON.parse(localStorage.getItem('cart') ?? '[]'))`) so a reload does not overwrite
the saved cart with `'[]'`.

Other typical uses: logging, drawing on a `<canvas>`, and updating a chart or map library that does
not know about signals.

## Cleaning up

> **Key idea:** `onCleanup` undoes the **previous run** before the next one starts.

Some effects start something that keeps running, such as a timer. When the effect runs again, the old
timer must stop, or the timers pile up. The effect's function receives `onCleanup` for this:

```typescript
// src/app/menu/menu.ts (in the constructor)
effect((onCleanup) => {
  const n = this.count();
  const id = setInterval(() => console.log(`Still ${n} drinks waiting`), 5000);
  onCleanup(() => clearInterval(id));   // ①
});
```

① The function you pass to `onCleanup` runs right before the effect runs again, and when the
component is removed from the page. `clearInterval` stops the old timer.

**Result:** every 5 seconds the console logs the current count, and only one timer is ever running.

## Effects are not for derived values

> **Key idea:** if an effect only **copies** signals into another signal, it should be `computed()`.

```typescript
// Before: an effect keeps a copy of the total
protected readonly totalCopy = signal(0);
constructor() {
  effect(() => this.totalCopy.set(this.total()));
}

// After: the value is derived, with no effect at all
protected readonly totalCopy = computed(() => this.total());
```

> **You might think:** an effect that sets another signal is fine, because it works.
>
> **Actually:** Angular allows it, but the copy updates later than its source and adds extra work.
> Reading and writing the **same** signal inside an effect can also trigger an infinite loop. A value
> calculated from signals is exactly what `computed()` is for.

## Common mistakes

- **`NG0203: effect() can only be used within an injection context such as a constructor, a factory function, a field initializer…`.**
  `effect()` was called inside a method, such as a click handler. Create effects in the constructor
  or as a field initializer.
- **Timers or listeners pile up after a few changes.** The effect starts one on every run without
  stopping the previous one. Register the stop with `onCleanup`.
- **An effect only calls `.set()` on another signal.** Replace both with one `computed()`.

## Recap

- `effect(() => …)` runs once at the start, then again after any signal it read changes.
- Use it for side effects: the tab title, `localStorage`, logging, non-Angular libraries.
- `onCleanup` stops what the previous run started.
- Create effects in the constructor; for values derived from signals, use `computed()`.

**You now know the three signal tools: signal, computed and effect.** Next, lesson 6.5 puts them
together in the cart project.
