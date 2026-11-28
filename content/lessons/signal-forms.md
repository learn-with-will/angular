---
slug: signal-forms
title: "Signal forms"
topic: forms
kind: task
summary: "Build a form directly on a signal with form(), bind fields with [formField], declare rules in a schema, and submit only valid data."
goal: "Create a signal form with required, email, min and a custom rule, show its errors, and submit it with submit()."
requires: [form-arrays]
api: ["form()", "[formField]", "submit()"]
tags: [forms, signals, signal-forms]
related: [reactive-forms, custom-form-controls]
---
## Why you need it

> **Key idea:** in a signal form, **your data signal is the form**; there is no second copy to keep in step.

The café's feedback form holds a name, an email, a rating from 1 to 5 and a comment. With reactive
forms, the data lives in `FormControl` objects, and you copy it out with `getRawValue()`. Signal forms
— introduced as experimental in Angular 21 and **stable in Angular 22** — wrap the signal you already
have: typing into a field writes straight into it.

> **Signal form:** a form created with `form(model)` from `@angular/forms/signals`, where `model` is a
> writable signal holding the form's data.

## Try it

**Step 1. The model and the form.**

```typescript
// src/app/feedback/feedback.ts
import { Component, signal } from '@angular/core';
import { FormField, email, form, min, required, submit, validate } from '@angular/forms/signals';

interface Feedback { name: string; email: string; rating: number; comment: string; }

@Component({ selector: 'app-feedback', imports: [FormField], templateUrl: './feedback.html' })
export class FeedbackForm {
  protected readonly model = signal<Feedback>({ name: '', email: '', rating: 5, comment: '' });  // ①
  protected readonly feedback = form(this.model, (f) => {                                        // ②
    required(f.name, { message: 'Please tell us your name.' });
    email(f.email, { message: 'That does not look like an email address.' });
    min(f.rating, 1);
    validate(f.comment, ({ value }) =>                                                           // ③
      value().includes('http') ? { kind: 'noLinks', message: 'Links are not allowed.' } : undefined,
    );
  });

  protected send(event: Event): void {
    event.preventDefault();
    submit(this.feedback, { action: async () => { console.log('Sending', this.model()); } });
  }
}
```

① The data, in an ordinary signal with a starting value.
② `form(model, schema)` builds the form. The function is the **schema**: built-in rules such as
`required`, `email`, `min` and `pattern` for each field, reached as `f.name`, `f.email`, and so on.
③ A custom rule returns an error with a `kind` and a `message`, or `undefined` when the value is fine.

**Step 2. Bind the fields.**

```html
<!-- src/app/feedback/feedback.html -->
<form novalidate (submit)="send($event)">
  <input [formField]="feedback.name" />
  @if (feedback.name().touched() && feedback.name().invalid()) {
    @for (error of feedback.name().errors(); track error.kind) {
      <p>{{ error.message }}</p>
    }
  }
  <input [formField]="feedback.email" />
  <input type="number" [formField]="feedback.rating" />
  <textarea [formField]="feedback.comment"></textarea>
  <button>Send</button>
</form>
```

**Result:** leave the name empty and click elsewhere: *Please tell us your name.* Type *Mai*, *mai*,
*0* and a comment with *http*: the form is invalid, with errors on email, rating and comment. Fix
them, and `model()` holds exactly what is on the screen, with `rating` as the **number** 4, not the
text *4*.

## Field state is signals

> **Key idea:** call a field to get its **state**; every part of the state is a **signal**.

`feedback.name` is the field; `feedback.name()` is its state. The form itself works the same way:
`feedback()` is the state of the whole form.

| Read | Gives |
|---|---|
| `feedback.name().value()` | the current value |
| `feedback.name().valid()`, `.invalid()` | whether its rules pass |
| `feedback.name().touched()`, `.dirty()` | whether the user left it, or changed it |
| `feedback.name().errors()` | a list of errors, each with `kind` and `message` |
| `feedback().valid()` | whether the whole form is valid |
| `feedback().submitting()` | `true` while `submit()`'s async `action` is running |

Because they are signals, they work with `computed()` and update the page by themselves.

## Submitting

> **Key idea:** `submit()` runs your action **only** when the form is valid.

```typescript
// src/app/feedback/feedback.ts (inside the class)
protected send(event: Event): void {
  event.preventDefault();                                                       // ①
  submit(this.feedback, {
    action: async () => {                                                       // ②
      console.log('Sending', this.model());
      return undefined;
    },
    onInvalid: (f) => f().errorSummary()[0]?.fieldTree().focusBoundControl(),   // ③
  });
}
```

① A `<form>`'s native `submit` event would reload the page; `preventDefault()` stops that.
② `action` runs only when the form is valid. While it runs, `feedback().submitting()` is `true`, so you
can disable the button or show a spinner. Returning `undefined` means "sent without errors".
③ Before calling `onInvalid`, `submit()` **automatically marks all interactive fields as touched**, so
every error message appears without calling `markAsTouched()` yourself. Use `onInvalid` for follow-up
actions such as focusing the first invalid control.

**Result:** clicking **Send** with an empty name shows *Please tell us your name.*, moves focus to the
name input, and sends nothing. With valid data, the console logs the model.

## Why novalidate and FormRoot

> **Key idea:** `[formField]` also puts the rules on the **HTML element**, so the **browser** checks too.

`[formField]` mirrors schema rules onto the DOM — the name field renders with `required` and the rating
with `min="1"`. Without `novalidate`, the browser's own check blocks the form: it shows its small
bubble, *Please fill out this field*, and the `submit` event never reaches Angular, so `send` and
`onInvalid` never run. Adding `novalidate` on `<form>` turns the browser's check off and lets Angular
show its messages.

To skip writing `novalidate` and `$event.preventDefault()` by hand, import **`FormRoot`** from
`@angular/forms/signals` and bind `<form [formRoot]="feedback">`: it adds `novalidate`, prevents the
default browser submission, and runs the `submission` option configured on `form()` automatically.

> **You might think:** signal forms replace reactive forms, so the older ones should be rewritten.
>
> **Actually:** all three form systems are supported in Angular 22. Keep working forms as they are, and
> consider signal forms for new forms in apps built on signals.

## Common mistakes

- **`NG8002: Can't bind to 'formField' since it isn't a known property of 'input'`.** `FormField` is not
  in the component's `imports`. Import it from `@angular/forms/signals`.
- **Clicking Send does nothing, or the browser shows its own *Please fill out this field* bubble.**
  The `<form>` has no `novalidate` (or `[formRoot]`), so the browser blocks the submit. Add `novalidate`
  or use `FormRoot`.
- **The page reloads when the form is sent.** The manual `(submit)` handler does not call
  `event.preventDefault()` (or use `[formRoot]`).
- **An error message never appears for a custom rule.** The rule returned an error without a
  `message`, or the template does not loop over `errors()`. Return `{ kind, message }`.

## Recap

- `form(model, schema)` builds a form on a writable signal; typing writes into that signal.
- `[formField]="form.field"` binds an input; `form.field()` is its state, made of signals.
- The schema declares rules: `required`, `email`, `min`, `pattern`, and `validate` for your own.
- `submit(form, { action, onInvalid })` marks fields touched and runs `action` only when valid; use `FormRoot` (`[formRoot]`) or manual `novalidate` + `preventDefault()`.

**You now know all three form systems.** Next, lesson 13.7 builds a control of your own, such as a star
rating, that works with them.
