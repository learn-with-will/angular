---
slug: reactive-forms
title: "Reactive forms"
topic: forms
kind: task
summary: "Build the form's model in the class with FormBuilder, FormGroup and FormControl, connect it to the template, and read, reset and watch its values."
goal: "Create a typed reactive form with a nested group, bind it with formControlName, and use value, getRawValue, reset and valueChanges."
requires: [form-validation]
aliases: [reactive-form-model, form-builder, nested-groups, form-reset-and-raw-value, form-value-changes, pitfall-reactive-form-recreated]
api: ["FormBuilder", "FormGroup", "formControlName"]
tags: [forms, reactive-forms]
related: [validators, form-arrays]
---
## Why you need it

> **Key idea:** in a reactive form, the form's **structure lives in the class**, where code can work with it.

The café's order form has a customer name, a drink, a quantity and a pickup time made of two parts.
Some fields must be locked at times, the drink must be watched to suggest extras, and the whole form
must be reset after ordering. All of that is code. With a template-driven form, the structure lives
in the template, out of reach. A reactive form builds it in the class.

> **Reactive form:** a form whose model, a tree of `FormGroup` and `FormControl` objects, is created in
> the component class and then connected to the template.

## Try it

**Step 1. Build the model.**

```typescript
// src/app/order-form/order-form.ts
import { Component, inject } from '@angular/core';
import { FormBuilder, ReactiveFormsModule, Validators } from '@angular/forms';

@Component({
  selector: 'app-order-form',
  imports: [ReactiveFormsModule],
  templateUrl: './order-form.html',
})
export class OrderForm {
  private readonly fb = inject(FormBuilder).nonNullable;                // ①
  protected readonly order = this.fb.group({                            // ②
    customer: ['', Validators.required],                                // ③
    drink: ['Latte'],
    quantity: [1, [Validators.min(1), Validators.max(10)]],
    times: this.fb.group({ ordered: ['09:00'], pickup: ['09:15'] }),    // ④
  });

  submit(): void {
    if (this.order.invalid) return;
    console.log(this.order.getRawValue());
    this.order.reset();
  }
}
```

① `FormBuilder` is a helper service that creates form objects. `.nonNullable` makes `reset()` return
fields to their starting values instead of `null`.
② `group({...})` creates a `FormGroup`: one entry per field.
③ Each entry is `[starting value, validators]`. `Validators` holds the built-in rules.
④ A group inside a group keeps related fields together.

**Step 2. Connect the template.**

```html
<!-- src/app/order-form/order-form.html -->
<form [formGroup]="order" (ngSubmit)="submit()">
  <input formControlName="customer" />
  <input formControlName="drink" />
  <input type="number" formControlName="quantity" />
  <div formGroupName="times">
    <input formControlName="ordered" />
    <input formControlName="pickup" />
  </div>
  <button [disabled]="order.invalid">Order</button>
</form>
```

**Result:** the form opens with *Latte*, *1*, *09:00* and *09:15* filled in, and **Order** disabled until a
name is typed. After ordering, the console shows the whole value and the form returns to those
starting values.

## The form model

> **Key idea:** the template **mirrors** the tree in the class.

```tree
order | FormGroup @primary
  customer | FormControl @blue
  drink | FormControl @blue
  quantity | FormControl @blue
  times | FormGroup @primary
    ordered | FormControl @blue
    pickup | FormControl @blue
```

`[formGroup]` connects the `<form>` to `order`; `formControlName` and `formGroupName` connect each
element to the entry with that name. For a single field outside a group, bind a standalone `FormControl`
directly with `[formControl]="extraHot"` (used in lesson 13.7). Every control has the state from lesson
13.2: `order.valid`, `order.controls.customer.touched`, and so on.

The form is **typed**. TypeScript knows that `quantity` holds a number, so
`this.order.controls.quantity.setValue('two')` fails with
`TS2345: Argument of type 'string' is not assignable to parameter of type 'number'`.

## Reading and changing values

> **Key idea:** `value` skips **disabled** fields; `getRawValue()` includes them.

| Code | What you get |
|---|---|
| `order.value` | every enabled field |
| `order.getRawValue()` | every field, disabled ones too |
| `order.controls.drink.disable()` | locks a field; it is left out of `value` |
| `order.patchValue({ drink: 'Mocha' })` | changes some fields |
| `order.setValue({ ... })` | replaces every field (all keys required) |
| `order.reset()` | back to the starting values (with `nonNullable`) |

Use `patchValue()` for partial updates and `setValue()` when you want Angular and TypeScript to enforce
that every key in the group is provided. Once `drink` is disabled, `order.value` leaves out the `drink`
key, while `getRawValue()` still includes `"drink": "Latte"`. Send `getRawValue()` when locked fields
must be part of the order.

Every control also exposes `valueChanges` (a stream of values as the user types) and a unified `events`
stream (Angular 18+) that emits value, status, touched, pristine and reset changes together. Lesson 15.6
turns a control's stream into a signal: `toSignal(this.order.controls.drink.valueChanges)`.

> **You might think:** a reactive form needs to be rebuilt when its data changes, for example in an
> `effect()`.
>
> **Actually:** build it **once**, as a field. Rebuilding creates new controls, which loses what the
> user typed and disconnects the template. To fill in new data, call `patchValue` or `reset(value)`.

## Common mistakes

- **`NG8002: Can't bind to 'formGroup' since it isn't a known property of 'form'`.** `ReactiveFormsModule`
  is missing from `imports`.
- **The form is reset to `null` values.** The form was built with `inject(FormBuilder)` without
  `.nonNullable`. Use `inject(FormBuilder).nonNullable` (or `inject(NonNullableFormBuilder)`), or
  create individual controls with `new FormControl('Latte', { nonNullable: true })` — you cannot pass
  `{ nonNullable: true }` inside a `fb.group` tuple.
- **A locked field is missing from what is sent.** `value` leaves disabled fields out. Use
  `getRawValue()`.

## Recap

- `FormBuilder` creates `FormGroup` and `FormControl` objects in the class; `.nonNullable` keeps resets clean.
- `[formGroup]`, `formGroupName` and `formControlName` connect the template to the model.
- Reactive forms are typed: TypeScript checks the value of every control.
- `value` skips disabled fields, `getRawValue()` does not; build the form once and patch it.

**You can now build forms in code.** Next, lesson 13.4 adds custom, cross-field and server-side checks.
