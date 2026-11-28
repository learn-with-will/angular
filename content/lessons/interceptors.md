---
slug: interceptors
title: "Interceptors"
topic: http
kind: task
summary: "Run code for every HTTP request and response in one place with functional interceptors, understand their order, and pass per-request options with HttpContext."
goal: "Write and register a functional interceptor, predict the order interceptors run in, and switch one off for a single request with HttpContext."
requires: [http-errors]
aliases: [functional-interceptor, interceptor-pipeline, interceptor-order, http-context]
api: ["HttpInterceptorFn", "withInterceptors()", "HttpContextToken"]
tags: [http, interceptors]
related: [interceptor-recipes]
---
## Why you need it

> **Key idea:** an interceptor is code that **every request passes through**, written once.

Staff requests must carry a sign-in token. Every request should be logged during development. A
spinner should show while anything is loading. Adding that code to each of thirty calls would be
tedious and easy to forget. Interceptors sit between your code and the network and handle it for all
requests.

> **Interceptor:** a function that receives each outgoing request, may change it, passes it on, and
> may react to the response coming back.

## Try it

**Step 1. Write an interceptor.**

```typescript
// src/app/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';
import { inject } from '@angular/core';
import { Session } from './session';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  if (!req.url.startsWith('/api/')) {
    return next(req);                                                              // ①
  }
  const token = inject(Session).token();
  if (!token) {
    return next(req);
  }
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));    // ②
};
```

① `next(req)` passes the request on, to the next interceptor or to the network.
② Requests cannot be changed in place; `clone` makes a copy with the extra header.

**Step 2. Register it.** This is where `provideHttpClient` is needed:

```typescript
// src/app/app.config.ts (inside providers)
provideHttpClient(withInterceptors([authInterceptor])),
```

**Result:** an endpoint that echoes the request's `Authorization` header answers `Bearer staff-123`.
Requests to other origins — or when no token is present — are left untouched.

## The pipeline

> **Key idea:** requests go through interceptors **in list order**; responses come back in **reverse**.

With two interceptors registered as `[logInterceptor, authInterceptor]`, where each logs on the way out
and on the way back, a request produces:

```text
A: request GET /api/drinks       ← logInterceptor
B: request /api/drinks           ← authInterceptor
B: response /api/drinks          ← back through authInterceptor
A: response /api/drinks          ← back through logInterceptor
```

```sequence
@steps
actor code: Your code | http.get()
actor log: logInterceptor | first in the list @blue
actor auth: authInterceptor | second @primary
code -> log: request
= The request enters the first interceptor in the list.
log -> auth: next(req)
= Each interceptor passes it on with next(); the last one sends it to the network.
auth --> log: response
= The response comes back through the same interceptors, in reverse order.
log --> code: response
= Finally your subscribe receives it.
```

Order is a design decision: an interceptor sees only what earlier ones did to the request. Put the one
that adds the token before one that logs headers, and the log shows the token.

## Reacting to responses

`next(req)` returns an Observable of the response. `.pipe(...)` chains RxJS operators onto that stream
so you can react to it as it finishes (chapter 15 covers operators in full). Here is `logInterceptor`,
which you can register ahead of `authInterceptor` via
`withInterceptors([logInterceptor, authInterceptor])`:

```typescript
// src/app/log.interceptor.ts
export const logInterceptor: HttpInterceptorFn = (req, next) => {
  const started = Date.now();
  return next(req).pipe(
    finalize(() => console.log(req.method, req.url, `${Date.now() - started} ms`)),
  );
};
```

`finalize` runs when the request ends, whether it succeeded or failed. Import it from `rxjs`.

## Per-request options: HttpContext

> **Key idea:** `HttpContext` carries **flags** from a call to the interceptors.

A public request, such as the café's opening hours, should not get the token. Import `HttpContext` and
`HttpContextToken` from `@angular/common/http`, create a token for the flag, and read it in the
interceptor:

```typescript
// src/app/auth.interceptor.ts (additions)
export const SKIP_AUTH = new HttpContextToken<boolean>(() => false);   // default: false

// inside authInterceptor, before adding the header:
if (req.context.get(SKIP_AUTH)) {
  return next(req);
}
```

```typescript
// the call that skips it
this.http.get('/api/hours', { context: new HttpContext().set(SKIP_AUTH, true) });
```

**Result:** with the flag set, the echo endpoint answered `null` for `Authorization`.

> **You might think:** an interceptor can use a field of the component that made the request.
>
> **Actually:** interceptors know only the request. Information travels through the request itself:
> its headers, its URL, or its `HttpContext`.

## Common mistakes

- **The interceptor never runs.** It is not listed in `withInterceptors([...])`, or `provideHttpClient`
  is missing from `app.config.ts`.
- **`TS2540: Cannot assign to 'headers' because it is a read-only property`.** The code tried to change
  `req` directly. Use `req.clone({ setHeaders: { … } })` and pass the clone to `next`.
- **A request hangs forever.** The interceptor returned something other than `next(...)`'s Observable.
  Every path must end in `return next(…)` or in an Observable that answers.

## Recap

- A functional interceptor `(req, next) => next(req)` sees every request and its response.
- Register interceptors with `provideHttpClient(withInterceptors([...]))`.
- Requests pass through in list order; responses return in reverse.
- Change requests with `clone`; pass per-request flags with `HttpContext`.

**You can now add behaviour to all requests at once.** Next, lesson 14.4 builds the interceptors most
apps need.
