---
slug: key-event-modifiers
title: "React to the Enter key"
topic: interactive
kind: task
summary: "Apply a promo code only when the customer presses Enter, not on every letter."
goal: "Run code only when the user presses Enter in a field."
requires: [event-object]
api: ["(keyup.enter)"]
tags: [events, keyboard]
related: [event-object, build-cart-total]
---
## Why you need it

This week the café offers a promo code: *SPRING*. Customers type it in a **Promo code** field.
The code should count only when they finish typing and press **Enter**. While they are still typing
*SPR…*, nothing should happen.

## Try it

**Step 1. Add a signal and a method.** Add these to the `Menu` class:

```typescript
// src/app/menu/menu.ts (inside the Menu class)
protected readonly promo = signal('');

applyPromo(event: Event): void {
  const input = event.target as HTMLInputElement;
  this.promo.set(input.value.trim().toUpperCase());    // ①
}
```

① `trim()` removes spaces at the ends, and `toUpperCase()` turns *spring* into *SPRING*.

**Step 2. Add the field.** Below the name field in the template:

```html
<!-- src/app/menu/menu.html -->
<label>Promo code <input (keyup.enter)="applyPromo($event)" /></label>
@if (promo()) {
  <p>Code {{ promo() }} applied</p>
}
```

**Result:** type *spring*. Nothing happens yet. Press **Enter**, and the page shows *Code SPRING
applied*.

## How it works

`keyup` is the event that fires when the user lets go of a key. Adding `.enter` narrows it down.

> **Key event filter:** a key name after a dot, as in `(keyup.enter)`. Angular runs your code only
> for that key.

So `(keyup.enter)` means "when the user lets go of the Enter key in this field". All other keys are
ignored, and your method never sees them.

## Common mistakes

- **The page shows `Code S applied` after the first letter, then `Code SP applied`.** You wrote
  `(keyup)` without `.enter`, so your method runs on every key. Change it to `(keyup.enter)`.

## Recap

- `(keyup.enter)` runs your code only when the user presses Enter.
- Without `.enter`, `(keyup)` runs on every key.
- Clean up typed text with `trim()` and `toUpperCase()` before you store it.
