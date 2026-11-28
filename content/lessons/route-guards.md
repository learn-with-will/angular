---
slug: route-guards
title: "Route guards"
topic: routing
kind: concept
summary: "Decide whether a navigation may happen: canActivate to enter, canDeactivate to leave, canMatch to choose a route, and why guards are not security."
goal: "Write functional guards that redirect, ask before leaving, or switch routes, and explain what guards cannot protect."
requires: [nested-and-lazy-routes]
aliases: [can-activate, can-deactivate, can-match, guard-factories, pitfall-guards-are-not-security]
api: ["CanActivateFn", "CanDeactivateFn", "CanMatchFn"]
tags: [routing, guards]
related: [resolvers]
---
## Why you need it

> **Key idea:** a guard is a **checkpoint** the router asks before it changes the page.

Three wishes from the café: only signed-in staff should see `/staff`, a customer who typed half a
review should be asked before the text is lost, and a new menu design should appear only for testers.
Each one is a question the router asks at a navigation. Guards answer them.

> **Route guard:** a function attached to a route that the router calls during a navigation. Its
> answer lets the navigation continue, stops it, or sends it elsewhere.

## canActivate: may the user enter?

```typescript
// src/app/staff-guard.ts
import { inject } from '@angular/core';
import { CanActivateFn, Router } from '@angular/router';
import { Staff } from './staff';

export const staffGuard: CanActivateFn = (route, state) => {
  const staff = inject(Staff);
  const router = inject(Router);
  return staff.signedIn() || router.createUrlTree(['/sign-in'], { queryParams: { returnUrl: state.url } });
};
```

```typescript
// src/app/app.routes.ts (on the staff route)
{ path: 'staff', component: StaffLayout, canActivate: [staffGuard], children: [ /* … */ ] },
```

**Result:** before signing in, **Staff** leads to `/sign-in?returnUrl=%2Fstaff%2Forders`, so the sign-in
page knows where to send the user afterwards. After signing in, the same link opens the staff area.

A guard may return:

| Answer | What happens |
|---|---|
| `true` | the navigation continues |
| `false` | the navigation stops; the user stays where they were, with no explanation |
| a `UrlTree` from `router.createUrlTree([...])` | the navigation goes there instead |

Prefer a redirect to `false`: the user should know why the page did not open. Guards can use
`inject()`, because the router calls them in an injection context, and they can be `async` (returning
a `Promise`, or an `Observable` in chapter 15). Multiple guards in the same array run concurrently,
and the first non-`true` result in listed order wins. To guard every child-to-child navigation under a
parent route, use `canActivateChild`.

## canDeactivate: may the user leave?

```typescript
// src/app/unsaved-guard.ts
export const unsavedGuard: CanDeactivateFn<Feedback> = (page) =>
  !page.dirty || confirm('Leave without sending your feedback?');
```

The guard receives the **page component** being left, so it can read its state, here a `dirty` flag
set when the customer typed. `confirm` shows the browser's yes/no box. Attach it with
`canDeactivate: [unsavedGuard]` on the feedback route.

**Result:** after typing in the feedback field, clicking **Menu** asks first. **Cancel** keeps the
customer on the form; **OK** leaves. Note that `canDeactivate` only guards in-app navigations;
closing the browser tab or reloading the page requires listening to `window`'s `beforeunload` event.

## canMatch: should this route be used at all?

```typescript
// src/app/beta-match-guard.ts
export const betaMatch: CanMatchFn = () => inject(Staff).isTester();
```

```typescript
// src/app/app.routes.ts (two routes with the same path)
{ path: 'menu', canMatch: [betaMatch], component: NewMenu },
{ path: 'menu', redirectTo: '', pathMatch: 'full' },
```

When `betaMatch` returns `false`, the router skips that route and tries the next one with the same
path. Testers get the new menu at `/menu`; everyone else is sent to the normal one. If the skipped route
is lazy, its code is not even downloaded.

## Guards with settings

> **Key idea:** a function that **returns** a guard lets one guard serve many rules.

```typescript
// src/app/role-guard.ts
export function roleGuard(role: string): CanActivateFn {
  return () => inject(Staff).hasRole(role) || inject(Router).createUrlTree(['/sign-in']);
}
// in the routes: canActivate: [roleGuard('manager')]
```

Here `Staff` has a `hasRole(role)` method. `roleGuard('manager')` runs once, when the routes are read;
the function it returns runs at each navigation, which is where `inject()` works.

## Guards are not security

> **Key idea:** a guard is a **signpost**, not a **lock**.

> **You might think:** `staffGuard` keeps customers away from staff data.
>
> **Actually:** the guard runs in the customer's browser, which they control. They can change the
> code, or ask the server for `/api/staff/orders` directly without opening the page. Only the
> **server** can protect data, by checking every request.

Guards are for a good experience: they send honest users to the right page and avoid showing screens
that would only fail.

## Common mistakes

- **Clicking a link does nothing at all.** A guard returned `false`. Return a `UrlTree` to a page that
  explains, such as the sign-in page.
- **`NG0203: inject() function must be called from an injection context…` in a guard factory.** The
  outer function, `roleGuard(role)`, calls `inject()`. Call it inside the function it returns.
- **The staff area is "protected", but the data leaks anyway.** The server sends staff data to anyone
  who asks. Check permissions on the server.

## Recap

- Guards are functions: `canActivate` to enter, `canDeactivate` to leave, `canMatch` to pick a route.
- A guard returns `true`, `false` or a `UrlTree` redirect; prefer a redirect.
- `canDeactivate` receives the page component and can ask before unsaved work is lost.
- Guards improve the experience; only the server protects data.

**You can now control who goes where.** Next, lesson 12.5 loads a page's data before the page opens.
