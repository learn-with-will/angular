---
slug: view-queries
title: "View queries and content queries"
topic: lifecycle
kind: task
summary: "Reach an element or a child component from the class with viewChild(), and find projected components with contentChildren()."
goal: "Use viewChild() to focus an element and call a child's method, and contentChildren() to count projected components."
requires: [cleanup]
aliases: [view-child, content-child]
api: ["viewChild()", "contentChildren()"]
tags: [components, queries, dom]
related: [template-reference-variables, lifecycle-hooks]
---
## Why you need it

> **Key idea:** a query gives the **class** a handle on something in the **template**.

The café's drink panel has a search field, and it should have the cursor in it as soon as the page
opens, so customers can type right away. The `#box` reference variable from lesson 4.4 works only
inside the template, but focusing on page load is work for the class. The class needs a way to reach
that element.

> **Query:** a field that finds an element or a component in the template and gives the class a
> signal that holds it.

## Try it

**Step 1. Query the element.**

```typescript
// src/app/panel/panel.ts
import { Component, ElementRef, afterNextRender, viewChild } from '@angular/core';

@Component({
  selector: 'app-panel',
  template: `
    <input #box placeholder="Search" />
    <ng-content />
  `,
})
export class Panel {
  private readonly box = viewChild.required<ElementRef<HTMLInputElement>>('box');   // ①

  constructor() {
    afterNextRender(() => this.box().nativeElement.focus());                       // ②
  }
}
```

① `viewChild.required('box')` finds the element named `#box` in this component's template. The type
says it is an input element, wrapped in an `ElementRef`.
② Once the browser has drawn the panel, read the query and call `focus()` on the real element,
`nativeElement`.

**Result:** when the page opens, the cursor is already in the search field.

## When the query has a value

> **Key idea:** a view query is **empty** until Angular has **built** the template.

A query is a signal. Before the view exists, there is nothing to find:

| Query | Before the view exists | After |
|---|---|---|
| `viewChild('box')` | `undefined` | the element |
| `viewChild.required('box')` | reading it is an error | the element |

Read a required query in the constructor, and the build stops:
`NG8118: 'box' is a required 'viewChild' and does not have a value in this context.` View queries are
**also unavailable in `ngOnInit`** (the view is not built yet): an optional `viewChild()` returns
`undefined`, and `viewChild.required()` throws runtime error `NG0950`. Read view queries in
`ngAfterViewInit`, `afterNextRender`, an `effect()`, or an event handler. Use `viewChild()` without
`.required` when the element is inside an `@if` and may be missing; then check for `undefined` before
using it.

## Querying a child component

> **Key idea:** query a **component class**, and you get the **component object** with its methods.

The menu has a button *Search drinks* that should put the cursor in the panel's field. The
panel offers a public method:

```typescript
// src/app/panel/panel.ts (inside the class)
focusSearch(): void {
  this.box().nativeElement.focus();
}
```

The menu queries the panel by its class and calls the method:

```typescript
// src/app/menu/menu.ts (inside the class; import viewChild and Panel)
private readonly panel = viewChild(Panel);

focusSearch(): void {
  this.panel()?.focusSearch();   // ①
}
```

① `?.` calls the method only if the panel exists; without `.required`, the query may be `undefined`.

> **You might think:** queries are the normal way for components to talk.
>
> **Actually:** they couple the parent to the child's methods. Use inputs and outputs first (chapter
> 7), and keep queries for actions such as focus, scroll or "reset yourself".

## Content queries

> **Key idea:** `viewChild` searches **your** template; `contentChild` searches what the **parent
> projected**.

The panel shows drink cards that the menu projects into it. To show *4 drinks* in its own header, the
panel must find them:

```typescript
// src/app/panel/panel.ts (inside the class; import contentChildren and DrinkCard)
protected readonly cards = contentChildren(DrinkCard);
```

```html
<!-- src/app/panel/panel.ts (the template) -->
<p>{{ cards().length }} drinks</p>
<input #box placeholder="Search" />
<ng-content />
```

**Result:** with two cards projected directly inside `<app-panel>`, the panel shows *2 drinks*.
`contentChildren` gives a signal that holds a read-only list of all matches; `contentChild` gives the
first one.

By default, `contentChildren(DrinkCard)` only finds **direct projected children**. If the projected
cards are wrapped inside another element (such as `<div class="cards">`), pass `{ descendants: true }`:
`contentChildren(DrinkCard, { descendants: true })`.

| | Searches | One / all |
|---|---|---|
| `viewChild`, `viewChildren` | the component's own template | first match / every match |
| `contentChild`, `contentChildren` | content the parent projected | first match / every match |

## Common mistakes

- **`NG8118` (in the constructor) or runtime `NG0950` (in `ngOnInit`).** A required view query is
  read before the template is built. Read it in `ngAfterViewInit`, `afterNextRender`, an `effect()`,
  or an event handler.
- **The query stays `undefined` or empty.** Check that you are searching the right place: projected
  content needs `contentChild`/`contentChildren`, while the component's own template needs
  `viewChild`/`viewChildren`. Also check the `#name` spelling, and pass `{ descendants: true }` if
  projected matches sit inside a wrapper element.
- **`TS2339: Property 'focus' does not exist on type 'ElementRef<HTMLInputElement>'`.** The code calls
  `this.box().focus()`. The element is inside the wrapper: `this.box().nativeElement.focus()`.

## Recap

- `viewChild('name')` and `viewChild(Component)` give the class a signal holding an element or child.
- A view query is empty until the template is built; read it in `afterNextRender` or later.
- `contentChild` and `contentChildren` find components the parent projected.
- Prefer inputs and outputs; use queries for actions such as focus.

**You have finished the Foundations track.** Next, chapter 9 formats prices, dates and text with pipes.
