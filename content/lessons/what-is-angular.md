---
slug: what-is-angular
title: "What Angular is"
topic: angular
kind: concept
summary: "What Angular does for you, how an Angular app works in the browser, and what you will build in this course."
goal: "Explain what Angular is for, what a single-page app is, and how this course is organised."
requires: []
aliases: [modern-defaults]
tags: [angular, basics]
related: [angular-cli, application-startup]
---
## Why you need it

> **Key idea:** you describe what the page shows for your data, and Angular **keeps** the page in step
> with it.

A small café wants an order page. Customers see the menu, press **Add** next to a drink, and watch
the total go up.

You can build that with plain HTML and JavaScript. Then you write every small job yourself: find the
right element, change its text, and keep the total in step with the order. Each new feature adds more
of this code, and soon it is hard to follow.

Angular does those jobs for you.

> **Framework:** a ready-made set of tools and rules for building one kind of program. You write your
> parts, and the framework runs them.

Angular is a framework for web apps that run in the browser. It is free, open source, and made by a
team at Google.

## Single-page apps

> **Key idea:** an Angular app loads **one** page, then changes what is on the screen by itself.

> **Single-page app:** a website that loads one HTML page, then changes what is on the screen
> without loading a new page from the server.

Step through what happens when a customer visits the café's site:

```sequence
@steps
actor user: Customer
actor app: Browser | runs the Angular app @primary
actor server: Server
user -> app: Opens the café site
= The customer types the address or clicks a link.
app -> server: Asks for the page
= The browser asks the server for the site, as for any website.
server --> app: index.html + JavaScript | sent once
= The server sends one HTML page and the app's JavaScript code. This happens only once.
user -> app: Clicks "Cart"
= Later, the customer opens the cart.
note app: Angular swaps the content | no new page from the server @green
= Angular changes what is on the screen by itself. The browser does not load a new page.
```

Because the page never reloads, the app feels fast, and it can keep data such as the cart while the
customer moves around.

## Components

> **Key idea:** you build an Angular app from **components**, small pieces of the page.

> **Component:** one piece of the page, such as the menu or the cart. It has its own HTML, its own
> code, and its own styles.

The HTML of a component is called its **template**. Chapter 3 shows how components are made and
fitted together.

Around components, Angular gives you more tools. You will meet them in this order:

| Part | What it does for you | Chapter |
|---|---|---|
| Components and templates | Split the page into pieces and show your data | 3, 4, 5 |
| Signals | Hold data that changes, so the page updates by itself | 6 |
| Services | Share data and code between components | 11 |
| Router | Show a different page for each address | 12 |
| Forms | Read and check what the user types | 13 |
| HttpClient | Fetch data from a server | 14 |

## Modern Angular

> **Key idea:** Angular has changed a lot, so **check the version** of any tutorial you read.

> **You might think:** Angular and AngularJS are the same framework.
>
> **Actually:** AngularJS is the first version, from 2010. It works in a different way and is no
> longer maintained. Look for material about Angular without the "JS".

Even within Angular, the defaults have moved in the last few versions. This course uses Angular 22.
Older guides may show things your new project does not have:

| In an older guide | In your project | Since |
|---|---|---|
| `NgModule` or `standalone: true` | Standalone by default (no `standalone: true`); list what a component uses in `imports` | 17 / 19 |
| `menu.component.ts`, class `MenuComponent` | `menu.ts`, class `Menu` | 20 |
| `zone.js` in `package.json` | No Zone.js: signals and template events tell Angular what changed | 21 |
| Karma and Jasmine for tests | Vitest | 21 |

When a guide disagrees with what the CLI created for you, check the guide's Angular version before
you suspect your project.

## What you will build

The course has three tracks:

- **Foundations:** you build the café's order page on your own computer: a menu of drinks, an **Add**
  button for each one, and a cart with a live total.
- **Building real apps:** you add pages, forms and data from a server.
- **Professional Angular:** deeper topics, such as state management, performance and testing, which
  you pick when you need them.

## Common mistakes

- **A tutorial talks about `ng-app`, `$scope` or `controller`.** That is AngularJS, not Angular.
  Find a guide for Angular.
- **Code from a tutorial has `@NgModule` or `*ngIf`, and nothing like it is in your app.** It was
  written for an older Angular version. The same ideas exist in your project in a newer form, which
  this course teaches.

## Recap

- Angular is a framework that keeps the page in step with your data.
- An Angular app is a single-page app: one page, with content that Angular changes by itself.
- You build it from components, each with its own template, code and styles.
- Guides written for older versions, or for AngularJS, look different from your project.

**You now know what Angular is for.** Next, lesson 1.2 installs the tools and creates your first app.
