---
slug: http-testing
title: "HTTP testing"
topic: testing
kind: task
summary: "Test code that uses HttpClient without a server: provideHttpClientTesting, HttpTestingController, expectOne, flush and verify."
goal: "Answer a component's request with test data, test an error response, and make sure no request was left unanswered."
requires: [component-harnesses]
aliases: [testing-http]
api: ["HttpTestingController", "expectOne()", "flush()"]
tags: [testing, http]
related: [http-client, http-errors, unit-tests]
---
## Why you need it

> **Key idea:** in tests, `HttpClient` sends requests to a **controller** you answer **by hand**.

The menu page loads drinks with `HttpClient`. In a test there is no server, and a real one would make
tests slow and fragile: it may be down, its data changes, and testing a "500" error would need a broken
server. Angular's testing backend catches every request, so the test decides what each request
returns, including errors.

## Try it

```typescript
// src/app/menu/menu.spec.ts
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';

beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()],     // ①
  });
});

it('loads the drinks', async () => {
  const http = TestBed.inject(HttpTestingController);                 // ②
  const fixture = TestBed.createComponent(Menu);

  const req = http.expectOne('/api/drinks');                          // ③
  expect(req.request.method).toBe('GET');
  req.flush([{ id: 1, name: 'Latte', price: 4 }, { id: 2, name: 'Mocha', price: 5 }]);   // ④

  await fixture.whenStable();
  expect(fixture.nativeElement.querySelector('.count').textContent).toBe('2 drinks');
  http.verify();                                                      // ⑤
});
```

① `provideHttpClientTesting()` replaces the real backend. List it after `provideHttpClient()`.
② The controller lets the test see and answer requests.
③ `expectOne` finds exactly one request to this URL, and fails otherwise.
④ `flush` answers it with this body, as a 200 response.
⑤ `verify` fails if any request is still unanswered.

**Result:** the test passed: the component received two drinks and showed *2 drinks*. No network was
used.

## Errors

> **Key idea:** `flush` can return any **status**, so error handling is easy to test.

```typescript
// src/app/menu/drink-api.spec.ts (inside a test)
let status = -1;
TestBed.inject(DrinkApi).list().subscribe({ error: (e) => (status = e.status) });

http.expectOne('/api/drinks').flush('boom', { status: 500, statusText: 'Server Error' });

expect(status).toBe(500);
```

**Result:** in a test, the error callback received status 500, exactly as with a failing server.

## Matching requests

> **Key idea:** a URL string must match **exactly**, query parameters included.

In a test, the code requested `/api/drinks?q=lat`, and `expectOne('/api/drinks')` failed:

> Expected one matching request for criteria "Match URL: /api/drinks", found none. Requests received
> are: GET /api/drinks?q=lat.

Use a function to match by parts of the request:

```typescript
// Inside a test
const req = http.expectOne((r) => r.url === '/api/drinks' && r.params.get('q') === 'lat');
req.flush([]);
```

| Method | Use |
|---|---|
| `expectOne(url or function)` | exactly one matching request; returns it |
| `expectNone(url or function)` | no matching request was made |
| `match(function)` | all matching requests, as an array |
| `verify()` | no unanswered requests remain |

When a request was left open, `verify()` failed with *Expected no open requests, found 1: GET
/api/drinks*. Calling it at the end of each test, or in `afterEach`, catches requests you did not expect.

> **You might think:** `flush` sends the data at once to every subscriber.
>
> **Actually:** it answers one request. If the component asks twice, there are two requests to answer,
> and `expectOne` fails because it found two.

## Common mistakes

- **"found none" although the request was made.** The URL has query parameters. Match with a function.
- **"found 2 requests".** The code subscribes twice to one request (lesson 15.4). Fix the code, or
  `match` both.
- **The component never shows the data.** The test flushed but did not wait. Add
  `await fixture.whenStable()`.
- **NG0201: No provider found for `HttpTestingController`.** `provideHttpClientTesting()` is missing.

## Recap

- `provideHttpClient()` plus `provideHttpClientTesting()` send requests to `HttpTestingController`.
- `expectOne` finds a request; `flush(body)` answers it; `flush(body, { status })` fakes errors.
- URL strings match exactly, including query parameters; use a function for more control.
- `verify()` fails when a request was left unanswered.

**You can now test HTTP code.** Next, lesson 20.5 tests the whole app in a browser with Cypress.
