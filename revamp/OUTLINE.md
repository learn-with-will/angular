# Angular course outline (noun-based topics)

Bản outline mới, 2026-11-25. Thay cho outline cũ (chương đặt theo hành động, bài cắt nhỏ).

## Nguyên tắc

- **Chủ đề (chương) là danh từ**: một khái niệm, một kiến trúc hoặc một pattern của Angular
  (Components, Signals, Dependency injection, Routing...). Thứ tự chương là thứ tự học.
- **Tên bài cũng là danh từ** ("Computed signals", "Route guards"), không phải câu mệnh lệnh.
- **Một bài = trọn một chủ đề nhỏ**, gộp các bài vụn cũ (vd. 6 bài `ng-content` → 1 bài *Content projection*).
  Các bài "Pitfall" riêng lẻ được gộp vào mục *Common mistakes* của bài liên quan.
- **Độ dài**: 1500–2800 chữ, 8–15 phút đọc. Đủ chỗ để giải thích *vì sao*, cho ví dụ chạy được,
  giải thích từng dòng code, rồi mới đến lỗi hay gặp.
- **Khung bài**: *Why you need it* (vấn đề thực tế) → các mục nội dung tự đặt tên theo từng ý →
  *Common mistakes* → *Recap*. Mỗi thuật ngữ được định nghĩa bằng lời thường ngay lần đầu xuất hiện.
- **Đúng sự thật**: mọi đoạn code được chạy trên Angular 22.3 trong một project nháp; thông báo lỗi
  chép nguyên văn; điều gì chưa kiểm chứng được thì không đưa vào bài.
- Slug cũ vẫn mở được: mỗi bài mới khai báo `aliases` là các slug cũ nó đã gộp.

**Tổng: 22 chương, 93 bài** (bản live có 14 chương, 212 bài; pilot có 17 bài).

## Track: Foundations

### 1. Angular and the Angular CLI

_What Angular is, the tools you need, and how a new app is put together._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 1.1 | **What Angular is** | Concept | Framework, single-page app, components; what Angular gives you and when it fits. | `what-is-angular`, `modern-defaults` |
| 1.2 | **The Angular CLI and your first app** | How-to | Node.js, npm, installing ng; ng new, ng serve, the dev server; ng generate and ng build at a glance. | `install-the-tools`, `ng-new`, `ng-serve-and-build` |
| 1.3 | **Project structure** | Concept | The files ng new creates, what each one is for, which ones you edit. | `project-structure` |
| 1.4 | **Application startup** | Concept | index.html, main.ts, bootstrapApplication, app.config.ts, the root component; your first change and first error. | `how-your-app-starts`, `first-change` |

### 2. TypeScript essentials

_The TypeScript you read in every Angular file: types, classes, modules and decorators._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 2.1 | **Types and interfaces** | Concept | Type annotations, inference, interfaces and type aliases; types are checked at build time and disappear at runtime. | `types-erased-at-runtime`, `describe-your-data`, `interface-type-class` |
| 2.2 | **Classes** | Concept | Fields, methods, this, constructors, public/protected/private, readonly. | `classes-and-this` |
| 2.3 | **Modules and decorators** | Concept | import and export between files; what a decorator such as @Component is. | `imports-and-decorators` |

### 3. Components

_The building block of every Angular page: what a component is, how to create one and style it._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 3.1 | **Component anatomy** | Concept | Class + template + styles; the @Component metadata; selector, host element; standalone components. | `component-decorator` |
| 3.2 | **Component composition** | How-to | ng generate component; using one component inside another; the imports array; the component tree. | `ng-generate`, `using-components` |
| 3.3 | **Component styles and view encapsulation** | Concept | styleUrl/styles, why styles stay inside a component, :host, global styles.css. | `component-styles` |
| 3.4 | **Project: the drink card** | Project | Build a DrinkCard component and show several of them on the menu. | (mới) |

### 4. Templates and data binding

_How a template shows values from the class and reacts to what the user does._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 4.1 | **Interpolation and template expressions** | How-to | {{ }}; what a template expression may contain; the template's context (the class). | `interpolation`, `template-expressions` |
| 4.2 | **Property, attribute, class and style binding** | How-to | [prop] vs HTML attributes; [attr.x]; [class.x] and [class]; [style.x]. | `property-binding`, `attribute-binding`, `class-and-style-binding` |
| 4.3 | **Event binding** | How-to | (event)="method()"; the $event object; key event filters such as (keyup.enter). | `event-binding`, `event-object`, `key-event-modifiers` |
| 4.4 | **Template reference variables** | How-to | #name on an element or component; reading it elsewhere in the same template. | `template-reference-variables` |

