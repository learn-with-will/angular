---
slug: deferrable-views
title: "Deferrable views: @defer"
topic: change-detection
kind: task
summary: "Load part of a template, and the code behind it, only when it is needed with @defer, its placeholder, loading and error blocks, and its triggers."
goal: "Defer a heavy component until the user asks for it, show a placeholder and a loading state, and check in the build that it became a separate chunk."
requires: [zoneless]
aliases: [defer-blocks, lazy-boundaries]
api: ["@defer", "@placeholder", "@loading"]
tags: [performance, templates, lazy-loading]
related: [nested-and-lazy-routes, rendering-performance]
---
## Why you need it

> **Key idea:** `@defer` downloads a component's code **only when** that part of the page is **needed**.

The order page has a sales chart at the bottom, built on a large charting library. Most customers never
scroll that far, yet every one of them downloads the chart's code before the page appears. Lazy routes
(lesson 12.3) split code by page. `@defer` splits it **inside** a page: the chart's code moves into a
separate file, loaded when the chart is about to be shown.

> **Deferrable view:** a part of a template, written in a `@defer` block, whose components, directives
> and pipes are loaded later, in a separate JavaScript file.

## Try it

```html
<!-- src/app/order/order-page.html -->
@defer (on interaction) {                       <!-- ① -->
  <app-sales-chart />
} @placeholder {                                <!-- ② -->
  <button>Show sales chart</button>
} @loading (minimum 300ms) {                    <!-- ③ -->
  <p>Loading chart…</p>
}
```

① Load and show the content when the user interacts with the placeholder, for example by clicking it.
② Shown until loading starts.
③ Shown while the code downloads; `minimum 300ms` avoids a quick flicker.

Keep `SalesChart` in the component's `imports` as usual. Angular moves it into its own file because it
is used only inside `@defer`.

**Result:** in a test, the page showed the button. One click showed *Loading chart…*, and then the
chart. The production build listed the chart as a separate file:

```text
Lazy chunk files    | Names       |  Raw size
chunk-EPE4RC5K.js   | heavy-chart | 388 bytes
```

## The blocks

> **Key idea:** **placeholder** before, **loading** during, **error** if the download fails.

| Block | Shown | Options |
|---|---|---|
| `@defer` | the real content, once loaded | a trigger |
| `@placeholder` | before loading starts | `minimum` time |
| `@loading` | while loading | `after` (wait before showing), `minimum` |
| `@error` | if loading failed | none |

All the blocks except `@defer` itself are optional. Content in `@placeholder`, `@loading` and `@error` is
loaded normally, with the page.

## Triggers

> **Key idea:** the **trigger** decides **when** the download starts.

| Trigger | Loads when |
|---|---|
| `on idle` (the default) | the browser is idle |
| `on viewport` | the placeholder scrolls into view |
| `on interaction` | the user clicks or types in the placeholder |
| `on hover` | the pointer is over the placeholder |
| `on timer(2s)` | after a delay |
| `on immediate` | right after the page is rendered |
| `when isOpen()` | the condition becomes true |

You can combine them, and add **prefetch**: download the code early, show it later.

```html
@defer (on interaction; prefetch on idle) {
  <app-sales-chart />
}
```

Here the code downloads while the browser is idle, so the click shows the chart without waiting.

The triggers `on viewport`, `on interaction` and `on hover` watch the placeholder. Give the placeholder
a single root element, as the button above.

## What stops deferring

> **Key idea:** a component is deferred only if it is used **nowhere else** in the same template.

In a test, the chart was also placed once outside the `@defer` block. The next build had no separate
file for it: the code was back in the main bundle. The same happens when the component class is
referenced elsewhere in the component's TypeScript, for example by `viewChild(SalesChart)`.

> **You might think:** `ng serve` shows whether deferring works.
>
> **Actually:** with hot module replacement on, the dev server loads deferred code at once and says
> so in the console with NG0751. Check the output of `ng build` instead.

## Common mistakes

- **The build has no lazy chunk.** The component is also used outside `@defer`, or referenced in the
  class. Use it only inside the block.
- **`on viewport` never fires.** The placeholder is empty or has several root elements. Put one element
  in it.
- **The page jumps when the content appears.** The placeholder is much smaller than the content. Give
  it the same size.
- **Everything is deferred.** Content at the top of the page then appears late. Defer only what is
  below the fold or shown on demand.

## Recap

- `@defer` moves components into a separate file, loaded when a trigger fires.
- `@placeholder`, `@loading` and `@error` cover the time before, during and after a failed load.
- Triggers: `on idle` (default), `viewport`, `interaction`, `hover`, `timer`, `immediate`, and `when`.
- Deferred components must not be used elsewhere in the same template; check with `ng build`.

**You can now load parts of a page on demand.** Next, lesson 17.4 covers images and heavy work.
