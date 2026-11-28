---
slug: application-startup
title: "Application startup"
topic: angular
kind: concept
summary: "How index.html, main.ts and the App component turn into the page you see, and how to read your first warning and error."
goal: "Explain how an Angular app starts, replace the welcome page, and read a warning and an error message."
requires: [project-structure]
aliases: [how-your-app-starts, first-change]
api: ["bootstrapApplication()"]
tags: [bootstrap, selector, errors]
related: [component-anatomy]
---
## Why you need it

> **Key idea:** the page you see is **not** in `index.html`; Angular builds it after the page loads.

You opened `localhost:4200` and saw "Hello, cafe". But the browser loaded `index.html`, and that file
does not contain any of that text. So where did the page come from? Knowing the answer tells you
where each future change belongs.

## The startup files

> **Key idea:** **four** files work together to start the app.

**1. `index.html` holds an empty tag.** Inside `<body>` there is only `<app-root></app-root>`. It is
not a normal HTML tag: it marks the spot where your app will appear.

**2. `main.ts` starts the app.**

```typescript
// src/main.ts
import { bootstrapApplication } from '@angular/platform-browser';
import { appConfig } from './app/app.config';
import { App } from './app/app';

bootstrapApplication(App, appConfig)
  .catch((err) => console.error(err));
```

> **Bootstrap:** to start an app. `bootstrapApplication(App, appConfig)` starts Angular with the
> `App` component first.

**3. `app.config.ts` holds settings for the whole app**, such as the router. Leave it as it is for
now; chapters 11 and 12 use it.

**4. `app.ts` describes the App component.**

```typescript
// src/app/app.ts
import { Component, signal } from '@angular/core';
import { RouterOutlet } from '@angular/router';

@Component({
  imports: [RouterOutlet],
  selector: 'app-root',            // ①
  styleUrl: './app.css',
  templateUrl: './app.html',       // ②
})
export class App {
  protected readonly title = signal('cafe');
}
```

① The tag this component takes over.
② The file with the component's HTML.

> **Selector:** the name of the HTML tag that a component takes over. Here, `app-root`.

The other lines come later: chapter 3 explains `@Component`, and chapter 6 explains `signal`.

## From request to page

> **Key idea:** the selector `app-root` **connects** `index.html` to the App component.

Step through it:

```sequence
@steps
actor browser: Browser | loads index.html
actor main: main.ts
actor app: App component | app.ts + app.html @primary
note browser: Finds an empty <app-root> | nothing to show yet @neutral
= The browser loads `index.html`. Inside `<body>` there is only the empty tag `<app-root>`.
browser -> main: Runs the script
= `index.html` loads the app's JavaScript, which starts with `main.ts`. Your `src/index.html` has no `<script>` tag in source: `ng serve` and `ng build` inject it automatically.
main -> app: bootstrapApplication(App, appConfig)
= `main.ts` tells Angular to start, with `App` as the first component.
app -> browser: Fills <app-root> with app.html
= Angular finds the tag that matches the selector `app-root` and draws `app.html` inside it.
```

## Your first change

> **Key idea:** a **warning** lets the page run; an **error** stops it until you fix it.

The welcome page belongs to the Angular team. Time to replace it. Run `ng serve`, keep
`http://localhost:4200/` open, and replace everything in `app.html` with:

```html
<!-- src/app/app.html -->
<h1>Café Angular</h1>
<p>Fresh coffee, ordered online.</p>
```

**Result:** after you save, the browser reloads by itself and shows the new heading. The terminal
also shows a yellow warning: `▲ [WARNING] NG8113: All imports are unused`.

> **Warning:** a message about something that works but is probably not what you meant. The page
> still runs.

The old template had a `<router-outlet />` tag, and `app.ts` still imports `RouterOutlet` for it. In
`app.ts`, delete the line `import { RouterOutlet } from '@angular/router';` and change
`imports: [RouterOutlet]` to `imports: []`. Save, and the warning is gone.

Now cause an error on purpose: change the closing tag `</h1>` to `</h2>` and save.

**Result:** the browser shows a red error box, and the terminal prints:

```text
NG5002: Unexpected closing tag "h2". It may happen when the tag has already been closed by another tag.
src/app/app.html:1:16
```

> **Error message:** a message that says the app cannot be built until you fix something. Unlike a
> warning, it stops the page from updating.

Every error message has the same three parts:

| Part | In this example | It tells you |
|---|---|---|
| Code | `NG5002` | the kind of problem; search for it if the text is unclear |
| Text | `Unexpected closing tag "h2"` | what Angular did not understand |
| Place | `src/app/app.html:1:16` | the file, the line (1) and the column (16) |

Start at the place: open the file, go to that line, then read the text. Change `</h2>` back to
`</h1>` and save; the error box disappears by itself.

## Common mistakes

- **The page is blank after you changed the selector.** `selector` in `app.ts` no longer matches the
  tag in `index.html`. The browser console (F12) says
  `NG05104: The selector "app-cafe" did not match any elements`. Use the same name in both files.
- **You changed a file, but the page did not change.** The file is not saved, or `ng serve` is no
  longer running. Save with **Ctrl+S** (**Cmd+S** on a Mac) and check the terminal.

## Recap

- The browser loads `index.html`, which holds only an empty `<app-root>` tag.
- `main.ts` starts the app with `bootstrapApplication(App, appConfig)`.
- Angular draws `app.html` inside the tag that matches the selector `app-root`.
- A warning lets the page run; an error names a code, a reason and a place, and blocks the page.

**You now know how your app starts.** Next, chapter 2 teaches the TypeScript you see in every
Angular file.
