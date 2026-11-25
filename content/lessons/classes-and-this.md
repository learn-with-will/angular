---
slug: classes-and-this
title: "Classes, fields and this"
topic: typescript-basics
kind: task
summary: "Build a small Order class, and learn to read the fields, methods and keywords you will see in every component."
goal: "Read a class: its fields, its methods, this, and the words private, protected and readonly."
requires: [describe-your-data]
tags: [typescript, class, this]
related: [imports-and-decorators]
---
## Why you need it

Open `app.ts` and look at the bottom: `export class App { … }`. Every Angular component is a class.
Before you write your own components in chapter 3, you need to read one without guessing: what a
field is, what `this` means, and why some lines start with `protected readonly`.

The easiest way to learn this is to build a small class of your own: an order that collects drinks.

> **Class:** a blueprint for objects that keep data and the functions that work on it, together.

## Try it

**Step 1. Write the class.** In `src/app/app.ts`, below the `menu` list, add:

```typescript
// src/app/app.ts (below the menu list)
class Order {
  protected readonly drinks: Drink[] = [];    // ①

  add(drink: Drink): void {                   // ②
    this.drinks.push(drink);                  // ③
  }

  count(): number {                           // ④
    return this.drinks.length;
  }
}

const order = new Order();                    // ⑤
order.add(latte);
```

① A field: data each order keeps, here a list of drinks that starts empty.
② A method: a function that belongs to the class. `: void` means it returns nothing.
③ `this` is the order the method was called on. `this.drinks` is that order's list.
④ `: number` after the brackets says the method returns a number.
⑤ `new Order()` creates one order from the blueprint. Then you call its method.

**Result:** after you save, there is no error.

**Step 2. Try to reach the list from outside.** Below the last line, add
`console.log(order.drinks);` and save.

**Result:**

```text
TS2445: Property 'drinks' is protected and only accessible within class 'Order' and its subclasses.
```

The list is for the class's own methods. Outside code uses `order.add()` and `order.count()`.
Delete the line.

## How it works

> **Field:** a variable that belongs to each object made from a class. Inside the class, you reach it
> with `this.`.

Three words in front of a field decide who may use it and how:

| Word | Means | In Angular code |
|---|---|---|
| `private` | Only this class's own code may use it | Data no one else should touch |
| `protected` | This class, and classes built on it | What the component's template shows (the Angular style guide's choice) |
| `readonly` | It can be set once, never replaced | Most fields of a component |

`readonly` protects the field, not what is inside it. `this.drinks.push(drink)` is allowed, because
the list is still the same list. Only `this.drinks = []` is refused.

Now read the App component again. `protected readonly title = signal('cafe');` is a field named
`title` that the template may use and that is never replaced. (`signal` comes in chapter 5.)

## Common mistakes

- **`TS2663: Cannot find name 'drinks'. Did you mean the instance member 'this.drinks'?`** Inside a
  method, a field needs `this.` in front: `this.drinks.length`.
- **`TS2540: Cannot assign to 'drinks' because it is a read-only property.`** You wrote
  `this.drinks = []` on a `readonly` field. Change the list's contents instead, or remove
  `readonly` if the field really must be replaced.

## Recap

- A class holds fields (data) and methods (functions); `new Order()` creates an object from it.
- Inside a method, `this.` reaches the object's own fields and methods.
- `private` and `protected` limit who may use a field; `readonly` stops it being replaced.
