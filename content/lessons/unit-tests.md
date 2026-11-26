---
slug: unit-tests
title: "Unit tests with Vitest and TestBed"
topic: testing
kind: task
summary: "Test components with TestBed and ComponentFixture: set inputs, wait with whenStable, click and check the DOM, and replace services with Vitest mocks."
goal: "Write component tests for a drink card, mock a service with vi.fn, and fix the most common reasons unit tests fail."
requires: [testing-strategy]
aliases: [testbed-component, vitest-mocking, pitfall-unit-test-mistakes]
api: ["TestBed", "whenStable()", "vi.fn()"]
tags: [testing, vitest, testbed]
related: [component-harnesses, http-testing]
---
## Why you need it

> **Key idea:** **TestBed** creates a component as Angular would, so a test can set its inputs, click it and read its DOM.

The drink card takes a drink as input, shows the name and price, and emits `add` when the button is
clicked. You could check that by hand in the browser after every change. A component test does it in
milliseconds, every time you run `ng test`.

> **TestBed:** Angular's testing utility. It configures a small Angular environment for each test and
> creates components and services in it.

> **ComponentFixture:** what `TestBed.createComponent` returns: the component instance, its DOM, and
> methods to wait for updates.

## Try it

```typescript
// src/app/drink-card/drink-card.spec.ts
import { TestBed } from '@angular/core/testing';
import { DrinkCard, Drink } from './drink-card';

const latte: Drink = { id: 1, name: 'Latte', price: 4 };

describe('DrinkCard', () => {                                    // ①
  it('shows the name', async () => {                             // ②
    const fixture = TestBed.createComponent(DrinkCard);
    fixture.componentRef.setInput('drink', latte);               // ③
    await fixture.whenStable();                                  // ④
    const h3 = fixture.nativeElement.querySelector('h3');
    expect(h3.textContent).toBe('Latte');                        // ⑤
  });
});
```

① `describe` groups tests; `it` is one test. Vitest provides both, with no import.
② The test is `async`, because it waits for the template.
③ `setInput` sets an input as a parent would.
④ `whenStable` waits until Angular has updated the DOM.
⑤ `expect(...).toBe(...)` checks a value. A failed check fails the test.

Run the tests:

```bash
# in the project folder
ng test
```

**Result:** Vitest lists *shows the name* with a check mark.

## Clicks and outputs

```typescript
// src/app/drink-card/drink-card.spec.ts (another test)
it('emits add on click', async () => {
  const fixture = TestBed.createComponent(DrinkCard);
  fixture.componentRef.setInput('drink', latte);
  await fixture.whenStable();

  const added: Drink[] = [];
  fixture.componentInstance.add.subscribe((d) => added.push(d));   // ①
  fixture.nativeElement.querySelector('button').click();            // ②

  expect(added).toEqual([latte]);                                   // ③
});
```

① Outputs can be subscribed to in tests.
② `click()` on the real button runs the `(click)` handler.
③ `toEqual` compares contents; `toBe` compares identity.

## Mocking a service

> **Key idea:** replace a real service with a **fake** whose methods are `vi.fn()` spies.

The menu component loads drinks through `DrinkApi`. A test should not call a real server:

```typescript
// src/app/menu/menu.spec.ts
it('shows the drinks from the API', async () => {
  const list = vi.fn(() => of([{ id: 3, name: 'Espresso', price: 3 }]));     // ①
  TestBed.configureTestingModule({
    providers: [{ provide: DrinkApi, useValue: { list } }],                  // ②
  });
  const fixture = TestBed.createComponent(Menu);
  await fixture.whenStable();

  expect(list).toHaveBeenCalledTimes(1);                                     // ③
  expect(fixture.nativeElement.querySelector('.count').textContent).toBe('1 drinks');
});
```

① `vi.fn` creates a function that records its calls. This one returns an Observable of one drink.
② `useValue` gives components the fake instead of the real `DrinkApi` (lesson 11.4).
③ Spies can be asked how they were called.

## Why tests fail

> **Key idea:** most failing component tests forgot to **wait**, or forgot an **input**.

In tests:

- Without `await fixture.whenStable()`, the `<h3>` was still **empty**: the template had not been
  updated yet.
- After changing the input to a price of 5, the DOM still showed *$4* until the next `whenStable`.
- The test that `ng generate component` creates failed with *NG0950: Input "drink" is required but no
  value is available yet*, because it does not set required inputs.

> **You might think:** tests share the component from the previous test.
>
> **Actually:** TestBed is reset before each test. Every `it` creates its own fixture and providers.

## Common mistakes

- **The DOM shows old or no text.** The test did not wait. Add `await fixture.whenStable()` after each
  change.
- **NG0950 in a generated test.** A required input is missing. Call `setInput` before waiting.
- **A test calls the real server.** The service was not replaced. Provide a fake with `useValue`, or use
  `HttpTestingController` (lesson 20.4).
- **Tests check private fields.** They break on refactors. Check what the DOM shows.

## Recap

- `TestBed.createComponent` creates a component; `setInput` sets inputs.
- `await fixture.whenStable()` after every change, then read `fixture.nativeElement`.
- Fake services with `{ provide: Service, useValue: { method: vi.fn(...) } }`.
- `expect(...).toBe`, `toEqual` and `toHaveBeenCalledTimes` check results.

**You can now test a component.** Next, lesson 20.3 uses harnesses to make these tests simpler.
