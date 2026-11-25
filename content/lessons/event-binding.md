---
slug: event-binding
title: "Event binding"
topic: templates
kind: task
summary: "Run your own code when the user clicks, types or presses a key, and read what happened from $event."
goal: "Call a method on click, read typed text from $event, and react only to the Enter key."
requires: [property-binding]
aliases: [event-object, key-event-modifiers]
api: ["(event)", "$event", "(keyup.enter)"]
tags: [templates, events]
related: [template-reference-variables, signals]
---
## Why you need it

> **Key idea:** round brackets **listen** to the page; your method **answers**.

So far, data flows one way: from the class to the page. A café page also has to listen. When a
customer clicks **Add**, types a note for the barista, or enters a promo code, your code must run.

> **Event:** something that happens in the page, such as a click, a key press or typing in a field.

> **Event binding:** `(event)="code"` on an element. When that event happens on the element, Angular
> runs the code.

## Try it

**Step 1. Count the drinks.** In the drink card's class, add a field and a method:

```typescript
// src/app/drink-card/drink-card.ts (inside the class)
protected count = 0;

add(): void {
  this.count = this.count + 1;
}
```

`count` is not `readonly`, because `add()` replaces its value.

**Step 2. Connect a button to the method.**

```html
<!-- src/app/drink-card/drink-card.html (replace the Add button) -->
<button (click)="add()">Add</button>
<p>In your order: {{ count }}</p>
```

**Result:** the card shows *In your order: 0*. Click **Add** twice: *In your order: 2*.

## What happens on a click

> **Key idea:** after an event in a template, Angular **checks that component again** and updates
> the page.

```sequence
@steps
actor user: Customer
actor card: DrinkCard | the component @primary
actor page: The page @green
user -> card: Clicks Add
= The browser reports a click on the button. Angular finds `(click)="add()"` on it.
note card: Runs add() | count becomes 1 @amber
= Angular runs the code in the quotes. The method changes the field `count`.
card -> page: Shows the new count
= Because the event came from this component's template, Angular checks the component again and updates "In your order: 1".
```

Keep the code in the quotes short, usually one method call, and put the real work in the method.

> **You might think:** `(click)="add"` is enough to call the method.
>
> **Actually:** that only names the method. Angular warns
> `NG8111: Function in event binding should be invoked: add()`, and nothing happens on a click.
> Write the round brackets: `(click)="add()"`.

## The $event object

> **Key idea:** `$event` carries the **details** of what happened.

The barista wants a note with each drink, such as *extra hot*. The card must read the text while the
customer types it:

```typescript
// src/app/drink-card/drink-card.ts (inside the class)
protected note = '';

setNote(event: Event): void {
  const input = event.target as HTMLInputElement;   // ①
  this.note = input.value;                          // ②
}
```

```html
<!-- src/app/drink-card/drink-card.html -->
<input (input)="setNote($event)" />
<p>Note: {{ note }}</p>
```

① `event.target` is the element where the event happened. `as HTMLInputElement` tells TypeScript it
is an input field, so it allows `.value`.
② `input.value` is the text in the field.

**Result:** type *extra hot*, and the page shows *Note: extra hot* while you type.

> **$event:** in an event binding, the object that describes the event that has happened.

The `input` event fires on every change to the field's text.

## Key event filters

> **Key idea:** `(keyup.enter)` reacts to **one key** and ignores the others.

The café offers a promo code, *SPRING*. The code should count only when the customer presses
**Enter**, not while they are still typing *SPR…*. In the menu:

```typescript
// src/app/menu/menu.ts (inside the class)
protected promo = '';

applyPromo(event: Event): void {
  const input = event.target as HTMLInputElement;
  this.promo = input.value.trim().toUpperCase();
}
```

```html
<!-- src/app/menu/menu.html (below the heading) -->
<input placeholder="Promo code" (keyup.enter)="applyPromo($event)" />
<p>Code: {{ promo }}</p>
```

**Result:** type *spring*: nothing happens. Press **Enter**: the page shows *Code: SPRING*.

`keyup` fires when the user lets go of a key; `.enter` is a filter that lets only the Enter key
through. `trim()` removes spaces at the ends, and `toUpperCase()` turns *spring* into *SPRING*.

## Common mistakes

- **`TS18047: 'event.target' is possibly 'null'` and `TS2339: Property 'value' does not exist on type 'EventTarget'`.**
  The code reads `event.target.value` directly. Store the element first:
  `const input = event.target as HTMLInputElement;`.
- **The page shows `Code: S` after the first letter.** The binding is `(keyup)` without `.enter`, so
  the method runs on every key. Write `(keyup.enter)`.
- **Clicking does nothing, with the warning `NG8111`.** The binding names the method without calling
  it. Add the round brackets.

## Recap

- `(event)="method()"` runs a method of the component when the event happens.
- After an event in its template, Angular checks the component and updates the page.
- `$event` describes the event; `event.target as HTMLInputElement` gives you the field and its value.
- `(keyup.enter)` runs your code only for the Enter key.

**You can now make the page react to the user.** Next, lesson 4.4 shows a shorter way to read one
element from another.
