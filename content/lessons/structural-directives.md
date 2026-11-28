---
slug: structural-directives
title: "Structural directives"
topic: directives
kind: task
summary: "How a structural directive adds and removes elements with ng-template, TemplateRef and ViewContainerRef, and what the * shorthand means."
goal: "Write a structural directive that shows its element only when a condition holds, and explain what * does."
requires: [attribute-directives]
aliases: [structural-directive]
api: ["TemplateRef", "ViewContainerRef"]
tags: [directives, templates, ng-template]
related: [conditional-blocks]
---
## Why you need it

> **Key idea:** a structural directive decides **whether** a piece of template **exists**.

`@if` covers most "show this only when…" needs. Sometimes a team has one rule used in dozens of places,
such as *show this only when the drink is not sold out*, and wants it as a short, named attribute:
`*appUnless="drink.soldOut"`. Writing one shows how Angular's structural features work underneath,
and you will meet them in older code as `*ngIf` and `*ngFor`.

> **Structural directive:** a directive that adds or removes elements, by creating or destroying
> copies of the template it sits on.

## Templates that are not drawn

> **Key idea:** `<ng-template>` holds HTML that Angular **keeps but does not draw**.

```html
<!-- src/app/menu/menu.html -->
<ng-template>
  <p>Only drawn when someone asks for it.</p>
</ng-template>
```

**Result:** nothing appears. An `<ng-template>` is a recipe, not a dish: a structural directive
decides when to "cook" it into real elements.

The star is shorthand for exactly that. Angular rewrites the first line into the second:

```html
<!-- Before: what you write -->
<button *appUnless="soldOut()">Add</button>

<!-- After: what Angular sees -->
<ng-template [appUnless]="soldOut()"><button>Add</button></ng-template>
```

## Try it

```typescript
// src/app/unless.ts
import { Directive, TemplateRef, ViewContainerRef, effect, inject, input } from '@angular/core';

@Directive({ selector: '[appUnless]' })
export class Unless {
  private readonly template = inject(TemplateRef);          // ①
  private readonly container = inject(ViewContainerRef);    // ②
  readonly appUnless = input.required<boolean>();
  private shown = false;

  constructor() {
    effect(() => {                                           // ③
      const hide = this.appUnless();
      if (!hide && !this.shown) {
        this.container.createEmbeddedView(this.template);    // ④
        this.shown = true;
      } else if (hide && this.shown) {
        this.container.clear();                              // ⑤
        this.shown = false;
      }
    });
  }
}
```

① `TemplateRef` is the `<ng-template>` the directive sits on: the recipe. `inject` asks Angular for
it (chapter 11 explains `inject`).
② `ViewContainerRef` is the place in the page where copies of the template appear.
③ An effect runs again whenever the input changes.
④ Draw one copy of the template.
⑤ Remove every copy.

Use it with `Unless` in the component's `imports` and a `soldOut` signal:

```html
<!-- src/app/menu/menu.html -->
<button *appUnless="soldOut()">Add</button>
<button (click)="soldOut.set(!soldOut())">Toggle sold out</button>
```

**Result:** **Add** is visible. Click **Toggle sold out**: **Add** disappears from the page. Click again:
it is back.

The `shown` field makes sure the template is drawn once and cleared once. Creating a new copy on
every run would throw away whatever the user typed or focused inside it.

## How it fits together

> **Key idea:** recipe + place + "draw now" = a structural directive.

```sequence
@steps
actor tpl: ng-template | the recipe @primary
actor dir: Unless | the directive @blue
actor place: ViewContainerRef | where copies go @green
note tpl: Holds the button | not drawn @neutral
= Angular turns `*appUnless` into an `<ng-template>` that holds the button and draws nothing yet.
dir -> place: createEmbeddedView(template)
= When `soldOut()` is false, the directive asks the container to draw one copy of the template.
dir -> place: clear()
= When `soldOut()` becomes true, it removes the copy, and the button leaves the page.
```

> **You might think:** a structural directive hides the element, like `display: none`.
>
> **Actually:** it creates and destroys real elements. While hidden, the button does not exist in the
> page at all, like a false `@if` branch.

## When to write one

> **Key idea:** reach for `@if` **first**.

`@if (!soldOut()) { <button>Add</button> }` does the same job with no directive. Write a structural
directive only when one rule repeats in many templates and a short attribute makes them easier to
read, such as permission or feature-flag checks. An element can carry only **one** structural
directive with `*`; to combine two, put one on an `<ng-container>` (a grouping element that adds no
extra DOM node) around the element.

## Common mistakes

- **The element never appears.** The directive never calls `createEmbeddedView`, or the selector does
  not match the attribute. Check the selector, `'[appUnless]'`, and the condition.
- **Typed text disappears whenever the effect runs again.** The directive clears and recreates
  the view on every run. Track whether it is shown, as with `shown` above.
- **The element is gone, and the build warns `NG8116: A structural directive 'appUnless' was used in the template without a corresponding import`.**
  Add `Unless` to the component's `imports`.
- **`NG5002: Can't have multiple template bindings on one element.`** An element has two `*` attributes.
  Move one of them to an `<ng-container>` around the element.

## Recap

- `<ng-template>` holds HTML that is not drawn; `*` is shorthand for wrapping the element in one.
- A structural directive injects `TemplateRef` (the recipe) and `ViewContainerRef` (the place).
- `createEmbeddedView` draws a copy; `clear` removes every copy.
- Prefer `@if`, `@for` and `@switch`; write structural directives for rules you reuse a lot.

**You now know how elements are added and removed.** Next, lesson 10.4 builds directives into a
component.
