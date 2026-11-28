---
slug: component-harnesses
title: "Component harnesses"
topic: testing
kind: task
summary: "Test components through harnesses: classes that hide a component's DOM behind methods such as getName() and add(), from Angular Material or your own."
goal: "Write a harness for the drink card, use it in a test, and load several harnesses from a page."
requires: [unit-tests]
aliases: [custom-harness]
api: ["ComponentHarness", "TestbedHarnessEnvironment"]
tags: [testing, cdk, harness]
related: [unit-tests, virtual-scrolling]
---
## Why you need it

> **Key idea:** a harness is a **remote control** for a component: tests press its buttons instead of searching its DOM.

Twelve tests use the drink card, and each one contains
`fixture.nativeElement.querySelector('h3')`. The designer changes the title to an `<h2>`, and twelve
tests break although nothing a customer sees is wrong. A **harness** keeps those selectors in one
class. Tests call `card.getName()`; when the markup changes, only the harness changes.

> **Component harness:** a class that knows how to find and use one component's DOM, and offers
> methods for it. It comes from the CDK's testing package (`@angular/cdk/testing`).

The CDK must be installed (lesson 18.1). Angular Material ships ready-made harnesses for its components,
such as `MatButtonHarness`.

## Try it

```typescript
// src/app/drink-card/drink-card-harness.ts
import { ComponentHarness } from '@angular/cdk/testing';

export class DrinkCardHarness extends ComponentHarness {
  static hostSelector = 'app-drink-card';                     // ①
  private readonly title = this.locatorFor('h3');              // ②
  private readonly button = this.locatorFor('button');

  async getName(): Promise<string> {
    return (await this.title()).text();                        // ③
  }

  async add(): Promise<void> {
    return (await this.button()).click();
  }
}
```

① The component's selector: how a harness finds the component on a page.
② `locatorFor` returns a function that finds an element inside the component.
③ Every harness method is `async`, and element methods such as `text()` and `click()` return Promises.
That keeps harnesses environment-agnostic so the same API works both in synchronous `TestBed` tests and
in asynchronous end-to-end browsers.

Use it in a test:

```typescript
// src/app/drink-card/drink-card.spec.ts
import { TestbedHarnessEnvironment } from '@angular/cdk/testing/testbed';

it('shows the name', async () => {
  const fixture = TestBed.createComponent(DrinkCard);
  fixture.componentRef.setInput('drink', latte);
  const card = await TestbedHarnessEnvironment.harnessForFixture(fixture, DrinkCardHarness);   // ①
  expect(await card.getName()).toBe('Latte');
});
```

① Creates a harness for the fixture's own component.

**Result:** the test passes even though it never calls `whenStable`. Harness methods run change
detection and wait for the component to be stable before they read or click.

## Harnesses in a page

> **Key idea:** a **loader** finds every harness of a kind inside a bigger component.

```typescript
// src/app/menu/menu.spec.ts (inside a test)
const loader = TestbedHarnessEnvironment.loader(fixture);                   // ①
const cards = await loader.getAllHarnesses(DrinkCardHarness);              // ②
expect(await cards[1].getName()).toBe('Mocha');
await cards[1].add();
expect(TestBed.inject(CartStore).count()).toBe(1);
```

① A loader searches the fixture's DOM.
② `getAllHarnesses` returns one harness per matching component. `getHarness` returns the first, and
fails if there is none.

**Result:** the menu page renders two cards; the harness for the second one reads *Mocha*, and its
`add()` puts one drink in the cart.

To avoid brittle array indexing like `cards[1]`, many harnesses expose a static `.with({ ... })` filter
backed by `HarnessPredicate`—for example, `await loader.getHarness(MatButtonHarness.with({ text: 'Add' }))`
finds the exact button regardless of position.

| Method on a harness class | Finds |
|---|---|
| `locatorFor('css')` | the first matching element; fails if none |
| `locatorForOptional('css')` | the first matching element, or `null` if none |
| `locatorForAll('css')` | all matching elements |

> **You might think:** harnesses are only for Angular Material.
>
> **Actually:** Material's harnesses are built with the same `ComponentHarness` class. Any component
> can have one, and one harness can use another to reach a child component.

## Common mistakes

- **A harness method returns a Promise object instead of text.** It was not awaited. `await` every
  harness call.
- **`getHarness` fails with "Failed to find element".** The `hostSelector` does not match the
  component's selector, or the component is not rendered yet.
- **Tests still use `querySelector`.** The harness should be the only place that knows the markup.

## Recap

- A harness wraps a component's DOM in `async` methods such as `getName()` and `add()`.
- Extend `ComponentHarness`, set `hostSelector`, and find elements with `locatorFor`.
- `harnessForFixture` gives a harness for the tested component; a `loader` finds harnesses on a page.
- Harness methods wait for stability, so tests need fewer manual waits.

**You can now test through harnesses.** Next, lesson 20.4 tests HTTP calls without a server.
