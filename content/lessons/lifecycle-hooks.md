---
slug: lifecycle-hooks
title: "Lifecycle hooks"
topic: lifecycle
kind: concept
summary: "The moments of a component's life, from creation to removal, and the hooks Angular calls at each one."
goal: "Name the main lifecycle moments in order and choose the right hook, or no hook, for a job."
requires: [project-cart-panel]
aliases: [lifecycle-overview, ng-on-init, ng-on-changes, ng-after-view-init, after-next-render]
api: ["ngOnInit()", "afterNextRender()"]
tags: [components, lifecycle, hooks]
related: [cleanup, view-queries]
---
## Why you need it

> **Key idea:** Angular **creates**, **updates** and **removes** your components; hooks let you step in.

You never write `new DrinkCard()`, and you never delete one. Angular creates a component when its tag
appears, for example when an `@if` becomes true, and removes it when the tag goes away. Some jobs must
happen at a precise moment of that life: when the inputs have arrived, when the HTML exists on the
page, or just before the component disappears.

> **Lifecycle:** the stages of a component's life: created, given its inputs, drawn on the page,
> updated, and finally removed.

> **Lifecycle hook:** a method with a special name, such as `ngOnInit`, that Angular calls at one
> stage of the lifecycle if your component has it. Render callbacks such as `afterNextRender()` and
> `afterEveryRender()` are not class methods—they are functions you call inside the `constructor`.

## The order

> **Key idea:** the main hooks run in a **fixed order**, and most run **once**.

A test component that logs from every hook printed this when it appeared, when its input changed,
and when an `@if` removed it:

```text
constructor
ngOnChanges name "first"
ngOnInit first
ngAfterViewInit
afterNextRender
--- the parent changes the input
ngOnChanges name "second"
--- the parent removes the component
ngOnDestroy
```

| Moment | Hook | Runs |
|---|---|---|
| The object is created | `constructor` | once; inputs are not set yet |
| An input gets a new value | `ngOnChanges(changes)` | before `ngOnInit`, then on every input change (only when the component has bound inputs) |
| Inputs are ready | `ngOnInit()` | once |
| The component's HTML is on the page | `ngAfterViewInit()` | once |
| The browser has drawn it | `afterNextRender(fn)` *(function called in `constructor`)* | once, in the browser only |
| It is about to be removed | `ngOnDestroy()` | once |

Angular has a few more hooks, such as `ngDoCheck` (which runs on every change detection cycle) and
`ngAfterContentInit`. You will rarely need them.

## Writing a hook

> **Key idea:** a hook is a **method**; the `implements` line is a promise that TypeScript checks.

```typescript
// src/app/drink-card/drink-card.ts
import { Component, OnInit, input } from '@angular/core';
import { Drink } from '../drink';

@Component({ selector: 'app-drink-card', templateUrl: './drink-card.html' })
export class DrinkCard implements OnInit {
  readonly drink = input.required<Drink>();

  ngOnInit(): void {
    console.log('Card ready for', this.drink().name);
  }
}
```

`implements OnInit` tells TypeScript that the class must have an `ngOnInit` method, so a typo such as
`ngOnInt` is caught. Angular would call the method without it, but the check is worth having.

Unlike `ngOnInit`, `afterNextRender` (and `afterEveryRender`) is **not** a class method: import it
from `@angular/core` and call it inside the `constructor`:

```typescript
constructor() {
  afterNextRender(() => console.log('Card rendered in the browser'));
}
```

## Constructor or ngOnInit?

> **Key idea:** inputs **do not exist yet** in the constructor.

The constructor runs when Angular creates the object, before it sets the inputs. Read a required input
there, and the build stops: `NG8118: 'drink' is a required 'input' and does not have a value in this context.`

| Job | Where |
|---|---|
| Create `effect()`s (even when they read inputs), or timers that do not need inputs | `constructor` (lesson 6.4) |
| Work that needs input values, once | `ngOnInit` |
| Work that needs the HTML elements of the template | `afterNextRender()` in `constructor` (lesson 8.3) |
| Stopping what the component started | `ngOnDestroy` or `DestroyRef` (lesson 8.2) |

Notice that `effect()` belongs in the `constructor` **even when it reads inputs**: effects run
asynchronously after inputs are set, while calling `effect()` inside `ngOnInit` throws `NG0203`.

## Do you need a hook?

> **Key idea:** with signals, many old uses of hooks **disappear**.

`ngOnChanges` receives an object that describes which inputs changed. It still works, and signal
inputs trigger it too. But to keep a value in step with an input, `computed()` is shorter and cannot
forget a case:

```typescript
// Before: update a field whenever the input changes
protected label = '';
ngOnChanges(): void {
  this.label = `${this.drink().name} · $${this.drink().price}`;
}

// After: derive it, with no hook
protected readonly label = computed(() => `${this.drink().name} · $${this.drink().price}`);
```

> **You might think:** every component needs `ngOnInit`.
>
> **Actually:** many need no hook at all. Values come from `computed()`, side effects from `effect()`.
> Use hooks for the moments they name: once at the start, once the HTML exists, once at the end.

## Common mistakes

- **`NG8118: 'drink' is a required 'input' and does not have a value in this context.`** The
  constructor reads an input. Move that code to `ngOnInit`, or into a `computed()`.
- **`TS2420: Class 'DrinkCard' incorrectly implements interface 'OnInit'`.** The method name is
  misspelled. It must be exactly `ngOnInit`.

## Recap

- Angular calls lifecycle hooks at fixed moments: changes, init, view ready, rendered, destroy.
- Inputs are ready in `ngOnInit`, not in the constructor.
- `afterNextRender` runs once the browser has drawn the component.
- Prefer `computed()` and `effect()`; use hooks for once-only start, view and end work.

**You now know when Angular calls your code.** Next, lesson 8.2 makes sure a component stops what it
started.
