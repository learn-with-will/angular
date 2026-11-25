# Outline: Angular

Course pack của khóa Angular, theo định dạng chuẩn ở mục 6.2 của `course-shell/REVAMP_PLAN.md`.
Đây là **nguồn duy nhất** cho chương, thứ tự bài, slug, loại bài và alias. `topics.json` sinh từ file này.

- Nguồn cũ: 212 bài (bites) ở commit `e64f8dc` của repo `angular`. Mọi slug cũ đều có mặt ở cột `from` (đã kiểm bằng script).
- Bối cảnh ví dụ: một quán cà phê (đồ uống, giá, giỏ hàng, đơn hàng). Các bài *Build it* hướng dẫn người học tự làm dần một app đặt đồ uống trên máy của họ.
- Tổng: 3 chặng, 31 chương, 198 bài, trong đó 13 bài mới.

**Cột `from`:** slug bài cũ cung cấp nội dung; "(phần …)" nghĩa là chỉ lấy một phần. **Cột `aliases`:** slug cũ sẽ chuyển hướng về bài này. **Cột `notes`:** thao tác (Mới / Gộp / Tách / Viết lại / Chuyển) và, ở Chặng 1, việc người học làm được sau bài.

---

## Chặng · Foundations (Nền tảng)

`track: foundations` · `level: beginner` · blurb: From install to a working menu page with a cart.

Người học biết HTML, CSS và JavaScript cơ bản, chưa dùng framework nào. Hết chặng này, họ có một trang
menu quán cà phê kèm giỏ hàng, chạy trên máy của mình. Chặng này học **theo đúng thứ tự**.

### Chương 1 · Start here: your first Angular app

`topic: start-here` · blurb: Install the tools, create your first app, and make your first change.

Mục tiêu chương: cài công cụ, tạo app, chạy app và sửa được dòng đầu tiên.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 1.1 | What is Angular? | `what-is-angular` | concept | — | `what-is-angular` | Viết lại; sau bài: nói Angular dùng để làm gì và khóa này sẽ xây gì |
| 1.2 | Install the tools | `install-the-tools` | task | — | (phần đầu `ng-new`) | Mới; sau bài: cài Node.js, Angular CLI, VS Code và kiểm tra phiên bản |
| 1.3 | Create and run your first app | `ng-new` | task | — | `ng-new` | Gộp (thêm phần `ng serve` của `ng-serve-and-build`); sau bài: tạo project bằng `ng new` và mở nó ở `localhost:4200` |
| 1.4 | Tour the files in your project | `project-structure` | task | — | `project-structure` | Viết lại (bỏ bảng lặp lại cây thư mục); sau bài: biết 5 file bạn sẽ sửa thường xuyên |
| 1.5 | How your app starts | `how-your-app-starts` | concept | — | (phần cuối `project-structure`) | Tách; sau bài: lần theo `index.html` → `main.ts` → `app.config.ts` → `App` |
| 1.6 | Make your first change | `first-change` | task | — | — | Mới; sau bài: sửa template, xem trang tự tải lại, đọc một thông báo lỗi |

### Chương 2 · Just enough TypeScript

`topic: typescript-basics` · blurb: Read the TypeScript you will see in every Angular file.

Mục tiêu chương: đọc được một class component mà không bị cú pháp TypeScript làm rối.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 2.1 | Why Angular uses TypeScript | `types-erased-at-runtime` | concept | — | `types-erased-at-runtime` (phần cơ bản) | Chuyển (architecture), viết lại; sau bài: giải thích TypeScript bắt lỗi trước khi chạy, và kiểu biến mất khi chạy |
| 2.2 | Describe your data with types | `describe-your-data` | task | — | `interface-type-class`, `inference-boundaries` (phần cơ bản) | Gộp, chuyển (architecture); sau bài: viết `interface Drink { … }` và để TypeScript tự suy kiểu |
| 2.3 | Classes, fields and `this` | `classes-and-this` | task | — | — | Mới; sau bài: đọc field, method, `private`/`protected`/`readonly` trong một class |
| 2.4 | Imports, exports and decorators | `imports-and-decorators` | task | — | — | Mới; sau bài: hiểu `import { … }` và `@Component({ … })` là gì |

### Chương 3 · Components: the building blocks

`topic: components` · blurb: Create components, put them inside each other, and style them.

