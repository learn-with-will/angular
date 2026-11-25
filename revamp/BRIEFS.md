# Briefs: 13 bài thí điểm của khóa Angular

Bước R4 (mục 6.3 và mục 7 của `course-shell/REVAMP_PLAN.md`). Slug, `kind`, `aliases` lấy từ [OUTLINE.md](OUTLINE.md).

Mục đích: chốt giọng văn và khuôn bài trước khi làm 185 bài còn lại. Viết đủ 13 bài, 16 câu quiz (8 mỗi chương),
rồi đưa chủ khóa duyệt.

Các chi tiết đánh dấu ✅ đã chạy thử ngày 2026-11-20 trên Angular CLI 22.3.0, Node 24.22.1, Windows.
Chi tiết đánh dấu ⚠️ **phải chạy thử lại** trước khi đưa vào bài.

## 1. Chương 1 · Start here: your first Angular app

**1.1 What is Angular?** · `what-is-angular` · concept · requires: — 
- *Goal:* Explain what Angular is for and what you will build in this course.
- *Why you need it:* bạn muốn làm một trang đặt đồ uống cho quán cà phê: xem menu, thêm vào giỏ, thấy tổng tiền.
  Làm bằng HTML và JavaScript thuần thì phải tự lo rất nhiều việc.
- *How it works:* single-page app là gì (một câu, lời thường); Angular gồm những phần nào (bảng ngắn: phần → làm
  gì; được phép vì đây là so sánh nhiều thứ); khóa học có 3 chặng, cuối Chặng 1 bạn có trang menu kèm giỏ hàng.
  Định nghĩa ngắn "component" (một câu) vì bài này phải nhắc tới nó.
- *Common mistakes:* nhầm Angular với AngularJS; làm theo hướng dẫn cũ dùng `NgModule`, `*ngIf`.
- Bỏ: đoạn code component ở bài cũ (người học chưa đọc được TypeScript), chuyện lịch phát hành.

**1.2 Install the tools** · `install-the-tools` · task · requires: `what-is-angular`
- *Goal:* Install Node.js, the Angular CLI and an editor, and check that they work.
- *Try it:* (1) cài Node.js; `node -v` phải ra một phiên bản Angular CLI 22.3 chấp nhận: ✅ `^22.22.3 || ^24.15.0 || >=26.0.0`
  (lấy từ `engines` của `@angular/cli` 22.3.0); (2) `npm install -g @angular/cli`; (3) `ng version` ✅ in ra
  "Angular CLI : 22.3.0", "Node.js : …", "Package Manager : npm …"; (4) VS Code và extension Angular Language Service.
- *How it works:* sơ đồ `flow`: Node.js → npm → Angular CLI → your project (mỗi hộp một dòng phụ: nó làm gì).
- *Common mistakes:* ⚠️ Windows PowerShell báo không chạy được `ng.ps1` vì chính sách chạy script (chạy thử trên
  một máy Windows mới để lấy đúng câu lỗi và cách sửa); ⚠️ phiên bản Node quá cũ (lấy đúng câu báo lỗi của CLI).

**1.3 Create and run your first app** · `ng-new` · task · requires: `install-the-tools`
- *Goal:* Create a new project with `ng new` and open it in the browser.
- *Try it:* (1) `ng new cafe`; trả lời các câu hỏi ✅ (theo schema của CLI 22.3): "Which stylesheet system would you
  like to use?" → CSS; "Do you want to enable Server-Side Rendering (SSR) and Static Site Generation
  (SSG/Prerendering)?" → No; "Which AI tools should Angular integrate with?" → None. ⚠️ chạy `ng new` ở chế độ hỏi
  đáp một lần để chép đúng thứ tự và chữ hiện ra. (2) `cd cafe`, `ng serve`; ✅ terminal in dòng `Local: http://localhost:4200/`.
  (3) mở trình duyệt. **Result** ✅: trang có dòng "Hello, <tên project>" và "Congratulations! Your app is
  running. 🎉" (đã thấy "Hello, angular-cafe" với project tên `angular-cafe`; ⚠️ kiểm lại với tên `cafe`).
  (4) dừng server bằng Ctrl+C.
- *How it works:* `ng serve` dựng app và tự tải lại trang mỗi khi bạn lưu file. Dữ liệu của bạn không đi đâu cả: mọi
  thứ chạy trên máy bạn.
- *Common mistakes:* ⚠️ cổng 4200 đang bận; ⚠️ chạy `ng serve` ở ngoài thư mục project (lấy đúng câu báo lỗi).
- Có sẵn ảnh chụp trang chào nếu muốn dùng: `angular-pilot/content/images/first-app-welcome.jpg` (không bắt buộc).

