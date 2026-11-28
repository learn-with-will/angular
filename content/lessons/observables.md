---
slug: observables
title: "Observables"
topic: rxjs
kind: concept
summary: "What an Observable is, how subscribe works, how it differs from a Promise, and the functions that create Observables."
goal: "Explain what an Observable is, subscribe to one with next, error and complete, and create Observables with of, from, interval and fromEvent."
requires: [http-resource]
aliases: [what-is-observable, observable-vs-promise, creation-functions]
api: ["Observable", "subscribe()"]
tags: [rxjs, observables]
related: [operators, http-client]
---
## Why you need it

> **Key idea:** an Observable is a **stream of values over time** that starts when someone **subscribes**.

`http.get()` returned an Observable in chapter 14, and you subscribed to it. Many things in an app are
streams: keystrokes in a search field, a timer, messages from a server, router events. Angular uses
**RxJS**, a library for working with such streams, and its central type is the Observable.

> **RxJS:** a JavaScript library for streams of values. Angular installs it with every project.

> **Observable:** an object that can send zero or more values over time, and then may finish or fail.
> Nothing happens until something subscribes to it.

## Try it

```typescript
// src/app/app.ts (an experiment in the constructor; delete it afterwards)
const drinks$ = new Observable<string>((subscriber) => {     // ①
  console.log('producer starts');
  subscriber.next('Espresso');                               // ②
  subscriber.next('Latte');
  subscriber.complete();                                     // ③
});
console.log('created');
drinks$.subscribe({                                          // ④
  next: (drink) => console.log('next', drink),
  complete: () => console.log('complete'),
});
```

① The function inside describes how values are produced. A `$` at the end of a name is a common sign
for "this is an Observable". Import `Observable` from `rxjs`.
② `next` sends a value.
③ `complete` says "no more values".
④ `subscribe` starts it and says what to do with each kind of message.

**Result:** the console shows *created*, then *producer starts*, *next Espresso*, *next Latte*,
*complete*. The producer ran only when `subscribe` was called.

## The three messages

| Message | Meaning | How often |
|---|---|---|
| `next(value)` | a new value | zero or more times |
| `error(err)` | something failed; the stream ends | at most once |
| `complete()` | no more values; the stream ends | at most once |

A request from `HttpClient` sends one `next` (the response) and then `complete`, or one `error`. A
timer or a stream of clicks may send values forever and never complete.

## Observable or Promise?

> **Key idea:** a Promise **starts at once** and gives **one** value; an Observable **waits** and can give **many**.

> **You might think:** an Observable is just a Promise with a different name.
>
> **Actually:** a Promise's body runs the moment it is created, while an Observable's producer waits
> for `subscribe`. And a Promise resolves once, while an Observable can send values for as long as it
> lives.

| | Promise | Observable |
|---|---|---|
| Starts | when created | when subscribed |
| Values | exactly one | any number |
| Cancel | not built in (needs an external `AbortController`) | built-in `unsubscribe()` |
| Used in Angular for | `async`/`await` code | `HttpClient`, router events, forms' `valueChanges` |

## Creating Observables

You rarely write `new Observable`. RxJS has functions for the common sources:

| Function | Sends | Example |
|---|---|---|
| `of(a, b)` | the given values, then completes | `of(3, 4)` → 3, 4 |
| `from(array)` | each item of an array (or a Promise's result) | `from([5, 6])` → 5, 6 |
| `interval(ms)` | 0, 1, 2… every `ms` milliseconds, forever | `interval(1000)` |
| `timer(ms)` | one 0 after `ms` milliseconds | `timer(500)` |
| `fromEvent(el, 'click')` | each event on the element | clicks on a button |

All of them are imported from `rxjs`: `of(3, 4)` emits 3 and 4 then completes, and `from([5, 6])`
emits each array element in order.

Most Observables created this way — like `http.get()` in lesson 14.1 — are **cold**: each subscriber
triggers its own fresh run of the producer. A **hot** Observable shares one source across subscribers,
such as DOM clicks (`fromEvent`) or a **`Subject`** (an Observable you push values into with `next()`,
used in lesson 15.2) and **`BehaviorSubject`** (a `Subject` that keeps a current value and replays it
to new subscribers).

## Unsubscribing

`subscribe` returns a **subscription**. Calling `unsubscribe()` on it stops the stream for that
subscriber — an `interval(50)` stops ticking as soon as you unsubscribe. Streams that never complete,
such as `interval`, must be stopped when they are no longer needed; lesson 15.5 shows Angular's tools
for that.

## Common mistakes

- **Nothing happens, and no request is sent.** Nobody subscribed. Add `subscribe`, the `async` pipe or
  `toSignal` (lesson 15.6).
- **A timer keeps running after its component is gone.** The subscription to an endless stream was never
  stopped. Use `takeUntilDestroyed()` (lesson 15.5).

## Recap

- An Observable sends values over time and starts only when subscribed.
- Subscribers receive `next` values, and at most one `error` or `complete`.
- Unlike a Promise, it is lazy, can send many values and can be cancelled.
- `of`, `from`, `interval`, `timer` and `fromEvent` create Observables.

**You now know what flows through RxJS.** Next, lesson 15.2 transforms streams with operators.
