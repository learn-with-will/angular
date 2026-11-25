---
slug: how-your-app-starts
title: "How your app starts"
topic: start-here
kind: concept
summary: "Follow the four files the browser goes through before your page appears."
goal: "Follow the path from index.html to the first component on the screen."
requires: [project-structure]
tags: [bootstrap, startup]
related: [first-change]
---
## Why you need it

You opened `localhost:4200` and saw "Hello, cafe". But the browser loaded `index.html`, and that
file does not contain any of that text. So where did the page come from? Knowing the answer tells
you where each future change belongs.

## How it works

Four files work together, in this order.

**1. `index.html` holds an empty tag.**

```html
<!-- src/index.html (inside <body>) -->
<app-root></app-root>
```

`<app-root>` is not a normal HTML tag. It marks the spot where your app will appear.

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

**3. `app.config.ts` holds settings for the whole app.** It turns on tools such as the router. You
will use this file in chapters 9 and 10. For now, leave it as it is.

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

The other lines come later: chapter 3 explains `@Component`, and chapter 5 explains `signal`.

> **Selector:** the name of the HTML tag that a component takes over. Here, `app-root`.

`templateUrl` points to the file with the component's HTML. So Angular finds `<app-root>` in
`index.html` and shows the content of `app.html` inside it.

The whole path, from the browser's first request to the page you see:

```sequence
actor browser: Browser
actor index: index.html
actor main: main.ts
actor app: App component | app.ts + app.html @primary
browser -> index: loads the page
index -> main: loads the script
main -> app: bootstrapApplication(App, appConfig)
app -> index: fills <app-root> with app.html
```

## Common mistakes

- **The page is blank after you changed the selector.** If `selector` in `app.ts` no longer matches
  the tag in `index.html`, Angular cannot find where to put the App component. The browser's console
  (lesson 5.1 shows where it is) says `NG05104: The selector "app-cafe" did not match any elements`.
  Use the same name in both files: `app-root`.

## Recap

- The browser loads `index.html`, which holds an empty `<app-root>` tag.
- `main.ts` starts the app with `bootstrapApplication(App, appConfig)`.
- The `App` component's selector, `app-root`, decides where `app.html` appears.
