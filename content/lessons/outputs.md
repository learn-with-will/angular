---
slug: outputs
title: "Outputs"
topic: component-communication
kind: task
summary: "Let a child component tell its parent that something happened, with output() and emit()."
goal: "Declare an output, emit a value from the child, and handle it in the parent with an event binding."
requires: [inputs]
aliases: [output]
api: ["output()"]
tags: [components, outputs, events]
related: [inputs, two-way-binding, smart-and-presentational]
---
## Why you need it

> **Key idea:** a child **announces** what happened; the parent **decides** what to do.

Each drink card now shows its drink, but its **Add** button has nowhere to go. The cart lives in the
menu, not in the card, and the card must not reach up and change the menu's data. Instead, the card
announces *"Add was clicked for this drink"*, and the menu, which owns the cart, reacts.

> **Output:** a property of a component that sends events to its parent. The parent listens to it
> with an event binding, like a click.

## Try it

**Step 1. Declare the output in the card.**

```typescript
// src/app/drink-card/drink-card.ts
import { Component, input, output } from '@angular/core';
import { Drink } from '../drink';

@Component({
  selector: 'app-drink-card',
  templateUrl: './drink-card.html',
  styleUrl: './drink-card.css',
})
export class DrinkCard {
  readonly drink = input.required<Drink>();
  readonly added = output<Drink>();            // ①
}
```

① `output<Drink>()` declares an event named `added` that carries a `Drink`.

**Step 2. Emit it when the button is clicked.**

```html
<!-- src/app/drink-card/drink-card.html -->
<h3>{{ drink().name }}</h3>
<p class="price">${{ drink().price }}</p>
<button (click)="added.emit(drink())">Add</button>
```

`emit(value)` sends the event, with the value, to whoever listens.

**Step 3. Listen in the menu.** Use round brackets, exactly as for a native `click`. `$event` is the
value the child emitted:

```html
<!-- src/app/menu/menu.html -->
@for (drink of drinks; track drink.id) {
  <app-drink-card [drink]="drink" (added)="add($event)" />
}
```

The menu keeps its `add(drink: Drink)` method from chapter 6, which updates the `cart` signal.

**Result:** click **Add** on Cappuccino, then on Latte: the cart in the menu shows both, and the total
is $8.

## Inputs and outputs together

> **Key idea:** **data down** through inputs, **events up** through outputs.

Step through one click:

```sequence
@steps
actor menu: Menu | owns the cart @primary
actor card: DrinkCard | shows one drink @blue
actor user: Customer
menu -> card: [drink]="drink"
= The menu passes a drink down to the card through its input.
user -> card: Clicks Add
= The customer clicks the card's Add button.
card -> menu: (added) emits the drink
= The card does not touch the cart. It emits `added`, with its drink as the value.
note menu: add($event) | cart.update(…) @green
= The menu runs `add($event)`, updates its cart signal, and every part of the page that shows the cart follows.
```

| | Direction | Declared with | Used in the parent |
|---|---|---|---|
| Input | data down | `input()` | `[drink]="drink"` |
| Output | events up | `output()` | `(added)="add($event)"` |

> **You might think:** the card should update the cart itself, because it knows which drink was clicked.
>
> **Actually:** only the owner of data should change it. The card stays reusable: it can sit in the
> menu, in a list of favourites or in a search result, and each parent decides what *Add* means.

## Outputs without a value

> **Key idea:** `output<void>()` is a **notification** with no data: it only says "it happened".

A **Clear** button in a cart component needs to say only that it was clicked:

```typescript
// src/app/cart-panel/cart-panel.ts (inside the class)
readonly cleared = output<void>();
```

The template calls `cleared.emit()` with nothing in the brackets, and the parent listens with
`(cleared)="clear()"`.

Name outputs after what happened, in the past tense: `added`, `removed`, `cleared`. Avoid names of
native events, such as `click`, which would make the binding ambiguous.

## Common mistakes

- **`TS2349: This expression is not callable.`** The code calls the output like a function:
  `this.added(drink)`. Use its method: `this.added.emit(drink)`.
- **`TS2554: Expected 1 arguments, but got 0.`** The parent writes `(added)="add()"`, but `add` needs
  the drink. Pass the event's value: `(added)="add($event)"`.
- **Nothing happens on click, and there is no error.** The parent does not listen to the output, or
  listens to a different name. The name in the round brackets must match the `output()` field.

## Recap

- `output<T>()` declares an event on a child; `emit(value)` sends it.
- The parent listens with `(name)="handler($event)"`, where `$event` is the emitted value.
- Data goes down through inputs, events go up through outputs, and only the owner changes its data.

**You can now connect a child and a parent both ways.** Next, lesson 7.3 shows a shortcut for a value
that both of them change.
