---
slug: http-errors
title: "HTTP errors and CORS"
topic: http
kind: task
summary: "Read failed requests with HttpErrorResponse, understand status 0, and get past CORS in development with the dev-server proxy."
goal: "Handle a failed request and show a useful message, explain status 0 and CORS, and set up a dev-server proxy."
requires: [http-client]
aliases: [http-error-response, cors-dev-proxy]
api: ["HttpErrorResponse", "proxyConfig"]
tags: [http, errors, cors]
related: [interceptor-recipes]
---
## Why you need it

> **Key idea:** every request can **fail**; the user should see what went wrong, not an empty page.

Drink 99 does not exist. The menu server is sometimes down. And on the first day of development, every
request to the API server fails with a mysterious status `0`. Each case needs a different reaction,
and `HttpClient` tells you which one it is.

## Try it

`subscribe` takes an object with a function for success and one for failure:

```typescript
// src/app/drink-detail/drink-detail.ts (inside the class)
protected readonly error = signal('');

load(id: number): void {
  this.error.set('');
  this.api.one(id).subscribe({
    next: (drink) => this.drink.set(drink),
    error: (e: HttpErrorResponse) => {                       // ①
      this.error.set(e.status === 404 ? 'We do not have that drink.' : 'Something went wrong.');
    },
  });
}
```

① Failed requests arrive as an `HttpErrorResponse`. Import it from `@angular/common/http`.

**Result:** for drink 99, the server answers `404`, and the page says *We do not have that drink.*

> **HttpErrorResponse:** the object `HttpClient` gives you when a request fails: the status code, the
> server's error body, and a message.

## Reading the error

Typical failed requests against the café API arrive like this:

| Situation | `status` | `error` (the body) | `message` |
|---|---|---|---|
| unknown drink | `404` | `{ message: 'No such drink' }` | `Http failure response for …/api/drinks/99: 404 Not Found` |
| server down | `500` | `{ message: 'Menu server is down' }` | `… 500 Internal Server Error` |
| blocked by CORS | `0` | — | `… 0 undefined`, with `statusText` *Unknown Error* |

The status groups tell you what to do:

| Status | Meaning | Typical reaction |
|---|---|---|
| `0` | no answer reached the app: offline, or blocked | check the connection; in development, check CORS |
| `400`–`499` | the request was wrong: missing, forbidden, invalid | a clear message; maybe go to sign-in |
| `500`–`599` | the server failed | *Please try again*; maybe retry (lesson 14.4) |

## Status 0 and CORS

> **Key idea:** the browser **hides** answers from other origins unless the server allows it.

> **Origin:** the scheme, host and port of an address, such as `http://localhost:4200`.

> **CORS:** the browser's rule that a page may read answers from another origin only if that server
> says so, with an `Access-Control-Allow-Origin` header.

The app runs at `http://localhost:4200` and the API at `http://127.0.0.1:3000`: two origins. A request
from the app to the API without CORS headers fails with status `0`.

> **You might think:** status `0` means the request never reached the server.
>
> **Actually:** the request **does** reach the server and the server answers; the **browser** refuses
> to hand the answer to the app, because CORS headers are missing.

## The dev-server proxy

> **Key idea:** a proxy makes the API look like it is on the **same origin** as the app.

During development, let the Angular dev server forward requests to the API by creating
`proxy.conf.json` next to `angular.json`:

```json
{
  "/api": {
    "target": "http://127.0.0.1:3000",
    "secure": false,
    "changeOrigin": true
  }
}
```

Include `"changeOrigin": true` when the target server checks the `Host` header (common for remote or
virtual-hosted APIs). Point the dev server at this file in `angular.json`, under
`projects → cafe → architect → serve → options`: `"proxyConfig": "proxy.conf.json"`. Restart
`ng serve`. Now the app calls `/api/drinks`, the dev server forwards it to
`http://127.0.0.1:3000/api/drinks`, and the browser sees only one origin.

**Result:** the same request now succeeds, with no CORS headers on the server.

The proxy exists only in `ng serve`. In production, either serve the app and the API from one origin,
or configure CORS on the API server.

## Common mistakes

- **Every request fails with status `0` in development.** The API is on another origin without CORS.
  Add a proxy, or allow the app's origin on the server.
- **The proxy does not work.** `ng serve` was not restarted, or the request address does not start with
  the proxied path, such as `http://127.0.0.1:3000/api/…` instead of `/api/…`.
- **The page shows nothing when a request fails.** There is no `error` handler. Add one and show a
  message.

## Recap

- Failed requests arrive in the `error` handler as an `HttpErrorResponse` with `status`, `error` and `message`.
- 4xx means the request was wrong, 5xx that the server failed, 0 that no answer reached the app.
- Status 0 in development usually means CORS: the browser hid the server's answer.
- A dev-server proxy (`proxy.conf.json` and `proxyConfig`) makes `/api` same-origin during development.

**You can now deal with failures.** Next, lesson 14.3 adds code that runs for every request.