### 5. Control flow blocks

_Show parts of a template only when needed, and repeat them for every item in a list._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 5.1 | **Conditional blocks: @if and @switch** | How-to | @if / @else if / @else, the 'as' alias, @switch / @case / @default. | `if-block`, `switch-block` |
| 5.2 | **Loops: @for** | How-to | @for, track (why and how to choose it), @empty, $index/$first/$last/$even/$odd/$count. | `for-block`, `track-expressions`, `for-context-variables` |
| 5.3 | **Project: the menu page** | Project | A menu page with a list of drinks, a sold-out badge and an empty state. | (mới) |

### 6. Signals

_Angular's reactivity model: values that change, values computed from them, and side effects._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 6.1 | **Reactivity and signals** | Concept | What reactivity means; signal(), reading with (), set() and update(); how the page follows a signal. | `signal`, `signals-in-templates`, `fine-grained-reactivity` |
| 6.2 | **Immutable updates: lists and objects in signals** | How-to | Typing a signal that starts empty (signal<Drink[]>([])); why push() or changing a property does not notify; new arrays/objects with spread, filter, map. | `signal-lists`, `pitfall-mutating-signal-array` |
| 6.3 | **Computed signals** | How-to | computed(): derived values, dependencies, caching and laziness, read-only. | `computed` |
| 6.4 | **Effects** | Concept | effect(): when it runs, onCleanup, valid uses (logging, localStorage, non-Angular APIs) and the derived-state trap. | `effect`, `effect-cleanup`, `pitfall-effect-derived-state` |
| 6.5 | **Project: the cart total** | Project | A cart that adds and removes drinks and shows the count and total. | `build-cart-total` |

### 7. Component communication

_Pass data into a component, send events out, and pass whole pieces of HTML._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 7.1 | **Inputs** | How-to | input(), input.required(), reading inputs as signals, transforms, aliases; never write to an input. | `input`, `pitfall-mutating-inputs` |
| 7.2 | **Outputs** | How-to | output(), emit(), listening with (event); data up, events down. | `output` |
| 7.3 | **Two-way binding and model inputs** | How-to | [( )] banana-in-a-box; model(); when two-way binding is the right tool. | `two-way-binding` |
| 7.4 | **Content projection** | How-to | <ng-content>, select slots, fallback content, ngProjectAs, who owns projected content, ng-content inside @if. | `content-projection`, `multi-slot-projection`, `projection-fallback-content`, `ng-project-as`, `projected-content-scope`, `pitfall-ng-content-in-if` |
| 7.5 | **Smart and presentational components** | Concept | A design pattern: containers own data, presentational components show it; how components talk; prop drilling. | `smart-and-presentational`, `component-communication`, `pitfall-prop-drilling` |
| 7.6 | **Project: the cart panel** | Project | Split the menu into MenuList, DrinkCard and CartPanel connected by inputs and outputs. | (mới) |

### 8. Component lifecycle

_What happens between a component's creation and its removal, and how to hook into it._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 8.1 | **Lifecycle hooks** | Concept | The lifecycle in order; ngOnInit, ngOnChanges, ngAfterViewInit; afterNextRender; when you need a hook at all. | `lifecycle-overview`, `ng-on-init`, `ng-on-changes`, `ng-after-view-init`, `after-next-render` |
| 8.2 | **Cleanup: ngOnDestroy and DestroyRef** | How-to | Timers, listeners and subscriptions that outlive a component; ngOnDestroy, DestroyRef.onDestroy. | `ng-on-destroy`, `pitfall-forgotten-cleanup` |
| 8.3 | **View queries and content queries** | How-to | viewChild(), viewChildren(), contentChild(), contentChildren(); when they are available. | `view-child`, `content-child` |

## Track: Building real apps

### 9. Pipes

_Format values in the template: prices, dates, text, and your own formats._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 9.1 | **Built-in pipes** | How-to | What a pipe is; currency, date, number, percent, uppercase, json...; arguments, chaining, locales. | `pipe-basics`, `builtin-pipes`, `pipe-arguments-chaining`, `locale-pipes` |
| 9.2 | **Custom pipes** | How-to | @Pipe and transform(); pure and impure pipes; formatting in TypeScript instead. | `custom-pipe`, `pure-and-impure-pipes`, `pipes-in-typescript` |

