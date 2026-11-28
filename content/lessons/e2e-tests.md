---
slug: e2e-tests
title: "End-to-end tests with Cypress"
topic: testing
kind: task
summary: "Test the running app in a browser with Cypress: data-cy selectors, automatic retries, cy.intercept, custom commands, cy.session, and flaky tests."
goal: "Write a Cypress test that orders a drink, stub the API with a fixture, share steps with a custom command, and avoid flaky tests."
requires: [http-testing]
aliases: [cypress-basics, data-cy-selectors, cypress-retry-and-intercept, cypress-commands-session, pitfall-e2e-flaky]
api: ["cy.get()", "cy.intercept()", "cy.session()"]
tags: [testing, e2e, cypress]
related: [testing-strategy, http-testing]
---
## Why you need it

> **Key idea:** an end-to-end test **uses the app like a customer**: it opens pages, clicks and reads, in a real browser.

Unit tests proved each piece works. But the release still broke: the proxy setting was wrong, and the
menu never loaded in the real app. An **end-to-end (E2E)** test starts the real app in a real browser
and does what a customer does: open the menu, add a latte, check the cart. It is slow compared with a
unit test, so you write few of them, for the paths that matter most.

> **Cypress:** a tool that runs E2E tests in a browser it controls, and shows each step as it happens.

Install it, and open it once to create its folders:

```bash
# in the project folder
npm install cypress --save-dev
npx cypress open
```

Tests go in `cypress/e2e/` and end in `.cy.ts`. With `ng serve` running, set `baseUrl` to
`http://localhost:4200` in `cypress.config.ts`.

## Try it

```typescript
// cypress/e2e/order.cy.ts
describe('ordering', () => {
  it('adds a drink to the cart', () => {
    cy.visit('/');                                                     // ①
    cy.get('[data-cy=drink-name]').should('have.length.greaterThan', 2);   // ②
    cy.get('[data-cy=add]').first().click();                           // ③
    cy.get('[data-cy=cart-count]').should('have.text', 'Cart: 1');     // ④
  });
});
```

① Open the app at `baseUrl`.
② `cy.get` finds elements; `should` states what must be true.
③ Click the first **Add** button.
④ The cart badge must show one drink.

The template marks the elements the test needs:

```html
<!-- src/app/drink-card/drink-card.html -->
<h3 data-cy="drink-name">{{ drink().name }}</h3>
<button data-cy="add" (click)="add.emit(drink())">Add</button>
```

`npx cypress run` runs all tests without a window, for example on a build server. In CI, start the
Angular dev server and wait for it to listen before running `npx cypress run` (a helper such as
`start-server-and-test` handles both in one command). Other E2E tools such as Playwright follow the same
principles—stable test selectors, auto-retrying assertions, network stubbing, and isolated sessions.

## Selectors and retries

> **Key idea:** select by **`data-cy`** attributes, and let Cypress **retry** until the page is ready.

A selector such as `.card > h3` breaks when a designer changes the markup. A `data-cy` attribute exists
only for tests, so nobody changes it by accident. Cypress's own best practices recommend it.

You never write "wait two seconds" in Cypress. `cy.get(...).should(...)` **retries** until the
assertion passes or a timeout runs out: 4 seconds by default (`defaultCommandTimeout`). When the menu
arrives after half a second, the test simply waits for it.

> **You might think:** `cy.wait(2000)` makes a test safe.
>
> **Actually:** it makes it slow when the app is fast, and still fails when the app is slower. Wait for
> something visible with `should`, or for a request with `cy.wait('@alias')`.

## Fake responses: cy.intercept

> **Key idea:** `cy.intercept` lets a test **answer** API calls, so it does not depend on the server's data.

```typescript
// cypress/e2e/menu.cy.ts (inside a test)
cy.intercept('GET', '/api/drinks', { fixture: 'drinks.json' }).as('drinks');   // ①
cy.visit('/');
cy.wait('@drinks');                                                           // ②
cy.get('[data-cy=drink-name]').first().should('have.text', 'Test Latte');
```

① Answer `GET /api/drinks` with `cypress/fixtures/drinks.json`, and name the route `drinks`.
② Wait until that request has happened.

The response can also set `statusCode: 500` to test the error message, or `delay` to test the loading
state. Use real responses in a few tests and stubs in the rest.

## Custom commands and cy.session

> **Key idea:** put repeated **steps** in a command, and reuse a **signed-in** state with `cy.session`.

```typescript
// cypress/support/commands.ts
Cypress.Commands.add('addDrink', (name: string) => {
  cy.contains('[data-cy=drink-card]', name).find('[data-cy=add]').click();
});

declare global {
  namespace Cypress {
    interface Chainable {
      addDrink(name: string): Chainable<void>;
    }
  }
}

export {};
```

Tests can then write `cy.addDrink('Mocha')`. The `declare global` block tells TypeScript about the
command, and `export {}` marks the file as an external module so `declare global` compiles cleanly
without a `TS2669` error.

Signing in through the form in every test is slow. `cy.session` runs a setup function once, saves the
cookies, `localStorage` and `sessionStorage` it produced, and restores them in later tests that use the
same name—usually inside `beforeEach`:

```typescript
// cypress/e2e/account.cy.ts
beforeEach(() => {
  cy.session('customer', () => {
    cy.visit('/sign-in');
    cy.get('[data-cy=email]').type('ada@example.com');
    cy.get('[data-cy=password]').type('test-password');
    cy.get('[data-cy=submit]').click();
    cy.url().should('include', '/account');
  });
  cy.visit('/account');
});
```

Cypress resets the browser page to `about:blank` after `cy.session()` finishes, so always call
`cy.visit()` afterward to open the page you want to test.

## Flaky tests

A **flaky** test sometimes passes and sometimes fails without any code change.

| Cause | Fix |
|---|---|
| fixed `cy.wait(ms)` | wait for an element or an aliased request |
| tests depend on each other's data | each test sets up its own state, for example with `cy.intercept` |
| selectors on classes or text that changes | `data-cy` attributes |
| a real server with changing data | stub the responses the test checks |

## Common mistakes

- **"Timed out retrying after 4000ms".** The element never appeared, or the selector is wrong. Check
  the `data-cy` value, and whether the data loaded.
- **The test passes alone but fails in the suite.** It relies on state from an earlier test. Make each
  test independent.
- **Every test signs in through the form.** Use `cy.session`.

## Recap

- Cypress runs the real app in a browser: `cy.visit`, `cy.get`, `click` and `should`.
- Select with `data-cy` attributes; `should` retries for up to 4 seconds instead of fixed waits.
- `cy.intercept` stubs API responses; `cy.wait('@alias')` waits for a request.
- Custom commands share steps; `cy.session` reuses a signed-in state.

**You have finished testing.** Next, chapter 21 organises a growing app.
