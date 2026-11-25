---
slug: event-binding
title: "Run code when the user clicks"
topic: interactive
kind: task
summary: "Put an Add button next to every drink and make it call your own code."
goal: "Call a method of your component when the user clicks a button."
requires: [for-block]
api: ["(click)"]
tags: [events, templates]
related: [signal, event-object]
---
## Why you need it

Your café menu lists four drinks, but customers can only look at them. Each drink needs an **Add**
button, and pressing it should run some of your code. Later that code will put the drink in a cart.
In this lesson it writes a message, so you can see that the click arrived.

> **Event:** something that happens in the page, such as a click, a key press or typing in a field.

## Try it

**Step 1. Add a method to the component.** A method is a function that belongs to a class.
Open `src/app/menu/menu.ts` and add `add()` below the list of drinks:

```typescript
// src/app/menu/menu.ts
import { Component } from '@angular/core';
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

  add(drink: Drink): void {                 // ①
    console.log('Added', drink.name);       // ②
  }
}
```

① `add` receives the drink that was clicked.
② `console.log` writes a message to the browser's console.

**Step 2. Connect a button to the method.** In the template, add a button inside the `@for` loop:

```html
<!-- src/app/menu/menu.html -->
<ul>
  @for (drink of drinks; track drink.id) {
    <li>
      {{ drink.name }} ${{ drink.price }}
      <button (click)="add(drink)">Add</button>
    </li>
  }
</ul>
```

**Step 3. Open the console and click.** Open the browser's developer tools with **F12** (on a Mac,
**Cmd+Option+I**) and choose the **Console** tab. Then click **Add** next to Latte.

**Result:** the console shows `Added Latte`.

## How it works

`(click)="add(drink)"` is an event binding.

> **Event binding:** an instruction in the template that says "when this event happens on this
> element, run this code". The event name goes in round brackets.

Each button sits inside the `@for` loop, so each one knows its own `drink`. That is why the Latte
button passes the Latte object.

```sequence
actor user: Customer
actor button: Add button | next to Latte
actor menu: Menu component | menu.ts @primary
user -> button: clicks
button -> menu: add(drink)
menu --> user: console shows "Added Latte"
```

Keep the code inside `(click)="…"` short: one method call. Put the real work in the method, where it
is easier to read and to change.

## Common mistakes

- **Clicking does nothing, and the terminal warns `NG8111: Function in event binding should be invoked: add()`.**
  You wrote `(click)="add"`. That names the method but does not call it. Add the round brackets and
  the argument: `(click)="add(drink)"`.

## Recap

- An event binding, `(click)="…"`, runs code when the user clicks an element.
- Call a method of your component, such as `add(drink)`, and keep the logic in that method.
- Inside `@for`, each button can pass its own item to the method.
