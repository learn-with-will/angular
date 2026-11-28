---
slug: rendering-performance
title: "Rendering performance"
topic: change-detection
kind: task
summary: "Load images well with NgOptimizedImage, avoid repeated work in templates with computed and pure pipes, and move heavy calculations into a Web Worker."
goal: "Use NgOptimizedImage with dimensions and priority, replace template method calls with computed signals, and run a heavy calculation in a Web Worker."
requires: [deferrable-views]
aliases: [ng-optimized-image, pure-pipe-memoization, heavy-work-tools, web-worker-basics]
api: ["NgOptimizedImage", "computed()", "Worker"]
tags: [performance, images, web-workers]
related: [custom-pipes, computed-signals, deferrable-views]
---
## Why you need it

> **Key idea:** a fast page does **less**: fewer bytes first, no repeated work, and no long tasks on the main thread.

The menu page shows twenty drink photos, a total that is recalculated in the template, and a report that
sorts thousands of past orders. The photos load in random order and push the text around. The total is
computed again on every check. While the report sorts, the page ignores clicks. Each problem has a
standard Angular tool — always measure first with **Chrome DevTools Performance** and the **Angular
DevTools Profiler** so you target real bottlenecks.

## Try it

> **Key idea:** for images, `ngSrc` instead of `src` gives you **lazy loading**, **dimensions**, and **priority** for the main image.

```typescript
// src/app/menu/drink-card.ts (in the @Component)
imports: [NgOptimizedImage],                 // ①
template: `<img [ngSrc]="drink().photo" width="320" height="240" [alt]="drink().name" />`,
```

① Import `NgOptimizedImage` from `@angular/common`. It works on any `<img>` with `ngSrc`.

`width` and `height` are required: the browser reserves the space, so the text no longer jumps. Omitting
them throws:

> NG02954: The NgOptimizedImage directive … has detected that these required attributes are missing:
> "width", "height".

For an image that fills its container, use the `fill` attribute instead of `width` and `height`. The
parent container must have `position: relative` (or `fixed`/`absolute`) and explicit dimensions,
otherwise Angular warns (`NG02952`) or the image overflows its container.

**Result:** `NgOptimizedImage` adds `loading="lazy"` automatically, so the browser downloads the image
only when it is close to the viewport. Add `priority` to the most important image near the top, such as
the hero photo:

```html
<img ngSrc="/hero.jpg" width="1200" height="600" priority alt="Our café" />
```

Adding `priority` sets `loading="eager"` and `fetchpriority="high"`, so the hero image loads first.

## Repeated work in templates

> **Key idea:** a **method call** in a template runs on **every check**; `computed` and pure pipes run only when their **inputs change**.

```typescript
// Before: runs every time the component is checked
protected total(): number {
  return this.items().reduce((sum, d) => sum + d.price, 0);
}
```

```typescript
// After: runs again only when items() changes
protected readonly total = computed(() =>
  this.items().reduce((sum, d) => sum + d.price, 0),
);
```

A method in an Eager component's template runs on every single check, even when its inputs never
changed. A `computed` caches its result and recalculates only when a signal it reads changes.

A **pure pipe** does the same for a value in a template (lesson 9.2). It runs again only when its input
is a new value, so `@for (order of orders() | sortByDate; track order.id)` sorts once per new list, not
on every check.

| Tool | Caches until |
|---|---|
| `computed()` | a signal it reads changes |
| pure pipe | its input or arguments change (by reference) |
| method call | never: it runs on every check |

## Heavy work: Web Workers

> **Key idea:** a **Web Worker** runs code on **another thread**, so the page stays responsive.

JavaScript on a page runs on one main thread. A calculation that takes a second blocks clicks and typing
for that second. A **Web Worker** is a separate script that runs in the background and talks to the page
through messages.

```bash
# in the project folder
ng generate web-worker report
```

The command creates `src/app/report.worker.ts` and `tsconfig.worker.json`, and adds the worker setting to
`angular.json`. The generated worker answers every message:

```typescript
// src/app/report.worker.ts
/// <reference lib="webworker" />

addEventListener('message', ({ data }) => {
  const response = `worker response to ${data}`;
  postMessage(response);
});
```

Replace the body with the heavy work, and start the worker from a component:

```typescript
// src/app/report/report-page.ts (inside the class)
private readonly destroyRef = inject(DestroyRef);
protected readonly result = signal('');

protected run(): void {
  if (typeof Worker === 'undefined') return;                                  // ①
  const worker = new Worker(new URL('../report.worker', import.meta.url));    // ②
  this.destroyRef.onDestroy(() => worker.terminate());
  worker.onmessage = ({ data }) => {
    this.result.set(data);                                                    // ③
    worker.terminate();
  };
  worker.postMessage('orders');
}
```

① Guard with `typeof Worker !== 'undefined'` so SSR or unsupported environments do not crash.
② This URL form lets the build bundle the worker file. Terminate the worker once its answer arrives (and
on `DestroyRef.onDestroy`) so background threads do not leak.
③ The answer arrives as a message; storing it in a signal updates the page.

**Result:** `result()` becomes *worker response to orders*. A worker cannot touch the DOM; it only
receives and sends data.

## Common mistakes

- **NG02954.** An `ngSrc` image has no size. Add `width` and `height`, or `fill`.
- **The hero image loads late.** It is lazy like the others. Add `priority`.
- **Typing lags in a big form.** A method in the template does heavy work on every check. Use
  `computed` or a pure pipe.
- **The page freezes during a calculation.** It runs on the main thread. Move it to a Web Worker.

## Recap

- `NgOptimizedImage` (`ngSrc`) needs a size, loads lazily by default, and loads `priority` images first.
- Template method calls run on every check; `computed` and pure pipes cache their results.
- `ng generate web-worker` creates a worker; it talks to the page through `postMessage`.
- Measure first, then fix the biggest cost.

**You have finished performance.** Next, chapter 18 uses the Angular CDK for long lists and drag and drop.