### 10. Directives

_Add behaviour to existing elements and reshape the DOM._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 10.1 | **Directive types** | Concept | Components, attribute directives, structural directives: what each changes. | `directives-overview` |
| 10.2 | **Attribute directives and host bindings** | How-to | @Directive, selector, the host property, inputs on a directive; a directive that does nothing. | `attribute-directive`, `host-bindings`, `pitfall-silent-directive` |
| 10.3 | **Structural directives** | How-to | ng-template, TemplateRef, ViewContainerRef, the * shorthand. | `structural-directive` |
| 10.4 | **Directive composition: hostDirectives** | How-to | Reusing behaviour by attaching directives to a component's host. | `host-directives` |

### 11. Services and dependency injection

_Share data and logic between components, and let Angular create and hand out the objects you need._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 11.1 | **Services** | Concept | Why logic moves out of components; @Injectable({ providedIn: 'root' }); one shared instance. | `injectable-service` |
| 11.2 | **Dependency injection and inject()** | Concept | The DI idea; inject(); the injection context and where inject() may be called. | `inject-function`, `injection-context` |
| 11.3 | **Providers and the injector hierarchy** | Concept | Root, route and component injectors; how a lookup walks up the tree; accidental second instances. | `provider-scopes`, `injector-tree`, `pitfall-second-instance`, `pitfall-token-override-below-root` |
| 11.4 | **Injection tokens and provider types** | How-to | InjectionToken; useClass, useValue, useFactory, useExisting. | `injection-token`, `provider-recipes` |
| 11.5 | **State services with signals** | How-to | A service that holds signals; private writable + public asReadonly(); methods that change state. | `signal-state-service`, `as-readonly` |

### 12. Routing and navigation

_Turn one page into an app with several pages, links, parameters and protected areas._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 12.1 | **Routes and the router outlet** | How-to | provideRouter, the routes array, <router-outlet>, routerLink, routerLinkActive, router.navigate(), wildcard routes. | `route-basics`, `router-link` |
| 12.2 | **Route parameters and query parameters** | How-to | path/:id, ActivatedRoute, paramMap, query params, withComponentInputBinding; the stale-snapshot trap. | `route-params`, `activated-route`, `query-params`, `component-input-binding`, `pitfall-stale-param-snapshot` |
| 12.3 | **Nested routes and lazy loading** | How-to | children routes, nested outlets, loadComponent and loadChildren. | `child-routes`, `lazy-routes` |
| 12.4 | **Route guards** | How-to | canActivate, canDeactivate, canMatch, guard factories; guards are not security. | `can-activate`, `can-deactivate`, `can-match`, `guard-factories`, `pitfall-guards-are-not-security` |
| 12.5 | **Resolvers and the navigation lifecycle** | Concept | Router events in order; resolvers that load data first; handling resolver errors. | `navigation-lifecycle`, `resolvers`, `pitfall-resolver-errors` |

### 13. Forms

_Collect and validate user input with template-driven and reactive forms._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 13.1 | **Template-driven forms** | How-to | Two approaches compared; FormsModule, ngModel, name, ngForm, submitting. | `forms-two-approaches`, `ngmodel-two-way`, `template-driven-form`, `pitfall-forms-module-and-name` |
| 13.2 | **Form validation and control state** | How-to | required/minlength/email...; valid, invalid, touched, dirty, pristine; showing errors at the right time. | `template-validation`, `validator-directive`, `control-state` |
| 13.3 | **Reactive forms** | How-to | FormControl, FormGroup, FormBuilder, typed forms, nested groups, value vs getRawValue, reset, valueChanges. | `reactive-form-model`, `form-builder`, `nested-groups`, `form-reset-and-raw-value`, `form-value-changes`, `pitfall-reactive-form-recreated` |
| 13.4 | **Validators** | How-to | Validators in reactive forms, error messages, custom and cross-field validators, async validators, PENDING, updateOn. | `reactive-validation-errors`, `custom-validator`, `cross-field-validator`, `async-validator`, `pitfall-async-validator-pending`, `update-on` |
| 13.5 | **Dynamic forms with FormArray** | How-to | A list of controls that grows and shrinks. | `form-array` |
| 13.6 | **Signal forms** | How-to | form() around a model signal, [formField], schema rules (required, email, min, validate), field state as signals, submit(); stable since Angular 22. | (mới) |
| 13.7 | **Custom form controls: ControlValueAccessor** | How-to | The four methods, NG_VALUE_ACCESSOR, a toggle switch; FormValueControl for signal forms; common breakages. | `control-value-accessor`, `cva-methods`, `cva-register`, `cva-toggle-example`, `cva-validator`, `pitfall-cva` |

