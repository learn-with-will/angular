---
slug: routes
title: "Routes and the router outlet"
topic: routing
kind: task
summary: "Give the café app several pages with their own addresses: routes, the router outlet, routerLink and navigate()."
goal: "Define routes, show the current page in a router outlet, and move between pages with routerLink and router.navigate()."
requires: [state-services]
aliases: [route-basics, router-link]
api: ["provideRouter()", "routerLink", "<router-outlet>"]
tags: [routing, navigation]
related: [route-parameters, nested-and-lazy-routes]
---
## Why you need it

> **Key idea:** the router gives each **page** its own **address**, without reloading the app.

The café app has grown: a menu, an order history, a staff area, a feedback form. On one page they
crowd each other. Customers also expect an address for each page, such as `/orders`, so they can
bookmark it or press **Back**. A single-page app (lesson 1.1) still has one HTML page; the router fakes
the rest.

> **Router:** the part of Angular that watches the browser's address, finds the page that matches it,
> and shows that page's component.

> **Route:** one entry in the router's list: an address (`path`) and the component to show for it.

## Try it

**Step 1. List the routes.** `ng new` created `src/app/app.routes.ts` and already registered it in
`app.config.ts` with `provideRouter(routes)`. Fill the list:

```typescript
// src/app/app.routes.ts
import { Routes } from '@angular/router';
import { MenuPage } from './menu-page/menu-page';
import { OrderHistory } from './order-history/order-history';
import { NotFound } from './not-found/not-found';

export const routes: Routes = [
  { path: '', component: MenuPage, title: 'Menu' },          // ①
  { path: 'orders', component: OrderHistory, title: 'Orders' },
  { path: '**', component: NotFound },                       // ②
];
```

① `''` is the home address, `/`. `title` sets the browser tab's text.
② `**` matches any address that no route above matched: the "page not found" page. Keep it last.

**Step 2. Show the current page.** In `app.html`, put a navigation bar and a `<router-outlet />` below
it, and import `RouterOutlet`, `RouterLink` and `RouterLinkActive` from `@angular/router` in `app.ts`:

```html
<!-- src/app/app.html -->
<nav>
  <a routerLink="/" routerLinkActive="active" [routerLinkActiveOptions]="{ exact: true }">Menu</a>
  <a routerLink="/orders" routerLinkActive="active">Orders</a>
</nav>
<router-outlet />
```

**Result:** at `/`, the menu shows below the navigation bar. Click **Orders**: the address becomes
`/orders`, the order history replaces the menu, and the **Orders** link gets the class `active`.
Type `/nope` in the address bar: *Page not found*.

> **Router outlet:** the `<router-outlet />` tag; the router draws the current page's component there.

## How a navigation works

> **Key idea:** only the **outlet** changes; everything around it **stays**.

```flow
url: /orders | the address @primary
router: Router | finds the route for orders @blue
outlet: router-outlet | shows OrderHistory @green
url -> router: navigation
router -> outlet: component
```

The navigation bar, the header badge and every service, such as the cart, keep running. Only the
component inside the outlet is swapped.

> **You might think:** `<a href="/orders">` does the same as `routerLink="/orders"`.
>
> **Actually:** `href` makes the browser load the page again from the server. The whole app restarts
> and the cart is lost—any in-memory state disappears after an `href` click, whereas `routerLink`
> keeps it intact.

## routerLinkActive

> **Key idea:** `routerLinkActive` **marks the link** of the page you are on.

`routerLinkActive="active"` adds the class `active` while the link's address is the current one. The
link to `/` would match every address, because every address starts with `/`, so it needs
`[routerLinkActiveOptions]="{ exact: true }"`. Style `.active` in your CSS, for example in bold.

## Navigating from code

> **Key idea:** `router.navigate([...])` moves to a page **from TypeScript**.

After placing an order, the app should show the order history:

```typescript
// src/app/checkout/checkout.ts (inside the class; import inject and Router)
private readonly router = inject(Router);

placeOrder(): void {
  // … save the order …
  this.router.navigate(['/orders']);
}
```

`navigate` takes the address as a list of parts. Lesson 12.2 adds parts such as a drink's id.

A route can also forward one address to another, `{ path: 'menu', redirectTo: '', pathMatch: 'full' }`,
so old links keep working. `pathMatch: 'full'` tells the router to match only when the entire
remaining URL matches (especially critical for `path: ''`, which otherwise matches every URL as a
prefix).

## Common mistakes

- **`NG8001: 'router-outlet' is not a known element`.** `app.ts` does not import `RouterOutlet`. Add
  it to `imports`. (Without any `<router-outlet />`, the page below the navigation bar stays empty.)
- **`NG8002: Can't bind to 'routerLinkActiveOptions' since it isn't a known property of 'a'`.**
  `RouterLinkActive` is not in `imports`. Import it, together with `RouterLink`.
- **Every address shows *Page not found*.** The `**` route is first in the list. The router uses the
  first route that matches, so the wildcard must come last.
- **`NG04014: Invalid configuration of route '/orders': path cannot start with a slash.`** Route
  `path` values never begin with `/`. Write `path: 'orders'`, not `path: '/orders'`.
- **Clicking a `routerLink` does nothing at all.** `RouterLink` is missing from the component's
  `imports`. A plain `routerLink="/orders"` attribute is valid HTML, so Angular reports no error — add
  `RouterLink` to `imports`.

## Recap

- `routes` maps addresses to components; `**` catches unknown addresses and must be last.
- `<router-outlet />` shows the current page; everything around it stays.
- `routerLink` changes pages inside the app; a plain `href` reloads everything.
- `routerLinkActive` marks the current link; `router.navigate([...])` navigates from code.

**Your app now has pages.** Next, lesson 12.2 gives each drink its own page, with its id in the address.
