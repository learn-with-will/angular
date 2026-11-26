---
slug: subscriptions-and-errors
title: "Subscriptions and error handling"
topic: rxjs
kind: task
summary: "Stop subscriptions with the async pipe and takeUntilDestroyed, put catchError where it keeps a stream alive, and avoid the common RxJS mistakes."
goal: "Clean up every subscription when its component is removed, and handle errors without ending the stream."
requires: [combining-observables]
aliases: [async-pipe, unsubscribe-cleanup, catch-error-placement, pitfall-rxjs-misuse]
api: ["async pipe", "takeUntilDestroyed()", "catchError"]
tags: [rxjs, errors, lifecycle]
related: [rxjs-interop, lifecycle-hooks]
---
## Why you need it

> **Key idea:** a subscription lives until it is **stopped**, even after its component is **gone**.

A clock on the order page subscribes to `interval(1000)`. The customer leaves the page, and Angular
removes the component, but the interval keeps ticking and the callback keeps running, because nobody
stopped it. Do that on every visit and the app slowly fills up with work for pages that no longer
exist. And when one search request fails, the whole search box can stop working, because an error
ends a stream. This lesson fixes both.

## Try it

```typescript
// src/app/order/order-clock.ts
@Component({
  selector: 'app-order-clock',
  template: `<p>Waiting {{ seconds() }} s</p>`,
})
export class OrderClock {
  protected readonly seconds = signal(0);

  constructor() {
    interval(1000)
      .pipe(takeUntilDestroyed())          // ①
      .subscribe((n) => this.seconds.set(n + 1));
  }
}
```

① `takeUntilDestroyed()` ends the stream when the component is destroyed. Import it from
`@angular/core/rxjs-interop`.

**Result:** the clock counts while it is on the page. When it is removed, the stream completes and the
callback stops.

## Two ways to stop a subscription

> **Key idea:** let Angular stop it for you: the **async pipe** in templates, **takeUntilDestroyed** in code.

**The `async` pipe** subscribes in the template and unsubscribes when the component is removed:

```typescript
// src/app/order/order-status.ts
@Component({
  selector: 'app-order-status',
  imports: [AsyncPipe],                     // ①
  template: `<p>{{ status$ | async }}</p>`,
})
export class OrderStatus {
  protected readonly status$ = inject(OrderApi).status$;
}
```

① Import `AsyncPipe` from `@angular/common`.

In a test, a stream shown with the `async` pipe ran its teardown code as soon as its component was
removed. The pipe also shows `null` until the first value arrives.

**`takeUntilDestroyed()`** is for subscriptions you write in code. It must be called where `inject`
works: in the constructor or a field initializer. In a test, calling it in `ngOnInit` threw:

> NG0203: takeUntilDestroyed() can only be used within an injection context such as a constructor…

To use it later, inject `DestroyRef` first and pass it in:

```typescript
// Inside a class
private readonly destroyRef = inject(DestroyRef);

ngOnInit(): void {
  interval(1000).pipe(takeUntilDestroyed(this.destroyRef)).subscribe();
}
```

Streams that complete on their own, such as one HTTP request, end by themselves. Endless ones, such as
`interval`, a `Subject` or `valueChanges`, need one of these tools.

## Where catchError goes

> **Key idea:** `catchError` **inside** the inner request keeps the stream **alive**; outside, the stream **ends**.

> **Term:** `catchError` replaces an error with another Observable, for example one with a fallback value.

```typescript
// Before: one failed search ends the whole stream
this.terms.pipe(
  switchMap((q) => this.api.search(q)),
  catchError(() => of([])),
);
```

```typescript
// After: each request handles its own error
this.terms.pipe(
  switchMap((q) => this.api.search(q).pipe(
    catchError(() => of([])),
  )),
);
```

In a test, three searches were sent and the second failed. With `catchError` outside, the results were
*ok*, *fallback*, then the stream **completed**: the third search was never run. With `catchError`
inside, the results were *ok*, *fallback*, *ok*: the search box kept working.

The same rule applies to `mergeMap`, `concatMap` and `exhaustMap`. Catch the error on the inner
request, so only that request is replaced.

## Common mistakes

- **Work keeps running after leaving a page.** An endless stream was subscribed without cleanup. Use the
  `async` pipe or `takeUntilDestroyed()`.
- **NG0203 when calling `takeUntilDestroyed()`.** It was called outside the constructor. Pass an
  injected `DestroyRef`.
- **The search stops working after one error.** `catchError` sits on the outer stream. Move it inside
  the mapping operator.
- **`subscribe` inside `subscribe`.** The inner subscription is never cleaned up or cancelled. Use
  `switchMap` and friends (lesson 15.3).
- **The template subscribes several times.** Each `| async` on the same Observable is its own
  subscription, and for HTTP, its own request. Read it once with `toSignal` (lesson 15.6).

## Recap

- A subscription runs until it completes or is stopped, even after its component is removed.
- The `async` pipe subscribes in the template and unsubscribes on destroy.
- `takeUntilDestroyed()` ends a stream on destroy; outside the constructor, pass it a `DestroyRef`.
- An error ends a stream: put `catchError` on the inner request to keep the outer stream alive.

**You can now keep streams tidy and alive.** Next, lesson 15.6 connects RxJS with signals.