Mục tiêu chương: tạo component, lồng component vào nhau, tạo kiểu cho từng component.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 3.1 | What is a component? | `component-decorator` | concept | — | `component-decorator` | Viết lại; sau bài: chỉ ra 3 phần của component: class, template, styles |
| 3.2 | Create a component with the CLI | `ng-generate` | task | — | `ng-generate` | Chuyển (getting-started); sau bài: dùng `ng generate component` và biết nó tạo ra file gì |
| 3.3 | Use a component inside another | `using-components` | task | — | `using-components` | Viết lại; sau bài: đặt `<app-drink-card>` trong một component khác |
| 3.4 | Style a component | `component-styles` | task | — | `component-styles` | Viết lại; sau bài: viết CSS chỉ áp cho component của mình |
| 3.5 | Build it: the drink card | `build-drink-card` | build | — | — | Mới; sau bài: dựng thẻ đồ uống đầu tiên của Café app |

### Chương 4 · Show data on the page

`topic: show-data` · blurb: Put values on the page, show or hide parts, and repeat lists.

Mục tiêu chương: đưa dữ liệu từ class lên trang, ẩn hiện và lặp danh sách.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 4.1 | Show a value with `{{ }}` | `interpolation` | task | — | `interpolation` | Viết lại; sau bài: in tên và giá đồ uống ra trang |
| 4.2 | What you can write inside `{{ }}` | `template-expressions` | task | — | `template-expressions` | Viết lại; sau bài: biết biểu thức nào được phép, cái nào không |
| 4.3 | Set element properties with `[ ]` | `property-binding` | task | — | `property-binding` | Viết lại; sau bài: đặt `src` của ảnh, `disabled` của nút từ dữ liệu |
| 4.4 | Add CSS classes and styles from data | `class-and-style-binding` | task | — | `class-and-style-binding` | Viết lại; sau bài: tô màu thẻ "hết hàng" bằng `[class.sold-out]` |
| 4.5 | Show something only when it applies: `@if` | `if-block` | task | — | `if-block` | Viết lại; sau bài: hiện nhãn "New" khi đồ uống mới |
| 4.6 | Show a list: `@for` | `for-block` | task | — | `for-block` (+ ý cơ bản của `track-expressions`) | Viết lại; sau bài: lặp ra cả menu, có `track` (theo id, hoặc `$index` khi không có id) và trạng thái rỗng |
| 4.7 | Pick one of many views: `@switch` | `switch-block` | task | — | `switch-block` | Viết lại; sau bài: hiện biểu tượng theo loại đồ uống |
| 4.8 | Build it: the menu page | `build-menu-page` | build | — | — | Mới; sau bài: dựng trang menu đầy đủ từ một mảng dữ liệu |

### Chương 5 · Make the page interactive

`topic: interactive` · blurb: Store data that changes and respond to clicks and typing.

Mục tiêu chương: lưu dữ liệu thay đổi được, phản hồi khi người dùng bấm hoặc gõ.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 5.1 | Run code when the user clicks | `event-binding` | task | — | `event-binding` | Chuyển (templates); sau bài: gắn `(click)` vào nút và gọi một method của class |
| 5.2 | Store data that can change: `signal()` | `signal` | task | `signals-in-templates` | `signal`, `signals-in-templates` | Gộp (bản mẫu: [SAMPLE_LESSON.md](SAMPLE_LESSON.md)); sau bài: tạo signal, hiện nó trên trang và đổi nó khi bấm nút |
| 5.3 | Read what the user typed | `event-object` | task | — | `event-object` | Chuyển (templates); sau bài: lấy giá trị ô nhập qua `$event` |
| 5.4 | React to the Enter key | `key-event-modifiers` | task | — | `key-event-modifiers` | Chuyển (templates); sau bài: dùng `(keyup.enter)` |
| 5.5 | Update lists and objects in a signal | `signal-lists` | task | `pitfall-mutating-signal-array` | `pitfall-mutating-signal-array` | Viết lại từ "lỗi" thành "cách làm đúng"; sau bài: lưu giỏ hàng là một mảng trong signal và thêm món bằng cách thay mảng mới |
| 5.6 | Calculate values from other values: `computed()` | `computed` | task | — | `computed` | Viết lại (mục Common mistakes: `push()` làm tổng tiền đứng yên); sau bài: tính số món và tổng tiền giỏ hàng tự động |
| 5.7 | Build it: add to cart with a live total | `build-cart-total` | build | — | — | Mới; sau bài: nút Add, số lượng và tổng tiền chạy thật |

### Chương 6 · Components working together

`topic: components-together` · blurb: Pass data into a component and send events back out.

