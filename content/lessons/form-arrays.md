---
slug: form-arrays
title: "Dynamic forms with FormArray"
topic: forms
kind: task
summary: "Let users add and remove fields at runtime with FormArray, formArrayName and an @for loop."
goal: "Build a list of form controls that grows and shrinks, and keep it in step with the template."
requires: [validators]
aliases: [form-array]
api: ["FormArray", "formArrayName"]
tags: [forms, reactive-forms, dynamic]
related: [reactive-forms, signal-forms]
---
## Why you need it

> **Key idea:** a `FormArray` is a **list** of controls whose **length can change**.

A drink can come with extras: oat milk, an extra shot, cinnamon. One customer wants none, another
wants three. A form group has a fixed set of named fields, so it cannot hold "as many extras as the
customer adds". A form array can.

> **FormArray:** a form control that holds a list of other controls, addressed by position instead of
> by name.

## Try it

**Step 1. Add an array to the form.**

```typescript
// src/app/order-form/order-form.ts (inside the class)
protected readonly order = this.fb.group({
  customer: ['', Validators.required],
  drink: ['Latte'],
  extras: this.fb.array<string>([]),                       // ①
});

addExtra(): void {
  this.order.controls.extras.push(this.fb.control('Oat milk'));   // ②
}

removeExtra(index: number): void {
  this.order.controls.extras.removeAt(index);              // ③
}
```

① An empty list of text controls.
② `push` adds a new control at the end, with a starting value.
③ `removeAt` removes the control at that position.

**Step 2. Repeat a field for each control.**

```html
<!-- src/app/order-form/order-form.html (inside the form) -->
<div formArrayName="extras">
  @for (extra of order.controls.extras.controls; track extra) {
    <input [formControlName]="$index" />
    <button type="button" (click)="removeExtra($index)">Remove</button>
  }
</div>
<button type="button" (click)="addExtra()">Add an extra</button>
```

`formArrayName="extras"` connects the `div` to the array; inside it, `[formControlName]="$index"`
connects each input to the control at that position. `type="button"` keeps these buttons from
submitting the form.

**Result:** click **Add an extra** twice: two fields with *Oat milk* appear, and `order.value.extras` is
`["Oat milk", "Oat milk"]`. Change one to *Extra shot* and remove the other: the value is
`["Extra shot"]`.

## Tracking the rows

> **Key idea:** track each row by its **control object**, not its position.

`track extra` uses the control object itself as the identity. Each control stays the same object for
as long as it is in the array, so when a row in the middle is removed, Angular removes exactly that
row's input, as lesson 5.2 explained for `track drink.id`.

## Arrays and reset

> **Key idea:** `reset()` resets the **values** of the array's controls; it does not **remove** them.

> **You might think:** `order.reset()` empties the extras list.
>
> **Actually:** when an extra has been added, `reset()` sets its value back to its start, but the
> array still keeps that control. To empty the list, call `order.controls.extras.clear()`.

| Code | Effect |
|---|---|
| `extras.push(control)` | add at the end |
| `extras.insert(i, control)` | add at position `i` |
| `extras.removeAt(i)` | remove the control at `i` |
| `extras.clear()` | remove every control |
| `extras.length` | the number of controls |

Validators work per control, as usual (`this.fb.control('', Validators.required)`), and on the array
itself, for rules such as "at most three extras": `this.fb.array<string>([], Validators.maxLength(3))`.
A `FormArray` can also hold `FormGroup`s — for example, each extra with both a name and a price. In the
template, put `[formGroupName]="$index"` on each row's container and bind the inner fields with
`formControlName`.

## Common mistakes

- **`NG01055: Cannot find control with path: '0'. Controls that do exist at this level: customer, drink, extras.`**
  The input with `[formControlName]="$index"` is not inside the element with `formArrayName`, so
  Angular looks for a field named `0` in the group. Keep the loop inside that element.
- **Clicking Remove submits the form.** A `<button>` inside a `<form>` submits it by default. Add
  `type="button"`.
- **Old extras come back after an order.** `reset()` kept the controls. Call `extras.clear()` as well.

## Recap

- `fb.array([])` creates a `FormArray`; `push`, `insert`, `removeAt` and `clear` change it.
- `formArrayName` and `[formControlName]="$index"` connect the template, inside an `@for`.
- Track rows by the control object; add `type="button"` to buttons that are not for submitting.
- `reset()` keeps the controls; `clear()` removes them.

**You can now build forms whose shape changes.** Next, lesson 13.6 builds forms on signals.
