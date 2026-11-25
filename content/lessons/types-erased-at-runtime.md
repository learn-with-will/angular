---
slug: types-erased-at-runtime
title: "Why Angular uses TypeScript"
topic: typescript-basics
kind: concept
summary: "See how TypeScript catches a mistake before the page ever runs, and what is left of your types in the browser."
goal: "Explain how TypeScript catches mistakes before your code runs, and why the types are gone when it runs."
requires: [first-change]
tags: [typescript, types, compiler]
related: [describe-your-data]
---
## Why you need it

On the café's page, a latte costs 4 dollars. Somewhere in your code, someone writes the price as the
text `'four'` instead of the number `4`. In plain JavaScript, nothing complains. The mistake only
shows up later, when the total on the page reads `NaN` or `four1`.

Angular code is written in TypeScript so that this kind of mistake is caught while you write, not
when a customer sees it.

> **TypeScript:** JavaScript with types added. A tool checks the types, then turns the code into
> plain JavaScript for the browser.

> **Type:** a label that says what kind of value something holds, such as `number`, `string`
> (text) or `boolean` (true or false).

## Try it

**Step 1. Write a mistake on purpose.** With `ng serve` running, open `src/app/app.ts` and add one
line just above `@Component`:

```typescript
// src/app/app.ts (top of the file)
import { Component, signal } from '@angular/core';

const price: number = 'four';
```

`: number` says that `price` must hold a number. `'four'` is text. Save the file.

**Result:** the terminal shows an error, and the browser shows the same error in a box, with the
file, line and column:

```text
TS2322: Type 'string' is not assignable to type 'number'.
```

**Step 2. Fix it.** Change the line to `const price: number = 4;` and save. The error box
disappears. Then delete the line: you will not need it again.

## How it works

TypeScript works in two stages, and only the first one knows about types:

```flow
ts: Your .ts files | code with types @primary
check: TypeScript | checks the types, reports errors @amber
js: Plain JavaScript | the same code, types removed @blue
browser: The browser | runs the JavaScript @green
ts -> check
check -> js: compiles
js -> browser
```

Here is what the second stage does to a small example. The `interface` block describes what a
drink looks like; you will write one yourself in the next lesson. First what you write, then what
the browser receives:

```typescript
// You write (TypeScript)
interface Drink {
  id: number;
  name: string;
  price: number;
}
const latte: Drink = { id: 3, name: 'Latte', price: 4 };
const withMilk: number = latte.price + 1;

// The browser receives (JavaScript)
"use strict";
const latte = { id: 3, name: 'Latte', price: 4 };
const withMilk = latte.price + 1;
```

Every type is gone: the `interface` block and the `: Drink` and `: number` labels. (The first line,
`"use strict";`, is a JavaScript setting the compiler adds.) So types check **your code**, before it
runs. They cannot check data that only arrives while the app runs, such as data from a server. You
will deal with that in chapter 14.

## Common mistakes

- **You expect the browser console to show a type error.** Type errors appear in the terminal and in
  the editor, before the page runs. The browser only gets JavaScript, where the types no longer exist.

## Recap

- TypeScript is JavaScript with types, checked before the code runs.
- A type error such as `TS2322` names the file, line and column, like any other error.
- The types are removed before the browser gets the code, so they cannot check data at runtime.
