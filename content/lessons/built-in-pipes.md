---
slug: built-in-pipes
title: "Built-in pipes"
topic: pipes
kind: task
summary: "Format prices, dates, percentages and text in the template with Angular's built-in pipes, their arguments and locales."
goal: "Format values with currency, date, percent, number and text pipes, pass arguments, chain pipes and switch the locale."
requires: [view-queries]
aliases: [pipe-basics, builtin-pipes, pipe-arguments-chaining, locale-pipes]
api: ["currency", "date", "number"]
tags: [pipes, formatting, locale]
related: [custom-pipes]
---
## Why you need it

> **Key idea:** a pipe changes how a value **looks**, not the value itself.

The café's receipt shows a price of `4.5`, an order time of
`Wed Nov 25 2026 07:30:00 GMT+0700`, and a discount of `0.15`. All correct, all unreadable.
Customers expect *$4.50*, *Nov 25, 2026* and *15%*. You could format each value in the class, but
then the class fills up with display code. Angular lets the template format values on the spot.

> **Pipe:** a small function used in a template with `|`. It takes a value and returns the text to
> display: `{{ price | currency }}`.

## Try it

**Step 1. Import the pipes.** Pipes come from `@angular/common`, and each one must be in the
component's `imports`, like a component:

```typescript
// src/app/receipt/receipt.ts
import { Component } from '@angular/core';
import { CurrencyPipe, DatePipe, PercentPipe } from '@angular/common';

@Component({
  selector: 'app-receipt',
  imports: [CurrencyPipe, DatePipe, PercentPipe],
  templateUrl: './receipt.html',
})
export class Receipt {
  protected readonly price = 4.5;
  protected readonly ordered = new Date(2026, 10, 25, 7, 30);   // ①
  protected readonly discount = 0.15;
}
```

① In `new Date(year, month, day, hour, minute)`, months count from 0, so `10` is November.

**Step 2. Use them in the template.**

```html
<!-- src/app/receipt/receipt.html -->
<p>Latte {{ price | currency }}</p>
<p>Ordered {{ ordered | date }}</p>
<p>Happy hour discount {{ discount | percent }}</p>
```

**Result:** *Latte $4.50*, *Ordered Nov 25, 2026*, *Happy hour discount 15%*. The fields in the class
still hold `4.5`, the `Date` and `0.15`.

## The common pipes

> **Key idea:** before writing your own, **check the built-in ones**.

| Pipe in the template | Class to import | Example | Shows |
|---|---|---|---|
| `currency` | `CurrencyPipe` | `{{ 4.5 \| currency }}` | $4.50 |
| `date` | `DatePipe` | `{{ ordered \| date }}` | Nov 25, 2026 |
| `percent` | `PercentPipe` | `{{ 0.15 \| percent }}` | 15% |
| `number` | `DecimalPipe` | `{{ 4.666 \| number: '1.1-1' }}` | 4.7 |
| `uppercase`, `titlecase` | `UpperCasePipe`, `TitleCasePipe` | `{{ 'caramel macchiato' \| titlecase }}` | Caramel Macchiato |
| `slice` | `SlicePipe` | `@for (d of drinks \| slice: 0 : 2; track d.id)` | the first two items |
| `json` | `JsonPipe` | `{{ order \| json }}` | the object as text, for debugging |

The template name and the class name do not always match: `number` is `DecimalPipe`. Let your editor
add the import for you.

## Arguments

> **Key idea:** settings go **after a colon**, in the order the pipe expects.

```html
<!-- src/app/receipt/receipt.html -->
<p>{{ price | currency: 'EUR' }}</p>
<p>{{ price | currency: 'USD' : 'symbol' : '1.0-0' }}</p>
<p>{{ ordered | date: 'fullDate' }}</p>
<p>{{ ordered | date: 'dd/MM/yyyy HH:mm' }}</p>
```

**Result:** *€4.50*, *$5*, *Wednesday, November 25, 2026* and *25/11/2026 07:30*.

A digits format such as `'1.0-0'` reads *at least 1 digit before the point, 0 to 0 after it*; that
is why $4.50 is rounded to $5. Date formats are either names (`'short'`, `'mediumDate'`,
`'fullDate'`) or patterns (`dd` day, `MM` month, `yyyy` year, `HH:mm` time).

## Chaining

> **Key idea:** pipes run **left to right**; each one gets the previous one's result.

`{{ ordered | date: 'fullDate' | uppercase }}` shows *WEDNESDAY, NOVEMBER 25, 2026*: `date` makes the
text, then `uppercase` changes it (remember to add `UpperCasePipe` to `imports` too). Built-in pipes
also handle `null` and `undefined` safely, returning empty output instead of throwing.

## Locales

> **Key idea:** the same number is written **differently** in different countries.

By default the pipes format for the United States (`en-US`). To format the German way, register the
German locale data and pass `'de'` as the pipe's last argument:

```typescript
// src/app/app.config.ts (or main.ts, at the top of the file)
import { registerLocaleData } from '@angular/common';
import localeDe from '@angular/common/locales/de';

registerLocaleData(localeDe);
```

`{{ 1234.5 | number: undefined : 'de' }}` then shows *1.234,5* (`undefined` skips the optional digits
argument), and `{{ price | currency: 'EUR' : 'symbol' : '1.2-2' : 'de' }}` shows *4,50 €*. To switch
the whole app, provide `{ provide: LOCALE_ID, useValue: 'de' }` (importing `LOCALE_ID` from
`@angular/core`) in `app.config.ts` (chapter 11 explains providers) — `registerLocaleData(localeDe)`
in `app.config.ts` or `main.ts` is still required alongside it to avoid `NG0701`.

> **You might think:** `currency: 'EUR'` converts dollars to euros.
>
> **Actually:** it only chooses the symbol and the format. `4.5` stays `4.5`, written as €4.50. Pipes
> never change the amount.

## Common mistakes

- **`NG8004: No pipe found with name 'currency'.`** The pipe is not in the component's `imports`.
  Import `CurrencyPipe` from `@angular/common` and add it.
- **A date shows the wrong month.** The `Date` was created with `new Date(2026, 11, 25)`, which is
  December: months count from 0. Use `10` for November.
- **A percentage shows `1,500%`.** The value is `15`, not `0.15`. `percent` multiplies by 100; store
  fractions.

## Recap

- `{{ value | pipe }}` formats a value for display; the value itself does not change.
- Import each pipe's class from `@angular/common` into the component's `imports`.
- Arguments follow colons (`date: 'fullDate'`), and pipes chain left to right.
- Register a locale with `registerLocaleData` to format numbers and dates for another country.

**You can now format any value in a template.** Next, lesson 9.2 writes a pipe of your own.
