---
slug: browser-only-code
title: "Browser-only code"
topic: ssr
kind: task
summary: "Keep code that needs window, document or localStorage from running on the server, with afterNextRender, safe default values and platform checks."
goal: "Find code that crashes server rendering, move it into afterNextRender, and choose a server-safe default."
requires: [hydration]
aliases: [ssr-browser-only-code]
api: ["afterNextRender()", "isPlatformBrowser()"]
tags: [ssr, lifecycle]
related: [hydration, lifecycle-hooks, effects]
---
## Why you need it

> **Key idea:** with SSR, constructors, field initializers and `ngOnInit` also run **on the server**, where there is no `localStorage`.

The account page remembers the customer's name in `localStorage`. It works perfectly with client
rendering. Then the page is switched to server rendering, and it stops loading. On the server, Angular
runs inside Node.js, which has no `window` and no `localStorage`. The component crashes before any HTML
is produced.

## The crash

```typescript
// Before: src/app/account/account.ts (inside the class)
protected readonly saved = localStorage.getItem('name') ?? 'Guest';
```

On a server-rendered route, that field immediately makes the server log:

```text
ERROR ReferenceError: localStorage is not defined
```

and the customer receives an error page instead of the account page.

## Try it

> **Key idea:** start with a **safe default**, then read the browser value in **afterNextRender**.

```typescript
// After: src/app/account/account.ts (inside the class)
protected readonly name = signal('Guest');                  // ①

constructor() {
  afterNextRender(() => {                                    // ②
    this.name.set(localStorage.getItem('name') ?? 'Guest');
  });
}
```

① The server renders *Guest*: a value that makes sense without a browser.
② `afterNextRender` runs **only in the browser**, once, after the next render. Import it from
`@angular/core`.

**Result:** the server renders the default *Guest* with no error, and `afterNextRender` runs only in
the browser to read `localStorage` and update `name`.

| Where code runs | Server | Browser |
|---|---|---|
| constructor, field initializers | yes | yes |
| `ngOnInit`, `effect` | yes | yes |
| `afterNextRender`, `afterEveryRender`, `afterRenderEffect` | no | yes |

`afterEveryRender` runs after every render instead of once (use it rarely, because it runs often).
`afterRenderEffect` is Angular's browser-only reactive counterpart to `effect()`: it tracks the signals
you read inside it and re-runs after rendering in the browser only. All three (`afterNextRender()`,
`afterEveryRender()`, and `afterRenderEffect()`) must be called inside an **injection context** (such as
the constructor), or given `{ injector }` explicitly.

## Platform checks

> **Key idea:** in services, where there is no render to wait for, **ask** which platform you are on.

```typescript
// src/app/storage.ts
@Service()
export class Storage {
  private readonly browser = isPlatformBrowser(inject(PLATFORM_ID));   // ①

  get(key: string): string | null {
    return this.browser ? localStorage.getItem(key) : null;            // ②
  }
}
```

① `isPlatformBrowser` (and its counterpart `isPlatformServer`) comes from `@angular/common`;
`PLATFORM_ID` comes from `@angular/core`.
② On the server, return a safe value instead of touching `localStorage`.

For the document itself, inject `DOCUMENT` from `@angular/core` instead of using the global
`document`. On the server, Angular provides a document that represents the page being rendered.

## Libraries that need a browser

Some libraries, such as chart or map libraries, use `window` as soon as they are imported. A normal
`import` at the top of the file then breaks the server. Load them inside `afterNextRender` with a
dynamic import, so the server never runs them:

```typescript
// src/app/map/store-map.ts (inside the class)
private readonly host = inject(ElementRef);
private readonly destroyRef = inject(DestroyRef);

constructor() {
  let destroyed = false;
  this.destroyRef.onDestroy(() => (destroyed = true));

  afterNextRender(async () => {
    const { drawMap } = await import('./map-library');
    if (!destroyed) drawMap(this.host.nativeElement);
  });
}
```

Checking `destroyed` after `await` avoids drawing into a detached element if the user navigates away
while the library is still downloading.

> **You might think:** `@if (isBrowser)` around the template is enough.
>
> **Actually:** the class code still runs on the server. A field that reads `localStorage` crashes
> before the template is even used.

## Common mistakes

- **ReferenceError: localStorage (or window) is not defined.** Browser code runs in a constructor,
  field initializer or `ngOnInit`. Move it into `afterNextRender`.
- **An effect writes to `localStorage` and crashes the server.** `effect()` runs on the server too. Use
  `afterRenderEffect()` for browser-only reactive side effects, or guard with `isPlatformBrowser`.
- **The page flashes from the default to the real value.** That is the cost of a safe default. Store
  values the server needs, such as a theme, in a cookie the server can read.

## Recap

- Constructors, field initializers, `ngOnInit` and effects run on the server too.
- `afterNextRender` runs only in the browser: read `window`, `document` and `localStorage` there.
- Render a sensible default on the server, then apply the browser value.
- Use `isPlatformBrowser(inject(PLATFORM_ID))` in services, and `inject(DOCUMENT)` for the document.

**You have finished server-side rendering.** Next, chapter 20 tests your app.
