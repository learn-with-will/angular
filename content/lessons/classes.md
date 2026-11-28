---
slug: classes
title: "Classes"
topic: typescript
kind: concept
summary: "Fields, methods, this, the constructor, and the words protected and readonly that you see in every Angular component."
goal: "Read and write a small class with fields, methods and a constructor, and explain protected, private and readonly."
requires: [types-and-interfaces]
aliases: [classes-and-this]
tags: [typescript, class, this]
related: [modules-and-decorators, component-anatomy]
---
## Why you need it

> **Key idea:** every Angular component **is a class**.

Open `app.ts` and look at the bottom: `export class App { … }`. Before you write your own components,
you need to read a class without guessing: what a field is, what `this` means, and why some lines
start with `protected readonly`. The easiest way is to build a small class yourself: an order that
collects drinks.

> **Class:** a blueprint for objects that keep data, and the functions that work on it, together.

## Fields and methods

> **Key idea:** a class keeps **data** (fields) and **actions** (methods) together.

In `src/app/app.ts`, below the `Drink` interface, add:

```typescript
// src/app/app.ts (below the Drink interface)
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
order.add({ id: 3, name: 'Latte', price: 4 });
console.log('Drinks:', order.count());
```

① A field: data each order keeps, here a list of drinks that starts empty.
② A method: a function that belongs to the class. `: void` means it returns nothing.
③ `this` is the order the method was called on; `this.drinks` is that order's list.
④ `: number` after the brackets says the method returns a number.
⑤ `new Order()` creates one order from the blueprint. Then you call its methods.

**Result:** the browser console (F12) prints `Drinks: 1`.

> **Field:** a variable that belongs to each object made from a class. Inside the class, you reach
> it with `this.`.

> **Method:** a function that belongs to a class.

## The constructor

> **Key idea:** the constructor runs **once**, when the object is created.

A class may have a method named `constructor`. It runs automatically inside `new Order()`, so it is
the place for work that must happen when an object starts its life:

```typescript
// src/app/app.ts (inside class Order, below the drinks field)
readonly createdAt: Date;

constructor() {
  this.createdAt = new Date();
  console.log('New order at', this.createdAt.toLocaleTimeString());
}
```

**Result:** when the page loads, the console prints `New order at` and the current time, then
`Drinks: 1`.

In Angular you never write `new App()` yourself: Angular creates each component object for you. Its
constructor still runs at that moment, which is why lesson 6.1 starts a timer there.

## Who may use a field

> **Key idea:** `private` and `protected` decide **who** may use a field; `readonly` decides whether
> it can be **replaced**.

| Word | Means | In Angular code |
|---|---|---|
| `public` (default if omitted) | Any code may use it | Methods or fields meant for outside code |
| `private` | Only this class's own code may use it | Data no one else should touch |
| `protected` | This class, and classes built on it | What the component's template shows: Angular lets a component's template read `protected` members while hiding them from other TypeScript classes |
| `readonly` | It can be set once, never replaced | Most fields of a component |

Try to reach the list from outside: add `console.log(order.drinks);` below the other lines.

**Result:**
`TS2445: Property 'drinks' is protected and only accessible within class 'Order' and its subclasses.`
Outside code uses `order.add()` and `order.count()` instead. Delete the line.

> **You might think:** a `readonly` list can never change.
>
> **Actually:** `readonly` protects the **field**, not what is inside it. `this.drinks.push(drink)`
> is allowed; only `this.drinks = []` is refused.

Now read the App component again: `protected readonly title = signal('cafe');` is a field named
`title` that the template may use and that is never replaced.

## Classes and interfaces

> **Key idea:** a class **exists** when the app runs; an interface does not.

Both can describe an object, but an interface disappears with the other types (lesson 2.1), while a
class becomes real JavaScript that can create objects. Use an interface for plain data such as a
`Drink`, and a class for things with behaviour that must be created, such as components and, later,
services.

## Common mistakes

- **`TS2663: Cannot find name 'drinks'. Did you mean the instance member 'this.drinks'?`** Inside a
  method, a field needs `this.` in front: `this.drinks.length`.
- **`TS2540: Cannot assign to 'createdAt' because it is a read-only property.`** Code outside the
  constructor tried to replace a `readonly` field. Set it once, in its declaration or in the
  constructor.

## Recap

- A class holds fields (data) and methods (functions); `new Order()` creates an object from it.
- Inside a method, `this.` reaches the object's own fields and methods.
- The constructor runs once, when the object is created; Angular creates components for you.
- `private` and `protected` limit who may use a field; `readonly` stops it being replaced.

**You can now read the class behind every component.** Next, lesson 2.3 explains the `import` lines
at the top of each file and the `@Component` line above the class.
