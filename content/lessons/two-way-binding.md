---
slug: two-way-binding
title: "Two-way binding and model inputs"
topic: component-communication
kind: task
summary: "Share one value between a parent and a child that both can change, with model() and the [( )] syntax."
goal: "Create a component with a model() input and bind it two ways from the parent with [( )]."
requires: [outputs]
api: ["model()", "[( )]"]
tags: [components, two-way-binding, model]
related: [inputs, outputs]
---
## Why you need it

> **Key idea:** some values are **shown** by the child **and changed** by the child, but **owned** by
> the parent.

The café wants a quantity picker next to each drink: **−** 2 **+**. The picker shows the number and
changes it, but the menu needs the number too, to add the right amount to the cart. With what you
know, that takes an input for the value, an output for the change, and a handler in the parent that
copies one into the other. Angular has a shorter way for exactly this case.

## Try it

**Step 1. A stepper component with a model input.** Generate it with
`ng g c qty-stepper --inline-template` and write:

```typescript
// src/app/qty-stepper/qty-stepper.ts
import { Component, model } from '@angular/core';

@Component({
  selector: 'app-qty-stepper',
  template: `
    <button (click)="value.update((v) => v - 1)" [disabled]="value() <= 1">−</button>
    <span>{{ value() }}</span>
    <button (click)="value.update((v) => v + 1)">+</button>
  `,
})
export class QtyStepper {
  readonly value = model(1);   // ①
}
```

① `model(1)` declares a writable signal input named `value`, with a default of `1`, that the child
can read with `()` and **change** with `set()` and `update()`. If a parent leaves `value` unbound,
the stepper still works using its own local value starting at `1`. When a parent must provide the
value, use `model.required<number>()`.

**Step 2. Bind it two ways from the menu.** Import `QtyStepper` in the menu, add a signal, and use
square **and** round brackets together:

```typescript
// src/app/menu/menu.ts (inside the class)
protected readonly quantity = signal(2);
```

```html
<!-- src/app/menu/menu.html -->
<app-qty-stepper [(value)]="quantity" />
<p>Parent quantity: {{ quantity() }}</p>
```

**Result:** the stepper shows *2*. Click **+**: the stepper shows *3*, and so does *Parent quantity:
3*. Both sides always agree.

> **Model input:** an input, declared with `model()`, that the child can also write. Its changes are
> sent back to the parent.

## How [( )] works

> **Key idea:** `[( )]` is **property binding and event binding** in one.

The syntax is nicknamed "banana in a box": round brackets inside square ones. It is short for an
input and an output used together:

```html
<!-- Before: the long form -->
<app-qty-stepper [value]="quantity()" (valueChange)="quantity.set($event)" />

<!-- After: the same, with two-way binding -->
<app-qty-stepper [(value)]="quantity" />
```

`model()` creates both halves: the input `value`, and an output `valueChange` that fires whenever the
child changes the value. On the parent's side, you pass the **signal itself**, `quantity`, without
round brackets, so Angular can both read and write it.

> **You might think:** with two-way binding, the child now owns the value.
>
> **Actually:** the parent still owns it. The child only sends a new value through `valueChange`, and
> the parent's signal stores it. Two steppers bound to the same signal always show the same number.

## When to use it

> **Key idea:** use two-way binding for **controls**: things whose whole job is to edit one value.

| Use | Example |
|---|---|
| `model()` and `[( )]` | a quantity stepper, a toggle switch, a rating with stars |
| `input()` and `output()` | a drink card that shows data and reports clicks |

If the child would need to know *why* the value changed, or the parent must check the change before
accepting it, keep a separate input and output. Form fields such as `<input>` have their own two-way
binding, `[(ngModel)]`, which chapter 13 covers.

## Common mistakes

- **`NG5002: Unsupported expression in a two-way binding`.** The parent passes the value, not the
  signal: `[(value)]="quantity()"`. Angular cannot write into a value. Pass the signal:
  `[(value)]="quantity"`.
- **The child cannot change the value: `TS2339: Property 'set' does not exist`.** The child declared
  `input()` instead of `model()`. Inputs are read-only; use `model()` for a value the child changes.

## Recap

- `model(default)` declares an input that the child can also change.
- The parent binds it with `[(name)]="signal"`, passing the signal without round brackets.
- `[(value)]` is short for `[value]` plus `(valueChange)`; the parent still owns the value.

**You can now build reusable controls.** Next, lesson 7.4 passes whole pieces of HTML into a component.
