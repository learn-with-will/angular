---
slug: ngrx-signal-store
title: "NgRx SignalStore"
topic: state-management
kind: task
summary: "Build a store with signalStore: withState, withComputed and withMethods with patchState, plus rxMethod and tapResponse for async work."
goal: "Write a menu store with SignalStore, load data into it with rxMethod, and provide it per component or for the whole app."
requires: [advanced-signals]
aliases: [signal-store-basics, rx-method]
api: ["signalStore()", "patchState()", "rxMethod()"]
tags: [state, ngrx, signals]
related: [facade-pattern, ngrx-store, application-state]
---
## Why you need it

> **Key idea:** SignalStore gives every store the **same shape**: state, computed values, methods.

The facade in lesson 16.2 works well, but every developer writes it a little differently: one uses a
single state signal, another uses five; one names the helper `patch`, another `setState`. In a big
team, the differences add up. **NgRx SignalStore** is a small library that builds stores from standard
pieces, so every store in the app reads the same way.

> **NgRx:** a family of state libraries for Angular. `@ngrx/signals` contains SignalStore.

Install it in your project:

```bash
# in the project folder
npm install @ngrx/signals @ngrx/operators
```

## Try it

```typescript
// src/app/menu/menu-store.ts
import { computed } from '@angular/core';
import { patchState, signalStore, withComputed, withMethods, withState } from '@ngrx/signals';

export const MenuStore = signalStore(
  withState({ drinks: [] as Drink[], query: '' }),               // ①
  withComputed(({ drinks }) => ({                                // ②
    count: computed(() => drinks().length),
  })),
  withMethods((store) => ({                                      // ③
    setQuery(query: string): void {
      patchState(store, { query });
    },
  })),
);
```

① `withState` declares the state. Each property becomes a read-only signal: `store.drinks()`,
`store.query()`.
② `withComputed` adds derived signals. It receives the state signals.
③ `withMethods` adds the only ways to change state. `patchState` merges the given properties into the
state.

`signalStore` returns a class. Provide and inject it like a service:

```typescript
// src/app/menu/menu-page.ts (partial)
@Component({
  selector: 'app-menu-page',
  providers: [MenuStore],
  template: `…`,
})
export class MenuPage {
  protected readonly store = inject(MenuStore);
}
```

**Result:** the template reads `store.count()` and calls `store.setQuery('lat')`. From outside, there is
no way to set the state directly.

## Loading data with rxMethod

> **Key idea:** `rxMethod` turns an **RxJS chain** into a **method** you can call with a value.

First add `loading: false` and `error: null as string | null` to `withState`, and add `inject` to your
`@angular/core` import. Then:

```typescript
// src/app/menu/menu-store.ts (inside withMethods)
import { pipe, tap, switchMap } from 'rxjs';
import { rxMethod } from '@ngrx/signals/rxjs-interop';
import { tapResponse } from '@ngrx/operators';

withMethods((store, api = inject(DrinkApi)) => ({                    // ①
  load: rxMethod<string>(                                            // ②
    pipe(
      tap(() => patchState(store, { loading: true, error: null })),
      switchMap((q) =>
        api.search(q).pipe(
          tapResponse({                                              // ③
            next: (drinks) => patchState(store, { drinks, loading: false }),
            error: () => patchState(store, { loading: false, error: 'Could not load' }),
          }),
        ),
      ),
    ),
  ),
})),
```

① Default parameters are a place to `inject` services.
② `rxMethod<string>` creates a method that takes a string and sends it through the standalone RxJS
`pipe(...)` chain.
③ `tapResponse` handles success and error, and keeps the chain alive after an error.

**Result:** `store.load('a')` loads matching drinks. If a request fails, `error` is set, and the next
`store.load('a')` still works because `tapResponse` kept the outer stream alive.

`rxMethod` also accepts a signal: `store.load(this.query)` runs the chain each time the signal changes
and unsubscribes when the store is destroyed. If a `providedIn: 'root'` store receives a component's
signal via `rxMethod`, pass `{ injector: this.injector }` as the second argument so the subscription
cleans up when the component is destroyed.

## Scope

> **Key idea:** the same store is **per component** in `providers`, or **app-wide** with `providedIn: 'root'`.

```typescript
// One store for the whole app
export const SessionStore = signalStore(
  { providedIn: 'root' },
  withState({ name: null as string | null }),
);
```

When two widgets each list `MenuStore` in their `providers`, each gets its own isolated state, separate
from any instance provided on the page. You can also add `withHooks({ onInit(store) { ... }, onDestroy(store) { ... } })`
to run setup or cleanup tied to the store's lifetime.

> **You might think:** `patchState(store, (s) => { s.drinks.push(x); return s; })` adds a drink.
>
> **Actually:** it throws no error, yet the view does not update: the `drinks` array kept the same
> reference, so the `drinks` signal did not change. Return a new array instead:
> `(s) => ({ drinks: [...s.drinks, x] })`.

## Common mistakes

- **`store.drinks.set(...)` does not exist.** State signals are read-only. Add a method that calls
  `patchState`.
- **A load fails once and never works again.** The error reached the outer chain. Use `tapResponse`
  inside `switchMap`, or `catchError` there.
- **Two widgets share a filter.** The store is `providedIn: 'root'`. Provide it in the component.
- **The view does not update.** The updater changed the state in place. Return a new object or array.

## Recap

- `signalStore(withState, withComputed, withMethods)` builds a store class with a standard shape.
- State properties are read-only signals; `patchState` is the way to change them.
- `rxMethod` wraps an RxJS chain in a method; `tapResponse` keeps it alive after errors.
- Provide the store in a component for local state, or use `providedIn: 'root'`.

**You can now build a standard store.** Next, lesson 16.5 covers NgRx Store and the Redux pattern.
