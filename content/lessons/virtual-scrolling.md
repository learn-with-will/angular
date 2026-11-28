---
slug: virtual-scrolling
title: "Virtual scrolling"
topic: cdk
kind: task
summary: "Show a list of thousands of items smoothly with the CDK's virtual scroll viewport, which keeps only the visible rows in the page."
goal: "Install the Angular CDK, show 10,000 orders in a cdk-virtual-scroll-viewport, and decide when a list needs it."
requires: [rendering-performance]
aliases: [cdk-virtual-scroll]
api: ["cdk-virtual-scroll-viewport", "*cdkVirtualFor", "itemSize"]
tags: [cdk, performance, lists]
related: [for-block, rendering-performance]
---
## Why you need it

> **Key idea:** a virtual list creates elements only for the rows you can **see**, and reuses them as you **scroll**.

The order history page lists every order the café has taken: 10,000 rows. With `@for`, the browser
creates 10,000 elements. The page loads slowly, scrolling stutters, and change detection has 10,000
rows of bindings to check. Yet only about ten rows fit on the screen. **Virtual scrolling** creates just
those, and swaps their content as the customer scrolls.

> **Angular CDK:** the Component Dev Kit, a library of behaviours without visual design, such as
> scrolling, drag and drop, overlays and accessibility helpers. Angular Material is built on it.

Install it in your project:

```bash
# in the project folder
ng add @angular/cdk
# or: npm install @angular/cdk
```

## Try it

```typescript
// src/app/orders/order-history.ts
import { CdkFixedSizeVirtualScroll, CdkVirtualForOf, CdkVirtualScrollViewport } from '@angular/cdk/scrolling';

@Component({
  selector: 'app-order-history',
  imports: [CdkVirtualScrollViewport, CdkFixedSizeVirtualScroll, CdkVirtualForOf],
  templateUrl: './order-history.html',
  styleUrl: './order-history.css',
})
export class OrderHistory {
  protected readonly orders = inject(OrdersFacade).orders;
  protected byId = (_: number, order: Order) => order.id;
}
```

```html
<!-- src/app/orders/order-history.html -->
<cdk-virtual-scroll-viewport itemSize="40" class="viewport">             <!-- ① -->
  <div *cdkVirtualFor="let order of orders(); trackBy: byId" class="row">  <!-- ② -->
    {{ order.name }}
  </div>
</cdk-virtual-scroll-viewport>
```

```css
/* src/app/orders/order-history.css */
.viewport { height: 400px; }                    /* ③ */
.row { height: 40px; box-sizing: border-box; }
```

① The viewport is the scrolling box. `itemSize` is the height of one row in pixels.
② `*cdkVirtualFor` replaces `@for`. `trackBy` plays the role of `track`.
③ The viewport needs a height, and each row must really be `itemSize` pixels tall — `box-sizing: border-box`
keeps any padding or borders inside that 40 px height so rows do not drift out of alignment.

**Result:** with 10,000 orders, the page renders only about 10–13 row elements at a time instead of
10,000, swapping their content as you scroll while keeping the scrollbar sized for the full list.

## How it works

> **Key idea:** `itemSize` lets the viewport **compute** which rows are visible from the **scroll position**.

```flow
scroll: Scroll position | e.g. 200,000 px @blue
range: Visible range | position ÷ itemSize @primary
rows: About a dozen row elements | reused with new data @green
scroll -> range: compute
range -> rows: render
```

The viewport adds a spacer as tall as all rows together, so the scrollbar is right. On every scroll it
divides the position by `itemSize`, finds the first visible row, and renders that row and a few extra
rows above and below. Because all rows have the same height, no row needs to be measured.

> **You might think:** the viewport grows to fit its content, like a normal `div`.
>
> **Actually:** it has CSS `contain: strict`, so without an explicit height it collapses to about 1 pixel
> and shows nothing useful. Always give it a height.

## When to use it

| List | Use |
|---|---|
| up to a few hundred simple rows | `@for` |
| thousands of rows, all the same height | `cdk-virtual-scroll-viewport` |
| rows of very different heights | `@for` with paging, or "Load more" |
| content that must be found with the browser's Find (Ctrl+F) | `@for`: rows that are not rendered cannot be found |

Measure before you switch: a few hundred rows are usually fine with `@for`.

## Common mistakes

- **The list is empty or one pixel high.** The viewport has no height. Set one in CSS.
- **Rows overlap or leave gaps while scrolling.** The real row height differs from `itemSize`. Make them
  match, including padding and borders.
- **Rows lose their state while scrolling.** Rows are recycled. Keep state in the data, not in the row
  element.
- **`@for` inside the viewport changes nothing.** Only `*cdkVirtualFor` is virtual. Use it instead.

## Recap

- The CDK's virtual scroll viewport renders only the visible rows and reuses them.
- Use `<cdk-virtual-scroll-viewport itemSize="…">` with `*cdkVirtualFor` inside.
- Give the viewport a height, and make every row exactly `itemSize` pixels tall.
- Use it for thousands of same-height rows; keep `@for` for short lists.

**You can now show very long lists.** Next, lesson 18.2 lets the customer drag items around.
