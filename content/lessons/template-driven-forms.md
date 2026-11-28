---
slug: template-driven-forms
title: "Template-driven forms"
topic: forms
kind: task
summary: "Angular's three ways to build forms, and the simplest one: ngModel in the template, with ngForm and ngSubmit."
goal: "Build a small template-driven form with ngModel, read its value with ngForm, submit it and reset it."
requires: [resolvers]
aliases: [forms-two-approaches, ngmodel-two-way, template-driven-form, pitfall-forms-module-and-name]
api: ["ngModel", "ngForm"]
tags: [forms, template-driven, ngModel]
related: [form-validation, reactive-forms]
---
## Why you need it

> **Key idea:** a form keeps the **page** and your **data** in step while the user types.

The café wants a feedback form: a name and an email. You could read each field with `$event` (lesson
4.3), but then you also need to know which fields were touched, which are filled in correctly, and
when the form may be sent. Angular's forms track all of that for you.

## Three ways to build forms

> **Key idea:** Angular has **three** form systems; you will meet all of them in real code.

| | Template-driven | Reactive | Signal forms |
|---|---|---|---|
| The form lives in | the template (`ngModel`) | the class (`FormGroup`) | a signal (`form()`) |
| Import | `FormsModule` (`@angular/forms`) | `ReactiveFormsModule` (`@angular/forms`) | `FormField` / `form()` (`@angular/forms/signals`) |
| Good for | small, simple forms | large forms, dynamic fields | new code that uses signals |
| Lesson | 13.1, 13.2 | 13.3–13.5 | 13.6 |

All three are part of Angular 22. Template-driven and reactive forms fill most existing apps; signal
forms are the newest, built on the signals of chapter 6.

## Try it

**Step 1. Import FormsModule** in the component:

```typescript
// src/app/feedback/feedback.ts
import { Component } from '@angular/core';
import { FormsModule, NgForm } from '@angular/forms';

@Component({
  selector: 'app-feedback',
  imports: [FormsModule],
  templateUrl: './feedback.html',
})
export class Feedback {
  protected name = '';
  protected email = '';
  protected sent = '';

  protected send(form: NgForm): void {
    this.sent = 'Thank you, ' + form.value.name;
    form.resetForm({ name: '', email: '' });
  }
}
```

**Step 2. Bind the fields with ngModel.**

```html
<!-- src/app/feedback/feedback.html -->
<form #f="ngForm" (ngSubmit)="send(f)">
  <input name="name" [(ngModel)]="name" />
  <input name="email" [(ngModel)]="email" />
  <button>Send</button>
</form>
<p>{{ sent }}</p>
```

**Result:** type *Mai* and an email, and click **Send**: the page says *Thank you, Mai*, and both
fields are emptied.

## What the pieces do

> **Key idea:** `ngModel` connects **one field**; `ngForm` gathers **all** of them.

| Piece | What it does |
|---|---|
| `[(ngModel)]="name"` | two-way binding (lesson 7.3) between the field and the `name` field of the class |
| `name="name"` | the key under which the form stores this field's value |
| `#f="ngForm"` | names the form: `f.value`, `f.valid` and `f.resetForm()` become available |
| `(ngSubmit)="send(f)"` | runs when the form is submitted, by the button or by Enter |

Angular attaches the `ngForm` directive to every `<form>` once `FormsModule` is imported. `#f="ngForm"`
is the template reference variable form from lesson 4.4 that points at that directive instead of the
element. `f.value` is an object with one key per field: `{ name: 'Mai', email: 'mai@cafe.com' }`.

`[(ngModel)]` also works directly with a writable `signal('')`, which is recommended if the field can
be updated asynchronously in zoneless Angular.

> **Template-driven form:** a form described in the template, with `ngModel` on each field; Angular
> builds the form's model from the template.

## Resetting

> **Key idea:** `resetForm()` sets every field to **null**, not to an empty string.

After `resetForm()`, the form's value is `{ name: null, email: null }`, and so are the class fields
bound with `ngModel`. Code that expects text, such as `name.length`, then fails. Check for `null`, or
set the fields back yourself: `form.resetForm({ name: '', email: '' })`.

> **You might think:** a template-driven form is only for toy examples.
>
> **Actually:** it handles validation, error messages and form state too (lesson 13.2). It becomes
> awkward when fields are added and removed at runtime, or when the logic grows; that is where
> reactive and signal forms help.

## Common mistakes

- **`NG8002: Can't bind to 'ngModel' since it isn't a known property of 'input'`.** `FormsModule` is
  missing from the component's `imports`.
- **`NG01352: If ngModel is used within a form tag, either the name attribute must be set or the form control must be defined as 'standalone' in ngModelOptions.`**
  A field inside `<form>` has `ngModel` but no `name`. Add `name="…"`.
- **`TypeError: Cannot read properties of null` after sending.** `resetForm()` set the fields to
  `null`. Pass empty values: `form.resetForm({ name: '', email: '' })`.

## Recap

- Angular has template-driven, reactive and signal forms; each suits different needs.
- `FormsModule` plus `[(ngModel)]` and `name` on each field builds a template-driven form.
- `#f="ngForm"` gives the form's `value`, `valid` and `resetForm()`; `(ngSubmit)` sends it.
- `resetForm()` sets values to `null` unless you pass new ones.

**You can now collect what customers type.** Next, lesson 13.2 checks it before the form may be sent.
