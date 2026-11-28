---
slug: injection-tokens
title: "Injection tokens and provider types"
topic: dependency-injection
kind: task
summary: "Provide values that are not classes with InjectionToken, and control what the injector returns with useValue, useFactory, useClass and useExisting."
goal: "Create an InjectionToken, provide it with useValue or useFactory, and replace a service with another class using useClass."
requires: [injector-hierarchy]
aliases: [injection-token, provider-recipes]
api: ["InjectionToken", "useClass", "useFactory"]
tags: [dependency-injection, providers, tokens]
related: [injector-hierarchy, state-services]
---
## Why you need it

> **Key idea:** a **token** is the name you ask for; a **provider** decides what you get.

The café's name, *Corner Café*, appears in the header, on receipts and in the browser tab. It is a
plain string, not a class, so `inject(CafeName)` has nothing to point at. And during development, the
café wants a fake payment service that never charges a real card, without changing the components that
pay. Both needs are solved by telling the injector, through providers, what to return for a request.

> **Injection token:** the key you pass to `inject()`. A class is a token for itself; for other
> values you create one with `new InjectionToken()`.

## Try it

**Step 1. Create a token.**

```typescript
// src/app/tokens.ts
import { InjectionToken } from '@angular/core';

export const CAFE_NAME = new InjectionToken<string>('CAFE_NAME');   // ①
```

① `<string>` is the type of value the token stands for; the text in brackets is a description that
appears in error messages.

**Step 2. Provide a value for it** in the app's providers:

```typescript
// src/app/app.config.ts (inside providers)
{ provide: CAFE_NAME, useValue: 'Corner Café' },
```

Import `CAFE_NAME` at the top of the file.

**Step 3. Inject it.**

```typescript
// src/app/header/header.ts (inside the class)
protected readonly name = inject(CAFE_NAME);
```

**Result:** `{{ name }}` shows *Corner Café*. TypeScript knows `name` is a `string`, from the token's
type.

## Provider types

> **Key idea:** four recipes cover almost everything: **value**, **factory**, **class**, **alias**.

A provider is an object: `provide` names the token, and one more key says how to get the value.

| Provider | The injector returns | Café example |
|---|---|---|
| `{ provide: T, useValue: v }` | exactly `v` | the café's name |
| `{ provide: T, useFactory: () => … }` | what the function returns, called once | choosing real or fake payment from a setting |
| `{ provide: T, useClass: C }` | a `C`, created by the injector | a fake payment service |
| `{ provide: T, useExisting: U }` | whatever the injector already has for `U` | a second name for an existing service |

```typescript
// src/app/tokens.ts
export const USE_FAKE_PAYMENT = new InjectionToken<boolean>('USE_FAKE_PAYMENT');

// src/app/app.config.ts (inside providers)
{ provide: CAFE_NAME, useValue: 'Corner Café' },
{ provide: USE_FAKE_PAYMENT, useValue: true },
{
  provide: Payment,
  useFactory: () => (inject(USE_FAKE_PAYMENT) ? new FakePayment() : new Payment()),
},
```

`useFactory` runs in an injection context, so it can call `inject()` to read other tokens or services
before deciding what to return. With these providers, a checkout component calling
`inject(Payment).pay(8)` gets *Pretended to charge $8*.

Note the difference between `useClass` and `useExisting`: `{ provide: Payment, useClass: FakePayment }`
creates a new `FakePayment` instance for `Payment`, whereas `{ provide: Payment, useExisting: FakePayment }`
aliases the existing `FakePayment` singleton so both tokens return the exact same object.

## Swapping a class

> **Key idea:** with `useClass`, the code that asks for `Payment` **does not change** at all.

```typescript
// src/app/payment.ts
import { Service } from '@angular/core';

@Service()
export class Payment {
  pay(amount: number): string {
    return `Charged $${amount} to the card`;
  }
}

@Service({ autoProvided: false })
export class FakePayment {
  pay(amount: number): string {
    return `Pretended to charge $${amount}`;
  }
}
```

The checkout component still writes `inject(Payment)`. Provide `{ provide: Payment, useClass: FakePayment }`
in `providers`, and Angular hands out `FakePayment` without changing any component — so you can use
the fake in development or tests and the real one in production.

> **You might think:** DI tokens must be classes, so settings have to be wrapped in a service.
>
> **Actually:** `InjectionToken` lets you inject any value: a string, a number, a settings object or a
> function, with full type checking.

## Where providers go

> **Key idea:** the **level** you choose decides **who** gets the value.

| Write the provider in | Who gets it |
|---|---|
| `providers` in `app.config.ts` | the whole app |
| `providers` in a component | that component and its children (lesson 11.3) |
| `providers` on a route | the pages of that route (lesson 21.3) |

A service can also bring its own recipe: `@Service({ factory: () => … })` makes the injector call the
function the first time the service is requested (and reuse that result).

## Common mistakes

- **`NG0201: No provider found for InjectionToken CAFE_NAME.`** The token has no provider on the way
  up. Add `{ provide: CAFE_NAME, useValue: … }` to the app's or a parent's `providers`.
- **The fake service is used everywhere, including in production.** The `useClass` provider sits in
  `app.config.ts` unconditionally. Keep it in tests, or choose the class from a setting.

## Recap

- `new InjectionToken<T>('NAME')` creates a typed key for values that are not classes.
- `useValue`, `useFactory`, `useClass` and `useExisting` tell the injector what to return.
- Code that injects a token never changes when you swap what is provided.
- The place of the provider (app, component, route) decides who receives the value.

**You can now inject anything, and swap it when needed.** Next, lesson 11.5 builds the app's state in a
service with signals.