**1.4 Tour the files in your project** · `project-structure` · task · requires: `ng-new`
- *Goal:* Find the files you will edit most, and know what each one is for.
- *Try it:* mở project trong VS Code. Danh sách file ✅ do CLI 22.3 tạo: `src/index.html`, `src/main.ts`,
  `src/styles.css`, `src/app/app.ts`, `src/app/app.html`, `src/app/app.css`, `src/app/app.config.ts`,
  `src/app/app.routes.ts`, `src/app/app.spec.ts`, `public/favicon.ico`, `angular.json`, `package.json`,
  `tsconfig.json`, `tsconfig.app.json`, `tsconfig.spec.json`, `.vscode/` (3 file), `.editorconfig`, `.gitignore`,
  `.prettierrc`, `README.md`, `node_modules/`.
- *How it works:* **một** hình duy nhất: cây thư mục dạng khối `text` có chú thích ngắn bên phải. Không thêm bảng
  lặp lại cây (lỗi của bài cũ). Nói rõ 3 file sẽ sửa nhiều nhất trong Chặng 1: `app.html`, `app.ts`, `app.css`.
- *Common mistakes:* sửa nhầm file trong `node_modules`; xóa `app.config.ts` vì tưởng không cần.

**1.5 How your app starts** · `how-your-app-starts` · concept · requires: `project-structure`
- *Goal:* Follow the path from `index.html` to the first component on the screen.
- *How it works:* sơ đồ `sequence` (trình duyệt → `index.html` → `main.ts` → `App`). Code ✅:
  `index.html` có `<app-root></app-root>`; `main.ts` là `bootstrapApplication(App, appConfig).catch((err) => console.error(err));`;
  `app.config.ts` có `provideBrowserGlobalErrorListeners()` và `provideRouter(routes)`; `app.ts` có
  `selector: 'app-root'`, `templateUrl: './app.html'`. Giải thích "selector" bằng lời thường: tên thẻ HTML mà
  component thay thế.
- Không giải thích provider, router; chỉ nói "chương 9 và 10 sẽ dùng file này".

**1.6 Make your first change** · `first-change` · task · requires: `how-your-app-starts`
- *Goal:* Change the page, read a warning and an error, and fix them.
- *Try it:* (1) xóa hết nội dung `app.html` (file mẫu ✅ dài 344 dòng), thay bằng `<h1>Café Angular</h1>` và một
  đoạn `<p>`; lưu. **Result** ✅: trang tự tải lại và hiện tiêu đề mới.
  (2) Terminal hiện cảnh báo ✅ `NG8113: All imports are unused`, chỉ vào `imports: [RouterOutlet]` trong `app.ts`,
  vì bạn đã xóa thẻ `<router-outlet />` khỏi template. Sửa: bỏ `RouterOutlet` khỏi `imports` và dòng `import` tương ứng.
  (3) Cố ý gõ sai thẻ đóng: `<h1>Café Angular</h2>`. **Result** ✅: trình duyệt hiện khung lỗi
  `NG5002: Unexpected closing tag "h2". It may happen when the tag has already been closed by another tag.`
  kèm đường dẫn `src/app/app.html:1:16`; terminal in cùng lỗi. Sửa lại thẻ, khung lỗi tự biến mất.
- *How it works:* đọc một thông báo lỗi: mã lỗi (`NG5002`), câu mô tả, file, dòng, cột. Cảnh báo không làm hỏng
  trang; lỗi thì có.
- Có sẵn ảnh chụp khung lỗi nếu muốn dùng: `content/images/first-error.jpg` (không bắt buộc).

## 2. Chương 5 · Make the page interactive

Bối cảnh chung của chương: component `Menu` (đã có từ Chương 3–4) có mảng `drinks` (`Espresso $3`, `Cappuccino $4`,
`Latte $4`, `Mocha $5`) hiện bằng `@for (drink of drinks; track drink.id)`; kiểu dữ liệu
`interface Drink { id: number; name: string; price: number; }` ở `src/app/drink.ts`.

**5.1 Run code when the user clicks** · `event-binding` · task · requires: `for-block`
- *Goal:* Call a method of your component when the user clicks a button.
- *Try it:* thêm `<button (click)="add(drink)">Add</button>` vào mỗi thẻ đồ uống; method `add(drink: Drink)` ghi
  `console.log('Added', drink.name)`. **Result** ✅: bấm Add ở Latte, console in `Added Latte`.
