---
slug: conditional-blocks
title: "Conditional blocks: @if and @switch"
topic: control-flow
kind: task
summary: "Show part of a template only when a condition is true, or pick one of several parts based on a value."
goal: "Show or hide parts of a template with @if, @else if and @else, and choose one branch with @switch."
requires: [template-reference-variables]
aliases: [if-block, switch-block]
api: ["@if", "@switch"]
tags: [templates, control-flow]
related: [for-block, project-menu-page]
---
## Why you need it

> **Key idea:** a template can **decide** which parts of it appear.

The café's page should say *We're open* during opening hours and *Sorry, we're closed* otherwise.
Near closing time, it should warn *Closing in 30 minutes*. One template has to show different HTML
depending on the data. Angular's control flow blocks do that.

> **Control flow block:** a part of a template that starts with `@`, such as `@if`, and decides
> whether, or how often, the HTML inside its braces appears.

## Try it

**Step 1. Show one of two messages.** In the menu's class add `protected isOpen = true;`, and at the
top of its template:

```html
<!-- src/app/menu/menu.html (top) -->
@if (isOpen) {
  <p>We're open</p>
} @else {
  <p>Sorry, we're closed</p>
}
```

**Result:** the page shows *We're open*. Change `isOpen` to `false` and save: *Sorry, we're
closed*.

The condition in the round brackets is a template expression (lesson 4.1). The HTML in the first
braces appears when it is true; the HTML after `@else` appears otherwise.

## @if, @else if, @else

> **Key idea:** Angular checks the conditions **in order** and shows the **first** branch that fits.

Add `protected hour = 10;` to `menu.ts`, then use `@else if` in the template:

```html
<!-- src/app/menu/menu.html -->
@if (hour < 8) {
  <p>We open at 8:00</p>
} @else if (hour < 18) {
  <p>We're open</p>
} @else {
  <p>Sorry, we're closed</p>
}
```

With `hour` set to `10`, the first condition is false, the second is true, and the page shows *We're
open*. Every branch is optional except the first: `@if` alone shows something or nothing.

> **You might think:** a hidden branch is still in the page, only invisible.
>
> **Actually:** a branch whose condition is false is **not created at all**. Its elements, and any
> components inside it, do not exist until the condition becomes true.

## Saving the value with `as`

> **Key idea:** `as` gives the tested value a **short name** inside the block.

The café sometimes has a drink of the day. In the class (with `import { Drink } from '../drink';` at
the top of the file):

```typescript
// src/app/menu/menu.ts (inside the class)
protected readonly special: Drink | null = { id: 9, name: 'Pumpkin latte', price: 5 };
```

`Drink | null` means "a `Drink`, or nothing". `@if` checks JavaScript **truthiness**, so `null`,
`undefined`, `0` and `''` all count as false:

```html
<!-- src/app/menu/menu.html -->
@if (special; as s) {
  <p>Today's special: {{ s.name }} ${{ s.price }}</p>
}
```

**Result:** *Today's special: Pumpkin latte $5*. Set `special` to `null`, and the line disappears.

## @switch

> **Key idea:** `@switch` picks **one** branch by comparing **one value** with several cases.

Opening hours have three states. Keep the state in a text field, `protected status = 'closing-soon';`,
and choose the message with `@switch`:

```html
<!-- src/app/menu/menu.html -->
@switch (status) {
  @case ('open') {
    <p>Come in!</p>
  }
  @case ('closing-soon') {
    <p>Closing in 30 minutes</p>
  }
  @default {
    <p>Closed</p>
  }
}
```

**Result:** *Closing in 30 minutes*. Each `@case` compares with `===`, and unlike JavaScript's
`switch`, `@switch` has **no fall-through**—you never write `break`. `@default` shows when no case
matches; without it, nothing shows.

Use `@if` for one or two unrelated conditions, and `@switch` when you keep testing the **same value**
against different answers.

## Old syntax you will meet

Older code uses `*ngIf` and `[ngSwitch]` instead, and needs to import them. They still work, but the
`@` blocks are built in, need no import, and are what this course uses.

## Common mistakes

- **`TS2678: Type 'string' is not comparable to type 'number'`.** A `@case ('1')` is compared with a
  number. The case and the value must be the same type: write `@case (1)`, or keep the value as text.
- **A message appears twice, or never.** Two separate `@if` blocks overlap or both fail. When only one
  message may show, chain them with `@else if` and `@else`.

## Recap

- `@if (condition) { … } @else { … }` shows one part or another; a false branch is not created.
- `@else if` tests more conditions in order; the first true one wins.
- `@if (value; as name)` saves the tested value under a short name.
- `@switch (value)` with `@case` and `@default` picks one branch for one value.

**You can now show parts of a page only when they apply.** Next, lesson 5.2 repeats a part of the page
for every item in a list.
