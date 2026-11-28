---
slug: change-detection
title: "Change detection"
topic: change-detection
kind: concept
summary: "How Angular keeps the page in sync with your data, what makes an OnPush component update, and when to use markForCheck or detectChanges."
goal: "Explain what change detection does, list what triggers an OnPush check, and fix a view that does not update."
requires: [application-state]
aliases: [change-detection-strategies, onpush-triggers, mark-for-check, pitfall-onpush-mutation]
api: ["ChangeDetectionStrategy", "markForCheck()", "detectChanges()"]
tags: [performance, change-detection]
related: [zoneless, signals, immutable-updates]
---
## Why you need it

> **Key idea:** change detection is Angular **comparing** your templates with your data, and **updating** the page where they differ.

When a template says `{{ drink().name }}`, Angular must write that name into the page, and write it
again whenever it changes. It does this by **checking** components: it evaluates each binding in the
template and updates the DOM if the result is new. Checking every component every time would be wasted
work, so Angular checks only components that may have changed. Knowing which ones explains most "my
view does not update" bugs.

> **Change detection:** the process in which Angular evaluates template bindings and updates the DOM
> where values have changed.

## OnPush, the default

> **Key idea:** an **OnPush** component is checked only when Angular has a **reason** to think it changed.

In Angular 22, components use the **OnPush** strategy unless you choose otherwise. An OnPush component
is checked when one of these happens:

| Trigger | Example |
|---|---|
| a signal read in its template changes | `count.set(3)` |
| an input receives a **new** value | the parent passes a new object |
| an event handler in its template (or a child component) runs | `(click)="add()"` |
| the `async` pipe receives a value | `{{ status$ \| async }}` |
| code calls `markForCheck()` | after changing a plain field |

When a signal read in a template changes, Angular targets that component locally instead of marking all
of its ancestors dirty.

The other strategy, `ChangeDetectionStrategy.Eager`, checks the component every time change detection
reaches it (older code calls it `Default`, which is now a deprecated alias for `Eager`):

```typescript
@Component({
  selector: 'app-legacy-widget',
  changeDetection: ChangeDetectionStrategy.Eager,
  template: `…`,
})
export class LegacyWidget {}
```

When an OnPush child and an Eager child sit side by side while unrelated clicks happen elsewhere on the
page, the OnPush child is skipped while the Eager child is checked every time.

## The mutation trap

> **Key idea:** OnPush compares inputs by **reference**: a changed object with the **same** reference looks unchanged.

```typescript
// Before: the drink is changed in place
protected rename(): void {
  this.drink().name = 'Mocha';
}
```

```typescript
// After: a new object, so a new reference
protected rename(): void {
  this.drink.set({ ...this.drink(), name: 'Mocha' });
}
```

If a parent changes `drink().name` in place and passes `drink()` to both children, the Eager child shows
the new name while the OnPush child still shows *Latte*. Once the parent sets a **new** object, both
children update. The same rule makes signals notice changes (lesson 6.2), so code that updates immutably
works everywhere.

> **You might think:** switching the child to `Eager` is the fix.
>
> **Actually:** it hides the bug and makes every check slower. Make a new object instead.

## markForCheck and detectChanges

> **Key idea:** **markForCheck** asks for a check **soon**; **detectChanges** checks **now**.

Code that changes a plain field outside a template event, such as in a `setTimeout` or a callback from
a library, gives Angular no reason to check:

```typescript
// src/app/order/order-status.ts (inside the class)
private readonly cdr = inject(ChangeDetectorRef);
protected status = 'waiting';

constructor() {
  setTimeout(() => {
    this.status = 'ready';
    this.cdr.markForCheck();      // ①
  }, 1000);
}
```

① Marks this component and its parents to be checked in the next round.

Without `markForCheck()`, the new text does not appear until another event inside the same component
(or its children) triggers a check. Calling `markForCheck()` (or `detectChanges()`) shows it at once —
and making `status` a **signal** updates the view with no manual call.

| Call | What it does | Use when |
|---|---|---|
| `markForCheck()` | schedules a check of this component and its ancestors | the usual choice |
| `detectChanges()` | checks this component and its dirty or Eager children right now | you need the DOM updated before the next line |

The simplest fix is usually neither: keep state in signals, and Angular knows when to check.

## Common mistakes

- **A child does not show a change.** An object or array passed as an input was changed in place. Pass
  a new one.
- **Text set in a timer or callback does not appear.** It is a plain field. Use a signal, or call
  `markForCheck()`.
- **`detectChanges()` everywhere "to be safe".** Each call forces work right away. Prefer signals.

## Recap

- Change detection evaluates template bindings and updates the DOM where values changed.
- OnPush is the default: components are checked after signal changes, new inputs, template events,
  the `async` pipe, or `markForCheck`.
- OnPush compares inputs by reference, so update objects immutably.
- `markForCheck` schedules a check; `detectChanges` runs one at once; signals make both rarely needed.

**You now know when Angular updates the page.** Next, lesson 17.2 explains how this works without Zone.js.
