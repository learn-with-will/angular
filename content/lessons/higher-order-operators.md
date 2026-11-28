---
slug: higher-order-operators
title: "Higher-order mapping operators"
topic: rxjs
kind: task
summary: "Turn each value into a request with switchMap, mergeMap, concatMap or exhaustMap, and choose by what should happen when values overlap."
goal: "Build a search with switchMap, a safe submit with exhaustMap, and choose the right mapping operator for a job."
requires: [operators]
aliases: [flattening-operators, switchmap-typeahead, exhaustmap-submit]
api: ["switchMap", "exhaustMap", "concatMap"]
tags: [rxjs, operators, http]
related: [operators, subscriptions-and-errors]
---
## Why you need it

> **Key idea:** when each value starts **another stream**, you must decide what happens when they **overlap**.

The search box sends *la*, and the server takes a while to answer. Meanwhile the customer types *lat*,
which answers quickly. If the slow answer for *la* arrives last, the page shows results for the wrong
word. And a double-click on **Order** must not place two orders. Both problems are about overlapping
requests, and RxJS has one operator for each policy.

> **Higher-order mapping operator:** an operator that turns each value into an Observable, such as a
> request, subscribes to it, and passes on its results.

## Try it

```typescript
// src/app/search/search.ts (inside the class)
private readonly http = inject(HttpClient);
private readonly terms = new Subject<string>();

protected readonly results = toSignal(                        // ①
  this.terms.pipe(
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((q) => this.http.get<Drink[]>('/api/search', { params: { q } })),   // ②
  ),
  { initialValue: [] as Drink[] },
);
```

① `toSignal` subscribes and keeps the latest value in a signal (lesson 15.6).
② For each term, start a request. When a new term arrives, `switchMap` **cancels** the request still
running for the old one.

**Result:** results always belong to the last term the customer typed, never to an older one. (In
production, also handle errors on the inner request with `catchError`, shown in lesson 15.5, so one
failed search does not end the outer stream.)

## Four policies

> **Key idea:** **switch**, **merge**, **concat** or **exhaust**: cancel the old, run all, queue, or ignore the new.

Suppose a slow request for *la* (300 ms) is followed 50 ms later by a fast one for *lat* (100 ms):

| Operator | Policy | Results, in order |
|---|---|---|
| `switchMap` | cancel the previous inner stream | `lat` only |
| `mergeMap` | run them all at once | `lat`, then `la` (the slow, old one last!) |
| `concatMap` | wait for each to finish, in order | `la`, then `lat` |
| `exhaustMap` | ignore new values while one is running | `la` only |

In older RxJS code you may also see `flatMap` — it is a deprecated alias for `mergeMap`.

```tree
What should happen when a new value arrives while the last one is still running?
  Only the newest matters
    [switch] switchMap | search, load the selected drink @blue
  All of them matter, any order
    [merge] mergeMap | save several independent items @green
  All of them matter, in order
    [concat] concatMap | steps that must not overlap @amber
  Ignore it until the current one is done
    [exhaust] exhaustMap | the Order button, sign in @primary
```

## A safe submit with exhaustMap

```typescript
// src/app/checkout/checkout.ts (inside the class)
private readonly orderClicks = new Subject<void>();

constructor() {
  this.orderClicks
    .pipe(
      exhaustMap(() => this.api.order(this.drinkId(), this.customer())),   // ①
      takeUntilDestroyed(),                                               // ②
    )
    .subscribe((order) => this.placed.set(order));
}
```

① While an order request is running, further clicks are ignored, so a double-click places one order.
② Stop listening when the component is removed (lesson 15.5).

The button calls `this.orderClicks.next()`. Attach `catchError` inside the inner `this.api.order(...)`
call (lesson 15.5) so one failed submission does not stop the button from working on the next click.

**Never use `switchMap` for writes or mutations (`POST`, `PUT`, `DELETE`).** Cancelling the client
subscription stops listening for the response, not necessarily what the server already processed, which
can leave partial or duplicate writes. Use `exhaustMap` (ignore new clicks while saving) or `concatMap`
(queue writes in order) instead.

> **You might think:** `mergeMap` is the safe default, because it never drops anything.
>
> **Actually:** for searches it lets an old, slow answer arrive last and overwrite the right one, as
> shown in the table above. Choose by the policy you need: `switchMap` for reading the latest data,
> `exhaustMap` or `concatMap` for writes.

## Common mistakes

- **Old search results flash after new ones.** The chain uses `mergeMap`. Use `switchMap`.
- **A double-click places two orders.** The click starts a request each time. Use `exhaustMap`, and
  disable the button while sending.
- **Using `switchMap` for a `POST`, `PUT` or `DELETE`.** Cancelling a write leaves server state
  uncertain. Use `exhaustMap` or `concatMap`.
- **`subscribe` inside `subscribe`.** A request started inside another subscription cannot be cancelled
  or ordered. Use a mapping operator instead.

## Recap

- Mapping operators turn each value into an inner Observable, such as a request.
- `switchMap` keeps only the newest, `mergeMap` runs all, `concatMap` queues, `exhaustMap` ignores while busy.
- Searches and "load the selected item" use `switchMap`; submit buttons use `exhaustMap`.
- Never nest `subscribe` calls; map instead.

**You can now coordinate requests.** Next, lesson 15.4 combines several streams into one.
