---
slug: utility-types
title: "Utility types, satisfies and as const"
topic: typescript-advanced
kind: task
summary: "Derive types with Partial, Pick, Omit, Record and Readonly; check values with satisfies; freeze literals with as const; and choose where to annotate."
goal: "Build a patch type and a new-drink type from Drink, check a config object with satisfies, and derive a union type from an as const array."
requires: [unions-and-narrowing]
aliases: [utility-types-and-satisfies, inference-boundaries]
api: ["Partial", "Omit", "satisfies"]
tags: [typescript, types]
related: [unions-and-narrowing, types-and-interfaces]
---
## Why you need it

> **Key idea:** derive types **from one source**, so a change to `Drink` updates every type built from it.

The café's `Drink` interface has `id`, `name`, `price` and `vegan`. The "new drink" form needs the
same fields without `id`. The "edit price" request needs any subset. Writing those as separate
interfaces means three copies to keep in sync: add a field to `Drink`, and the others silently fall
behind. **Utility types** build them from `Drink` itself.

> **Utility type:** a generic type built into TypeScript that transforms another type, for example
> making all its properties optional.

## Try it

```typescript
// src/app/drink.ts
export interface Drink {
  id: number;
  name: string;
  price: number;
  vegan: boolean;
}

export type NewDrink = Omit<Drink, 'id'>;                // ①
export type DrinkPatch = Partial<Omit<Drink, 'id'>>;     // ②
export type DrinkSummary = Pick<Drink, 'id' | 'name'>;   // ③
```

① Every field except `id`: what the form sends to the server.
② Every editable field optional: composing `Partial<Omit<Drink, 'id'>>` lets callers update any field without accidentally patching `id` (which plain `Partial<Drink>` would allow).
③ Only `id` and `name`: what a list needs.

**Result:** assigning `{ id: 1, name: 'Latte', price: 4 }` to `DrinkSummary` fails with *TS2353:
Object literal may only specify known properties, and 'price' does not exist in type 'DrinkSummary'*.
Adding a field to `Drink` updates `NewDrink` and `DrinkPatch` automatically.

| Utility | Result | Café example |
|---|---|---|
| `Partial<T>` | all properties optional | an update with only `price` |
| `Required<T>` | removes optional `?` modifiers (keeps `\| null` / `\| undefined`) | a form model with all keys present |
| `Pick<T, K>` | only the listed keys | a summary row |
| `Omit<T, K>` | all except the listed keys | a drink before it has an id |
| `Record<K, V>` | an object with keys `K` and values `V` | millilitres per size |
| `Readonly<T>` | top-level properties cannot be reassigned (shallow) | a drink in a signal |

`Record` with a union of keys requires every key: `Record<'S' | 'M' | 'L', number>` without `L` fails
with *TS2741: Property 'L' is missing*. `Readonly<T>` stops top-level reassignments (`frozen.price = 5`
fails with *TS2540*), but it is **shallow**—nested objects or arrays inside `T` can still be mutated
unless they are readonly too.

Other built-in utilities you will use often include `NonNullable<T>` (removes `null` and `undefined`
from a union, unlike `Required<T>`), `Exclude<T, U>`, `ReturnType<Fn>`, and `Parameters<Fn>`.

## satisfies

> **Key idea:** `satisfies` **checks** a value against a type but **keeps** the value's own, more precise type.

```typescript
// src/app/app-paths.ts
// Before: the annotation forgets which keys exist
const paths: Record<string, string> = { home: '/', menu: '/menu' };
paths.mnu.length;   // compiles, crashes at runtime
```

```typescript
// After: checked, and the keys are known
const paths = { home: '/', menu: '/menu' } satisfies Record<string, string>;
paths.mnu;          // error: Property 'mnu' does not exist
```

With the wide annotation, the misspelled key compiles; with `satisfies`, it fails immediately with
*TS2339*. A wrong value is still caught: `{ home: '/', menu: 5 } satisfies Record<string, string>` fails
with *TS2322: Type 'number' is not assignable to type 'string'*.

## as const

> **Key idea:** `as const` makes values **read-only literals**, so a type can be **derived** from them.

```typescript
// src/app/drink.ts
export const SIZES = ['S', 'M', 'L'] as const;             // ①
export type Size = (typeof SIZES)[number];                  // ②
```

① The array's type is `readonly ["S", "M", "L"]`, not `string[]`.
② Indexing with `number` gives the union of its items: `'S' | 'M' | 'L'`.

Now the list of sizes for a dropdown and the `Size` type come from one place: `const size: Size = 'XL'`
fails with *TS2322*, and `SIZES.push('XL')` fails with *TS2339: Property 'push' does not exist on type
'readonly ["S", "M", "L"]'*. Without `as const`, the item type is just `string`, and any text is
accepted. You can also combine both idioms—`as const satisfies Record<string, string>`—to freeze exact
literal values while validating their shape.

## Annotate or infer?

> **Key idea:** **annotate** at boundaries; let TypeScript **infer** inside.

| Where | Do |
|---|---|
| function parameters | annotate: TypeScript cannot guess them |
| return types of exported functions and services | annotate: the type is part of the contract |
| HTTP responses | annotate: `http.get<Drink[]>(...)` |
| signals that start empty or `null` | annotate: `signal<Drink \| null>(null)` |
| local variables, `computed` | infer: the value already has a precise type |

A signal created as `signal(null)` has the type `null` only. The annotation is what lets it later hold a
drink.

> **You might think:** more annotations always make code safer.
>
> **Actually:** an annotation can make a type **wider**, as `Record<string, string>` did above. Annotate
> boundaries, and let inference keep inner values precise.

## Common mistakes

- **A copied interface falls behind.** Derive it with `Omit`, `Pick` or `Partial` instead.
- **A config object accepts misspelled keys.** It is annotated with a wide type. Use `satisfies`.
- **A list and a union type disagree.** Derive the type from an `as const` array.
- **`signal(null)` cannot hold a drink later.** Annotate it: `signal<Drink | null>(null)`.

## Recap

- `Partial`, `Required`, `Pick`, `Omit`, `Record` and `Readonly` derive types from one source.
- `satisfies` checks a value without widening its type.
- `as const` makes read-only literals; `(typeof LIST)[number]` turns them into a union.
- Annotate parameters, exported return types, HTTP calls and empty signals; infer the rest.

**You have finished the Angular course.** You can build, structure, test and ship an Angular app.
