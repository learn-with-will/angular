---
slug: component-composition
title: "Component composition"
topic: components
kind: task
summary: "Let the CLI create a component, then place it inside another one to grow the component tree."
goal: "Create a component with ng generate and use it inside another component's template."
requires: [component-anatomy]
aliases: [ng-generate, using-components]
api: ["ng generate component"]
tags: [components, cli, imports]
related: [component-styles, project-drink-card]
---
## Why you need it

> **Key idea:** big pages are built by putting **small components inside each other**.

The menu will show one card per drink: name, description and price. That card is a piece of the page
of its own, so it deserves its own component, `DrinkCard`, placed inside `Menu`. In lesson 3.1 you
wrote a component by hand. Now the CLI writes the files, and you fit the pieces together.

## Try it

**Step 1. Generate the component.** In the terminal, inside the `cafe` folder (you can leave
`ng serve` running in another terminal):

```bash
ng generate component drink-card
```

**Result:** the CLI prints the four files it created:

```text
CREATE src/app/drink-card/drink-card.spec.ts (576 bytes)
CREATE src/app/drink-card/drink-card.ts (210 bytes)
CREATE src/app/drink-card/drink-card.css (0 bytes)
CREATE src/app/drink-card/drink-card.html (26 bytes)
```

The short form `ng g c drink-card` does the same. Add `--dry-run` to see the list without creating
anything.

**Step 2. Read what it wrote.**

```typescript
// src/app/drink-card/drink-card.ts
import { Component } from '@angular/core';

@Component({
  imports: [],
  selector: 'app-drink-card',
  styleUrl: './drink-card.css',
  templateUrl: './drink-card.html',
})
export class DrinkCard {}
```

The CLI turned the name `drink-card` into the folder `drink-card/`, the selector `app-drink-card`
and the class `DrinkCard`. The template holds a placeholder: `<p>drink-card works!</p>`. The
`.spec.ts` file holds a test; chapter 20 explains tests.

**Step 3. Use it in the menu.** Import the class into `Menu`, list it in `imports`, and write its tag
in the menu's template:

```typescript
// src/app/menu/menu.ts
import { Component } from '@angular/core';
import { DrinkCard } from '../drink-card/drink-card';   // ①

@Component({
  selector: 'app-menu',
  imports: [DrinkCard],                                  // ②
  templateUrl: './menu.html',
  styleUrl: './menu.css',
})
export class Menu {
  protected readonly cafeName = 'Corner Café';
}
```

```html
<!-- src/app/menu/menu.html -->
<h2>{{ cafeName }} menu</h2>
<app-drink-card />
<app-drink-card />
```

① `../` goes up one folder: from `menu/` to `app/`, then into `drink-card/`.
② `Menu`'s template uses `<app-drink-card>`, so `Menu` lists `DrinkCard`.

**Result:** under the menu heading, the page shows *drink-card works!* twice. Each tag is a separate
instance of `DrinkCard`.

## The component tree

> **Key idea:** each component lists **only** the components its **own** template uses.

Your app now has three levels:

```tree
App | imports: Menu
  Menu | imports: DrinkCard
    DrinkCard | first card
    DrinkCard | second card
```

`App` uses `<app-menu>`, so `App` imports `Menu`. `Menu` uses `<app-drink-card>`, so `Menu` imports
`DrinkCard`. `App` does not need to know about `DrinkCard` at all.

> **You might think:** importing `DrinkCard` once in `App` makes it available everywhere.
>
> **Actually:** `imports` works per component. Every template that writes `<app-drink-card>` needs
> `DrinkCard` in its own component's `imports`.

## Naming

> **Key idea:** you choose **one name**; the CLI derives the others from it.

| You type | Folder and files | Selector | Class |
|---|---|---|---|
| `drink-card` | `drink-card/drink-card.ts` … | `app-drink-card` | `DrinkCard` |
| `cart` | `cart/cart.ts` … | `app-cart` | `Cart` |

Write the name in lowercase with dashes between words. To place the files in another folder, put
the path in the name: `ng g c menu/drink-card` creates `src/app/menu/drink-card/`.

## Common mistakes

- **The build fails with `NG8001: 'app-drink-card' is not a known element`.** `DrinkCard` is missing
  from the `imports` of the component whose template uses the tag, here `Menu`. Import it there.
- **`TS2307: Cannot find module './drink-card/drink-card'`.** The path is relative to the file that
  imports. From `menu/menu.ts`, the card is one folder up: `'../drink-card/drink-card'`.
- **The page still shows *drink-card works!* after you edited `drink-card.html`.** The file is not
  saved, or you edited a different file with the same name. Check the folder in the editor's tab.

## Recap

- `ng generate component drink-card` (short: `ng g c`) creates the class, template, styles and a test.
- To use a component, import its class, list it in `imports`, and write its tag in the template.
- Each component imports only what its own template uses; together they form the component tree.

**You can now build a page from several components.** Next, lesson 3.3 shows why each component's
CSS stays inside that component.
