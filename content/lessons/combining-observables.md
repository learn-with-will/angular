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

**Result:** choosing size *S*, then milk *oat*, then size *L* produces `"S with oat"` and then
`"L with oat"`. Nothing comes out after the first choice alone: `combineLatest` waits until **every**
stream has sent at least one value.

## Four ways to combine

> **Key idea:** **combineLatest** on every change, **forkJoin** once at the end, **zip** in pairs, **withLatestFrom** only when the main stream fires.

| Function | Sends | Example output | Good for |
|---|---|---|---|
| `combineLatest([a, b])` | the latest of each, whenever any of them changes | `"S with oat"`, `"L with oat"` | filters, form choices |
| `forkJoin([a, b])` | the last value of each, once, when **all have completed** | `["menu", "hours"]` | several requests at once |
| `zip([a, b])` | the 1st with the 1st, the 2nd with the 2nd… | `[1, "a"]`, `[2, "b"]` | pairing matching items |
| `a.pipe(withLatestFrom(b))` | when `a` sends, a tuple `[aValue, latestB]` | `["click", 2]` | a click that needs the current state |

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

① Both requests start at once. The callback runs once, after the slower one has answered. `forkJoin`
also accepts an object — `forkJoin({ menu: this.api.menu(), hours: this.api.hours() })` — which emits
`{ menu, hours }` instead of a tuple. If any input fails, the whole `forkJoin` errors unless you catch
the error on that inner request (lesson 15.5).

> **You might think:** `forkJoin` works with any Observable.
>
> **Actually:** it waits for every input to **complete**. An HTTP request completes after its response,
> so it fits. A `Subject` or an `interval` never completes, so `forkJoin` would never send anything.

For the remaining examples in the table: `zip([of(1, 2, 3), of('a', 'b')])` stops after `[1, "a"]` and
`[2, "b"]` because the second stream has only two values. With `clicks$.pipe(withLatestFrom(cartCount$))`,
a `'click'` sent before `cartCount$` has emitted is dropped; once `cartCount$` emits `2`, the next
`'click'` emits the 2-element tuple `["click", 2]`.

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

**Result:** with `shareReplay(1)`, two subscribers run the HTTP request only **once**. Without it, the
request runs once per subscriber.

Watch out for two `shareReplay(1)` caveats:
- **Endless streams can leak:** plain `shareReplay(1)` keeps the source subscribed even after every
  subscriber leaves. For endless streams (such as timers or WebSockets), pass
  `shareReplay({ bufferSize: 1, refCount: true })` so it unsubscribes when no subscribers remain.
- **Errors are cached forever:** if the HTTP request fails, `shareReplay(1)` replays that same error to
  every future subscriber until you create a fresh Observable.

Because the service is created once for the app, every component gets the cached menu. To load fresh
data, the component must ask for a new request, for example through a method that returns a new
Observable.

## Common mistakes

- **`forkJoin` never sends anything.** One of its inputs never completes. Use `combineLatest`, or end
  that stream with `take(1)`.
- **`combineLatest` sends nothing at first.** One stream has not sent a value yet. Give it a starting
  value with `startWith(...)` (imported from `rxjs`).
- **The same request is sent twice.** Two places subscribe to it. Share it with `shareReplay(1)`, or
  read it once into a signal (lesson 15.6).

## Recap

- `combineLatest` sends the latest of each stream whenever one changes, after all have sent once.
- `forkJoin` sends once, when all its inputs have completed: ideal for parallel requests.
- `zip` pairs values by position; `withLatestFrom` adds the latest state to each value of the main stream.
- `shareReplay(1)` makes subscribers share one run of the producer and replays the last value.

**You can now join and share streams.** Next, lesson 15.5 cleans up subscriptions and handles errors.
