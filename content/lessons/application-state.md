---
slug: application-state
title: "Application state"
topic: state-management
kind: concept
summary: "The kinds of state in an app, where each kind should live, how the place you provide a store decides its lifetime, and the common state mistakes."
goal: "Sort state into local, shared and server state, choose the smallest tool that fits, and pick the right scope for a store."
requires: [state-services, rxjs-interop]
aliases: [why-state-management, choosing-state-tool, store-scope, pitfall-state-mistakes]
api: []
tags: [state, architecture]
related: [state-services, facade-pattern, ngrx-signal-store]
---
## Why you need it

> **Key idea:** every piece of state needs **one owner**; the question is **how far** it must be shared.

The café app remembers many things: whether the size menu is open, what is in the cart, who is signed
in, the menu that came from the server, and the search term in the address bar. If each component kept
its own copy of the cart, the badge in the header would show 2 drinks while the checkout page showed 3.
State management means giving each piece of state one owner, and one way to change it.

> **State management:** deciding where each piece of state lives, who may change it, and how others
> read it.

## Kinds of state

> **Key idea:** **who reads it** and **where it comes from** decide where state belongs.

| Kind | Example | Usually lives in |
|---|---|---|
| Local UI state | the size menu is open | a signal in the component |
| Shared client state | the cart, the signed-in customer | a state service or a store |
| Server state | the menu, order history | a service that loads it, often with `httpResource` |
| URL state | the search term, the page number | the route (lesson 12.2) |

Server state is special: the server owns it, and the app holds only a copy. That copy can be out of
date, so it needs loading and error states, and sometimes a reload.

URL state belongs in the address bar so a link or a page refresh restores it. Copying it into a service
as well creates two owners that can disagree.

## The ladder of tools

> **Key idea:** start on the **lowest** rung, and climb only when a **real** problem appears.

```tree
Who needs this state?
  One component
    [local] signal() and computed() in the component @green
  Several components on one screen
    [scoped] a service or SignalStore in the component's providers @blue
  Many features across the app
    [root] a root state service or SignalStore @amber
  A large team that needs a log of every change
    [global] NgRx Store with actions and effects @primary
```

Each rung adds structure and code. A state service from lesson 11.5 solves most sharing problems with
no library: private writable signals, public read-only signals, and methods.

| Tool | What it adds | Lesson |
|---|---|---|
| state service | one owner, read-only signals, methods | 11.5 |
| facade | a front door that also hides HTTP | 16.2 |
| NgRx SignalStore | a standard shape for stores, plus helpers for async work | 16.4 |
| NgRx Store | actions, reducers and effects, with a history in DevTools | 16.5 |

> **You might think:** a serious app must use a store library.
>
> **Actually:** the libraries add structure, conventions, and tooling (such as Redux DevTools action logs), rather than new Angular reactivity primitives. Choose one when a team needs the same
> structure everywhere, or a history of why state changed. Many apps never need more than services.

## Where a store lives

> **Key idea:** **where you provide** a store decides **how many** there are and **how long** they live.

The same store class can be one for the whole app or one per component. Only the provider decides
(lesson 11.3):

| Provided in | Instances | Destroyed when |
|---|---|---|
| root (`@Service()`, or `providedIn: 'root'`) | one for the app | never |
| a route's `providers` | one for the route and its child pages | never by default; when leaving the route if `withAutoCleanupInjectors()` is enabled on the router (lesson 21.3) |
| a component's `providers` | one per component instance | the component is removed |

```typescript
// src/app/menu/menu-filter.ts (partial)
@Component({
  selector: 'app-menu-filter',
  providers: [FilterStore],         // ①
  template: `…`,
})
export class MenuFilter {
  protected readonly filter = inject(FilterStore);
}
```

① Each `<app-menu-filter>` gets its own `FilterStore`, and it is destroyed with the component.

When two widgets each list the store in their `providers`, each keeps its own state, separate from
any store provided on the page. Child components of a widget still inject that widget's instance,
because injectors look upwards.

## Common mistakes

- **Typing in one filter changes the other.** A store that should be per-widget is provided in root.
  Provide it in the component.
- **The cart is empty on one page but full on another.** A shared store was also listed in a
  component's `providers`, creating a second copy. Remove that entry.
- **A dropdown's open flag lives in a global store.** Local state was lifted too high, so unrelated
  code depends on it. Keep it in the component.
- **The view does not update after a change.** An object or array inside the state was changed in
  place. Build a new one (lesson 6.2).
- **The search term is in a service and in the URL.** Two owners disagree after a refresh. Read it from
  the route.

## Recap

- Local, shared, server and URL state each have a natural home.
- Use the smallest tool that works, and climb the ladder only for a real problem.
- The provider decides a store's scope: root, a route, or one component.
- Give each piece of state one owner, and change it only through that owner.

**You now know where state belongs.** Next, lesson 16.2 puts a facade in front of state and HTTP.
