---
slug: testing-strategy
title: "Testing strategy"
topic: testing
kind: concept
summary: "The test pyramid: what unit, component, integration and end-to-end tests each prove, how many of each to write, and what is worth testing in an Angular app."
goal: "Choose the right kind of test for a piece of code, and plan a balanced set of tests for a feature."
requires: [browser-only-code]
aliases: [test-pyramid]
api: []
tags: [testing, strategy]
related: [unit-tests, e2e-tests]
---
## Why you need it

> **Key idea:** each kind of test answers a **different question**; a good test suite mixes them by **cost**.

The café team wants confidence that a release does not break ordering. One developer writes only
end-to-end tests that click through the whole site: they catch real problems, but take ten minutes and
are **flaky** — failing now and then for no clear reason. Another writes only tiny unit tests: they run
in two seconds, but the app broke anyway, because the pieces did not fit together. The **test pyramid**
describes a balance between the two.

> **Test:** code that runs your code with known inputs and checks the result automatically.

## The pyramid

> **Key idea:** **many** fast unit tests, **some** integration tests, **few** slow end-to-end tests.

```tree
How much of the app does the test run?
  One function or class
    [unit] Unit tests: many, milliseconds each @green
  A component with its template, or a few pieces together
    [integration] Component and integration tests: some @blue
  The whole app in a real browser, with a server
    [e2e] End-to-end tests: few, seconds each @amber
```

| Kind | Runs | Proves | Speed | Tool here |
|---|---|---|---|---|
| unit | one function, pipe, or service | the logic is right | very fast | Vitest |
| component | a component and its template, in a simulated DOM (by default) | the template shows the right things and reacts to clicks | fast | Vitest + TestBed |
| integration | several real pieces together, with fake HTTP | the pieces fit together | fast | TestBed + `HttpTestingController` |
| end-to-end (E2E) | the built app in a browser | a user can complete a task | slow | Cypress (or Playwright) |

Angular projects run unit and component tests with `ng test`, which uses **Vitest** in new projects.
Pure unit tests for plain functions or pipes can run directly in Vitest without `TestBed`, while
components and services that rely on dependency injection or templates use `TestBed`. Lessons 20.2 to
20.4 cover Vitest and `TestBed`; lesson 20.5 uses Cypress for end-to-end tests (Playwright is another
mainstream E2E choice that follows the same principles).

## What to test

> **Key idea:** test **behaviour** the user or caller can see, not **how** the code does it.

| Worth testing | Usually not worth testing |
|---|---|
| a pipe that formats prices, including edge cases | that Angular renders `{{ name }}` |
| a service method's result for different inputs | private methods, one by one |
| a component shows an error when loading fails | the exact CSS classes of a layout |
| a guard redirects signed-out users | third-party libraries |
| the order flow works from menu to confirmation (E2E) | every form field again in E2E |

A test that checks **what** a component shows survives refactoring. A test that checks **how**, such as
which private method was called, breaks every time the code is reorganised, even when the app still
works.

> **You might think:** 100% code coverage means the app is well tested.
>
> **Actually:** coverage counts which lines ran, not whether any test checked their result. A test
> with no `expect` can reach 100%. Use coverage to find untested areas, not as a goal.

## A plan for one feature

For the cart feature, a balanced set might be:

1. **Unit:** the cart total, including an empty cart and a discount.
2. **Component:** the cart panel shows each item and the total, and **Remove** removes one.
3. **Integration:** the menu page loads drinks through fake HTTP and adds one to the cart.
4. **E2E:** a customer orders a latte and sees the confirmation page.

Most bugs are caught by the first three, in seconds. The single E2E test proves the real app, with the
real server, still lets a customer order.

## Common mistakes

- **Only E2E tests.** The suite is slow and flaky, and a failure does not say which piece broke. Move
  checks down the pyramid.
- **Tests that break on every refactor.** They test private details. Test inputs and visible results.
- **Chasing a coverage number.** Tests without real checks inflate it. Review what tests assert.

## Recap

- Unit tests check one piece, component tests a template, integration tests pieces together, E2E the whole app.
- Write many fast tests at the bottom of the pyramid and few slow ones at the top.
- Test behaviour that callers and users can see.
- Coverage shows what ran, not what was checked.

**You now know what to test.** Next, lesson 20.2 writes unit and component tests with Vitest and TestBed.
