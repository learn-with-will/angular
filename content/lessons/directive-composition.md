---
slug: directive-composition
title: "Directive composition: hostDirectives"
topic: directives
kind: task
summary: "Build an existing directive's behaviour into a component with hostDirectives, and choose which of its inputs and outputs to expose."
goal: "Attach a directive to a component's host with hostDirectives and expose its inputs under the component's own names."
requires: [structural-directives]
aliases: [host-directives]
api: ["hostDirectives"]
tags: [directives, composition]
related: [attribute-directives]
---
## Why you need it

> **Key idea:** `hostDirectives` makes a component **always** carry a directive's behaviour.

The café has a `SpecialCard` component for the drink of the day, and it should always light up under
the pointer, like the menu rows from lesson 10.2. You could ask everyone who uses the card to write
`<app-special-card appHighlight="orange" />`. Someone will forget. With `hostDirectives`, the
component brings the `Highlight` directive with it.

> **Host directive:** a directive that a component (or another directive) applies to its own host
> element, listed in `hostDirectives`.

## Try it

```typescript
// src/app/special-card/special-card.ts
import { Component, input } from '@angular/core';
import { Highlight } from '../highlight';

@Component({
  selector: 'app-special-card',
  hostDirectives: [
    { directive: Highlight, inputs: ['appHighlight: glow'] },   // ①
  ],
  styles: ':host { display: block; }',                          // ②
  template: `<p>Today's special: {{ name() }}</p>`,
})
export class SpecialCard {
  readonly name = input('Pumpkin latte');
}
```

① Apply `Highlight` to every `<app-special-card>`, and expose its `appHighlight` input under the
name `glow`.
② Custom elements default to `display: inline`, so `:host { display: block; }` is required for the
host element's background highlight to be visible.

In the menu, with `SpecialCard` in its `imports` (`Highlight` is not needed there):

```html
<!-- src/app/menu/menu.html -->
<app-special-card glow="orange" />
```

**Result:** moving the pointer over the card turns its background orange. Leave out `glow`, and the
directive's default colour, light yellow, is used.

## What gets exposed

> **Key idea:** a host directive's inputs and outputs are **private** until you list them.

The component decides its own public names. Only what appears in `inputs` (and `outputs`) can be set
from outside:

| In `hostDirectives` | In the parent's template |
|---|---|
| `hostDirectives: [Highlight]` (shorthand) | the directive runs with its defaults |
| `inputs: ['appHighlight: glow']` | `glow="orange"` works |
| `inputs: ['appHighlight']` | `appHighlight="orange"` works, under the original name |

Bind a name that was not exposed — such as `[appHighlight]="'orange'"` from a component that does not
import `Highlight` itself — and the build fails: `NG8002: Can't bind to 'appHighlight' since it isn't a known property of 'app-special-card'.`
Outputs work the same way: `outputs: ['closed: dismissed']` would let the parent write
`(dismissed)="…"`. Inside `SpecialCard`, the component can also inject its own host directive with
`inject(Highlight)` (chapter 11).

> **You might think:** a host directive needs to be imported wherever the component is used.
>
> **Actually:** the component carries it. Users import only `SpecialCard`; the directive comes along,
> and its selector is not used at all.

## Why compose

> **Key idea:** keep behaviours **small**, and **assemble** them in components.

| Without host directives | With host directives |
|---|---|
| every use must add the attribute | the behaviour is always there |
| the component's API is the directive's API | the component chooses names, such as `glow` |
| behaviour copied into components | one directive, reused by many components |

A component can list several host directives, for example a highlight, a tooltip and a click-outside
detector, each a small directive you can test on its own.

## Common mistakes

- **`NG8002: Can't bind to 'appHighlight' since it isn't a known property of 'app-special-card'`.** The
  input is not exposed, or is exposed under another name. Add it to `inputs`, or use the alias, here
  `glow`.
- **The behaviour does not appear at all.** The directive is in the component's `imports` instead of
  `hostDirectives`. `imports` only allows using it in the template; `hostDirectives` applies it to the
  host.

## Recap

- `hostDirectives: [Highlight]` applies a directive to every instance of a component.
- Its inputs and outputs are private until listed; `'appHighlight: glow'` exposes one under a new name.
- Users import only the component; the host directive comes with it.

**You have finished chapter 10.** Next, chapter 11 moves shared data and logic out of components into
services.
