---
slug: advanced-signals
title: "linkedSignal and untracked"
topic: state-management
kind: task
summary: "Use linkedSignal for state the user can change but that resets when its source changes, and untracked to read a signal without depending on it."
goal: "Build a size choice that resets when the drink changes, keep a selection across reloads, and read a signal in an effect without re-running it."
requires: [facade-pattern]
aliases: [linked-signal, untracked]
api: ["linkedSignal()", "untracked()"]
tags: [signals, state]
related: [signals, computed-signals, effects]
---
## Why you need it

> **Key idea:** `linkedSignal` is a signal you can **set**, but that **resets** when its source changes.

On the drink page the customer picks a size. Each drink has its own default size: medium for a latte,
small for an espresso. When the customer opens another drink, the size should go back to that drink's
default. A `computed` cannot be set by the customer. A plain `signal` does not reset by itself.
`linkedSignal` does both.

> **linkedSignal:** a writable signal whose value is recomputed from other signals whenever they
> change. Between those changes, you can `set` it like any signal.

## Try it

```typescript
// src/app/drink/drink-page.ts (inside the class)
readonly drink = input.required<Drink>();

protected readonly size = linkedSignal<Size>(() => this.drink().defaultSize);   // ①

protected choose(size: Size): void {
  this.size.set(size);                                                          // ②
}
```

① The function runs when the component starts and again whenever `drink()` changes. Import
`linkedSignal` from `@angular/core`.
② The customer can still change the size.

**Result:** `size()` starts at *M*. Calling `choose('L')` updates it to *L*. Switching `drink` to an
espresso resets `size()` to *S*, that drink's default.

Pass an explicit type argument like `linkedSignal<Size>(...)` whenever the computation returns a
narrower type than all values you might later pass to `.set()` — for example, `null` or only `'M' | 'S'`
when the user can also pick `'L'`. Otherwise TypeScript infers the narrower return type and
`size.set('L')` fails with `TS2345`.

| | `computed` | `signal` | `linkedSignal` |
|---|---|---|---|
| Can be set | no | yes | yes |
| Follows a source | yes | no | yes, it resets |

`linkedSignal` replaces the anti-pattern of syncing one writable signal to another inside an `effect()`,
which adds extra update cycles and risks stale intermediate values.

## Keeping the previous value

> **Key idea:** the long form gets the **previous** value, so it can **keep** a choice that is still valid.

When the menu reloads, the selected drink should stay selected if it is still on the menu, and fall
back to the first drink if it is not:

```typescript
// src/app/menu/menu-page.ts (inside the class)
protected readonly selected = linkedSignal<Drink[], Drink | undefined>({
  source: this.menu,                                                      // ①
  computation: (drinks, previous) =>
    drinks.find((d) => d.id === previous?.value?.id) ?? drinks[0],        // ②
});
```

① `source` is the signal to follow; here, the list of drinks.
② `computation` gets the new source value and `previous`, which holds the previous `source` and
`value`. On the first run `previous` is `undefined`, and when `drinks` is empty `previous.value` can
also be `undefined`, so use `previous?.value?.id`.

**Result:** if the customer chooses *Mocha $5* and the menu reloads with a new price, `selected()`
becomes *Mocha $6* (the fresh object with the same `id`). If the reloaded menu no longer includes a
mocha, `selected()` falls back to *Latte* (or `undefined` if the menu is empty).

## untracked

> **Key idea:** inside `computed` or `effect`, `untracked` **reads** a signal **without** depending on it.

An effect re-runs when any signal it reads changes. Sometimes you need a value only as extra
information:

```typescript
// src/app/cart/cart-log.ts (inside the class)
constructor() {
  effect(() => {
    const count = this.cart.count();                             // ①
    const customer = untracked(() => this.session.name());       // ②
    console.log(`${customer} now has ${count} drinks`);
  });
}
```

① A dependency: the effect runs again when the count changes.
② Read without depending: a change of name alone does not run the effect. Import `untracked` from
`@angular/core`. Because a signal is already a zero-argument function, you can also pass it directly as
a shorthand: `untracked(this.session.name)`.

**Result:** changing `session.name` alone does not run the effect. The next change to `cart.count` runs
it and reads the newest customer name.

`untracked` is also useful when an effect calls a method of a service. If that method reads signals,
those reads would become dependencies of the effect; wrapping the call in `untracked` prevents that.

> **You might think:** `untracked` gives you an old value.
>
> **Actually:** it reads the **current** value. It only stops that read from making the effect or
> `computed` run again later.

## Common mistakes

- **The customer's choice is lost on every change.** A `computed` was turned into a `signal` that an
  effect keeps setting. Use `linkedSignal`.
- **`linkedSignal` does not reset.** Its function does not read the source signal, so it has no
  dependency. Read the source inside it.
- **TS2345 when calling `set`.** The type was inferred too narrowly. Pass the type:
  `linkedSignal<Size>(...)`.
- **An effect runs far too often.** It reads signals it only needs as information. Wrap those reads in
  `untracked`.

## Recap

- `linkedSignal` is writable and resets whenever the signals it reads change.
- Its long form, with `source` and `computation`, gets `previous` and can keep a valid choice.
- `untracked(() => sig())` reads the current value without creating a dependency.
- Use them for state derived from other state that the user may still change.

**You now have every signal tool for state.** Next, lesson 16.4 builds a store with NgRx SignalStore.
