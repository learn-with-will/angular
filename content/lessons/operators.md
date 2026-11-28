---
slug: operators
title: "Operators"
topic: rxjs
kind: task
summary: "Transform streams with pipe() and operators: map, filter and tap, time operators such as debounceTime, and operators of your own."
goal: "Chain operators with pipe, slow down a search input with debounceTime and distinctUntilChanged, and write a small custom operator."
requires: [observables]
aliases: [pipe-and-operators, timing-operators, custom-operator]
api: ["pipe()", "map", "debounceTime"]
tags: [rxjs, operators]
related: [higher-order-operators]
---
## Why you need it

> **Key idea:** an operator takes a stream and returns a **new**, changed stream.

The café's search box sends every keystroke into a stream. You want only searches longer than one
letter, without spaces around them, and not while the customer is still typing. Each of those is one
small step. Operators are those steps, and `pipe` chains them.

> **Operator:** a function that takes an Observable and returns a new Observable, for example one
> with every value transformed.

## Try it

```typescript
// src/app/app.ts (an experiment)
of(3, 4, 5)
  .pipe(
    filter((price) => price > 3),                 // ①
    map((price) => `$${price}`),                  // ②
    tap((label) => console.log('label', label)),  // ③
  )
  .subscribe();
```

① Let through only values for which the function returns true.
② Turn each value into another one.
③ Run code for each value without changing it, useful for logging.

**Result:** the console logs *label $4* and *label $5*. Import `of` from `rxjs`, and the operators from
`rxjs` too.

`pipe` applies the operators in order, from top to bottom. The original Observable is not changed:
`pipe` returns a new one.

## Operators for time

> **Key idea:** some operators decide **when** values pass, not what they are.

For a search box, sending a request for *l*, *la*, *lat* and *latt* wastes three requests. Wait until
the customer pauses:

```typescript
// src/app/search/search.ts (inside the class)
private readonly terms = new Subject<string>();          // ①

protected readonly searches$ = this.terms.pipe(
  map((term) => term.trim()),
  filter((term) => term.length > 1),
  debounceTime(300),                                     // ②
  distinctUntilChanged(),                                // ③
);

onInput(term: string): void {
  this.terms.next(term);
}
```

① A `Subject` is an Observable you can push values into with `next`, here from the input's event (a
`BehaviorSubject` works the same way, except it holds an initial value and replays the latest value to
new subscribers).
② Pass a value only after 300 ms without a new one.
③ Skip a value equal to the previous one that passed.

**Result:** typing *l*, *la*, *lat* quickly, pausing, then quickly typing *latt* and deleting back to
*lat* within the 300 ms window lets exactly one value through: *lat*. Because the second settled value
is still *lat*, `distinctUntilChanged` drops it.

| Operator | Lets a value through | Good for |
|---|---|---|
| `debounceTime(ms)` | after `ms` of silence | search boxes |
| `throttleTime(ms)` | the first one, then nothing for `ms` | a button pressed repeatedly |
| `distinctUntilChanged()` | only if it differs from the previous one | avoiding repeats |
| `startWith(x)` | `x` immediately, before the source emits | giving a stream an initial value |
| `take(n)` | the first `n` values, then completes | "only the first click" |

For example, clicks at 0, 100, 200 and 400 ms through `throttleTime(300)` let through only the first
(0 ms) and the last (400 ms).

## Your own operator

> **Key idea:** a custom operator is a **function that returns a pipe**.

When the same chain appears in several places, name it:

```typescript
// src/app/operators.ts
import { Observable, map } from 'rxjs';

export function priceTag() {
  return (source: Observable<number>) => source.pipe(map((price) => `$${price.toFixed(2)}`));
}
```

`of(4).pipe(priceTag())` gives *$4.00*. Any chain of existing operators can be packaged this way.

> **You might think:** operators change the Observable you call `pipe` on.
>
> **Actually:** `pipe` returns a **new** Observable. Writing `this.terms.pipe(debounceTime(300));` and
> ignoring the result does nothing; store it or subscribe to it.

## Common mistakes

- **The debounce has no effect.** The code subscribes to the original stream, not to the one `pipe`
  returned. Use the result of `pipe`.
- **A request is still sent for every keystroke.** `debounceTime` comes after the step that sends the
  request. Operators run in order: put the time operators first.

## Recap

- `pipe(op1, op2, …)` returns a new Observable with the operators applied in order.
- `map` transforms, `filter` selects, `tap` looks without changing.
- `debounceTime`, `throttleTime`, `distinctUntilChanged` and `take` control which values pass when.
- A custom operator is a function that returns `(source) => source.pipe(...)`.

**You can now shape a stream step by step.** Next, lesson 15.3 turns each value into a request.