Mục tiêu chương: chia trang thành component cha và con, truyền dữ liệu hai chiều.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 6.1 | Pass data into a component: `input()` | `input` | task | — | `input` | Viết lại; sau bài: truyền một đồ uống vào thẻ con |
| 6.2 | Tell the parent something happened: `output()` | `output` | task | `pitfall-mutating-inputs` | `output` (+ `pitfall-mutating-inputs` thành mục Common mistakes) | Gộp; sau bài: báo "đã bấm Add" từ con lên cha |
| 6.3 | Two-way binding between components: `model()` | `two-way-binding` | task | — | `two-way-binding` (phần `model()`) | Viết lại; sau bài: làm ô chọn số lượng đồng bộ hai chiều |
| 6.4 | Pass HTML into a component: `<ng-content>` | `content-projection` | task | — | `content-projection` | Viết lại; sau bài: làm một khung `<app-panel>` nhận nội dung từ ngoài |
| 6.5 | Which way should data flow? | `component-communication` | concept | — | `component-communication` | Viết lại; sau bài: chọn input, output, model hay service theo quan hệ hai component |
| 6.6 | Build it: the cart panel | `build-cart-panel` | build | — | — | Mới; sau bài: tách giỏ hàng thành component riêng nối với menu |

---

## Chặng · Building real apps (Xây ứng dụng thật)

`track: real-apps` · `level: intermediate` · blurb: Pages, services, forms and data from a server.

Hết chặng này, Café app có nhiều trang, lấy menu từ API, giỏ hàng dùng chung và form thanh toán.
Nên học theo thứ tự, nhưng chương 7–8 và 11 có thể đảo.

### Chương 7 · Format values with pipes

`topic: pipes` · blurb: Show prices, dates and text the way people expect to read them.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 7.1 | Format values with pipes | `pipe-basics` | task | — | `pipe-basics` | Viết lại |
| 7.2 | Angular's built-in pipes | `builtin-pipes` | task | — | `builtin-pipes` | Viết lại |
| 7.3 | Pipe options and chaining | `pipe-arguments-chaining` | task | — | `pipe-arguments-chaining` | Viết lại |
| 7.4 | Dates and money for other countries | `locale-pipes` | task | — | `locale-pipes` | Viết lại |
| 7.5 | Write your own pipe | `custom-pipe` | task | `pure-and-impure-pipes` | `custom-pipe`, `pure-and-impure-pipes` | Gộp |
| 7.6 | Format values in TypeScript code | `pipes-in-typescript` | task | — | `pipes-in-typescript` | Viết lại |

### Chương 8 · More template tools

`topic: template-tools` · blurb: Name elements, track list items and set HTML attributes.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 8.1 | Name an element with `#ref` | `template-reference-variables` | task | — | `template-reference-variables` | Chuyển (templates) |
| 8.2 | Keep list items in sync: `track` | `track-expressions` | task | — | `track-expressions` | Chuyển (templates) |
| 8.3 | Index, first and last in `@for` | `for-context-variables` | task | — | `for-context-variables` | Chuyển (templates) |
| 8.4 | Set HTML attributes with `[attr.]` | `attribute-binding` | task | — | `attribute-binding` | Chuyển (templates) |

### Chương 9 · Share data with services

`topic: services` · blurb: Keep shared data in one place and hand it to any component.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 9.1 | Why services? | `why-services` | concept | `pitfall-prop-drilling` | `pitfall-prop-drilling` | Viết lại từ "lỗi" thành bài mở chương |
| 9.2 | Create a service and inject it | `injectable-service` | task | `inject-function` | `injectable-service`, `inject-function` | Gộp |
| 9.3 | Keep shared state in a service | `signal-state-service` | task | `as-readonly` | `signal-state-service`, `as-readonly` | Gộp, chuyển (signals) |
| 9.4 | One copy or many? Where to provide a service | `provider-scopes` | task | `pitfall-second-instance` | `provider-scopes`, `pitfall-second-instance` | Gộp |
| 9.5 | How Angular finds a service | `injector-tree` | concept | — | `injector-tree` | Viết lại |
| 9.6 | Inject settings and other values | `injection-token` | task | — | `injection-token` | Viết lại |
| 9.7 | Build it: a cart service | `build-cart-service` | build | — | — | Mới |

### Chương 10 · Pages and navigation

