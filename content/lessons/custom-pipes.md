---
slug: custom-pipes
title: "Custom pipes"
topic: pipes
kind: task
summary: "Write your own pipe with @Pipe and transform(), understand pure and impure pipes, and format values in TypeScript code."
goal: "Create a pure custom pipe with an argument, explain when a pure pipe runs, and format values in a class with formatCurrency."
requires: [built-in-pipes]
aliases: [custom-pipe, pure-and-impure-pipes, pipes-in-typescript]
api: ["@Pipe", "PipeTransform"]
tags: [pipes, custom-pipe, pure]
related: [built-in-pipes, computed-signals]
---
## Why you need it

> **Key idea:** a custom pipe gives **one formatting rule** a name you can use in every template.

The café sells cups by size in millilitres. American customers prefer ounces. Every template that
shows a size needs the same rule: *350 ml*, or *12 oz* after converting. Writing the arithmetic in
each template would repeat it everywhere. A pipe of your own puts the rule in one place.

## Try it

**Step 1. Write the pipe.** Run `ng generate pipe size-label`. It creates `src/app/size-label-pipe.ts`
(and a test), with an empty `transform`. Replace it with:

```typescript
// src/app/size-label-pipe.ts
import { Pipe, PipeTransform } from '@angular/core';

@Pipe({ name: 'sizeLabel' })                                   // ①
export class SizeLabelPipe implements PipeTransform {
  transform(ml: number, unit: 'ml' | 'oz' = 'ml'): string {    // ②
    const amount = unit === 'oz' ? Math.round(ml / 29.57) : ml;
    return `${amount} ${unit}`;
  }
}
```

① `name` is what templates write after `|`.
② `transform` receives the value on the left of `|` (`ml`), then each argument. `'ml' | 'oz'` means
the argument may only be one of these two texts; `= 'ml'` makes it optional.

**Step 2. Use it.** Import `SizeLabelPipe` in the component, then:

```html
<!-- src/app/menu/menu.html -->
<p>Latte {{ 350 | sizeLabel }}</p>
<p>Latte {{ 350 | sizeLabel: 'oz' }}</p>
```

**Result:** *Latte 350 ml* and *Latte 12 oz*. Write `sizeLabel: 'cups'`, and the build stops with
`TS2345: Argument of type '"cups"' is not assignable to parameter of type '"ml" | "oz" | undefined'`.

> **Pipe class:** a class with `@Pipe` and a `transform()` method. Angular calls `transform` with
> the value and the arguments, and shows what it returns.

## Pure pipes

> **Key idea:** a pure pipe runs again **only when its input or any of its arguments is a new value**.

Pipes are **pure** by default. Angular remembers the last input and arguments, and while they are the
same, it reuses the last result without calling `transform`. If you add `console.log` inside
`sizeLabel`, it runs once per binding when the page opens, and stays quiet during clicks elsewhere
on the page.

"The same" means the same value for numbers and text, and the **same object** for lists and objects.
Here is the catch, with a signal list and a pipe that counts drinks:

```typescript
protected readonly cart = signal(['Latte']);

// Before: pushes into the same list; a pure pipe sees no change
add(): void {
  this.cart().push('Mocha');
}

// After: a new list; the signal and every pure pipe notice
add(): void {
  this.cart.update((list) => [...list, 'Mocha']);
}
```

With `push`, `{{ cart() | drinkCount }}` kept showing *1 drink* after the click. It is the same rule as
for signals (lesson 6.2): give Angular a **new** list, not a changed one.

> **You might think:** marking the pipe `pure: false` is a good fix.
>
> **Actually:** an impure pipe runs on **every** check of the page, which costs time on big pages.
> It did show *2 drinks* in the test, but the right fix is a new list. For values calculated from
> signals, `computed()` is usually better than any pipe.

## Formatting in TypeScript

> **Key idea:** pipes are for **templates**; the class uses **functions** with the same rules.

`|` means something else in TypeScript, so you cannot write `price | currency` in a class. For a page
title, a file export or a message, `@angular/common` has functions that format like the pipes:

| Pipe | Function |
|---|---|
| `currency` | `formatCurrency(value, locale, symbol, code)` |
| `date` | `formatDate(value, format, locale)` |
| `number` | `formatNumber(value, locale, digits)` |
| `percent` | `formatPercent(value, locale, digits)` |

```typescript
// src/app/receipt/receipt.ts (inside the class)
private readonly locale = inject(LOCALE_ID);
protected readonly total = formatCurrency(12.5, this.locale, '$', 'USD');   // "$12.50"
```

Import `formatCurrency` from `@angular/common`, and `inject` and `LOCALE_ID` from `@angular/core`
(chapter 11 explains `inject`; keep it in a field or constructor, not a method). `LOCALE_ID` is the
app's locale, which the pipes read by themselves.

For a rule of your own, such as the size label, write it once as a plain function and call that
function both from the pipe's `transform` and from your classes.

## Common mistakes

- **`NG8004: No pipe found with name 'sizeLabel'.`** The pipe class is not in the component's
  `imports`, or the template uses a different name from `@Pipe({ name })`.
- **The pipe shows an old result after the list changed.** The list was changed with `push()` or a
  property was set in place. Give the field a new list or object.
- **The page is slow, and a pipe has `pure: false`.** It runs on every check. Make it pure and pass new
  values, or move the calculation into a `computed()`.

## Recap

- `@Pipe({ name })` plus `transform(value, ...args)` creates a pipe; import its class to use it.
- Pipes are pure by default: they run again only when the input or any argument changes.
- `pure: false` runs a pipe on every check; prefer new objects or `computed()`.
- In TypeScript, use `formatCurrency`, `formatDate`, `formatNumber` and `formatPercent`.

**You have finished chapter 9.** Next, chapter 10 adds behaviour to elements with directives.
