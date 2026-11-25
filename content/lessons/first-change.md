---
slug: first-change
title: "Make your first change"
topic: start-here
kind: task
summary: "Replace the welcome page with the café's own heading, and learn to read what Angular tells you when something is off."
goal: "Change the page, read a warning and an error, and fix them."
requires: [how-your-app-starts]
tags: [template, errors]
related: [project-structure]
---
## Why you need it

The welcome page belongs to the Angular team. The café needs its own page, so it is time to replace
it. Along the way you will make two small mistakes on purpose. Every developer sees warnings and
errors every day, and reading them is a skill you will use in every lesson.

## Try it

**Step 1. Start the dev server.** In the terminal, inside the `cafe` folder, run `ng serve` and open
`http://localhost:4200/`. Keep both open while you work.

**Step 2. Replace the template.** Open `src/app/app.html`, delete everything in it, and type:

```html
<!-- src/app/app.html -->
<h1>Café Angular</h1>
<p>Fresh coffee, ordered online.</p>
```

Save the file.

**Result:** the browser reloads by itself and shows the heading *Café Angular* and the sentence
below it.

**Step 3. Read the warning.** Look at the terminal. It shows a yellow warning:

```text
▲ [WARNING] NG8113: All imports are unused
```

> **Warning:** a message about something that works but is probably not what you meant. The page
> still runs.

The deleted template contained a `<router-outlet />` tag. `app.ts` still imports `RouterOutlet` for
it, so that import is now unused. (An *import* borrows a name from another file; lesson 2.4 explains
them.) Open `src/app/app.ts` and remove `RouterOutlet` in two places:

```typescript
// src/app/app.ts
import { Component, signal } from '@angular/core';
// ① the line importing RouterOutlet is gone

@Component({
  imports: [],                      // ② was: imports: [RouterOutlet]
  selector: 'app-root',
  styleUrl: './app.css',
  templateUrl: './app.html',
})
export class App {
  protected readonly title = signal('cafe');
}
```

① Delete the line `import { RouterOutlet } from '@angular/router';`.
② Leave the list empty.

**Result:** after you save, the warning is gone.

**Step 4. Cause an error on purpose.** In `app.html`, change the closing tag to `</h2>`:

```html
<!-- src/app/app.html -->
<h1>Café Angular</h2>
```

**Result:** the browser shows a red error box, and the terminal prints the same error:

```text
NG5002: Unexpected closing tag "h2". It may happen when the tag has already been closed by another tag.
src/app/app.html:1:16
```

Change `</h2>` back to `</h1>` and save. The error box disappears by itself.

## How it works

An error message has the same parts every time:

| Part | In this example | It tells you |
|---|---|---|
| Code | `NG5002` | the kind of problem; search for it if the text is unclear |
| Text | `Unexpected closing tag "h2"` | what Angular did not understand |
| Place | `src/app/app.html:1:16` | the file, the line (1) and the column (16) |

> **Error message:** a message that says the app cannot be built until you fix something. Unlike a
> warning, it stops the page from updating.

Start at the place: open the file and go to that line. Then read the text.

## Common mistakes

- **You changed a file, but the page did not change.** The file is not saved yet, or the dev server
  is not running. Save with **Ctrl+S** (**Cmd+S** on a Mac) and check that `ng serve` is still running
  in the terminal.

## Recap

- Edit `app.html`, save, and the browser reloads with your change.
- A warning (such as `NG8113`) means "probably not what you meant"; the page still works.
- An error names a code, a reason and a place: go to the file and line it shows.