- *How it works:* `(click)="…"` nghĩa là "khi có sự kiện click, chạy câu lệnh này". Sơ đồ `sequence`: người dùng →
  nút → template → method `add()`. Nhắc: giữ câu lệnh trong template ngắn, logic đặt trong method.
- *Common mistakes:* viết `(click)="add"` (thiếu ngoặc, không gọi gì) ⚠️ chạy thử để lấy kết quả thật; mở console
  ở đâu trong trình duyệt.

**5.2 Store data that can change: `signal()`** · `signal` · task · requires: `interpolation`, `event-binding` ·
aliases: `signals-in-templates`
- Đã có bản viết hoàn chỉnh: [SAMPLE_LESSON.md](SAMPLE_LESSON.md). Sửa cho khớp bối cảnh chương: dùng method
  `add(drink)` có sẵn từ 5.1 thay cho `addDrink()`.
- Dữ liệu thật ✅: sau 2 lần bấm, trang hiện "Drinks in your order: 2"; `{{ count }}` hiện `[Signal (count): 0]`
  và terminal cảnh báo `NG8109: count is a function and should be invoked: count()`;
  `this.count.set(this.count + 1)` báo `TS2365: Operator '+' cannot be applied to types 'WritableSignal<number>' and 'number'.`

**5.3 Read what the user typed** · `event-object` · task · requires: `signal`
- *Goal:* Read the text of an input field with `$event` and store it in a signal.
- *Try it:* `<label>Your name <input (input)="setCustomer($event)" /></label>`; method đọc
  `const input = event.target as HTMLInputElement;` rồi `this.customer.set(input.value)`; hiện
  `@if (customer()) { <p>Order for {{ customer() }}</p> }`. **Result** ✅: gõ "Mai" thì trang hiện "Order for Mai"
  ngay khi gõ.
- *How it works:* `$event` là thông tin về sự kiện; `event.target` là phần tử đã phát ra nó. Giải thích
  `as HTMLInputElement` bằng một câu: "báo cho TypeScript biết phần tử này là một ô nhập, để nó cho đọc `.value`".
- *Common mistakes:* ⚠️ bỏ `as HTMLInputElement` rồi đọc `event.target.value` (chạy thử để lấy đúng lỗi TypeScript).

**5.4 React to the Enter key** · `key-event-modifiers` · task · requires: `event-object`
- *Goal:* Run code only when the user presses Enter in a field.
- *Try it:* `<label>Promo code <input (keyup.enter)="applyPromo($event)" /></label>`; method lưu
  `input.value.trim().toUpperCase()` vào signal `promo`; hiện `Code {{ promo() }} applied`.
  **Result** ✅: gõ "spring" chưa có gì xảy ra; nhấn Enter thì hiện "Code SPRING applied".
- *How it works:* `(keyup.enter)` = sự kiện `keyup` nhưng chỉ khi phím là Enter. Bảng nhỏ vài phím hay dùng chỉ
  khi đã chạy thử từng phím ⚠️.
- *Common mistakes:* dùng `(keyup)` rồi tự kiểm tra `event.key` (dài và dễ sai); ⚠️ dùng `(keydown.enter)` hay
  `(keyup.enter)` khác nhau thế nào (chạy thử trước khi viết).

**5.5 Update lists and objects in a signal** · `signal-lists` · task · requires: `signal`, `for-block` ·
aliases: `pitfall-mutating-signal-array`
- *Goal:* Keep a list in a signal and add items by replacing the list.
- *Try it:* `protected readonly cart = signal<Drink[]>([]);` (giải thích `<Drink[]>`: báo trước trong hộp sẽ là một
  danh sách đồ uống, vì một mảng rỗng tự nó không nói được điều đó); `add(drink)` dùng
  `this.cart.update(items => [...items, drink]);` (giải thích `...items`: chép các món cũ vào một mảng mới, rồi
  thêm món mới vào cuối); hiện danh sách bằng `@for (item of cart(); track $index)` và "Drinks in your order:
  {{ cart().length }}". **Result** ✅: bấm Add ở Cappuccino rồi Latte, danh sách có 2 món.
- *How it works:* signal chỉ biết giá trị thay đổi khi bạn gọi `set()` hoặc `update()`. Ví dụ trước/sau trong một
  khối code: `this.cart().push(drink)` (Before) và `this.cart.update(items => [...items, drink])` (After).
