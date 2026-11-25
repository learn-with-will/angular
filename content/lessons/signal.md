---
slug: signal
title: "Store data that can change: signal()"
topic: interactive
kind: task
summary: "Keep a value that changes in a signal, and every place that shows it updates by itself."
goal: "Create a signal, show its value on the page, and change it when the user clicks."
requires: [interpolation, event-binding]
aliases: [signals-in-templates]
tags: [signals, state]
related: [signal-lists, computed]
---
## Why you need it

Your menu's **Add** buttons work, but the customer cannot see that anything happened. You want a line
above the menu that says how many drinks they picked. It starts at 0 and goes up by one with every
click.

For that, Angular needs two things: a place to keep the number, and a way to know when it changes.
Then it can redraw that line. A **signal** gives you both.

> **Signal:** a box that holds one value. When you put a new value in the box, Angular updates every
> part of the page that shows it.

## Try it

**Step 1. Create the signal and change it in `add()`.**

```typescript
// src/app/menu/menu.ts
import { Component, signal } from '@angular/core';    // ①
import { Drink } from '../drink';

@Component({
  selector: 'app-menu',
  templateUrl: './menu.html',
})
export class Menu {
  protected readonly drinks: Drink[] = [
    { id: 1, name: 'Espresso', price: 3 },
    { id: 2, name: 'Cappuccino', price: 4 },
    { id: 3, name: 'Latte', price: 4 },
    { id: 4, name: 'Mocha', price: 5 },
  ];
  protected readonly count = signal(0);               // ②

  add(drink: Drink): void {
    this.count.update((n) => n + 1);                  // ③
  }
}
```

① Import `signal` from Angular, the same way you import `Component`.
② `signal(0)` makes a box that starts with the value `0`, stored in the field `count`.
③ `update()` takes the current value (`n`) and returns the new one (`n + 1`).

**Step 2. Show the value.** At the top of the template, read the value by *calling* the signal, with
round brackets:

```html
<!-- src/app/menu/menu.html (first line) -->
<p>Drinks in your order: {{ count() }}</p>
```

**Result:** the page shows *Drinks in your order: 0*. Click **Add** twice and it shows *Drinks in
your order: 2*. You never told Angular to redraw the page: changing the signal did that.

## How it works

A signal does three things:

| You want to | Write | What happens |
|---|---|---|
| read the value | `count()` | gives you the number, for example `0` |
| replace the value | `count.set(5)` | the box now holds `5` |
| change it based on the old value | `count.update((n) => n + 1)` | `0` becomes `1` |

When the template reads `count()`, Angular notes that this line of the page depends on `count`. When
you call `set()` or `update()`, Angular updates that line, and only that line.

```flow
click: Click on Add | runs add(drink) @amber
box: count | signal, now 1 @primary
page: The page | shows "Drinks in your order: 1" @green
click -> box: update()
box -> page: redraws this line
```

## Common mistakes

- **The page shows `[Signal (count): 0]` instead of `0`.** You wrote `{{ count }}`. That shows the box,
  not what is inside it. The terminal also warns `NG8109: count is a function and should be invoked: count()`.
  Add the round brackets: `{{ count() }}`.
- **TypeScript says `Operator '+' cannot be applied to types 'WritableSignal<number>' and 'number'`.**
  You wrote `this.count.set(this.count + 1)`. `count` is the box, so read the number first:
  `this.count.set(this.count() + 1)`. Shorter: `this.count.update((n) => n + 1)`.

## Recap

- `signal(0)` creates a box that holds a value that can change.
- Read the value with round brackets: `count()`.
- Change it with `set()` or `update()`, and the page follows by itself.