`topic: routing` · blurb: Add pages, link between them, and read values from the URL.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 10.1 | Add pages with routes | `route-basics` | task | — | `route-basics` | Viết lại |
| 10.2 | Link between pages | `router-link` | task | — | `router-link` | Viết lại |
| 10.3 | A page for each item: route parameters | `route-params` | task | `component-input-binding` | `route-params`, `component-input-binding` | Gộp |
| 10.4 | Keep filters in the URL | `query-params` | task | — | `query-params` | Viết lại |
| 10.5 | Shared layouts with child routes | `child-routes` | task | — | `child-routes` | Viết lại |
| 10.6 | Load pages only when needed | `lazy-routes` | task | — | `lazy-routes` | Viết lại |
| 10.7 | Build it: menu and drink detail pages | `build-drink-pages` | build | — | — | Mới |

### Chương 11 · A component's life

`topic: lifecycle` · blurb: Run code when a component starts, changes and goes away.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 11.1 | A component's life, start to finish | `lifecycle-overview` | concept | — | `lifecycle-overview` | Viết lại |
| 11.2 | Run setup code: `ngOnInit` | `ng-on-init` | task | — | `ng-on-init` | Viết lại |
| 11.3 | Clean up when a component is removed | `ng-on-destroy` | task | `pitfall-forgotten-cleanup` | `ng-on-destroy`, `pitfall-forgotten-cleanup` | Gộp |
| 11.4 | React when an input changes | `ng-on-changes` | task | — | `ng-on-changes` | Viết lại |
| 11.5 | Get an element from your template: `viewChild()` | `view-child` | task | `ng-after-view-init` | `view-child`, `ng-after-view-init` | Gộp |
| 11.6 | Run code after the page is drawn | `after-next-render` | task | — | `after-next-render` | Viết lại |

### Chương 12 · Forms

`topic: forms` · blurb: Collect what people type, check it, and show helpful errors.

Hướng chính là reactive forms; template-driven chỉ dạy cho form nhỏ (bài 12.2–12.3).

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 12.1 | Two ways to build a form | `forms-two-approaches` | concept | — | `forms-two-approaches` | Viết lại |
| 12.2 | A quick form with `ngModel` | `ngmodel-two-way` | task | `template-driven-form`, `pitfall-forms-module-and-name` | `ngmodel-two-way`, `template-driven-form`, `pitfall-forms-module-and-name` | Gộp |
| 12.3 | Check input in a template form | `template-validation` | task | — | `template-validation` | Viết lại |
| 12.4 | Build a form in code: reactive forms | `reactive-form-model` | task | — | `reactive-form-model` | Viết lại |
| 12.5 | Shorter forms with `FormBuilder` | `form-builder` | task | — | `form-builder` | Viết lại |
| 12.6 | Show error messages at the right time | `control-state` | task | `reactive-validation-errors` | `control-state`, `reactive-validation-errors` | Gộp |
| 12.7 | Groups and repeating fields | `nested-groups` | task | `form-array` | `nested-groups`, `form-array` | Gộp |
| 12.8 | Build it: the checkout form | `build-checkout-form` | build | — | — | Mới |

### Chương 13 · Observables: just enough RxJS

`topic: observables` · blurb: Work with values that arrive over time, such as server replies.

Đặt trước HTTP vì mọi request của `HttpClient` là một Observable.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 13.1 | What is an Observable? | `what-is-observable` | concept | — | `what-is-observable` | Viết lại |
| 13.2 | Observable or Promise? | `observable-vs-promise` | concept | — | `observable-vs-promise` | Viết lại |
| 13.3 | Change values with `pipe()` and operators | `pipe-and-operators` | task | — | `pipe-and-operators` | Viết lại |
| 13.4 | Show an Observable on the page | `async-pipe` | task | `rxjs-signal-interop` | `async-pipe`, `rxjs-signal-interop` | Gộp, chuyển (directives-pipes) |
| 13.5 | Stop listening to avoid leaks | `unsubscribe-cleanup` | task | — | `unsubscribe-cleanup` | Viết lại |

### Chương 14 · Get data from a server

