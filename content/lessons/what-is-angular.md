---
slug: what-is-angular
title: "What is Angular?"
topic: start-here
kind: concept
summary: "See what Angular does for you, and what you will have built by the end of the first track."
goal: "Explain what Angular is for and what you will build in this course."
requires: []
tags: [angular, basics]
related: [install-the-tools, how-your-app-starts]
---
## Why you need it

A small café wants an order page. Customers see the menu, press **Add** next to a drink, and watch
the total go up.

You can build that with plain HTML and JavaScript. Then you write every small job yourself: find the
right element, change its text, and keep the total in step with the order. Each new feature adds more
of this code, and soon it is hard to follow.

Angular does those jobs for you. You describe what the page should show for your data. When the data
changes, Angular updates the page.

> **Framework:** a ready-made set of tools and rules for building one kind of program. You write your
> parts, and the framework runs them.

## How it works

Angular is a framework for web apps that run in the browser. Most Angular apps are single-page apps.

> **Single-page app:** a website that loads one HTML page, then changes what is on the screen
> without loading a new page from the server.

You build an Angular app from components.

> **Component:** one piece of the page, such as the menu or the cart. It has its own HTML and its own
> code.

The HTML of a component is called its *template*. Around components, Angular gives you a few more
tools. You will meet them in this order:

| Part | What it does for you | Where you learn it |
|---|---|---|
| Components and templates | Split the page into pieces and show your data | Chapters 3 and 4 |
| Signals | Hold data that changes, so the page updates by itself | Chapter 5 |
| Services | Share data and code between components | Chapter 9 |
| Router | Show a different page for each address | Chapter 10 |
| Forms | Read and check what the user types | Chapter 12 |
| HttpClient | Fetch data from a server | Chapter 14 |

**What you will build.** The course has three tracks. In the first track, *Foundations*, you build
the café's order page on your own computer. It has a menu of drinks, an **Add** button for each one,
and a cart with a live total. The second track, *Building real apps*, adds pages, forms and data from a
server. The third track, *Professional Angular*, holds deeper topics that you pick when you need them.

## Common mistakes

- **A tutorial talks about "AngularJS", `ng-app` or `$scope`.** AngularJS is the first version of
  Angular, from 2010. It works in a different way and is no longer maintained. Look for material
  about Angular without the "JS".
- **Code from a tutorial has `@NgModule` or `*ngIf`, and nothing like it is in your project.**
  Older Angular versions used these. They are not used by the projects you create in this course.
  When you see them, the tutorial was written for an older version.

## Recap

- Angular is a framework that keeps the page in step with your data.
- An Angular app is a single-page app built from components.
- By the end of the first track, you will have a café order page with a working cart.
