---
slug: attribute-directives
title: "Attribute directives and host bindings"
topic: directives
kind: task
summary: "Build an attribute directive that reacts to its host element's events and changes its styles, with inputs and the host property."
goal: "Write an attribute directive with an input, host bindings and host event listeners, and find out why a directive does nothing."
requires: [directive-types]
aliases: [attribute-directive, host-bindings, pitfall-silent-directive]
api: ["host", "@Directive"]
tags: [directives, host, events]
related: [directive-composition]
---
## Why you need it

> **Key idea:** one directive, written once, gives **many elements** the same behaviour.

On the menu, the row under the mouse pointer should light up, so customers see which drink they are
about to add. The same effect would be nice on cart lines and on the special-offers list. Writing
mouse handlers and a "hovered" field in every component would repeat the same code three times.
An attribute directive does it once, for any element.

## Try it

**Step 1. Generate it.** Run `ng generate directive highlight`. It creates `src/app/highlight.ts` with
the selector `[appHighlight]`. Fill it in:

```typescript
// src/app/highlight.ts
import { Directive, input, signal } from '@angular/core';

@Directive({
  selector: '[appHighlight]',
  host: {
    '[style.backgroundColor]': 'active() ? color() : null',   // ①
    '(mouseenter)': 'active.set(true)',                         // ②
    '(mouseleave)': 'active.set(false)',
  },
})
export class Highlight {
  readonly color = input('lightyellow', {
    alias: 'appHighlight',                                      // ③
    transform: (value: string) => value || 'lightyellow',      // ④
  });
  protected readonly active = signal(false);
}
```

① While the pointer is over the host, its background is the chosen colour; otherwise no colour.
② Listen to events on the host, as with `(mouseenter)` in a template.
③ `alias` lets the attribute itself carry the value: `appHighlight="lightblue"`.
④ A bare `appHighlight` passes an empty string; the transform turns that into the default colour.

**Step 2. Use it.** Add `Highlight` to the menu's `imports`, then:

```html
<!-- src/app/menu/menu.html -->
<p appHighlight="lightblue">Latte $4</p>
<p appHighlight>Mocha $5</p>
```

**Result:** move the pointer over *Latte*: its background turns light blue. Over *Mocha*: light
yellow. Move away, and the colour goes.

## The host property

> **Key idea:** `host` uses **template syntax** to bind things on the directive's element.

| In `host` | Effect on the host element |
|---|---|
| `'[style.backgroundColor]': 'expr'` | binds a style |
| `'[class.active]': 'expr'` | adds a class while `expr` is true |
| `'[attr.title]': 'expr'` | binds an attribute |
| `'(mouseenter)': 'code'` | runs code on an event of the host |
| `'(document:keydown.escape)': 'code'` | listens on the whole `document` (or `window`) |
| `role: 'button'` | sets a fixed attribute |

The expressions are evaluated against the directive's class, just as a template is evaluated against
its component's class. Keep state that the host shows in signals, such as `active` above, so the page
updates correctly.

Older code uses the `@HostBinding()` and `@HostListener()` decorators on fields and methods for the
same job. They still work, but the Angular style guide recommends `host`, which keeps everything the
directive does to its element in one place.

> **You might think:** a directive should change its element through code such as
> `inject(ElementRef).nativeElement.style.background = 'yellow'`.
>
> **Actually:** that bypasses Angular's bindings, so Angular no longer knows what the element shows,
> and code that expects a real browser element can fail when the app renders on a server (chapter
> 19). Bind through `host` instead.

## A directive that does nothing

> **Key idea:** an attribute Angular does not recognise is **valid HTML**, so mistakes are **silent**.

`<app-drink-card>` without its import is an error, because the browser has no such element. But
`<p appHighlight>` without the import is a normal paragraph with an extra attribute: no error, no
warning, no highlight. When a directive seems dead, check in this order:

| Check | Fix |
|---|---|
| Is the directive in the `imports` of the component whose template uses it? | Add it there |
| Does the selector have brackets, `'[appHighlight]'`? | Without brackets it matches only an element named `<appHighlight>`, and the build warns `NG8113` |
| Does the attribute name match the selector exactly? | `appHighLight` is a different attribute |

A quick test: write the attribute as a binding, `[appHighlight]="'pink'"`. If the directive is not
imported, Angular now reports that it cannot bind to `appHighlight`, and the silent failure becomes
a loud one.

## Common mistakes

- **Nothing happens on hover, and there is no error.** The component that uses `appHighlight` does not
  import `Highlight`. Add it to that component's `imports`.
- **The colour sticks after the pointer leaves.** The `(mouseleave)` entry is missing or misspelled
  in `host`. Every state you turn on needs a way back.
- **`<p appHighlight>` shows no colour, but `appHighlight="pink"` works.** The input has no default for
  an empty value. Add a `transform` that falls back to a default colour.

## Recap

- An attribute directive has a selector in brackets, inputs, and a `host` property.
- `host` binds styles, classes and attributes, and listens to events, with template syntax.
- `alias` lets the attribute itself carry the input's value.
- A directive that is not imported fails silently; a binding makes the mistake visible.

**You can now give any element a new behaviour.** Next, lesson 10.3 shows how a directive can add and
remove elements.
