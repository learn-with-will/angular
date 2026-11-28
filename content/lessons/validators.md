---
slug: validators
title: "Validators"
topic: forms
kind: task
summary: "Check reactive forms with built-in, custom, cross-field and asynchronous validators, show their errors, and choose when they run."
goal: "Write a custom validator, a validator that compares two fields, and an async validator, and show each error to the user."
requires: [reactive-forms]
aliases: [reactive-validation-errors, custom-validator, cross-field-validator, async-validator, pitfall-async-validator-pending, update-on]
api: ["ValidatorFn", "AsyncValidatorFn", "updateOn"]
tags: [forms, validation, reactive-forms]
related: [form-validation, reactive-forms]
---
## Why you need it

> **Key idea:** a validator is **a function** that looks at a value and returns errors, or `null`.

The order form has rules that no built-in validator knows: the café sells no decaf, the pickup time
must not be before the order time, and a customer name must not already be taken for today's
orders, which only the server knows. Each rule is a small function you write once.

## Built-in validators

```typescript
// src/app/order-form/order-form.ts (inside group({...}))
customer: ['', Validators.required],
quantity: [1, [Validators.min(1), Validators.max(10)]],
```

| Validator | Error key when it fails |
|---|---|
| `Validators.required` | `required` |
| `Validators.min(1)`, `Validators.max(10)` | `min`, `max` |
| `Validators.minLength(2)`, `Validators.maxLength(40)` | `minlength`, `maxlength` |
| `Validators.email` | `email` |
| `Validators.pattern(/^[A-Z]/)` | `pattern` |

Show an error from the template with `hasError`:

```html
<!-- src/app/order-form/order-form.html -->
@let qty = order.controls.quantity;
@if (qty.touched && qty.hasError('max')) {
  <p>At most 10 drinks per order.</p>
}
```

`@let` gives a template expression a short name inside the template.

## Try it

A custom validator for the café's *no decaf* rule:

```typescript
// src/app/validators.ts
import { AbstractControl, AsyncValidatorFn, ValidationErrors, ValidatorFn } from '@angular/forms';

export function noDecaf(): ValidatorFn {                          // ①
  return (control: AbstractControl): ValidationErrors | null =>
    /decaf/i.test(control.value ?? '') ? { noDecaf: true } : null;  // ②
}
```

① A function that **returns** the validator, so it can take settings later, like `Validators.min(1)`.
② Return an object with an error key when the rule fails, and `null` when the value is fine.

Use it like a built-in one: `drink: ['Latte', [Validators.required, noDecaf()]]`.

**Result:** typing *Decaf latte* makes `order.controls.drink.errors` equal `{ noDecaf: true }` and the
form invalid; `@if (drink.hasError('noDecaf'))` can say *Sorry, we only serve caffeinated coffee.*

## Cross-field validators

> **Key idea:** a rule about **two fields** belongs on the **group** that contains both.

```typescript
// src/app/validators.ts
export const pickupAfterOrder: ValidatorFn = (group: AbstractControl): ValidationErrors | null => {
  const ordered = group.get('ordered')?.value as string;
  const pickup = group.get('pickup')?.value as string;
  return ordered && pickup && pickup < ordered ? { pickupTooEarly: true } : null;
};
```

```typescript
// src/app/order-form/order-form.ts (the times group)
times: this.fb.group({ ordered: ['09:00'], pickup: ['09:15'] }, { validators: pickupAfterOrder }),
```

**Result:** a pickup of *08:30* puts `{ pickupTooEarly: true }` on `times.errors`, not on either field.
The text times compare correctly as long as both use the same `HH:mm` format. Display the group error in
the template:

```html
<!-- src/app/order-form/order-form.html -->
@if (order.controls.times.touched && order.controls.times.hasError('pickupTooEarly')) {
  <p>Pickup must be after the order time.</p>
}
```

## Async validators

> **Key idea:** while an async validator waits, the control is **PENDING**, neither valid nor invalid.

```typescript
// src/app/validators.ts
export const nameFree: AsyncValidatorFn = (control) =>
  new Promise((resolve) =>
    setTimeout(() => resolve(control.value === 'Mai' ? { taken: true } : null), 300),
  );
```

This example pretends to ask a server and answers after 300 ms. In chapter 14 you can replace the timer
with an `HttpClient` request returning an `Observable`. `AsyncValidatorFn` accepts either a `Promise` or
an `Observable` — an `Observable` is preferred for real requests because Angular automatically
unsubscribes and cancels the previous check if the value changes again (unlike a `Promise`). Async
validators also run only after all synchronous validators on the control pass. Register them separately:

```typescript
// src/app/order-form/order-form.ts (inside group({...}))
customer: ['', { validators: [Validators.required], asyncValidators: [nameFree], updateOn: 'blur' }],
```

Show the pending state and async error in the template:

```html
<!-- src/app/order-form/order-form.html -->
@let customer = order.controls.customer;
@if (customer.pending) { <p>Checking name…</p> }
@if (customer.hasError('taken')) { <p>That name is already taken today.</p> }
```

**Result:** after typing *Mai* and leaving the field, `order.status` is `PENDING` for a moment, then
`INVALID`. With *Lan*, it becomes `VALID`.

> **You might think:** `[disabled]="order.invalid"` blocks sending until all checks are done.
>
> **Actually:** a `PENDING` form is **not** invalid, so the button is enabled while the server is
> still answering. Use `[disabled]="!order.valid"`, which is `true` for both `INVALID` and `PENDING`
> (disabling the button).

## When validators run

> **Key idea:** `updateOn` chooses **when** a control updates: on each key, on leaving, or on submit.

By default a control updates and validates on every keystroke. `updateOn: 'blur'` waits until the
user leaves the field, so the control's value stays empty while *Lan* is typed and updates to *Lan*
only after the field loses focus. That saves server calls for async validators. `updateOn: 'submit'`
waits for the form to be submitted.

## Common mistakes

- **The order can be sent while the name check is still running.** The button uses `order.invalid`,
  which is false while `PENDING`. Use `!order.valid`.
- **A cross-field error never shows next to a field.** It lives on the group: read `times.errors` or
  `times.hasError('pickupTooEarly')`, not the field's errors.
- **`Validators.min(1)` lets an empty quantity through.** `min` ignores empty values; add
  `Validators.required` too.

## Recap

- A validator returns an error object or `null`; `hasError('key')` reads it in the template.
- Write validator factories such as `noDecaf()`; put two-field rules on the group.
- Async validators make a control `PENDING`; disable sending with `!form.valid`.
- `updateOn: 'blur'` or `'submit'` controls when values update and validators run.

**Your forms now enforce the café's rules.** Next, lesson 13.5 lets customers add and remove fields.