`topic: http` · blurb: Load, send and update data over HTTP, and handle failures.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 14.1 | Set up `HttpClient` | `http-client-setup` | task | — | `http-client-setup` | Viết lại |
| 14.2 | Load data with a GET request | `http-verbs` | task | `http-cold-requests` | `http-verbs` (phần GET), `http-cold-requests` | Gộp |
| 14.3 | Load data as a signal: `httpResource` | `http-resource` | task | — | `http-resource` | Viết lại |
| 14.4 | Create, update and delete data | `http-create-update-delete` | task | — | `http-verbs` (phần POST/PUT/PATCH/DELETE) | Tách |
| 14.5 | Send query parameters and headers | `http-params-headers` | task | — | `http-params-headers` | Viết lại |
| 14.6 | When a request fails | `http-error-response` | task | — | `http-error-response` | Viết lại |
| 14.7 | Keep requests in a data service | `data-service` | task | — | `data-service` | Viết lại |
| 14.8 | Call your local API: CORS and the proxy | `cors-dev-proxy` | task | — | `cors-dev-proxy` | Viết lại |
| 14.9 | Build it: load the menu from an API | `build-menu-from-api` | build | — | — | Mới |

### Chương 15 · More about signals

`topic: signals-more` · blurb: Side effects, editable derived values, and how signals update.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 15.1 | How signals update only what changed | `fine-grained-reactivity` | concept | — | `fine-grained-reactivity` | Viết lại |
| 15.2 | Run side effects: `effect()` | `effect` | task | `effect-cleanup` | `effect`, `effect-cleanup` | Gộp |
| 15.3 | When not to use `effect()` | `pitfall-effect-derived-state` | concept | — | `pitfall-effect-derived-state` | Viết lại |
| 15.4 | A value you can follow or edit: `linkedSignal()` | `linked-signal` | task | — | `linked-signal` | Viết lại |
| 15.5 | Read a signal without tracking it | `untracked` | task | — | `untracked` | Viết lại |

---

## Chặng · Professional Angular (Chuyên sâu)

`track: professional` · `level: advanced` · blurb: Deep dives, picked as you need them.

Các chương ở chặng này độc lập hơn: học theo nhu cầu, mỗi chương ghi rõ cần học xong chương nào trước.
Văn phong vẫn theo hướng dẫn, nhưng được phép dày hơn và có mục *Going further*.

### Chương 16 · Reusable UI components

`topic: reusable-ui` · blurb: Build flexible components that other people can fill with content.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 16.1 | Several content slots | `multi-slot-projection` | task | `ng-project-as` | `multi-slot-projection`, `ng-project-as` | Gộp |
| 16.2 | Default content for an empty slot | `projection-fallback-content` | task | — | `projection-fallback-content` | Viết lại |
| 16.3 | Who owns projected content? | `projected-content-scope` | concept | `pitfall-ng-content-in-if` | `projected-content-scope`, `pitfall-ng-content-in-if` | Gộp |
| 16.4 | Talk to projected children: `contentChild()` | `content-child` | task | — | `content-child` | Viết lại |
| 16.5 | Smart and presentational components | `smart-and-presentational` | task | — | `smart-and-presentational` | Chuyển (components) |
| 16.6 | Drag and drop lists | `cdk-drag-drop` | task | — | `cdk-drag-drop` | Chuyển (performance) |

### Chương 17 · Write your own directives

`topic: directives` · blurb: Add behaviour to existing elements and templates.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 17.1 | Three kinds of directives | `directives-overview` | concept | — | `directives-overview` | Viết lại |
| 17.2 | Change how an element looks or behaves | `attribute-directive` | task | `pitfall-silent-directive` | `attribute-directive`, `pitfall-silent-directive` | Gộp |
| 17.3 | Bind to the host element | `host-bindings` | task | — | `host-bindings` | Viết lại |
| 17.4 | Add or remove parts of a template | `structural-directive` | task | — | `structural-directive` | Viết lại |
| 17.5 | Reuse directives inside a component | `host-directives` | task | — | `host-directives` | Viết lại |

### Chương 18 · Custom form controls

`topic: custom-controls` · blurb: Make your own widgets work with Angular forms.

Sáu bài CVA cũ quá vụn; gộp còn bốn bài, mỗi bài làm xong một việc.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 18.1 | Make your own widget work with forms | `control-value-accessor` | task | `cva-methods` | `control-value-accessor`, `cva-methods` | Gộp |
| 18.2 | Build it: a toggle switch | `cva-register` | build | `cva-toggle-example` | `cva-register`, `cva-toggle-example` | Gộp |
| 18.3 | A control that validates itself | `cva-validator` | task | — | `cva-validator` | Viết lại |
| 18.4 | Why doesn't my custom control reset? | `pitfall-cva` | troubleshoot | — | `pitfall-cva` | Viết lại |

### Chương 19 · Forms in depth

