---
slug: interpolation
title: "Interpolation and template expressions"
topic: templates
kind: task
summary: "Show values from the class in the template with {{ }}, and learn what a template expression may and may not contain."
goal: "Show fields and simple calculations with interpolation, and write template expressions that Angular accepts."
requires: [project-drink-card]
aliases: [template-expressions]
api: ["{{ }}"]
tags: [templates, interpolation, expressions]
related: [property-binding, event-binding]
---
## Why you need it

> **Key idea:** the template **describes** what to show; Angular fills in the values.

The drink card shows `{{ name }}` and `{{ price }}`. You have used the double braces since chapter 1
without a proper look. The café now wants more on the card: the name in capitals, the price with a
cookie, and a *Large* label for drinks over $3. All of that fits between the braces, as long as you
know the rules.

## Interpolation

> **Key idea:** `{{ }}` turns a value into **text** on the page.

> **Interpolation:** writing `{{ expression }}` in a template. Angular works out the expression and
> puts the result into the page as text.

## Try it

Change the drink card's template:

```html
<!-- src/app/drink-card/drink-card.html -->
<h3>{{ name.toUpperCase() }}</h3>
<p>{{ description }}</p>
<p class="price">${{ price }} · with a cookie ${{ price + 2 }}</p>
<p>{{ price > 3 ? 'Large' : 'Small' }}</p>
```

**Result:** the card shows *LATTE*, the description, *$4 · with a cookie $6*, and *Large*.

Each `{{ }}` holds a small piece of code:

| You write | It means | Shows |
|---|---|---|
| `{{ name.toUpperCase() }}` | call a string method on the field | `LATTE` |
| `{{ price + 2 }}` | arithmetic | `6` |
| `{{ price > 3 ? 'Large' : 'Small' }}` | "if … then … else …" in one line | `Large` |

The last one uses the **ternary operator**, `condition ? valueIfTrue : valueIfFalse`. You will use
it often in templates.

## Template expressions

> **Key idea:** Angular looks up **every name** in an expression on the component's **class**.

> **Template expression:** the code inside `{{ }}`, or inside the quotes of a binding. Angular
> evaluates it against the component, not against the whole JavaScript world.

That one rule explains the errors you will meet. Try `{{ Math.max(1, price) }}`:

```text
TS2339: Property 'Math' does not exist on type 'DrinkCard'.
```

Angular looked for `Math` on the class `DrinkCard`, the way it looks for `price`, and did not find
it. Built-in names such as `Math`, `window` or `console` are not available in templates.

Expressions are also limited to *reading*:

| Allowed | Not allowed |
|---|---|
| fields and methods of the class: `price`, `name.toUpperCase()` | `new Date()` |
| arithmetic and comparisons: `price + 2`, `price > 3` | assignments such as `count = 5` |
| the ternary operator: `soldOut ? 'Sold out' : 'Available'` | several statements separated by `;` |
| a fallback for `null` or `undefined`: `nickname ?? 'No nickname'` | built-in globals: `Math`, `window`, `console` |

> **You might think:** you can write any JavaScript between the braces.
>
> **Actually:** a template expression is a small, safe part of JavaScript that can only read the
> component's data. Anything bigger belongs in a method or field of the class.

When you need `Math` or a `Date`, compute the value in the class and show the field:
`protected readonly maxPrice = Math.max(3, 4, 5);` and then `{{ maxPrice }}`.

## Text, not HTML

> **Key idea:** interpolation **always** produces text, never HTML.

If a field holds `'<b>hot</b>'`, `{{ }}` shows the characters `<b>hot</b>` on the page, not a bold
word. Angular escapes the value. This protects your page: text typed by a user can never run as code
inside it.

`null` and `undefined` show nothing. If `nickname` is `null`, `[{{ nickname }}]` shows `[]`, not the
word *null*. To show a fallback, use `??`: `{{ nickname ?? 'No nickname' }}` shows *No nickname*.

## Common mistakes

- **`NG5002: Parser Error: Bindings cannot contain assignments`.** The template says something like
  `{{ count = 5 }}`. A template expression may only read. Change the field in a method of the class,
  called from an event (lesson 4.3).
- **`TS2339: Property 'new' does not exist on type 'DrinkCard'` and `NG5002: Parser Error: Unexpected token 'Date'`.**
  The template says `{{ new Date() }}`. Create the date in the class, in a field, and show the field.
- **The page is slow, and a method in `{{ }}` does heavy work.** Angular may evaluate an expression
  many times. Keep expressions cheap; lesson 6.3 shows how to calculate a value once and reuse it.

## Recap

- `{{ expression }}` shows the result of an expression as text; HTML in the value is shown, not run.
- Angular looks up every name in a template expression on the component's class.
- Expressions can read, calculate and choose (`? :`, `??`), but cannot assign, use `new` or use globals.

**You can now show any value from the class.** Next, lesson 4.2 sets element properties, such as an
image's address or a button's disabled state.
