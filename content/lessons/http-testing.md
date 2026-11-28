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

let http: HttpTestingController;

beforeEach(() => {
  TestBed.configureTestingModule({
    providers: [provideHttpClient(), provideHttpClientTesting()],     // ①
  });
  http = TestBed.inject(HttpTestingController);                       // ②
});
afterEach(() => http.verify());                                       // ③

it('loads the drinks', async () => {
  const fixture = TestBed.createComponent(Menu);
  const req = http.expectOne('/api/drinks');                          // ④
  expect(req.request.method).toBe('GET');
  req.flush([{ id: 1, name: 'Latte', price: 4 }, { id: 2, name: 'Mocha', price: 5 }]);   // ⑤

  await fixture.whenStable();
  expect(fixture.nativeElement.querySelector('.count')?.textContent?.trim()).toBe('2 drinks');
});
```

① `provideHttpClient()` sets up `HttpClient` and its pipeline (including any interceptors passed via `provideHttpClient(withInterceptors([...]))`), and listing `provideHttpClientTesting()` after it swaps only the final HTTP backend for the testing controller.
② The controller lets the test inspect and answer requests.
③ `verify` in `afterEach` runs after every test and fails if any request is left unanswered.
④ `expectOne` finds exactly one request to this URL and fails otherwise. You can also check `req.request.body` and `req.request.headers` on the returned request.
⑤ `flush` answers it with this body, as a 200 response.

Calling `http.expectOne()` immediately after `TestBed.createComponent(Menu)` assumes `Menu` fires the
request during construction. If the component triggers the request in `ngOnInit()`, a template `async`
pipe, or `httpResource()`, call `fixture.detectChanges()` first (or `TestBed.tick()` for
`httpResource()`) so the request is sent before you assert on it.

**Result:** the test passes: the component receives two drinks and shows *2 drinks*, without using the
network.

## Errors

> **Key idea:** `flush` can return any **status**, so error handling is easy to test.

```typescript
// src/app/menu/drink-api.spec.ts (inside a test)
let status = -1;
TestBed.inject(DrinkApi).list().subscribe({ error: (e) => (status = e.status) });

http.expectOne('/api/drinks').flush('boom', { status: 500, statusText: 'Server Error' });

expect(status).toBe(500);
```

**Result:** the error callback receives status 500, just as with a failing server. To simulate a
low-level network failure (where no HTTP response arrives), call `req.error(new ProgressEvent('error'))`
instead of `flush`.

## Matching requests

> **Key idea:** a URL string must match **exactly**, query parameters included.

When your code requests `/api/drinks?q=lat`, calling `expectOne('/api/drinks')` fails with:

> Expected one matching request for criteria "Match URL: /api/drinks", found none. Requests received
> are: GET /api/drinks?q=lat.

Use a predicate function to match by parts of the request:

```typescript
// Inside a test (when the call passed { params: { q: 'lat' } } or HttpParams)
const req = http.expectOne((r) => r.url === '/api/drinks' && r.params.get('q') === 'lat');
req.flush([]);
```

Watch out for how query parameters were supplied: `r.params.get('q')` only matches parameters passed via
`{ params }` or `HttpParams`. If `?q=lat` was appended directly to the URL string, match
`r.urlWithParams` or call `http.expectOne('/api/drinks?q=lat')`.

| Method | Use |
|---|---|
| `expectOne(url or function)` | exactly one matching request; returns it |
| `expectNone(url or function)` | no matching request was made |
| `match(function)` | all matching requests, as an array |
| `verify()` | no unanswered requests remain |

If a request is left open, `verify()` fails with *Expected no open requests, found 1: GET
/api/drinks*. Calling it in `afterEach` catches unexpected requests across the whole suite.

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
