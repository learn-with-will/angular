---
slug: signals
title: "Reactivity and signals"
topic: signals
kind: concept
summary: "Why a plain field is not always enough, what a signal is, and how Angular keeps the page in step with it."
goal: "Store changing data in signals, read it with (), change it with set() and update(), and explain why the page follows."
requires: [event-binding, conditional-blocks, for-block]
aliases: [signal, signals-in-templates, fine-grained-reactivity]
api: ["signal()"]
tags: [signals, reactivity, state]
related: [immutable-updates, computed-signals, effects]
---
## Why you need it

> **Key idea:** A plain field can change **without** the page noticing.

The café runs a happy hour: a few seconds after the menu opens, a banner should say *Happy hour:
every drink is $1 off!* With what you know so far, you write a field, an `@if` and a timer:

```typescript
// src/app/menu/menu.ts (the field and the constructor)
protected happyHour = false;

constructor() {
  setTimeout(() => {
    this.happyHour = true;
    console.log('Happy hour is on:', this.happyHour);
  }, 3000);
}
```

`setTimeout(fn, 3000)` runs `fn` once, after 3 seconds. The template has
`@if (happyHour) { <p>Happy hour: every drink is $1 off!</p> }`.

**Result:** after 3 seconds the console prints *Happy hour is on: true*, but the banner does not
appear. It appears only later, when you click an **Add** button.

## Reactivity

> **Key idea:** To update the page, Angular must know **when** a value changed.

> **Reactivity:** the page updates by itself when the data it shows changes.

Writing `this.happyHour = true` is an ordinary JavaScript assignment: nothing tells Angular about it.

Angular does check a component again right after an event that its template listens to, such as
`(click)="add(drink)"`. That is why your **Add** button from lesson 4.3 worked with plain fields, and
why the click made the banner appear: the check read `happyHour` and found `true`.

> **Change detection:** Angular checking a component's template again and updating the parts of the
> page whose values changed. Chapter 17 covers it in depth.

A timer is not an event in the template, and neither is a reply from a server (chapter 14). After
those, nothing asks Angular to check.

## Signals

> **Key idea:** A signal is a value that **announces** its own changes.

> **Signal:** a box that holds one value. When you put a new value in the box, Angular updates every
> part of the page that shows it.

| You want to | You write | What happens |
|---|---|---|
| Create it | `happyHour = signal(false)` | A box that holds `false` |
| Read the value | `happyHour()` | You get `false` |
| Replace the value | `happyHour.set(true)` | The box holds `true`, and Angular is told |
| Change it from the old value | `count.update((n) => n + 1)` | `0` becomes `1`, and Angular is told |

Mind the round brackets: `happyHour` is the box, and `happyHour()` gives you what is inside.

## Example: the happy-hour banner

**Step 1. Turn the changing fields into signals.**

```typescript
// src/app/menu/menu.ts
import { Component, signal } from '@angular/core';      // ①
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
  ];
  protected readonly count = signal(0);                  // ②
  protected readonly happyHour = signal(false);

  constructor() {
    setTimeout(() => this.happyHour.set(true), 3000);    // ③
  }

  add(drink: Drink): void {
    this.count.update((n) => n + 1);                     // ④
  }
}
```

① Import `signal` from `@angular/core`.
② A box that starts at `0`. The field is `readonly` because it always holds the same box; only the
value inside changes.
③ After 3 seconds, put `true` in the box.
④ `update()` passes the current value as `n` and stores `n + 1`.

**Step 2. Read the signals in the template**, with round brackets:

```html
<!-- src/app/menu/menu.html -->
@if (happyHour()) {
  <p>Happy hour: every drink is $1 off!</p>
}
<p>Drinks in your order: {{ count() }}</p>
@for (drink of drinks; track drink.id) {
  <p>{{ drink.name }} ${{ drink.price }} <button (click)="add(drink)">Add</button></p>
}
```

**Result:** after 3 seconds the banner appears by itself. Click **Add** next to Espresso and Latte,
and the page shows *Drinks in your order: 2*.

> **You might think:** every field in a component should be a signal.
>
> **Actually:** only data that **changes** and drives the template, a `computed()`, or an
> `effect()` needs one. `drinks` never changes, so it stays a plain array.

## Dependency tracking

> **Key idea:** Angular **remembers** which templates read a signal, and checks them again when it
> changes.

Step through the happy hour:

```sequence
@steps
actor tpl: Menu template | menu.html
actor sig: happyHour | signal @primary
actor ng: Angular @blue
tpl -> sig: Reads happyHour() | first drawing
= While drawing the menu, Angular runs `happyHour()` and notes: the menu reads this signal.
note sig: set(true) | after 3 seconds @amber
= The timer puts `true` in the box.
sig -> ng: Tells Angular | the menu needs a check
= The signal knows the menu read it, so it asks Angular to check the menu.
ng -> tpl: Checks the template again | the banner appears
= Angular runs the menu's template again and updates what changed: the banner appears.
```

> **You might think:** Angular updates only the one line that reads the signal.
>
> **Actually:** Angular checks the **whole template** of that component. That is why, in the first
> version, the click made the banner appear: the check read `happyHour` too.

Do not rely on that luck. If a value changes and the page shows it, keep it in a signal.

> **Note:** new Angular apps (version 21 and later) run without Zone.js, an older helper that started
> change detection after almost every timer or server reply. Signals and template events now do that
> job. Lesson 17.2 tells the full story.

## set() and update()

> **Key idea:** Use **set()** for a brand-new value, and **update()** when the new value depends on
> the old one.

`happyHour.set(true)` and `count.set(0)` (to empty the order) do not need the old value.
`count.update((n) => n + 1)` does: it means "add one to whatever is there". Angular compares the old
and new values with `Object.is`, so setting the same value does not notify anything.

## Common mistakes

- **The page shows `[Signal (count): 0]` and never changes.** The template says `{{ count }}`, which
  shows the box. The build also warns `NG8109: count is a function and should be invoked: count()`.
  Write `{{ count() }}`.
- **The build fails with `TS2365: Operator '+' cannot be applied to types 'WritableSignal<number>'
  and 'number'`.** The code adds 1 to the box (`WritableSignal<number>` is TypeScript's type for a
  signal holding a `number`): `this.count.set(this.count + 1)`. Read the value first,
  `this.count() + 1`, or use `this.count.update((n) => n + 1)`.

## Recap

- A plain field changed outside a template event does not reach the page.
- A signal is a box that tells Angular when its value changes: `signal(start)`.
- Read it with round brackets, `count()`; change it with `set()` or `update()`.
- Angular notes which templates read a signal and checks them again when it changes.

**You now know the core of signals.** Next, lesson 6.2 puts a list of drinks in a signal, and shows
why `push()` is not enough to change it.
