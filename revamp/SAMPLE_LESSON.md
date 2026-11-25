# Bài mẫu: viết lại bài `signal` theo khuôn mới

Đây là bài 5.2 trong [OUTLINE.md](OUTLINE.md), viết theo khuôn và giọng văn ở mục 4 của `course-shell/REVAMP_PLAN.md`. Mục đích:
chốt giọng văn trước khi viết lại cả khóa. Phần **A** là bài học (tiếng Anh, đúng như người học sẽ đọc).
Phần **B** ghi lại những gì đã đổi so với bài cũ `content/lessons/signal.md` và vì sao.

Bài này không cần ảnh: kết quả đã được nói rõ bằng chữ, và một sơ đồ luồng đủ cho phần giải thích.
Mọi đoạn code và thông báo lỗi trong bài đã chạy thử trên Angular 22.3. Các trường front-matter mới (`api`, `goal`, `requires`, `kind: task`) cần course-shell hỗ trợ trước (việc S1–S5 ở mục 5.4 của `course-shell/REVAMP_PLAN.md`).

---

## A. Bài học

````markdown
---
slug: signal
title: "Store data that can change"
api: ["signal()"]
topic: interactive
kind: task
goal: "Create a signal, show its value on the page, and change it when the user clicks."
requires: [interpolation, event-binding]
aliases: [signals-in-templates]
summary: "Keep a value that changes in a signal, and every place that shows it updates by itself."
tags: [signals, state]
related: [computed, event-object]
---
## Why you need it

Your café's menu page lists the drinks. Now you want a line at the top that says how many
drinks the customer has picked. It starts at 0, and every time they press **Add**, it goes up by one.

To do that, Angular needs two things: a place to keep the number, and a way to know when the number
changes, so it can redraw that line. A **signal** gives you both.

> **Signal:** a box that holds one value. When you put a new value in the box, Angular updates
> every part of the page that shows it.

## Try it

**Step 1. Create the signal.** Open `src/app/menu/menu.ts` and add a `count` field:

```typescript
// src/app/menu/menu.ts
import { Component, signal } from '@angular/core';   // ①

@Component({
  selector: 'app-menu',
  templateUrl: './menu.html',
})
export class Menu {
  protected readonly count = signal(0);              // ②

  addDrink(): void {
    this.count.update(n => n + 1);                   // ③
  }
}
```

① Import `signal` from Angular, the same way you import `Component`.
② `signal(0)` makes a box that starts with the value `0`. The box is stored in the field `count`.
③ `update()` takes the current value (`n`) and returns the new one (`n + 1`).

**Step 2. Show it and connect the button.** In the template, read the value by *calling* the signal,
with parentheses:

```html
<!-- src/app/menu/menu.html -->
<p>Drinks in your order: {{ count() }}</p>
<button (click)="addDrink()">Add a drink</button>
```

**Result:** the page shows *Drinks in your order: 0*. Click **Add a drink** twice and it shows
*Drinks in your order: 2*. You never told Angular to redraw the page: changing the signal did that.

## How it works

A signal does three things:

| You want to | Write | What happens |
|---|---|---|
| read the value | `count()` | gives you the number, for example `0` |
| replace the value | `count.set(5)` | the box now holds `5` |
| change it based on the old value | `count.update(n => n + 1)` | `0` becomes `1` |

When the template reads `count()`, Angular notes that this line of the page depends on `count`.
When you call `set()` or `update()`, Angular updates that line, and only that line.

```flow
click: Click on Add | runs addDrink() @amber
box: count | signal, now 1 @primary
page: The page | shows "Drinks in your order: 1" @green
click -> box: update()
box -> page: redraws this line
```

## Common mistakes

- **The page shows `[Signal (count): 0]` instead of `0`.** You wrote `{{ count }}`. That shows the box,
  not what is inside it. The terminal also warns *NG8109: count is a function and should be invoked*.
  Add the parentheses: `{{ count() }}`.
- **TypeScript says `Operator '+' cannot be applied`.** You wrote `this.count.set(this.count + 1)`.
  `count` is the box, so read the number first: `this.count.set(this.count() + 1)`. Shorter:
  `this.count.update(n => n + 1)`.

## Recap

- `signal(0)` creates a box that holds a value that can change.
- Read the value with parentheses: `count()`.
- Change it with `set()` or `update()`, and the page follows by itself.
````

---

## B. Đã đổi gì so với bài cũ, và vì sao

| Bài cũ (`signal.md`) | Bài mới | Lý do |
|---|---|---|
| Tiêu đề `signal()` | "Store data that can change", chip `signal()` | Tiêu đề nói người học làm được gì; tên API vẫn hiện ở chip và vẫn tìm kiếm được |
| Mở bằng định nghĩa: "`signal(initial)` holds a value…" | Mở bằng một việc cụ thể ở quán cà phê (đếm số đồ uống) | Người mới cần biết *vì sao* trước *là gì* |
| "It is a *getter function*", "records whoever is running right now depends on this signal" | "a box that holds one value", cách theo dõi phụ thuộc chỉ còn 2 câu ở phần How it works | Bỏ thuật ngữ chưa học (getter, consumer, dependency) khỏi phần mở đầu |
| Nhắc `computed()`, `effect()`, "re-check the whole tree", `Object.is`, `.mutate()`, `asReadonly()` | Không nhắc | Đều là khái niệm chưa học hoặc không cần với người mới. `Object.is` và generic chuyển sang bài 5.7 và 15.1; `asReadonly` sang 9.3 |
| Mục *Go deeper* (generic `signal<User \| null>`, `readonly`, so sánh giá trị) | Bỏ mục này ở Chặng 1 | Mỗi bài chỉ một ý; chi tiết nâng cao nằm ở bài sau, không nhồi vào bài nhập môn |
| Ví dụ `Counter` riêng lẻ, không ghi tên file, không cho thấy kết quả | Ví dụ trong bối cảnh quán cà phê, có tên file, chú thích ①②③ và dòng **Result** ghi đúng chữ hiện trên trang | Người học thấy code chạy ra cái gì và nằm ở đâu trong project |
| `(click)="count.update(n => n + 1)"` viết thẳng trong template | Gọi method `addDrink()` | Arrow function trong template bị Angular 20.3 từ chối (*Parser Error: Unexpected token >*) nhưng chạy trên 22.3. Gọi method thì chạy trên mọi phiên bản, và giữ logic trong class |
| Watch out: "`if (count > 0)` is always a bug", "There is no `.mutate()`" | Common mistakes viết theo *triệu chứng → nguyên nhân → cách sửa*, kèm đúng chữ người học sẽ thấy (`[Signal (count): 0]`, NG8109, TS2365) | Người học tìm theo cái họ thấy trên màn hình, không theo tên khái niệm |
| Ba lần nói cùng một ý: `summary`, *In one line*, *Remember* | `summary` là lời hứa của bài, phần mở là vấn đề, *Recap* là 3 việc làm được | Bớt lặp, dành chỗ cho giải thích và ví dụ |

Các chi tiết trong bài đã chạy thử trên một project Angular 22.3 tạo bằng `ng new`: bộ đếm tăng sau mỗi
lần bấm; `{{ count }}` hiện `[Signal (count): 0]` kèm cảnh báo NG8109; `this.count + 1` báo
*TS2365: Operator '+' cannot be applied to types 'WritableSignal<number>' and 'number'*.