`topic: forms-advanced` · blurb: Custom and server-side validation, and reading form values safely.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 19.1 | Write your own validator | `custom-validator` | task | — | `custom-validator` | Viết lại |
| 19.2 | Compare two fields | `cross-field-validator` | task | — | `cross-field-validator` | Viết lại |
| 19.3 | Check a value with the server | `async-validator` | task | `pitfall-async-validator-pending` | `async-validator`, `pitfall-async-validator-pending` | Gộp |
| 19.4 | Choose when validation runs | `update-on` | task | — | `update-on` | Viết lại |
| 19.5 | Read and reset form values | `form-reset-and-raw-value` | task | — | `form-reset-and-raw-value` | Viết lại |
| 19.6 | React to form changes | `form-value-changes` | task | — | `form-value-changes` | Viết lại |
| 19.7 | Custom rules in template forms | `validator-directive` | task | — | `validator-directive` | Viết lại |
| 19.8 | Why does my form lose what I typed? | `pitfall-reactive-form-recreated` | troubleshoot | — | `pitfall-reactive-form-recreated` | Viết lại |

### Chương 20 · RxJS in depth

`topic: rxjs-advanced` · blurb: Combine, time, share and recover streams of values.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 20.1 | Create Observables | `creation-functions` | task | — | `creation-functions` | Viết lại |
| 20.2 | Wait, throttle and skip repeats | `timing-operators` | task | — | `timing-operators` | Viết lại |
| 20.3 | New value while the old one is loading? | `flattening-operators` | concept | — | `flattening-operators` | Viết lại |
| 20.4 | Build it: search as you type | `switchmap-typeahead` | build | — | `switchmap-typeahead` | Viết lại |
| 20.5 | Build it: a submit button that ignores double clicks | `exhaustmap-submit` | build | — | `exhaustmap-submit` | Viết lại |
| 20.6 | Combine several streams | `combination-operators` | task | — | `combination-operators` | Viết lại |
| 20.7 | Handle errors without stopping the stream | `catch-error-placement` | task | — | `catch-error-placement` | Viết lại |
| 20.8 | Share one request between subscribers | `share-replay` | task | — | `share-replay` | Viết lại |
| 20.9 | Write your own operator | `custom-operator` | task | — | `custom-operator` | Viết lại |
| 20.10 | Common RxJS mistakes | `pitfall-rxjs-misuse` | troubleshoot | — | `pitfall-rxjs-misuse` | Viết lại |

### Chương 21 · Routing in depth

`topic: routing-advanced` · blurb: Protect pages, load data before a page opens, and follow navigation.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 21.1 | What happens during a navigation | `navigation-lifecycle` | concept | — | `navigation-lifecycle` | Viết lại |
| 21.2 | Read route parameters that change | `activated-route` | task | `pitfall-stale-param-snapshot` | `activated-route`, `pitfall-stale-param-snapshot` | Gộp |
| 21.3 | Protect a page: `canActivate` | `can-activate` | task | — | `can-activate` | Viết lại |
| 21.4 | Warn about unsaved changes: `canDeactivate` | `can-deactivate` | task | — | `can-deactivate` | Viết lại |
| 21.5 | Choose between routes: `canMatch` | `can-match` | task | — | `can-match` | Viết lại |
| 21.6 | One guard for many roles | `guard-factories` | task | — | `guard-factories` | Viết lại |
| 21.7 | Load data before the page opens | `resolvers` | task | `pitfall-resolver-errors` | `resolvers`, `pitfall-resolver-errors` | Gộp |
| 21.8 | Guards don't protect your data | `pitfall-guards-are-not-security` | concept | — | `pitfall-guards-are-not-security` | Viết lại |

### Chương 22 · HTTP interceptors

`topic: interceptors` · blurb: Handle tokens, loading and errors for every request in one place.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 22.1 | What is an interceptor? | `interceptor-pipeline` | concept | — | `interceptor-pipeline` | Viết lại |
| 22.2 | Write an interceptor | `functional-interceptor` | task | — | `functional-interceptor` | Viết lại |
| 22.3 | Add the login token, safely | `auth-token-interceptor` | task | `pitfall-token-leak` | `pitfall-token-leak` | Viết lại từ "lỗi" thành "cách làm đúng" |
| 22.4 | Why interceptor order matters | `interceptor-order` | concept | — | `interceptor-order` | Viết lại |
| 22.5 | Options for one request: `HttpContext` | `http-context` | task | — | `http-context` | Viết lại |
| 22.6 | One loading spinner and one error handler | `loading-error-interceptors` | task | — | `loading-error-interceptors` | Viết lại |
| 22.7 | Retry failed requests safely | `retry-interceptor` | task | — | `retry-interceptor` | Viết lại |

