---
slug: project-structure
title: "Project structure"
topic: angular
kind: concept
summary: "The files ng new created, what each one is for, and which ones you will edit."
goal: "Find your way around a new Angular project and know which files to edit and which to leave alone."
requires: [angular-cli]
tags: [cli, project, files]
related: [application-startup, component-anatomy]
---
## Why you need it

> **Key idea:** almost all of your work happens in **one folder**: `src/app/`.

`ng new` gave you about twenty files and a very large `node_modules` folder. Before you change the
café page, you need to know where it lives, and which files to leave alone.

## The project map

> **Key idea:** your code lives in `src/`; everything else is **settings** and **packages**.

Open the `cafe` folder in VS Code (**File → Open Folder…**). The Explorer panel on the left lists the
files. Folders end with `/`, and the notes on the right say what each file is for:

```text
cafe/
├── node_modules/        packages that npm downloaded: never edit
├── public/
│   └── favicon.ico      the small icon in the browser tab
├── src/
│   ├── app/
│   │   ├── app.ts          the App component's code         ← you edit this
│   │   ├── app.html        the App component's template     ← and this
│   │   ├── app.css         the App component's styles       ← and this
│   │   ├── app.config.ts   settings for the whole app
│   │   ├── app.routes.ts   the list of pages (chapter 12)
│   │   └── app.spec.ts     tests for App (chapter 20)
│   ├── index.html       the one HTML page of the app
│   ├── main.ts          the code that starts the app
│   └── styles.css       styles for every page
├── angular.json         settings for the ng command
├── package.json         the packages your project uses
└── tsconfig.json        settings for TypeScript (plus two more tsconfig files)
```

You will also see `.vscode/`, `.editorconfig`, `.gitignore`, `package-lock.json` and `README.md`.
They hold settings for your editor, git and npm (Prettier settings live inside `package.json`), and
you can ignore them for now.

## The App component's files

> **Key idea:** one component = **three main files** with the same name (plus an optional `.spec.ts` test file).

The page you saw at `localhost:4200` is the **App** component. It is made of three main files:

| File | Holds | Written in |
|---|---|---|
| `app.ts` | its code | TypeScript |
| `app.html` | its template, the HTML it shows | HTML |
| `app.css` | its styles | CSS |

The files end in `.ts` because Angular code is written in TypeScript, JavaScript with types added.
Chapter 2 teaches the parts you need.

Open `src/app/app.html`. It is about 340 lines long. Search for `Hello` with **Ctrl+F** (**Cmd+F**
on a Mac), and you find this line:

```html
<!-- src/app/app.html -->
<h1>Hello, {{ title() }}</h1>
```

This is the heading you saw in the browser. Angular fills in the part between `{{` and `}}`; chapter 4
explains how. In lesson 1.4 you replace this whole file with the café's own page.

## Files that are not yours

> **Key idea:** `node_modules/` belongs to **npm**, not to you.

> **You might think:** you must understand every file before you can start.
>
> **Actually:** for the whole first track you edit files in `src/app/`, plus `src/styles.css` now and
> then. The other files have sensible defaults.

`node_modules/` holds the packages npm downloaded, and npm can delete and rewrite it at any time.
`package.json` lists which packages the project needs, so `npm install` can download them again
whenever `node_modules/` is missing.

## Common mistakes

- **A change you made in `node_modules` disappeared.** npm owns that folder and replaces its files
  whenever it installs packages. Change your own files in `src/` instead.
- **After deleting `app.config.ts`, the terminal shows `Could not resolve "./app/app.config"`.**
  `main.ts` needs that file to start the app. Undo the delete in your editor.

## Recap

- Your own code lives in `src/`, and most of it in `src/app/`.
- A component is three main files with the same name: code (`.ts`), template (`.html`), styles (`.css`) (plus an optional `.spec.ts` test file).
- `index.html`, `main.ts` and `app.config.ts` start the app; lesson 1.4 shows how.
- `node_modules/` belongs to npm: never edit it.

**You now know where everything lives.** Next, lesson 1.4 follows the app from the first request to
the page, and makes your first change.
