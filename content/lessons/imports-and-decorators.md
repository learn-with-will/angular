---
slug: imports-and-decorators
title: "Imports, exports and decorators"
topic: typescript-basics
kind: task
summary: "Move the Drink interface into its own file, and read the first and last lines of every Angular file."
goal: "Share code between files with export and import, and explain what @Component does."
requires: [classes-and-this]
tags: [typescript, modules, decorators]
related: [component-decorator]
---
## Why you need it

The `Drink` interface lives in `app.ts`. Soon the menu, the cart and the order page will all need
it. Copying it into each file would mean three copies to keep in step. Instead, you put it in a
file of its own and let other files borrow it.

Every Angular file starts with this kind of borrowing, and every component starts with `@Component`.
After this lesson, both make sense.

## Try it

**Step 1. Give Drink a file of its own.** Create `src/app/drink.ts`:

```typescript
// src/app/drink.ts
export interface Drink {        // ①
  id: number;
  name: string;
  price: number;
}
```

① `export` lets other files use `Drink`.

**Step 2. Borrow it in `app.ts`.** Delete the `interface Drink { … }` block from `app.ts` and add an
import line at the top instead:

```typescript
// src/app/app.ts (top of the file)
import { Component, signal } from '@angular/core';   // ①
import { Drink } from './drink';                       // ②
```

① Borrows two names from Angular, which npm installed in `node_modules`.
② Borrows `Drink` from your own file. The `./` means "next to this file"; leave out the `.ts`.

**Result:** after you save, there is no error. `latte`, `menu` and `Order` still use `Drink`, now from
`drink.ts`.

**Step 3. Remove the export on purpose.** In `drink.ts`, delete the word `export` and save.

**Result:** the terminal shows `TS2306: File '…/src/app/drink.ts' is not a module.` A file that
exports nothing cannot be imported from. Put `export` back.

## How it works

> **Import:** a line that borrows a name from another file, so this file can use it.

> **Export:** a word in front of a name that lets other files import it.

Look at the end of `app.ts`: `export class App`. That is why `main.ts` can write
`import { App } from './app/app';` and start the app with it (lesson 1.5).

Now the line just above the class:

```typescript
// src/app/app.ts (the end of the file)
@Component({
  imports: [],
  selector: 'app-root',
  styleUrl: './app.css',
  templateUrl: './app.html',
})
export class App {
  protected readonly title = signal('cafe');
}
```

> **Decorator:** a line starting with `@` that attaches extra information to the class right below
> it.

On its own, `App` is a plain class. `@Component({ … })` tells Angular that this class is a
component, and passes its settings: the tag it takes over (`selector`), its template file and its
styles file. Chapter 3 explains each setting and `imports`.

Before you go on, delete the experiments from `app.ts`: the `latte`, `menu`, `Order` and `order`
lines, and the `Drink` import. Keep `drink.ts`; the menu uses it in chapter 5.

## Common mistakes

- **`TS2307: Cannot find module './drinks' or its corresponding type declarations.`** The path does
  not match a file. Check the spelling, and leave out the `.ts`: `'./drink'`.
- **`TS2304: Cannot find name 'Component'.`** The file uses `@Component` but does not import it. Add
  `Component` to the import from `'@angular/core'`.

## Recap

- `export` lets other files use a name; `import { … } from '…'` borrows it.
- Paths starting with `./` point to your own files; other names come from installed packages.
- `@Component({ … })` is a decorator: it turns the class below it into an Angular component.