### Chương 23 · Dependency injection in depth

`topic: di-advanced` · blurb: Where inject() works and every way to provide a value.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 23.1 | Where `inject()` works | `injection-context` | task | — | `injection-context` | Viết lại |
| 23.2 | Four ways to provide a value | `provider-recipes` | task | — | `provider-recipes` | Viết lại |
| 23.3 | Services that live with a route | `route-providers` | task | — | `route-providers` | Chuyển (architecture) |
| 23.4 | Why is my override ignored? | `pitfall-token-override-below-root` | troubleshoot | — | `pitfall-token-override-below-root` | Viết lại |

### Chương 24 · Managing app state

`topic: state` · blurb: Give shared state one owner, from services to SignalStore.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 24.1 | Why shared state needs one owner | `why-state-management` | concept | — | `why-state-management` | Viết lại |
| 24.2 | Hide the details behind a facade | `facade-pattern` | task | `pitfall-leaky-facade` | `facade-pattern`, `pitfall-leaky-facade` | Gộp, chuyển (di) |
| 24.3 | Update the screen before the server answers | `optimistic-update` | task | — | `optimistic-update` | Chuyển (di) |
| 24.4 | A store made of signals: SignalStore | `signal-store-basics` | task | — | `signal-store-basics` | Viết lại |
| 24.5 | Async work in a SignalStore: `rxMethod` | `rx-method` | task | — | `rx-method` | Viết lại |
| 24.6 | One store, or one per component? | `store-scope` | concept | — | `store-scope` | Viết lại |

### Chương 25 · NgRx Store

`topic: ngrx` · blurb: Actions, reducers, selectors and effects for large shared state.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 25.1 | How NgRx Store works | `store-redux-flow` | concept | — | `store-redux-flow` | Viết lại |
| 25.2 | Set up the Store | `store-setup` | task | — | `store-setup` | Viết lại |
| 25.3 | Describe what happened with actions | `action-groups` | task | — | `action-groups` | Viết lại |
| 25.4 | Change state with reducers | `reducer-feature` | task | — | `reducer-feature` | Viết lại |
| 25.5 | Read state with selectors | `selectors-signals` | task | — | `selectors-signals` | Viết lại |
| 25.6 | Call APIs with effects | `store-effects` | task | — | `store-effects` | Viết lại |
| 25.7 | Which state tool should I use? | `choosing-state-tool` | concept | `pitfall-state-mistakes` | `choosing-state-tool`, `pitfall-state-mistakes` | Gộp |

### Chương 26 · Performance

`topic: performance` · blurb: Make Angular do less work, load less code, and draw lists fast.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 26.1 | How Angular updates the screen | `change-detection-strategies` | concept | — | `change-detection-strategies` | Viết lại |
| 26.2 | Skip work with `OnPush` | `onpush-triggers` | task | `pitfall-onpush-mutation` | `onpush-triggers`, `pitfall-onpush-mutation` | Gộp |
| 26.3 | Ask for an update yourself | `mark-for-check` | task | — | `mark-for-check` | Viết lại |
| 26.4 | Angular without Zone.js | `zoneless-and-signals` | task | — | `zoneless-and-signals` | Viết lại |
| 26.5 | Load parts of a page later: `@defer` | `defer-blocks` | task | — | `defer-blocks` | Chuyển (architecture) |
| 26.6 | Load images fast | `ng-optimized-image` | task | — | `ng-optimized-image` | Viết lại |
| 26.7 | Show long lists fast: virtual scrolling | `cdk-virtual-scroll` | task | — | `cdk-virtual-scroll` | Viết lại |
| 26.8 | Too slow, or run too often? | `heavy-work-tools` | concept | `pure-pipe-memoization` | `heavy-work-tools`, `pure-pipe-memoization` | Gộp |
| 26.9 | Move heavy work to a Web Worker | `web-worker-basics` | task | — | `web-worker-basics` | Viết lại |

### Chương 27 · Server-side rendering

`topic: ssr` · blurb: Send ready-made HTML from the server and reuse it in the browser.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 27.1 | Client, server or prerender? | `ssr-render-modes` | concept | — | `ssr-render-modes` | Chuyển (performance) |
| 27.2 | Code that only works in the browser | `ssr-browser-only-code` | task | — | `ssr-browser-only-code` | Chuyển (performance) |
| 27.3 | Hydration: reuse the server's HTML | `hydration` | task | — | `hydration` | Chuyển (performance) |
| 27.4 | Don't fetch the same data twice | `http-transfer-cache` | task | — | `http-transfer-cache` | Chuyển (performance) |
| 27.5 | Build and deploy an SSR app | `ssr-build-deploy` | task | — | `ssr-build-deploy` | Chuyển (performance) |

