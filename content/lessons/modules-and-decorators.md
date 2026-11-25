---
slug: modules-and-decorators
title: "Modules and decorators"
topic: typescript
kind: concept
summary: "How files share code with import and export, and what a decorator such as @Component does."
goal: "Move code into its own file, import it elsewhere, and explain what a decorator is."
requires: [classes]
aliases: [imports-and-decorators]
tags: [typescript, import, export, decorator]
related: [component-anatomy]
---
## Why you need it

> **Key idea:** every Angular file starts by **borrowing** names from other files.

The `Drink` interface lives in `app.ts`. Soon the menu, the cart and the order page will all need it.
Copying it into each file would mean three copies to keep in step. Instead, you put it in a file of
its own and let other files borrow it.

## Import and export

> **Key idea:** `export` **offers** a name; `import` **borrows** it.

> **Import:** a line that borrows a name from another file, so this file can use it.

> **Export:** a word in front of a name that lets other files import it.

**Step 1. Give Drink a file of its own.** Create `src/app/drink.ts`:

```typescript
// src/app/drink.ts
export interface Drink {
  id: number;
  name: string;
  price: number;
}
```

**Step 2. Borrow it in `app.ts`.** Delete the `interface Drink { … }` block from `app.ts`, and add an
import line at the top:

```typescript
// src/app/app.ts (top of the file)
import { Component, signal } from '@angular/core';   // ①
import { Drink } from './drink';                       // ②
```

① Borrows two names from Angular, a package npm installed in `node_modules`.
② Borrows `Drink` from your own file. `./` means "next to this file"; leave out the `.ts`.

**Result:** after you save, there is no error. `Order` and the other experiments still use `Drink`,
now from `drink.ts`.

**Step 3. Remove the export on purpose.** In `drink.ts`, delete the word `export` and save.

**Result:** `TS2306: File '…/src/app/drink.ts' is not a module.` A file that exports nothing cannot
be imported from. Put `export` back.

> **You might think:** `import` copies the code of the other file into this one.
>
> **Actually:** it only lets this file use a name that lives in the other file. The code stays in one
> place, so a change to `drink.ts` reaches every file that imports it.

The same pattern starts the app: `app.ts` ends with `export class App`, so `main.ts` can write
`import { App } from './app/app';` (lesson 1.4).

## Decorators

> **Key idea:** a decorator **adds information** to the class right below it.

> **Decorator:** a line starting with `@` that attaches extra information to the class right below
> it.

Look at the end of `app.ts`:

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

On its own, `App` is a plain class. `@Component({ … })` tells Angular that this class is a
component, and passes its settings: the tag it takes over, its template file and its styles file.
Lesson 3.1 explains each setting. Later you will meet other decorators that work the same way, such
as `@Injectable` (chapter 11) and `@Pipe` (chapter 9).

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
- A decorator such as `@Component({ … })` attaches information to the class below it.

**You now know the TypeScript you need to start.** Next, chapter 3 builds your first components.
