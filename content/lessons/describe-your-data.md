---
slug: describe-your-data
title: "Describe your data with types"
topic: typescript-basics
kind: task
summary: "Write down once what a drink looks like, and let TypeScript check every drink you create."
goal: "Describe a drink with an interface, and let TypeScript work out the types you did not write."
requires: [types-erased-at-runtime]
tags: [typescript, interface, inference]
related: [classes-and-this, imports-and-decorators]
---
## Why you need it

Every drink on the café's menu has the same three facts: an id, a name and a price. You will create
many drinks. If one of them forgets its price, or spells it `prize`, the menu breaks in a way that is
hard to find.

You can write down once what a drink looks like. Then TypeScript checks every drink against it.

> **Interface:** a description of the shape of an object: which properties it has, and the type of
> each one.

## Try it

**Step 1. Describe a drink.** In `src/app/app.ts`, below the `import` line, add an interface and
one drink that uses it:

```typescript
// src/app/app.ts (below the import line)
interface Drink {                                       // ①
  id: number;
  name: string;
  price: number;
}

const latte: Drink = { id: 3, name: 'Latte', price: 4 };  // ②
```

① `Drink` lists the three properties and their types.
② `: Drink` says that `latte` must match that shape.

**Result:** after you save, there is no error, and the page looks the same as before.

**Step 2. Forget the price.** Remove `, price: 4` and save.

**Result:** the terminal shows:

```text
TS2741: Property 'price' is missing in type '{ id: number; name: string; }' but required in type 'Drink'.
```

**Step 3. Misspell it.** Put it back as `prize: 4` and save.

**Result:** TypeScript even suggests the fix:

```text
TS2561: Object literal may only specify known properties, but 'prize' does not exist in type 'Drink'. Did you mean to write 'price'?
```

Correct it to `price: 4`. The error disappears.

**Step 4. Describe a list of drinks.** Add square brackets after the type:

```typescript
// src/app/app.ts (below the latte line)
const menu: Drink[] = [
  { id: 1, name: 'Espresso', price: 3 },
  { id: 3, name: 'Latte', price: 4 },
];
```

`Drink[]` means "a list of drinks". Every item is checked like `latte` was.

## How it works

You do not have to write a type on every line. When a value is set right away, TypeScript works out
its type from the value.

> **Type inference:** TypeScript working out a type from the value you give, without you writing it.

```typescript
// src/app/app.ts (an experiment; delete it afterwards)
let count = 0;      // TypeScript infers: number
count = 'two';      // TS2322: Type 'string' is not assignable to type 'number'.
```

In VS Code, hover over `count` to see the type TypeScript chose. So write a type yourself in two
cases: to check an object against a shape (`: Drink`), and when the value alone cannot say what
will go in it, such as an empty list. Let inference do the rest.

## Common mistakes

- **TypeScript says `TS1005: ',' expected.`** Inside an object, properties are separated by commas:
  `{ id: 3, name: 'Latte' }`. Semicolons belong in the interface, not in the object.

## Recap

- An `interface` describes the shape of an object once, such as `Drink`.
- `: Drink` and `: Drink[]` make TypeScript check a drink, or a list of drinks, against that shape.
- When a value is set right away, TypeScript infers its type; write types where it cannot.
