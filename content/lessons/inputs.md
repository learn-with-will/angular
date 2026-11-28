---
slug: inputs
title: "Inputs"
topic: component-communication
kind: task
summary: "Pass data from a parent component into a child with input(), so one component can show different data each time it is used."
goal: "Declare required and optional inputs, pass values into them from a parent, and read them as signals."
requires: [project-cart-total]
aliases: [input, pitfall-mutating-inputs]
api: ["input()", "input.required()"]
tags: [components, inputs, signals]
related: [outputs, smart-and-presentational]
---
## Why you need it

> **Key idea:** an input lets the **parent** tell a child **what to show**.

Back in lesson 3.4, every drink card said *Latte*: the card had no way to know which drink it was
showing. A component used in many places needs a way to receive its data from the component that
uses it. That is an input.

> **Input:** a property of a component that its parent sets from the parent's template, like an
> attribute on an HTML tag.

## Try it

**Step 1. Declare the input.** In the drink card, replace the hard-coded fields with one input:

```typescript
// src/app/drink-card/drink-card.ts
import { Component, input } from '@angular/core';
import { Drink } from '../drink';

@Component({
  selector: 'app-drink-card',
  templateUrl: './drink-card.html',
  styleUrl: './drink-card.css',
})
export class DrinkCard {
  readonly drink = input.required<Drink>();   // ①
}
```

① `input.required<Drink>()` declares an input named `drink` that holds a `Drink`, and that every
parent **must** set.

**Step 2. Read it in the template.** An input is a signal, so you call it:

```html
<!-- src/app/drink-card/drink-card.html -->
<h3>{{ drink().name }}</h3>
<p class="price">${{ drink().price }}</p>
```

**Step 3. Pass a drink from the menu.** In `menu.ts`, import `DrinkCard` from
`../drink-card/drink-card` and add `imports: [DrinkCard]` to `@Component` (otherwise
`<app-drink-card>` fails to compile with `NG8001`). Then, inside the menu's `@for`, use the card and
bind its input with square brackets, as in property binding:

```html
<!-- src/app/menu/menu.html -->
@for (drink of drinks; track drink.id) {
  <app-drink-card [drink]="drink" />
}
```

**Result:** one card for each of the drinks on the menu (*Espresso $3*, *Cappuccino $4*, *Latte $4*,
*Mocha $5*). The same component now shows different data each time.

## Inputs are signals

> **Key idea:** you read an input with `()`, and you can build `computed()` values on it.

Because `drink` is a signal, everything from chapter 6 works with it. A label built from the input:

```typescript
// src/app/drink-card/drink-card.ts (inside the class; import computed too)
protected readonly label = computed(() => `${this.drink().name} · $${this.drink().price}`);
```

When the parent passes a different drink, `drink` changes, and `label` follows by itself.

## Kinds of inputs

> **Key idea:** choose **required**, **optional** or **with a default**, depending on what the
> component needs.

| Declaration | Meaning | In the parent |
|---|---|---|
| `input.required<Drink>()` | must be set, or the build fails | `[drink]="drink"` |
| `input<string>()` | optional; `undefined` when not set | `note="extra hot"` or nothing |
| `input(false)` | optional, with a default value | `[highlight]="true"` |
| `input(false, { transform: booleanAttribute })` | a bare attribute means `true` | `<app-drink-card highlight />` |

Without square brackets, `note="extra hot"` passes the plain text `extra hot`. With them,
`[highlight]="$first"` passes the value of an expression. `booleanAttribute` (and `numberAttribute`,
which turns a string attribute like `count="3"` into a `number`) come from `@angular/core`, like
`input`.

Prefer `input.required` for data the component cannot work without: forgetting it in a template fails
the build (`NG8008`), and reading an unset required input at runtime throws `NG0950` instead of
silently showing an empty card.

## Data flows down

> **Key idea:** a child **reads** its inputs; it never **changes** them.

An input is read-only for the child: `this.drink.set(…)` fails with
`TS2339: Property 'set' does not exist on type 'InputSignal<Drink>'`. But the object inside is the
parent's own object, and TypeScript does not stop you from changing it.

> **You might think:** `this.drink().price = 5` is a handy way for the card to change a price.
>
> **Actually:** it mutates the **parent's** object behind its back without giving the signal a new
> reference. `computed()` signals like `label()` and other `OnPush` components holding the same object
> never know it changed and keep showing stale data. A child that wants a change should **ask**
> the parent with an output (lesson 7.2).

## Common mistakes

- **`NG8008: Required input 'drink' from component DrinkCard must be specified.`** The parent uses
  `<app-drink-card />` without the input. Add `[drink]="drink"`.
- **`NG8002: Can't bind to 'drinks' since it isn't a known property of 'app-drink-card'.`** The name
  in the brackets does not match any input. Check the spelling against the `input()` field.
- **The card shows `[Input Signal: [object Object]]`, with the warning `NG8109: drink is a function and should be invoked`.**
  The template reads `{{ drink }}`, the signal itself. Call it: `{{ drink().name }}`.

## Recap

- `input.required<T>()`, `input<T>()` and `input(defaultValue)` declare inputs on a child.
- The parent sets them in its template: `[drink]="drink"`, or `note="text"` for plain text.
- Inputs are read-only signals: read them with `()`, derive values with `computed()`.
- Never change the object an input holds; ask the parent instead.

**You can now reuse one component with different data.** Next, lesson 7.2 sends messages the other
way, from the child to the parent.
