---
slug: drag-and-drop
title: "Drag and drop"
topic: cdk
kind: task
summary: "Let users reorder a list and move items between lists with the CDK's cdkDropList and cdkDrag, and update signal state from the drop event."
goal: "Build a sortable list and two connected lists with the CDK, and update the lists immutably when an item is dropped."
requires: [virtual-scrolling]
aliases: [cdk-drag-drop]
api: ["cdkDrag", "cdkDropList", "moveItemInArray()"]
tags: [cdk, drag-and-drop]
related: [virtual-scrolling, immutable-updates]
---
## Why you need it

> **Key idea:** the CDK handles the **dragging**; your code decides what the **drop** means.

The barista screen shows a queue of drinks to make. The barista wants to reorder the queue by dragging,
and to drag a finished drink into a "Ready" column. Building drag and drop yourself means mouse and
touch events, a preview that follows the pointer, a gap that opens where the item will land, and
scrolling. The CDK does all of that. You only update your lists when the item is dropped.

## Try it

```typescript
// src/app/barista/queue.ts
import { CdkDrag, CdkDragDrop, CdkDropList, moveItemInArray } from '@angular/cdk/drag-drop';

@Component({
  selector: 'app-queue',
  imports: [CdkDropList, CdkDrag],
  template: `
    <div cdkDropList (cdkDropListDropped)="drop($event)" class="list">   <!-- ① -->
      @for (drink of queue(); track drink) {
        <div cdkDrag class="item">{{ drink }}</div>                     <!-- ② -->
      }
    </div>
  `,
})
export class Queue {
  protected readonly queue = signal(['Latte', 'Mocha', 'Espresso']);

  protected drop(event: CdkDragDrop<string[]>): void {
    const list = [...this.queue()];                                      // ③
    moveItemInArray(list, event.previousIndex, event.currentIndex);
    this.queue.set(list);
  }
}
```

① `cdkDropList` marks the container. `cdkDropListDropped` fires when an item is dropped in it.
② `cdkDrag` makes each item draggable.
③ `moveItemInArray` moves an item **in place**, so copy the list first, then `set` the copy.

**Result:** in a test, dragging *Latte* below *Espresso* produced `["Mocha","Espresso","Latte"]`.

The drop event tells you what happened:

| Property | Meaning |
|---|---|
| `previousIndex` | where the item was |
| `currentIndex` | where it was dropped |
| `previousContainer` | the list it came from |
| `container` | the list it was dropped in |

## Two connected lists

> **Key idea:** **connect** the lists, then **transfer** the item when it changes lists.

```html
<!-- src/app/barista/board.html -->
<div cdkDropList #queueList="cdkDropList" id="queue" [cdkDropListData]="queue()"
     [cdkDropListConnectedTo]="[readyList]" (cdkDropListDropped)="drop($event)">   <!-- ① -->
  @for (drink of queue(); track drink) { <div cdkDrag>{{ drink }}</div> }
</div>
<div cdkDropList #readyList="cdkDropList" id="ready" [cdkDropListData]="ready()"
     [cdkDropListConnectedTo]="[queueList]" (cdkDropListDropped)="drop($event)">
  @for (drink of ready(); track drink) { <div cdkDrag>{{ drink }}</div> }
</div>
```

① `cdkDropListConnectedTo` lists the containers an item may move to. `cdkDropListData` attaches each
list's data, so the event can hand it back.

```typescript
// src/app/barista/board.ts (inside the class)
protected drop(event: CdkDragDrop<string[]>): void {
  if (event.previousContainer === event.container) {
    const list = [...event.container.data];
    moveItemInArray(list, event.previousIndex, event.currentIndex);
    this.setList(event.container.id, list);
  } else {
    const from = [...event.previousContainer.data];
    const to = [...event.container.data];
    transferArrayItem(from, to, event.previousIndex, event.currentIndex);   // ①
    this.setList(event.previousContainer.id, from);
    this.setList(event.container.id, to);
  }
}

private setList(id: string, list: string[]): void {
  (id === 'queue' ? this.queue : this.ready).set(list);
}
```

① `transferArrayItem` removes the item from one array and inserts it into the other, both in place.

**Result:** in a test, dragging *Mocha* to the Ready column produced a queue of `["Espresso","Latte"]`
and a ready list of `["Mocha"]`.

## Styling the drag

While dragging, the CDK adds CSS classes you can style in the component:

| Class | On |
|---|---|
| `.cdk-drag-preview` | the copy that follows the pointer |
| `.cdk-drag-placeholder` | the gap where the item will land |
| `.cdk-drag-animating` | an item moving to its final place |

> **You might think:** dropping the item updates your array by itself.
>
> **Actually:** the CDK only moves the element while dragging. If `drop` does not change your data, the
> item jumps back when released.

## Common mistakes

- **The item jumps back after the drop.** `drop` does not update the list, or `cdkDropListDropped` is
  missing. Update the data.
- **The list does not update on screen.** `moveItemInArray` changed the signal's own array in place.
  Copy, move, then `set`.
- **Items cannot leave their list.** The lists are not connected. Add `cdkDropListConnectedTo`.

## Recap

- `cdkDropList` marks a container, `cdkDrag` makes an item draggable.
- `cdkDropListDropped` gives `previousIndex`, `currentIndex` and both containers.
- `moveItemInArray` and `transferArrayItem` change arrays in place: copy first, then `set` signals.
- Connect lists with `cdkDropListConnectedTo` to move items between them.

**You have finished the CDK chapter.** Next, chapter 19 renders pages on the server.
