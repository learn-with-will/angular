---
slug: for-block
title: "Loops: @for"
topic: control-flow
kind: task
summary: "Repeat part of a template for every item in a list, keep track of each item, and show a message when the list is empty."
goal: "Show a list with @for, choose a good track expression, use @empty and the $index-style variables."
requires: [conditional-blocks]
aliases: [track-expressions, for-context-variables]
api: ["@for", "@empty"]
tags: [templates, control-flow, lists]
related: [project-menu-page]
---
## Why you need it

> **Key idea:** write the HTML for **one** item; `@for` repeats it for **every** item.

The menu lists drinks. Writing one `<li>` per drink by hand means changing the HTML every time the
café adds a drink. Instead, keep the drinks in an **array** (a list of values in TypeScript) in the
class, and let the template repeat one row for each of them.

## Try it

**Step 1. Put the drinks in the class.** In `menu.ts`, with `Drink` imported from `'../drink'`:

```typescript
// src/app/menu/menu.ts (inside the class)
protected readonly drinks: Drink[] = [
  { id: 1, name: 'Espresso', price: 3 },
  { id: 2, name: 'Cappuccino', price: 4 },
  { id: 3, name: 'Latte', price: 4 },
];
```

**Step 2. Repeat a row for each drink.**

```html
<!-- src/app/menu/menu.html -->
<ul>
  @for (drink of drinks; track drink.id) {
    <li>{{ drink.name }} ${{ drink.price }}</li>
  } @empty {
    <li>No drinks today.</li>
  }
</ul>
```

**Result:** three rows: *Espresso $3*, *Cappuccino $4*, *Latte $4*. Change the array to `[]`: the
list shows *No drinks today.*

`drink of drinks` reads "for each `drink` in `drinks`". Inside the braces, `drink` is the current
item. `@empty` shows its content when the list has no items.

## track

> **Key idea:** `track` tells Angular **which item is which** when the list changes.

> **Track expression:** the part after `track`. It gives each item a value that identifies it, so
> Angular can match the rows on the page with the items in the array.

When the list changes, Angular compares old and new items by their track value. Rows whose item is
still there are **kept**, with everything in them; only new rows are created and old ones removed.
`track` is required: without it the build fails with `NG5002: @for loop must have a "track" expression`.

Choose a value that is **unique** and **stays the same** for an item:

| Your items | Track by |
|---|---|
| Objects with an id | the id: `track drink.id` |
| Unique strings or numbers | the value itself: `track name` |
| A list that never changes | the position: `track $index` |

If two items produce the same `track` value, Angular logs runtime warning `NG0955` and cannot reuse
their DOM rows reliably.

> **You might think:** `track $index` is a safe default for any list.
>
> **Actually:** it identifies rows by **position**. Give each row an input field, type *note A* next to
> Espresso, then remove Espresso from the list: with `track $index`, *note A* now sits next to
> Cappuccino. With `track drink.id`, it disappears with Espresso's row, as it should.

## Context variables

> **Key idea:** inside the loop, `$index`, `$first`, `$last` and friends tell you **where** you are.

| Variable | Value |
|---|---|
| `$index` | the position of the item, starting at 0 |
| `$count` | the number of items |
| `$first`, `$last` | `true` for the first or the last item |
| `$even`, `$odd` | `true` for even or odd positions |

Number the rows and stripe every other one:

```html
<!-- src/app/menu/menu.html -->
@for (drink of drinks; track drink.id) {
  <li [class.striped]="$even">{{ $index + 1 }}. {{ drink.name }} ${{ drink.price }}</li>
}
```

**Result:** *1. Espresso $3*, *2. Cappuccino $4*, *3. Latte $4*; rows 1 and 3 (positions 0 and 2)
get the class `striped`.

Give them your own names with `let` when it reads better:
`@for (drink of drinks; track drink.id; let i = $index, isLast = $last)`.

## Blocks inside blocks

> **Key idea:** control flow blocks **nest**: an `@if` inside a `@for` runs once per item.

Some drinks sell out. Add an optional property to the `Drink` interface, `soldOut?: boolean` (the `?`
means a drink may leave it out), and mark Cappuccino with `soldOut: true`. Then:

```html
<!-- src/app/menu/menu.html -->
@for (drink of drinks; track drink.id) {
  <li>
    {{ drink.name }} ${{ drink.price }}
    @if (drink.soldOut) {
      <em>sold out</em>
    }
  </li>
}
```

**Result:** only Cappuccino's row says *sold out*.

## Old syntax you will meet

Older codebases use `*ngFor` with an optional `trackBy` function instead of `@for` and `track`; the
built-in `@for` block needs no import and is what this course uses.

## Common mistakes

- **`NG5002: @for loop must have a "track" expression`.** Add `track` with the item's id:
  `@for (drink of drinks; track drink.id)`.
- **Text typed in a row jumps to another row after the list changes.** The loop tracks by `$index`.
  Track by a unique id instead.
- **An empty list shows nothing at all, and the page looks broken.** Add an `@empty` block with a
  friendly message.

## Recap

- `@for (item of list; track item.id) { … }` repeats its content for each item.
- `track` identifies each item; use a unique, stable value such as an id, not the position.
- `@empty` shows a message when the list has no items.
- `$index`, `$count`, `$first`, `$last`, `$even` and `$odd` describe each item's position.

**You can now show a whole list from an array.** Next, lesson 5.3 combines chapter 5 in the menu page
project.
