---
slug: angular-cli
title: "The Angular CLI and your first app"
topic: angular
kind: task
summary: "Install Node.js, the Angular CLI and an editor, then create the café app and open it in the browser."
goal: "Install the tools, create a project with ng new, and run it with ng serve."
requires: [what-is-angular]
aliases: [install-the-tools, ng-new, ng-serve-and-build]
api: ["ng new", "ng serve", "ng build"]
tags: [setup, node, cli]
related: [project-structure]
---
## Why you need it

> **Key idea:** one command-line tool, `ng`, **creates** your app and **runs** it.

Before you can build the café's order page, your computer needs three tools: one that runs
JavaScript outside the browser, one that creates and runs Angular apps, and an editor to write code
in.

You type most commands in a **terminal**: a window where you type a command and press Enter. On
Windows, open **PowerShell**. On macOS or Linux, open **Terminal**.

## The tools

> **Key idea:** each tool **stands on** the one before it.

> **Node.js:** a program that runs JavaScript on your computer, outside the browser. It comes with
> **npm**, a tool that downloads JavaScript packages.

> **Angular CLI:** a command-line tool, called `ng`, that creates Angular projects and runs them.

```flow
node: Node.js + npm | run JavaScript, download packages @blue
cli: Angular CLI | the ng command @primary
app: Your app | created and run by ng @green
node -> cli: npm install -g
cli -> app: ng new, ng serve
```

## Try it

**Step 1. Install Node.js.** Download the version marked **LTS** from
[nodejs.org](https://nodejs.org/) and run the installer. Open a new terminal and type:

```bash
node -v
```

**Result:** a version number, such as `v24.22.1`.

**Step 2. Install and check the Angular CLI.**

```bash
npm install -g @angular/cli
ng version
```

`-g` installs it for your whole computer, so `ng` works in any folder. The first time you run `ng`, it
asks whether to share usage data with the Angular team; either answer is fine.

**Result:** the output includes `Angular CLI : 22.3.0` (or a higher number).

**Step 3. Install an editor.** Install [Visual Studio Code](https://code.visualstudio.com/). In its
**Extensions** view, install **Angular Language Service**: it marks mistakes in Angular code while
you type.

**Step 4. Create the project.** In the terminal, go to the folder where you keep your code, and run:

```bash
ng new cafe --style=css --ssr=false --ai-config=none
```

> **Project:** the folder that holds everything for one app: its code, its settings and the packages
> it uses.

The three options answer questions the CLI would otherwise ask you:

| Option | The question it answers |
|---|---|
| `--style=css` | Which stylesheet system would you like to use? Plain CSS. |
| `--ssr=false` | Do you want Server-Side Rendering? Not now (chapter 19). |
| `--ai-config=none` | Which AI tools should Angular integrate with? None. |

**Result:** after a minute or two, the last line says `Packages installed successfully.`

**Step 5. Run the app.**

```bash
cd cafe
ng serve
```

**Result:** the terminal shows `Local: http://localhost:4200/`. Open that address in your browser:
the page says **Hello, cafe** and *Congratulations! Your app is running. 🎉*

To stop the app, click in the terminal and press **Ctrl+C**.

## The dev server

> **Key idea:** `ng serve` rebuilds the app **every time you save** a file.

> **Dev server:** a small web server on your own computer that builds your app and sends it to your
> browser while you work.

The dev server watches your files. Save a change, and it builds the app again and reloads the page.
`localhost` means "this computer", so only you can see the page.

> **You might think:** `ng serve` puts your app on the internet.
>
> **Actually:** it runs only on your computer, for development. To publish an app you build it with
> `ng build` and upload the result.

## Other ng commands

You will use a few more commands as the course goes on:

| Command | What it does | Where you learn it |
|---|---|---|
| `ng generate component menu` | Creates the files of a new component | Lesson 3.2 |
| `ng build` | Builds an optimized copy of the app into `dist/` for deployment (chapter 19 covers server rendering modes) | Chapter 19 |
| `ng update`, `ng add` | Updates Angular, adds libraries | Lesson 21.6 |

## Common mistakes

- **PowerShell says `ng.ps1 cannot be loaded because running scripts is disabled on this system`.**
  Windows blocks script files by default, and `ng` starts through one. Run
  `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` once, then open a new terminal.
- **`ng` prints `The Angular CLI requires a minimum Node.js version of v22.22.3 or v24.15.0 or v26.0.0.`**
  Your Node.js is too old. Install the LTS version from nodejs.org and open a new terminal.
- **`Error: This command is not available when running the Angular CLI outside a workspace.`** You
  ran `ng serve` outside the project. Run `cd cafe` first.
- **`Port 4200 is already in use.`** Another `ng serve` is still running. Stop it with Ctrl+C, or
  answer `y` to use another port.

## Recap

- Node.js runs JavaScript on your computer, and npm installs packages such as the Angular CLI.
- `ng new cafe` creates a project folder with starter files and packages.
- `ng serve` runs a dev server at `http://localhost:4200/` that rebuilds on every save.
- `ng build` makes the optimized copy you publish.

**You now have a running Angular app.** Next, lesson 1.3 shows what is inside the project folder.
