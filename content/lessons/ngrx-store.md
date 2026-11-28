---
slug: ngrx-store
title: "NgRx Store and the Redux pattern"
topic: state-management
kind: concept
summary: "How the Redux pattern works in NgRx Store: actions describe events, reducers make new state, selectors read it as signals, and effects handle side effects."
goal: "Explain the Redux flow, define actions with createActionGroup and state with createFeature, read selectors as signals, and write a functional effect."
requires: [ngrx-signal-store]
aliases: [store-redux-flow, store-setup, action-groups, reducer-feature, selectors-signals, store-effects]
api: ["createActionGroup()", "createFeature()", "createEffect()"]
tags: [state, ngrx, redux]
related: [ngrx-signal-store, application-state]
---
## Why you need it

> **Key idea:** in the Redux pattern, nothing changes state directly; code **announces events**, and one place **decides** the new state.

A large café chain's app has a cart that ten teams touch. When the cart is suddenly empty, the question
is: **what happened?** With services, any method may have emptied it. With **NgRx Store**, every change
starts as an **action**, an object such as `[Cart] Checkout Succeeded`, and with `@ngrx/store-devtools`
installed, the Redux DevTools browser extension lists every action in order, with the state before
and after.

> **Redux pattern:** state is kept in one store; it changes only when an action is dispatched; a pure
> function, the reducer, computes the new state from the old state and the action.

## The flow

```sequence
@steps
actor ui: Component
actor store: Store @primary
actor fx: Effect @amber
ui -> store: dispatch(checkoutStarted())
= The component announces what happened.
store -> fx: the effect sees the action
= Effects listen for actions that need side effects, such as HTTP.
fx --> store: dispatch(checkoutSucceeded({ orderId }))
= When the request answers, the effect dispatches a new action.
note store: the reducer makes the new state @green
= Reducers turn each action into new state; selectors pass it to the view.
```

| Part | Job |
|---|---|
| action | describes an event: `[Cart] Add Drink` with a drink |
| reducer | pure function: old state + action → new state |
| selector | reads a piece of state |
| effect | runs side effects for actions and dispatches new actions |

## Actions and the feature

```typescript
// src/app/cart/cart-state.ts
export const CartActions = createActionGroup({
  source: 'Cart',                                          // ①
  events: {
    'Add Drink': props<{ drink: Drink }>(),                // ②
    'Checkout Started': emptyProps(),
    'Checkout Succeeded': props<{ orderId: string }>(),
    'Checkout Failed': emptyProps(),
  },
});

export const cartFeature = createFeature({
  name: 'cart',
  reducer: createReducer(
    { items: [] as Drink[], orderId: null as string | null, error: null as string | null },
    on(CartActions.addDrink, (state, { drink }) => ({ ...state, items: [...state.items, drink] })),
    on(CartActions.checkoutSucceeded, (state, { orderId }) => ({ ...state, items: [], orderId, error: null })),
    on(CartActions.checkoutFailed, (state) => ({ ...state, error: 'Checkout failed.' })),
  ),
});
```

① The source becomes the prefix of each action type.
② Each event becomes a function in camelCase: `CartActions.addDrink({ drink })`. Its type is
`[Cart] Add Drink`.

`createFeature` also generates selectors (`selectCartState`, `selectItems`, `selectOrderId` and
`selectError`): one for the whole feature and one per property. For derived values, add
`extraSelectors` to `createFeature` or combine selectors with `createSelector`. All of the action,
reducer and feature functions above come from `@ngrx/store`. Install both packages with
`npm install @ngrx/store @ngrx/effects`.

## Reading and dispatching

```typescript
// src/app/cart/cart-panel.ts (inside the class)
private readonly store = inject(Store);
protected readonly items = this.store.selectSignal(cartFeature.selectItems);   // ①

protected add(drink: Drink): void {
  this.store.dispatch(CartActions.addDrink({ drink }));                       // ②
}
```

① `selectSignal` reads a selector as a signal.
② Components only dispatch actions. The reducer decides what changes.

## Effects

```typescript
// src/app/cart/cart-effects.ts
import { inject } from '@angular/core';
import { Actions, createEffect, ofType } from '@ngrx/effects';
import { catchError, exhaustMap, map, of } from 'rxjs';

export const checkout = createEffect(
  (actions = inject(Actions), api = inject(OrderApi)) =>
    actions.pipe(
      ofType(CartActions.checkoutStarted),                           // ①
      exhaustMap(() =>
        api.place().pipe(
          map(({ orderId }) => CartActions.checkoutSucceeded({ orderId })),   // ②
          catchError(() => of(CartActions.checkoutFailed())),
        ),
      ),
    ),
  { functional: true },
);
```

① React only to this action (`Actions`, `createEffect`, and `ofType` come from `@ngrx/effects`;
`exhaustMap`, `map`, `catchError`, and `of` come from `rxjs`).
② The effect returns new actions, which the reducer handles. Errors are caught inside, so the effect
keeps working (lesson 15.5).

Register everything in `app.config.ts` (`provideStore` and `provideState` from `@ngrx/store`;
`provideEffects` from `@ngrx/effects`):

```typescript
// src/app/app.config.ts (in providers)
provideStore(),
provideState(cartFeature),
provideEffects({ checkout }),
```

To inspect every action and state diff in Redux DevTools during development, install
`@ngrx/store-devtools` and add `provideStoreDevtools()` to your providers.

**Result:** dispatching `addDrink` twice puts two drinks in the cart. Dispatching `checkoutStarted`
runs the `checkout` effect, which calls the API and dispatches `checkoutSucceeded` so the cart empties
and stores the new `orderId`.

> **You might think:** a reducer can just change the state it receives.
>
> **Actually:** in development NgRx freezes the state, so a reducer that mutates the array in place
> throws *TypeError: Cannot assign to read only property 'length'*. Always return new objects.

## When to choose it

NgRx Store costs an action, a reducer case and often an effect for each change. It pays off in large
apps where many teams share state and want a record of why it changed. For one feature, SignalStore or
a facade does the same job with less code (lesson 16.1).

## Common mistakes

- **TypeError: Cannot assign to read only property.** A reducer changes state in place. Return a new
  object.
- **An effect stops working after one error.** `catchError` sits on the outer stream. Put it inside.
- **A component calls `HttpClient` and then dispatches the result.** Side effects belong in effects;
  dispatch an action and let the effect call the API.

## Recap

- Actions describe events; reducers turn them into new state; selectors read it; effects run side effects.
- `createActionGroup` defines actions; `createFeature` defines a reducer and its selectors.
- `store.selectSignal(selector)` reads state as a signal; `store.dispatch(action)` sends events.
- State is frozen in development, so reducers must return new objects.

**You have finished state management.** Next, chapter 17 looks at change detection and performance.
