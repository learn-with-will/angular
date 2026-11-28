---
slug: custom-form-controls
title: "Custom form controls: ControlValueAccessor"
topic: forms
kind: task
summary: "Make your own component work as a form field: ControlValueAccessor for template-driven and reactive forms, FormValueControl for signal forms."
goal: "Build a toggle switch that works with formControl, and a star rating that works with [formField]."
requires: [signal-forms]
aliases: [control-value-accessor, cva-methods, cva-register, cva-toggle-example, cva-validator, pitfall-cva]
api: ["ControlValueAccessor", "NG_VALUE_ACCESSOR", "FormValueControl"]
tags: [forms, custom-controls]
related: [reactive-forms, signal-forms]
---
## Why you need it

> **Key idea:** a form needs a **translator** between it and any component that is not a native input.

The café wants nicer controls than plain inputs: a **Yes/No** switch for *extra hot*, and five stars for
the rating. These are your own components, and a form does not know how to read or set their value.
`<app-toggle [formControl]="extraHot" />` fails at runtime with
`NG01203: No value accessor for form control unspecified name attribute.` You must teach the form how
to talk to the component.

> **Value accessor:** an object that tells Angular's forms how to write a value into a control, read
> changes from it, and mark it touched or disabled.

## Try it

A **Yes/No** toggle that works with reactive and template-driven forms:

```typescript
// src/app/toggle/toggle.ts
import { Component, forwardRef, signal } from '@angular/core';
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from '@angular/forms';
@Component({
  selector: 'app-toggle',
  template: `<button type="button" [disabled]="disabled()" (click)="toggle()" (blur)="onTouched()">{{ on() ? 'Yes' : 'No' }}</button>`,
  providers: [{ provide: NG_VALUE_ACCESSOR, useExisting: forwardRef(() => Toggle), multi: true }],   // ①
})
export class Toggle implements ControlValueAccessor {
  protected readonly on = signal(false);
  protected readonly disabled = signal(false);
  private onChange: (value: boolean) => void = () => {};
  protected onTouched: () => void = () => {};

  writeValue(value: boolean): void { this.on.set(!!value); }                        // ②
  registerOnChange(fn: (value: boolean) => void): void { this.onChange = fn; }      // ③
  registerOnTouched(fn: () => void): void { this.onTouched = fn; }                  // ④
  setDisabledState(isDisabled: boolean): void { this.disabled.set(isDisabled); }    // ⑤
  protected toggle(): void {
    this.on.update((v) => !v);
    this.onChange(this.on());                                                       // ⑥
    this.onTouched();
  }
}
```

① Registers this component as its own value accessor. `forwardRef` lets the class name be used before
the class is defined; `multi: true` is required because Angular Forms expects an array of accessors
(omitting it throws a runtime error).
② The form gives the component a new value, for example from `setValue(true)`.
③ The form hands over a function to call when the user changes the value.
④ The same, for "the user has left the control".
⑤ The form disables or enables the control.
⑥ Tell the form about the user's change and mark the control touched.

Use it like an input:

```typescript
// src/app/order-form/order-form.ts (inside the class)
protected readonly extraHot = new FormControl(false, { nonNullable: true });
```

```html
<!-- src/app/order-form/order-form.html -->
<app-toggle [formControl]="extraHot" />
<p>Extra hot: {{ extraHot.value }}</p>
```

**Result:** the switch shows *No*. Click it: *Yes*, and *Extra hot: true*; leaving it marks the control
touched. `extraHot.setValue(true)` from code flips the switch, and `extraHot.disable()` disables it.

## The four methods

```sequence
@steps
actor form: FormControl | extraHot @primary
actor toggle: Toggle | the accessor @blue
actor user: Customer
form -> toggle: writeValue(false)
= The form sets the starting value; the switch shows No.
form -> toggle: registerOnChange(fn)
= The form hands over the function to call on changes.
user -> toggle: Clicks the switch
= The switch flips to Yes.
toggle -> form: fn(true)
= The toggle calls that function, and the form's value becomes true.
```

## Signal forms: FormValueControl

> **Key idea:** for signal forms, a control needs **no accessor**, just a `value` model.

```typescript
// src/app/stars/stars.ts
import { Component, model } from '@angular/core';
import { FormValueControl } from '@angular/forms/signals';

@Component({
  selector: 'app-stars',
  template: `@for (n of [1, 2, 3, 4, 5]; track n) {
    <button type="button" (click)="value.set(n)">{{ n <= value() ? '★' : '☆' }}</button>
  }`,
})
export class Stars implements FormValueControl<number> {
  readonly value = model(0);
}
```

`<app-stars [formField]="feedback.rating" />` connects it to a signal form: the `value` model (lesson
7.3) carries the value both ways. `FormValueControl` also supports optional signals such as
`disabled = input(false)` and `touched = model(false)` when your control needs disabled or touched
state. **Result:** with a model rating of 3, the stars show ★★★☆☆; clicking the fifth star sets the
model's rating to 5.

> **You might think:** you should implement both `ControlValueAccessor` and `FormValueControl` on the
> same component so it works everywhere.
>
> **Actually:** choose **one**. Implement `FormValueControl` for new signal-form controls, or
> `ControlValueAccessor` when supporting reactive and template-driven forms — `[formField]` already
> supports `ControlValueAccessor` components natively, so implementing both on one class is unnecessary
> and can conflict.

## Common mistakes

- **`NG01203: No value accessor for form control unspecified name attribute.`** The component is used
  with `formControl`, `formControlName` or `ngModel`, but does not provide `NG_VALUE_ACCESSOR`. Add the
  provider and implement the four methods.
- **The form's value never changes when the user clicks.** The component updates itself but never
  calls the function from `registerOnChange`. Call it with the new value.
- **The control stays untouched.** Nothing calls the function from `registerOnTouched`. Call it on
  `blur`.

## Recap

- `ControlValueAccessor` connects a component to `formControl` and `ngModel`; provide it with `NG_VALUE_ACCESSOR`.
- `writeValue` brings values in; the functions from `registerOnChange` and `registerOnTouched` send changes out.
- `setDisabledState` lets the form disable the control.
- For signal forms, implement `FormValueControl` with a `value = model()`.

**You have finished chapter 13.** Next, chapter 14 sends and receives data from a server.
