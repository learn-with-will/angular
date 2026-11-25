---
slug: ng-new
title: "Create and run your first app"
topic: start-here
kind: task
summary: "Use two commands to get a working Angular app open in your browser."
goal: "Create a new project with ng new and open it in the browser."
requires: [install-the-tools]
api: ["ng new", "ng serve"]
tags: [cli, setup]
related: [project-structure]
---
## Why you need it

The café's order page needs a home: a folder with the starter files that every Angular app has.
Writing those files by hand would take a long time. The Angular CLI creates them for you, and then
runs the app so you can see it.

> **Project:** the folder that holds everything for one app: its code, its settings and the
> packages it uses.

## Try it

**Step 1. Create the project.** In a terminal, go to the folder where you keep your code. Then run:

```bash
ng new cafe --style=css --ssr=false --ai-config=none
```

The three options answer questions the CLI would otherwise ask you:

| Option | The question it answers | Answer |
|---|---|---|
| `--style=css` | Which stylesheet system would you like to use? | plain CSS |
| `--ssr=false` | Do you want to enable Server-Side Rendering (SSR)…? | no |
| `--ai-config=none` | Which AI tools should Angular integrate with? | none |

The CLI then creates the files and downloads the packages. This takes a minute or two.

**Result:** the last line says `Packages installed successfully.`

**Step 2. Start the app.** Go into the new folder and start it:

```bash
cd cafe
ng serve
```

**Result:** after a few seconds, the terminal shows this line:

```text
Local:   http://localhost:4200/
```

**Step 3. Open it.** Open [http://localhost:4200/](http://localhost:4200/) in your browser.

**Result:** the page says **Hello, cafe** and *Congratulations! Your app is running. 🎉*

**Step 4. Stop it.** Click in the terminal and press **Ctrl+C**. The page stops working until you run
`ng serve` again.

## How it works

`ng new cafe` made a folder called `cafe`, filled it with starter files, and downloaded the packages
the app needs.

`ng serve` starts a dev server.

> **Dev server:** a small web server that runs on your own computer while you work. It builds your
> app and sends it to your browser.

The dev server also watches your files. When you save a change, it builds the app again and reloads
the page. Nothing is published: `localhost` means "this computer", so only you can see the page.

## Common mistakes

- **`Error: This command is not available when running the Angular CLI outside a workspace.`**
  You ran `ng serve` in the wrong folder. Run `cd cafe` first, then `ng serve`.
- **The terminal says `Port 4200 is already in use.` and asks `Would you like to use a different port?`**
  Another `ng serve` is still running in some terminal. Answer `y` to use another port, or stop the
  other one with Ctrl+C.

## Recap

- `ng new cafe` creates a project folder with the starter files and packages.
- `ng serve` runs a dev server; the app opens at `http://localhost:4200/`.
- Ctrl+C in the terminal stops the dev server.
