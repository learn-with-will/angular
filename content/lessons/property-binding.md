---
slug: property-binding
title: "Property, attribute, class and style binding"
topic: templates
kind: task
summary: "Set element properties, attributes, classes and styles from the class with square brackets."
goal: "Bind a property, an attribute, a class and a style to values from the class, and choose the right kind of binding."
requires: [interpolation]
aliases: [attribute-binding, class-and-style-binding]
api: ["[property]", "[attr.x]", "[class.x]"]
tags: [templates, binding, css]
related: [event-binding]
---
## Why you need it

> **Key idea:** square brackets **connect** an element's setting to a value in your class.

The drink card needs a photo, an **Add** button that is switched off when the drink is sold out, and
a grey look for sold-out drinks. Each of these is a *setting* of an element, not text inside it:
the image's address, the button's disabled state, the paragraph's classes. `{{ }}` only makes text.
For settings you use square brackets.

## Property binding

> **Key idea:** `[property]="expression"` sets the element's property to the **real value** of the
> expression.

> **Property binding:** `[name]="expression"` on an element. Angular sets the element's property
> `name` to the value of the expression, and updates it when the value changes.

## Try it

Add a photo, a sold-out state and an **Add** button to the card. In the class:

```typescript
// src/app/drink-card/drink-card.ts (new fields in the class)
protected readonly imageUrl = 'latte.jpg';
protected readonly soldOut = false;
```

In the template:

```html
<!-- src/app/drink-card/drink-card.html (add below the price) -->
<img [src]="imageUrl" [alt]="'Photo of ' + name" width="80" />
<button [disabled]="soldOut">Add</button>
```

**Result:** the image tag points to `latte.jpg` with the alternative text *Photo of Latte* (the
picture shows once you put a `latte.jpg` file in the `public/` folder). The **Add** button can be
clicked. Change `soldOut` to `true` and save: the button turns grey and cannot be clicked.

The value keeps its type. `[disabled]="soldOut"` gives the button a real `true` or `false`, which is
exactly what `disabled` needs.

> **You might think:** `disabled="{{ soldOut }}"` does the same job.
>
> **Actually:** interpolation turns `false` into the string `"false"` and assigns that non-empty
> string to the button's `disabled` DOM property. JavaScript treats any non-empty string as truthy,
> so the button stays **disabled**.

## Attribute binding

> **Key idea:** a few HTML attributes have **no property**; bind those with `[attr.name]`.

Most HTML attributes, such as `src` and `disabled`, have a matching property, and Angular binds
the property. A few do not, such as `colspan` on a table cell:

```text
NG8002: Can't bind to 'colspan' since it isn't a known property of 'td'.
```

For those, write `attr.` in front: `<td [attr.colspan]="2">`. You will mostly need it for table
cells, SVG drawings, and accessibility attributes such as `aria-label`, which describe a button to
people who use a screen reader:

```html
<!-- src/app/drink-card/drink-card.html -->
<button [attr.aria-label]="'Add ' + name">+</button>
```

**Result:** a screen reader announces the button as *Add Latte*. Newer Angular versions also accept
`[aria-label]="…"` without `attr.`; both work in Angular 22.

## Class binding

> **Key idea:** `[class.name]="condition"` adds the class **only while** the condition is true.

```html
<!-- src/app/drink-card/drink-card.html -->
<p class="card" [class.sold-out]="soldOut" [class.popular]="price > 3">{{ name }}</p>
```

**Result:** with `soldOut` false and `price` 4, the paragraph has the classes `card popular`. The
static class `card` always stays; bound classes are added and removed around it.

For several classes on one element, the object form puts each class next to its condition:
`[class]="{ 'sold-out': soldOut, popular: price > 3 }"`. Write class names with a dash in quotes.

## Style binding

> **Key idea:** `[style.property]` sets **one** CSS property from your data.

```html
<!-- src/app/drink-card/drink-card.html -->
<p [style.color]="soldOut ? 'gray' : 'black'" [style.width.px]="price * 40">{{ name }}</p>
```

**Result:** the paragraph gets `color: black; width: 160px;`. The `.px` after the property name adds
the unit, so the expression can be a plain number.

Prefer classes for fixed looks such as "sold out", and keep style binding for values that really
come from data, such as a width.

## Which binding?

```tree
What do you want to set?
  Text inside the element
    [text] Interpolation | {{ name }} @blue
  A property of the element
    [prop] Property binding | [disabled]="soldOut" @green
  An attribute with no property
    [attr] Attribute binding | [attr.colspan]="2" @amber
  A class or one style
    [css] Class or style binding | [class.popular]="price > 3" @primary
```

## Common mistakes

- **`NG5002: Parser Error: Got interpolation ({{}}) where expression was expected`.** The template
  mixes both syntaxes: `[disabled]="{{ soldOut }}"`. Square brackets already take an expression:
  `[disabled]="soldOut"`.
- **A button stays disabled although the value is `false`.** The template uses
  `disabled="{{ soldOut }}"`. Use property binding: `[disabled]="soldOut"`.
- **`NG8002: Can't bind to 'colspan' since it isn't a known property of 'td'`.** The attribute has no
  matching property. Use `[attr.colspan]`.

## Recap

- `[property]="expression"` sets an element's property and keeps the value's type.
- `[attr.name]` binds attributes that have no property, such as `colspan`, SVG attributes, and traditionally ARIA attributes.
- `[class.name]` and `[class]="{ … }"` add classes while a condition is true; static classes stay.
- `[style.property]` and `[style.width.px]` set single styles from data.

**You can now control how each element looks and behaves.** Next, lesson 4.3 makes the page react
when the user clicks or types.
