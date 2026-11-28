---
slug: template-reference-variables
title: "Template reference variables"
topic: templates
kind: task
summary: "Give an element a name with # and use it anywhere else in the same template."
goal: "Name an element with #, read its value or call its methods from another binding in the same template."
requires: [event-binding]
api: ["#name"]
tags: [templates, reference-variables]
related: [event-binding]
---
## Why you need it

> **Key idea:** `#name` gives an element a **name** that the rest of the template can use.

The promo field from lesson 4.3 works, but the café wants an **Apply** button next to it as well, for
customers who do not press Enter. The button has no `$event` from the field: a click on the button
tells you nothing about the text in the input. You need a way for the button to reach the field.

> **Template reference variable:** a name, written `#name` on an element, that refers to that element
> everywhere else in the same template.

## Try it

**Step 1. Name the field and read it.** Change the promo part of the menu:

```html
<!-- src/app/menu/menu.html (the promo part) -->
<input #code placeholder="Promo code" (keyup.enter)="applyPromo(code.value)" />
<button (click)="applyPromo(code.value)">Apply</button>
<p>Code: {{ promo }}</p>
```

`#code` names the input. `code.value` is the text in it, read at the moment of the event.

**Step 2. Simplify the method.** It now receives the text itself, not an event:

```typescript
// src/app/menu/menu.ts (inside the class)
protected promo = '';

applyPromo(code: string): void {
  this.promo = code.trim().toUpperCase();
}
```

**Result:** type *spring* and press **Enter**, or click **Apply**: both show *Code: SPRING*.

Compare it with lesson 4.3: no `$event`, no `as HTMLInputElement`, and the method takes a plain
string, which makes it easier to read and to reuse.

## Calling the element's methods

> **Key idea:** the variable is the **real element**, so its methods work too.

An input element has a `focus()` method that puts the cursor in it. A button elsewhere can call it:

```html
<!-- src/app/menu/menu.html -->
<button (click)="code.focus()">I have a promo code</button>
```

**Result:** clicking the button puts the cursor in the promo field, ready to type. The class needed
no change at all.

## Where the name is visible

> **Key idea:** a reference variable lives in **one template**, and nowhere else.

The variable belongs to the template that declares it. The component's class cannot see `code`, and
neither can other components; pass `code.value` to a method when the class needs it.

> **You might think:** `#code` creates a field on the component.
>
> **Actually:** it exists only in the template. Writing `this.code` in the class fails, because the
> class has no such field.

Three more things to know for later:

- **On a component tag.** Placed on an Angular component such as `<app-drink-card #card />`, the
  variable refers to the component instance rather than the DOM element.
- **Inside blocks.** A name declared inside an `@if` or `@for` block (chapter 5) is visible only inside
  that block. Used outside it, the build fails with `TS2339: Property 'code' does not exist on type 'Menu'`.
- **Other kinds of objects.** With `#form="ngForm"`, the name refers to a helper object instead of the
  element. Chapter 13 uses it for forms.

## Reference variable or $event?

| You need | Use |
|---|---|
| The current value of one field, when something happens | `#code` and `code.value` |
| To call a method of an element, such as `focus()` | `#code` and `code.focus()` |
| Details of the event itself, such as which key was pressed | `$event` |
| The page to react to every change of the value | a field set from `(input)`, or a signal (chapter 6) |

The value is read only when an event fires. `{{ code.value }}` on its own does not keep the page in
step while the user types; use `(input)` for that, as in lesson 4.3.

## Common mistakes

- **`TS2339: Property 'code' does not exist on type 'Menu'`.** The name is used outside the block or
  template that declares it, or it is spelled differently from the `#` name. Use the same name, in the
  same template and block.
- **The method receives the element instead of its text.** The template passes `code` instead of
  `code.value`. Add `.value`.

## Recap

- `#name` on an element makes `name` refer to that element in the same template.
- Read its value (`code.value`) or call its methods (`code.focus()`) from any binding.
- The class cannot see the variable; pass the value to a method when it needs it.

**You have finished chapter 4.** Next, chapter 5 shows parts of a template only when needed, and
repeats them for every item in a list.
