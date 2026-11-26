---
slug: combining-observables
title: "Combining and sharing observables"
topic: rxjs
kind: task
summary: "Join several streams with combineLatest, forkJoin, zip and withLatestFrom, and share one request between subscribers with shareReplay."
goal: "Combine streams with the right combination function, and make several subscribers share one request with shareReplay."
requires: [higher-order-operators]
aliases: [combination-operators, share-replay]
api: ["combineLatest", "forkJoin", "shareReplay"]
tags: [rxjs, operators]
related: [higher-order-operators, rxjs-interop]
---
## Why you need it

> **Key idea:** when a result depends on **several** streams, choose **when** the combined value should appear.

The drink page needs the chosen size and the chosen milk to show a price. The home page needs the menu
and the opening hours before it can draw anything. Both join streams, but at different moments: the
price changes **every time** either choice changes, while the home page waits until **both** requests
have **finished**. RxJS has a function for each case.

## Try it

```typescript
// src/app/drink/drink-options.ts (inside the class)
private readonly sizes = new Subject<'S' | 'L'>();
private readonly milks = new Subject<string>();

protected readonly label$ = combineLatest([this.sizes, this.milks]).pipe(   // ①
  map(([size, milk]) => `${size} with ${milk}`),                            // ②
);
```

① `combineLatest` takes an array of Observables. Import it from `rxjs`.
② It sends an array with the **latest** value of each, in the same order.

**Result:** in a test, choosing size *S*, then milk *oat*, then size *L* produced *S+oat* and then
*L+oat*. Nothing came out after the first choice alone: `combineLatest` waits until **every** stream
has sent at least one value.

## Four ways to combine

> **Key idea:** **combineLatest** on every change, **forkJoin** once at the end, **zip** in pairs, **withLatestFrom** only when the main stream fires.

| Function | Sends | Test result | Good for |
|---|---|---|---|
| `combineLatest([a, b])` | the latest of each, whenever any of them changes | `S+oat`, `L+oat` | filters, form choices |
| `forkJoin([a, b])` | the last value of each, once, when **all have completed** | `["menu","hours"]` | several requests at once |
| `zip([a, b])` | the 1st with the 1st, the 2nd with the 2nd… | `[1,"a"]`, `[2,"b"]` | pairing matching items |
| `a.pipe(withLatestFrom(b))` | when `a` sends, with the latest of `b` | `[2]` | a click that needs the current state |

```typescript
// src/app/home/home.ts (inside the class)
constructor() {
  forkJoin([this.api.menu(), this.api.hours()])     // ①
    .pipe(takeUntilDestroyed())
    .subscribe(([menu, hours]) => {
      this.menu.set(menu);
      this.hours.set(hours);
    });
}
```

① Both requests start at once. The callback runs once, after the slower one has answered.

> **You might think:** `forkJoin` works with any Observable.
>
> **Actually:** it waits for every input to **complete**. An HTTP request completes after its response,
> so it fits. A `Subject` or an `interval` never completes, so `forkJoin` would never send anything.

In the `withLatestFrom` test, the first click came before the cart had any value, so it was dropped:
only the second click came through, with the cart size 2. `zip` stopped after two pairs, because the
second stream had only two values.

## Sharing one request

> **Key idea:** every `subscribe` runs the producer **again**; `shareReplay` lets subscribers **share** one run.

An Observable from `http.get()` sends a new request for each subscriber. If the header and the menu page
both subscribe to `menu$`, the server gets two identical requests.

```typescript
// src/app/menu/menu-store.ts
@Service()
export class MenuStore {
  private readonly http = inject(HttpClient);

  readonly menu$ = this.http.get<Drink[]>('/api/drinks').pipe(
    shareReplay(1),      // ①
  );
}
```

① The first subscriber starts the request. Later subscribers get the same response, replayed from
memory: `1` means "keep the last value".

**Result:** in a test, an Observable with `shareReplay(1)` and two subscribers ran its producer
**once**. Without it, the producer runs once per subscriber.

Because the service is created once for the app, every component gets the cached menu. To load fresh
data, the component must ask for a new request, for example through a method that returns a new
Observable.

## Common mistakes

- **`forkJoin` never sends anything.** One of its inputs never completes. Use `combineLatest`, or end
  that stream with `take(1)`.
- **`combineLatest` sends nothing at first.** One stream has not sent a value yet. Give it a starting
  value with `startWith(...)`.
- **The same request is sent twice.** Two places subscribe to it. Share it with `shareReplay(1)`, or
  read it once into a signal (lesson 15.6).

## Recap

- `combineLatest` sends the latest of each stream whenever one changes, after all have sent once.
- `forkJoin` sends once, when all its inputs have completed: ideal for parallel requests.
- `zip` pairs values by position; `withLatestFrom` adds the latest state to each value of the main stream.
- `shareReplay(1)` makes subscribers share one run of the producer and replays the last value.

**You can now join and share streams.** Next, lesson 15.5 cleans up subscriptions and handles errors.
