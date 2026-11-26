---
slug: hydration
title: "Hydration"
topic: ssr
kind: concept
summary: "How the browser reuses server-rendered HTML instead of building it again, what breaks hydration, and how the HTTP transfer cache avoids a second request."
goal: "Explain hydration and event replay, fix an NG0500 mismatch, and use the transfer cache and incremental hydration."
requires: [rendering-modes]
aliases: [http-transfer-cache]
api: ["provideClientHydration()"]
tags: [ssr, hydration, http]
related: [rendering-modes, browser-only-code, deferrable-views]
---
## Why you need it

> **Key idea:** hydration makes server HTML **interactive** by **reusing** it, not rebuilding it.

The server sent a finished menu page. Now Angular starts in the browser. Without hydration it would
throw that HTML away and build the same page again: wasted work, and a flicker the customer can see.
With hydration, Angular walks through the HTML that is already there, matches it to the components,
and attaches the event listeners. The page stays as it is and becomes clickable.

> **Hydration:** the step in which Angular in the browser adopts the DOM rendered on the server, instead
> of creating it again.

## Turning it on

New projects created with `--ssr` already have it:

```typescript
// src/app/app.config.ts (in providers)
provideClientHydration(),
```

In Angular 22, this one call also turns on:

| Feature | What it does |
|---|---|
| HTTP transfer cache | reuses data the server already loaded (below) |
| incremental hydration | lets parts of the page wait before they hydrate (below) |
| event replay | records clicks made before hydration finished, and replays them after |

In a test, the browser console reported: *Angular hydrated 4 component(s) and 36 node(s), 0
component(s) were skipped.*

## Mismatches

> **Key idea:** hydration needs the browser's DOM to **match** what the server **rendered**.

Angular expects each node where its template says. When the DOM differs, hydration fails for that
component with an NG0500 error. In a test, a template contained a table without `<tbody>`:

```html
<!-- Before: the browser adds <tbody> when it reads the HTML -->
<table><tr><td>Latte</td></tr></table>
```

```html
<!-- After: valid HTML, the same on server and browser -->
<table><tbody><tr><td>Latte</td></tr></tbody></table>
```

The console showed: *NG0500: During hydration Angular expected &lt;tr&gt; but found &lt;tbody&gt;.*

| Cause | Fix |
|---|---|
| invalid HTML that the browser repairs, such as a `<div>` inside a `<p>` | write valid HTML |
| code that changes the DOM directly (`innerHTML`, `appendChild`) | let the template render it |
| a script or library that rewrites markup | move it to `afterNextRender`, or mark the host `ngSkipHydration` |

`ngSkipHydration` on a component's host makes Angular render that component again from scratch.
It is a last resort: that part loses the benefit of hydration.

> **You might think:** any difference between server and browser output is a mismatch.
>
> **Actually:** in a test, an `@if` that chose a different branch in the browser hydrated without an
> error. Mismatches come from the DOM structure not matching the template, not from values.

## The HTTP transfer cache

> **Key idea:** data loaded during server rendering **travels inside the HTML**, so the browser does not request it **again**.

```sequence
actor srv: Server render
actor api: API
actor br: Browser @green
srv -> api: GET /api/drinks
api --> srv: the drinks
srv -> br: HTML + the response in a script tag
note br: HttpClient finds it: no second request
```

In a test, the prerendered page contained `<script id="ng-state" type="application/json">` with the
drinks, and the browser showed all four without calling the API.

The cache covers `GET`, `HEAD` and `QUERY` requests, during the first load only. Requests with an
`Authorization`, `Proxy-Authorization` or `Cookie` header are never cached, because their answers may
be private, and the HTML can be read by anyone who loads the page. Configure it with
`withHttpTransferCacheOptions(...)`, or turn it off with `withNoHttpTransferCache()`.

## Incremental hydration

> **Key idea:** a `@defer` block with a **hydrate** trigger stays plain HTML until the trigger fires.

```html
<!-- src/app/drink/drink-page.html -->
@defer (hydrate on viewport) {
  <app-reviews [drinkId]="id()" />
}
```

The server renders the reviews as HTML, so the customer sees them at once. Their JavaScript is
downloaded and hydrated only when they scroll into view. Triggers work as in lesson 17.3, with
`hydrate` in front.

## Common mistakes

- **NG0500 in the console.** The DOM does not match the template. Check for invalid HTML or direct DOM
  changes.
- **Every request is made twice.** The transfer cache was turned off, or the browser request differs
  (another URL or parameter). Make the requests identical.
- **Private data in the page source.** It was loaded without an auth header and cached into the HTML.
  Exclude it with a `filter` in `withHttpTransferCacheOptions`.

## Recap

- Hydration reuses the server's DOM and attaches listeners instead of rendering again.
- `provideClientHydration()` also enables the transfer cache, incremental hydration and event replay.
- NG0500 means the DOM differs from the template: fix invalid HTML and direct DOM changes.
- `@defer (hydrate on …)` delays hydration of a part of the page.

**You now know how server HTML comes alive.** Next, lesson 19.3 keeps browser-only code off the server.
