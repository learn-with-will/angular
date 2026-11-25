---
slug: event-object
title: "Read what the user typed"
topic: interactive
kind: task
summary: "Put the customer's name on the order as they type it."
goal: "Read the text of an input field with $event and store it in a signal."
requires: [signal]
api: ["$event"]
tags: [events, forms]
related: [key-event-modifiers]
---
## Why you need it

The barista calls out a name when a drink is ready. So the order page needs a **Your name** field.
As the customer types, the page should show *Order for Mai*. To do that, your code must read what is
in the field each time it changes.

## Try it

**Step 1. Add a signal and a method.** Add these to the `Menu` class. Keep `drinks`, `count` and `add()`
as they are.

```typescript
// src/app/menu/menu.ts (inside the Menu class)
protected readonly customer = signal('');              // ①

setCustomer(event: Event): void {                      // ②
  const input = event.target as HTMLInputElement;      // ③
  this.customer.set(input.value);                      // ④
}
```

① A signal for the name. It starts as an empty string.
② The method receives information about the event.
③ `event.target` is the element where the event happened: the input field.
④ `input.value` is the text in the field. Store it in the signal.

**Step 2. Add the field and the greeting.** At the top of the template:

```html
<!-- src/app/menu/menu.html (top) -->
<label>Your name <input (input)="setCustomer($event)" /></label>
@if (customer()) {
  <p>Order for {{ customer() }}</p>
}
```

**Result:** type *Mai* in the field. The page shows *Order for Mai* while you type, without pressing
any button. Clear the field, and the line disappears.

## How it works

The `input` event fires every time the text in a field changes. In the template, `$event` is a
special name for that event.

> **`$event`:** in an event binding, the object that describes the event that has happened.

Your method receives that object. Its `target` is the element the event came from. The text is in
the element's `value`.

TypeScript only knows that `event.target` is *some* part of the page, and not every part has a
`value`. The words `as HTMLInputElement` tell TypeScript that this element is an input field, so it
lets you read `.value`.

## Common mistakes

- **TypeScript reports `TS18047: 'event.target' is possibly 'null'` and
  `TS2339: Property 'value' does not exist on type 'EventTarget'`.** You read `event.target.value`
  directly. Store the element first, with `as HTMLInputElement`, as in step 1.

## Recap

- `(input)="setCustomer($event)"` passes the event to your method on every change.
- `event.target as HTMLInputElement` gives you the input field, and `.value` its text.
- Store the text in a signal, and the page shows it as the user types.
