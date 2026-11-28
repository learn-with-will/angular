---
slug: rxjs-interop
title: "Signals and RxJS interop"
topic: rxjs
kind: task
summary: "Turn an Observable into a signal with toSignal, a signal into an Observable with toObservable, and choose which tool to use for a job."
goal: "Read streams as signals in templates, feed signals into RxJS chains, and decide when to use a signal and when an Observable."
requires: [subscriptions-and-errors]
aliases: [rxjs-signal-interop]
api: ["toSignal()", "toObservable()"]
tags: [rxjs, signals]
related: [signals, higher-order-operators]
---
## Why you need it

> **Key idea:** **signals** hold the **current value**; **Observables** describe **events over time**. Interop lets each do its part.

The search page keeps the search term in a signal, because the template and other code read it.
But debouncing and cancelling requests are jobs for RxJS operators. And the results should end up in
a signal again, so the template reads them like any other state. Angular's interop functions convert
in both directions.

## Try it

```typescript
// src/app/search/search.ts (inside the class)
private readonly api = inject(DrinkApi);
protected readonly term = signal('');                    // ①

protected readonly results = toSignal(                   // ③
  toObservable(this.term).pipe(                          // ②
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((q) => this.api.search(q).pipe(catchError(() => of([])))),
  ),
  { initialValue: [] as Drink[] },
);
```

```html
<!-- src/app/search/search.html -->
<input #q [value]="term()" (input)="term.set(q.value)" />
@for (drink of results(); track drink.id) {
  <p>{{ drink.name }}</p>
}
```

① The term is ordinary signal state.
② `toObservable` turns the signal into an Observable that sends each new value.
③ `toSignal` subscribes to the chain and keeps its latest value in a signal. Import both functions
from `@angular/core/rxjs-interop`.

**Result:** the template reads `results()` like any signal. Typing waits 300 ms, and an older request
is cancelled.

## toSignal

> **Key idea:** `toSignal` **subscribes for you** and **unsubscribes** when the component is destroyed.

| Option | Effect |
|---|---|
| none | the signal is `undefined` until the first value, and its type includes `undefined` |
| `initialValue: x` | the signal starts at `x` |
| `requireSync: true` | the Observable must send a value at once, so there is no `undefined` |

Like `takeUntilDestroyed`, `toSignal` must be called in the constructor or a field initializer, or pass
`{ injector }`.

Keep three behaviors in mind:

- `requireSync: true` works with synchronous sources such as `toSignal(of('Latte'), { requireSync: true })`
  or `new BehaviorSubject('Latte')`, which emit immediately on subscribe. Passing an async source like
  `toSignal(timer(10), { requireSync: true })` throws `NG0601`.
- Emissions update the signal immediately: once a `Subject` receives `next(5)`, the signal reads `5` on
  the very next line.
- When the source fails, **reading** the signal throws the error. Catch errors in the chain with
  `catchError` (lesson 15.5), as in the search example above, if the template must keep working.

## toObservable

> **Key idea:** `toObservable` sends the signal's value **after it settles**, not on every `set`.

> **You might think:** `toObservable` sends every value you `set`.
>
> **Actually:** it sends values from an effect. Setting a signal to 1, 2 and 3 in one click handler
> produces only `3`. For each change Angular sends the **latest** value, which suits state. When every
> single event matters, such as each click, use a `Subject`.

`toObservable` sends the current value first, when subscribed. Like `toSignal`, it must be called where
`inject` works, or be given an `injector` option.

## Which one to use

> **Term:** **state** is a value that exists right now; an **event** is something that happens at a moment.

| Job | Tool |
|---|---|
| A value the template shows, or a value derived from others | signal, `computed` |
| A request whose result depends on signals | `httpResource` (lesson 14.5) |
| Timing: debounce, throttle, cancel, retry, combine events | RxJS operators |
| A stream from a library, such as router events or `valueChanges` | Observable → `toSignal` |

A good default for components: keep state in signals, use RxJS only for the part that is about time,
and convert the result back with `toSignal`.

## Common mistakes

- **The type is `Drink[] | undefined`, and the template fails.** `toSignal` was called without
  `initialValue`. Add one.
- **NG0601 with `requireSync`.** The Observable is asynchronous, such as an HTTP request. Use
  `initialValue` instead.
- **Some values are missing from `toObservable`.** Several `set` calls ran at once; only the last is
  sent. Use a `Subject` for events.
- **NG0203 when calling `toSignal` in a method.** Call it in a field initializer, or pass `injector`.

## Recap

- `toSignal(obs$)` subscribes, keeps the latest value in a signal, and unsubscribes on destroy.
- Give it `initialValue`, or `requireSync` for Observables that send a value at once.
- `toObservable(sig)` turns a signal into an Observable that sends its settled value.
- Use signals for state and RxJS for timing, and convert at the boundary.

**You have finished RxJS.** Next, chapter 16 looks at where application state should live.
