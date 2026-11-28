---
slug: interceptor-recipes
title: "Interceptor recipes: auth, retry, loading"
topic: http
kind: concept
summary: "Three interceptors most apps need: a token only for your own API, a safe retry for server errors, and a loading indicator."
goal: "Build an auth interceptor that cannot leak the token, a retry interceptor for failing GET requests, and a loading counter."
requires: [interceptors]
aliases: [loading-error-interceptors, retry-interceptor, pitfall-token-leak]
api: ["retry", "finalize"]
tags: [http, interceptors, patterns]
related: [interceptors, http-errors]
---
## Why you need it

> **Key idea:** three small interceptors remove a lot of **repeated** code and some **real risks**.

The café app now calls its own API and two outside services: a map for the shop's location and a
weather service for the terrace. The staff token must reach only the café's API. The menu server is
sometimes busy for a second and answers `503`. And customers should see a spinner while anything loads.

## Auth: only your own API

> **Key idea:** add the token by **allow-list**, never to every request.

```typescript
// src/app/auth.interceptor.ts
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const isOurApi = req.url.startsWith('/api/');                 // ①
  if (!isOurApi || req.context.get(SKIP_AUTH)) {
    return next(req);
  }
  const token = inject(Session).token();
  if (!token) {
    return next(req);
  }
  return next(req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }));
};
```

① Only addresses of your own API get the token.

> **You might think:** adding the token to every request is simpler and harmless.
>
> **Actually:** the token then travels to the map and weather services too. Anyone who runs or watches
> those services could act as your staff. A token belongs to one server.

With this allow-list, `/api/echo-headers` receives `Bearer staff-123`, while requests to external
origins receive no token.

## Retry: only what can succeed next time

> **Key idea:** retry **reading** requests after **server** errors, a **few** times, with a **pause**.

```typescript
// src/app/retry.interceptor.ts
import { HttpErrorResponse, HttpInterceptorFn } from '@angular/common/http';
import { retry, timer } from 'rxjs';

export const retryInterceptor: HttpInterceptorFn = (req, next) => {
  if (req.method !== 'GET') {
    return next(req);                                       // ①
  }
  return next(req).pipe(
    retry({
      count: 2,                                             // ②
      delay: (error: unknown, attempt) => {
        if (!(error instanceof HttpErrorResponse) || (error.status !== 0 && error.status < 500)) {
          throw error;                                      // ③
        }
        return timer(200 * attempt);                        // ④
      },
    }),
  );
};
```

① Never retry a `POST` blindly: the first order may have reached the kitchen even though the answer
failed, and a retry would order twice.
② At most two more attempts.
③ A `404` will be a `404` again (and non-HTTP errors should not be retried); give up at once. Status
`0` (no answer, lesson 14.2) and 5xx may work on the next try.
④ `timer(ms)` (from `rxjs`) waits `ms` milliseconds before emitting once, so retries pause 200 ms, then
400 ms, giving a busy server time to recover.

**Result:** against an endpoint that answers `503` twice and then `200`, the interceptor pauses 200 ms
and 400 ms between attempts, and the request succeeds on the third try.

Place it at the **end** of the list so interceptors listed before it (such as logging or loading) see
one logical request and one response while the retries happen behind them.

## Loading: a counter, not a flag

> **Key idea:** count requests in flight; the app is busy while the count is above zero.

```typescript
// src/app/loading.ts and loading.interceptor.ts
@Service()
export class Loading {
  private readonly active = signal(0);
  readonly busy = computed(() => this.active() > 0);
  start(): void { this.active.update((n) => n + 1); }
  stop(): void { this.active.update((n) => n - 1); }
}

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const loading = inject(Loading);
  loading.start();
  return next(req).pipe(finalize(() => loading.stop()));     // ①
};
```

① `finalize` runs on success, on error and on cancellation, so the counter always goes back down.

**Result:** during a 600 ms request, `loading.busy()` was `true`; afterwards, `false`. A spinner in the
header, `@if (loading.busy()) { … }`, now covers every request in the app.

A single `true`/`false` flag would switch off when the **first** of two parallel requests ended, while
the second was still loading. A counter does not.

## The order

```typescript
// src/app/app.config.ts (inside providers)
provideHttpClient(withInterceptors([authInterceptor, loadingInterceptor, retryInterceptor])),
```

| Position | Interceptor | Why there |
|---|---|---|
| first | auth | every attempt, including retries, carries the token |
| middle | loading | counts one request, however many retries it needs |
| last | retry | repeats only the network call, not the work of the others |

## Common mistakes

- **The token shows up in requests to outside services.** The auth interceptor adds it everywhere.
  Check the address against your API first.
- **An order was placed twice after a network error.** The retry covers `POST`. Retry only `GET`, or
  make the server ignore duplicate orders.
- **The spinner never stops after an error.** `stop()` runs only in a success callback instead of
  `finalize`. Always put `stop()` in `finalize`.

## Recap

- Auth: add the token only to your own API's addresses, with an opt-out through `HttpContext`.
- Retry: only `GET`, only 5xx and network errors, a small count, a growing pause; put it last.
- Loading: a counter in a signal service, decreased in `finalize`.
- Interceptor order decides what each one sees.

**Your HTTP layer is now production-shaped.** Next, lesson 14.5 reads data as signals with `httpResource`.
