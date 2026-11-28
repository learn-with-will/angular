---
slug: component-styles
title: "Component styles and view encapsulation"
topic: components
kind: concept
summary: "Why a component's CSS cannot leak into the rest of the page, how to style the component's own tag with :host, and where global styles go."
goal: "Style a component without affecting others, style its host element with :host, and choose between component and global styles."
requires: [component-composition]
aliases: []
api: [":host"]
tags: [components, css, encapsulation]
related: [project-drink-card]
---
## Why you need it

> **Key idea:** in plain CSS, **any rule can hit any element**, so changing one page can break another.

Suppose the menu's CSS says `p { color: red; }` to colour its intro line. In a normal website, every
paragraph on the page turns red, including the description inside each drink card. Big sites spend a
lot of effort avoiding that kind of accident. Angular avoids it for you.

## Scoped styles

> **Key idea:** a component's CSS applies to **its own template only**.

Try it. Give the menu an intro line and a red paragraph rule:

```html
<!-- src/app/menu/menu.html -->
<h2>{{ cafeName }} menu</h2>
<p class="intro">Today's drinks:</p>
<app-drink-card />
```

```css
/* src/app/menu/menu.css */
p {
  color: red;
}
```

Then put a paragraph in the card's template, `<p>Espresso with steamed milk.</p>`.

**Result:** *Today's drinks:* is red. The paragraph inside the drink card stays black. Remove
`p { color: red; }` from `menu.css` before continuing so it does not stay in your menu styles.

> **You might think:** a component's CSS also styles the components inside it.
>
> **Actually:** each component has its own scope. The menu's `p` rule stops at the `<app-drink-card>`
> tag.

## How Angular scopes styles

> **Key idea:** Angular adds a **unique attribute** to the component's elements and to its CSS rules.

Open the developer tools (F12) and look at the menu in the Elements tab:

```html
<app-menu _nghost-ng-c1817907438="">
  <p _ngcontent-ng-c1817907438="" class="intro">Today's drinks:</p>
  <app-drink-card _ngcontent-ng-c1817907438="" _nghost-ng-c1857389202="">
    <p _ngcontent-ng-c1857389202="">Espresso with steamed milk.</p>
  </app-drink-card>
</app-menu>
```

The numbers differ in your app. Every element of the menu's template carries the menu's attribute,
and Angular rewrites the rule `p` into "a `p` with the menu's attribute". The card's paragraph carries
the card's attribute instead, so the rule does not match it.

> **View encapsulation:** Angular keeping each component's styles inside that component.

The default mode is called `Emulated`, because Angular imitates isolation with attributes. You can
change it with the `encapsulation` field of `@Component`, but you will rarely need to:

| Mode | What happens |
|---|---|
| `Emulated` (default) | Styles are scoped with generated attributes |
| `None` | The component's styles become global and affect the whole page |
| `ShadowDom` | The browser's own shadow DOM isolates the component |

## The :host selector

> **Key idea:** `:host` styles the component's **own tag**, the host element.

The card's border and padding belong on the `<app-drink-card>` tag itself, the host element from
lesson 3.1. Inside a component's CSS, `:host` selects it:

```css
/* src/app/drink-card/drink-card.css */
:host {
  display: block;
  max-width: 16rem;
  padding: 1rem;
  border: 1px solid #d8c8b8;
  border-radius: 0.75rem;
}
```

**Result:** each card gets its own box.

`display: block` matters. The browser treats an unknown tag such as `<app-drink-card>` like a
`<span>`: inline, so width, padding and margins behave strangely. Most components that draw a box
start their CSS with `:host { display: block; }`.

Note that inheritable CSS properties set on `:host` (such as `color` or `font-family`) still inherit
into child components through normal CSS inheritance, even though selectors stay scoped.

## Global styles

> **Key idea:** rules for the **whole site** go in `src/styles.css`.

Some rules really should apply everywhere: the page's font, its background colour, a reset. Put them
in `src/styles.css`, the file `ng new` created for this purpose. Angular does not scope it.

```css
/* src/styles.css */
body {
  margin: 0;
  font-family: system-ui, sans-serif;
}
```

Keep everything else in the component it belongs to. Then a component's look travels with it, and
deleting a component deletes its styles too.

## Common mistakes

- **Width, height or margin on the component seems to do nothing.** The host element is inline by
  default. Add `:host { display: block; }` to the component's CSS.
- **A rule in the menu's CSS does not reach the drink cards.** That is view encapsulation working.
  Put the rule in `drink-card.css`, or, if it is meant for the whole site, in `src/styles.css`.
- **A component's styles suddenly affect the whole page.** Its `@Component` has
  `encapsulation: ViewEncapsulation.None`. Remove that line unless the global effect is what you want.

## Recap

- A component's CSS applies only to its own template; Angular scopes it with generated attributes.
- `:host` styles the component's own tag; start with `display: block` for box-shaped components.
- Site-wide rules go in `src/styles.css`.

**You can now style each component on its own.** Next, lesson 3.4 puts chapter 3 together in a
small project: the drink card.
