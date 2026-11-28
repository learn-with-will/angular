---
slug: rendering-modes
title: "Rendering modes: CSR, SSR and prerendering"
topic: ssr
kind: concept
summary: "Where a page's HTML is made: in the browser, on the server per request, or once at build time; choosing per route, and building and running the result."
goal: "Explain client, server and prerender rendering, choose a mode for each route with server routes, and build and run an SSR app."
requires: [drag-and-drop]
aliases: [ssr-render-modes, ssr-build-deploy]
api: ["RenderMode", "ServerRoute"]
tags: [ssr, rendering, deployment]
related: [hydration, browser-only-code, routes]
---
## Why you need it

> **Key idea:** the rendering mode decides **where** and **when** a page's HTML is made.

So far, the café app sends the browser an almost empty page: `<app-root></app-root>` and a script. The
browser downloads the JavaScript, runs Angular, and only then builds the menu. On a slow phone the
customer stares at a blank screen, and a link shared in a chat shows no preview, because many link
preview bots do not run JavaScript. Rendering on the server sends real HTML at once.

> **SSR (server-side rendering):** Angular runs on a Node.js server, builds the page's HTML for a
> request, and sends it to the browser.

> **Prerendering:** the same, but done once at build time; the result is a static HTML file.

## Three modes

> **Key idea:** **client** builds HTML in the browser, **server** per request, **prerender** once at build time.

| Mode | HTML is made | Good for | Cost |
|---|---|---|---|
| Client (CSR) | in the browser, after the JavaScript loads | pages behind a sign-in | blank screen at first, no link previews |
| Server (SSR) | on the server, for each request | pages with changing or per-request data | a Node.js server must run |
| Prerender (SSG) | once, at build time | pages that are the same for everyone | only as fresh as the last build |

In practice, the three modes produce very different output:

- the prerendered home page is written as a static HTML file at build time, already containing the drink list;
- the server-rendered drink page renders fresh HTML on every request (for example, showing a new timestamp);
- the client-rendered account page arrives as an empty `<app-root></app-root>` until JavaScript runs.

## Choosing per route

> **Key idea:** **server routes** say how each path is rendered; your normal routes still say **what** it shows.

Create a project with server rendering using `ng new cafe --ssr`, or add it to an existing one with
`ng add @angular/ssr`. The CLI adds `app.routes.server.ts` and registers it in `app.config.server.ts`
with `provideServerRendering(withRoutes(serverRoutes))`:

```typescript
// src/app/app.routes.server.ts
import { RenderMode, ServerRoute } from '@angular/ssr';

export const serverRoutes: ServerRoute[] = [
  { path: '', renderMode: RenderMode.Prerender },            // ①
  { path: 'drink/:id', renderMode: RenderMode.Server },      // ②
  { path: 'account', renderMode: RenderMode.Client },        // ③
  { path: '**', renderMode: RenderMode.Server },             // ④
];
```

① The home page is built once, at build time.
② Each drink page is rendered for every request.
③ The account page, behind a sign-in, is rendered in the browser only.
④ Everything else is rendered on the server. Keep the catch-all last, because the first match wins.

To prerender a route with a parameter, list its values at build time:

```typescript
// src/app/app.routes.server.ts (one entry)
{
  path: 'drink/:id',
  renderMode: RenderMode.Prerender,
  fallback: PrerenderFallback.Server,                              // ①
  async getPrerenderParams() {
    const ids = await firstValueFrom(inject(DrinkApi).allIds());   // ②
    return ids.map((id) => ({ id }));
  },
},
```

① Import `PrerenderFallback` from `@angular/ssr`. Setting `fallback: PrerenderFallback.Server` tells
Angular to render any un-prerendered dynamic ID on the server at request time.
② Import `firstValueFrom` from `'rxjs'` to await an `Observable` returned by `HttpClient`.

## Building and running

> **Key idea:** `browser/` holds **static** files; `server/` holds a **Node.js** server.

`ng build` creates two folders:

| Folder | Contains | Runs on |
|---|---|---|
| `dist/cafe/browser/` | JavaScript, CSS, and the prerendered HTML pages | any static host |
| `dist/cafe/server/` | the server, started with `node dist/cafe/server/server.mjs` | a Node.js host |

The build reports how many static routes were prerendered (for example, *Prerendered 1 static route*).
If every route is prerendered or client-rendered, you can deploy `browser/` alone. One
`RenderMode.Server` route means a Node.js server must run.

> **You might think:** the built server answers any request.
>
> **Actually:** by default the server rejects unknown hosts with an error such as *Header "host" with
> value "localhost:4300" is not allowed* to protect against server-side request forgery. List your
> domain under `security.allowedHosts` in the build options of `angular.json`, or set the
> `NG_ALLOWED_HOSTS` environment variable.

## Common mistakes

- **A user-specific page is prerendered.** Every visitor gets the same HTML, built at deploy time. Use
  `RenderMode.Server` or `Client`.
- **Only `browser/` was deployed, and server routes fail.** A route uses `RenderMode.Server`. Run the
  Node.js server too.
- **"Host is not allowed".** The domain is not in `allowedHosts`. Add it.
- **A catch-all `**` before specific routes.** The specific ones never match. Put `**` last.

## Recap

- Client rendering builds HTML in the browser; SSR on the server per request; prerendering once at build time.
- `app.routes.server.ts` sets a `RenderMode` for each path; `getPrerenderParams` lists parameter values.
- `ng build` creates `browser/` (static files) and `server/` (a Node.js server).
- The SSR server accepts only hosts listed in `allowedHosts`.

**You now know where HTML can be made.** Next, lesson 19.2 explains how the browser takes over.
