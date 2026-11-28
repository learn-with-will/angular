---
slug: dependency-injection
title: "Dependency injection and inject()"
topic: dependency-injection
kind: concept
summary: "What dependency injection is, how inject() asks Angular for an object, and where inject() may be called."
goal: "Explain dependency injection, use inject() in the right places, and recognise the errors when it is used in the wrong place."
requires: [services]
aliases: [inject-function, injection-context]
api: ["inject()"]
tags: [dependency-injection, inject]
related: [services, injector-hierarchy]
---
## Why you need it

> **Key idea:** a class **asks** for what it needs; it does **not create** it.

The menu needs the cart service. It could create one with `new Cart()`, but then the menu and the
badge would each have their own cart, and you could never give the menu a test cart. Lesson 11.1
used `inject(Cart)` instead. This lesson explains the idea behind that one line, because the same
idea runs through all of Angular: services, `DestroyRef`, `TemplateRef`, the router and HTTP all reach
your code this way.

> **Dependency:** something a class needs in order to work, such as the cart service for the menu.

> **Dependency injection (DI):** a design in which a class does not create its dependencies, but
> receives them from outside. In Angular, that outside is the **injector**.

## How inject() works

> **Key idea:** `inject(X)` means "Angular, give me **the** `X`".

```sequence
@steps
actor menu: Menu | the component
actor inj: Injector | Angular's DI @primary
actor cart: Cart | the service @blue
menu -> inj: inject(Cart)
= While creating the menu, Angular runs the field initializer `inject(Cart)`.
note inj: Looks up Cart | provided by @Service() @amber
= The injector looks for a provider of `Cart`: a rule that says how to get one.
inj -> cart: Creates it, the first time
= Nobody has asked for a cart yet, so the injector creates one and keeps it.
inj --> menu: Returns the same cart every time
= The menu gets that object. The next component that asks gets the very same one.
```

> **Injector:** the part of Angular that creates objects and hands them out to whoever asks.

> **Provider:** a rule that tells an injector how to get an object for a request. `@Service()`
> registers one for you.

> **You might think:** DI is about saving a `new` keyword.
>
> **Actually:** it is about **who decides**. The menu decides *what* it needs; the app decides *which*
> object it gets. Lesson 11.4 swaps a real payment service for a fake one without touching the code
> that uses it.

## Where inject() may be called

> **Key idea:** call `inject()` while Angular is **creating** the object, not later.

Angular can only answer `inject()` while it is creating something. That moment is called the
**injection context**.

| Place | Allowed? |
|---|---|
| a field initializer: `private readonly cart = inject(Cart);` | yes |
| the constructor | yes |
| a factory function (`useFactory`, route guards, resolvers) | yes |
| a function called with `runInInjectionContext()` | yes |
| a method, such as a click handler | no |
| a `setTimeout` callback | no |

A click handler that calls `inject(Cart)` fails at the moment of the click:

```text
NG0203: The `_Cart` token injection failed. `inject()` function must be called from an injection
context such as a constructor, a factory function, a field initializer, or a function used with
`runInInjectionContext`.
```

The fix is always the same: inject in a field, and use the field later.

```typescript
// Before: inject() inside a method
add(drink: Drink): void {
  inject(Cart).add(drink);
}

// After: inject once, in a field
private readonly cart = inject(Cart);

add(drink: Drink): void {
  this.cart.add(drink);
}
```

The same rule explains `NG0203` for `effect()` in lesson 6.4: `effect()` and `DestroyRef` use the
injection context too. If a dependency might not have a provider, `inject(Token, { optional: true })`
returns `null` instead of throwing an error (lesson 11.3 covers all of `inject()`'s options).

## Constructor parameters

> **Key idea:** you will also see dependencies listed as **constructor parameters**.

Older code, and many tutorials, write:

```typescript
// src/app/cart-badge/cart-badge.ts (the older form)
export class CartBadge {
  constructor(protected readonly cart: Cart) {}
}
```

Angular reads the parameter's type and injects a `Cart`. This still works in components and in
classes with `@Injectable`. Classes with `@Service()` do not allow it: the build stops with
`NG2028: @Service class cannot use constructor dependency injection. Use the 'inject' function instead.`
Use `inject()` everywhere, and you never have to remember the difference.

## Common mistakes

- **`NG0203: … inject() function must be called from an injection context…`.** `inject()` ran inside a
  method or a callback. Move it to a field initializer.
- **`NG2028: @Service class cannot use constructor dependency injection.`** A service lists a
  dependency as a constructor parameter. Replace it with a field: `private readonly log = inject(Logger);`.
- **A test cannot replace the service.** The class creates it with `new`. Use `inject()`, so the
  injector, and therefore a test, decides what it gets.

## Recap

- Dependency injection: a class asks for its dependencies; the injector provides them.
- `inject(X)` returns the object the injector has for `X`, creating it the first time.
- Call `inject()` in field initializers or the constructor: the injection context.
- `@Service()` classes must use `inject()`; constructor parameters are an older form.

**You now know how a class gets what it needs.** Next, lesson 11.3 shows that there is more than one
injector, and why that matters.
