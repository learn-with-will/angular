---
slug: cleanup
title: "Cleanup: ngOnDestroy and DestroyRef"
topic: lifecycle
kind: task
summary: "Stop timers, listeners and other work a component started, so nothing keeps running after the component is gone."
goal: "Find work that outlives its component and stop it with ngOnDestroy or DestroyRef."
requires: [lifecycle-hooks]
aliases: [ng-on-destroy, pitfall-forgotten-cleanup]
api: ["ngOnDestroy()", "DestroyRef"]
tags: [components, lifecycle, memory-leaks]
related: [effects, lifecycle-hooks]
---
## Why you need it

> **Key idea:** removing a component does **not** stop the work it started.

The café shows a countdown during happy hour: *Happy hour ends in 60 s*. The component starts a timer
that ticks every second. When happy hour is over, an `@if` removes the countdown from the page. The
countdown disappears, yet the console keeps logging `tick 39`, `tick 38`, `tick 37`… long after
the component is gone.

Angular removed the component, but `setInterval` belongs to the browser, and the browser knows
nothing about components. The timer runs on, and it keeps the old component in memory with it.

> **Memory leak:** memory that the app keeps using for something it no longer needs. Leaks grow each
> time the leaking component appears, and slowly make the page heavier.

## Try it

**Step 1. The leaky countdown.**

```typescript
// src/app/countdown/countdown.ts
import { Component, signal } from '@angular/core';

@Component({
  selector: 'app-countdown',
  template: `<p>Happy hour ends in {{ seconds() }} s</p>`,
})
export class Countdown {
  protected readonly seconds = signal(60);

  constructor() {
    setInterval(() => {
      this.seconds.update((s) => s - 1);
      console.log('tick', this.seconds());
    }, 1000);
  }
}
```

In `Menu`, import `Countdown` and add it to `imports`, add `protected readonly happyHour = signal(true);`,
show it with `@if (happyHour()) { <app-countdown /> }`, and add a button that sets `happyHour` to
`false`.

**Result:** after the button removes the countdown, the console still logs a tick every second.

**Step 2. Stop the timer in ngOnDestroy.**

```typescript
// src/app/countdown/countdown.ts (the class)
export class Countdown implements OnDestroy {
  protected readonly seconds = signal(60);
  private readonly id = setInterval(() => {          // ①
    this.seconds.update((s) => s - 1);
    console.log('tick', this.seconds());
  }, 1000);

  ngOnDestroy(): void {
    clearInterval(this.id);                          // ②
  }
}
```

① `setInterval` returns an id for the timer; keep it in a field.
② Right before the component is removed, stop that timer. Import `OnDestroy` from `@angular/core`.

**Result:** after the button removes the countdown, the console stops logging ticks.

## DestroyRef

> **Key idea:** `DestroyRef` lets you register the cleanup **next to** the code that needs it.

With `ngOnDestroy`, starting and stopping live in two different places of the class. `DestroyRef` keeps
them together:

```typescript
// src/app/countdown/countdown.ts (the class)
export class Countdown {
  protected readonly seconds = signal(60);

  constructor() {
    const id = setInterval(() => {
      this.seconds.update((s) => s - 1);
      console.log('tick', this.seconds());
    }, 1000);
    inject(DestroyRef).onDestroy(() => clearInterval(id));
  }
}
```

`inject(DestroyRef)` gives you an object that belongs to this component (chapter 11 explains
`inject`), and `onDestroy(fn)` registers a function that runs when the component is removed. Import
`DestroyRef` and `inject` from `@angular/core`. Both ways work; `DestroyRef` is handy when several
pieces of setup each need their own cleanup.

Like `effect()`, `inject(DestroyRef)` must be called in an injection context (the constructor or a
field initializer)—calling it inside `ngOnInit` or a method throws `NG0203`. If you need it later in
a method, store `private readonly destroyRef = inject(DestroyRef);` as a field and call
`this.destroyRef.onDestroy(…)` there.

## What needs cleanup

> **Key idea:** whatever a component **starts**, it **stops**.

| What the component started | How to stop it |
|---|---|
| `setInterval`, a `setTimeout` that may not have fired | `clearInterval`, `clearTimeout` |
| `addEventListener` on `window` or `document` | `removeEventListener` |
| an `effect()` that starts any of the above | `onCleanup` (lesson 6.4) |
| an endless RxJS stream | `takeUntilDestroyed()` (lesson 15.5) |

You do **not** need cleanup for things Angular manages: event bindings in templates, `effect()`s
themselves, `computed()`s and inputs. Angular stops them with the component.

> **You might think:** a leak only matters in big apps.
>
> **Actually:** each visit to a page with a leaking component adds another timer. After a few minutes
> of a customer browsing the café, dozens of timers may be ticking for components nobody sees.

## Common mistakes

- **Messages from a component keep appearing in the console after it has left the page.** It started
  a timer or listener and never stopped it. Stop it in `ngOnDestroy` or with `DestroyRef.onDestroy`.
- **`TS2304: Cannot find name 'DestroyRef'`.** Add `DestroyRef` (and `inject`) to the import from
  `'@angular/core'`.

## Recap

- Removing a component does not stop timers, listeners or streams it started.
- `ngOnDestroy()` runs once, right before removal: stop things there.
- `inject(DestroyRef).onDestroy(fn)` registers a cleanup next to the code that needs it.
- Angular cleans up its own bindings, effects and signals for you.

**Your components now leave nothing behind.** Next, lesson 8.3 lets a component reach elements and
child components in its own template.
