---
slug: unions-and-narrowing
title: "Union types and narrowing"
topic: typescript-advanced
kind: concept
summary: "Union types for values of several shapes, narrowing them with checks, discriminated unions for states, and unknown for untrusted data."
goal: "Model a loading state as a discriminated union, narrow unions and unknown values, and make a switch fail to compile when a case is missing."
requires: [cli-maintenance]
aliases: [discriminated-unions, narrowing-unknown]
api: ["unknown", "never"]
tags: [typescript, types]
related: [types-and-interfaces, utility-types]
---
## Why you need it

> **Key idea:** a **union** type says "one of these"; **narrowing** lets TypeScript know **which** one at each line.

The order page is loading, or it has drinks, or it failed with a message. With three separate fields,
`loading`, `drinks` and `error`, nothing stops a bug where `loading` is true **and** an error is shown.
A union type describes exactly the three allowed states, and the compiler makes sure each one is
handled.

> **Union type:** a type written `A | B`: a value of it is either an `A` or a `B`.

## Unions of values

```typescript
// src/app/drink.ts
type Size = 'S' | 'M' | 'L';

const ok: Size = 'M';
const bad: Size = 'XL';      // error
```

In a test, the last line failed with *TS2322: Type '"XL"' is not assignable to type 'Size'*. A union of
literal values is a precise list of what is allowed, checked while you type.

`Drink | null` is a union too. In strict mode, using it without a check fails: `d.price` gave
*TS18047: 'd' is possibly 'null'*.

## Narrowing

> **Key idea:** after a **check**, TypeScript treats the value as the **narrower** type inside that branch.

```typescript
// Inside a function
function priceLabel(d: Drink | null): string {
  if (d === null) {
    return 'Sold out';
  }
  return `$${d.price}`;        // here d is Drink
}
```

| Check | Narrows to |
|---|---|
| `x === null`, `x !== undefined` | without null or undefined |
| `typeof x === 'string'` | `string` |
| `Array.isArray(x)` | an array |
| `'price' in x` | the members that have `price` |
| `x.status === 'ready'` | the union member with that `status` |

## Discriminated unions

> **Key idea:** give each state a **common literal field**, and TypeScript can tell the states apart.

```typescript
// src/app/order/order-state.ts
type OrderState =
  | { status: 'loading' }
  | { status: 'ready'; drinks: Drink[] }
  | { status: 'failed'; error: string };
```

`status` is the **discriminant**: a field with a different literal value in each member. Checking it
narrows the whole object:

```typescript
// src/app/order/order-state.ts
function label(state: OrderState): string {
  switch (state.status) {
    case 'loading':
      return 'Loading…';
    case 'ready':
      return `${state.drinks.length} drinks`;   // drinks exists here
    case 'failed':
      return state.error;                       // error exists here
  }
}
```

Without a check, the fields are not available: `state.drinks` failed with *TS2339: Property 'drinks'
does not exist on type 'OrderState'*. That is the protection: you cannot read drinks from a state that
has none.

In a component, keep the state in one signal: `state = signal<OrderState>({ status: 'loading' })`, and
use `@switch (state().status)` in the template.

## Exhaustive checks with never

> **Key idea:** assign the leftover value to **never**, and adding a new state breaks the build **where it is not handled**.

```typescript
// Inside the switch
default: {
  const unhandled: never = state;
  return unhandled;
}
```

`never` is the type with no values. If every case is handled, nothing is left in `default`, and the
assignment compiles. In a test, one `switch` forgot `'failed'` and failed with *TS2322: Type '{ status:
"failed"; error: string; }' is not assignable to type 'never'*: the error names the missing case.

## unknown instead of any

> **Key idea:** `any` turns checks **off**; `unknown` forces you to **check** before use.

Data from `JSON.parse`, `localStorage` or an outside script has no known type. Type it `unknown`, and
narrow it:

```typescript
// src/app/storage.ts
function isDrink(value: unknown): value is Drink {                          // ①
  return typeof value === 'object' && value !== null && 'name' in value && 'price' in value;
}

const saved: unknown = JSON.parse(localStorage.getItem('favourite') ?? 'null');
if (isDrink(saved)) {
  console.log(saved.price);                                                 // ②
}
```

① A **type guard**: a function whose `value is Drink` return type tells TypeScript what a `true` result
means.
② Inside the `if`, `saved` is a `Drink`.

In tests, reading a property of an `unknown` value without a check failed with *TS18046: 'value' is of
type 'unknown'*, while the same code with `any` compiled and would crash at runtime.

> **You might think:** `any` and `unknown` are the same: both accept anything.
>
> **Actually:** both **accept** anything, but only `any` lets you **use** it without checks.

## Common mistakes

- **Several boolean flags for one state.** Impossible combinations compile. Use a discriminated union.
- **A new state is added and one screen ignores it.** The `switch` has no exhaustive check. Add the
  `never` default.
- **`any` for outside data.** Crashes move from compile time to runtime. Use `unknown` and a type guard.

## Recap

- A union `A | B` allows exactly the listed types or values.
- Checks such as `===`, `typeof`, `in` and a discriminant field narrow a union inside a branch.
- Discriminated unions model states; a `never` default makes missing cases a compile error.
- Type outside data as `unknown` and narrow it with type guards.

**You now model states precisely.** Next, lesson 22.2 derives new types from existing ones.
