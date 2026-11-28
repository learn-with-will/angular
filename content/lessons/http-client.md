---
slug: http-client
title: "HttpClient"
topic: http
kind: task
summary: "Read and send data to a server with HttpClient: GET and POST, query parameters, typed responses, and why nothing happens until you subscribe."
goal: "Write a data service that gets and posts café data with HttpClient, and explain why requests are cold."
requires: [custom-form-controls]
aliases: [http-client-setup, http-verbs, http-params-headers, http-cold-requests, data-service]
api: ["HttpClient", "HttpParams"]
tags: [http, services]
related: [http-errors, http-resource]
---
## Why you need it

> **Key idea:** real data lives on a **server**; `HttpClient` is how the app talks to it.

So far the drinks were an array written in the code. A real café changes its menu without
re-deploying the app, and orders must reach the kitchen. Both live on a server, reached through web
requests. Angular's `HttpClient` sends them and gives you the answers.

> **HTTP request:** a message the browser sends to a server: a **method** such as `GET` (read) or `POST`
> (create), an address, and sometimes a body. The server sends back a response with a status code
> and data, usually as JSON.

## Setup

> **Key idea:** in Angular 22, `HttpClient` is **ready to inject**; no setup is required.

`HttpClient` is provided in the root by default, and it uses the browser's `fetch` API, so
`inject(HttpClient)` works out of the box with no extra configuration. You add `provideHttpClient(...)`
to `app.config.ts` only to switch on features, such as interceptors (lesson 14.3). Older guides call
`provideHttpClient()` or `provideHttpClient(withFetch())` everywhere; `withFetch()` is deprecated now
that `fetch` is the default.

## Try it

**Step 1. A data service.** One service per kind of data keeps the addresses in one place:

```typescript
// src/app/drinks-api.ts
import { Service, inject } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Drink } from './drink';

@Service()
export class DrinksApi {
  private readonly http = inject(HttpClient);

  list(sort?: string) {
    const params = sort ? new HttpParams().set('sort', sort) : undefined;
    return this.http.get<Drink[]>('/api/drinks', { params });          // ①
  }

  one(id: number) {
    return this.http.get<Drink>(`/api/drinks/${id}`);
  }

  order(drinkId: number, customer: string) {
    return this.http.post<{ id: number }>('/api/orders', { drinkId, customer });   // ②
  }
}
```

① `get<Drink[]>` says what the answer will contain. `HttpParams` builds `?sort=price` — note that
`HttpParams` is **immutable**, so `params.set(...)` returns a new instance rather than modifying it in
place (for simple queries you can also pass a plain object: `{ params: { sort } }`). Custom headers work
the same way with `HttpHeaders` (or `{ headers: { ... } }`).
② `post(address, body)` sends the body as JSON.

**Step 2. Use it.**

```typescript
// src/app/menu-page/menu-page.ts (inside the class)
private readonly api = inject(DrinksApi);
protected readonly drinks = signal<Drink[]>([]);

load(): void {
  this.api.list().subscribe((list) => this.drinks.set(list));          // ③
}
```

③ `subscribe(fn)` sends the request; `fn` runs with the data when the answer arrives. Trigger it from
the template with `<button (click)="load()">Load</button>` and display `drinks()` with `@for`.

The addresses start with `/api`, on the same address as the app; lesson 14.2 shows how the dev server
forwards them to the café's API server during development.

**Result:** **Load** fills the menu with *Espresso, Cappuccino, Latte, Mocha* from the server. Ordering a
latte for Mai answers `{ "id": 100, "drinkId": 3, "customer": "Mai" }`.

| Method | `HttpClient` call | Use |
|---|---|---|
| `GET` | `http.get<T>(url, { params })` | read |
| `POST` | `http.post<T>(url, body)` | create |
| `PUT` / `PATCH` | `http.put<T>(url, body)`, `http.patch<T>(url, body)` | replace / change |
| `DELETE` | `http.delete<T>(url)` | remove |

## Requests are cold

> **Key idea:** a request is **sent when you subscribe**, and **again** for every subscription.

`http.get()` does not send anything. It returns an **Observable**: a description of work that starts
when someone subscribes. Chapter 15 explains Observables fully.

> **You might think:** calling `this.api.list()` loads the menu.
>
> **Actually:** without `subscribe`, no request leaves the browser. Subscribing twice to the same
> `list()` Observable sends **two** separate `GET /api/drinks` requests to the server.

The type in `get<Drink[]>` is a promise **you** make about the data; TypeScript does not check what the
server really sends (lesson 2.1). Treat server data with care, and handle failures (lesson 14.2).

## Common mistakes

- **The page stays empty, and the browser's Network tab shows no request.** Nothing subscribed. Add
  `.subscribe(...)`, or use `httpResource` (lesson 14.5).
- **The same request is sent twice.** Two subscriptions, for example two `subscribe` calls or a
  template that subscribes twice. Subscribe once and keep the result in a signal.
- **`404 Not Found` for an address that works in the browser's address bar.** The address in the code
  differs, often a missing or extra `/api`. Copy it from the Network tab.

## Recap

- `HttpClient` is injectable without setup in Angular 22 and uses `fetch`.
- Keep requests in a data service: `get`, `post`, `put`, `patch`, `delete`, with `HttpParams` for queries.
- A request is cold: it is sent on `subscribe`, once per subscription.
- `get<T>` types the answer for TypeScript only; the server is not checked.

**You can now load and send data.** Next, lesson 14.2 handles what happens when a request fails.
