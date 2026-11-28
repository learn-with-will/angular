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
    expect(h3?.textContent?.trim()).toBe('Latte');               // ⑤
  });
});
```

① `describe` groups tests; `it` is one test. Angular CLI configures Vitest with globals enabled, so `describe`, `it`, `expect`, and `vi` work without imports (in custom Vitest configs without `globals: true`, import them from `'vitest'`).
② The test is `async`, because it waits for the template.
③ `setInput` sets an input as a parent would.
④ `whenStable` waits until Angular has updated the DOM. In zoneless Angular 22 apps, `await fixture.whenStable()` is preferred over manual `fixture.detectChanges()` because it lets Angular's scheduler flush signal updates and pending work.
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
② `click()` on the real button runs the `(click)` handler. `output()` emissions fire synchronously on `.click()`, so `added` is populated immediately; when a click updates the DOM, call `await fixture.whenStable()` before reading the DOM.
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
  expect(fixture.nativeElement.querySelector('.count')?.textContent?.trim()).toBe('1 drink');
});
```

① `vi.fn` creates a spy function that records its calls. This one returns an Observable of one drink using `of` (with `import { of } from 'rxjs';`). To spy on a method of an existing object or service instead of replacing it, use `vi.spyOn(obj, 'method')`.
② `useValue` gives components the fake instead of the real `DrinkApi` (lesson 11.4).
③ Spies can be asked how they were called.

When several tests share setup such as `TestBed.configureTestingModule(...)`, put it in a `beforeEach(() => { ... })` block so it runs before each `it`. To test a service that relies on dependency injection without a component, retrieve it with `TestBed.inject(CartStore)`; pure functions and pipes with no DI can be called directly in Vitest without `TestBed`.

## Why tests fail

> **Key idea:** most failing component tests forgot to **wait**, or forgot an **input**.

Watch for three frequent traps:

- Without `await fixture.whenStable()`, the `<h3>` stays **empty** because the template has not been
  updated yet.
- After changing an input (such as a new price of 5), the DOM still shows the previous value (*$4*)
  until the next `await fixture.whenStable()`.
- The starter test that `ng generate component` creates throws *NG0950: Input "drink" is required but no
  value is available yet* until you call `setInput` for each required input.

> **You might think:** tests share the component from the previous test.
>
> **Actually:** TestBed is reset before each test. Every `it` creates its own fixture and providers.

## Common mistakes

- **The DOM shows old or no text.** The test did not wait. Add `await fixture.whenStable()` after each
  input change or click that updates the DOM (only synchronous `output()` checks can run immediately
  after `.click()`).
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
