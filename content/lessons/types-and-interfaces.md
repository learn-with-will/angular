---
slug: types-and-interfaces
title: "Types and interfaces"
topic: typescript
kind: concept
summary: "What TypeScript adds to JavaScript, how to describe the shape of your data with an interface, and when TypeScript works out types by itself."
goal: "Read and write type annotations, describe an object with an interface, and explain why types do not exist at runtime."
requires: [application-startup]
aliases: [types-erased-at-runtime, describe-your-data, interface-type-class]
tags: [typescript, types, interface]
related: [classes, modules-and-decorators]
---
## Why you need it

> **Key idea:** TypeScript catches mistakes **while you write**, not when a customer sees them.

On the café's page, a latte costs 4 dollars. Somewhere in your code, someone writes the price as the
text `'four'` instead of the number `4`. In plain JavaScript, nothing complains. The mistake shows up
later, when the total on the page reads `NaN` or `four1`.

> **TypeScript:** JavaScript with types added. A tool checks the types, then turns the code into
> plain JavaScript for the browser.

> **Type:** a label that says what kind of value something holds, such as `number`, `string` (text)
> or `boolean` (true or false).

## Type annotations

> **Key idea:** `: number` after a name is a **promise** that TypeScript checks.

With `ng serve` running, add one line to `src/app/app.ts`, just above `@Component`:

```typescript
// src/app/app.ts (above @Component)
const price: number = 'four';
```

**Result:** the terminal and the browser show
`TS2322: Type 'string' is not assignable to type 'number'.` with the file, line and column. Change
it to `const price: number = 4;` and the error disappears. Then delete the line.

Do the experiments of this chapter inside `app.ts`. The dev server rebuilds only files that the app
uses, so a new file that nothing imports yet is not checked.

## Interfaces

> **Key idea:** an interface describes the **shape** of an object once, and TypeScript checks every
> object against it.

Every drink on the menu has the same three facts: an id, a name and a price.

> **Interface:** a description of the shape of an object: which properties it has, and the type of
> each one.

```typescript
// src/app/app.ts (below the import line)
interface Drink {                                          // ①
  id: number;
  name: string;
  price: number;
}

const latte: Drink = { id: 3, name: 'Latte', price: 4 };   // ②
const menu: Drink[] = [                                    // ③
  { id: 1, name: 'Espresso', price: 3 },
  { id: 3, name: 'Latte', price: 4 },
];
```

① `Drink` lists three properties and their types.
② `: Drink` says that `latte` must match that shape.
③ `Drink[]` means "a list of drinks". Every item is checked.

Now break it on purpose. Remove `, price: 4` from `latte`:

```text
TS2741: Property 'price' is missing in type '{ id: number; name: string; }' but required in type 'Drink'.
```

Put it back, misspelled as `prize: 4`. TypeScript even suggests the fix:

```text
TS2561: Object literal may only specify known properties, but 'prize' does not exist in type 'Drink'. Did you mean to write 'price'?
```

You will also meet `type Drink = { id: number; … }` in other code. For describing an object it does
the same job as an interface. Lesson 22.1 shows what only `type` can do.

## Type inference

> **Key idea:** you do **not** have to write a type on every line.

> **Type inference:** TypeScript working out a type from the value you give, without you writing it.

```typescript
// src/app/app.ts (an experiment; delete it afterwards)
let count = 0;      // TypeScript infers: number
count = 'two';      // TS2322: Type 'string' is not assignable to type 'number'.
```

In VS Code, hover over `count` to see the type TypeScript chose. Write a type yourself in three
cases: checking an object against a shape (`: Drink`), empty collections (`const cart: Drink[] = []`),
and function parameters. Under strict TypeScript, parameters have no starting value to infer from.
Let inference do the rest.

## Types disappear at runtime

> **Key idea:** types check **your code**, before it runs; the browser never sees them.

TypeScript works in two stages, and only the first knows about types. Here is what the second stage
does to the example above:

```typescript
// Before: what you write (TypeScript)
interface Drink { id: number; name: string; price: number; }
const latte: Drink = { id: 3, name: 'Latte', price: 4 };

// After: what the browser receives (JavaScript)
const latte = { id: 3, name: 'Latte', price: 4 };
```

The `interface` block and the `: Drink` label are gone.

> **You might think:** TypeScript also checks data that arrives while the app runs, such as a reply
> from a server.
>
> **Actually:** the types are removed before the code runs, so they cannot check that data. Chapter
> 14 shows how to handle it safely.

## Common mistakes

- **You expect the browser console to show a type error.** Type errors appear in the terminal and the
  editor, before the page runs. The browser only gets JavaScript.
- **TypeScript says `TS1005: ',' expected.`** Inside an object literal, separate properties with
  commas: `{ id: 3, name: 'Latte' }` (interfaces typically use semicolons).

## Recap

- TypeScript is JavaScript with types, checked before the code runs.
- An `interface` describes the shape of an object; `: Drink` and `: Drink[]` check values against it.
- TypeScript infers types from values; write them where it cannot, such as for an empty list.
- Types are removed before the browser gets the code.

**You can now read the types in any Angular file.** Next, lesson 2.2 explains classes, the shape every
component has.