- *Common mistakes:* **nói đúng sự thật đã chạy thử** ✅: dùng `push()` trong hàm xử lý click thì số món trên trang
  *vẫn* tăng, nên lỗi này khó thấy; chỗ hỏng thật xuất hiện ở bài sau, khi một giá trị tính từ giỏ hàng không cập
  nhật. Không được viết "trang không đổi gì" (bài cũ viết sai như vậy).

**5.6 Calculate values from other values: `computed()`** · `computed` · task · requires: `signal-lists`
- *Goal:* Create values such as a count and a total that update by themselves.
- *Try it:* `count = computed(() => this.cart().length)`; `total = computed(() => this.cart().reduce((sum, drink) => sum + drink.price, 0))`
  (giải thích `reduce` bằng một câu: cộng dồn từng món vào `sum`, bắt đầu từ 0). **Result** ✅: thêm Cappuccino,
  Latte, Mocha thì hiện "3 drinks", "$13".
- *How it works:* sơ đồ `flow`: `cart` → `count`, `cart` → `total` → trang. `computed` chỉ tính lại khi `cart` đổi,
  và bạn không bao giờ `set()` nó.
- *Common mistakes:* ✅ thêm món bằng `push()`: trang hiện "Drinks in your order: 2, total $0", tức số món tăng nhưng
  tổng tiền đứng yên, vì `computed` không được báo rằng giỏ đã đổi. Có sẵn ảnh chụp đúng trạng thái này:
  `content/images/computed-stale-total.jpg` (không bắt buộc). ⚠️ gọi `.set()` trên một computed (chạy thử lấy lỗi).

**5.7 Build it: add to cart with a live total** · `build-cart-total` · build · requires: `event-binding`, `signal`,
`key-event-modifiers`, `computed`
- *Goal:* Build a working cart with a name field, a promo code, a live total and a Clear button.
- *What you'll build:* tả bằng chữ (hoặc dùng `content/images/cafe-cart.jpg` nếu muốn): ô "Your name", ô "Promo code",
  menu 4 món có nút Add, khung "Your order for <tên>" liệt kê các món, số món, tổng phụ, dòng giảm giá, tổng, nút
  "Clear order".
- *Steps:* (1) signals `cart`, `customer`, `promo`; (2) computed `count`, `subtotal`,
  `discount = computed(() => this.promo() === 'SPRING' && this.count() > 0 ? 1 : 0)`, `total = subtotal - discount`;
  (3) methods `add`, `clear` (`this.cart.set([])`), `setCustomer`, `applyPromo`; (4) template.
- *Check your work* ✅: nhập tên "Mai", mã "spring" + Enter, thêm Cappuccino, Latte, Mocha → "Your order for Mai",
  "3 drinks $13", "Code SPRING -$1", "Total $12". Bấm "Clear order" → "Nothing yet. Pick a drink."
- *Solution:* code đầy đủ, chia thành các khối ≤ 25 dòng (class 2 khối, template 1–2 khối). Code này đã chạy được
  ✅ trong `learning-portal/angular-cafe/src/app/menu/` (ngày lập); chép từ đó rồi kiểm tra lại.

## 3. Thuật ngữ cho `glossary.json` (Chương 1 và 5)

| Thuật ngữ | `definedIn` |
|---|---|
| framework, single-page app, component, template | `what-is-angular` |
| Node.js, npm, Angular CLI, terminal | `install-the-tools` |
| project, dev server | `ng-new` |
| selector, bootstrap | `how-your-app-starts` |
| error message, warning | `first-change` |
| event, event binding, method | `event-binding` |
| signal | `signal` |
| `$event` | `event-object` |
| spread (`...`) | `signal-lists` |
| computed signal | `computed` |

## 4. Duyệt thí điểm

1. Chạy `angular-pilot-dev` (cổng 4203). Kiểm tra 13 bài theo checklist mục 4.12 và bảng kiểm tra trình duyệt ở bước R8 của `course-shell/REVAMP_PLAN.md`.
2. Đưa chủ khóa link và nhờ đọc ít nhất: 1.1, 1.6, 5.2, 5.5, 5.7. Nếu có thể, nhờ 1–2 người mới học Angular đọc
   1.1 → 1.6 và ghi lại chỗ họ dừng lại hay hỏi.
3. Ghi mọi góp ý vào `revamp/FEEDBACK.md` (ngày, bài, góp ý, cách xử lý).
4. Góp ý nào là quy tắc chung (giọng văn, độ dài, cách giải thích) thì sửa vào mục 4 của `course-shell/REVAMP_PLAN.md`, rồi sửa lại 13 bài theo quy tắc mới.

**Xong khi:** chủ khóa đồng ý giọng văn và khuôn bài; các quy tắc đã cập nhật.
