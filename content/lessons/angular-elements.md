---
slug: angular-elements
title: "Angular Elements"
topic: architecture
kind: task
summary: "Package an Angular component as a custom element with createCustomElement, so any web page can use it as a tag, with attributes, properties and DOM events."
goal: "Turn a rating component into a custom element, pass it values by attribute and property, and listen to its events from plain JavaScript."
requires: [micro-frontends]
aliases: []
api: ["createCustomElement()", "customElements.define()"]
tags: [architecture, web-components, micro-frontends]
related: [micro-frontends, inputs, outputs]
---
## Why you need it

> **Key idea:** a **custom element** is a tag the browser itself understands, so **any** page can use it.

The café's marketing site is not built with Angular, but it should show the drink rating widget from the
app. Rewriting the widget for that site would mean two versions to maintain. **Angular Elements** wraps
the Angular component as a standard custom element, such as `<cafe-rating>`. The marketing site adds the
script and the tag, and never needs to know Angular is inside.

> **Custom element:** an HTML element defined by JavaScript with `customElements.define`, usable like a
> built-in tag. Custom element names must contain a hyphen.

## Try it

Install the package:

```bash
# in the project folder
npm install @angular/elements
```

The component is an ordinary component:

```typescript
// src/app/rating/rating.ts
import { Component, ViewEncapsulation, input, numberAttribute, output } from '@angular/core';

@Component({
  selector: 'app-rating',
  encapsulation: ViewEncapsulation.ShadowDom,                          // ①
  styles: 'p { color: crimson; }',
  template: `
    <p>{{ drink() }}: {{ maxStars() }} stars</p>
    <button (click)="rated.emit({ stars: 4 })">Rate</button>
  `,
})
export class Rating {
  readonly drink = input('');
  readonly maxStars = input(5, { transform: numberAttribute });        // ②
  readonly rated = output<{ stars: number }>();
}
```

① Shadow DOM keeps the page's CSS out of the widget, and keeps the widget's crimson text style out of the page.
② HTML attributes are always strings, so `numberAttribute` (and `booleanAttribute` for flags) coerces string attributes safely into numbers or booleans. Pass objects and arrays as JavaScript properties.

Register it as a custom element:

```typescript
// src/main.ts
import { createApplication } from '@angular/platform-browser';
import { createCustomElement } from '@angular/elements';
import { Rating } from './app/rating/rating';

createApplication().then((app) => {                                      // ①
  if (!customElements.get('cafe-rating')) {                              // ②
    const RatingElement = createCustomElement(Rating, { injector: app.injector });
    customElements.define('cafe-rating', RatingElement);                 // ③
  }
});
```

① Starts Angular without a root component, to get an injector.
② Guards against duplicate-registration errors if the script loads more than once.
③ Wraps the component in a custom element class and registers the tag name with the browser.

## Using the element

> **Key idea:** **inputs** become attributes and properties; **outputs** become DOM **events**.

```html
<!-- Any page: no Angular code here -->
<cafe-rating drink="Latte" max-stars="3"></cafe-rating>
<script>
  const rating = document.querySelector('cafe-rating');
  rating.maxStars = 10;                                               // ①
  rating.addEventListener('rated', (e) => console.log(e.detail));     // ②
</script>
```

① A property can be set from JavaScript, with any type.
② The output's value arrives in the event's `detail`.

**Result:** the element first shows *Latte: 3 stars* (coerced to a number by `numberAttribute`). Setting
the `maxStars` property updates it to *Latte: 10 stars*. Clicking **Rate** fires a `rated` event whose
`detail` is `{ stars: 4 }`, and the widget's crimson text colour stays scoped inside its shadow root.

| Angular | Custom element |
|---|---|
| `input()` named `maxStars` | attribute `max-stars`, property `maxStars` |
| `output()` named `rated` | DOM event `rated`, value in `event.detail` |
| `ViewEncapsulation.ShadowDom` | content in a shadow root |

> **You might think:** the attribute keeps the input's name, `maxStars`.
>
> **Actually:** attribute names are dashed—setting `maxstars` changes nothing, while `max-stars` works.
> Attribute values are always strings, so use `numberAttribute` or `booleanAttribute` for primitives and
> pass objects or arrays as JavaScript properties.

## Shipping it

Build the project as usual with `ng build`. Because Angular 22 emits ES modules, the host page loads the
generated JavaScript with `<script type="module" src="...">` (and any global styles with `<link>`). Use
`--output-hashing=none` if the host expects fixed filenames, or serve hashed filenames through versioned
URLs or a manifest (lesson 21.4).

Keep the element's public surface small: a few inputs and events form its contract with every page that
uses it.

## Common mistakes

- **The tag shows nothing.** `customElements.define` never ran, or the script is not loaded on the page.
  Check the console and the network tab.
- **`"cafe" is not a valid custom element name`.** Calling `customElements.define('cafe', …)` throws
  this error because the name has no hyphen. Always include one, such as `cafe-rating`.
- **An attribute is ignored.** It used the camelCase input name. Use the dashed name, or set the property.
- **The page's CSS changes the widget.** Use `ViewEncapsulation.ShadowDom`.

## Recap

- `createCustomElement(Component, { injector })` turns a component into a custom element class.
- `customElements.define('cafe-rating', Element)` registers the tag; names need a hyphen.
- Inputs become dashed attributes and properties; outputs become DOM events with `detail`.
- Shadow DOM isolates the element's styles from the page.

**You can now share a component with any page.** Next, lesson 21.6 keeps the project up to date.
