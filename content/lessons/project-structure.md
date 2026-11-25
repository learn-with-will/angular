---
slug: project-structure
title: "Tour the files in your project"
topic: start-here
kind: task
summary: "Open the cafe project in your editor and learn which files you will touch, and which to leave alone."
goal: "Find the files you will edit most, and know what each one is for."
requires: [ng-new]
tags: [project, files]
related: [how-your-app-starts, first-change]
---
## Why you need it

`ng new` gave you about twenty files and a very large `node_modules` folder. Before you change the
café page, you need to know where it lives. You also need to know which files to leave alone.

## Try it

**Step 1. Open the project.** Start VS Code, choose **File → Open Folder…**, and pick the `cafe`
folder.

**Result:** the Explorer panel on the left lists the project's files.

**Step 2. Compare it with this map.** Folders end with `/`. The notes on the right say what each
file is for.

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
│   │   ├── app.routes.ts   the list of pages (chapter 10)
│   │   └── app.spec.ts     tests for App (chapter 28)
│   ├── index.html       the one HTML page of the app
│   ├── main.ts          the code that starts the app
│   └── styles.css       styles for every page
├── angular.json         settings for the ng command
├── package.json         the packages your project uses
└── tsconfig.json        settings for TypeScript (plus two more tsconfig files)
```

You will also see `.vscode/`, `.editorconfig`, `.gitignore`, `.prettierrc` and `README.md`. They
hold settings for your editor and tools, and you can ignore them for now.

**Step 3. Open the template you saw in the browser.** Open `src/app/app.html`. It is about 340 lines
long. Search for `Hello` with **Ctrl+F** (**Cmd+F** on a Mac).

**Result:** you find this line:

```html
<h1>Hello, {{ title() }}</h1>
```

This is the heading you saw at `localhost:4200`. Angular fills in the part between `{{` and `}}`.
You will learn how in chapter 4.

## How it works

The App component is made of three files with the same name: `app.ts` holds its code, `app.html`
its template, and `app.css` its styles. The files end in `.ts` because Angular code is written in
TypeScript, JavaScript with types. Chapter 2 teaches the parts you need.

For the rest of the first track, almost all your work happens in the `src/app/` folder.

## Common mistakes

- **A change you made in `node_modules` disappeared.** npm owns that folder and replaces its files
  whenever it installs packages. Change your own files in `src/` instead.
- **After deleting `app.config.ts`, the terminal shows `Could not resolve "./app/app.config"`.**
  `main.ts` needs that file to start the app. Undo the delete in your editor, or create a new
  project.

## Recap

- Your own code lives in `src/`, and most of it in `src/app/`.
- A component's code, template and styles are three files: `app.ts`, `app.html`, `app.css`.
- `node_modules/` belongs to npm: never edit it.
