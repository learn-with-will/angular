---
slug: zoneless
title: "Zoneless Angular"
topic: change-detection
kind: concept
summary: "What Zone.js used to do, how a zoneless app knows when to update, and how signals and OnPush fit together."
goal: "Explain why new Angular apps run without Zone.js, list what schedules change detection, and update code that relied on Zone.js."
requires: [change-detection]
aliases: [zoneless-and-signals]
api: ["markForCheck()"]
tags: [performance, change-detection, signals]
related: [change-detection, signals]
---
## Why you need it

> **Key idea:** without Zone.js, Angular updates the page only when it is **told** that something changed.

For years, Angular apps loaded a library called **Zone.js**. It wrapped every timer, every server reply
and every browser event, and after each one it told Angular: "something may have changed, check the
app". That was convenient, but costly: a timer that changed nothing still caused a check. Since version
21, new apps run **without** Zone.js. Code that changes data must now let Angular know, and signals do
that for you.

> **Zone.js:** a library that patches the browser's asynchronous APIs, such as `setTimeout` and
> `fetch`, so Angular is notified after each of them.

> **Zoneless:** an Angular app without Zone.js. Change detection runs only when something schedules it.

## What schedules a check

> **Key idea:** **signals**, **template events**, the **async pipe** and **markForCheck** schedule change detection.

```flow
sources: signal set, template event, async pipe, markForCheck | something changed @primary
schedule: Angular schedules one check @blue
check: OnPush components that are marked are checked @green
sources -> schedule: notify
schedule -> check: next frame
```

| Happens | Zone.js app | Zoneless app |
|---|---|---|
| `count.set(3)` | check | check |
| `(click)` handler runs | check | check |
| `setTimeout` changes a plain field | check runs | **no check** |
| a server reply sets a signal | check | check |

Even with Zone.js, the check in the third row skips OnPush components that were not marked, so the
plain field still did not show in an OnPush component. Signals were already the reliable choice.

In a zoneless app, a `setTimeout` that changes a plain field leaves the old text on the page, whereas
the same timer setting a **signal** updates the page at once.

> **You might think:** a zoneless app needs `markForCheck()` after every request.
>
> **Actually:** only plain fields need it. Results stored in signals, read through `httpResource`, or
> shown with the `async` pipe already schedule a check.

## How you can tell

A new project has no `zone.js` in `package.json`, no `zone.js` entry under `polyfills` in
`angular.json`, and no `provideZoneChangeDetection()` in `app.config.ts`. Older projects still list
`zone.js` and `provideZoneChangeDetection()` until they are migrated; apps migrated on Angular 20 may
also explicitly call `provideZonelessChangeDetection()` (which became the default in v21).

## Moving code to zoneless

> **Key idea:** move state into **signals**; then the timing of updates no longer matters.

```typescript
// Before: works only with Zone.js
protected status = 'waiting';

ngOnInit(): void {
  this.api.status().subscribe((s) => (this.status = s));
}
```

```typescript
// After: works with or without Zone.js
protected readonly status = toSignal(this.api.status(), { initialValue: 'waiting' });
```

The steps for an existing app:

1. Make components work with OnPush, which is also the default: no in-place changes of inputs.
2. Store state that templates read in signals, or show it with the `async` pipe.
3. Replace remaining field changes in callbacks with signals, or call `markForCheck()`.
4. Remove `provideZoneChangeDetection()` from `app.config.ts` (keeping it without Zone.js throws
   `NG0908`), remove `zone.js` from `polyfills` in `angular.json` and `package.json`, and test the app.

Code that used `NgZone.onStable` or `NgZone.run()` to wait for or trigger updates needs another
approach: `afterNextRender()` for work after the next render (lesson 19.3), or signals.

## Why it is better

- Less work: checks run when data changed, not after every timer or event in the page.
- Smaller bundles: Zone.js is no longer downloaded.
- Clearer behaviour: you can see in the code what updates the page.

## Common mistakes

- **A value from a library callback never appears.** It is a plain field changed outside Angular's
  knowledge. Store it in a signal.
- **An old tutorial's `NgZone.run()` "fix" does nothing.** In a zoneless app, a plain field changed
  inside `NgZone.run()` does not schedule a check and appears only after the next event targeting that
  component (or its children). Use a signal or `markForCheck()`.
- **Updates appear one click late.** A plain field changed in a callback is shown only at the next
  check. Use a signal.

## Recap

- Zone.js used to trigger change detection after every async task; new apps run without it.
- In a zoneless app, signals, template events, the `async` pipe and `markForCheck` schedule checks.
- Plain fields changed in timers or callbacks do not update the page by themselves.
- Signals and OnPush together make an app work the same with or without Zone.js.

**You now know what drives updates.** Next, lesson 17.3 loads parts of a page only when needed, with `@defer`.
