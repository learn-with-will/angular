---
slug: route-parameters
title: "Route parameters and query parameters"
topic: routing
kind: task
summary: "Put a drink's id in the address with :id, read it as a component input, and keep optional settings such as sorting in query parameters."
goal: "Define a route with a parameter, read route and query parameters as inputs, and avoid the stale snapshot trap."
requires: [routes]
aliases: [route-params, activated-route, query-params, component-input-binding, pitfall-stale-param-snapshot]
api: ["withComponentInputBinding()", "ActivatedRoute"]
tags: [routing, parameters]
related: [routes, resolvers]
---
## Why you need it

> **Key idea:** one route **pattern** serves **every** drink: `/drinks/1`, `/drinks/2`, …

Each drink needs its own page with its description and price. Writing one route per drink would mean
changing the routes whenever the menu changes. Instead, a route can have a **parameter**: a part of
the address that changes, which the page reads to know which drink to show.

> **Route parameter:** a variable part of a route's path, written with a colon: `drinks/:id`.

> **Query parameter:** an optional setting after `?` in the address, such as `?sort=price`.

## Try it

**Step 1. Add the route.**

```typescript
// src/app/app.routes.ts (in the routes list, before '**')
{ path: 'drinks/:id', component: DrinkDetail },
```

**Step 2. Let the router fill inputs.** In `app.config.ts`, add `withComponentInputBinding()` to the
router:

```typescript
// src/app/app.config.ts (the router provider)
provideRouter(routes, withComponentInputBinding()),
```

Import `withComponentInputBinding` from `@angular/router`.

**Step 3. Read the id as an input.**

```typescript
// src/app/drink-detail/drink-detail.ts
import { Component, computed, inject, input } from '@angular/core';
import { Drinks } from '../drinks';

@Component({
  selector: 'app-drink-detail',
  template: `<h2>{{ drink()?.name }}</h2> <p>Price: {{ drink()?.price }}</p>`,
})
export class DrinkDetail {
  readonly id = input.required<string>();                                   // ①
  private readonly drinks = inject(Drinks);
  protected readonly drink = computed(() => this.drinks.find(Number(this.id())));   // ②
}
```

① The router sets the input named `id` from the `:id` part of the address.
② Parameters are always **text**, even `'2'`, so convert with `Number()` before comparing with ids.
`Drinks` is a small service with a `find(id)` method; `?.` shows nothing while no drink is found.

**Step 4. Link to it.** Make sure `RouterLink` is in `MenuPage`'s `imports`, then build the address
from parts:

```html
<!-- src/app/menu-page/menu-page.html -->
@for (drink of drinks.all; track drink.id) {
  <a [routerLink]="['/drinks', drink.id]">{{ drink.name }}</a>
}
```

**Result:** clicking *Cappuccino* opens `/drinks/2`, which shows *Cappuccino* and *Price: 4*. Note
that child routes (lesson 12.3) do not inherit a parent route's `:id` input by default — pass
`withRouterConfig({ paramsInheritanceStrategy: 'always' })` to `provideRouter()` if child pages need
parent parameters as inputs.

## Query parameters

> **Key idea:** settings that change **how** a page looks go after the `?`.

| Question | Where it goes | Example |
|---|---|---|
| **Which** thing is this page about? | route parameter | `/drinks/2` |
| **How** should the page look? | query parameter | `/?sort=price&page=2` |

With input binding on, query parameters arrive as inputs too. A link sets them with `[queryParams]`:

```html
<!-- src/app/menu-page/menu-page.html -->
<a [routerLink]="[]" [queryParams]="{ sort: 'price' }">By price</a>
```

`[routerLink]="[]"` means "this same page". The address becomes `/?sort=price`. By default,
`[queryParams]` replaces all existing query parameters; add `queryParamsHandling="merge"` to preserve
existing ones (such as `page=2`) when updating a single parameter.

Watch the defaults. When the address has no `sort`, the router sets the input to `undefined`, which
replaces your default value: plain `input('name')` renders *Sorted by ,* instead of *Sorted by
name*. A transform restores the default:

```typescript
// src/app/menu-page/menu-page.ts (inside the class)
readonly sort = input('name', { transform: (v: string | undefined) => v ?? 'name' });
readonly page = input(1, { transform: (v: string | undefined) => Number(v) || 1 });
```

**Result:** `/` shows *Sorted by name, page 1*; `/?sort=price&page=2` shows *Sorted by price, page 2*.

## The stale snapshot trap

> **Key idea:** moving from `/drinks/1` to `/drinks/2` **reuses** the same component.

Older code reads parameters from `ActivatedRoute`, a service describing the current route:

```typescript
// src/app/drink-detail/drink-detail.ts (the older way, inside the class)
private readonly route = inject(ActivatedRoute);
protected id = '';

ngOnInit(): void {
  this.id = this.route.snapshot.paramMap.get('id') ?? '';   // read once
}
```

> **You might think:** each new address creates a new `DrinkDetail`, so `ngOnInit` runs again.
>
> **Actually:** both addresses match the same route, so Angular **keeps** the component and only
> updates the parameter. Clicking a **Next drink** link from `/drinks/1` to `/drinks/2` updates the
> input to *2*, while the value read once from `snapshot` stays stuck at *1*.

Inputs update by themselves, so prefer them. If you need `ActivatedRoute`, read `paramMap` as a stream
(chapter 15) rather than the one-time `snapshot`.

## Common mistakes

- **No drink is found although the id is right.** The code compares the text `'2'` with the number
  `2`. Convert first: `Number(this.id())`.
- **The page shows the previous drink after a link to another drink.** The id was read once from
  `snapshot`. Use an input, which follows the address.
- **A query input shows empty text or `NaN` when the parameter is missing.** The router set it to
  `undefined`. Add a transform that falls back to the default.

## Recap

- `path: 'drinks/:id'` matches every drink; `[routerLink]="['/drinks', drink.id]"` builds the address.
- With `withComponentInputBinding()`, parameters and query parameters arrive as inputs.
- Parameters are text: convert them; give query inputs a transform for missing values.
- Reading `snapshot` once goes stale when the component is reused; inputs do not.

**Each drink now has its own page.** Next, lesson 12.3 groups pages under a common frame, and loads
pages only when they are needed.