### 14. HTTP communication

_Read and write data on a server with HttpClient, interceptors and httpResource._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 14.1 | **HttpClient** | How-to | provideHttpClient; get/post/put/patch/delete; params and headers; requests are cold; one data service per resource. | `http-client-setup`, `http-verbs`, `http-params-headers`, `http-cold-requests`, `data-service` |
| 14.2 | **HTTP errors and CORS** | How-to | HttpErrorResponse, status 0, catchError; what CORS is; the dev-server proxy. | `http-error-response`, `cors-dev-proxy` |
| 14.3 | **Interceptors** | How-to | Functional interceptors, the pipeline, order, HttpContext. | `functional-interceptor`, `interceptor-pipeline`, `interceptor-order`, `http-context` |
| 14.4 | **Interceptor recipes: auth, retry, loading** | How-to | Adding a token only to your API, a safe retry, a loading indicator and error handling. | `loading-error-interceptors`, `retry-interceptor`, `pitfall-token-leak` |
| 14.5 | **httpResource** | How-to | Reading data as signals: value, isLoading, error, reload. | `http-resource` |

### 15. RxJS and observables

_Streams of values over time: observables, operators, and how they work with signals._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 15.1 | **Observables** | Concept | What an observable is; subscribe; Observable vs Promise; creation functions (of, from, interval, fromEvent). | `what-is-observable`, `observable-vs-promise`, `creation-functions` |
| 15.2 | **Operators** | How-to | pipe(); map, filter, tap; debounceTime, throttleTime, distinctUntilChanged; writing your own operator. | `pipe-and-operators`, `timing-operators`, `custom-operator` |
| 15.3 | **Higher-order mapping operators** | How-to | switchMap, mergeMap, concatMap, exhaustMap; typeahead search; safe submit. | `flattening-operators`, `switchmap-typeahead`, `exhaustmap-submit` |
| 15.4 | **Combining and sharing observables** | How-to | combineLatest, forkJoin, zip, withLatestFrom; shareReplay. | `combination-operators`, `share-replay` |
| 15.5 | **Subscriptions and error handling** | How-to | The async pipe, takeUntilDestroyed, where to put catchError; the common RxJS mistakes. | `async-pipe`, `unsubscribe-cleanup`, `catch-error-placement`, `pitfall-rxjs-misuse` |
| 15.6 | **Signals and RxJS interop** | How-to | toSignal and toObservable; when to use which. | `rxjs-signal-interop` |

## Track: Professional Angular

### 16. State management

_Where application state lives, and the patterns and libraries that keep it under control._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 16.1 | **Application state** | Concept | Local, shared and server state; where a store lives; choosing a tool; common state mistakes. | `why-state-management`, `choosing-state-tool`, `store-scope`, `pitfall-state-mistakes` |
| 16.2 | **The facade pattern** | Concept | One service in front of state and HTTP; optimistic updates; a facade that leaks. | `facade-pattern`, `pitfall-leaky-facade`, `optimistic-update` |
| 16.3 | **linkedSignal and untracked** | How-to | linkedSignal(): writable state that resets from a source; untracked(): reading without depending. | `linked-signal`, `untracked` |
| 16.4 | **NgRx SignalStore** | How-to | signalStore with withState, withComputed, withMethods; rxMethod and tapResponse. | `signal-store-basics`, `rx-method` |
| 16.5 | **NgRx Store and the Redux pattern** | Concept | Actions, reducers, selectors, effects; createActionGroup, createFeature; reading selectors as signals. | `store-redux-flow`, `store-setup`, `action-groups`, `reducer-feature`, `selectors-signals`, `store-effects` |

### 17. Change detection and performance

