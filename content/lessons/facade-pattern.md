---
slug: facade-pattern
title: "The facade pattern"
topic: state-management
kind: concept
summary: "Put one service in front of a feature's state and HTTP calls, make changes feel instant with optimistic updates, and avoid the leaks that make a facade useless."
goal: "Build a facade with private state, read-only signals and intent methods, add an optimistic delete, and spot a leaky facade."
requires: [application-state]
aliases: [pitfall-leaky-facade, optimistic-update]
api: []
tags: [state, architecture, patterns]
related: [state-services, smart-and-presentational, ngrx-signal-store]
---
## Why you need it

> **Key idea:** a facade is a feature's **front door**: components say **what** they want, not **how** it is done.

The order history page calls `HttpClient`, keeps a loading flag, handles errors and updates its list.
The dashboard widget does the same, with slightly different code. When the API renames a field, both
break. A facade moves all of that into one service. Components read its signals and call methods such
as `load()` or `cancel(id)`, and know nothing about URLs or responses.

> **Facade:** a simple interface in front of a more complicated part of the system. The name is from
> the "Design Patterns" book; a facade is the front of a building.

## The shape of a facade

> **Key idea:** **private** state, **read-only** signals, **intent** methods, and HTTP **behind** it.

```flow
page: Page | reads signals, calls intents @blue
facade: OrdersFacade | state and rules @primary
api: OrdersApi | HTTP only @amber
page -> facade: load(), cancel(id)
facade -> api: requests
```

```typescript
// src/app/orders/orders-facade.ts
interface OrdersState { orders: Order[]; loading: boolean; error: string | null }

@Service()
export class OrdersFacade {
  private readonly api = inject(OrdersApi);                      // ①
  private readonly state = signal<OrdersState>({ orders: [], loading: false, error: null });

  readonly orders = computed(() => this.state().orders);         // ②
  readonly loading = computed(() => this.state().loading);
  readonly error = computed(() => this.state().error);

  load(): void {                                                 // ③
    this.patch({ loading: true, error: null });
    this.api.list().subscribe({
      next: (orders) => this.patch({ orders, loading: false }),
      error: () => this.patch({ loading: false, error: 'Could not load your orders.' }),
    });
  }

  private patch(changes: Partial<OrdersState>): void {
    this.state.update((s) => ({ ...s, ...changes }));
  }
}
```

① `OrdersApi` is a thin data service (lesson 14.1): it knows URLs and nothing else.
② Components read `computed` signals, which cannot be changed from outside.
③ Methods are named after what the user wants, not after HTTP verbs.

The page now has no `HttpClient`, no `subscribe` and no error handling. It calls `orders.load()` once
and reads `orders.orders()`. Because the facade is created once for the app, the dashboard widget reads
the same list. Note that overlapping `load()` calls can race if a second call starts before the first
finishes — for requests that can overlap, reach for `httpResource` or `switchMap` with `rxMethod`
(lesson 16.4). A facade can also sit in front of an NgRx SignalStore (lesson 16.4) or NgRx Store
(lesson 16.5), hiding the library behind the same front door.

## Optimistic updates

> **Key idea:** change the screen **at once**, send the request, and **undo** only if it fails.

When the customer cancels an order, waiting for the server makes the click feel slow. An
**optimistic update** assumes success. The facade owns both the state and the request, so it can
change one and undo it.

```sequence
@steps
actor user: Customer
actor facade: Facade | owns the state @primary
actor api: Server @amber
user -> facade: cancel(id)
= The customer clicks Cancel.
note facade: the order disappears at once @green
= The screen changes before any answer.
facade -> api: DELETE /api/orders/id
= The request is sent in the background.
api --> facade: error 500
= Rarely, the server refuses.
note facade: the order is put back, with a message @red
= The facade undoes its change.
```

```typescript
// src/app/orders/orders-facade.ts (inside the class)
cancel(id: number): void {
  const orders = this.state().orders;
  const index = orders.findIndex((o) => o.id === id);
  if (index === -1) return;
  const removed = orders[index];                                          // ①
  this.patch({ orders: orders.filter((o) => o.id !== id), error: null });
  this.api.cancel(id).subscribe({
    error: () =>
      this.state.update((s) => ({                                         // ②
        ...s,
        orders: [...s.orders.slice(0, index), removed, ...s.orders.slice(index)],
        error: 'Could not cancel the order.',
      })),
  });
}
```

① Keep only the removed order and its original index, not a snapshot of the whole array.
② On failure, insert only that order back into the current list. Restoring a whole-array snapshot would
race if the customer cancelled a second order while the first request was still in flight.

Use optimistic updates for actions that usually succeed and are easy to undo, such as removing or
renaming. Do not use them for payments, where the screen must not claim success before the server does.

## A leaky facade

> **Key idea:** a facade helps only while it **hides** things; each leak gives the details back to the components.

| Leak or smell | Problem | Fix |
|---|---|---|
| `readonly orders = signal([])` (public, writable) | any component can call `set` | keep it private; expose `computed` or `asReadonly()` |
| `getOrders()`, `postOrder()` | the names reveal HTTP | intent names: `load()`, `place()` |
| returning the raw `Observable` of a request | components subscribe and map again | update state inside; expose signals |
| one "god facade" for the whole app | over-broad scope: a huge class everyone depends on | one facade per feature |

A quick test: read a component that uses the facade. If it mentions URLs, response shapes, `subscribe`
or `set`, something leaked.

## Common mistakes

- **Two pages show different order lists.** One of them has the facade in its `providers` and got a
  second instance. Remove that entry.
- **The undo fails to update or restores stale items.** Mutating the array in place (`splice`) keeps the
  same reference, and restoring a whole-list snapshot can overwrite other concurrent changes. Build new
  arrays and restore only the failed item.
- **Components still import `OrdersApi`.** They bypass the facade "just once". Add a method to the
  facade instead.

## Recap

- A facade hides a feature's state and HTTP behind read-only signals and intent methods.
- Keep HTTP in a thin API service and state in the facade.
- An optimistic update changes the screen first and undoes it on failure.
- Public writable signals, HTTP-named methods and raw Observables are leaks.

**You can now give a feature a front door.** Next, lesson 16.3 adds two signal tools for state.
