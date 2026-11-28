---
slug: directive-types
title: "Directive types"
topic: directives
kind: concept
summary: "What a directive is, the three kinds Angular has, and how to choose between a component and a directive."
goal: "Tell components, attribute directives and structural directives apart, and choose the right one for a job."
requires: [custom-pipes]
aliases: [directives-overview]
api: ["@Directive"]
tags: [directives, components]
related: [attribute-directives, structural-directives]
---
## Why you need it

> **Key idea:** a directive adds **behaviour** to an element **without** replacing it.

The café wants a small tooltip on many buttons: *Adds one latte* on **+**, *Removes the drink* on
**Remove**, *Opens the menu* on a link. A component is the wrong tool: it would wrap each button in a
new tag, and the button would have to be passed in. What you want is to say "this existing button
also has a tooltip". That is what a directive does.

> **Directive:** a class that Angular attaches to elements in a template to change how they look or
> behave. It is marked with `@Directive`.

## A first directive

> **Key idea:** a directive **matches an attribute**, and works on the element that carries it.

```typescript
// src/app/hint.ts
import { Directive, input } from '@angular/core';

@Directive({
  selector: '[appHint]',                         // ①
  host: { '[attr.title]': 'appHint()' },         // ②
})
export class Hint {
  readonly appHint = input.required<string>();   // ③
}
```

① `[appHint]`, with square brackets, matches any element that has an `appHint` attribute.
② `host` binds things on that element, the directive's host element; here its `title` attribute,
which browsers show as a tooltip.
③ An input with the same name as the attribute receives the attribute's value.

```html
<!-- src/app/menu/menu.html (with Hint in the component's imports) -->
<button appHint="Adds one latte">+</button>
<a href="#menu" appHint="Opens the menu">Menu</a>
```

**Result:** hovering over **+** shows *Adds one latte*. The button is still a plain `<button>`; no new
tag appeared in the page.

## Three kinds

> **Key idea:** every component **is** a directive; it is the kind **with a template**.

| Kind | What it does | Example |
|---|---|---|
| **Component** | draws its own template inside its host | `<app-drink-card [drink]="drink" />` |
| **Attribute directive** | changes how its host looks or behaves | `<p appHighlight>`, `appHint` |
| **Structural directive** | adds or removes elements from the page | `<button *appUnless="soldOut">` |

You will soon use Angular's own directives: `routerLink` (chapter 12) and `ngModel` (chapter 13) are
attribute directives. Before `@if` and `@for` existed, `*ngIf` and `*ngFor` were the built-in
structural directives.

## Choosing

> **Key idea:** **own markup** → component; **behaviour on an element** → directive.

```tree
What do you need?
  New markup of its own
    [comp] Component | a drink card, a cart panel @blue
  Change an existing element
    [attr] Attribute directive | highlight, tooltip, autofocus @green
  Show or hide a block by a rule
    [@if] Control flow first | @if, @for, @switch @amber
      [struct] Structural directive | only for a rule you reuse a lot @primary
```

Since `@if`, `@for` and `@switch`, you rarely need to write a structural directive. Lesson 10.3 shows
how one works, for app-specific rules you repeat in many places.

> **You might think:** a directive must manipulate the DOM by hand, with code such as
> `element.style.color = 'red'`.
>
> **Actually:** the `host` property binds styles, classes, attributes and events with the same syntax
> as a template, and Angular applies them. Lesson 10.2 uses it.

## Naming and importing

> **Key idea:** prefix the selector, and **import** the directive where you use it.

Start selectors with your prefix, `app`, as in `[appHint]`, so they never clash with HTML attributes
or other libraries. `ng generate directive highlight` creates `highlight.ts` with the selector
`[appHighlight]` already written.

Like components and pipes, a directive works only in templates of components that list it in
`imports`. A plain attribute the template does not recognise (`appHint="..."`) is still valid HTML,
so a forgotten import causes no error: the directive simply does nothing (unlike a property binding
such as `[appHint]="..."`, which produces a template error).

## Common mistakes

- **The attribute is on the element, but nothing happens and nothing is reported.** The directive is
  not in the `imports` of the component whose template uses it. Add it.
- **The build warns `NG8113: Hint is not used within the template of Menu`.** The selector was written without
  brackets, `'appHint'`, which matches an element named `<appHint>`. Write `'[appHint]'`.

## Recap

- A directive adds behaviour to existing elements; a component is a directive with a template.
- Attribute directives change their host; structural directives add or remove elements.
- An attribute selector, `[appHint]`, applies the directive to any element with that attribute.
- Import directives where you use them; a missing import fails silently.

**You now know the kinds of directives.** Next, lesson 10.2 builds an attribute directive that reacts
to the mouse.