_How Angular keeps the page in sync, and how to make it do less work._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 17.1 | **Change detection** | Concept | What change detection is; default vs OnPush; what triggers an OnPush check; markForCheck vs detectChanges. | `change-detection-strategies`, `onpush-triggers`, `mark-for-check`, `pitfall-onpush-mutation` |
| 17.2 | **Zoneless Angular** | Concept | What Zone.js did, why new apps are zoneless, and how signals and OnPush fit together. | `zoneless-and-signals` |
| 17.3 | **Deferrable views: @defer** | How-to | @defer with @placeholder/@loading/@error, triggers, prefetch; lazy boundaries and bundle size. | `defer-blocks`, `lazy-boundaries` |
| 17.4 | **Rendering performance** | How-to | NgOptimizedImage, pure pipes as memoization, heavy computations, Web Workers. | `ng-optimized-image`, `pure-pipe-memoization`, `heavy-work-tools`, `web-worker-basics` |

### 18. Angular CDK

_Behaviour building blocks from the Component Dev Kit._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 18.1 | **Virtual scrolling** | How-to | cdk-virtual-scroll-viewport, itemSize, when a long list needs it. | `cdk-virtual-scroll` |
| 18.2 | **Drag and drop** | How-to | cdkDrag, cdkDropList, moveItemInArray, transferArrayItem. | `cdk-drag-drop` |

### 19. Server-side rendering

_Render pages on the server or at build time, then hydrate them in the browser._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 19.1 | **Rendering modes: CSR, SSR and prerendering** | Concept | Client, server and prerender; server routes; building and deploying an SSR app. | `ssr-render-modes`, `ssr-build-deploy` |
| 19.2 | **Hydration** | Concept | What hydration does; the HTTP transfer cache. | `hydration`, `http-transfer-cache` |
| 19.3 | **Browser-only code** | How-to | window, document and localStorage in an SSR app; afterNextRender and platform checks. | `ssr-browser-only-code` |

### 20. Testing

_Unit, component and end-to-end tests for an Angular app._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 20.1 | **Testing strategy** | Concept | The test pyramid: what to test at each level. | `test-pyramid` |
| 20.2 | **Unit tests with Vitest and TestBed** | How-to | TestBed, ComponentFixture, detectChanges/whenStable, mocking with Vitest, flaky unit tests. | `testbed-component`, `vitest-mocking`, `pitfall-unit-test-mistakes` |
| 20.3 | **Component harnesses** | How-to | Using CDK/Material harnesses; writing your own harness. | `component-harnesses`, `custom-harness` |
| 20.4 | **HTTP testing** | How-to | provideHttpClientTesting, HttpTestingController, expectOne, flush, verify. | `testing-http` |
| 20.5 | **End-to-end tests with Cypress** | How-to | Cypress basics, data-cy selectors, retry-ability, cy.intercept, custom commands, cy.session, flaky E2E tests. | `cypress-basics`, `data-cy-selectors`, `cypress-retry-and-intercept`, `cypress-commands-session`, `pitfall-e2e-flaky` |

### 21. Application architecture

_Organise a growing app: folders, layers, boundaries and micro frontends._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 21.1 | **Feature-based structure** | Concept | Organise by feature, not by file type. | `feature-folders` |
| 21.2 | **Layers and dependency rules** | Concept | Which code may import which; architecture smells. | `dependency-rules`, `pitfall-architecture-smells` |
| 21.3 | **Route-level providers** | How-to | Services scoped to a feature through route providers. | `route-providers` |
| 21.4 | **Micro frontends** | Concept | When they are worth it; the integration contract and versioned deploys. | `micro-frontends-when`, `mfe-integration-contract` |
| 21.5 | **Angular Elements** | How-to | Packaging an Angular component as a custom element. | `angular-elements` |
| 21.6 | **Updating and extending a project: ng update and ng add** | How-to | Keeping Angular up to date and adding libraries with their schematics. | `ng-update-and-add` |

### 22. Advanced TypeScript

_Type tools that make large Angular code bases safer._

| # | Bài | Loại | Nội dung | Gộp từ bài cũ |
|---|---|---|---|---|
| 22.1 | **Union types and narrowing** | Concept | Union types, unknown, narrowing, discriminated unions, exhaustive switches. | `discriminated-unions`, `narrowing-unknown` |
| 22.2 | **Utility types, satisfies and as const** | How-to | Partial, Pick, Omit, Record, Readonly; satisfies; as const; where to annotate and where to infer. | `utility-types-and-satisfies`, `inference-boundaries` |
