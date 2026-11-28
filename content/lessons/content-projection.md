---
slug: content-projection
title: "Content projection"
topic: component-communication
kind: task
summary: "Pass whole pieces of HTML into a component with ng-content: one slot or several, with fallback content."
goal: "Build a component that shows the HTML its parent gives it, in one or more named slots."
requires: [two-way-binding]
aliases: [multi-slot-projection, projection-fallback-content, ng-project-as, projected-content-scope, pitfall-ng-content-in-if]
api: ["<ng-content>"]
tags: [components, content-projection, slots]
related: [smart-and-presentational]
---
## Why you need it

> **Key idea:** inputs pass **data**; content projection passes **HTML**.

The café shows several boxes that look the same: a rounded panel with a title, a body and a footer.
One holds today's special, another the opening hours, another a short form. The frame is always the
same; what goes inside is different every time, and it is not just text: it has headings, buttons and
even other components. An input of type `string` cannot carry that. Angular lets the parent put HTML
between the component's tags.

> **Content projection:** placing HTML written by the parent inside a child component, at the spot
> the child marks with `<ng-content>`.

## Try it

**Step 1. A panel with one slot.** Generate `ng g c panel --inline-template --inline-style` and write:

```typescript
// src/app/panel/panel.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-panel',
  template: `
    <section class="panel">
      <ng-content />
    </section>
  `,
  styles: `.panel { padding: 1rem; border: 1px solid #d8c8b8; border-radius: 0.75rem; }`,
})
export class Panel {}
```

**Step 2. Put content between its tags.** In the menu (with `Panel` in its `imports`):

```html
<!-- src/app/menu/menu.html -->
<app-panel>
  <h3>Today's special</h3>
  <p>Pumpkin latte, $5.</p>
</app-panel>
```

**Result:** the heading and the paragraph appear inside the rounded panel. Write different content
between the tags of another `<app-panel>`, and the same frame shows it.

## Several slots

> **Key idea:** `select` sends each piece of content to the **slot that matches** it.

A panel with a title area, a body and a footer needs three places. Give each `<ng-content>` a
`select` with a CSS selector:

```html
<!-- src/app/panel/panel.ts (the template) -->
<section class="panel">
  <header><ng-content select="[panel-title]" /></header>
  <div class="body"><ng-content /></div>
  <footer><ng-content select="[panel-footer]" /></footer>
</section>
```

```html
<!-- src/app/menu/menu.html -->
<app-panel>
  <h3 panel-title>Today's special</h3>
  <p>Pumpkin latte, $5.</p>
  <button panel-footer>Order now</button>
</app-panel>
```

**Result:** the heading goes to the header, the button to the footer, and the paragraph to the body.
`panel-title` and `panel-footer` are plain attributes that you invent; `[panel-title]` selects any
element that has one. Everything that matches no `select` goes to the `<ng-content>` without one.

## Fallback content

> **Key idea:** content **between** the `<ng-content>` tags shows when the parent **gives nothing**.

```html
<!-- src/app/panel/panel.ts (the footer) -->
<footer>
  <ng-content select="[panel-footer]"><button>Close</button></ng-content>
</footer>
```

**Result:** a panel without a `panel-footer` element shows **Close**; the panel above shows its own
**Order now** instead.

Angular decides whether to show fallback content **statically at compile/creation time**, not
dynamically at runtime. Wrapping projected HTML in `@if` in the parent does **not** trigger the
fallback when the condition is `false`—the `@if` block itself occupies the slot.

## Whose content is it?

> **Key idea:** projected HTML **belongs to the parent** that wrote it, wherever it is drawn.

A button that the menu writes inside `<app-panel>` calls the **menu's** methods:
`<button (click)="add(drink)">` looks for `add` on the menu's class, not on the panel's. The same goes
for styles: the menu's CSS styles the menu's projected HTML.

> **You might think:** wrapping `<ng-content>` in `@if (open())` inside the panel means the content is
> not created until the panel opens.
>
> **Actually:** projected content is created by the **parent**, together with the parent's own
> template. A component placed in such a slot runs its constructor as soon as the page loads, even
> while the panel is still closed. The `@if` only decides whether it is attached to the page.

When the **child** needs to control whether projected markup is instantiated (like inside
`@if (open())`), pass an `<ng-template>` and render it with `ngTemplateOutlet`. To defer loading
content in the **parent** template until it is needed, chapter 17 shows `@defer`.

## Wrapped content

> **Key idea:** `select` looks at the **top-level** elements only.

If the parent wraps content in `<ng-container>` (an element that adds nothing to the page), the
wrapper is what `select` sees. `<ng-container><h4 panel-title>…</h4></ng-container>` goes to the body,
not the title slot. Tell Angular what the wrapper should count as with `ngProjectAs`:
`<ng-container ngProjectAs="[panel-title]">…</ng-container>`.

## Common mistakes

- **Some content does not appear at all.** It matches no `select`, and the panel has no `<ng-content>`
  without a `select` to catch the rest. Add one, or fix the attribute on the element.
- **`TS2339: Property 'close' does not exist on type 'Menu'`.** The menu projects
  `<button (click)="close()">` and expects the panel's `close()`. Projected content uses the parent's
  class. Put that button in the panel's own template, or give the menu its own method.
- **The fallback does not show, although the slot looks empty.** Fallback is chosen statically at
  compile/creation time, so an `@if` block whose condition is `false` still occupies the slot and
  hides the fallback. Fallback appears only when the parent template puts nothing in that slot.

## Recap

- `<ng-content />` marks where the parent's HTML appears; `select="[attr]"` makes named slots.
- An `<ng-content>` without `select` catches everything that matched no other slot.
- Content between `<ng-content>` tags is the fallback when the parent gives nothing for that slot.
- Projected HTML belongs to the parent: its bindings use the parent's class, and the parent creates it.

**You can now build frames that others fill.** Next, lesson 7.5 shows how to divide work between the
components of a page.
