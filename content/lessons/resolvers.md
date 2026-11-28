---
slug: resolvers
title: "Resolvers and the navigation lifecycle"
topic: routing
kind: concept
summary: "The steps of a navigation in order, and resolvers that get a page's data before the page opens, including what to do when that fails."
goal: "Name the steps of a navigation, write a resolver that passes data to the page as an input, and handle a missing or failing resolver."
requires: [route-guards]
aliases: [navigation-lifecycle, pitfall-resolver-errors]
api: ["ResolveFn", "RedirectCommand"]
tags: [routing, resolvers, navigation]
related: [route-guards, http-client]
---
## Why you need it

> **Key idea:** a navigation is a **sequence of steps**, and each step has its own job.

A customer opens `/drinks/99`, but there is no drink 99. Without a plan, the drink page opens, finds
nothing and shows an empty heading. Better: decide *before* the page opens. To know where that
decision belongs, you need the steps the router goes through.

## The steps of a navigation

> **Key idea:** match, check guards, resolve data, **then** show the page.

When navigating to `/drinks/1`, the router emits events in this order:

```text
NavigationStart → RoutesRecognized → GuardsCheckStart → … → GuardsCheckEnd
→ ResolveStart → ResolveEnd → … → NavigationEnd
```

```flow
match: Match | find the route (canMatch) @blue
guards: Guards | canDeactivate, canActivate @amber
resolve: Resolve | load the page's data @primary
show: Show | create the component @green
match -> guards
guards -> resolve
resolve -> show
```

A guard that says no stops everything after it. Permission checks belong in guards, loading data
that the page cannot work without belongs in resolvers, and `ngOnInit` runs only after all of that.

> **Resolver:** a function attached to a route that the router runs after the guards. The router
> waits for its result and passes it to the page.

## Try it

```typescript
// src/app/drink-resolver.ts
import { inject } from '@angular/core';
import { RedirectCommand, ResolveFn, Router } from '@angular/router';
import { Drink } from './drink';
import { Drinks } from './drinks';

export const drinkResolver: ResolveFn<Drink> = (route) => {
  const drink = inject(Drinks).find(Number(route.paramMap.get('id')));
  return drink ?? new RedirectCommand(inject(Router).parseUrl('/not-found'));   // ①
};
```

① When the drink exists, return it. When it does not, return a `RedirectCommand`, which tells the
router to go to `/not-found` instead. A resolver can also return a `Promise` (or an `Observable` in
chapter 15), and the router waits for it before opening the page.

```typescript
// src/app/app.routes.ts (the drink route)
{ path: 'drinks/:id', component: DrinkDetail, resolve: { drink: drinkResolver } },
```

With `withComponentInputBinding()`, the result arrives as an input named after the key, `drink`:

```typescript
// src/app/drink-detail/drink-detail.ts (inside the class)
readonly drink = input.required<Drink>();
```

**Result:** `/drinks/1` opens with *Espresso* already there, no empty heading. `/drinks/99` ends on
*Page not found* at `/not-found`; the drink page never opened.

## When a resolver fails

> **Key idea:** an **error** in a resolver **cancels** the navigation.

Data often comes from a server (chapter 14), and servers fail. When a resolver throws an error such
as *Menu server is down*, the router emits `NavigationError`, reverts the address to `/`, and leaves
the menu on screen with only a console error. To the customer, the click did nothing.

| Problem | Better outcome |
|---|---|
| the thing does not exist | `RedirectCommand` to a not-found page |
| the user may not see it | a guard, before the resolver runs |
| the server is down | catch the error and redirect to an error page, or let the page load and show the error itself |

> **You might think:** a resolver always makes a page feel faster.
>
> **Actually:** the old page stays on screen while the resolver waits, so a slow request makes the
> link feel dead. For data that may be slow, it is often better to open the page at once and show a
> loading state there (chapter 14).

## Common mistakes

- **Clicking a drink link does nothing, and the console shows an error.** The resolver failed and the
  router cancelled the navigation. Handle the failure and return a `RedirectCommand`.
- **The page receives `undefined` instead of the drink.** The input's name does not match the
  resolve key, or `withComponentInputBinding()` is missing. Use the same name in both places.

## Recap

- A navigation runs: match, guards, resolvers, then the page is created.
- A resolver loads data the page needs; its result arrives as an input named after its key.
- Return a `RedirectCommand` for data that does not exist.
- An error in a resolver cancels the navigation; handle it, or load in the page instead.

**You have finished chapter 12.** Next, chapter 13 collects what customers type, with forms.
