---
slug: smart-and-presentational
title: "Smart and presentational components"
topic: component-communication
kind: concept
summary: "A design pattern that splits components into ones that own data and ones that only show it, and the ways components talk to each other."
goal: "Decide which component owns a piece of data, and design presentational components with inputs and outputs only."
requires: [content-projection]
aliases: [component-communication, pitfall-prop-drilling]
tags: [components, architecture, patterns]
related: [inputs, outputs, project-cart-panel]
---
## Why you need it

> **Key idea:** a page works best when **one** component owns the data and **the others** only show it.

The café page has a menu, drink cards and a cart. If every card kept its own copy of the cart, the
copies would soon disagree: one card thinks there are two lattes, the cart shows one. You need a rule
for where data lives and who may change it. A widely used design pattern gives you one.

> **Design pattern:** a well-known solution to a problem that comes up again and again, with a name,
> so developers can talk about it.

## Two kinds of components

> **Key idea:** **smart** components own and change data; **presentational** components show it and
> report clicks.

| | Smart component | Presentational component |
|---|---|---|
| Also called | container | dumb, UI component |
| Holds | the data, in signals | nothing of its own, or only how it looks (open or closed) |
| Gets data from | itself (later: from services) | its inputs |
| When the user acts | changes the data | emits an output |
| In the café | `Menu` | `DrinkCard`, `CartPanel`, `QtyStepper` |

A presentational component is a small, predictable machine: same inputs, same picture. It can be used
anywhere, and it is easy to test. A smart component is the one place to look when you ask "where does
this data change?".

## The café as a tree

> **Key idea:** data flows **down** from the smart component, events flow **up** to it.

```tree
Menu | smart: owns drinks and cart @primary
  DrinkCard | input drink, output added @blue
  CartPanel | input items, outputs removed and cleared @blue
  QtyStepper | model value @blue
```

The cart panel, for example, is fully described by its inputs and outputs:

```typescript
// src/app/cart-panel/cart-panel.ts
import { Component, computed, input, output } from '@angular/core';
import { Drink } from '../drink';

@Component({ selector: 'app-cart-panel', templateUrl: './cart-panel.html' })
export class CartPanel {
  readonly items = input.required<Drink[]>();
  readonly removed = output<number>();
  readonly cleared = output<void>();
  protected readonly total = computed(() => this.items().reduce((sum, d) => sum + d.price, 0));
}
```

It does not know where the items come from or what happens when one is removed. The menu decides.

> **You might think:** a presentational component may not calculate anything.
>
> **Actually:** it may derive values from its own inputs, such as the `total` above. It just never
> owns or changes the app's data.

## How components talk

> **Key idea:** pick the **simplest** channel that connects the two components.

| Relationship | Channel | Lesson |
|---|---|---|
| Parent gives data to a child | input | 7.1 |
| Child tells the parent something happened | output | 7.2 |
| Parent and child edit one value | `model()` and `[( )]` | 7.3 |
| Parent gives a child HTML | content projection | 7.4 |
| Parent needs to call a child directly | view query | 8.3 |
| Components far apart share data | a service | chapter 11 |

## Prop drilling

> **Key idea:** passing data through components that **do not use it** is a warning sign.

Suppose the customer's name lives in `App`, and only a small greeting deep inside the cart panel
needs it. `App` passes it to `Menu`, `Menu` to `CartPanel`, `CartPanel` to `Greeting`. `Menu` and
`CartPanel` take an input only to hand it on.

> **Prop drilling:** passing a value through several layers of components that do not use it, only
> so a distant child can get it.

A layer or two is fine. When many components only forward a value, the data belongs in a **service**
that any component can ask for directly. Chapter 11 introduces services.

## Common mistakes

- **Two parts of the page show different numbers for the same data.** Each keeps its own copy. Keep
  one copy, in the smart component, and pass it down.
- **A card changes the cart directly.** It reached into data it does not own. Emit an output and let
  the owner change it.

## Recap

- Smart components own data in signals and change it; presentational ones use inputs and outputs only.
- Data flows down, events flow up, and each piece of data has one owner.
- Choose the simplest channel: inputs, outputs, `model()`, projection, queries, then services.
- Forwarding a value through many layers is prop drilling; a service is the usual cure.

**You now know how to divide a page into components.** Next, lesson 7.6 rebuilds the cart page this
way.
