---
slug: http-resource
title: "httpResource"
topic: http
kind: task
summary: "Read data from the server as signals with httpResource: value, loading and error states, automatic reloading when a signal in the URL changes."
goal: "Load data with httpResource, show its loading, error and value states safely, and make it follow a signal."
requires: [interceptor-recipes]
aliases: []
api: ["httpResource()"]
tags: [http, signals, resource]
related: [http-client, signals]
---
## Why you need it

> **Key idea:** `httpResource` turns a **GET request** into **signals**: the data, whether it is loading, and any error.

With `HttpClient` you subscribe, copy the answer into a signal, keep a `loading` flag, store the error,
and send a new request when the drink id changes. That is the same dozen lines for every page.
`httpResource` does all of it, and it fits the signals from chapter 6.

> **Resource:** a signal-based object that loads data asynchronously and exposes its value, its status
> and its error as signals.

## Try it

```typescript
// src/app/drink-detail/drink-detail.ts
import { Component, input } from '@angular/core';
import { httpResource } from '@angular/common/http';
import { Drink } from '../drink';

@Component({ selector: 'app-drink-detail', templateUrl: './drink-detail.html' })
export class DrinkDetail {
  readonly id = input.required<string>();
  protected readonly drink = httpResource<Drink>(() => `/api/drinks/${this.id()}`);   // ①
}
```

① The function builds the address. Because it reads the `id` signal, the resource sends a new request
whenever `id` changes (like a `computed`), automatically cancelling any previous in-flight request so
an older response never overwrites a newer one. Like `inject()`, `httpResource()` must be called in an
injection context (a field initializer or constructor), or given an explicit `{ injector }` option.

```html
<!-- src/app/drink-detail/drink-detail.html -->
@if (drink.isLoading()) {
  <p>Loading…</p>
} @else if (drink.error()) {
  <p>Sorry, we could not find that drink.</p>
} @else if (drink.hasValue()) {
  <h2>{{ drink.value().name }}</h2>
  <p>Price: {{ drink.value().price }}</p>
}
```

**Result:** `/drinks/1` shows *Loading…* for a moment, then *Espresso*. A link to drink 2 shows
*Loading…* again, then *Cappuccino*. `/drinks/99` shows *Sorry, we could not find that drink.*

## The resource's signals

| Signal | Value |
|---|---|
| `value()` | the data; **throws** while the resource is in the error state |
| `hasValue()` | `true` when there is data to read; narrows `value()` from `T | undefined` to `T` |
| `isLoading()` | `true` while a request is running |
| `error()` | the error, or `undefined` |
| `status()` | `'loading'`, `'resolved'`, `'error'`, and a few more |

For an existing drink like `/api/drinks/1`, `status()` becomes `'resolved'` and `hasValue()` is `true`;
for a missing drink like `/api/drinks/99`, `status()` becomes `'error'`, `hasValue()` is `false`, and
`error()` holds the `HttpErrorResponse`.

> **You might think:** `{{ drink.value()?.name }}` is safe, because of the `?.`.
>
> **Actually:** in the error state, `value()` does not return `undefined`; it **throws**: *Resource is
> currently in an error state*. Check `hasValue()` or `error()` first, as in the template above.

## Reloading and options

`drink.reload()` sends the same request again, for a **Try again** button. A resource also runs through
your registered interceptors (such as logging and auth) like any other HTTP request.

When you need query parameters or headers, return a request object instead of a string —
`() => ({ url: '/api/drinks', params: { sort: this.sort() } })`. You can also pass an options object as
the second argument: `defaultValue` supplies a fallback before data arrives, and `parse` lets you
validate or transform the server's JSON at runtime.

## httpResource or HttpClient?

> **Key idea:** `httpResource` for **reading** data that pages show; `HttpClient` for **actions**.

| Job | Tool |
|---|---|
| show a drink, the menu, the order history | `httpResource` |
| place an order (`POST`), delete, update | `HttpClient` with `subscribe` |
| combine several requests in complex ways | `HttpClient` with RxJS (chapter 15) |

The function may also return `undefined`, which means "do not load anything yet": for example
`` () => (this.id() ? `/api/drinks/${this.id()}` : undefined) `` waits until there is an id.

## Common mistakes

- **The page breaks with *Resource is currently in an error state*.** The template reads `value()`
  while the request failed. Guard with `@if (drink.hasValue())`, and show `error()` first.
- **The resource never reloads when the id changes.** The address was built outside the function, for
  example `httpResource(() => url)` with a fixed `url` string. Read the signal inside the function.
- **An order is sent every time a page opens.** `httpResource` was used for a `POST`. Use it to read;
  send actions with `HttpClient`.

## Recap

- `httpResource<T>(() => url)` loads data and exposes `value`, `hasValue`, `isLoading`, `error`, `status`.
- Signals read in the URL function make the resource reload when they change.
- `value()` throws in the error state: check `hasValue()` or `error()` first.
- Use it for reading data; send actions with `HttpClient`.

**You have finished chapter 14.** Next, chapter 15 explains the Observables behind `HttpClient`, and
RxJS.
