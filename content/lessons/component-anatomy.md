---
slug: component-anatomy
title: "Component anatomy"
topic: components
kind: concept
summary: "The three parts of every component, what the @Component decorator tells Angular, and what Angular builds from it."
goal: "Read any component file, name its parts, and write a small component by hand."
requires: [application-startup, modules-and-decorators]
aliases: [component-decorator]
api: ["@Component"]
tags: [components, decorator, selector, template]
related: [component-composition, component-styles]
---
## Why you need it

> **Key idea:** Angular builds every page from **small pieces** called components.

The café's website will have a menu, a cart and a checkout form. Put all of that in one HTML file and
one TypeScript file, and each file grows to thousands of lines. Changing the menu could then break the
cart by accident.

Components solve this. You already have one: `App`, created by `ng new`. In this lesson you take a
component apart, then write a second one by hand.

> **Component:** one piece of the page, such as the menu or the cart, with its own HTML, code and
> styles kept together.

## The three parts

> **Key idea:** Every component has the same **three** parts: a class, a template and styles.

| Part | Written in | What it holds | Café example |
|---|---|---|---|
| **Class** | TypeScript | Data and code: fields and methods | the café's name |
| **Template** | HTML | What the component shows | a heading and a list |
| **Styles** | CSS | How the template looks | a brown heading |

The template can show the class's fields: if the class has a field `cafeName`, the template can put
it on the page. The styles only change how things look.

## The @Component decorator

> **Key idea:** The decorator's **metadata** tells Angular how to use the class.

A class becomes a component only when it has the `@Component` decorator (lesson 2.3). The object
inside it is the component's **metadata**: information Angular reads about the class. Here is `App`,
slightly shortened:

```typescript
// src/app/app.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',          // ①
  templateUrl: './app.html',     // ②
  styleUrl: './app.css',         // ③
})
export class App {}
```

① The HTML tag that places this component: `<app-root>`.
② The file that holds the template.
③ The file that holds the styles.

> **Selector:** the name of the HTML tag that a component takes over. `selector: 'app-menu'` means
> "wherever a template says `<app-menu>`, draw this component".

Selectors start with `app-` so they never clash with real HTML tags such as `<menu>`. One more field
appears in most components: `imports`, the list of other components (and, later in the course, pipes
and directives) that this template uses.

## Example: a menu component

You will add a menu below the welcome heading. Later the CLI will create these files for you (lesson
3.2); doing it once by hand shows there is nothing hidden in them.

**Step 1. The class.** Create the folder `src/app/menu` and the file `menu.ts`:

```typescript
// src/app/menu/menu.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-menu',
  templateUrl: './menu.html',
  styleUrl: './menu.css',
})
export class Menu {
  protected readonly cafeName = 'Corner Café';
}
```

**Step 2. The template and the styles.** Create `menu.html` and `menu.css` next to it:

```html
<!-- src/app/menu/menu.html -->
<h2>{{ cafeName }} menu</h2>
<ul>
  <li>Espresso</li>
  <li>Latte</li>
</ul>
```

```css
/* src/app/menu/menu.css */
h2 {
  color: #6f4e37;
}
```

`{{ cafeName }}` means "show the field `cafeName` here". Lesson 4.1 covers it in full.

**Step 3. Use the component in App.**

```typescript
// src/app/app.ts
import { Component } from '@angular/core';
import { Menu } from './menu/menu';      // ①

@Component({
  selector: 'app-root',
  imports: [Menu],                       // ②
  templateUrl: './app.html',
})
export class App {}
```

```html
<!-- src/app/app.html -->
<h1>Welcome</h1>
<app-menu />
```

① Import the class from its file.
② List it in `imports`, so the template of `App` may use `<app-menu>`.

When nothing goes inside a component's tag, Angular lets you write the self-closing shorthand
`<app-menu />` instead of `<app-menu></app-menu>`.

**Result:** the page shows *Welcome*, a brown heading *Corner Café menu*, and the two drinks. *Welcome*
stays black: the colour in `menu.css` applies only inside the menu.

## The host element

> **Key idea:** Angular draws a component **inside** the tag that matches its selector.

Step through what happens when Angular meets `<app-menu />`:

```sequence
@steps
actor app: App's template | app.html
actor ng: Angular @primary
actor menu: Menu | class + template @blue
app -> ng: Meets <app-menu />
= While drawing App's template, Angular reaches the tag `<app-menu />`.
note ng: Finds Menu | its selector is app-menu @amber
= It looks for a component whose selector is `app-menu`, among those listed in `imports`.
ng -> menu: Creates an instance | new Menu()
= It creates one object from the class. That object is called an instance.
note menu: Draws menu.html | inside the <app-menu> tag @green
= It draws the menu's template inside the `<app-menu>` tag, reading the instance's fields.
```

> **You might think:** Angular replaces `<app-menu />` with the menu's HTML.
>
> **Actually:** the `<app-menu>` tag stays in the page, and the menu is drawn inside it.

Open the browser's developer tools (F12, Elements tab) and you see it:

```html
<app-root>
  <h1>Welcome</h1>
  <app-menu>
    <h2>Corner Café menu</h2>
    <ul>…</ul>
  </app-menu>
</app-root>
```

> **Host element:** the element that matches a component's selector. Angular draws the component's
> template inside it.

## The component tree

> **Key idea:** Components inside components form a **tree**, with `App` at the root.

This is where the café is heading:

```tree
App | app-root
  Header | logo and links
  Menu | app-menu
    DrinkCard | one per drink
  Cart | what the customer picked
```

Each box has its own class, template and styles, so you can change the cart without opening the
menu's files.

## Other forms you will see

- **Inline templates and styles.** A small component may write its HTML and CSS in the `.ts` file,
  with `` template: `…` `` and `` styles: `…` `` instead of `templateUrl` and `styleUrl`. It works the
  same. This course uses separate files.
- **`standalone: true` and `NgModule`.** Older code groups components in an `NgModule`. Since
  Angular 19 every component is standalone by default: it lists what it uses in its own `imports`,
  and you write neither.

## Common mistakes

- **The build fails with `NG8001: 'app-menu' is not a known element`.** The component that uses
  `<app-menu />` does not list `Menu` in its `imports`. Import the class and add `imports: [Menu]`.
- **The same `NG8001`, plus the warning `NG8113: All imports are unused`.** The tag does not match
  the selector, for example `<app-menus />`. Copy the tag from the `selector` field.

## Recap

- A component is a class, a template and styles, joined by the `@Component` decorator.
- `selector` says which tag places it; `templateUrl` and `styleUrl` say what it shows and how it looks.
- A template can use another component only if it is listed in `imports`.
- Angular creates an instance for each tag and draws the template inside that host element.

**You now know what a component is made of.** Next, lesson 3.2 lets the CLI create components for
you and fits several of them together.