### Chương 28 · Testing

`topic: testing` · blurb: Unit tests, component tests with harnesses, and end-to-end tests.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 28.1 | What to test, and where | `test-pyramid` | task | — | `test-pyramid` | Viết lại |
| 28.2 | Test a component | `testbed-component` | task | — | `testbed-component` | Viết lại |
| 28.3 | Fake dependencies with Vitest | `vitest-mocking` | task | — | `vitest-mocking` | Viết lại |
| 28.4 | Test code that calls a server | `testing-http` | task | — | `testing-http` | Chuyển (http) |
| 28.5 | Test through a harness | `component-harnesses` | task | — | `component-harnesses` | Viết lại |
| 28.6 | Write your own harness | `custom-harness` | task | — | `custom-harness` | Viết lại |
| 28.7 | Test the whole app with Cypress | `cypress-basics` | task | `data-cy-selectors` | `cypress-basics`, `data-cy-selectors` | Gộp |
| 28.8 | Make Cypress tests fast and stable | `cypress-retry-and-intercept` | task | `cypress-commands-session` | `cypress-retry-and-intercept`, `cypress-commands-session` | Gộp |
| 28.9 | Why are my tests flaky? | `pitfall-unit-test-mistakes` | troubleshoot | `pitfall-e2e-flaky` | `pitfall-unit-test-mistakes`, `pitfall-e2e-flaky` | Gộp |

### Chương 29 · Architecture for larger apps

`topic: architecture` · blurb: Organise code by feature and keep the parts independent.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 29.1 | Organize code by feature | `feature-folders` | task | — | `feature-folders` | Viết lại |
| 29.2 | Rules for what may import what | `dependency-rules` | task | — | `dependency-rules` | Viết lại |
| 29.3 | Keep lazy pages lazy | `lazy-boundaries` | task | — | `lazy-boundaries` | Viết lại |
| 29.4 | Signs your structure is going wrong | `pitfall-architecture-smells` | troubleshoot | — | `pitfall-architecture-smells` | Viết lại |
| 29.5 | Micro frontends: when are they worth it? | `micro-frontends-when` | concept | — | `micro-frontends-when` | Viết lại |
| 29.6 | Use a component on any page: Angular Elements | `angular-elements` | task | — | `angular-elements` | Viết lại |
| 29.7 | Contracts between micro frontends | `mfe-integration-contract` | task | — | `mfe-integration-contract` | Viết lại |

### Chương 30 · TypeScript in depth

`topic: typescript-advanced` · blurb: Model real data safely with unions, narrowing and utility types.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 30.1 | Interface, type or class? | `interface-type-class` | concept | — | `interface-type-class` (phần nâng cao) | Viết lại |
| 30.2 | Where to write types, and where to skip them | `inference-boundaries` | task | — | `inference-boundaries` (phần nâng cao) | Viết lại |
| 30.3 | Handle unknown data safely | `narrowing-unknown` | task | — | `narrowing-unknown` | Viết lại |
| 30.4 | Model "one of several" with unions | `discriminated-unions` | task | — | `discriminated-unions` | Viết lại |
| 30.5 | Reuse types: utility types and `satisfies` | `utility-types-and-satisfies` | task | — | `utility-types-and-satisfies` | Viết lại |

### Chương 31 · Ship and maintain your app

`topic: ship` · blurb: Build for production, deploy, add libraries and update Angular.

| # | Title | slug | kind | aliases | from | notes |
|---|---|---|---|---|---|---|
| 31.1 | Build your app for production | `ng-build` | task | `ng-serve-and-build` | `ng-serve-and-build` (phần build) | Tách |
| 31.2 | Put your app online | `deploy-your-app` | task | — | — | Mới |
| 31.3 | Add a library with `ng add` | `ng-add` | task | — | `ng-update-and-add` (phần `ng add`) | Tách |
| 31.4 | Update to a new Angular version | `ng-update` | task | `ng-update-and-add` | `ng-update-and-add` (phần `ng update`) | Tách |
| 31.5 | Read older Angular code | `older-angular-code` | task | `modern-defaults` | `modern-defaults` | Viết lại (NgModule, `*ngIf`, `@Input()` và cách đổi sang kiểu mới) |
