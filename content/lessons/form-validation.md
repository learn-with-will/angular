---
slug: form-validation
title: "Form validation and control state"
topic: forms
kind: task
summary: "Check fields with required, minlength and email, read a field's state (valid, touched, dirty), and show errors at the right moment."
goal: "Add built-in validators to a template-driven form, show messages only after the user has touched a field, and block sending while the form is invalid."
requires: [template-driven-forms]
aliases: [template-validation, validator-directive, control-state]
api: ["required", "minlength", "email"]
tags: [forms, validation]
related: [validators]
---
## Why you need it

> **Key idea:** a good form tells the user **what is wrong**, **where**, and **at the right time**.

Customers send feedback with an empty name, or with *mai@* as an email. The café wants the name to be
required and at least two letters long, and the email to look like an email. And it wants the
messages to appear only after the customer has been in a field, not the moment the page opens.

> **Validator:** a rule that checks a field's value and reports an error when the value breaks it.

## Try it

**Step 1. Add validators as attributes.** With `FormsModule` imported, HTML attributes such as
`required`, `minlength`, `maxlength`, `email` and `pattern` become Angular validators:

```html
<!-- src/app/feedback/feedback.html -->
<form #f="ngForm" (ngSubmit)="send(f)">
  <input name="name" [(ngModel)]="name" required minlength="2" #nameCtrl="ngModel" />
  @if (nameCtrl.invalid && nameCtrl.touched) {
    @if (nameCtrl.errors?.['required']) { <p>Name is required.</p> }
    @if (nameCtrl.errors?.['minlength']) { <p>At least 2 letters.</p> }
  }
  <input name="email" [(ngModel)]="email" email />
  <button [disabled]="f.invalid">Send</button>
</form>
```

`#nameCtrl="ngModel"` names the field's control, so the template can ask about its state.

**Result:** the page opens with **Send** disabled and no message. Click in the name field and leave it:
*Name is required.* Type *M*: *At least 2 letters.* Type *Mai*: the message goes. Type *mai@* as the
email: **Send** stays disabled until the address includes a domain (note that Angular's built-in `email`
validator accepts domains without a TLD, such as `mai@cafe`).

Alongside `[disabled]="f.invalid"` on the button, guard `if (form.invalid) return;` inside `send(form)`
so the form cannot be submitted even if the button is re-enabled in devtools or submitted from code.

## Control state

> **Key idea:** every field knows whether it is **valid**, **touched** and **dirty**.

> **Form control:** the object Angular keeps for one field: its value, its errors and its state.

| Property | `true` when |
|---|---|
| `valid` / `invalid` | every validator passes / at least one fails |
| `touched` / `untouched` | the user has left the field at least once / never |
| `dirty` / `pristine` | the user has changed the value / never |
| `errors` | an object with one key per failed rule, such as `{ required: true }`; `null` when valid |

The form, `f`, has the same properties for all fields together: `f.invalid` is true while any field is
invalid. Note that while a control is `PENDING` (waiting on an async check, lesson 13.4) or `DISABLED`,
both `valid` and `invalid` are `false`.

```sequence
@steps
actor user: Customer
actor field: Name field | required, minlength 2 @blue
actor page: The page @green
note field: invalid, untouched, pristine @neutral
= The page opens. The field is empty, so it is invalid, but nobody has been in it yet.
user -> field: Clicks in, then leaves
= Leaving the field marks it touched. Now invalid && touched is true.
field -> page: Shows "Name is required."
= The message appears only now, not when the page opened.
user -> field: Types "Mai"
= The field becomes dirty and valid; the message disappears.
```

> **You might think:** errors should show as soon as the page opens, so users see the rules.
>
> **Actually:** a page full of red messages before anyone typed feels hostile. Checking `touched`
> waits until the user has had a chance.

## CSS classes for free

> **Key idea:** Angular adds **state classes** to each field, ready for styling.

An untouched, empty required field carries `ng-untouched ng-pristine ng-invalid`. After typing a valid
value and leaving: `ng-touched ng-dirty ng-valid`. Style them in the component's CSS:

```css
/* src/app/feedback/feedback.css */
input.ng-touched.ng-invalid {
  border-color: #c0392b;
}
```

## Common mistakes

- **The message never appears.** The condition uses `nameCtrl.dirty` and the user only clicked in and
  out. Use `touched` to react to leaving the field.
- **`TS2339: Property 'invalid' does not exist on type 'HTMLInputElement'`.** The reference was written
  `#nameCtrl` without `="ngModel"`, so it points at the element. Write `#nameCtrl="ngModel"`.
- **The form can be sent while fields are wrong.** Bind `[disabled]="f.invalid"` on the button, and
  check `if (form.invalid) return;` inside `send(form)`.

## Recap

- `required`, `minlength`, `maxlength`, `email` and `pattern` attributes become validators.
- `#ctrl="ngModel"` exposes a field's `valid`, `touched`, `dirty` and `errors`.
- Show messages when a field is `invalid && touched`; disable sending while the form is invalid.
- Angular adds `ng-valid`, `ng-invalid`, `ng-touched` and similar classes for styling.

**Your form now checks what users type.** Next, lesson 13.3 builds forms in the class instead, with
reactive forms.
