---
slug: install-the-tools
title: "Install the tools"
topic: start-here
kind: task
summary: "Set up Node.js, the Angular CLI and an editor, and prove that each one works."
goal: "Install Node.js, the Angular CLI and an editor, and check that they work."
requires: [what-is-angular]
api: ["ng version"]
tags: [setup, node, cli]
related: [ng-new]
---
## Why you need it

Before you can build the café's order page, your computer needs three tools. One runs JavaScript
outside the browser. One creates and runs Angular projects. One is the editor where you write code.

You type most commands in a *terminal*: a window where you type a command and press Enter. On
Windows, open **PowerShell**. On macOS, open **Terminal**.

> **Node.js:** a program that runs JavaScript on your computer, outside the browser. It comes with
> **npm**, a tool that downloads JavaScript packages.

## Try it

**Step 1. Install Node.js.** Go to [nodejs.org](https://nodejs.org/) and download the version marked
**LTS**. Run the installer, then open a new terminal and type:

```bash
node -v
```

**Result:** the terminal prints a version number, such as `v24.22.1`. The Angular CLI used in this
course (version 22.3) needs Node.js 22.22.3 or later, 24.15.0 or later, or 26.0.0 or later.

**Step 2. Install the Angular CLI.**

> **Angular CLI:** a command-line tool, called `ng`, that creates Angular projects and runs them.

```bash
npm install -g @angular/cli
```

The `-g` part installs it for your whole computer, so the `ng` command works in any folder.

**Step 3. Check the Angular CLI.**

```bash
ng version
```

The first time you run `ng`, it asks whether you want to share usage data with the Angular team.
Answer `y` or `n`. Either answer is fine.

**Result:** the output includes lines like these. Your numbers may be higher.

```text
Angular CLI       : 22.3.0
Node.js           : 24.22.1
Package Manager   : npm 11.19.1
```

**Step 4. Install an editor.** Install [Visual Studio Code](https://code.visualstudio.com/). Open
the **Extensions** view, search for **Angular Language Service** and install it. It highlights
mistakes in Angular code while you type.

## How it works

Each tool sits on top of the one before it:

```flow
node: Node.js | runs JavaScript on your computer @neutral
npm: npm | downloads packages @blue
cli: Angular CLI | the ng command @primary
app: Your project | created and run by ng @green
node -> npm
npm -> cli: npm install -g
cli -> app: ng new, ng serve
```

You installed Node.js and npm once. npm then installed the Angular CLI. In the next lesson, the CLI
creates your first project.

## Common mistakes

- **PowerShell says `ng.ps1 cannot be loaded because running scripts is disabled on this system`.**
  Windows blocks script files by default, and `ng` starts through one. Run
  `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` once, then open a new terminal.
- **`ng` prints `The Angular CLI requires a minimum Node.js version of v22.22.3 or v24.15.0 or v26.0.0.`**
  Your Node.js is too old. Install the LTS version from nodejs.org, open a new terminal, and run
  `node -v` again.

## Recap

- Node.js runs JavaScript on your computer, and npm installs packages.
- `npm install -g @angular/cli` gives you the `ng` command; `ng version` checks it.
- VS Code with the Angular Language Service is your editor for this course.
