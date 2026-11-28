# Detailed Lesson-by-Lesson Review (All 93 Lessons + 218 Quiz Questions)

**Audited course:** `angular-pilot` — *Angular Learn* (Angular 22.3 baseline, guided format, 3 tracks, 22 chapters, 93 lessons, 218 quiz questions)  
**Review standard:** Technical accuracy, completeness, clarity, writing quality, teaching effectiveness, code validity, and quiz alignment verified against official Angular 22, TypeScript, and RxJS documentation.

## Official Documentation References Used Across Chapters

| Chapters / Topics | Official Reference |
|---|---|
| Ch 1, 21.6 — CLI, Project Structure, Startup, `ng update` / `ng add` | https://angular.dev/tools/cli and https://angular.dev/update-guide |
| Ch 2, 22 — TypeScript Fundamentals, Narrowing, Utility Types | https://www.typescriptlang.org/docs/handbook/intro.html |
| Ch 3–5, 7–8 — Components, Templates, Control Flow, Lifecycle, Queries | https://angular.dev/guide/components and https://angular.dev/guide/templates |
| Ch 6, 16.3 — Signals, `computed`, `effect`, `linkedSignal`, `untracked` | https://angular.dev/guide/signals |
| Ch 9–10 — Pipes, Directives, Host Bindings, `hostDirectives` | https://angular.dev/guide/templates/pipes and https://angular.dev/guide/directives |
| Ch 11, 21.3 — Services (`@Service` / `@Injectable`), DI, Tokens, Route Providers | https://angular.dev/guide/di |
| Ch 12 — Routing, Input Binding, Guards, Resolvers, `withAutoCleanupInjectors` | https://angular.dev/guide/routing |
| Ch 13 — Template-Driven, Reactive, Signal Forms (`@angular/forms/signals`), CVA | https://angular.dev/guide/forms |
| Ch 14 — `HttpClient`, Interceptors, `HttpContext`, `httpResource` | https://angular.dev/guide/http |
| Ch 15 — RxJS Observables, Operators, Interop (`toSignal`, `toObservable`) | https://rxjs.dev/guide/overview and https://angular.dev/ecosystem/rxjs-interop |
| Ch 16 — State Management, NgRx SignalStore, NgRx Store | https://ngrx.io/guide/signals and https://ngrx.io/guide/store |
| Ch 17 — Change Detection (`OnPush` / `Eager`), Zoneless, `@defer`, `NgOptimizedImage` | https://angular.dev/best-practices/runtime-performance and https://angular.dev/guide/defer |
| Ch 18 — Angular CDK Virtual Scrolling & Drag-and-Drop | https://material.angular.dev/cdk/categories |
| Ch 19 — SSR, Prerendering, Hydration, Event Replay, Browser-Only Code | https://angular.dev/guide/ssr and https://angular.dev/guide/hydration |
| Ch 20 — Testing (Vitest, `TestBed`, Harnesses, `HttpTestingController`, E2E) | https://angular.dev/guide/testing |
| Ch 21 — Style Guide, Architecture, Angular Elements | https://angular.dev/style-guide and https://angular.dev/guide/elements |

---

# Batch 1 Audit Report — Track 1: Foundations (Chapters 1–5: 18 Lessons + 50 Quiz Questions)

---

## Chapter 1: Angular and the Angular CLI

### 1.1 `what-is-angular` — "What Angular is"
1. **Lesson Overview**: `what-is-angular` | "What Angular is" | `concept` | Goal: Explain what Angular is for, what a SPA is, and how the course is organised | Concepts: framework, SPA, components/templates, Angular vs AngularJS, modern Angular defaults | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 97** (`Modern Angular` table): ``| `NgModule` and `standalone: true` | Components list what they use in their own `imports` | 19 |`` conflates two distinct milestones and implies `NgModule` and `standalone: true` were used together until v19. Standalone became the CLI default in **v17** (replacing `NgModule`), while writing `standalone: true` became optional/implicit in **v19**. **Fix:** ``| `NgModule` or explicit `standalone: true` | Standalone by default (omit `standalone: true`); list dependencies in `imports` | 17 / 19 |`` (or split into two rows).
   - **Line 99**: `No Zone.js: signals tell Angular what changed` is slightly oversimplified and creates mild tension with Lesson 4.3 (which updates the view from template click/input events without signals). **Fix:** `No Zone.js: signals and template events tell Angular what changed`.
3. **Content Completeness**:
   - Line 66 defines a component as having "its own HTML and its own code" (omitting CSS/styles, which 3.1 adds as the third part). Adding "HTML, code, and styles" keeps definitions consistent.
   - Good restraint on not introducing Angular 22 internals (`OnPush` default, Signal Forms) before the learner has seen a component.
4. **Clarity & Writing**:
   - Clear, calm, beginner-appropriate prose. Sequence diagram (lines 42–57) is easy to follow. No typos.
5. **Teaching Quality**:
   - Strong café hook, concrete roadmap table (lines 74–81) matching `topics.json` accurately, helpful AngularJS warning.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 9

---

### 1.2 `angular-cli` — "The Angular CLI and your first app"
1. **Lesson Overview**: `angular-cli` | "The Angular CLI and your first app" | `task` | Goal: Install tools, create a project with `ng new`, run it with `ng serve` | Concepts: terminal, Node.js, npm, Angular CLI, `ng new`, `ng serve`, dev server, `ng build` | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 122**: `ng build` row links to `Chapter 19` ("ready to upload"). In `topics.json`, Chapter 19 is `Server-side rendering` (`rendering-modes`, `hydration`, `browser-only-code`), not deployment/static hosting (and CLI maintenance is Lesson 21.6). Clarify that Chapter 19 covers rendering/build outputs (or remove the misleading "ready to upload → Chapter 19" link).
   - Otherwise verified accurate for Angular 22.3 (`ng new cafe --style=css --ssr=false --ai-config=none`, PowerShell `Set-ExecutionPolicy`, `dist/cafe/browser/`).
3. **Content Completeness**:
   - Line 22 mentions Windows (PowerShell) and macOS (Terminal) but omits Linux briefly ("On macOS or Linux, open Terminal").
   - Nice-to-have in Common mistakes: macOS/Linux global install `EACCES` permission issue, or `ng new` needing an internet connection.
4. **Clarity & Writing**:
   - Very clear step-by-step instructions with expected `**Result:**` after every step. Good flow diagram (lines 34–40).
5. **Teaching Quality**:
   - Excellent beginner onboarding; flags suppress interactive CLI prompts cleanly and are explained in a table.
6. **Verdict & Scores**: **PASS** — Accuracy: 9 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 10

---

### 1.3 `project-structure` — "Project structure"
1. **Lesson Overview**: `project-structure` | "Project structure" | `concept` | Goal: Navigate a new Angular project and distinguish editable files from config/packages | Concepts: `src/app/`, `app.ts/html/css`, `index.html`, `main.ts`, `styles.css`, `node_modules/`, `package.json` | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 47**: Lists `.prettierrc` among files generated by `ng new`. By default, `ng new` does **not** create a `.prettierrc` file (it places Prettier settings inside `package.json`). Meanwhile, `package-lock.json` **is** created in the project root and is omitted from both the tree and line 47. **Fix:** Replace `.prettierrc` with `package-lock.json` (and note Prettier config lives in `package.json` if relevant).
   - Line 70 (`<h1>Hello, {{ title() }}</h1>`) and line 93 (`Could not resolve "./app/app.config"`) are accurate for Angular 22.
3. **Content Completeness**:
   - Lines 52 & 99 say "one component = three files with the same name", right after line 38 shows `app.spec.ts` as a 4th file. Add "(plus an optional `.spec.ts` test file)" so observant beginners aren't tripped up.
4. **Clarity & Writing**:
   - Very readable file tree with inline annotations. Zero clutter.
5. **Teaching Quality**:
   - Reassuring ("You might think you must understand every file…"), immediately reduces cognitive overload by focusing the learner on `src/app/`.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 9

---

### 1.4 `application-startup` — "Application startup"
1. **Lesson Overview**: `application-startup` | "Application startup" | `concept` | Goal: Explain startup flow, replace welcome page, read a warning and an error | Concepts: `<app-root>`, `bootstrapApplication()`, `appConfig`, `@Component` selector, warnings vs errors (`NG8113`, `NG5002`, `NG05104`) | Level: Beginner.
2. **Technical Accuracy**:
   - **Lines 85–86** (sequence diagram): Says `` `index.html` loads the app's JavaScript, which starts with `main.ts`. `` If a learner inspects `src/index.html`, there is **no `<script>` tag** in the source file—`ng serve` / `ng build` injects `<script src="main.js" type="module">` automatically when building/serving. Add one sentence explaining that the Angular CLI injects the script tag automatically so learners aren't confused when they check `src/index.html`.
   - **Lines 101–104 & 122**: If a learner copies line 101 (`<!-- src/app/app.html -->`) into `app.html`, changing `</h1>` to `</h2>` produces line `2`, not `src/app/app.html:1:16`. Minor note, worth clarifying that comment headers aren't meant to be pasted (or omit the comment in the snippet).
   - `bootstrapApplication`, `NG8113: All imports are unused`, `NG5002`, and `NG05104` are all verified accurate for Angular 22.
3. **Content Completeness**:
   - Great early introduction to reading Angular error codes (Code / Text / Place).
4. **Clarity & Writing**:
   - Crisp, well-paced. Note: even though `kind: concept`, lines 93–137 are effectively a guided hands-on task (works well pedagogically).
5. **Teaching Quality**:
   - Deliberately triggering a warning (`NG8113`) and an error (`NG5002`) in Chapter 1 is outstanding pedagogy—it removes fear of red error screens immediately.
6. **Verdict & Scores**: **PASS** — Accuracy: 9 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 10

---

## Chapter 2: TypeScript Essentials

### 2.1 `types-and-interfaces` — "Types and interfaces"
1. **Lesson Overview**: `types-and-interfaces` | "Types and interfaces" | `concept` | Goal: Read/write type annotations, describe objects with interfaces, understand type erasure | Concepts: primitives, `: Type`, `interface`, `Drink[]`, type inference, compile-time erasure | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 134**: `"Semicolons belong in the interface, not in the object."` Slightly imprecise: interfaces accept commas too, though semicolons are standard convention. **Fix:** `"Inside an object literal, separate properties with commas (interfaces typically use semicolons)."`
   - All TypeScript error codes (`TS2322`, `TS2741`, `TS2561`, `TS1005`) and code examples are accurate.
3. **Content Completeness**:
   - **Lines 101–103**: Lists only two cases where you write types explicitly (object shapes and empty lists), omitting **function/method parameters** (which fail under `strict` mode with `TS7006` and appear immediately in Lesson 2.2 `add(drink: Drink)`). Add function parameters as a third case.
   - Does not explicitly say at the end to keep `interface Drink`, `latte`, and `menu` in `app.ts` for Lesson 2.2 (unlike `count`, which line 96 says to delete).
4. **Clarity & Writing**:
   - Clear and concise. Great before/after erasure comparison (lines 112–119).
5. **Teaching Quality**:
   - Very effective "break it on purpose" exercises (`TS2741`, `TS2561`) and misconception box about runtime server data.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 10 | Writing: 10 | Teaching: 9

---

### 2.2 `classes` — "Classes"
1. **Lesson Overview**: `classes` | "Classes" | `concept` | Goal: Read/write a class with fields, methods, constructor, and explain `protected`, `private`, `readonly` | Concepts: class, field, method, `this`, `constructor`, `private`/`protected`/`readonly`, class vs interface | Level: Beginner.
2. **Technical Accuracy**:
   - No factual errors in code or error codes (`TS2445`, `TS2663`, `TS2540`).
   - Minor precision in **line 93**: Table defines `protected` as `"This class, and classes built on it"` and then says Angular uses it for `"What the component's template shows"` without explaining *why* a template can access a `protected` member (Angular's template compiler treats the template as having access to `protected` and `public` members, while preventing other TypeScript classes from touching them).
3. **Content Completeness**:
   - **`public` modifier (the default)** is never mentioned, even though `add()`, `count()`, and `readonly createdAt: Date` in this lesson are all `public` by omission! Add one row or sentence explaining that omitting `private`/`protected` makes a member `public` (usable from anywhere).
   - Missing cleanup/keep cue at end (keep `Order` until Lesson 2.3's cleanup).
4. **Clarity & Writing**:
   - Very clear progression from fields/methods → constructor → visibility → class vs interface.
5. **Teaching Quality**:
   - Strong `readonly` array mutation misconception box (lines 102–105) and direct tie-back to `protected readonly title = signal('cafe')` in `app.ts` (line 107).
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 9 | Writing: 10 | Teaching: 9

---

### 2.3 `modules-and-decorators` — "Modules and decorators"
1. **Lesson Overview**: `modules-and-decorators` | "Modules and decorators" | `concept` | Goal: Move code into its own file, import/export it, explain decorators | Concepts: `export`, `import`, relative paths (`./`), package imports, `@Component` decorator | Level: Beginner.
2. **Technical Accuracy**:
   - **Coordinator Verification (Line 93 — `@Service`):** Verified directly against `angular.dev` (Angular 22): `@Service()` IS a real Angular 22 decorator (`import { Service } from '@angular/core'`, shorthand for root-provided services using `inject()`), and is taught in Chapter 11 (`services.md`). Line 93 is **technically accurate** for Angular 22!
   - All other code, relative path rules, and TS errors (`TS2306`, `TS2307`, `TS2304`) are accurate.
3. **Content Completeness**:
   - Appropriately scoped for Chapter 2; cleans up all Ch 2 experiments cleanly (lines 95–96) while preserving `src/app/drink.ts` for Chapter 5.
4. **Clarity & Writing**:
   - Clear "offers / borrows" mental model for `export` / `import` and good misconception box ("import does not copy code").
5. **Teaching Quality**:
   - Hands-on `TS2306` experiment reinforces why `export` is needed.
6. **Verdict & Scores**: **PASS** — Accuracy: 10 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 9

---

## Chapter 3: Components

### 3.1 `component-anatomy` — "Component anatomy"
1. **Lesson Overview**: `component-anatomy` | "Component anatomy" | `concept` | Goal: Name component parts, read `@Component`, write a component by hand | Concepts: class/template/styles, `@Component` metadata, `selector`, `imports`, host element, component tree, inline forms, standalone default | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 68–69**: Says `imports` is `"the list of other components that this template uses"`. Technically it also holds directives and pipes (and NgModules). **Fix:** `"the list of other components (and later pipes and directives) that this template uses."`
   - Otherwise fully accurate for Angular 22 (`styleUrl`, implicit standalone, self-closing `<app-menu />`, `NG8001`, `NG8113`).
3. **Content Completeness**:
   - **Line 130** introduces self-closing `<app-menu />` without explanation, whereas Lesson 1.4 showed `<app-root></app-root>` and line 66 wrote `<app-menu>`. Add one sentence: "When nothing goes inside the tag, Angular lets you write `<app-menu />` as shorthand for `<app-menu></app-menu>`."
   - **Lines 119–131** silently drop `styleUrl: './app.css'` and `title = signal('cafe')` from `app.ts` and replace `<h1>Café Angular</h1>` (from 1.4) with `<h1>Welcome</h1>`. Minor continuity bump.
4. **Clarity & Writing**:
   - Excellent structure, sequence diagram (lines 145–158), DOM output inspection (lines 166–174), and tree diagram (lines 185–191).
5. **Teaching Quality**:
   - Writing one component by hand before using `ng generate` demystifies Angular components brilliantly.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 10 | Writing: 10 | Teaching: 10

---

### 3.2 `component-composition` — "Component composition"
1. **Lesson Overview**: `component-composition` | "Component composition" | `task` | Goal: Generate a component with `ng generate` and compose it inside another component | Concepts: `ng generate component` (`ng g c`), `--dry-run`, relative `../` imports, per-component `imports`, component tree, kebab-case naming | Level: Beginner.
2. **Technical Accuracy**:
   - No technical accuracy issues found. Exact Angular 22 CLI output (`drink-card.ts/html/css/spec.ts`, no `.component` suffix, no `standalone: true`, no explicit `OnPush` needed since v22 defaults to `OnPush`).
3. **Content Completeness**:
   - Complete and well-scoped. Good misconception box clarifying that `imports` is per-component, not inherited from `App`.
4. **Clarity & Writing**:
   - Clean, direct, zero jargon leaks.
5. **Teaching Quality**:
   - Great step-by-step progression with immediate visual payoff (two independent `DrinkCard` instances).
6. **Verdict & Scores**: **PASS** — Accuracy: 10 | Completeness: 10 | Clarity: 10 | Writing: 10 | Teaching: 10

---

### 3.3 `component-styles` — "Component styles and view encapsulation"
1. **Lesson Overview**: `component-styles` | "Component styles and view encapsulation" | `concept` | Goal: Scope component CSS, style host elements with `:host`, place global styles in `src/styles.css` | Concepts: scoped CSS, `_nghost`/`_ngcontent`, `ViewEncapsulation` (`Emulated`, `None`, `ShadowDom`), `:host`, `display: block`, global styles | Level: Beginner.
2. **Technical Accuracy**:
   - No factual errors. `_nghost-ng-c…` / `_ngcontent-ng-c…` format is accurate for modern Angular, and `p { color: red; }` does not match or inherit into `<app-drink-card>`'s `<p>`.
   - Subtle technical nuance worth noting: inheritable CSS properties set on a component's `:host` or wrapper element (e.g., `font-family`, `color` on `:host`) **do** still inherit into child components under `Emulated` encapsulation, even though selectors don't pierce.
3. **Content Completeness**:
   - **Continuity issue**: Lines 35–40 tell the learner to add `p { color: red; }` to `menu.css`, without telling them to remove it afterward; Lesson 3.4 line 66 then asks them to *add* `p { color: red; }` to `menu.css` to test scoping! Add a cleanup instruction at the end of the experiment.
   - Line 130 mentions `ViewEncapsulation.None` without noting `ViewEncapsulation` comes from `@angular/core` (minor, since it's a troubleshooting note).
4. **Clarity & Writing**:
   - Super clear explanation of why custom component tags default to inline and need `:host { display: block; }`.
5. **Teaching Quality**:
   - Showing the real generated `_nghost`/`_ngcontent` attributes in DevTools turns "magic" into understanding.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 10 | Completeness: 8 | Clarity: 10 | Writing: 10 | Teaching: 10

---

### 3.4 `project-drink-card` — "Project: the drink card"
1. **Lesson Overview**: `project-drink-card` | "Project: the drink card" | `build` | Goal: Build a styled `DrinkCard` with fields, template, and scoped styles, and render three in `Menu` | Concepts: synthesizes Ch 3 (fields, template, `:host`, scoped CSS, composition) | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 64**: `"each <app-drink-card> tag carries its own _nghost-… attribute."` Slightly misleading phrasing—all three `<app-drink-card>` tags share the **same** `_nghost-ng-c…` attribute (the ID is per component *type*, not per instance). **Fix:** `"each <app-drink-card> tag carries the card's _nghost-… attribute."`
   - All five solution files compile cleanly with zero errors/warnings in Angular 22.
3. **Content Completeness**:
   - Smoothly acknowledges why all three cards show Latte for now and points ahead to inputs in Chapter 7.
   - Minor: Solution CSS adds `h3 { margin: 0 0 0.25rem; }` (line 104–106), which wasn't requested in Step 4 (harmless).
4. **Clarity & Writing**:
   - Crisp ASCII wireframe, actionable steps, verifiable checklist.
5. **Teaching Quality**:
   - Ideal capstone for Chapter 3; encourages self-testing via DevTools and scoping checks.
6. **Verdict & Scores**: **PASS** — Accuracy: 9 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 10

---

## Chapter 4: Templates and Data Binding

### 4.1 `interpolation` — "Interpolation and template expressions"
1. **Lesson Overview**: `interpolation` | "Interpolation and template expressions" | `task` | Goal: Show fields and simple expressions with `{{ }}` and know expression rules | Concepts: `{{ }}`, ternary `? :`, nullish coalescing `??`, component-scoped lookup, HTML escaping | Level: Beginner.
2. **Technical Accuracy**:
   - **Lines 96–97**: `"Empty values show nothing. If nickname is null, [{{ nickname }}] shows []... To show a fallback, use ??: {{ nickname ?? 'No nickname' }}"` — Calling `null` an "empty value" is slightly imprecise for `??`, because an empty string `''` (which beginners consider "empty") does **not** trigger `??` (`'' ?? 'No nickname'` outputs `''`). **Fix:** Say `` `null` and `undefined` show nothing `` instead of `"Empty values show nothing"`.
   - All Angular 22 template expression constraints (`new`, assignments in bindings, `;`, globals like `Math`/`window`/`console`) and error codes (`TS2339`, `NG5002`) are accurate.
3. **Content Completeness**:
   - **Line 59** uses the term `"a binding"` inside the definition of *template expression* before binding is defined (Lesson 4.2/4.3).
   - Good foreshadowing of `computed()` (lesson 6.3) for expensive template expressions (line 107).
4. **Clarity & Writing**:
   - Clean comparison table of allowed vs disallowed expressions; very readable.
5. **Teaching Quality**:
   - Immediately builds on `DrinkCard` from 3.4; teaches XSS escaping in plain language without jargon.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 9 | Clarity: 9 | Writing: 10 | Teaching: 10

---

### 4.2 `property-binding` — "Property, attribute, class and style binding"
1. **Lesson Overview**: `property-binding` | "Property, attribute, class and style binding" | `task` | Goal: Bind properties, attributes, classes, and styles with `[...]` | Concepts: `[prop]`, `[attr.x]`, ARIA bindings, `[class.x]`, `[class]="{}"`, `[style.x]`, unit suffixes (`.px`) | Level: Beginner.
2. **Technical Accuracy**:
   - **Lines 56–59 (Imprecise technical explanation)**:
     > `You might think: disabled="{{ soldOut }}" does the same job.`
     > `Actually: it turns the value into text. With soldOut set to false, the button stays disabled: the attribute is there, and that is all the browser checks.`
     The **outcome** is 100% right (the button stays disabled), **but the mechanism is wrong** for `disabled="{{ soldOut }}"`. In Angular, `disabled="{{ soldOut }}"` compiles to **property interpolation** (`ɵɵpropertyInterpolate("disabled", ...)`), NOT a raw HTML attribute! It converts `false` to the non-empty string `"false"` and assigns `button.disabled = "false"`; because non-empty strings are truthy in JS, `button.disabled` becomes `true`. (The "attribute presence" explanation applies to plain static HTML `disabled="false"`.)
     **Fix:** `"Actually: interpolation turns false into the text 'false' and sets the disabled property to that string. Because any non-empty text counts as true, the button stays disabled."`
   - **Line 141** (Recap): `` `[attr.name]` binds attributes that have no property, such as `colspan` and ARIA attributes. `` Slightly contradicts lines 81–82 (which accurately noted that `[aria-label]` works directly in Angular 22!). **Fix:** `such as colspan, SVG attributes, and (traditionally) ARIA attributes.`
   - `public/` folder for `latte.jpg`, `NG8002`, `NG5002`, and `[aria-label]` vs `[attr.aria-label]` in Angular 22 are all verified accurate!
3. **Content Completeness**:
   - Lines 88–94 add `[class.sold-out]` and `[class.popular]` without defining `.sold-out`/`.popular` CSS in `drink-card.css`, so the learner must check DevTools to see the result (mentioning DevTools here helps).
   - Decision tree diagram (lines 116–126) is very useful.
4. **Clarity & Writing**:
   - Clear and well-structured across all four binding variants.
5. **Teaching Quality**:
   - Strong practical advice (prefer classes over inline styles for fixed states).
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 9

---

### 4.3 `event-binding` — "Event binding"
1. **Lesson Overview**: `event-binding` | "Event binding" | `task` | Goal: Call methods on click, read typed text from `$event`, filter keys with `(keyup.enter)` | Concepts: `(event)`, template event change detection, `$event`, `event.target as HTMLInputElement`, key filters | Level: Beginner.
2. **Technical Accuracy**:
   - No technical accuracy issues found! Verified for Angular 22 (Zoneless + `OnPush` default): template event listeners (`(click)`, `(input)`, `(keyup.enter)`) call `markViewDirty` and schedule change detection, so mutating `protected count = 0` inside `add()` genuinely updates the UI. Lines 53 and 66 describe this with admirable zoneless precision ("Because the event came from this component's template, Angular checks the component again").
   - Exact error/warning codes: `NG8111`, `TS18047`, `TS2339`.
3. **Content Completeness**:
   - Minor style consistency: `count`, `note`, `promo` use `protected`, while template-only handler methods (`add`, `setNote`, `applyPromo`) omit `protected` (making them `public`). Both work; mentioning or matching `protected` aligns with Lesson 2.2's style guide note.
   - Nice teaching opportunity missed: because there are three `<app-drink-card />` instances on the page from Lesson 3.4, clicking **Add** on one card only updates *that* card's counter—a great reinforcement of component instances.
4. **Clarity & Writing**:
   - Crisp sequence diagram (lines 56–67) and clear explanation of `as HTMLInputElement` without diving into full TS type assertions.
5. **Teaching Quality**:
   - Progressive examples (`(click)` → `(input)` + `$event` → `(keyup.enter)`) feel completely natural for the café app.
6. **Verdict & Scores**: **PASS** — Accuracy: 10 | Completeness: 9 | Clarity: 10 | Writing: 10 | Teaching: 10

---

### 4.4 `template-reference-variables` — "Template reference variables"
1. **Lesson Overview**: `template-reference-variables` | "Template reference variables" | `task` | Goal: Name elements with `#name` and read values or call methods from other bindings | Concepts: `#name`, passing `code.value`, calling DOM methods (`code.focus()`), template/block scoping, `#name="exportAs"` | Level: Beginner.
2. **Technical Accuracy**:
   - No technical accuracy issues found. (`#form="ngForm"` correctly matches Chapter 13 `template-driven-forms`, and block-scoping `TS2339` is exact.)
3. **Content Completeness**:
   - **Missing important case**: Does not mention what `#ref` refers to when placed on an **Angular component tag** (e.g., `<app-drink-card #card />` refers to the `DrinkCard` component instance, not the host DOM element). Adding a third bullet to "Two more things to know for later" (lines 79–84) closes this gap cleanly.
4. **Clarity & Writing**:
   - Excellent comparison table (`Reference variable or $event?`, lines 88–93) and explicit warning that `{{ code.value }}` alone does not live-update while typing (lines 95–96).
5. **Teaching Quality**:
   - Direct refactoring of Lesson 4.3's promo input shows *why* template reference variables make methods cleaner and easier to reuse.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 10 | Completeness: 8 | Clarity: 10 | Writing: 10 | Teaching: 10

---

## Chapter 5: Control Flow Blocks

### 5.1 `conditional-blocks` — "Conditional blocks: @if and @switch"
1. **Lesson Overview**: `conditional-blocks` | "Conditional blocks: @if and @switch" | `task` | Goal: Conditionally render template branches with `@if`/`@else if`/`@else`, alias values with `as`, and branch with `@switch` | Concepts: `@if`, `@else if`, `@else`, `as` aliasing, `Drink | null`, `@switch`/`@case`/`@default`, legacy `*ngIf`/`[ngSwitch]` | Level: Beginner.
2. **Technical Accuracy**:
   - **Line 80–81**: `"a null value counts as false in a condition"` — accurate, though worth noting that `@if` checks **truthiness** (so `0` and `''` also count as false—an important caveat when using `@if (count; as c)`).
   - `TS2678` for mismatched `@switch`/`@case` types is exact.
3. **Content Completeness**:
   - **Line 51/60**: Uses `hour` in the template without showing `protected hour = 10;` in `menu.ts` (unlike `isOpen`, `special`, and `status`).
   - **`@switch` no fall-through**: Beginners familiar with JavaScript `switch` expect `break;`. Explicitly stating that `@switch` does **not** fall through (no `break` needed) prevents confusion. (Optional note for Angular 22: multiple `@case` labels can share one body, and `@default never;` supports exhaustiveness checking—fine to defer for beginners.)
4. **Clarity & Writing**:
   - Very clear explanation of DOM creation vs CSS hiding (lines 63–66).
5. **Teaching Quality**:
   - Strong decision rule at line 117 (`@if` vs `@switch`), clean legacy syntax callout.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 10 | Writing: 10 | Teaching: 9

---

### 5.2 `for-block` — "Loops: @for"
1. **Lesson Overview**: `for-block` | "Loops: @for" | `task` | Goal: Render lists with `@for`, pick a good `track` expression, use `@empty` and context variables | Concepts: `@for`, `track`, `@empty`, `$index`/`$count`/`$first`/`$last`/`$even`/`$odd`, `let` aliasing, nested `@if`, optional interface property `soldOut?: boolean` | Level: Beginner.
2. **Technical Accuracy**:
   - No technical accuracy issues found (`NG5002` message, `let i = $index, isLast = $last` syntax, `$even` zero-based parity all verified accurate).
3. **Content Completeness**:
   - **Missing duplicate-key caveat**: Mentions `track` must be unique (line 65) but doesn't mention what happens if two items share the same track value (Angular logs runtime warning `NG0955` and DOM reuse breaks).
   - **Missing legacy syntax note**: Unlike Lesson 5.1 (`*ngIf`/`[ngSwitch]`), Lesson 5.2 doesn't briefly mention `*ngFor` / `trackBy` for learners encountering older tutorials.
   - Line 95 adds `[class.striped]="$even"` with no `.striped` CSS rule yet (mentioning it's visible in DevTools or styled in 5.3 avoids confusion).
4. **Clarity & Writing**:
   - **Line 19**: Switches abruptly from the word `"list"` (used throughout Ch 2) to `"array"` without bridging the two terms (`"an array (list)"`).
5. **Teaching Quality**:
   - The `track $index` misconception example (typed note jumping from Espresso to Cappuccino, lines 73–77) is textbook-level pedagogy.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 10 | Completeness: 8 | Clarity: 9 | Writing: 10 | Teaching: 10

---

### 5.3 `project-menu-page` — "Project: the menu page"
1. **Lesson Overview**: `project-menu-page` | "Project: the menu page" | `build` | Goal: Build a data-driven menu page combining `@switch`, `@for`, `@if`, `@empty`, class bindings, and `(click)` | Concepts: full Ch 4–5 synthesis | Level: Beginner.
2. **Technical Accuracy**:
   - **Hidden beginner TypeScript trap in Step 1 (Line 38)**: Step 1 says `Add a status field set to 'open'` without warning against `readonly`. Because earlier lessons (2.2, 3.4, 5.2) trained learners to write `protected readonly` for fields not reassigned by methods, a learner who writes `protected readonly status = 'open';` gets a **compile error `TS2678: Type '"closing-soon"' is not comparable to type '"open"'`** on `@case ('closing-soon')`! (Solution line 82 omits `readonly`, so TS widens `status` to `string`.)
     **Fix:** Explicitly instruct `protected status = 'open'` (without `readonly`, or typed as `protected readonly status: string = 'open'`) and briefly explain why.
   - Solution compiles cleanly in Angular 22; all code blocks stay within the 25-line validator cap (`menu.ts` = 25 lines, `menu.html` = 25 lines, `menu.css` = 18 lines).
3. **Content Completeness**:
   - **Running-project continuity gap**: `Menu` drops `<app-drink-card />` (built across Chapters 3–4) and switches to plain `<li>` items with no explanation. Add one sentence explaining that rows use `<li>` for now and will switch back to `<app-drink-card />` in Chapter 7 once components can accept inputs.
   - Minor: Solution `menu.html` adds `class="status"` on `<p>` (lines 103–105), which has no matching rule in `menu.css`.
4. **Clarity & Writing**:
   - Very clear wireframe, steps, and verification checklist.
5. **Teaching Quality**:
   - Great synthesis project that cleanly sets up Chapter 6 (Signals).
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 10 | Writing: 10 | Teaching: 9

---

## Quiz Review (Chapters 1–5 — 50 Questions)

**Summary:** **46 of 50** questions passed cleanly. **4 questions** have issues requiring fixes (1 ambiguous ordering, 1 inaccurate technical explanation, 2 minor pedagogical/continuity mismatches), plus 1 minor wording suggestion.

1. **`typescript-08`** (`modules-and-decorators`, `ordering` — **AMBIGUOUS ANSWER ORDER**):
   - **Problem:** `s2` ("Delete the `interface Drink` block from `app.ts`") and `s3` ("Add `import { Drink } from './drink';` at the top of `app.ts`") can validly be performed in either order before saving (`s4`), yet only `["s1", "s2", "s3", "s4"]` is accepted.
   - **Fix:** Merge `s2` and `s3` into one step ("Replace the local `interface Drink` in `app.ts` with `import { Drink } from './drink';`") or restructure into 4 strictly sequential steps (e.g., 1. Create `drink.ts` with `interface Drink`, 2. Add `export` so other files can borrow it, 3. Replace `interface Drink` in `app.ts` with `import { Drink } from './drink';`, 4. Save and confirm no error).
2. **`templates-06`** (`property-binding`, `single-choice` — **INACCURATE TECHNICAL EXPLANATION**):
   - **Problem:** Explanation says `"With interpolation or a plain attribute, the attribute is present, so the button stays disabled"`. For option `b` (`disabled="{{ soldOut }}"`), Angular binds the DOM `disabled` **property** to the string `"false"` (which is truthy in JS), rather than merely setting an HTML attribute.
   - **Fix:** `"Property binding passes the real boolean. Interpolation passes the string 'false' to the disabled property (which counts as true), and a plain attribute disables the button just by being present; the last line does not even build."`
3. **`templates-02`** (`event-binding`, `single-choice` — **OUT-OF-SCOPE DISTRACTOR**):
   - **Problem:** Option `d` is `` "`this.customer()`" `` — references a signal-like call and a `customer` field that never appeared in Chapter 4 (signals aren't taught until Chapter 6; the lesson's field is `note`).
   - **Fix:** Replace option `d` with `` "`this.note.value`" `` or `` "`$event.value`" ``.
4. **`templates-01`** (`event-binding`, `single-choice` — **MINOR CONTINUITY MISMATCH**):
   - **Problem:** Options `b`/`c`/`d` and the explanation reference `add(drink)`, whereas Lesson 4.3 defines parameterless `add()` (`add(drink)` isn't introduced until Lesson 5.3).
   - **Fix:** Change `add(drink)` to `add()` across options `b`, `c`, `d` and the explanation.
5. **Minor polish notes (non-blocking)**:
   - `typescript-01`: Option `a` mentions `"the browser's error box"` — changing to `"the terminal and the dev server's error overlay"` avoids confusion with the browser console.
   - `templates-03`: `answer: ["enter"]` — if the quiz evaluator is case-sensitive, consider accepting `["enter", "Enter"]`.

---

## Batch 1 Cross-Lesson Observations

1. **Running-Project Continuity (Café App)**:
   - Mostly strong, with three small seams to smooth out:
     - **Ch 1.4 → 3.1**: `app.html` changes from `<h1>Café Angular</h1><p>Fresh coffee, ordered online.</p>` to `<h1>Welcome</h1>` without mentioning it, and `app.ts` drops `title = signal('cafe')` and `styleUrl`.
     - **Ch 3.3 → 3.4**: Lesson 3.3 adds `p { color: red; }` to `menu.css` without removing it; Lesson 3.4 then asks the learner to add and remove it.
     - **Ch 3–4 → Ch 5**: `DrinkCard` is built extensively across Chapters 3–4, then quietly dropped from `Menu` in Chapter 5 (`for-block`, `project-menu-page`). Adding a one-sentence bridge ("We'll bring `DrinkCard` back in Chapter 7 once cards can accept inputs") preserves the storyline.
2. **Forward References & Jargon Discipline**:
   - Almost spotless! `signal()` is consistently deferred to Ch 6, `NgModule` / `*ngIf` are handled accurately, and cross-chapter references match `content/topics.json` (except `ng build` → Ch 19 in Lesson 1.2; `@Service` in Lesson 2.3 was coordinator-verified accurate for Angular 22).
   - Tiny terminology drifts: `"component = HTML + code"` (1.1) vs `"HTML + code + styles"` (3.1); `"binding"` used in 4.1 before being defined in 4.2; `"list"` (Ch 2) switching to `"array"` (5.2) without equating them.
3. **Angular 22 Alignment**:
   - Impressively up-to-date overall: zoneless-accurate event binding explanation, implicit standalone, Angular 20+ suffix-free filenames, Vitest, `--ai-config=none`, `public/` static folder, `[aria-label]` support, exact `NG8113`/`NG8111`/`NG5002`/`NG8001`/`NG8002`/`NG05104` diagnostics.
   - Zero critical bugs (`@Service` in 2.3 verified valid in Angular 22), plus a few small accuracy polishes (`NgModule`/`standalone: true` version row in 1.1, `.prettierrc` in 1.3, `disabled="{{ soldOut }}"` mechanism in 4.2 & `templates-06`, and the `readonly status` `TS2678` trap in 5.3).
4. **Glossary (`content/glossary.json`)**:
   - All Batch 1 `definedIn` slugs are valid and match the lesson where each term is formally introduced. No broken links or missing definitions for Ch 1–5.

---

# Batch 2 Audit Report: Track 1 Foundations (Chapters 6–8)

Scope audited: **14 lessons** (`signals`, `component-communication`, `lifecycle`) + **29 quiz questions** (`signals-01`–`12`, `component-communication-01`–`09`, `lifecycle-01`–`08`).  
Structural validation check (`validate-course.mjs`): All 14 lessons satisfy section order, code block length (≤ 25 lines), Recap bullets (3–6), and Common mistakes bullets (1–5).

---

## Chapter 6: Signals (`signals`)

### 1. `signals.md` — Reactivity and signals
1. **Lesson Overview**
   - **Slug / Title / Kind**: `signals` / "Reactivity and signals" / `concept`
   - **Goal**: Store changing data in signals, read with `()`, change with `set()` and `update()`, and explain why the page follows.
   - **Main concepts**: Why plain fields don't trigger updates outside template events (zoneless), reactivity, change detection, `signal()`, `set()`, `update()`, dependency tracking.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Line 80 (Broken import path)**: `import { Drink } from './drink';` in `src/app/menu/menu.ts` fails with `TS2307`. Everywhere else (`for-block.md:24`, `project-cart-total.md:77`, `project-cart-panel.md:111`), `drink.ts` lives at `src/app/drink.ts`, so this must be `import { Drink } from '../drink';`.
   - **Line 129 (Oversimplification)**: "only data that **changes** and is **shown** needs one." Changing state that feeds a `computed()` or `effect()` also needs a signal even if not directly interpolated. Correction: "data that **changes** and drives the template, a `computed()`, or an `effect()`."
   - **Verified accurate**: Zoneless `setTimeout` behavior (lines 23–37), template-event click triggering view check (lines 47–49), component-wide template check (line 156), `[Signal (count): 0]` dev-mode `toString()` with `debugName` and `NG8109` (lines 175–176).
3. **Content Completeness**
   - Does not briefly mention signal equality semantics (`Object.is` — setting the same value does not notify), which is the foundation for lesson 6.2.
   - Line 178 introduces `WritableSignal<number>` inside a TS error without explaining what `WritableSignal` means.
4. **Clarity & Writing**
   - **Line 99**: `add(drink: Drink): void` declares an unused `drink` parameter (carried over for continuity with 6.2). A 1-phrase note prevents confusion.
   - **Line 178**: Add a parenthetical explaining `WritableSignal<number>` is TypeScript's type for a signal holding a number.
5. **Teaching Quality**
   - Strong motivation with the broken `setTimeout` demo under zoneless Angular 22, clear box analogy, crisp sequence diagram, and well-chosen common mistakes.
   - *Recommendation*: Fix line 80 import immediately; add 1 sentence on `Object.is` equality or leave a clean bridge to 6.2.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: **8**, Completeness: **8**, Clarity: **9**, Writing: **9**, Teaching: **9**.

---

### 2. `immutable-updates.md` — Immutable updates: lists and objects in signals
1. **Lesson Overview**
   - **Slug / Title / Kind**: `immutable-updates` / "Immutable updates: lists and objects in signals" / `task`
   - **Goal**: Create a typed list signal, add/remove/change items immutably, and explain why `push()` is not enough.
   - **Main concepts**: Generic `signal<Drink[]>([])`, spread `[...items, drink]`, immutable updates, `filter`, `map`, object spread `{ ...o, note }`.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Line 72 (Incomplete mental model)**: "`set()` and `update()` are the **only** ways to tell a signal something changed." This omits **reference equality (`Object.is`)**. Calling `this.cart.update((items) => { items.push(drink); return items; })` *does* call `update()`, yet STILL fails to notify consumers because the returned array reference is identical (`Object.is(oldArr, newArr) === true`). Correction: "`set()` and `update()` notify a signal **only when given a new reference** (Angular compares old and new values with `Object.is`)."
   - **Verified accurate**: `signal([])` inferring `never[]` (`TS2322`), `push()` appearing to work on click because template events re-check `@for` while `computed()` stays stale (lines 82–86).
3. **Content Completeness**
   - Add a quick warning against mutating inside `update()` and returning the same array (`items.push(drink); return items;`).
   - Add a 1-sentence note that spread (`...`) makes a shallow copy, and briefly note `{ ...o, note }` is shorthand for `{ ...o, note: note }` (line 125).
   - Line 65 (`track $index`): briefly explain *why* (`track item.id` would produce duplicate keys when the same drink is added twice).
4. **Clarity & Writing**
   - **Lines 57–63**: Comment says `<!-- src/app/menu/menu.html -->` without indicating this replaces only the counter line (keep the drinks `@for` loop with Add buttons!). Beginners following literally may delete the menu buttons. Change comment to `<!-- src/app/menu/menu.html (replace the counter line; keep the drinks loop) -->`.
5. **Teaching Quality**
   - Excellent summary table of immutable array operations (`spread`, `filter`, `map`, `set([])`) and clear explanation of `({ ...o, note })` parentheses.
   - *Recommendation*: Add reference-equality (`Object.is`) explanation and clarify `menu.html` edit scope in Step 2.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: **8**, Completeness: **8**, Clarity: **8**, Writing: **9**, Teaching: **9**.

---

### 3. `computed-signals.md` — Computed signals
1. **Lesson Overview**
   - **Slug / Title / Kind**: `computed-signals` / "Computed signals" / `task`
   - **Goal**: Create computed signals, chain them, and explain when they run and why they are read-only.
   - **Main concepts**: `computed()`, dependency tracking, chaining computed signals, lazy & cached evaluation, read-only & pure computations.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 120–121 (Factual gap + contradiction with 6.4)**: "Keep the function **pure**: it should only read signals and return a value. Logging, saving or changing other signals belongs in an effect, the subject of lesson 6.4."
     1. Writing to signals inside `computed()` is forbidden at runtime (`NG0600: Writing to signals is not allowed in a computed`), not just a style guideline.
     2. Saying "changing other signals belongs in an effect" directly contradicts lesson 6.4 ("Effects are not for derived values").
     - *Correction*: "Keep the function **pure**: it should only read signals and return a value (writing to another signal inside `computed()` throws `NG0600`). Side effects such as logging or saving belong in an `effect()` (lesson 6.4); changing state in response to user actions belongs in your methods."
   - **Line 50 (Continuity bug)**: "**Result:** add Cappuccino, Latte and Mocha. The page shows *Drinks in your order: 3* and *Total $13*." `Mocha` ($5) does not exist in `Menu.drinks` yet — `signals.md:87–91` only has Espresso ($3), Cappuccino ($4), Latte ($4); Mocha isn't added until lesson 6.5 (`project-cart-total.md:43`). Correction: use Espresso, Cappuccino, and Latte (`Total $11`), or instruct adding Mocha first.
3. **Content Completeness**
   - Worth a 1-sentence note on **dynamic dependency tracking**: in line 74 (`this.promo() === 'SPRING' && this.count() > 0`), `count` is only tracked when `promo()` equals `'SPRING'` because of `&&` short-circuiting.
4. **Clarity & Writing**
   - **Line 79**: "everything **above** it in the chain stays correct" conflicts with the flow diagram (lines 61–67) where derived signals sit below/downstream of `cart`. Change "above it" to "downstream of it" or "built on it".
5. **Teaching Quality**
   - Flow diagram + sequence diagram make lazy/cached evaluation crystal clear; great comparison with template methods (line 106).
   - *Recommendation*: Fix lines 50 and 120–121.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: **7**, Completeness: **8**, Clarity: **8**, Writing: **9**, Teaching: **9**.

---

### 4. `effects.md` — Effects
1. **Lesson Overview**
   - **Slug / Title / Kind**: `effects` / "Effects" / `concept`
   - **Goal**: Create an effect for a side effect, clean up with `onCleanup`, and recognise when `computed()` is better.
   - **Main concepts**: Side effects, `effect()`, asynchronous batched execution, `localStorage` syncing, `onCleanup`, injection context (`NG0203`), anti-pattern of derived state in effects.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 69–76 (Practical logic bug in example)**: "Saving the cart, so it survives a page reload, is a typical effect: `effect(() => localStorage.setItem('cart', JSON.stringify(this.cart())))`." Because `effect()` always runs once at startup with `cart = signal<Drink[]>([])`, reloading the page **immediately overwrites** `localStorage['cart']` with `'[]'` unless `cart` is initialized from `localStorage.getItem('cart')` first! Either note that you also read `localStorage` when initializing `cart`, or avoid claiming this snippet alone makes the cart survive reload.
   - **Verified accurate**: Asynchronous batched execution (lines 52–57), `onCleanup` before re-run and destroy (lines 100–101), signal writes allowed in Angular 22 (no `allowSignalWrites` flag) yet discouraged for derived state (lines 120–124), `NG0203` injection context error (line 128).
3. **Content Completeness**
   - Explicitly state that Angular automatically destroys the `effect()` when the component is destroyed (currently left unstated until lesson 8.2).
   - Mention the infinite-loop hazard if an effect both reads and writes the same signal (and brief pointer to `untracked()` / `linkedSignal()` for later).
   - Optional brief note that `document.title` and `localStorage` are browser-only APIs (relevant if SSR is enabled).
4. **Clarity & Writing**
   - Clean, idiomatic prose; the `computed()` vs `effect()` comparison table (lines 59–63) is very effective.
5. **Teaching Quality**
   - Excellent mental model of effects as syncing signals to non-signal worlds; `onCleanup` timer example is concrete and memorable.
   - *Recommendation*: Fix the `localStorage` reload caveat (lines 69–76) and state auto-cleanup on destroy.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: **8**, Completeness: **8**, Clarity: **9**, Writing: **9**, Teaching: **9**.

---

### 5. `project-cart-total.md` — Project: the cart total
1. **Lesson Overview**
   - **Slug / Title / Kind**: `project-cart-total` / "Project: the cart total" / `build`
   - **Goal**: Build a cart storing source data in signals, deriving numbers with `computed()`, and syncing tab title with `effect()`.
   - **Main concepts**: Combining `signal()`, immutable updates, chained `computed()`, `effect()`, `#code` template ref, `@for`/`@empty`/`@if`.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - No technical accuracy issues found. All imports (`'../drink'`), types, signals, computed chains, `effect()`, template syntax, and verification math (`$4+$4+$5=$13`, `-$1=$12`, remove Latte -> `$9`/`$8`, clear -> `$0` with hidden discount line) are 100% accurate.
3. **Content Completeness**
   - Minor accessibility note: `<input #code placeholder="Promo code" ... />` (line 143) lacks an accessible `<label>` or `aria-label`.
4. **Clarity & Writing**
   - **Lines 74–120**: `Menu` class is split across two TS code fences to satisfy the 25-line rule; first fence lacks closing `}`, second lacks class wrapper. Labeled `(the rest of the class)` which helps, though beginners copying chunks may trip on the missing brace.
   - **Lines 64–70**: `## Check your work` uses a numbered list (`1.`–`5.`), whereas `project-cart-panel.md` uses bullets — minor cross-project formatting inconsistency.
5. **Teaching Quality**
   - Great capstone for Chapter 6: ASCII wireframe, clear step-by-step build instructions, thorough test checklist including the edge case where `promo` stays `'SPRING'` after clearing the cart.
6. **Verdict & Scores**: **PASS** — Accuracy: **10**, Completeness: **9**, Clarity: **9**, Writing: **9**, Teaching: **10**.

---

## Chapter 7: Component Communication (`component-communication`)

### 6. `inputs.md` — Inputs
1. **Lesson Overview**
   - **Slug / Title / Kind**: `inputs` / "Inputs" / `task`
   - **Goal**: Declare required and optional inputs, pass values from a parent, and read them as signals.
   - **Main concepts**: `input.required<T>()`, `input<T>()`, `input(default)`, `booleanAttribute` transform, `computed()` on inputs, one-way data flow (don't mutate inputs).
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 55–63 (Missing required `imports` step — causes `NG8001`!)**: The direct prerequisite is `project-cart-total.md`, where `Menu` does NOT import `DrinkCard` (`@Component({ selector: 'app-menu', templateUrl: './menu.html' })`). Step 3 tells the learner to put `<app-drink-card [drink]="drink" />` in `menu.html` without telling them to import `DrinkCard` and add `imports: [DrinkCard]` to `Menu`! Unlike `two-way-binding.md:47` and `content-projection.md:47`, this omission breaks the build with `NG8001`.
   - **Lines 110–111 (Unexplained / hard-to-reproduce claim)**: "In a test of exactly this, the menu showed the new price while the card itself kept showing the old one." If `DrinkCard` displays `{{ drink().price }}` (Step 2) and mutates `this.drink().price = 5` in its own click handler, clicking marks `DrinkCard` dirty so *both* update — the stale-card symptom occurs specifically when the card reads a `computed()` (like `label()` on line 76) or when a *different* `OnPush` component holds the same object reference! State *why* it stays stale so the mental model is rock-solid.
   - **Line 65 (Continuity mismatch)**: Lists 3 drinks (*Espresso, Cappuccino, Latte*) instead of the 4 drinks (including *Mocha $5*) established in lesson 6.5.
3. **Content Completeness**
   - Mention `numberAttribute` alongside `booleanAttribute` (1 phrase).
   - Briefly preview that reading an unset `input.required()` fails at compile time (`NG8118`) or runtime (`NG0950`), deferred to Chapter 8.
4. **Clarity & Writing**
   - Very clear table of input kinds (lines 86–91) and great explanation of static attribute `note="extra hot"` vs bound expression `[highlight]="$first"`.
5. **Teaching Quality**
   - Clean progression from hard-coded `DrinkCard` to reusable input-driven card; strong Common mistakes section (`NG8008`, `NG8002`, `NG8109`).
   - *Recommendation*: Add `imports: [DrinkCard]` instruction to Step 3 and clarify lines 110–111.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: **7**, Completeness: **8**, Clarity: **9**, Writing: **9**, Teaching: **9**.

---

### 7. `outputs.md` — Outputs
1. **Lesson Overview**
   - **Slug / Title / Kind**: `outputs` / "Outputs" / `task`
   - **Goal**: Declare an output, emit a value from the child, and handle it in the parent with an event binding.
   - **Main concepts**: `output<T>()`, `emit(value)`, `$event`, data down / events up, `output<void>()`, output naming conventions.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - No technical accuracy issues found. `output<Drink>()`, `added.emit(drink())`, `(added)="add($event)"`, `output<void>()`, past-tense naming avoiding native DOM event names, and the Common mistakes (`TS2349`, `TS2554`, silent failure on mismatched event names) are all accurate for Angular 22.
3. **Content Completeness**
   - Explicitly note in the main prose (not only via `TS2349` in Common mistakes) that unlike `input()`, an `output()` is **not a signal** — you never read it with `()`.
   - Optional: note `output()` without `<void>` also defaults to `void`, and avoid `on` prefixes (`onAdded`).
4. **Clarity & Writing**
   - Crisp, concise, zero jargon bloat. Sequence diagram (lines 79–92) clearly traces the round-trip from click to signal update.
5. **Teaching Quality**
   - One of the strongest lessons in Batch 2. Clear, actionable, and builds directly on `inputs.md`.
6. **Verdict & Scores**: **PASS** — Accuracy: **10**, Completeness: **9**, Clarity: **10**, Writing: **10**, Teaching: **10**.

---

### 8. `two-way-binding.md` — Two-way binding and model inputs
1. **Lesson Overview**
   - **Slug / Title / Kind**: `two-way-binding` / "Two-way binding and model inputs" / `task`
   - **Goal**: Create a component with a `model()` input and bind it two ways from the parent with `[( )]`.
   - **Main concepts**: `model()`, banana-in-a-box `[( )]`, desugaring to `[value]` + `(valueChange)`, passing signal reference without `()`, when to use `model()` vs `input()`/`output()`.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 88–89 (Slight simplification)**: "The child only sends a new value through `valueChange`, and the parent's signal stores it." Strictly speaking, `model()` is also a writable signal in the child with its own local value (so `QtyStepper` still works standalone without a parent binding, or with one-way `[value]`); when bound via `[(value)]="quantity"`, Angular keeps both in sync. Worth a 1-sentence clarification.
   - **Line 25 vs 33–37 (CLI mismatch)**: `ng g c qty-stepper` generates separate `.html`/`.css` files by default (`templateUrl`), whereas Step 1 writes an inline `template: \`...\``. Mention `ng g c qty-stepper --inline-template` (or tell learners to put the HTML in `qty-stepper.html`).
   - **Verified accurate**: `[(value)]="quantity"` (signal ref without `()`), desugaring to `[value]="quantity()" (valueChange)="quantity.set($event)"`, `NG5002` on `[(value)]="quantity()"`.
3. **Content Completeness**
   - Mention `model.required<T>()` exists (parallel to `input.required<T>()`).
   - Note that passing a `computed()` (read-only signal) to `[(value)]` is a type error because Angular needs a `WritableSignal`.
4. **Clarity & Writing**
   - Very clear explanation of `[( )]` desugaring and excellent decision table ("When to use it", lines 95–98).
5. **Teaching Quality**
   - Practical `QtyStepper` example with disabled floor guard `[disabled]="value() <= 1"`.
   - *Recommendation*: Align `ng g c` command with inline template or external file, and add a brief mention of `model.required()`.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: **9**, Completeness: **8**, Clarity: **9**, Writing: **9**, Teaching: **9**.

---

### 9. `content-projection.md` — Content projection
1. **Lesson Overview**
   - **Slug / Title / Kind**: `content-projection` / "Content projection" / `task`
   - **Goal**: Build a component that shows HTML its parent gives it, in one or more named slots.
   - **Main concepts**: `<ng-content />`, multi-slot `select="[attr]"`, fallback content, parent ownership/compilation scope, eager instantiation inside `@if`, `ngProjectAs`.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 89–101 & 136–137 (Critical missing Angular 22 caveat)**: Fallback content is determined **statically at creation/compile time**. Wrapping projected content in `@if` in the parent (e.g., `@if (showFooter()) { <button panel-footer>Order</button> }`) does **NOT** show the fallback when `showFooter()` is `false`, because the `@if` block itself is projected into the slot! Line 136 ("Something was projected into the slot, even if it shows nothing") is too vague to prevent this very common pitfall. Explicitly name `@if` and static fallback resolution.
   - **Line 118 (Imprecise remedy)**: "To delay creating content until it is needed, chapter 17 shows `@defer`." While `@defer` defers loading in the parent template, when the *child* controls whether/when projected markup is instantiated (like the `@if (open())` panel right above!), the Angular pattern is passing an `<ng-template>` and rendering it with `ngTemplateOutlet` (or using `@defer (when open)` only if the *parent* owns `open`). Clarify this so learners don't expect `@defer` inside `Panel` to stop eager projection.
   - **Line 29 vs 37–42**: Same minor `ng g c panel` vs inline `template`/`styles` mismatch as `two-way-binding.md`.
   - **Verified accurate**: Multi-slot `select`, fallback syntax, parent method/CSS scope, `@if (open())` wrapping `<ng-content>` still instantiating projected components eagerly (lines 111–116), `ngProjectAs` (lines 120–127).
3. **Content Completeness**
   - Add the static fallback + `@if` caveat explicitly.
   - Brief note that `select` supports standard CSS selectors (tag, `.class`, `[attr]`), not only attributes.
4. **Clarity & Writing**
   - Very clear structure; `ngProjectAs` explanation is unusually approachable for beginners.
5. **Teaching Quality**
   - Strong practical `Panel` example; the "Whose content is it?" section preempts the #1 misconception about `<ng-content>` inside `@if`.
   - *Recommendation*: Make the static fallback / `@if` pitfall explicit and refine line 118.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: **8**, Completeness: **8**, Clarity: **9**, Writing: **9**, Teaching: **9**.

---

### 10. `smart-and-presentational.md` — Smart and presentational components
1. **Lesson Overview**
   - **Slug / Title / Kind**: `smart-and-presentational` / "Smart and presentational components" / `concept`
   - **Goal**: Decide which component owns data, and design presentational components with inputs and outputs only.
   - **Main concepts**: Smart (container) vs presentational (UI) components, unidirectional data flow, communication channel selection table, prop drilling (motivating Chapter 11 services).
   - **Level**: Beginner.
2. **Technical Accuracy**
   - No technical accuracy issues found. Accurately notes presentational components may hold local UI-only state (line 32) and derive values with `computed()` from inputs (lines 64, 70–73).
3. **Content Completeness**
   - Complete for beginner level; nice forward pointers to view queries (8.3) and services (Ch 11).
4. **Clarity & Writing**
   - Exceptionally clear tables and component tree diagram (lines 45–50). No issues.
5. **Teaching Quality**
   - Directly bridges theory (`CartPanel` example) into the Chapter 7 build project (`project-cart-panel.md`).
6. **Verdict & Scores**: **PASS** — Accuracy: **10**, Completeness: **10**, Clarity: **10**, Writing: **10**, Teaching: **10**.

---

### 11. `project-cart-panel.md` — Project: the cart panel
1. **Lesson Overview**
   - **Slug / Title / Kind**: `project-cart-panel` / "Project: the cart panel" / `build`
   - **Goal**: Refactor `Menu` into a smart parent with presentational `DrinkCard` and `CartPanel` children connected by inputs and outputs.
   - **Main concepts**: Component decomposition, `input.required()`, `output()`, `computed()` in presentational components, smart parent state ownership.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Line 125 (Poor JS/TS pattern — return-assignment in `effect`)**:
     ```typescript
     effect(() => (document.title = `Corner Café (${this.count()})`));
     ```
     Uses an expression-bodied arrow returning the assigned `string` (triggers ESLint `no-return-assign` and looks baffling to beginners with extra parentheses). Replace with block body — zero extra lines:
     ```typescript
     effect(() => { document.title = `Corner Café (${this.count()})`; });
     ```
   - **Lines 14, 16–30, 41–42 (Continuity contradiction)**: Line 14 says "the page **looks the same**" and Step 3 says "Remove everything else that the children now do", yet the solution silently **drops** the promo code (`promo`, `discount`, `toPay`, `applyPromo`) and the *Drinks in your order: N* line built in lesson 6.5 (`project-cart-total.md`)! Tell learners explicitly: "To keep this refactor focused on component communication, we leave out the promo code from chapter 6."
3. **Content Completeness**
   - Complete solution for `DrinkCard`, `CartPanel`, `Menu`, and CSS layout.
4. **Clarity & Writing**
   - **Lines 115, 118–119, 128–130**: Heavily compressed single-line formatting (two drinks per line, single-line decorator and methods) solely to fit the 25-line limit — harder for beginners to read than earlier lessons. Splitting `menu.ts` cleanly or trimming whitespace slightly while keeping readable line breaks would help.
   - **Lines 51–55**: Uses bullets (`-`) in `Check your work`, unlike numbered steps in `project-cart-total.md`.
5. **Teaching Quality**
   - Great refactoring exercise; bullet 5 of `Check your work` ("`DrinkCard` and `CartPanel` contain no `signal()` and never change data") reinforces the architecture rule directly.
   - *Recommendation*: Fix line 125 return-assignment and acknowledge dropping the promo code from Ch 6.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: **8**, Completeness: **8**, Clarity: **8**, Writing: **8**, Teaching: **9**.

---

## Chapter 8: Lifecycle (`lifecycle`)

### 12. `lifecycle-hooks.md` — Lifecycle hooks
1. **Lesson Overview**
   - **Slug / Title / Kind**: `lifecycle-hooks` / "Lifecycle hooks" / `concept`
   - **Goal**: Name the main lifecycle moments in order and choose the right hook (or no hook) for a job.
   - **Main concepts**: Lifecycle sequence (`constructor`, `ngOnChanges`, `ngOnInit`, `ngAfterViewInit`, `afterNextRender`, `ngOnDestroy`), `implements OnInit`, why inputs aren't available in constructor (`NG8118`), replacing `ngOnChanges` with `computed()`.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Line 91 (TECHNICAL ERROR — leads learners straight into `NG0203`!)**:
     `| Create effects, timers that do not need inputs | constructor (lesson 6.4) |`
     Grouping `effects` with "that do not need inputs" implies that an `effect()` needing inputs belongs in `ngOnInit` (line 92: "Work that needs input values"). Calling `effect()` inside `ngOnInit` **crashes with `NG0203`**! In Angular, `effect()` **must** be created in the `constructor` (or a field initializer) *even when it reads required inputs*, because effects execute asynchronously after inputs are set.
     - *Correction*: `| Create effects (even ones that read inputs), or timers that do not need inputs | constructor (lesson 6.4) |`
   - **Lines 26–27, 54, 93 (Confusing/incorrect categorization of `afterNextRender`)**: Line 26 defines a lifecycle hook as "a method with a special name, such as `ngOnInit`", and line 54 places `afterNextRender(fn)` in the "Hook" column without showing how to call it or stating that `afterNextRender` is **NOT a class method** — it is a **function imported from `@angular/core` and called in the constructor (injection context)**! Beginners will try writing `afterNextRender(): void {}` as a method.
   - **Line 51 (Missing caveat)**: `ngOnChanges` only runs before `ngOnInit` if the component has bound inputs (skipped if no inputs are bound).
   - **Line 87 (Inconsistent example identifier)**: Error quotes `'name'` (from the unnamed trace on line 38) while the component right above (`DrinkCard`, line 71) and Common mistakes (line 122) use `'drink'`. Change line 87 to `'drink'`.
3. **Content Completeness**
   - Briefly mention `afterEveryRender` (renamed from `afterRender` in Angular 20) alongside `afterNextRender`, and show a 3-line snippet of `afterNextRender(() => ...)` inside `constructor()`.
   - Mention that reading an unset required input at runtime (outside the constructor check) throws `NG0950` (complementing compile-time `NG8118`).
   - Line 57: briefly note that `ngDoCheck` (and `ngAfterContentChecked`/`ngAfterViewChecked`) run on every change detection cycle, explaining why to avoid them.
4. **Clarity & Writing**
   - Line 53 ("The component's HTML is on the page") blurs the SSR difference between `ngAfterViewInit` (runs on server & browser after view init) and `afterNextRender` (browser-only after DOM render). Tightening line 53 to "The component's view is initialized" makes the distinction with line 54 sharper.
5. **Teaching Quality**
   - Great "Do you need a hook?" section modernizing lifecycle thinking around signals; concrete log trace (lines 36–46) is very readable.
   - *Recommendation*: Fix line 91 (`effect()` + inputs in constructor) and clarify `afterNextRender` is a function called in `constructor`, not a method.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: **6**, Completeness: **7**, Clarity: **8**, Writing: **9**, Teaching: **8**.

---

### 13. `cleanup.md` — Cleanup: ngOnDestroy and DestroyRef
1. **Lesson Overview**
   - **Slug / Title / Kind**: `cleanup` / "Cleanup: ngOnDestroy and DestroyRef" / `task`
   - **Goal**: Find work that outlives its component and stop it with `ngOnDestroy` or `DestroyRef`.
   - **Main concepts**: Memory leaks, `setInterval`/`clearInterval`, `ngOnDestroy()`, `inject(DestroyRef).onDestroy()`, what needs manual cleanup vs what Angular cleans up.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 64 & 75 (Broken verification demo)**: Step 1 (lines 45–48) logs `console.log('tick', this.seconds())` inside `setInterval`. Step 2 (line 64) **deletes `console.log`** when refactoring to `ngOnDestroy`, and then line 75 claims "**Result:** after the button removes the countdown, the console stays quiet." Without `console.log`, the console is quiet *even while the countdown is alive* and even if `clearInterval` were missing! Keep `console.log('tick', this.seconds())` in Step 2 (and ideally in the `DestroyRef` block too) so the learner can actually observe ticks stopping on removal.
   - **Lines 89–99 (Missing injection-context warning for `inject(DestroyRef)`)**: Does not warn that `inject(DestroyRef)` can only be called in an injection context (constructor or field initializer) — calling it inside `ngOnInit` or a method throws `NG0203`! Adding 1 sentence ("Call `inject(DestroyRef)` in the constructor or save it in a field `private readonly destroyRef = inject(DestroyRef)` if you need it later in a method or `ngOnInit`") prevents a very common crash.
   - **Lines 53–54 (Continuity / missing instructions)**: Tells the learner to use `@if (happyHour()) { <app-countdown /> }` in `Menu` without reminding them to generate `Countdown`, add `Countdown` to `Menu`'s `imports`, and declare `happyHour = signal(true)` (which was not in `Menu` at the end of Ch 7!).
3. **Content Completeness**
   - In the cleanup table (line 108), briefly note `removeEventListener` must receive the same function reference (or mention `AbortController` / Angular's `Renderer2.listen` later).
   - Optional brief note that in SSR apps, timers should only be started in the browser (`afterNextRender`).
4. **Clarity & Writing**
   - Clear, well-paced explanation of why leaks happen and what Angular cleans up automatically (lines 112–113).
5. **Teaching Quality**
   - Seeing the leak in the console first and then fixing it is great pedagogy — once Step 2 keeps `console.log` so the fix is genuinely verifiable!
   - *Recommendation*: Restore `console.log` in Step 2, add the `inject(DestroyRef)` injection-context rule, and add the missing `Menu` setup steps on line 53.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: **7**, Completeness: **8**, Clarity: **8**, Writing: **9**, Teaching: **8**.

---

### 14. `view-queries.md` — View queries and content queries
1. **Lesson Overview**
   - **Slug / Title / Kind**: `view-queries` / "View queries and content queries" / `task`
   - **Goal**: Use `viewChild()` to focus an element and call a child's method, and `contentChildren()` to count projected components.
   - **Main concepts**: `viewChild()`, `viewChild.required()`, `ElementRef<HTMLInputElement>`, `afterNextRender()`, querying child components, `contentChild()` / `contentChildren()`.
   - **Level**: Beginner.
2. **Technical Accuracy**
   - **Lines 105–132 (CRITICAL missing Angular 22 caveat — `{ descendants: true }`)**: `contentChildren(DrinkCard)` only queries **direct children** by default unless `{ descendants: true }` is passed! In `project-cart-panel.md:137`, learners wrapped `<app-drink-card>` inside `<div class="cards">`. If a learner projects `<div class="cards">...<app-drink-card />...</div>` into `<app-panel>`, `contentChildren(DrinkCard)` returns **`[]` (`0 drinks`)**! Must explicitly explain direct-children default and `{ descendants: true }`.
   - **Lines 68–71 & 135–136 (Missing `ngOnInit` timing caveat / `NG0950`)**: Warns that reading `viewChild.required()` in the `constructor` fails with `NG8118`, but never mentions that view queries are **ALSO unavailable in `ngOnInit`** (optional `viewChild()` returns `undefined`, `viewChild.required()` throws runtime error **`NG0950`**)! Right after lesson 8.1 trained learners to move constructor code to `ngOnInit`, this is a prime trap. Explicitly contrast: inputs are ready in `ngOnInit`, view queries are only ready from `ngAfterViewInit` / `afterNextRender` onward (and inside `effect()`).
   - **Verified accurate**: `viewChild.required<ElementRef<HTMLInputElement>>('box')` returning `ElementRef`, `afterNextRender` inside `constructor()`, `this.box().nativeElement.focus()`, `NG8118` in constructor, optional chaining `this.panel()?.focusSearch()`.
3. **Content Completeness**
   - Add `{ descendants: true }` for `contentChildren()` (and note `contentChild()` already defaults to `{ descendants: true }`? Wait: in Angular, `contentChild` defaults to `{ descendants: true }` while `contentChildren` defaults to `{ descendants: false }` — keep the focus on `contentChildren(DrinkCard, { descendants: true })`!).
   - Clarify `ngOnInit` vs `ngAfterViewInit` / `afterNextRender` timing and mention `NG0950`.
   - Briefly show how `Menu` renders `<app-panel>` with projected `<app-drink-card>`s (since `Panel` wasn't part of `project-cart-panel.md`).
4. **Clarity & Writing**
   - **Line 77 vs 82**: Story mismatch — line 77 says the menu has a button *"I have a promo code"* that should focus the panel's field, yet the field placeholder is `"Search"` (line 37) and the method is `focusSearch()` (line 82). Change the button text to *"Search drinks"* (or align the field/method name).
5. **Teaching Quality**
   - Very clear progression from DOM element query -> child component query -> content query; great caution against overusing queries instead of inputs/outputs (lines 100–103).
   - *Recommendation*: Add `{ descendants: true }` caveat, add `ngOnInit`/`NG0950` timing warning, and fix the line 77 story mismatch.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: **7**, Completeness: **7**, Clarity: **8**, Writing: **9**, Teaching: **8**.

---

## Quiz Review (Chapters 6–8 — 29 Questions)

**Summary**: **26 / 29 questions pass cleanly** with accurate Angular 22 answers, clear prompts, and helpful explanations. **3 questions flagged** for improvements (no wrong answer keys):

1. **`signals-10`** (`effects`, `match-pair` — **Moderate design flaw**):
   - *Problem*: Two pairs repeat `effect()` and copy exact keywords from left to right ("Put the count in the browser tab" -> `` `effect()` with document.title ``; "Save the cart to **localStorage**" -> `` `effect()` with **localStorage** ``), making the match trivial word-spotting instead of testing understanding.
   - *Proposed fix*: Replace the 4th pair with `onCleanup()` so all 4 right-side tools are distinct without leaking keywords:
     - "Hold the cart the user fills" -> `` `signal()` ``
     - "Calculate the total price from the cart" -> `` `computed()` ``
     - "Sync the count to the browser tab" -> `` `effect()` ``
     - "Stop an old timer before an effect runs again" -> `` `onCleanup()` ``
2. **`signals-05`** (`computed-signals`, `multiple-choice` — **Minor ambiguity**):
   - *Problem*: Prompt shows `total = computed(() => …)` without mentioning `cart`, yet option `b` says "Angular calculates it again when `cart` changes". Also, strictly speaking, `computed()` is lazy — it marks dirty when `cart` changes and recalculates when read.
   - *Proposed fix*: Show `total = computed(() => this.cart().reduce(…))` in the prompt (or change option `b` to "Angular recalculates it when a signal it reads changes and `total()` is read").
3. **`signals-02`** (`signals`, `match-pair` — **Minor formatting consistency**):
   - *Problem*: Right-side code items (`count()`, `count.set(5)`, `count.update((n) => n + 1)`) lack backticks, unlike `signals-10` and `component-communication-05`.
   - *Proposed fix*: Wrap the three right-side expressions in backticks.

*(Tiny bonus note on `lifecycle-01`: technically `ngOnChanges` only runs before `ngOnInit` when the component has bound inputs — adding "for a component with inputs" to the prompt makes it 100% airtight. All other 25 questions — `signals-01`, `03`, `04`, `06`–`09`, `11`, `12`; `component-communication-01`–`09`; `lifecycle-02`–`08` — passed cleanly!)*

---

## Batch 2 Cross-Lesson Observations

1. **Café / Cart Project Continuity Gaps**:
   - `Menu`'s `drinks` array oscillates between 3 drinks (`signals.md`, `inputs.md`) and 4 drinks with `Mocha $5` (`computed-signals.md` assumes Mocha before `project-cart-total.md` adds it; `inputs.md` drops Mocha again; `project-cart-panel.md` brings it back). Standardizing on the 4-drink list (or explicitly noting when Mocha is added) eliminates friction.
   - `project-cart-panel.md` claims "the page looks the same" as Ch 6 (`project-cart-total.md`), yet silently removes the promo code, discount, and order-count line.
   - `inputs.md`, `cleanup.md`, and `view-queries.md` all assume `Menu` already has imports/fields (`DrinkCard`, `happyHour`, `Panel`) that were either never added in the previous lesson or removed in the preceding chapter project. Adding a quick "(make sure `X` is in `Menu`'s `imports`)" keeps every `Try it` runnable out of the box.
2. **Import Path Drift**: `signals.md:80` uses `'./drink'` while every other lesson uses `'../drink'`.
3. **Injection Context & Reactivity Thread**: Chapters 6 and 8 teach three APIs that require an injection context (`effect()`, `inject(DestroyRef)`, `afterNextRender()`), plus signal inputs/queries with compile-time `NG8118` and runtime `NG0950`. Aligning `lifecycle-hooks.md:91` (where `effect()` belongs even when reading inputs), clarifying `afterNextRender` is a function (not a method), warning about `inject(DestroyRef)` in `ngOnInit`, and warning about `viewChild.required()` in `ngOnInit` will make the Signals <-> Lifecycle <-> Queries mental model completely coherent across all three chapters.
4. **25-Line Limit Side Effects**: In `project-cart-total.md` (split class across two fences) and `project-cart-panel.md` (single-line methods and `effect(() => (document.title = ...))`), the 25-line code block constraint caused awkward formatting. Keep clean block bodies (`effect(() => { ...; })`) even when concise.

---

# Batch 3 Audit Report: Track 2 — Building Real Apps (Chapters 9–12)
Audited 16 lessons + 35 quiz questions against the Angular 22 (v22.3) baseline and `validate-course.mjs` constraints. All 16 lessons pass structural validator limits (code blocks ≤ 25 lines, Recap 3–6 bullets, Common mistakes 1–5 bullets).

---

## Chapter 9: Pipes

### 1. `built-in-pipes` — Built-in pipes
1. **Lesson Overview**
   - **Slug / Title / Kind**: `built-in-pipes` | "Built-in pipes" | `task`
   - **Goal**: Format values with `currency`, `date`, `percent`, `number` and text pipes, pass arguments, chain pipes, and switch the locale.
   - **Main concepts**: Template `|` operator, standalone pipe imports (`@angular/common`), built-in pipes table, colon-separated arguments, left-to-right chaining, `registerLocaleData` and `LOCALE_ID`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Line 73** (`{{ drinks | slice: 0 : 2 }}`): Interpolating an array directly in `{{ ... }}` calls `.toString()`, which renders `[object Object],[object Object]` for an array of `Drink` objects. **Fix**: Use `@for (d of drinks | slice: 0 : 2; track d.id)` or use a string/string-array example such as `{{ 'Espresso' | slice: 0 : 4 }}` (`Espr`).
   - **Line 119** (`{{ 1234.5 | number: '' : 'de' }}`): Passing `''` works only because Angular checks falsiness on `digitsInfo`; passing `undefined` (`{{ 1234.5 | number: undefined : 'de' }}`) is the idiomatic, unambiguous way to skip an optional pipe argument.
   - **Lines 120–122** (`{ provide: LOCALE_ID, useValue: 'de' }`): Misleadingly implies providing `LOCALE_ID` alone switches the app's locale without clarifying that `registerLocaleData(localeDe)` is **still required** at startup (otherwise Angular throws `NG0701: Missing locale data for the locale "de"`), and omits that `LOCALE_ID` is imported from `@angular/core`. **Fix**: Clarify that `registerLocaleData(localeDe)` (in `app.config.ts` or `main.ts`) is still needed alongside `{ provide: LOCALE_ID, useValue: 'de' }` (imported from `@angular/core`).
   - **Line 101** (`{{ ordered | date: 'fullDate' | uppercase }}`): Doesn't mention that `UpperCasePipe` must also be added to `imports` (otherwise `NG8004`).
3. **Content Completeness**
   - Good restraint in deferring `AsyncPipe` until RxJS (Ch 15).
   - Missing a brief note that built-in pipes safely handle `null`/`undefined` (returning `null`/empty output instead of crashing) — very helpful when working with optional/async data.
   - Minor: `lowercase` (`LowerCasePipe`) is omitted from the text-pipe row.
4. **Clarity & Writing**
   - **Line 23**: Calling a pipe "a small function" is fine as an intuitive intro, though lesson 9.2 introduces "Pipe class"; phrasing as "a template helper" or "a small transform used in a template" avoids minor conceptual whiplash.
   - **Lines 112–116**: Comment says `// src/app/receipt/receipt.ts (top of the file, below the imports)` — in real apps `registerLocaleData` belongs in `app.config.ts` or `main.ts` rather than inside a feature component file.
5. **Teaching Quality**
   - Crisp café receipt example, strong "You might think / Actually" callout about `currency: 'EUR'` not converting currencies.
   - **Recommendation**: Add a short Step 3 in `## Try it` so learners actively practice arguments/chaining rather than only basic pipes.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `8` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `8`

---

### 2. `custom-pipes` — Custom pipes
1. **Lesson Overview**
   - **Slug / Title / Kind**: `custom-pipes` | "Custom pipes" | `task`
   - **Goal**: Create a pure custom pipe with an argument, explain when a pure pipe runs, and format values in a class with `formatCurrency`.
   - **Main concepts**: `@Pipe`, `PipeTransform`, `transform()`, pure vs impure pipes, reference equality / immutability, `@angular/common` `format*` functions.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Lines 60, 62, 127**: States a pure pipe runs again "only when its input is a new value" — **incomplete/imprecise**. A pure pipe also re-runs whenever **any of its arguments** change (e.g., changing `unit` in `350 | sizeLabel: unit()`). **Fix**: "only when its input or any of its arguments is a new value."
   - **Lines 69–78**: Demonstrates pure-pipe change detection with a plain mutable class field (`this.cart.push('Mocha')` vs `this.cart = [...this.cart, 'Mocha']`). While a template `(click)` marks the component dirty even in zoneless + `OnPush` Angular 22, teaching plain-field mutation/reassignment conflicts with the course's signal-first Angular 22 model (and fails if `add()` is called outside a template event, e.g., from a timer/service). **Fix**: Use a signal (`this.cart.update((list) => [...list, 'Mocha'])` vs mutating `this.cart().push('Mocha')`).
   - **Line 106** (`protected readonly total = formatCurrency(12.5, inject(LOCALE_ID), '$', 'USD');`): Uses `inject(LOCALE_ID)` without warning that `inject()` only works in a field initializer/constructor (not inside a method), and before `inject()` is formally taught in Ch 11. **Fix**: Add a brief parenthetical `(chapter 11 explains inject; keep it in a field, not a method)` or store `private readonly locale = inject(LOCALE_ID);` in a field first, which also shows how to format dynamically inside methods/computed signals!
3. **Content Completeness**
   - **Prerequisite gap**: Uses `inject(LOCALE_ID)` (Ch 11) with zero forward pointer (unlike 10.3 which adds `(chapter 11 explains inject)`).
   - Good mention of preferring `computed()` over pipes for signal-derived calculations (line 88).
4. **Clarity & Writing**
   - **Line 44**: "Import `SizeLabelPipe` in the component" — slightly ambiguous; say "Import `SizeLabelPipe` and add it to the component's `imports`".
   - **Line 81**: `*1 drinks*` — minor grammar nit in the mock output (use `1 drink` or `1 item(s)` or `count: 1`).
5. **Teaching Quality**
   - `SizeLabelPipe` with union type `'ml' | 'oz'` and showing the `TS2345` compile error is a great, practical demonstration of strict template type checking.
   - Storing `private readonly locale = inject(LOCALE_ID)` as a field and using it in a `computed()` or method would make the TypeScript formatting section much more realistic than formatting a hardcoded `12.5`.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `7` | Completeness `8` | Clarity `8` | Writing `9` | Teaching `8`

---

## Chapter 10: Directives

### 3. `directive-types` — Directive types
1. **Lesson Overview**
   - **Slug / Title / Kind**: `directive-types` | "Directive types" | `concept`
   - **Goal**: Tell components, attribute directives, and structural directives apart, and choose the right one for a job.
   - **Main concepts**: `@Directive`, attribute selectors (`[appHint]`), `host` bindings, component vs attribute directive vs structural directive, decision tree, selector prefixing, silent missing-import behavior.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - No technical accuracy issues found. (`@Directive`, `[appHint]`, `host: { '[attr.title]': 'appHint()' }`, `input.required<string>()` with static attribute binding, and `NG8113` warning are all accurate in Angular 22.)
3. **Content Completeness**
   - Complete and well-scoped for a conceptual overview lesson.
   - Minor note: line 104–105 says a forgotten directive import causes no error; clarifying "for plain attributes like `appHint="..."` (unlike `[appHint]` bindings)" keeps it consistent with lesson 10.2.
4. **Clarity & Writing**
   - **Line 67**: *"You **already** use Angular's own directives: `routerLink` (chapter 12) and `ngModel` (chapter 13) are attribute directives."* — Sequencing/tense error! Learners in Chapter 10 have NOT reached Chapters 12 or 13 yet. **Fix**: *"You will soon use Angular's own directives: `routerLink` (chapter 12) and `ngModel` (chapter 13) are attribute directives."*
5. **Teaching Quality**
   - Very clear mental model, great `tree` decision diagram guiding learners to `@if`/`@for`/`@switch` before custom structural directives, and an immediate working 10-line `Hint` directive example.
6. **Verdict & Scores**
   - **Verdict**: `PASS`
   - **Scores**: Accuracy `10` | Completeness `9` | Clarity `9` | Writing `9` | Teaching `9`

---

### 4. `attribute-directives` — Attribute directives and host bindings
1. **Lesson Overview**
   - **Slug / Title / Kind**: `attribute-directives` | "Attribute directives and host bindings" | `task`
   - **Goal**: Write an attribute directive with an input, host bindings, and host event listeners, and diagnose why a directive does nothing.
   - **Main concepts**: `ng generate directive`, `host` metadata (styles, classes, attributes, events, global listeners), signal inputs with `alias` and `transform`, avoiding direct `ElementRef.nativeElement` mutation, silent directive debugging.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - No technical accuracy issues found. (`input('lightyellow', { alias: 'appHighlight', transform: (value: string) => value || 'lightyellow' })` properly handles bare `appHighlight` passing `''`, `host` bindings follow modern Angular style guide over `@HostBinding`/`@HostListener`, and `active = signal(false)` works cleanly in zoneless + `OnPush` Angular 22.)
3. **Content Completeness**
   - Could briefly mention two common real-world additions in `host`: passing `$event` (`'(keydown)': 'onKey($event)'`) and that directives can also define `output()` (which lesson 10.4 references when discussing `hostDirectives` `outputs`).
   - Minor accessibility note: hover-only `(mouseenter)`/`(mouseleave)` does not fire for keyboard users (not an issue for a purely decorative highlight, nice to note).
4. **Clarity & Writing**
   - Very clear, concise, well-paced. No typos or awkward phrasing.
5. **Teaching Quality**
   - Excellent hands-on example, great `host` syntax reference table, and the `[appHighlight]="'pink'"` trick (line 107) to turn a silent missing-import bug into a loud `NG8002` error is genuinely top-notch practical teaching.
6. **Verdict & Scores**
   - **Verdict**: `PASS`
   - **Scores**: Accuracy `10` | Completeness `9` | Clarity `10` | Writing `10` | Teaching `10`

---

### 5. `structural-directives` — Structural directives
1. **Lesson Overview**
   - **Slug / Title / Kind**: `structural-directives` | "Structural directives" | `task`
   - **Goal**: Write a structural directive that shows its element only when a condition holds, and explain what `*` does.
   - **Main concepts**: `<ng-template>`, `*` microsyntax desugaring, `TemplateRef`, `ViewContainerRef`, `createEmbeddedView()`, `clear()`, `NG8116`, `NG5002`, `<ng-container>`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - Code works in Angular 22 (`effect()` runs during change detection in Angular 19+, so `createEmbeddedView()` / `clear()` updates the DOM properly in zoneless + `OnPush` and SSR). `NG8116` (missing structural directive extended diagnostic) and `NG5002` (multiple template bindings) are verified and accurate.
   - **Minor consistency note (Lines 44 vs 89)**: Line 44 shows `<button *appUnless="soldOut">` (boolean property), while line 89 shows `<button *appUnless="soldOut()">` (signal). Fine, since line 85 explains `soldOut` is a signal, though using `soldOut()` consistently in lines 44–47 avoids any brief confusion.
   - **Line 90**: `soldOut.set(!soldOut())` works, though `soldOut.update((v) => !v)` is more idiomatic.
3. **Content Completeness**
   - **Line 128 & 139**: References `<ng-container>` without a brief reminder of what it does (e.g., "a grouping element that adds no extra DOM node").
   - Does not mention passing a template context object (`createEmbeddedView(this.template, { $implicit: ... })`) — totally fine to omit full syntax for scope, but a 1-sentence note explaining that structural directives can also supply local variables (like `*ngFor`'s `let item`) would tie back cleanly to line 21.
   - Good forward reference on line 78 (`chapter 11 explains inject`).
4. **Clarity & Writing**
   - Very clear "recipe vs dish" analogy and sequence diagram.
   - **Line 134**: "whenever the condition is re-checked" — since `effect()` only re-runs when the `appUnless` signal value changes (not on every CD check), a naive implementation without `shown` only fails if another tracked signal changes inside the `effect()`. Slightly rephrasing to "whenever the effect runs again" or noting why `shown` guards against duplicate views is more accurate.
5. **Teaching Quality**
   - Strong visual sequence diagram and clear guidance to reach for `@if` first.
   - **Recommendation**: Note that `TemplateRef` and `ViewContainerRef` are also the foundation of dynamic rendering; tighten line 134 to match signal-based `effect()` behavior accurately.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `9` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `9`

---

### 6. `directive-composition` — Directive composition: hostDirectives
1. **Lesson Overview**
   - **Slug / Title / Kind**: `directive-composition` | "Directive composition: hostDirectives" | `task`
   - **Goal**: Attach a directive to a component's host with `hostDirectives` and expose its inputs under the component's own names.
   - **Main concepts**: `hostDirectives`, explicit `inputs`/`outputs` exposure and aliasing, encapsulation (consumers only import the component), composition over duplication.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **CRITICAL BROKEN DEMO (Lines 33–42 & 52–56)**: `<app-special-card>` is a custom HTML element, which defaults to CSS `display: inline`, while its template contains a block-level `<p>` (`<p>Today's special: {{ name() }}</p>`). Because `Highlight` applies `background-color` to the **host element** (`<app-special-card>`), an `inline` box wrapping a block `<p>` has zero painted background area in browsers! Hovering over `<app-special-card glow="orange" />` will **NOT** visibly turn the card's background orange unless the component adds `styles: ':host { display: block; }'` (or `host: { style: 'display: block' }`). **Fix**: Add `styles: ':host { display: block; }'` to `SpecialCard` (and briefly note why `:host` needs `display: block` for host background styles).
   - **Line 71–72**: Correctly notes `NG8002` when binding an unexposed name, though showing `[appHighlight]="'orange'"` explicitly (instead of just "Bind a name") prevents confusion with static attribute `appHighlight="orange"`, which fails silently.
   - **Line 105 (Recap)**: Uses shorthand `hostDirectives: [Highlight]`, which was never shown in the lesson body (only `{ directive: Highlight, inputs: [...] }` appeared). **Fix**: Show `hostDirectives: [Highlight]` in row 2 of the table on line 68.
3. **Content Completeness**
   - Missing two important `hostDirectives` facts:
     1. A component can inject its own host directive via `inject(Highlight)` to read or control it programmatically.
     2. Host directives must be standalone (default in Angular 22, relevant when using third-party/legacy libraries) and cannot be applied twice to the same element (`NG0309`).
4. **Clarity & Writing**
   - Very clear explanation of input encapsulation and aliasing (`'appHighlight: glow'`, properly referencing the directive's public alias `appHighlight`).
5. **Teaching Quality**
   - Great motivational scenario and comparison table; fixing the `:host { display: block; }` bug will ensure learners actually see the orange glow when they follow `## Try it`.
6. **Verdict & Scores**
   - **Verdict**: `NEEDS REVISION`
   - **Scores**: Accuracy `6` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `8`

---

## Chapter 11: Dependency Injection

### 7. `services` — Services
1. **Lesson Overview**
   - **Slug / Title / Kind**: `services` | "Services" | `concept` (contains a full `## Try it` walkthrough)
   - **Goal**: Create a service with `ng generate service`, use it from several components with `inject()`, and explain why they share one instance.
   - **Main concepts**: `@Service()`, `inject()`, root-level lazy singleton, component vs service responsibilities, `@Service()` vs `@Injectable({ providedIn: 'root' })`, `NG0203`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - No technical accuracy issues found. Angular 22 `@Service()` decorator, CLI scaffolding (`ng generate service cart` -> `src/app/cart.ts`), lazy singleton behavior, and `@Injectable({ providedIn: 'root' })` comparison are all verified accurate for Angular 22.
   - **Minor polish (Line 131 & 137)**: Saying `@Injectable` is for "older code" is slightly strong since `@Injectable` is NOT deprecated in Angular 22 (still standard and required for some DI setups); line 141 balances it nicely ("both still work"). Adding `import { Injectable } from '@angular/core';` to the line 136 snippet makes it copy-paste complete.
3. **Content Completeness**
   - Clean, focused intro. Worth a 1-sentence note that `@Service()` services are tree-shakable (unused services are omitted from the production bundle).
   - **Metadata note (Line 5)**: `kind: concept` yet has a full 3-step `## Try it` section (allowed by `validate-course.mjs`, though `kind: task` better matches its hands-on format).
4. **Clarity & Writing**
   - Very clear and approachable. The `flow` diagram nicely reinforces how `Menu` and `CartBadge` communicate through one shared `Cart`.
5. **Teaching Quality**
   - Excellent progression from prop drilling (Ch 7.5) to a shared signal-based service.
6. **Verdict & Scores**
   - **Verdict**: `PASS`
   - **Scores**: Accuracy `10` | Completeness `9` | Clarity `10` | Writing `10` | Teaching `10`

---

### 8. `dependency-injection` — Dependency injection and inject()
1. **Lesson Overview**
   - **Slug / Title / Kind**: `dependency-injection` | "Dependency injection and inject()" | `concept`
   - **Goal**: Explain dependency injection, use `inject()` in the right places, and recognize errors when used in the wrong place.
   - **Main concepts**: Dependency, DI, injector, provider, injection context, `NG0203`, constructor DI vs `inject()`, `NG2028` on `@Service()`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - No factual errors found (`NG0203`, `NG2028`, injection context rules, and `@Service()` disallowing constructor DI are all verified accurate for Angular 22).
   - **Minor precision note (Lines 66–78)**: The table only lists field initializers and constructors as allowed injection contexts, yet the quoted `NG0203` error right below (lines 76–78) explicitly mentions `a factory function` and `runInInjectionContext`. Briefly adding factory functions (`useFactory`, route guards/resolvers in Ch 12) and a 1-line note on `runInInjectionContext` bridges that gap cleanly.
3. **Content Completeness**
   - **Missing important API**: Neither this lesson nor 11.3 mentions `inject()` options — especially `{ optional: true }` (`inject(Token, { optional: true })` returns `null` instead of throwing `NG0201`), which is one of the most commonly used `inject()` features.
   - Does not explicitly show a service injecting another service (only hinted in Common mistakes line 123).
4. **Clarity & Writing**
   - Super clear definitions and sequence diagram; strong "You might think / Actually" box explaining *why* DI matters (inversion of control / testability).
5. **Teaching Quality**
   - Very effective conceptual explanation that ties back to `effect()` and `DestroyRef` from Ch 6.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `9` | Completeness `8` | Clarity `10` | Writing `10` | Teaching `9`

---

### 9. `injector-hierarchy` — Providers and the injector hierarchy
1. **Lesson Overview**
   - **Slug / Title / Kind**: `injector-hierarchy` | "Providers and the injector hierarchy" | `concept`
   - **Goal**: Choose between an app-wide service and one per component, and explain how Angular finds a provider.
   - **Main concepts**: Root / component / route injector tree, upward provider lookup, component-scoped `providers: [...]`, accidental second-instance pitfall, `@Service({ autoProvided: false })`, `NG0201`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **MAJOR OMISSION / OVER-SIMPLIFIED MENTAL MODEL (Lines 9, 34–47)**: Front-matter alias `pitfall-token-override-below-root` is listed, **yet the lesson NEVER teaches this pitfall**, leaving learners with a broken mental model! Line 34 states *"Angular looks from the component upwards, and takes the first provider it finds."* Without explaining **which injector constructs a service**, learners naturally assume that if `TableOrder` provides `{ provide: API_URL, useValue: '...' }` (or overrides a dependency), a **root service** injected by `TableOrder` will receive that component override. **In reality**, a root service (`@Service()` / `providedIn: 'root'`) resolves its own dependencies from the **root/environment injector**, NOT from a component's `providers`! Component `providers` only override dependencies for that component, its descendants, and services also provided on that component (or its descendants). **Fix**: Add a dedicated "You might think / Actually" callout or short section explicitly explaining the root-service vs component-override rule (`EnvironmentInjector` vs component/element injector).
   - **Broken cross-chapter promise (Lines 12, 30)**: References `related: [injection-tokens, route-providers]` and `**Route** (chapter 12) | providers on a route`, yet **Chapter 12 never covers route `providers`** — `route-providers.md` actually lives in **Chapter 21 (Lesson 21.3)**! Fix the chapter pointer from `(chapter 12)` to `(lesson 21.3)`.
3. **Content Completeness**
   - **Missing DI resolution modifiers**: `{ optional: true }`, `{ self: true }`, `{ skipSelf: true }`, `{ host: true }` in `inject(Token, options)` are completely absent from Chapter 11! At minimum `{ optional: true }` and `{ skipSelf: true }` belong right here in `injector-hierarchy`.
   - Missing `pitfall-token-override-below-root` despite being declared in front-matter `aliases`.
4. **Clarity & Writing**
   - What *is* written is very readable and well-illustrated (`TableOrder` + `CartBadge` example and sequence diagram are great).
5. **Teaching Quality**
   - Strong on the "accidental second instance" pitfall; needs the "root service ignores component overrides" rule and `inject()` modifiers to make the DI hierarchy model complete and safe for real apps.
6. **Verdict & Scores**
   - **Verdict**: `NEEDS REVISION`
   - **Scores**: Accuracy `7` | Completeness `5` | Clarity `9` | Writing `9` | Teaching `7`

---

### 10. `injection-tokens` — Injection tokens and provider types
1. **Lesson Overview**
   - **Slug / Title / Kind**: `injection-tokens` | "Injection tokens and provider types" | `task`
   - **Goal**: Create an `InjectionToken`, provide it with `useValue` or `useFactory`, and replace a service with another class using `useClass`.
   - **Main concepts**: `InjectionToken<T>`, `useValue`, `useFactory`, `useClass`, `useExisting`, provider scoping levels, `@Service({ factory })`, `NG0201`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Line 75** (`{ provide: OPEN_NOW, useFactory: () => new Date().getHours() >= 8 }`): `OPEN_NOW` is never declared (missing `export const OPEN_NOW = new InjectionToken<boolean>('OPEN_NOW');`). Moreover, because `useFactory` runs **once** per injector, evaluating "is the café open right now" once at app startup yields a stale boolean if the app stays open past 8:00 AM! **Fix**: Declare the token explicitly, and use a realistic `useFactory` that calls `inject()` (e.g., choosing `FakePayment` vs `Payment` based on a config token — demonstrating that `useFactory` runs in an injection context!).
   - **Lines 123–124**: *"`@Service({ factory: () => … })` makes the injector use the function's result **whenever** the service is requested."* — **Misleading!** "Whenever" implies it re-runs on every `inject()` call; in reality, the factory runs **once** (the first time the service is requested) and caches the singleton instance. **Fix**: Change "whenever the service is requested" to "the first time the service is requested (and reuses that result)."
   - **Line 121**: Again points to `providers` on a route `(chapter 12)`, whereas `route-providers.md` actually lives in **Lesson 21.3** (Chapter 21). Fix the pointer to `(lesson 21.3)`.
3. **Content Completeness**
   - `useExisting` is in the table (line 70) with no code snippet and no contrast against `useClass` (learners frequently confuse them: `useClass` creates a new instance of `C`, while `useExisting` aliases the existing singleton of `U`).
   - Does not mention tree-shakable default tokens (`new InjectionToken('CAFE_NAME', { providedIn: 'root', factory: () => 'Corner Café' })`), which avoids `NG0201` when no override is provided.
   - Does not mention `multi: true` (useful later for interceptors/validators, optional here).
4. **Clarity & Writing**
   - Clear structure and crisp café analogies; fixing line 75 and line 124 removes the only friction points.
5. **Teaching Quality**
   - Swapping `Payment` with `FakePayment` via `useClass` is a classic, memorable DI example. Upgrading `useFactory` to call `inject()` inside the factory would significantly increase practical value.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `7` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `8`

---

### 11. `state-services` — State services with signals
1. **Lesson Overview**
   - **Slug / Title / Kind**: `state-services` | "State services with signals" | `task`
   - **Goal**: Build a cart service whose state only its own methods can change, and use it from several components.
   - **Main concepts**: Private `signal()`, public `asReadonly()` and `computed()`, domain-named mutation methods, component vs service state boundaries, `TS2339`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - No technical accuracy issues found. (`private readonly items = signal<Drink[]>([])`, `asReadonly()`, `computed()`, `track $index` for duplicate drinks in a cart, and `TS2339` are all accurate and idiomatic Angular 22.)
3. **Content Completeness**
   - Complete and well-scoped.
   - **Small pro-tip enhancement (Line 35 & 126)**: Note that `asReadonly()` hides `.set()`/`.update()` on the *signal*, not array mutation methods like `.push()`; typing `signal<readonly Drink[]>([])` makes TypeScript block `cart.drinks().push(...)` at compile time too!
4. **Clarity & Writing**
   - Crisp, direct, zero fluff. Excellent `flow` diagram and "You might think / Actually" callout clarifying that `asReadonly()` is a read-only view, not a copy.
5. **Teaching Quality**
   - Standout lesson — immediately teaches clean Angular signal-state architecture without prematurely reaching for heavy state libraries.
6. **Verdict & Scores**
   - **Verdict**: `PASS`
   - **Scores**: Accuracy `10` | Completeness `9` | Clarity `10` | Writing `10` | Teaching `10`

---

## Chapter 12: Routing

### 12. `routes` — Routes and the router outlet
1. **Lesson Overview**
   - **Slug / Title / Kind**: `routes` | "Routes and the router outlet" | `task`
   - **Goal**: Define routes, show the current page in a router outlet, and move between pages with `routerLink` and `router.navigate()`.
   - **Main concepts**: `Routes`, `provideRouter(routes)`, `path`, `title`, wildcard `**`, `<router-outlet />`, `RouterLink`, `RouterLinkActive`, `routerLinkActiveOptions`, `Router.navigate()`, `redirectTo`.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Line 115** (`{ path: 'menu', redirectTo: '' }`): Omits `pathMatch: 'full'` without explanation. With default `pathMatch: 'prefix'`, `/menu/anything` also matches; worse, if a learner adapts this pattern to `{ path: '', redirectTo: 'menu' }` without `pathMatch: 'full'`, Angular throws an error or redirects every route! **Fix**: Show `{ path: 'menu', redirectTo: '', pathMatch: 'full' }` (or `redirectTo: '/'`) and add a 1-line note explaining `pathMatch: 'full'`.
   - **Line 104**: Comment says `import inject and Router` without specifying packages (`inject` from `@angular/core`, `Router` from `@angular/router`). Minor.
3. **Content Completeness**
   - Missing two super common routing mistakes:
     1. Leading slash in route `path` (`path: '/orders'` throws `NG04014: path cannot start with a slash`).
     2. Forgetting to import `RouterLink` makes `<a routerLink="/orders">` silently unclickable with no error (ties directly back to Ch 10.2's silent attribute directive lesson!).
   - Optional accessibility tip: `ariaCurrentWhenActive="page"` alongside `routerLinkActive="active"`.
4. **Clarity & Writing**
   - Very clear and well-paced. Strong `href` vs `routerLink` explanation showing cart state loss on full reload.
5. **Teaching Quality**
   - Smooth introduction to SPA routing; adding the leading-slash and silent-`RouterLink` pitfalls would make troubleshooting even stronger.
6. **Verdict & Scores**
   - **Verdict**: `PASS`
   - **Scores**: Accuracy `9` | Completeness `8` | Clarity `10` | Writing `10` | Teaching `9`

---

### 13. `route-parameters` — Route parameters and query parameters
1. **Lesson Overview**
   - **Slug / Title / Kind**: `route-parameters` | "Route parameters and query parameters" | `task`
   - **Goal**: Define a route with a parameter, read route and query parameters as inputs, and avoid the stale snapshot trap.
   - **Main concepts**: `:id` path params, `withComponentInputBinding()`, string-to-number conversion, `[routerLink]` array segments, `[queryParams]`, undefined-overwrite transform pitfall, `ActivatedRoute.snapshot` staleness on component reuse.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Line 70–74 (Step 4)**: Uses `[routerLink]="['/drinks', drink.id]"` in `MenuPage` without reminding the learner to add `RouterLink` to `MenuPage`'s `imports` (otherwise `NG8002`).
   - **Line 103** (`readonly page = input(1, { transform: (v: string | undefined) => (v ? Number(v) : 1) });`): Edge-case bug — if the URL has `?page=abc`, `v` is truthy so `Number('abc')` returns `NaN`! **Fix**: `Number(v) || 1` (handles `undefined`, `''`, `'0'`, and non-numeric strings cleanly).
   - **Lines 96–104** (Excellent catch!): Correctly documents the real Angular gotcha where `withComponentInputBinding()` passes `undefined` for missing query params, overwriting `input('name')`'s default unless a `transform` is used.
3. **Content Completeness**
   - **Missing important caveat**: With `withComponentInputBinding()`, **parent route parameters do NOT flow into child route inputs** unless `withRouterConfig({ paramsInheritanceStrategy: 'always' })` is also enabled in `provideRouter(...)`. (Crucial for nested routes in 12.3!)
   - Missing `[queryParamsHandling]="'merge'"` note: clicking `<a [routerLink]="[]" [queryParams]="{ sort: 'price' }">` drops any existing `page=2` query param unless `queryParamsHandling="merge"` is set!
   - Could also briefly mention `numberAttribute` from `@angular/core` and passing query params via `router.navigate(['/drinks', id], { queryParams: ... })`.
   - Great restraint in deferring `ActivatedRoute.paramMap` Observable to Chapter 15 without prematurely introducing RxJS.
4. **Clarity & Writing**
   - Clear, practical, great table distinguishing route params vs query params.
5. **Teaching Quality**
   - Strong lesson; the tested stale-snapshot and undefined-query-param demonstrations are especially valuable.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `9` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `9`

---

### 14. `nested-and-lazy-routes` — Nested routes and lazy loading
1. **Lesson Overview**
   - **Slug / Title / Kind**: `nested-and-lazy-routes` | "Nested routes and lazy loading" | `concept`
   - **Goal**: Build a section with child routes and its own outlet, and lazy-load a page with `loadComponent`.
   - **Main concepts**: `children`, nested `<router-outlet />`, `pathMatch: 'full'`, relative `routerLink`, `loadComponent`, `loadChildren`, bundle splitting.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - No technical errors in the code shown (`children`, `pathMatch: 'full'`, relative `routerLink="orders"`, `loadComponent`, `loadChildren`, and top-level-import bundle-splitting mistake are all accurate).
3. **Content Completeness**
   - **MAJOR CROSS-CHAPTER GAP — Route-level `providers` completely missing**: Both Lesson 11.3 (line 30 & `related: [..., route-providers]`) and Lesson 11.4 (line 121) explicitly promised that Chapter 12 would cover `providers` on a route (`one instance for a group of pages`). Neither this lesson nor any other Chapter 12 lesson covers route `providers`! Adding a short section here showing `{ path: 'staff', providers: [StaffDraft], ... }` would fulfill the Chapter 11 promise seamlessly.
   - **Missing nested-route input caveat**: Child routes do not inherit parent `:id` route parameters into `input()` unless `withRouterConfig({ paramsInheritanceStrategy: 'always' })` is enabled.
   - `loadChildren` is only a 1-line inline mention (line 98); a tiny 5-line snippet of `staff.routes.ts` would make it actionable.
4. **Clarity & Writing**
   - Very clear; the `tree` diagram of nested router outlets is super intuitive, and the `ng build` lazy chunk output grounds the concept in reality.
5. **Teaching Quality**
   - Very effective "You might think / Actually" callout clarifying that lazy loading speeds up initial load, not the first click on the lazy route.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `10` | Completeness `7` | Clarity `10` | Writing `10` | Teaching `9`

---

### 15. `route-guards` — Route guards
1. **Lesson Overview**
   - **Slug / Title / Kind**: `route-guards` | "Route guards" | `concept`
   - **Goal**: Write functional guards that redirect, ask before leaving, or switch routes, and explain what guards cannot protect.
   - **Main concepts**: `CanActivateFn`, `CanDeactivateFn`, `CanMatchFn`, `UrlTree` redirects, guard factories (`roleGuard`), injection context in guards, client-side guards ≠ security.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Line 79** (`{ path: 'menu', redirectTo: '' }`): Same minor `pathMatch: 'full'` omission as 12.1.
   - **Lines 61–65 & 90–96**: Omit `import` statements (unlike `staff.guard.ts` on lines 28–37), and `betaMatch` (`CanMatchFn`, listed in front-matter `api`) is referenced on line 78 without ever showing its implementation.
   - **File-naming inconsistency**: Uses legacy dot-style `staff.guard.ts`, `unsaved.guard.ts`, `role.guard.ts`, whereas Chapters 9–11 follow the Angular 20+ CLI hyphen/suffixless style (`size-label-pipe.ts`, `highlight.ts`, `cart.ts`). In Angular 20–22, `ng generate guard staff` generates `staff-guard.ts`.
3. **Content Completeness**
   - **Missing `canDeactivate` browser limitation**: Does not warn that `canDeactivate` only intercepts **in-app Angular navigations** — it does NOT stop closing the tab, refreshing, or navigating to an external URL (that requires `window`'s `beforeunload` event).
   - **Missing `canActivateChild`**: Important distinction when guarding `children` — `canActivate` on `/staff` runs when entering `/staff`, whereas `canActivateChild` re-runs on every navigation between child routes (`/staff/orders` → `/staff/stock`).
   - **Missing async & multi-guard behavior**: Worth a 2-line note that guards can be `async` (returning a `Promise`) and that multiple guards in one array (`canActivate: [a, b]`) run concurrently with the first non-`true` result in array order winning.
   - **Minor**: `RedirectCommand` (taught in 12.5) is also valid in guards alongside `UrlTree`.
4. **Clarity & Writing**
   - Very clear and engaging. The "Guards are not security" section ("a signpost, not a lock") is superb.
5. **Teaching Quality**
   - Strong coverage of guard factories (`roleGuard`) and the classic `NG0203` mistake of calling `inject()` in the outer factory instead of the inner guard function. Showing a 2-line `betaMatch: CanMatchFn` snippet would make all three guard APIs concrete.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `9` | Completeness `7` | Clarity `10` | Writing `9` | Teaching `9`

---

### 16. `resolvers` — Resolvers and the navigation lifecycle
1. **Lesson Overview**
   - **Slug / Title / Kind**: `resolvers` | "Resolvers and the navigation lifecycle" | `concept` (includes `## Try it`)
   - **Goal**: Name the steps of a navigation, write a resolver that passes data to the page as an input, and handle a missing or failing resolver.
   - **Main concepts**: Router lifecycle events, guard/resolver/component order, `ResolveFn`, `RedirectCommand`, `withComponentInputBinding()`, `NavigationError` on resolver failure, UX trade-off of blocking navigation.
   - **Learner level**: Intermediate.
2. **Technical Accuracy**
   - **Lines 34–40 (Lifecycle diagram — `canMatch` placement)**: Good that the relative guard order puts `canDeactivate` before `canActivate` (NOT the common reversed bug!). **However**, placing `canMatch` inside the `Guards` box **after** `Match` (`match -> guards`, with `guards: canMatch, canDeactivate, canActivate`) is technically inaccurate: `canMatch` runs **during** route matching (before `RoutesRecognized` and `GuardsCheckStart`), which is why returning `false` lets the router skip to the next route (as taught in 12.4). **Fix**:
     - `match: Match | find the route (canMatch) @blue`
     - `guards: Guards | canDeactivate, canActivate @amber`
   - **Line 58** (`export const drinkResolver: ResolveFn<Drink | RedirectCommand>`): Redundant type union. In Angular 18–22, `ResolveFn<T>` already includes `| RedirectCommand` in its return type (`MaybeAsync<T | RedirectCommand>`). Writing `ResolveFn<Drink>` is cleaner and avoids implying `RedirectCommand` can be resolved as data.
   - **Line 52**: Legacy filename `drink.resolver.ts` (Angular 20–22 CLI generates `drink-resolver.ts`).
3. **Content Completeness**
   - Does not mention that resolvers can return a `Promise` (or `Observable` in Ch 15) — line 47 says "The router waits for its result" and line 86 says "Data often comes from a server (chapter 14)", so a 1-sentence mention of `async`/`Promise` would explain *how* the router waits.
   - Optional bonus: briefly mention `withNavigationErrorHandler()` for global resolver error handling.
   - Good restraint in NOT introducing RxJS `Observable` / `catchError` before Ch 14–15!
4. **Clarity & Writing**
   - Very clear and concise. The "You might think / Actually" callout about resolvers making slow links feel dead is an essential real-world insight.
5. **Teaching Quality**
   - Great hands-on `drinkResolver` + `RedirectCommand` example that connects directly back to `withComponentInputBinding()` from 12.2.
6. **Verdict & Scores**
   - **Verdict**: `PASS WITH IMPROVEMENTS`
   - **Scores**: Accuracy `8` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `9`

---

## Quiz Review (Chapters 9–12 — All 35 Questions)

Reviewed all 35 questions (`pipes-01`..`08`, `directives-01`..`08`, `dependency-injection-01`..`09`, `routing-01`..`10`):
- **31 of 35 questions passed cleanly** (accurate, aligned with Angular 22, unambiguous answers, clear explanations).
- **4 questions flagged for fixes/improvements**:

1. **`pipes-07`** (`custom-pipes`, single-choice)
   - **Problem**: (a) Grammar typo in prompt: `"keeps showing 1 drinks"` → `"1 drink"` (or `"the old count"`). (b) Correct option `a` (`this.cart = [...this.cart, 'Mocha']`) teaches plain-field array reassignment instead of signal updates (`this.cart.update(...)`), matching the signal-model friction in `custom-pipes.md`. (c) Weak throwaway distractor `d` (`Restart ng serve`). (d) Explanation omits that pure pipes also re-run when arguments change.
   - **Proposed fix**: Update prompt to use a signal or fix `"1 drink"`, prefer signal `.update(...)` if `custom-pipes.md` is updated, replace `Restart ng serve` with a plausible distractor like `Wrap the pipe in an effect()`, and note "new value, object, or argument" in the explanation.
2. **`routing-03`** (`route-parameters`, single-choice)
   - **Problem**: Prompt asks *"what is the **type** of `id` for `/drinks/2`?"*, while answer `a` gives a value (`"The text '2'; convert it with Number()"`). Minor mismatch between "type" and value.
   - **Proposed fix**: Reword prompt to *"With `withComponentInputBinding()`, what value does the `id` input receive for `/drinks/2`?"* (or change option `a` to `"A string ('2'); convert it with Number()"`).
3. **`routing-05`** (`route-parameters`, match-pair)
   - **Problem**: Tagged `"lesson": "route-parameters"` (Lesson 12.2), **but pair 4 tests `"The staff area's Stock tab" → "Child route: /staff/stock"`**, which is NOT taught until Lesson 12.3 (`nested-and-lazy-routes`)! Learners taking the 12.2 lesson quiz haven't seen child routes or `/staff/stock` yet.
   - **Proposed fix**: Either replace pair 4 with a 12.2 concept (e.g., `"A second filter on the same page" → "Query parameter: ?category=iced"` or `"Which order the receipt shows" → "Route parameter: /orders/42"`), or re-tag the question to `nested-and-lazy-routes`.
4. **`routing-09`** (`resolvers`, ordering)
   - **Problem**: Ordering step `s1` (`Find the matching route`) → `s2` (`Run the guards`) blurs the fact that `canMatch` runs *during* route matching (`s1`), while `canDeactivate`/`canActivate` run in `s2`.
   - **Proposed fix**: Clarify `s1` as `"Find the matching route (including canMatch)"` and `s2` as `"Run activation/deactivation guards"`, or add a clarifying sentence to the explanation.

*(Minor quiz-bank quality notes: `directives-03` also uses the weak distractor `"ng serve must be restarted"`; and Chapter 11 has no quiz question on DI resolution modifiers or the root-service-vs-component-override pitfall because `injector-hierarchy.md` omitted them.)*

---

## Batch 3 Cross-Lesson Observations

1. **RxJS / HttpClient Sequencing — Handled Very Well!**
   - Chapters 11 and 12 **do NOT prematurely assume RxJS Observables or `HttpClient`**. Everywhere server data or streams arise (`services.md` line 124, `state-services.md` line 116, `route-parameters.md` line 130, `resolvers.md` line 86/101), the lessons stay synchronous/signal-based and defer HTTP to Ch 14 and streams to Ch 15 cleanly.
2. **Broken Cross-Chapter Promise: Route `providers`!**
   - `injector-hierarchy.md` (lines 12, 30) and `injection-tokens.md` (line 121) explicitly promise that **Chapter 12** will explain route-level `providers`, and `injector-hierarchy.md` even lists `related: [..., route-providers]`. However, **no lesson in Chapter 12 covers route `providers`**. Adding a brief route-`providers` subsection to `nested-and-lazy-routes.md` closes this gap cleanly.
3. **DI Gaps Across Chapter 11**:
   - None of the 5 DI lessons teach `inject()` resolution modifiers (`{ optional: true }`, `{ self: true }`, `{ skipSelf: true }`, `{ host: true }`), nor the critical rule that **root services resolve dependencies from the root/environment injector and ignore component `providers` overrides** (even though `pitfall-token-override-below-root` is in `injector-hierarchy.md`'s aliases!).
4. **`inject()` Forward-Reference Consistency**:
   - `structural-directives.md` (Ch 10.3) politely notes `(chapter 11 explains inject)`, whereas `custom-pipes.md` (Ch 9.2) uses `inject(LOCALE_ID)` without any forward-reference or injection-context warning.
5. **Angular 20–22 File-Naming Inconsistency**:
   - Chapters 9–11 consistently use the modern Angular 20+ CLI naming style (`size-label-pipe.ts`, `highlight.ts`, `cart.ts`), while Chapter 12 reverts to legacy dot-suffixes (`staff.guard.ts`, `unsaved.guard.ts`, `role.guard.ts`, `drink.resolver.ts` instead of `staff-guard.ts`, `drink-resolver.ts`). Standardizing Chapter 12's filenames keeps the course uniform with Angular 22 CLI output.
6. **Minor `kind` Metadata Consistency**:
   - `services.md` (11.1) and `resolvers.md` (12.5) are tagged `kind: concept` even though both contain a full `## Try it` exercise (passing validation since `concept` allows open headings, though `kind: task` would be more consistent with the other hands-on lessons).

---

# Batch 4 Line-by-Line Audit: Chapters 13–15 (18 Lessons + 33 Quiz Questions)

All 18 lessons (`content/lessons/*.md`) and all 33 quiz questions (`quiz/questions.json`, lines 2922–3776) were audited against the Angular 22.3 baseline (zoneless + `OnPush` default, `@Service()` decorator from `@angular/core`, stable Signal Forms `@angular/forms/signals`, root-provided Fetch `HttpClient`, stable `httpResource`, RxJS 7) and `validate-course.mjs` constraints (all code blocks verified ≤ 25 lines; section headers, recap 3–6 bullets, and common mistakes 1–5 bullets all comply).

---

## Chapter 13: Forms

### 13.1 `template-driven-forms` — "Template-driven forms"
1. **Lesson Overview**: `slug: template-driven-forms` | `title: "Template-driven forms"` | `kind: task` | **Goal**: Build a small template-driven form with `ngModel`, read its value with `ngForm`, submit it, and reset it. | **Main concepts**: Three Angular form systems comparison, `FormsModule`, `[(ngModel)]`, `name` attribute, `#f="ngForm"`, `(ngSubmit)`, `resetForm()` null behavior. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 51–58 & 99–101 (`src/app/feedback/feedback.ts`)**: `protected name = ''; protected email = '';` infer type `string`, yet line 57 calls `form.resetForm()` with no arguments, which sets `name` and `email` to `null` at runtime (violating their static `string` type and triggering the very `null` pitfall warned about on lines 97–101 and 115–116). **Fix**: Call `form.resetForm({ name: '', email: '' })` in Step 1 (or type fields `string | null` and explain why).
   - **Line 29 (comparison table)**: Lists `FormsModule` and `ReactiveFormsModule` (directive/module symbols) alongside `@angular/forms/signals` (a package path). **Fix**: Show both symbol and package consistently: `FormsModule` (`@angular/forms`), `ReactiveFormsModule` (`@angular/forms`), `FormField` / `form()` (`@angular/forms/signals`).
   - **Lines 51–53 (zoneless/OnPush nuance)**: Plain class fields `name`, `email`, `sent` work here *only* because `(ngSubmit)` and `[(ngModel)]` are template event bindings (which mark the view dirty in zoneless/OnPush). Updating `sent` from an async callback (e.g., HTTP response) would fail to refresh the template unless `sent` is a `signal('')`. Note that `[(ngModel)]` natively supports writable signals too.
3. **Content Completeness**: Does not explain `[ngModelOptions]="{ standalone: true }"` (only quoted verbatim inside the `NG01352` error string on line 113). Omits `<label>` elements on inputs (accessibility best practice). Could mention that `[(ngModel)]` works with `signal('')` to bridge from Ch 6.
4. **Clarity & Writing**: Line 55 uses `send(form: NgForm)` (public) while fields on lines 51–53 are `protected` — make `protected send(...)` consistent. Lines 88–90: "template reference variable form from lesson 4.4" is slightly awkward ("form" overloaded) -> "template reference variable syntax from lesson 4.4".
5. **Teaching Quality**: Strong opening comparison table of all three Angular 22 form systems and clear breakdown of `ngModel` vs `ngForm`. Showing `resetForm({ name: '', email: '' })` directly in Step 1 or demonstrating the bug before fixing it would align Try it with the Resetting section.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 8 | Teaching: 8

---

### 13.2 `form-validation` — "Form validation and control state"
1. **Lesson Overview**: `slug: form-validation` | `title: "Form validation and control state"` | `kind: task` | **Goal**: Add built-in validators to a template-driven form, show messages only after touch, and block sending while invalid. | **Main concepts**: `required`, `minlength`, `email`, `#ctrl="ngModel"`, `valid`/`invalid`/`touched`/`dirty`/`errors`, `ng-*` CSS classes. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 45–46**: "Type *mai@* as the email: **Send** stays disabled until the address is complete." Slightly loose — Angular's built-in `email` validator allows addresses without a TLD (e.g., `mai@cafe` is valid). **Fix**: Clarify "until there is a domain after `@` (note that Angular's `email` validator accepts `mai@cafe` without `.com`)."
   - **Lines 38 & 104–105 (`[disabled]="f.invalid"`)**: While browsers block implicit Enter-key submit when the default submit button is disabled, relying solely on `[disabled]="f.invalid"` does not protect against programmatic calls, DevTools edits, or `PENDING` async validators (13.4). **Fix**: Recommend also guarding `if (form.invalid) return;` inside `send(form)`.
   - **Lines 56 (Control state table)**: Presenting `valid / invalid` as pure opposites overlooks `PENDING` and `DISABLED`, where *both* `valid` and `invalid` are `false` (addressed for `PENDING` in 13.4; worth a short footnote here).
3. **Content Completeness**:
   - **Line 109 (Recap)** introduces `maxlength` and `pattern`, which are **never mentioned in the body**. Introduce them briefly in the body or remove them from Recap.
   - Try it adds `email` validation (line 37) without rendering any error message for `email`, leaving the user guessing why **Send** stays disabled.
   - Worth briefly mentioning `f.submitted` / `ng-submitted` for showing errors if a user submits without touching fields.
4. **Clarity & Writing**: Very clean prose; sequence diagram on lines 64–77 is clear and accurate.
5. **Teaching Quality**: Effective incremental build on 13.1. Adding an `#emailCtrl="ngModel"` error message in Try it and mentioning `maxlength`/`pattern` in the body would close the small gaps.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 7 | Clarity: 9 | Writing: 9 | Teaching: 8

---

### 13.3 `reactive-forms` — "Reactive forms"
1. **Lesson Overview**: `slug: reactive-forms` | `title: "Reactive forms"` | `kind: task` | **Goal**: Create a typed reactive form with a nested group, bind it with `formControlName`, and use `value`, `getRawValue`, `reset`, and `valueChanges`. | **Main concepts**: `ReactiveFormsModule`, `FormBuilder.nonNullable`, `FormGroup`/`FormControl`, nested `formGroupName`, typed forms, `value` vs `getRawValue`, `patchValue`, `reset`, `valueChanges`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 132–133 (Common mistakes)**: "The form was built with `inject(FormBuilder)` without `.nonNullable`. Add it, or give each control `{ nonNullable: true }`." **Inaccurate for `fb.group(...)` array shorthand**: you cannot pass `{ nonNullable: true }` inside the `[initialValue, options]` tuple of `fb.group({...})` (`AbstractControlOptions` does not accept `nonNullable`); `{ nonNullable: true }` only works with `new FormControl(val, { nonNullable: true })` or `fb.control(val, { nonNullable: true })`. **Fix**: Change to "Add `.nonNullable` (or `inject(NonNullableFormBuilder)`), or create individual controls with `new FormControl('Latte', { nonNullable: true })`."
   - **Lines 49–52 (`submit()`)**: Does not guard `if (this.order.invalid) return;` inside `submit()`. Add the guard as best practice.
   - **Line 69 (`<input type="number" formControlName="quantity" />`)**: Minor caveat: clearing a native `type="number"` input still writes `null` to the control at runtime even with `nonNullable` (which governs `reset()` and static typing).
3. **Content Completeness**:
   - Never contrasts `group.setValue()` (requires every key) vs `group.patchValue()` (partial update), despite using `setValue` on line 101 and `patchValue` on line 113.
   - Never introduces standalone `[formControl]` binding (which then appears unexplained in lesson 13.7!).
   - Does not mention unified `control.events` (Angular 18+) alongside `valueChanges`, or `inject(NonNullableFormBuilder)` directly.
4. **Clarity & Writing**: Good tree diagram and table. Line 116 uses the recurring "In a test, after `drink` was disabled..." author-note phrasing — rewrite directly to the learner ("If you disable `drink`, ...").
5. **Teaching Quality**: Clear, practical nested-group example. Adding a 2-row comparison of `setValue` vs `patchValue` and a 1-line note on standalone `[formControl]` would improve continuity into 13.7.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 7 | Clarity: 8 | Writing: 8 | Teaching: 8

---

### 13.4 `validators` — "Validators"
1. **Lesson Overview**: `slug: validators` | `title: "Validators"` | `kind: task` | **Goal**: Write a custom validator, a cross-field validator, and an async validator, and show each error to the user. | **Main concepts**: `Validators`, `hasError`, `@let`, `ValidatorFn` factories, group-level cross-field validators, `AsyncValidatorFn`, `PENDING` status, `updateOn`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Line 119 (INVERTED BOOLEAN ERROR)**: "Use `[disabled]="!order.valid"`, which is **false** for both `INVALID` and `PENDING`." **Wrong!** `order.valid` is `false` for both `INVALID` and `PENDING`, so `!order.valid` is **`true`** (which is why the button is disabled!). **Fix**: Change "which is false" to "which is `true`" (matching quiz `forms-06`, which has it right).
   - **Line 105 (BROKEN CROSS-CHAPTER PROMISE)**: "Chapter 14 replaces the timer with a real request." **False**: None of the 5 lessons in Chapter 14 ever revisits `nameFree` or writes an HTTP async validator. **Fix**: Rephrase to "In Chapter 14, you can replace the timer with an `HttpClient` call that returns an `Observable`" (or add a short async-validator example in Ch 14).
   - **Lines 99–102 (`nameFree: AsyncValidatorFn`)**: Uses a `Promise` with `setTimeout` without explaining that `AsyncValidatorFn` also accepts an `Observable` — and that Angular **automatically unsubscribes/cancels** a previous async validator `Observable` when the value changes again (`_cancelExistingSubscription`), whereas a `Promise` cannot be cancelled. Also omits that Angular skips async validators while any sync validator is failing.
3. **Content Completeness**:
   - **Goal mismatch**: The front-matter `goal` promises "show each error to the user", yet only `qty.hasError('max')` has a template snippet; `noDecaf`, group-level `times.hasError('pickupTooEarly')`, and `customer.pending` / `customer.hasError('taken')` are never shown in HTML.
   - Does not mention that `updateOn` can also be configured on an entire `FormGroup` (not just individual controls).
4. **Clarity & Writing**: Line 119's inverted boolean directly confuses learners. Line 126 uses the "in a test..." lab-note phrasing.
5. **Teaching Quality**: Good progression of validator types, and nice inline explanation of `@let` (line 48), but needs the HTML error/pending display snippets and the `Observable` cancellation explanation.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 6 | Completeness: 7 | Clarity: 8 | Writing: 8 | Teaching: 7

---

### 13.5 `form-arrays` — "Dynamic forms with FormArray"
1. **Lesson Overview**: `slug: form-arrays` | `title: "Dynamic forms with FormArray"` | `kind: task` | **Goal**: Build a list of form controls that grows and shrinks, and keep it in step with the template. | **Main concepts**: `fb.array<string>([])`, `push`/`insert`/`removeAt`/`clear`/`length`, `formArrayName`, `[formControlName]="$index"`, `track extra`, `type="button"`, `reset()` vs `clear()`. | **Level**: Intermediate.
2. **Technical Accuracy**: No technical accuracy issues found. (`this.fb.array<string>([])` with `NonNullableFormBuilder` correctly types as `FormArray<FormControl<string>>`, `track extra` preserves DOM identity on middle removals, and `reset()` vs `clear()` is accurate.)
3. **Content Completeness**:
   - Does not mention that `FormArray` can also hold `FormGroup`s (e.g., rows with multiple fields via `[formGroupName]="$index"`), one of the most common real-world patterns.
   - Line 97 mentions array-level validators ("at most three extras") without showing the 1-line syntax (`this.fb.array<string>([], Validators.maxLength(3))`).
4. **Clarity & Writing**: Crisp and easy to follow. Line 85 uses "in a test with one extra added..." — rephrase directly ("If you add one extra and call `reset()`, ...").
5. **Teaching Quality**: Focused, practical, and highlights the three biggest `FormArray` gotchas (`formArrayName` nesting, `type="button"`, and `clear()`). Adding a brief note on `FormArray` of `FormGroup`s would round it out.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 10 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

### 13.6 `signal-forms` — "Signal forms"
1. **Lesson Overview**: `slug: signal-forms` | `title: "Signal forms"` | `kind: task` | **Goal**: Create a signal form with `required`, `email`, `min`, and a custom rule, show its errors, and submit it with `submit()`. | **Main concepts**: `@angular/forms/signals`, `form(model, schema)`, `FormField` / `[formField]`, `validate()`, signal-based field state, `submit()`, `novalidate`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 108 & 115–116 (`onInvalid: (f) => f().markAsTouched()`)**: **Redundant & misleading explanation**. In Angular 22 Signal Forms, `submit()` **automatically** marks all interactive fields as touched *before* evaluating validity and calling `onInvalid`. Lines 115–116 imply that calling `f().markAsTouched()` inside `onInvalid` is what makes error messages appear. **Fix**: Explain that `submit()` marks fields touched automatically, and use `onInvalid` for a real UX action like focusing the first invalid control: `onInvalid: (f) => f().errorSummary()[0]?.fieldTree().focusBoundControl()`.
   - **Lines 59, 101–110 & 121–128 (Missing Angular 22 `[formRoot]`)**: Angular 22's stable Signal Forms provides `FormRoot` (`[formRoot]="feedback"`) which automatically adds `novalidate`, calls `event.preventDefault()`, and wires declarative `submission: { action, onInvalid }` on `form()`. Devoting an entire section (`## Why novalidate`) to manually adding `novalidate` and `event.preventDefault()` without even mentioning `[formRoot]` leaves learners using lower-level boilerplate instead of the idiomatic Angular 22 API. **Fix**: Introduce `[formRoot]` (or contrast `[formRoot]` with manual `novalidate` + `submit()`).
   - **Line 59 vs Line 101 (Broken Try it compilation order)**: Step 2's template binds `(submit)="send($event)"` on line 59, and line 73 shows a **Result**, **before** `send()` is defined on line 101! A learner compiling after Step 2 gets `TS2339: Property 'send' does not exist on type 'FeedbackForm'`. **Fix**: Include `send()` in Step 1 or defer `(submit)="send($event)"` until `## Submitting`.
   - **Lines 73–75 (`Result`)**: Claims "Type *Mai*, *mai*, *0* and a comment with *http*: the form is invalid, with errors on email, rating and comment" — yet lines 60–68 only render errors for `feedback.name`, so the learner sees none of the `email`/`rating`/`comment` errors on screen unless they add `@if` blocks or inspect `feedback().errorSummary()`.
   - **Line 19**: "part of Angular since version 22" -> more accurately "experimental in Angular 21 and **stable in Angular 22**".
3. **Content Completeness**:
   - **Line 149 (Recap)** mentions `pattern`, which was never mentioned in the lesson body.
   - Missing `feedback().submitting()` signal (one of `submit()`'s biggest perks for disabling buttons / showing spinners while `action` runs) and `[formRoot]`.
4. **Clarity & Writing**: Clear explanation of `feedback.name` (field) vs `feedback.name()` (state). Line 125 has the "In a test..." phrasing.
5. **Teaching Quality**: Good mental model comparing Signal Forms to Reactive Forms, and a nice custom `validate()` example. Fixing the compilation order in Try it, updating `onInvalid`, and showing `[formRoot]` will bring it fully in line with Angular 22 best practices.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 6 | Completeness: 7 | Clarity: 8 | Writing: 8 | Teaching: 7

---

### 13.7 `custom-form-controls` — "Custom form controls: ControlValueAccessor"
1. **Lesson Overview**: `slug: custom-form-controls` | `title: "Custom form controls: ControlValueAccessor"` | `kind: task` | **Goal**: Build a toggle switch that works with `formControl`, and a star rating that works with `[formField]`. | **Main concepts**: `ControlValueAccessor`, `NG_VALUE_ACCESSOR`, `forwardRef`, `multi: true`, four CVA methods, `FormValueControl<T>` with `model()`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 126–127 (`You might think / Actually`)**: "one component can implement both: `ControlValueAccessor` for `formControl` and `ngModel`, and `FormValueControl` for `[formField]`." **Contradicts Angular 22 guidance!** Angular advises **NOT** implementing both `ControlValueAccessor` and `FormValueControl` on the same component because they bridge value synchronization through conflicting mechanisms. Instead, `[formField]` already has built-in backwards compatibility for existing `ControlValueAccessor` components (which line 127–128 accurately states right after!). **Fix**: Remove the recommendation to implement both on one component; state that you should choose one (`FormValueControl` for new Signal Forms controls, or `ControlValueAccessor` when supporting Reactive/Template-driven forms, which `[formField]` also accepts).
   - **Lines 59–60 (`multi: true`)**: "`multi: true` adds it to a list instead of replacing it." Slightly imprecise — explain that Angular Forms **requires** `NG_VALUE_ACCESSOR` to resolve to an *array* of accessors; omitting `multi: true` causes a runtime error, not merely "replacing" another accessor.
   - **Lines 70–78 (`OrderForm` usage)**: Missing imports note (`FormControl`, `ReactiveFormsModule`, `Toggle`), and uses standalone `[formControl]="extraHot"` even though `[formControl]` was never taught in lesson 13.3 (`reactive-forms.md` only taught `[formGroup]` + `formControlName`).
   - **Line 120**: Uses `review.rating`, whereas lesson 13.6 named the signal form `feedback` (`feedback.rating`). Minor naming drift.
   - **Verified good**: Does NOT mix `inject(NgControl, { self: true })` with `NG_VALIDATORS` (no `NG0200` circular dependency!), uses signals `on` and `disabled` in `Toggle` (zoneless-safe!), and keeps code block 1 at exactly 25 lines.
3. **Content Completeness**:
   - `Stars` (`FormValueControl<number>`, lines 105–117) only implements `value = model(0)` and ignores optional synchronized inputs like `disabled = input(false)` or `touched = model(false)` — worth mentioning in 2 lines so learners know how `FormValueControl` handles disabled/touched states (comparable to `Toggle`'s `setDisabledState`/`onTouched`).
   - For click-based CVA controls like `Toggle`, calling `this.onTouched()` inside `toggle()` (not only on `(blur)`) ensures clicking marks the control touched immediately.
4. **Clarity & Writing**: Clean structure and helpful sequence diagram for the CVA handshake.
5. **Teaching Quality**: Great side-by-side contrast showing why `FormValueControl` eliminates CVA boilerplate. Fixing lines 126–127 is essential so learners don't build conflicted dual-interface components.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

## Chapter 14: HTTP Communication

### 14.1 `http-client` — "HttpClient"
1. **Lesson Overview**: `slug: http-client` | `title: "HttpClient"` | `kind: task` | **Goal**: Write a data service that gets and posts café data with `HttpClient`, and explain why requests are cold. | **Main concepts**: Zero-setup root `HttpClient` + Fetch default in Angular 22 (`withFetch()` deprecated), `@Service()`, `HttpParams`, HTTP verbs, cold Observables, compile-time generic `<T>`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 60 vs 86**: `order()` types its return value as `{ id: number }` (line 60), while Result (line 86) says the server answers `{ "id": 100, "drinkId": 3, "customer": "Mai" }`. Valid under TypeScript structural typing, but matching the interface (or noting extra fields are ignored) avoids confusion.
   - **Verified Angular 22 accuracy**: Root-provided `HttpClient`, Fetch default, `withFetch()` deprecation, `@Service()` from `@angular/core`, and signal update `this.drinks.set(list)` inside `.subscribe()` (zoneless-safe!) are all 100% accurate.
3. **Content Completeness**:
   - **Missing `HttpParams` immutability pitfall**: Calling `params.set(...)` returns a *new* `HttpParams`; forgetting to assign it is a classic bug. Also worth noting plain-object shorthand `{ params: { sort } }` (which later appears in 15.3!).
   - Front-matter alias lists `http-params-headers`, yet `HttpHeaders` is never mentioned in the lesson.
   - Step 2 omits the template button (`<button (click)="load()">Load</button>`) referenced by Result ("**Load** fills the menu").
   - **Ch 14 before Ch 15 ordering**: Handled gracefully here — briefly defines Observable on lines 99–100 and defers deep coverage to Ch 15.
4. **Clarity & Writing**: Very clear! Lines 30–31 and 104–105 use the "In a test app..." / "in a test..." author-note phrasing.
5. **Teaching Quality**: Strong, modern Angular 22 HTTP entry point; warning about `<T>` being compile-time only (lines 107–108) is excellent.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

### 14.2 `http-errors` — "HTTP errors and CORS"
1. **Lesson Overview**: `slug: http-errors` | `title: "HTTP errors and CORS"` | `kind: task` | **Goal**: Handle a failed request and show a useful message, explain status `0` and CORS, and set up a dev-server proxy. | **Main concepts**: `subscribe({ next, error })`, `HttpErrorResponse`, status `0` / 4xx / 5xx, origin & CORS, `proxy.conf.json` & `proxyConfig`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Line 89 (INVALID JSON IN CODE BLOCK)**: `// proxy.conf.json (next to angular.json)` is placed inside a ```` ```json ```` block. Standard JSON forbids `//` comments; copying this block verbatim into `proxy.conf.json` breaks `ng serve` with a JSON parse error! **Fix**: Put the filename in prose above the fence, leaving pure valid JSON inside the block.
   - **Lines 30–37 (State bug in `load()`)**: `this.error` is never cleared when `load(id)` runs again. Loading drink 99 (404) and then drink 1 leaves the stale `'We do not have that drink.'` message on screen. **Fix**: Add `this.error.set('');` at the start of `load(id)`.
3. **Content Completeness**:
   - Worth mentioning `"changeOrigin": true` in `proxy.conf.json` for proxying to remote/named dev hosts.
   - **Ch 14 before Ch 15 ordering**: Cleanly avoids RxJS `catchError` by using `subscribe({ next, error })`, so no premature RxJS jargon!
4. **Clarity & Writing**: Very clear; the "You might think / Actually" explaining that status `0` requests *did* reach the server before the browser hid the response is a standout explanation. Line 49 / 79 use "In tests..." phrasing.
5. **Teaching Quality**: Highly practical lesson addressing one of the most frustrating early dev blockers (CORS + status 0). Fixing the JSON comment and error-reset bug makes Try it copy-paste-ready.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 14.3 `interceptors` — "Interceptors"
1. **Lesson Overview**: `slug: interceptors` | `title: "Interceptors"` | `kind: task` | **Goal**: Write and register a functional interceptor, predict interceptor order, and disable one per request with `HttpContext`. | **Main concepts**: `HttpInterceptorFn`, `inject()` inside interceptors, `req.clone()`, `provideHttpClient(withInterceptors([...]))`, request/response reverse order, `finalize`, `HttpContextToken` & `HttpContext`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 40–41 (`authInterceptor`)**: Missing guard when `token` is empty/null (`const token = inject(Session).token();` immediately attaches `Authorization: Bearer ${token}`, sending `Bearer ` or `Bearer null` for signed-out users). **Fix**: Add `if (!token) return next(req);`.
   - **Line 52 (Broken Try it compilation order)**: Step 2 registers `[logInterceptor, authInterceptor]`, but `logInterceptor` is not defined until line 94! **Fix**: Register `[authInterceptor]` in Step 2, then add `logInterceptor` in `## The pipeline` / `## Reacting to responses`.
   - **Lines 65–67 (`The pipeline` text trace)**: Only logs `A: request`, `B: request`, `A: response` — omits `B: response`, so the log snippet does not actually prove that responses return in *reverse* order (`B` before `A`), unlike the sequence diagram right below it. **Fix**: Show `B: response` before `A: response`.
   - **Lines 94, 113, 123 (Missing imports)**: Does not state where `HttpContextToken` and `HttpContext` are imported from (`@angular/common/http`), and `logInterceptor` omits its imports (`HttpInterceptorFn`, `finalize`).
3. **Content Completeness**:
   - **Ch 14 before Ch 15 ordering**: Line 96 uses `.pipe(finalize(...))` before Ch 15 introduces `.pipe()`. Line 90 does point to Chapter 15 and line 102 explains `finalize`, which helps, but adding a 1-sentence gloss of `.pipe(...)` here prevents first-time confusion.
4. **Clarity & Writing**: Clear prose and helpful sequence diagram. Line 55 & 126 have the "a test endpoint..." voice.
5. **Teaching Quality**: Strong functional interceptor introduction and clear `HttpContext` example. Fixing the null-token check and Step 2's forward reference to `logInterceptor` makes Try it run smoothly.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 8 | Writing: 9 | Teaching: 8

---

### 14.4 `interceptor-recipes` — "Interceptor recipes: auth, retry, loading"
1. **Lesson Overview**: `slug: interceptor-recipes` | `title: "Interceptor recipes: auth, retry, loading"` | `kind: concept` | **Goal**: Build an allow-listed auth interceptor, a safe retry interceptor for failing GETs, and a loading counter. | **Main concepts**: Origin/path allow-list for auth tokens, `retry({ count, delay })` + `timer()` for idempotent `GET` 5xx/0 errors, signal-based active-request counter with `finalize()`, interceptor ordering rationale. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 33–34 (`authInterceptor`)**: Same missing empty-token check (`if (!token) return next(req);`).
   - **Line 65 (`retryInterceptor`)**: `if (error.status !== 0 && error.status < 500) throw error;` — if a non-`HttpErrorResponse` error occurs, `error.status` is `undefined`, `undefined < 500` evaluates to `false`, and it would retry a non-HTTP error. **Fix**: Guard `if (!(error instanceof HttpErrorResponse) || (error.status !== 0 && error.status < 500)) throw error;`.
   - **Lines 80–81 (`Result`)**: Claims "the console showed `retry 1 after 503`, `retry 2 after 503`", yet the code on lines 53–70 has **no `console.log` statement**! **Fix**: Either add `console.log` inside `delay` or remove the fabricated console lines from Result.
   - **Lines 91–104**: Missing imports (`Service`, `signal`, `computed`, `inject`, `HttpInterceptorFn`, `finalize`).
   - **Verified good**: Interceptor order `[authInterceptor, loadingInterceptor, retryInterceptor]` is technically sound (auth clones header once before retry; loading counts once across retries; `finalize` balances `start()` on complete/error/cancel).
3. **Content Completeness**:
   - **Ch 14 before Ch 15 ordering**: Uses `.pipe()`, `retry`, `timer`, `finalize`, and mentions `tap` (line 134: "`stop()` runs in `tap` on success only") **before Chapter 15 teaches any of them!** While `retry` and `finalize` are explained inline, `timer` is barely explained and `tap` on line 134 is dropped completely undefined! **Fix**: Gloss `timer(ms)` briefly and replace undefined `tap` jargon on line 134 with plain wording (e.g., "runs only in a success callback instead of `finalize`").
   - Great opportunity to mention skipping the loading spinner for background polls via an `HttpContextToken` (reinforcing 14.3).
4. **Clarity & Writing**: Very practical explanations. Fix the mismatched console output on lines 80–81 and undefined `tap` on line 134.
5. **Teaching Quality**: Excellent real-world production patterns and clear rationale table for interceptor order.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 8 | Writing: 8 | Teaching: 9

---

### 14.5 `http-resource` — "httpResource"
1. **Lesson Overview**: `slug: http-resource` | `title: "httpResource"` | `kind: task` | **Goal**: Load data with `httpResource`, show loading/error/value states safely, and make it react to a signal. | **Main concepts**: `httpResource<T>(() => url)`, `.value()` throwing in error state, `.hasValue()`, `.isLoading()`, `.error()`, `.status()`, `.reload()`, returning `undefined` to stay idle, `httpResource` (reads) vs `HttpClient` (mutations). | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **No technical errors in the code or facts** — Angular 22 stable `httpResource` API, `value()` throwing *Resource is currently in an error state*, interceptor integration, and read-only intent are all accurately described.
   - Minor precision note: `httpResource` must be called in an **injection context** (field initializer or constructor, or with `{ injector }`) — worth stating explicitly as a rule/common mistake.
3. **Content Completeness**:
   - **Missing automatic cancellation**: Never mentions that `httpResource` **automatically cancels in-flight requests** when tracked signals change (a major advantage over manual `HttpClient.subscribe()`).
   - **Missing key options**: Does not mention `defaultValue`, `parse` (runtime validation, which directly answers 14.1's warning that `<T>` is compile-time only!), or the request-object form `() => ({ url: '/api/drinks', params: { sort: this.sort() } })` for params/headers/context.
   - **Missing TypeScript detail**: Worth noting in 1 sentence that `drink.hasValue()` narrows `drink.value()` from `Drink | undefined` to `Drink`, explaining why `drink.value().name` needs no `?.` on line 50.
4. **Clarity & Writing**: Very clean and sharp; the "You might think / Actually" on `drink.value()?.name` throwing is super valuable. Lines 68–69 & 79 use the "In a test..." phrasing.
5. **Teaching Quality**: Strong, modern Angular 22 lesson with a clear `httpResource` vs `HttpClient` decision table. Adding cancellation + `defaultValue`/`parse`/request-object options will elevate it further.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 7 | Clarity: 9 | Writing: 9 | Teaching: 9

---

## Chapter 15: RxJS and Observables

### 15.1 `observables` — "Observables"
1. **Lesson Overview**: `slug: observables` | `title: "Observables"` | `kind: concept` | **Goal**: Explain what an Observable is, subscribe with `next`/`error`/`complete`, and create Observables with `of`, `from`, `interval`, and `fromEvent`. | **Main concepts**: Lazy streams, `new Observable`, `next`/`error`/`complete`, Observable vs Promise, creation functions (`of`, `from`, `interval`, `timer`, `fromEvent`), `unsubscribe()`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Line 78 (`Cancel` row)**: Lists Promise cancellation as "not possible". Slightly more precise: "not built in" (since APIs like `fetch` support external cancellation via `AbortController`, whereas Observables have built-in `unsubscribe()` teardown).
   - Otherwise technically accurate throughout.
3. **Content Completeness**:
   - Never introduces **cold vs hot** Observables (even though 14.1 called HTTP requests "cold", and `of`/`interval` are cold while `fromEvent` is hot).
   - Does not introduce `Subject` or `BehaviorSubject` — `Subject` then pops up abruptly in 15.2 (footnote ①), and `BehaviorSubject` is never taught anywhere in Ch 15 despite being the canonical synchronous source for `toSignal(..., { requireSync: true })` in 15.6!
4. **Clarity & Writing**: Very approachable, clear comparison table. Lines 70, 93, 98 use "in a test..." phrasing.
5. **Teaching Quality**: Good conceptual entry point that ties back cleanly to Ch 14's `http.get()`. Adding a short paragraph on cold vs hot and previewing `Subject` would smooth the jump into 15.2.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

### 15.2 `operators` — "Operators"
1. **Lesson Overview**: `slug: operators` | `title: "Operators"` | `kind: task` | **Goal**: Chain operators with `pipe`, slow down a search input with `debounceTime` and `distinctUntilChanged`, and write a small custom operator. | **Main concepts**: `pipe()`, `map`, `filter`, `tap`, `Subject`, `debounceTime`, `throttleTime`, `distinctUntilChanged`, `take`, custom pipeable operators. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Line 57–67 (`Search`)**: Missing import note (`Subject`, `map`, `debounceTime`, `distinctUntilChanged` from `rxjs`).
   - **Lines 18–19 vs 59–63**: `Why you need it` specifies "only searches longer than one letter, without spaces around them, and not while the customer is still typing", yet the snippet on lines 59–63 omits `filter((term) => term.length > 1)`.
   - **Line 74–76 (`Result`)**: Accurate *provided* `latt` -> `lat` happens within the 300 ms debounce window; clarify "then **quickly** typing *latt* and back to *lat*" so the trace is unambiguous.
   - Verified accurate: RxJS 7 unified `'rxjs'` imports, `throttleTime(300)` default leading-edge trace (0, 100, 200, 400 ms -> 0 and 400 ms), and custom operator signature.
3. **Content Completeness**:
   - `Subject` is introduced in a single 1-line footnote (line 70) without explaining multicast/hot behavior or `BehaviorSubject`.
   - `startWith` is used later in 15.4 Common mistakes (line 110) without being introduced here.
4. **Clarity & Writing**: Clear, concise, strong `debounceTime` vs `throttleTime` contrast.
5. **Teaching Quality**: Good practical search-box motivation and clean custom operator example. Adding `filter((term) => term.length > 1)` to match the motivation makes it tighter.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

### 15.3 `higher-order-operators` — "Higher-order mapping operators"
1. **Lesson Overview**: `slug: higher-order-operators` | `title: "Higher-order mapping operators"` | `kind: task` | **Goal**: Build a search with `switchMap`, a safe submit with `exhaustMap`, and choose the right mapping operator for a job. | **Main concepts**: Higher-order mapping (`switchMap`, `mergeMap`, `concatMap`, `exhaustMap`), race conditions, overlapping requests, avoiding nested `subscribe`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 37 & 83 (Missing inner `catchError` makes both examples fragile)**: Neither `switchMap((q) => this.http.get(...))` nor `exhaustMap(() => this.api.order(...))` handles errors on the inner request! A single failed HTTP request terminates the outer stream permanently (breaking the search box / Order button forever, and making `results()` throw on read in `toSignal`!). Since 15.5 specifically teaches this pitfall, add a brief note here pointing to 15.5 (or include `catchError` on the inner call).
   - **Lines 29–40 & 77–87**: Missing imports (`HttpClient`, `Subject`, `debounceTime`, `distinctUntilChanged`, `switchMap`, `exhaustMap`, `toSignal`, `takeUntilDestroyed`). Uses `toSignal` (15.6) and `takeUntilDestroyed()` (15.5) before they are taught (though both are thoughtfully footnoted with lesson numbers).
   - Verified accurate: timing trace for all four operators (`la` 300ms @ t=0, `lat` 100ms @ t=50), `mergeMap` (not deprecated `flatMap`), `takeUntilDestroyed()` inside `constructor()`, and signal update `this.placed.set(order)` (zoneless-safe).
3. **Content Completeness**:
   - **Missing mutation warning for `switchMap`**: Never warns that `switchMap` should NOT be used for writes/mutations (`POST`/`PUT`/`DELETE`), because cancelling on the client may leave the server half-processed or already mutated — use `concatMap` or `exhaustMap` for mutations.
   - Worth a 1-line note that `flatMap` is a deprecated alias for `mergeMap` seen in older code.
4. **Clarity & Writing**: Excellent decision tree diagram and timing table!
5. **Teaching Quality**: One of the clearest lessons in the batch. Adding the "no `switchMap` on writes" rule and a forward pointer about inner `catchError` will make the examples production-safe.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 15.4 `combining-observables` — "Combining and sharing observables"
1. **Lesson Overview**: `slug: combining-observables` | `title: "Combining and sharing observables"` | `kind: task` | **Goal**: Combine streams with the right combination function, and share one request between subscribers with `shareReplay`. | **Main concepts**: `combineLatest`, `forkJoin`, `zip`, `withLatestFrom`, `shareReplay(1)`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Line 51 (`withLatestFrom` table result)**: Lists test result as `[2]`. **Technically wrong!** `a.pipe(withLatestFrom(b))` ALWAYS emits a **2-element tuple** `[valueFromA, latestFromB]` (e.g., `['click', 2]`), never a 1-element array `[2]`. **Fix**: Show a real pair like `['click', 2]`.
   - **Lines 31 vs 38–39 & 48 (Code/output mismatch)**: Line 31 maps to `` `${size} with ${milk}` `` (`"S with oat"`, `"L with oat"`), yet lines 38–39 and 48 report the output as `*S+oat*` and `*L+oat*`. **Fix**: Align the reported output to `"S with oat"` and `"L with oat"`.
   - **Line 90 (`shareReplay(1)` missing critical caveats)**: `shareReplay(1)` defaults to `refCount: false`. While acceptable for a single completing HTTP GET on *success*, it has two major pitfalls learners must know: (1) on an **endless** Observable, `shareReplay(1)` **leaks** (never unsubscribes from the source even when all subscribers leave) unless `{ bufferSize: 1, refCount: true }` is passed; (2) on a **failed** HTTP request, `shareReplay(1)` caches and replays the **error** forever to all future subscribers. **Fix**: Add a brief warning/note covering `refCount: true` and error caching.
   - **Lines 85–92**: Missing imports (`Service`, `inject`, `HttpClient`, `shareReplay`).
3. **Content Completeness**:
   - Does not mention `forkJoin` error semantics (if one request errors, the entire `forkJoin` errors and cancels the others) or its object syntax `forkJoin({ menu: ..., hours: ... })`.
   - Line 110 tells learners to use `startWith(...)` without ever introducing it or its import (`rxjs`).
4. **Clarity & Writing**: Lines 72–74 ("In the `withLatestFrom` test... `zip` stopped after two pairs...") describe test runs whose input streams were never shown to the learner, leaving `[1,"a"]`, `[2]`, and "cart size 2" hanging without context. Show the tiny input streams or remove the disembodied test numbers.
5. **Teaching Quality**: Good conceptual grouping of the four combinators, but undermined by the `[2]` inaccuracy, `S with oat` vs `S+oat` mismatch, and unshown test inputs.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 6 | Completeness: 7 | Clarity: 7 | Writing: 8 | Teaching: 7

---

### 15.5 `subscriptions-and-errors` — "Subscriptions and error handling"
1. **Lesson Overview**: `slug: subscriptions-and-errors` | `title: "Subscriptions and error handling"` | `kind: task` | **Goal**: Clean up every subscription when its component is removed, and handle errors without ending the stream. | **Main concepts**: Subscription leaks, `takeUntilDestroyed()`, `DestroyRef` + `NG0203`, `AsyncPipe`, inner vs outer `catchError`. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Line 125 (Common mistakes #2)**: "It was called outside the constructor." Slightly too narrow — line 73 correctly notes "in the constructor or a field initializer". **Fix**: Say "outside an injection context (constructor or field initializer)".
   - **Lines 88–89**: "Streams that complete on their own, such as one HTTP request, end by themselves." True *once the response arrives*, but if a component is destroyed mid-request, the callback still executes unless unsubscribed (`takeUntilDestroyed()` cancels in-flight requests cleanly). Add a 1-sentence nuance.
   - **Lines 27–40, 80–85, 98–111**: Missing import notes for `interval`, `catchError`, `of` (from `rxjs`) and `DestroyRef` (from `@angular/core`).
   - Verified accurate: `takeUntilDestroyed()` in `constructor()` vs `ngOnInit()` with `this.destroyRef` (`NG0203`), `AsyncPipe` zoneless/OnPush safety, and inner vs outer `catchError`.
3. **Content Completeness**:
   - Worth mentioning `EMPTY` (from `rxjs`) for `catchError(() => EMPTY)` when you want to ignore an error without emitting a fallback value (e.g., inside `exhaustMap` on a failed POST).
   - Worth noting that `takeUntilDestroyed()` should generally be placed at the **end** of `.pipe(...)` so inner streams are also torn down cleanly.
4. **Clarity & Writing**: Very clear, accurate, and well-structured. Lines 69, 73, 114 use "In a test..." phrasing.
5. **Teaching Quality**: Excellent Before/After `catchError` comparison and concrete `NG0203` error callout.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 15.6 `rxjs-interop` — "Signals and RxJS interop"
1. **Lesson Overview**: `slug: rxjs-interop` | `title: "Signals and RxJS interop"` | `kind: task` | **Goal**: Read streams as signals in templates, feed signals into RxJS chains, and decide when to use a signal vs an Observable. | **Main concepts**: `toSignal()` (`initialValue`, `requireSync`, `NG0601`, error rethrow), `toObservable()` (effect-based batching, initial emission, injection context/`injector`), state vs events decision matrix. | **Level**: Intermediate.
2. **Technical Accuracy**:
   - **Lines 30–36 (`Try it` missing inner `catchError`)**: Line 33 has `switchMap((q) => this.api.search(q))` with NO `catchError`, even though lines 72–73 of this very lesson warn that an uncaught error makes reading `results()` throw! **Fix**: Add `.pipe(catchError(() => of([])))` inside `switchMap` (also add `distinctUntilChanged()`).
   - **Line 65 (`toSignal` injection context)**: Says `toSignal` "must be called in the constructor or a field initializer" without mentioning the `{ injector }` option here (though it is mentioned on line 110). Add "or pass `{ injector }`" on line 65 for consistency with line 86.
   - **Line 41**: Uses `$any($event.target).value` — valid in Angular templates, though a template ref `#q (input)="term.set(q.value)"` is cleaner and stays type-safe.
   - **Lines 26–36**: Missing import notes for `debounceTime`, `switchMap` (from `rxjs`) and `signal`, `inject` (from `@angular/core`).
   - Verified accurate: `toSignal` immediate subscription & auto-unsubscription, `NG0601` on async Observable with `requireSync: true`, `toObservable` effect-based batching (`1, 2, 3 -> 3`) and initial emission.
3. **Content Completeness**:
   - Shows when `requireSync: true` *fails* (`timer(10)` -> `NG0601`), but never gives a concrete example of an Observable where `requireSync: true` *succeeds* (e.g., `BehaviorSubject` or `of(...)`).
4. **Clarity & Writing**: Very crisp; the state-vs-events distinction and decision table on lines 88–100 are standout. Lines 67–73 & 81 use "In tests..." phrasing.
5. **Teaching Quality**: Strong capstone unifying Signals, `httpResource`, and RxJS. Adding inner `catchError` to Try it and a `BehaviorSubject` example for `requireSync` makes it near-flawless.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

## Quiz Review (Chapters 13–15: 33 Questions)

**Summary**: **29 of 33 questions passed cleanly** with accurate Angular 22 answers and clear explanations. **4 questions are flagged** below (1 markdown bug, 1 subtle ambiguity, 1 untested option in match-pair, 1 Angular 22 completeness note), plus **1 structural pattern issue** across the bank.

### Flagged Questions
1. **`http-10`** (`http-resource`, line 3433) — **Broken Markdown (nested backticks)**:
   - *Problem*: `"prompt": "Why does `httpResource(() => `/api/drinks/${this.id()}`)` load a new drink when `id` changes?"` nests single backticks inside a single-backtick inline code span, breaking Markdown rendering.
   - *Fix*: Wrap the outer code span in double backticks: `` "Why does ``httpResource(() => `/api/drinks/${this.id()}`)`` load a new drink when `id` changes?" ``
2. **`rxjs-11`** (`rxjs-interop`, lines 3728–3749) — **Subtle ambiguity in prompt**:
   - *Problem*: Prompt asks "`results = toSignal(this.api.search('lat'))` has the type `Drink[] | undefined`. What removes `undefined`?" Technically, **both** option `a` (`{ initialValue: [] }`) and option `b` (`{ requireSync: true }`) remove `undefined` from the TypeScript type — option `b` only fails at *runtime* with `NG0601` because HTTP is async.
   - *Fix*: Change prompt to: "`results = toSignal(this.api.search('lat'))` has the type `Drink[] | undefined`. What **safely** removes `undefined` for this HTTP request?"
3. **`http-03`** (`http-errors`, lines 3257–3281) — **Untaught item in match-pair**:
   - *Problem*: Pair 4 tests status `` `201` `` ("Created, for example a new order"), which is never mentioned in `http-errors.md` (or `http-client.md`).
   - *Fix*: Either mention `200`/`201` briefly in `http-errors.md`, or replace `201` in `http-03` with `503` or `401` (or `403`, hinted on line 62 as "forbidden").
4. **`forms-10`** (`signal-forms`, lines 3150–3175) — **Angular 22 completeness note**:
   - *Problem*: Answer `a` ("Add `novalidate` to the `<form>`") matches the current lesson, but once `signal-forms.md` adds `[formRoot]`, learners should know `[formRoot]` adds `novalidate` automatically.
   - *Fix*: Update explanation to: "`[formField]` adds native `required` and `min` attributes, so the browser blocks submit unless the form has `novalidate` (or uses `[formRoot]`, which adds `novalidate` automatically)."

### Bank-Wide Structural Note
- **All 27 single-choice questions** in Chapters 13–15 (`forms-01..04, 06..10`, `http-01..02, 04..05, 07..10`, `rxjs-01, 03..04, 06..12`) have `"answer": "a"`. Verify that the quiz runner always shuffles options; even if it does, varying answer keys in `questions.json` is good authoring hygiene.

*(Cleanly passing 29 questions: `forms-01`, `forms-02`, `forms-03`, `forms-04`, `forms-05`, `forms-06`, `forms-07`, `forms-08`, `forms-09`, `forms-11`, `http-01`, `http-02`, `http-04`, `http-05`, `http-06`, `http-07`, `http-08`, `http-09`, `rxjs-01`, `rxjs-02`, `rxjs-03`, `rxjs-04`, `rxjs-05`, `rxjs-06`, `rxjs-07`, `rxjs-08`, `rxjs-09`, `rxjs-10`, `rxjs-12`.)*

---

## Batch 4 Cross-Lesson Observations

1. **Chapter 13 — Forms vs. Signal Forms Positioning**:
   - Great job including all three form systems (`Template-driven`, `Reactive`, `Signal Forms`) in Angular 22, and `topics.json` line 161 should be updated too — its blurb still reads `"Collect and validate user input with template-driven and reactive forms."` (omitting Signal Forms!).
   - Signal Forms (`13.6`) needs updating to the **stable Angular 22** ergonomics: introduce `[formRoot]` (which handles `novalidate` + `preventDefault()` + declarative `submission`), remove the redundant `f().markAsTouched()` inside `onInvalid`, and fix `13.7` not to recommend implementing both `ControlValueAccessor` and `FormValueControl` on the same component.
   - `13.4` (`validators.md` line 105) promises that Chapter 14 replaces the `setTimeout` async validator with a real HTTP request, but Chapter 14 never follows up.
2. **Chapter 14 (HTTP) Before Chapter 15 (RxJS) Ordering**:
   - Overall, placing HTTP before RxJS works surprisingly well in `14.1`, `14.2`, and `14.5` (because `HttpClient.subscribe()` and `httpResource` need almost zero RxJS theory).
   - **Friction points** occur in **`14.3` (`interceptors.md`)** and **`14.4` (`interceptor-recipes.md`)**, where `.pipe(...)`, `finalize`, `retry`, `timer`, and `tap` appear before Chapter 15 defines `.pipe()` or any operators (`tap` on `14.4` line 134 is completely undefined). Adding a 1-sentence gloss for `.pipe()` in `14.3` and removing undefined `tap` jargon in `14.4` will smooth the bridge without needing to reorder the chapters.
3. **Missing `BehaviorSubject` & Standalone `[formControl]` Bridges**:
   - `[formControl]` is used in `13.7` without being introduced in `13.3`.
   - `Subject` is introduced only in a 1-line footnote in `15.2`, and `BehaviorSubject` is never introduced anywhere in Ch 15 (leaving `15.6`'s `requireSync: true` without a positive example).
4. **Recurring "In a test..." Voice & Incomplete Try-It Code**:
   - At least 11 lessons in Batch 4 contain phrases like *"In a test, ..."* or *"In tests against a small café API, ..."* (artifacts from the author's verification harnesses) — and in `14.4` (lines 80–81) and `15.4` (lines 38, 48, 51, 72–74) those test logs actually diverge from the code printed in the lesson! Rewriting those sentences in direct learner-facing voice and verifying every Try-it compiles standalone (fixing forward references in `13.6` and `14.3` and JSON comments in `14.2`) will noticeably raise polish.

---

# Batch 5 Audit Report — Track 3: Professional Angular (Chapters 16–19)
**Scope:** 14 lessons (`content/lessons/*.md`) + 39 quiz questions (`quiz/questions.json`, lines 3777–4830), audited against Angular 22.3 and `course-shell/scripts/validate-course.mjs`.
*(All 14 lessons pass structural validator rules: guided section ordering, <=25 lines/code block, 3–6 Recap bullets, 1–5 Common mistakes bullets, and every cross-lesson number matches `content/topics.json`.)*

---

## Chapter 16 — State Management (`state-management`)

### 16.1 `application-state` — "Application state"
1. **Lesson Overview**: `slug: application-state` | Title: "Application state" | `kind: concept` | Goal: Sort state into local, shared, server, and URL state, choose the smallest fitting tool, and pick store DI scope | Main concepts: 4 state categories, state tool ladder (signals → state service → facade → SignalStore → NgRx Store), provider scope (`@Service()` / root, route `providers` + `withAutoCleanupInjectors()`, component `providers`) | Level: Advanced.
2. **Technical Accuracy**:
   - **Line 71**: *"**Actually:** the libraries add conventions, not new powers."* — Slightly overstated for NgRx Store, which adds real runtime/tooling capabilities (Redux DevTools time-travel & action history, runtime immutability/serializability checks, meta-reducers), not solely conventions. **Correction:** *"the libraries add structure, conventions, and tooling (such as Redux DevTools action logs) — not new Angular reactivity primitives."*
   - **Lines 88–96**: Header comment `// src/app/menu/menu-filter.ts` implies a complete file but omits imports (`Component`, `inject` from `@angular/core`, `FilterStore`). **Correction:** Add `(partial)` or include imports.
   - *(Verified accurate for Angular 22: `@Service()` on line 83 and `withAutoCleanupInjectors()` on line 84.)*
3. **Content Completeness**:
   - Line 84 mentions `withAutoCleanupInjectors()` without noting where it lives (`provideRouter(routes, withAutoCleanupInjectors())` from `@angular/router`) — acceptable since it defers to lesson 21.3, though a 4-word hint helps.
   - Does not briefly mention persisted/session state (`localStorage`/cookies) or form state as common edge cases in the 4-bucket table.
4. **Clarity & Writing**:
   - **Line 84**: *"never by default; on leaving, with `withAutoCleanupInjectors()`"* — terse before 21.3. **Improved:** *"never by default; when leaving the route if `withAutoCleanupInjectors()` is enabled on the router (lesson 21.3)"*.
   - **Line 101**: *"In a test, two widgets..."* — reads like an author verification note rather than learner-facing prose. **Improved:** *"When two filter widgets each list `FilterStore` in their `providers`, each keeps its own filter state, separate from the page's store."*
5. **Teaching Quality**: Strong mental model ("one owner" + ladder decision tree), clear tree diagram and tables, practical symptom-based Common mistakes. Recommend replacing the passive "In a test" phrasing with a concrete scenario or mental walkthrough.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 8 | Clarity: 8 | Writing: 8 | Teaching: 9

---

### 16.2 `facade-pattern` — "The facade pattern"
1. **Lesson Overview**: `slug: facade-pattern` | Title: "The facade pattern" | `kind: concept` | Goal: Build a facade with private state, read-only signals, and intent methods; add optimistic delete; spot leaky facades | Main concepts: Facade + thin API service separation, `patch()` helper, optimistic updates with rollback, leaky facade anti-patterns | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 100–106 (Concurrent optimistic rollback bug)**:
     `const before = this.state().orders;` snapshots the entire array. If a user cancels order #1 and immediately cancels order #2, and #1 fails while #2 succeeds, `this.patch({ orders: before, ... })` resurrects **both** #1 and #2 (undoing #2's successful cancel). **Correction:** Either note the single-flight assumption or restore only the failed item (e.g., save `const removed = this.state().orders.find(o => o.id === id)` and re-insert it into current `this.state().orders` on error).
   - **Lines 51–57 (Overlapping `load()` race condition)**: Subscribing directly inside `load()` has no cancellation or in-flight guard; two rapid `load()` calls can resolve out of order. **Correction:** Briefly note that overlapping calls are a reason to reach for RxJS `switchMap` / `rxMethod` (lesson 16.4) or `httpResource`.
   - **Lines 39–62**: File header `// src/app/orders/orders-facade.ts` omits imports (`Service`, `inject`, `signal`, `computed`, `OrdersApi`, `Order`).
3. **Content Completeness**:
   - Line 121 mentions `asReadonly()` in the leak table without showing how it works in code (the example only uses `computed()`).
   - Missing a key enterprise benefit of facades: a facade can sit in front of **SignalStore or NgRx Store** too, insulating components if you swap the backing store implementation later.
4. **Clarity & Writing**:
   - **Line 124**: *"one facade for the whole app"* is an architecture anti-pattern ("god facade"), not strictly a "leak" of internals. Consider retitling the section *"Leaky and overgrown facades"* or moving it to Common mistakes.
   - Clear prose otherwise; crisp sequence diagram.
5. **Teaching Quality**: Excellent flow + stepped sequence diagrams, great practical "quick test" (lines 126–127) and good safety guidance (never use optimistic updates for payments).
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 16.3 `advanced-signals` — "linkedSignal and untracked"
1. **Lesson Overview**: `slug: advanced-signals` | Title: "linkedSignal and untracked" | `kind: task` | Goal: Build user-overridable derived state with `linkedSignal`, preserve valid selection via `previous`, and read signals without tracking via `untracked` | Main concepts: `linkedSignal` shorthand & `{ source, computation }` form, `previous`, `untracked()` | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 63–67 (Runtime crash + unsound type on empty array)**:
     ```typescript
     protected readonly selected = linkedSignal<Drink[], Drink>({
       source: this.menu,
       computation: (drinks, previous) =>
         drinks.find((d) => d.id === previous?.value.id) ?? drinks[0],
     });
     ```
     If `this.menu()` is ever empty (`[]` — e.g., before HTTP finishes or empty search), `drinks[0]` is `undefined` (violating the `Drink` type), and on the **next** run `previous` is `{ source: [], value: undefined }`, so `previous?.value.id` throws **`TypeError: Cannot read properties of undefined (reading 'id')`**. **Correction:** Type as `linkedSignal<Drink[], Drink | undefined>` and use optional chaining on `value`: `drinks.find((d) => d.id === previous?.value?.id) ?? drinks[0]`.
   - **Lines 46–47 (Misleading TypeScript inference claim)**:
     *"Without one, TypeScript inferred only the values the function can return, `'M' | 'S'`, and `size.set('L')` failed with TS2345."*
     If `Drink.defaultSize` is already typed as `Size`, TypeScript **does** infer `WritableSignal<Size>` without `<Size>`! It only infers `'M' | 'S'` if the computation returns a narrower type/literal union (e.g., `this.drink().isEspresso ? 'S' : 'M'` or `null`). **Correction:** Explain that an explicit type argument is needed when the computation returns a narrower type (such as `null` or a subset of literals) than all values you plan to `.set()`.
3. **Content Completeness**:
   - Could note that `untracked(this.session.name)` (passing the signal directly) also works alongside `untracked(() => this.session.name())`, and explicitly state in "Why you need it" that `linkedSignal` replaces the anti-pattern of updating a signal inside an `effect()`.
   - Mention `untracked()` inside `computed()` with a brief note/example (currently only shown inside `effect()`).
4. **Clarity & Writing**:
   - **Lines 43, 74, 100**: Three occurrences of *"in a test, ..."* — reads like QA notes rather than learner instructions.
   - Line 30 omits noting `input` is from `@angular/core` (acceptable since taught in Ch 7).
5. **Teaching Quality**: Strong examples (drink size reset + preserving selection on menu reload) and a clear 3-way comparison table (`computed` vs `signal` vs `linkedSignal`). However, as a `kind: task` lesson, `## Try it` gives no hands-on steps or verification task for the learner — it just prints code and a test result.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 8 | Clarity: 8 | Writing: 8 | Teaching: 8

---

### 16.4 `ngrx-signal-store` — "NgRx SignalStore"
1. **Lesson Overview**: `slug: ngrx-signal-store` | Title: "NgRx SignalStore" | `kind: task` | Goal: Write a SignalStore with `withState`/`withComputed`/`withMethods`/`patchState`, load async data with `rxMethod` + `tapResponse`, and choose root vs component scope | Main concepts: `@ngrx/signals`, `signalStore`, `patchState`, `rxMethod`, `tapResponse`, store scope | Level: Advanced.
2. **Technical Accuracy**:
   - **Line 36 (Unused import)**: `import { computed, inject } from '@angular/core';` imports `inject` in the first code block (lines 35–49) where `inject` is **never used**. **Correction:** Remove `inject` from line 36 (or mention adding it when writing `withMethods` on line 77).
   - **Lines 60–64 (Invalid TypeScript snippet mixing decorator metadata and class body)**:
     ```typescript
     providers: [MenuStore],
     protected readonly store = inject(MenuStore);
     ```
     Placing a decorator property and a class field back-to-back without `@Component({...}) export class MenuPage { ... }` is invalid syntax if copied. **Correction:** Wrap in a minimal 7-line `@Component` + class shell.
   - **Lines 77–91 (Missing RxJS imports, especially standalone `pipe`)**: Uses `pipe`, `tap`, `switchMap` without mentioning `import { pipe, tap, switchMap } from 'rxjs'`. Standalone `pipe()` from `'rxjs'` is a notorious stumbling block for learners used to `obs.pipe(...)`.
   - **Lines 103–104 (Potential memory leak caveat with root store)**: *"It unsubscribes when the store is destroyed."* If `store` is `providedIn: 'root'` (shown right below on line 113!) and a component calls `store.load(this.query)` with a component signal, the store is **never** destroyed — so the reactive connection leaks unless `{ injector: this.injector }` is passed to `store.load(this.query, { injector })`. **Correction:** Add a 1-sentence caveat for root stores accepting component signals.
   - **Lines 123–124 (Imprecise mutation explanation)**: *"the state object was the same, so no signal changed."* In `@ngrx/signals`, each top-level state property is its own signal; even returning a **new** state object `{ drinks: s.drinks }` after `s.drinks.push(x)` still fails to update because the `drinks` array reference didn't change (`Object.is`). **Correction:** *"the `drinks` array kept the same reference, so the `drinks` signal did not change."*
3. **Content Completeness**:
   - Missing `withHooks` (`onInit` / `onDestroy`), one of the core SignalStore primitives (commonly used to trigger initial loads).
   - Suggest typing state via an `interface MenuState` instead of inline `[] as Drink[]` and `null as string | null` casts.
4. **Clarity & Writing**:
   - Lines 100, 118, 123: Three *"in a test, ..."* phrases.
   - Line 40 references `Drink` without defining or importing it.
5. **Teaching Quality**: Good continuity from lesson 16.2 (why teams standardize facades with SignalStore) and solid explanation of why `tapResponse` prevents inner errors from killing `rxMethod`. Like 16.3, `## Try it` is passive rather than giving the learner an active coding task.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 8 | Clarity: 8 | Writing: 8 | Teaching: 8

---

### 16.5 `ngrx-store` — "NgRx Store and the Redux pattern"
1. **Lesson Overview**: `slug: ngrx-store` | Title: "NgRx Store and the Redux pattern" | `kind: concept` | Goal: Explain the Redux flow, define actions with `createActionGroup` and state with `createFeature`, read selectors via `selectSignal`, and write a functional effect | Main concepts: Actions, reducers, selectors, functional effects, `provideStore`/`provideState`/`provideEffects`, dev-mode state freezing | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 101–115 & 125–128 (Missing `@ngrx/effects` and `rxjs` import attributions)**: Line 80–81 states *"All these functions come from `@ngrx/store`"*, and later snippets use `createEffect`, `Actions`, `ofType`, `provideEffects` (from `@ngrx/effects`), `Store`, `provideStore`, `provideState` (from `@ngrx/store`), `inject` (`@angular/core`), and `exhaustMap`, `map`, `catchError`, `of` (`rxjs`) without ever telling the learner which functions come from `@ngrx/effects`! **Correction:** Add brief import notes in callouts ①/② and lines 121–128.
   - **Lines 61, 67–71, 109 (Unhandled dispatched actions)**: `CartActions.checkoutFailed` is declared (line 61) and dispatched in the effect (line 109), and `checkoutStarted` is dispatched, yet `cartFeature`'s reducer has no `on(CartActions.checkoutFailed, ...)` case (nor an `error` field). Valid at runtime (ignored), but incomplete for learners tracing what happens on error.
3. **Content Completeness**:
   - Missing `createSelector` / `extraSelectors` inside `createFeature` — memoized derived selectors are one of NgRx Store's primary benefits.
   - Line 20 mentions `@ngrx/store-devtools` but never shows `provideStoreDevtools()` in `app.config.ts`.
4. **Clarity & Writing**:
   - Lines 79, 130, 135: Three *"in a test, ..."* phrases.
   - Otherwise remarkably clear, well-paced explanation of Redux without overwhelming boilerplate.
5. **Teaching Quality**: Excellent stepped sequence diagram (lines 29–42), clean 4-part summary table, and an honest, pragmatic *"When to choose it"* section.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

## Chapter 17 — Change Detection & Performance (`change-detection`)

### 17.1 `change-detection` — "Change detection"
1. **Lesson Overview**: `slug: change-detection` | Title: "Change detection" | `kind: concept` | Goal: Explain change detection, list OnPush triggers, and fix stale views | Main concepts: `ChangeDetectionStrategy.OnPush` (default in Angular 22) vs `Eager` (formerly `Default`), mutation trap, `markForCheck()` vs `detectChanges()` | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 97–98 (Imprecise OnPush behavior description)**: *"In a test, without `markForCheck` the new text did not appear until an unrelated click."* In Angular 22 (OnPush default), an unrelated click in a **different** (sibling/parent) component will **not** check an unmarked OnPush component — only an event inside *this* component (or one of its children), or another trigger targeting it, will! **Correction:** *"until another event inside the same component triggered a check."*
   - **Line 104 (Nuance on `detectChanges()`)**: *"checks this component and its children right now"* — technically it checks this component and its **Eager or marked/dirty** children; clean OnPush children are still skipped unless their inputs changed.
   - **Line 38**: *"an event handler in its template runs"* — also includes event handlers in any **child/descendant** component (events mark ancestors).
   - **Lines 84–92**: `ChangeDetectorRef` import from `@angular/core` is omitted; `setTimeout` in `constructor()` is never cleaned up on destroy (`DestroyRef`), and note that calling `detectChanges()` on a destroyed view throws an error.
   - *(Verified accurate for Angular 22: OnPush is default, `ChangeDetectionStrategy.Eager` replaces deprecated `Default`.)*
3. **Content Completeness**:
   - Front-matter lists `api: ["ChangeDetectionStrategy", ...]` and line 42 names `ChangeDetectionStrategy.Eager`, yet the lesson **never shows** the `@Component({ changeDetection: ChangeDetectionStrategy.Eager })` syntax!
   - Does not mention **local/targeted change detection** for signals (unlike `markForCheck()`, a signal change marks only the view that reads it without re-checking unmarked OnPush ancestors).
4. **Clarity & Writing**:
   - Lines 45, 66, 97: Three *"in a test, ..."* phrases.
   - Very clear explanation of the mutation trap and why switching to `Eager` is an anti-pattern.
5. **Teaching Quality**: Strong before/after mutation snippet, helpful OnPush trigger table, and clear `markForCheck` vs `detectChanges` comparison. Adding a 3-line `@Component` snippet for `ChangeDetectionStrategy.Eager` and a quick tree diagram showing which components get checked would elevate it further.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

### 17.2 `zoneless` — "Zoneless Angular"
1. **Lesson Overview**: `slug: zoneless` | Title: "Zoneless Angular" | `kind: concept` | Goal: Explain why Angular runs without Zone.js, list what schedules checks, and migrate Zone-dependent code | Main concepts: Zone.js patching vs zoneless scheduling, migration steps (`toSignal`, OnPush, removing Zone.js), why `NgZone.run()` stops working | Level: Advanced.
2. **Technical Accuracy**:
   - **Line 87 (Critical migration omission)**: *"4. Remove Zone.js from `polyfills` and `package.json`, and test the app."* Older Angular 18–20 projects also have **`provideZoneChangeDetection()`** in `app.config.ts`. Removing `zone.js` without removing `provideZoneChangeDetection()` (or replacing it with `provideZonelessChangeDetection()` on older versions) causes an immediate runtime crash (`NG0908: In this configuration Angular requires Zone.js`)! **Correction:** Add *"remove `provideZoneChangeDetection()` from `app.config.ts`"* to step 4 (and briefly mention `provideZonelessChangeDetection()` / `provideZoneChangeDetection()` in "How you can tell").
   - **Lines 102–103**: *"a field changed inside `NgZone.run()` appeared only after the next click."* Same caveat as 17.1: only a click (or trigger) targeting *that* OnPush component, not any arbitrary click.
   - **Line 38 (Flow diagram)**: `schedule -> check: next frame` — Angular's scheduler coalesces checks via microtask / animation frame hybrid scheduling; "next tick/frame (coalesced)" is slightly more exact.
   - **Line 79**: `toSignal` import from `@angular/core/rxjs-interop` not noted (covered in 15.6).
3. **Content Completeness**:
   - Missing `provideZonelessChangeDetection()` and `provideZoneChangeDetection()` — essential for reading or migrating existing codebases.
   - Missing `PendingTasks` (optional 1-sentence mention for SSR stability in zoneless apps when doing custom async work outside `HttpClient`).
4. **Clarity & Writing**:
   - Lines 51, 102: Two *"in a test, ..."* phrases.
   - Very crisp Zone.js vs Zoneless comparison table (lines 41–46) and strong note on line 48–49 connecting OnPush to Zone.js.
5. **Teaching Quality**: Clear Before/After migration snippet, great myth-busting callout (`markForCheck()` not needed after every request), and realistic Common mistakes. Fixing Step 4 makes the migration guide genuinely safe to follow.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 7 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 17.3 `deferrable-views` — "Deferrable views: @defer"
1. **Lesson Overview**: `slug: deferrable-views` | Title: "Deferrable views: @defer" | `kind: task` | Goal: Defer a heavy component with `@defer`, `@placeholder`, `@loading`, triggers, and verify lazy chunk splitting via `ng build` | Main concepts: `@defer`, `@placeholder`, `@loading`, `@error`, triggers (`on idle`/`viewport`/`interaction`/`hover`/`timer`/`immediate`/`when`), `prefetch`, bundle-splitting constraints, HMR `NG0751` | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 84–88 (Broken code snippet — template compile error!)**:
     ```html
     @defer (on interaction; prefetch on idle) {
       <app-sales-chart />
     }
     ```
     Using `on interaction` with **no parameter** and **no `@placeholder` block** fails to compile in Angular (the compiler requires a `@placeholder` block with a single root element, or an explicit target reference like `on interaction(triggerBtn)`). Even lines 92–93 directly below state this rule! **Correction:** Add `@placeholder { <button>Show sales chart</button> }` to lines 84–88.
   - **Line 76 (Imprecise trigger description)**: *"`on interaction` | the user clicks or types in the placeholder"* — `on interaction` listens for `click` and `keydown` events (e.g., pressing Enter/Space on a focused button, not just typing text). **Correction:** *"the user clicks or presses a key (`keydown`) on the placeholder."*
   - **Line 51 (Naming mismatch)**: Build output prints `heavy-chart`, whereas the lesson's component is `SalesChart` (`<app-sales-chart />`). **Correction:** Align chunk name to `sales-chart` for consistency.
   - *(Verified accurate: `NG0751` with HMR on line 106.)*
3. **Content Completeness**:
   - Missing **target reference syntax** for `on interaction(showBtn)`, `on hover(area)`, `on viewport(sentinel)` — very common in real apps when the trigger button lives outside the `@defer` block.
   - Missing a code example of `@loading (after 100ms; minimum 300ms)` (table mentions `after`, code only shows `minimum`).
   - Missing brief note in *"What stops deferring"* that deferred components/directives/pipes must be **standalone** (relevant when importing older NgModule-based libraries).
4. **Clarity & Writing**:
   - Line 97 Key Idea mentions only *"in the same template"*, while lines 100–101 rightly add TypeScript references like `viewChild(SalesChart)`. Update Key Idea to *"used nowhere else in the same component"*.
   - Lines 46, 99: Two *"in a test, ..."* phrases.
5. **Teaching Quality**: Practical example (below-the-fold sales chart), great `ng build` + HMR `NG0751` tip, clean tables. `## Try it` lacks an active learner exercise.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 8 | Clarity: 8 | Writing: 9 | Teaching: 8

---

### 17.4 `rendering-performance` — "Rendering performance"
1. **Lesson Overview**: `slug: rendering-performance` | Title: "Rendering performance" | `kind: task` | Goal: Optimize images with `NgOptimizedImage`, eliminate repeated template work with `computed()`/pure pipes, and offload heavy work to a Web Worker | Main concepts: `NgOptimizedImage` (`ngSrc`, `width`/`height`, `fill`, `priority`), `computed()` & pure pipes vs template methods, `ng generate web-worker` & `Worker` | Level: Advanced.
2. **Technical Accuracy**:
   - **Line 74 (Broken template usage of pure pipe)**:
     *"so `{{ orders() | sortByDate }}` sorts once per new list, not on every check."*
     `orders()` is an **array of objects** — interpolating an array in `{{ ... }}` renders `[object Object],[object Object]`! **Correction:** Use `@for (order of orders() | sortByDate; track order.id)` (or a scalar formatting pipe example for `{{ ... }}`).
   - **Lines 114–118 (Web Worker thread/memory leak + SSR crash risk)**:
     Every call to `run()` creates a new `new Worker(...)` and **never calls `worker.terminate()`** (neither after receiving the result nor on component destroy via `DestroyRef`), leaking background threads/memory. Also lacks `if (typeof Worker !== 'undefined')` guard (which Angular CLI's own schematic includes for SSR/environment safety). **Correction:** Terminate the worker in `onmessage` (or store it and terminate via `DestroyRef.onDestroy()`), and note `typeof Worker !== 'undefined'`.
   - **Line 41 (Missing critical `fill` requirement)**: *"For an image that fills its container, use the `fill` attribute instead of `width` and `height`."* When using `fill`, the parent container **must** have `position: relative` (or `fixed`/`absolute`) and explicit dimensions, otherwise Angular warns (`NG02952`) or the image stretches across the whole viewport! **Correction:** Add that parent-positioning requirement.
   - **Lines 117 vs 124 (Output mismatch)**: Code sends `worker.postMessage('orders')`, while line 124 says *"the page logged `worker response to hello`"*. **Correction:** Change line 124 to `*worker response to orders*` (or change line 117 to `'hello'`).
3. **Content Completeness**:
   - Front-matter goal (line 7) says *"Use NgOptimizedImage with sizes and priority"*, which risks confusion with `NgOptimizedImage`'s responsive `sizes` attribute (for `srcset`/image loaders, neither of which is covered). Either reword goal to *"dimensions (`width`/`height`) and `priority`"* or add a brief note on image loaders (`provideCloudinaryLoader`, etc.) and responsive `sizes`.
   - Line 140 says *"Measure first, then fix the biggest cost"*, yet the lesson never mentions **how** to measure (Chrome DevTools Performance tab, Lighthouse, Angular DevTools Profiler).
4. **Clarity & Writing**:
   - Lines 36, 43, 70, 124: Four *"in a test, ..."* phrases.
   - Line 115: Consider noting `{ type: 'module' }` as standard Web Worker option (even though Angular's esbuild handles it).
5. **Teaching Quality**: Good trilogy of real performance issues (LCP/CLS images, wasted CD work, main-thread blocking) and clear `computed()` before/after. Needs fixes to the pipe snippet, worker cleanup, and `'orders'`/`'hello'` mismatch.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 6 | Completeness: 7 | Clarity: 8 | Writing: 8 | Teaching: 8

---

## Chapter 18 — Angular CDK (`cdk`)

### 18.1 `virtual-scrolling` — "Virtual scrolling"
1. **Lesson Overview**: `slug: virtual-scrolling` | Title: "Virtual scrolling" | `kind: task` | Goal: Install `@angular/cdk`, render 10,000 orders with `cdk-virtual-scroll-viewport`, and decide when virtual scrolling fits | Main concepts: Angular CDK, `CdkVirtualScrollViewport`, `CdkFixedSizeVirtualScroll`, `CdkVirtualForOf` (`*cdkVirtualFor`), `itemSize`, `contain: strict`, trade-offs | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 36–48**: File header `// src/app/orders/order-history.ts` includes the `@angular/cdk/scrolling` import on line 37 but omits `Component`, `inject` (`@angular/core`), `OrdersFacade`, and `Order`. Minor copy-paste friction.
   - *(Verified accurate: standalone imports `CdkVirtualScrollViewport`, `CdkFixedSizeVirtualScroll`, `CdkVirtualForOf`; `*cdkVirtualFor` structural directive instead of `@for`; `itemSize="40"` coerced to number; `contain: strict` collapsing viewport without CSS height.)*
3. **Content Completeness**:
   - Very well-scoped! Minor optional additions: mention `box-sizing: border-box` on `.row` (so padding/borders don't break `itemSize`), and optionally note `ng add @angular/cdk` alongside `npm install @angular/cdk` (ensuring matching major version).
   - Optionally mention `minBufferPx`/`maxBufferPx` or horizontal orientation in 1 sentence.
4. **Clarity & Writing**:
   - Lines 70, 92: Two *"in a test, ..."* phrases.
   - Line 47: `protected readonly byId = ...` would match line 46's `readonly` style.
5. **Teaching Quality**: One of the strongest, cleanest lessons in Batch 5! Explains the underlying math (`position ÷ itemSize`), includes a crisp flow diagram, a practical "When to use it" table (including the Ctrl+F limitation!), and covers all 4 classic CDK virtual scrolling traps. Only weakness is passive `## Try it`.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 9 | Completeness: 9 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 18.2 `drag-and-drop` — "Drag and drop"
1. **Lesson Overview**: `slug: drag-and-drop` | Title: "Drag and drop" | `kind: task` | Goal: Build a sortable list and two connected lists with CDK drag-and-drop, updating signals immutably on drop | Main concepts: `cdkDropList`, `cdkDrag`, `cdkDropListDropped`, `moveItemInArray`, `transferArrayItem`, `cdkDropListConnectedTo`, `cdkDropListData`, drag CSS classes | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 113–119 (BUG — `.cdk-drag-preview` CANNOT be styled in component CSS by default!)**:
     *"While dragging, the CDK adds CSS classes you can style in the component: `.cdk-drag-preview`..."*
     By default, `@angular/cdk/drag-drop` appends `.cdk-drag-preview` directly to `document.body` (outside the component host) to avoid `overflow: hidden` clipping. Because Angular components use `ViewEncapsulation.Emulated` by default, **styling `.cdk-drag-preview` in the component's CSS file has NO effect!** **Correction:** Explain that `.cdk-drag-preview` renders in `document.body` by default, so put `.cdk-drag-preview` rules in global `styles.css` (or set `cdkDragPreviewContainer="parent"` on the drag item/list).
   - **Line 95 (Missing import)**: Uses `transferArrayItem` without noting it must be imported from `@angular/cdk/drag-drop` (line 27 only imported `moveItemInArray`).
   - **Lines 26–48**: File header `// src/app/barista/queue.ts` has the CDK import but omits `Component`, `signal` from `@angular/core`.
   - **Lines 34, 74, 78 (Duplicate track key risk)**: `@for (drink of queue(); track drink)` tracks by string value. In a real café queue, two `'Latte'` orders produce duplicate track keys (`NG0955` warning) and corrupt drag-and-drop DOM reconciliation. **Correction:** Either use objects with unique `id`s or note that tracking by string assumes unique values.
   - **Line 108 (Order mismatch)**: Starting from `['Latte', 'Mocha', 'Espresso']` (line 41), dragging `Mocha` to Ready leaves `["Latte", "Espresso"]`, not `["Espresso", "Latte"]`.
   - *(CRITICAL CHECK PASSED: Lesson does **NOT** falsely claim CDK drag-and-drop gives built-in keyboard drag-and-drop for free.)*
3. **Content Completeness**:
   - **Important missing accessibility caveat**: CDK drag-and-drop handles mouse and touch only — it does **not** include built-in keyboard drag-and-drop! Add a note/callout advising learners to provide keyboard-accessible buttons (e.g., Move up / Move down / Mark ready) alongside drag-and-drop.
   - Missing `cdkDropListGroup` (simplifies connecting 3+ Kanban columns without repeating `[cdkDropListConnectedTo]`) and `cdkDragHandle`.
4. **Clarity & Writing**:
   - Lines 55, 108: Two *"in a test, ..."* phrases (and the `["Espresso", "Latte"]` ordering confusion on line 108).
   - Clear drop-event table and good immutability emphasis.
5. **Teaching Quality**: Strong immutable signal update pattern (`[...this.queue()]` → `moveItemInArray` → `.set()`) and good myth-busting callout about items snapping back if state isn't updated. Fixing the `.cdk-drag-preview` encapsulation trap and adding the keyboard accessibility note will save learners hours of real-world debugging.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 7 | Clarity: 8 | Writing: 8 | Teaching: 8

---

## Chapter 19 — Server-Side Rendering (`ssr`)

### 19.1 `rendering-modes` — "Rendering modes: CSR, SSR and prerendering"
1. **Lesson Overview**: `slug: rendering-modes` | Title: "Rendering modes: CSR, SSR and prerendering" | `kind: concept` | Goal: Explain CSR, SSR, and SSG/prerendering; configure per-route `ServerRoute`s; build and deploy an SSR app | Main concepts: `RenderMode.Client`/`Server`/`Prerender`, `ServerRoute`, `getPrerenderParams`, `dist/*/browser` vs `server/server.mjs`, `security.allowedHosts` / `NG_ALLOWED_HOSTS` | Level: Advanced.
2. **Technical Accuracy**:
   - **Line 76 (Observable vs Promise mismatch with earlier chapters)**:
     `const ids = await inject(DrinkApi).allIds();`
     Calling `inject()` inside `getPrerenderParams` is valid (it runs in an injection context before `await`). However, throughout Chapters 14–16, API services (`DrinkApi`, `OrdersApi`) return RxJS `Observable`s (`HttpClient`), not `Promise`s! If a learner tries `await inject(DrinkApi).allIds()` with an `Observable`, `await` resolves immediately to the `Observable` object instead of an array! **Correction:** Use `await firstValueFrom(inject(DrinkApi).allIds())` (with a note importing `firstValueFrom` from `'rxjs'`) OR explicitly comment `// returns Promise<string[]>`.
   - *(Verified accurate for Angular 22: `RenderMode`, `ServerRoute` from `@angular/ssr`; `security.allowedHosts` and `NG_ALLOWED_HOSTS` SSRF protection; `node dist/cafe/server/server.mjs`.)*
3. **Content Completeness**:
   - Does not mention `provideServerRendering(withRoutes(serverRoutes))` in `app.config.server.ts` (so learners see how `serverRoutes` is actually registered).
   - Missing `fallback` (`PrerenderFallback.Server` / `Client` / `None`) on parameterized prerendered routes — crucial when a user visits `/drink/999` not returned by `getPrerenderParams()`.
   - Mention SEO / First Contentful Paint alongside link preview bots in "Why you need it".
4. **Clarity & Writing**:
   - Lines 38, 93, 99: Three *"In a test..."* phrases.
   - Very clear 3-mode comparison table and `browser/` vs `server/` deployment table.
5. **Teaching Quality**: Strong conceptual clarity separating server routes (how to render) from app routes (what to render). Including the `allowedHosts` SSRF error is genuinely valuable real-world Angular 22 guidance.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 9

---

### 19.2 `hydration` — "Hydration"
1. **Lesson Overview**: `slug: hydration` | Title: "Hydration" | `kind: concept` | Goal: Explain hydration & event replay, fix `NG0500` mismatches, understand the HTTP transfer cache and incremental hydration | Main concepts: `provideClientHydration()` Angular 22 defaults (transfer cache, incremental hydration, event replay), `NG0500`, `ngSkipHydration`, HTTP transfer cache (`GET`/`HEAD`/`QUERY`, auth exclusions, `withHttpTransferCacheOptions`/`withNoHttpTransferCache`), `@defer (hydrate on ...)` | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 74–77 (Misleading / harmful hydration claim!)**:
     > **You might think:** any difference between server and browser output is a mismatch.
     > **Actually:** in a test, an `@if` that chose a different branch in the browser hydrated without an error. Mismatches come from the DOM structure not matching the template, not from values.
     
     **Problem:** While a simple `@if` branch change may silently destroy the dehydrated view and recreate the client branch without throwing `NG0500` (because the comment anchor matched), teaching learners that diverging `@if` branches between server and browser are fine is **bad practice**: it defeats hydration (destructive DOM teardown + visible flicker), official `angular.dev` hydration docs explicitly warn against diverging `@if` branches (e.g., `@if (isBrowser)`), and more complex divergences trigger `NG0500`/`NG0501`. **Correction:** Clarify that *post-hydration value updates* (e.g., text bindings updated in `afterNextRender`) are safe, whereas diverging `@if` branches at hydration time force Angular to throw away and rebuild the server DOM (causing flicker) and should be avoided.
   - **Lines 54–60 (`<table>` without `<tbody>` called "invalid HTML")**: Minor HTML5 precision issue — omitting `<tbody>` in `<table><tr>` is actually *valid* HTML5 (the parser inserts an *implicit* `<tbody>` element, unlike `<div>` inside `<p>` which is genuinely invalid HTML). **Correction:** Say *"HTML that the browser repairs or implicitly wraps (such as adding `<tbody>` inside `<table>`, or moving `<div>` out of `<p>`)"*.
   - **Line 32**: Missing import attribution — `provideClientHydration`, `withHttpTransferCacheOptions`, and `withNoHttpTransferCache` come from `@angular/platform-browser`.
   - *(Verified accurate for Angular 22: bare `provideClientHydration()` enables HTTP transfer cache, incremental hydration, and event replay by default; HTTP transfer cache supports `GET`, `HEAD`, and RFC 10008 `QUERY`.)*
3. **Content Completeness**:
   - Missing 1-sentence bridge for Angular 18–21 codebases: older apps explicitly passed `withEventReplay()` and `withIncrementalHydration()` (and Angular 22 adds `withNoIncrementalHydration()` to opt out).
   - Missing per-request cache opt-out: `this.http.get(url, { transferCache: false })` — simpler than a global `filter` for one private endpoint.
   - Missing `@defer (hydrate never)` (for static SSR content that never needs client JS) and noting that incremental hydration triggers need a single root element / can be paired with regular triggers (`@defer (on viewport; hydrate on interaction)`).
4. **Clarity & Writing**:
   - **Line 96**: Mentions `QUERY` without explaining it — most developers have never heard of the RFC 10008 HTTP `QUERY` method! Add a brief parenthetical: *"`GET`, `HEAD`, and `QUERY` (safe read requests with a body)"*.
   - Lines 43, 51, 76, 93: Four *"In a test, ..."* phrases.
5. **Teaching Quality**: Clear HTTP transfer cache sequence diagram, concrete `NG0500` error quote, and good security explanation for auth/cookie header exclusions. Fixing the `@if` callout is essential so learners don't build flickering SSR apps.
6. **Verdict & Scores**: **NEEDS REVISION** — Accuracy: 7 | Completeness: 8 | Clarity: 8 | Writing: 8 | Teaching: 8

---

### 19.3 `browser-only-code` — "Browser-only code"
1. **Lesson Overview**: `slug: browser-only-code` | Title: "Browser-only code" | `kind: task` | Goal: Identify SSR crashes from browser globals, defer browser-only code to `afterNextRender`, and use platform checks and `DOCUMENT` | Main concepts: Server vs browser execution table, `afterNextRender()` & `afterEveryRender()`, `isPlatformBrowser(inject(PLATFORM_ID))`, `inject(DOCUMENT)` (`@angular/core`), dynamic `import()` for browser-only libraries | Level: Advanced.
2. **Technical Accuracy**:
   - **Lines 98–101 (Undefined `this.host` + async destroy race)**:
     ```typescript
     afterNextRender(async () => {
       const { drawMap } = await import('./map-library');
       drawMap(this.host.nativeElement);
     });
     ```
     1. Uses `this.host.nativeElement` without showing `private readonly host = inject(ElementRef);` (or explaining what `this.host` is).
     2. Because the callback is `async`, if the component is destroyed before `import('./map-library')` resolves, `drawMap()` runs on a detached/destroyed element. **Correction:** Show `private readonly host = inject(ElementRef)` and briefly note guarding against component destruction (e.g., via `DestroyRef`) after `await`.
   - **Lines 74–81**: `@Service()` used without noting its `@angular/core` import.
   - *(Verified accurate for Angular 22: `effect()` runs on server too; `afterNextRender`/`afterEveryRender` are browser-only; `DOCUMENT` moved to `@angular/core` in v20; `isPlatformBrowser` in `@angular/common`, `PLATFORM_ID` in `@angular/core`.)*
3. **Content Completeness**:
   - **Missing `afterRenderEffect()`** — Angular's browser-only reactive counterpart to `effect()`! Line 113–114 says *"An effect writes to `localStorage` and crashes the server... Guard it with `isPlatformBrowser`, or set the value from `afterNextRender`."* For reactive syncing to `localStorage` or DOM libraries, `afterRenderEffect()` is the exact modern Angular API! Add it to the table (line 64) and line 114.
   - **Missing injection-context explanation**: `afterNextRender()` must be called in an injection context (like the constructor) or passed `{ injector }`. Line 97 hints `(inside the constructor)` and quiz `ssr-08` tests this, yet the lesson never states the rule!
   - Briefly mention `isPlatformServer()` as the companion to `isPlatformBrowser()`.
4. **Clarity & Writing**:
   - Lines 30, 57: Two *"In a test, ..."* phrases.
   - Otherwise crisp, direct, and easy to follow.
5. **Teaching Quality**: Great "The crash" → "Try it" → "Platform checks" → "Libraries" structure, excellent Server vs Browser lifecycle table, and helpful practical advice on cookies vs safe defaults for preventing theme flash. `## Try it` is passive rather than interactive.
6. **Verdict & Scores**: **PASS WITH IMPROVEMENTS** — Accuracy: 8 | Completeness: 8 | Clarity: 9 | Writing: 9 | Teaching: 8

---

## Quiz Review (Chapters 16–19 — All 39 Questions)

### CRITICAL SYSTEMIC ISSUE — 100% Answer-Position Bias (`"answer": "a"`)
- **Affected questions (32 of 32 single-choice + 1 multiple-choice):**
  `state-02`, `state-03`, `state-04`, `state-05`, `state-06`, `state-07`, `state-08`, `state-10`, `state-11`, `cd-02`, `cd-04`, `cd-05`, `cd-06`, `cd-07`, `cd-09`, `cd-10`, `cd-11`, `cdk-01`, `cdk-02`, `cdk-03`, `cdk-04`, `cdk-06`, `cdk-07`, `cdk-08`, `ssr-02`, `ssr-03`, `ssr-04`, `ssr-05`, `ssr-06`, `ssr-07`, `ssr-08`, `ssr-09` (all `"answer": "a"`), plus `cd-01` (`["a", "b", "c"]`).
- **Verified in `course-shell`**: Checked `quiz.service.ts`, `quiz-play.ts`, and `quiz-question.ts` — the app shuffles **question order**, `ordering` items, and `match-pair` right-hand options, **but does NOT shuffle `single-choice` or `multiple-choice` options!** A learner can press `1` + `Enter` on every single-choice question in Chapters 16–19 and score **100%** without reading!
- **Fix:** Either randomize option positions across `a`/`b`/`c`/`d` in `quiz/questions.json` OR shuffle `options` in `QuizPlay`/`QuizQuestion` (preferably both!).

### Per-Question Content / Technical Flags (beyond the `"a"` bias)
- **`state-06`** (*minor wording*): Prompt says *"What happens when only `name` changes?"* — technically the `this.session.name` signal changes, not the local `const name`. **Fix:** *"What happens when only `this.session.name` changes?"*
- **`cd-03`** (*minor technical nuance*): Pair `` `detectChanges()` `` → *"Checks this component and its children right now."* **Fix:** *"Checks this component and its dirty/Eager children right now"* (or keep simple if matching lesson text).
- **`cd-05`** (*minor nuance*): Answer `a` (`zone.js` not in `package.json` or polyfills) is accurate for new Angular 21/22 apps, though migrated apps also depend on `app.config.ts` not calling `provideZoneChangeDetection()`. Explanation could mention `app.config.ts` too.
- **`cd-06`** (*minor inaccuracy in explanation*): Explanation says *"`on interaction` fires when the user clicks or types in the placeholder."* **Fix:** *"...clicks or presses a key (`keydown`) on the placeholder."*
- **`ssr-05`** (*minor HTML5 wording inaccuracy*): Answer `a` says *"Invalid HTML: a table without `<tbody>` is repaired by the browser."* Omitting `<tbody>` is valid HTML5 with an **implicit** element inserted by the browser parser. **Fix:** *"Browser-inserted HTML: a table without `<tbody>` gets one added automatically by the browser."*
- **`ssr-06`** (*minor clarity*): Explanation mentions `QUERY` (`GET, HEAD and QUERY`) without glossing it, mirroring the lesson.
- **`ssr-08`** (*minor distractor polish*): Option `d` (*"In the constructor, before `super()`"*) is slightly odd since Angular components rarely inherit from a base class; a more plausible distractor (e.g., *"Inside `ngAfterViewInit`"*, which still runs on the server!) would test real SSR understanding better.

### Summary Count (39 Questions)
- **Content/technical accuracy:** **32 passed cleanly**, **7 flagged with minor wording/nuance/distractor improvements** (`state-06`, `cd-03`, `cd-05`, `cd-06`, `ssr-05`, `ssr-06`, `ssr-08`).
- **Answer-position randomization:** **33 of 39 questions affected** (all 32 single-choice = `"a"`, plus `cd-01` = `["a","b","c"]`) — **CRITICAL** because `course-shell` does not shuffle choice options!

---

## Batch 5 Cross-Lesson Observations
1. **Impressive Angular 22.3 freshness**: Unlike outdated tutorials, Batch 5 accurately reflects Angular 22 (`OnPush` default, `Eager` replacing `Default`, `@Service()`, `withAutoCleanupInjectors()`, zoneless default, `provideClientHydration()` defaulting to incremental hydration + event replay + `GET`/`HEAD`/`QUERY` transfer cache, `DOCUMENT` from `@angular/core`, `NG0751` with HMR, `security.allowedHosts`/`NG_ALLOWED_HOSTS`).
2. **Highest-priority technical fixes across Batch 5**:
   - `deferrable-views.md` (lines 84–88): `@defer (on interaction; prefetch on idle)` without `@placeholder` does not compile.
   - `rendering-performance.md` (line 74 & lines 114–118): `{{ orders() | sortByDate }}` interpolates an array (`[object Object]`), Web Worker leaks threads (`terminate()` never called), `fill` missing parent `position: relative` requirement, and `'orders'` vs `'hello'` mismatch.
   - `drag-and-drop.md` (lines 113–119): `.cdk-drag-preview` cannot be styled in component CSS by default (appended to `document.body`), missing `transferArrayItem` import, and missing keyboard-accessibility caveat.
   - `hydration.md` (lines 74–77): Misleading claim that diverging server/browser `@if` branches hydrate cleanly without issue.
   - `advanced-signals.md` (lines 46–47 & 63–67): Unsafe `previous?.value.id` crashes on empty array, and contradictory TypeScript inference note.
   - `zoneless.md` (line 87): Migration step 4 omits removing `provideZoneChangeDetection()` from `app.config.ts` (causes `NG0908` crash).
   - `quiz/questions.json`: 100% of single-choice answers are `"a"` and `course-shell` does not shuffle choice options!
3. **Recurring style/pedagogy patterns**:
   - **"In a test, ..." voice**: Appears 30+ times across all 14 lessons. Reads like internal QA verification logs rather than learner-facing teaching prose; rewrite as direct cause-and-effect explanations or learner checkpoints.
   - **Passive `## Try it` sections**: All 7 `kind: task` lessons (`16.3`, `16.4`, `17.3`, `17.4`, `18.1`, `18.2`, `19.3`) present code + *"Result: in a test..."* instead of giving the learner a short hands-on prompt or concrete check to run in their own project.
   - **Inconsistent imports in full-file snippets**: Several code blocks labeled with full file paths (e.g., `// src/app/.../file.ts` without `(inside the class)`) omit `@angular/core`, `rxjs`, or `@ngrx/effects` imports — especially noticeable in `ngrx-signal-store.md` (unused `inject` + missing `pipe`) and `ngrx-store.md` (never mentions `@ngrx/effects` imports).

---

# Batch 6 Audit Report — Track 3: Professional Angular (Chapters 20–22)

**Scope audited:** All 13 lessons across Chapters 20 (`testing`), 21 (`architecture`), and 22 (`typescript-advanced`), plus all 32 quiz questions (`testing-01` through `tsadv-09`, lines 4830–5672 of `angular-pilot/quiz/questions.json`), verified against Angular 22 (v22.3) official baseline and `course-shell/scripts/validate-course.mjs` constraints.

*(All 13 lessons pass structural validation rules: required `## Why you need it` / `## Try it` / `## Recap` headings, ≤25 lines per code block, 3–6 Recap bullets, 1–5 Common mistakes bullets, valid diagram syntax, and valid roadmap cross-references verified against `content/topics.json`.)*

---

## Chapter 20: Testing

### 1. `testing-strategy.md` (20.1)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `testing-strategy` | `"Testing strategy"` | `concept`
   - **Goal:** Choose the right kind of test for a piece of code, and plan a balanced set of tests for a feature.
   - **Main concepts:** Test pyramid (unit, component, integration, E2E), testing observable behaviour vs implementation details, code coverage misconceptions, planning a balanced test suite for a feature.
   - **Learner level:** Advanced (Track 3: Professional Angular).
2. **Technical Accuracy**
   - No hard factual errors found.
   - **Minor precision nuance (Line 43):** Describes component tests as running `"in a simulated DOM"`. While `jsdom`/`happy-dom` is the default in Angular CLI's `@angular/build:unit-test` with Vitest, Vitest also supports real browser mode (`@vitest/browser`). Phrase as `"in a simulated DOM (by default)"`.
   - **Minor ecosystem note (Lines 45, 48):** Names Cypress as the E2E tool (`Tool here: Cypress`). Accurate for this course, though worth noting Playwright is an equally mainstream Angular-supported E2E option (`ng e2e` schematics exist for both).
3. **Content Completeness**
   - **Pure unit tests without `TestBed`:** Line 42 lists Vitest for `"one function, pipe, or service"`, which is accurate, but the lesson never highlights *when* you can skip `TestBed` (pure functions, pure pipes, plain classes) vs when you need `TestBed` (DI / `inject()` / templates).
   - **CI execution strategy:** For Track 3 (*Professional Angular*), briefly noting how the pyramid maps to CI cadence (unit/component/integration on every push/PR; E2E on PR merge or staging) would ground the cost trade-off practically.
   - **Playwright mention:** Briefly noting Playwright alongside Cypress prevents learners from assuming Cypress is Angular's only E2E runner.
4. **Clarity & Writing**
   - **Line 19–20 vs Line 85:** Line 19–20 describes flaky tests (`"fail now and then for no clear reason"`) and Line 85 uses the word `"flaky"` without defining it until Lesson 20.5. Introduce the term **flaky** right on line 19.
   - **Lines 30–38 vs 40–45:** The `tree` diagram merges component + integration into one middle tier while the table splits them into two rows. Add a 1-sentence bridge (*"The middle tier splits into component tests and integration tests."*).
   - **Line 24:** Callout `> **Test:** code that runs your code with known inputs...` feels slightly introductory for Track 3, though harmless.
5. **Teaching Quality**
   - Strong opening contrast (E2E-only vs unit-only developer), crisp `tree` diagram, effective coverage myth-buster (`You might think / Actually`), and a concrete 4-layer café cart test plan.
   - **Recommendations:** Add 1–2 sentences distinguishing `TestBed`-free unit tests from `TestBed` tests, mention Playwright as an alternative E2E tool, and tie pyramid tiers to CI speed/cadence.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS`
   - **Scores:** Accuracy `9` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `9`

---

### 2. `unit-tests.md` (20.2)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `unit-tests` | `"Unit tests with Vitest and TestBed"` | `task`
   - **Goal:** Write component tests for a drink card, mock a service with `vi.fn`, and fix the most common reasons unit tests fail.
   - **Main concepts:** `TestBed.createComponent`, `ComponentFixture`, `setInput`, `await fixture.whenStable()`, DOM click & `output()` subscription, mocking services with `useValue` + `vi.fn()`, TestBed isolation per test, `NG0950` for required inputs.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Line 48 (Vitest globals overstatement):** States `"Vitest provides both, with no import."`
     - *Problem:* Angular CLI's `@angular/build:unit-test` builder enables `globals: true` (and `tsconfig.spec.json` includes `"vitest/globals"`) in newly scaffolded Angular 21+/22 apps, **but Vitest itself defaults to `globals: false`**. Developers using a custom `vitest.config.ts` without `globals: true` will hit `ReferenceError: describe is not defined` or TS `Cannot find name 'vi'`.
     - *Fix:* Change to `"Angular CLI configures Vitest with globals enabled, so describe, it, expect, and vi work without imports (in custom Vitest configs without globals: true, import them from 'vitest')."`
   - **Lines 90–103 (Missing `of` / `DrinkApi` / `Menu` imports):** `menu.spec.ts` uses `of(...)` on line 93 without mentioning `import { of } from 'rxjs'` (or showing imports for `TestBed`, `Menu`, `DrinkApi`). Add `"Import of from 'rxjs'."` in callout ① (matching the course style in Lesson 15.4).
   - **Lines 42–43 & 101 (Whitespace & null fragility on `textContent`):** `expect(h3.textContent).toBe('Latte')` and `querySelector('.count').textContent` fail if the template spans multiple lines (due to surrounding whitespace/newlines) and throw `TypeError` instead of a clean assertion failure if `querySelector` returns `null`.
     - *Fix:* Use `h3?.textContent?.trim()` (or note `.trim()`).
   - **Lines 74–76 vs Lines 127–128 (Missing `whenStable()` nuance after `click()`):** Line 74 calls `.click()` and asserts `expect(added).toEqual([latte])` *without* `whenStable()` (accurate because `OutputEmitterRef.emit()` is synchronous), yet line 127–128 says `"Add await fixture.whenStable() after each change"`. Clarify that outputs fire synchronously on `click()`, whereas DOM changes triggered by `click()` require `await fixture.whenStable()` before reading the DOM.
   - *(Verified clean: zero Jasmine/Jest leakage; `vi.fn()`, `toBe`, `toEqual`, `toHaveBeenCalledTimes`, `setInput`, `whenStable()`, and `NG0950` are all Angular 22 + Vitest accurate.)*
3. **Content Completeness**
   - **No pure unit test or service test!** Despite the title *"Unit tests with Vitest and TestBed"*, all three tests are component tests. Missing:
     1. A pure unit test with zero `TestBed` (e.g., testing `SizeLabelPipe` or a utility function).
     2. Testing a service via `TestBed.inject(CartStore)` (including signals/computed and `TestBed.tick()` for `effect()`).
   - **Missing `beforeEach` introduction:** Lesson 20.4 (`http-testing.md` line 30) immediately uses `beforeEach(...)` without 20.2 ever introducing it!
   - **Missing `vi.spyOn()`:** Mocking a whole service with `useValue` + `vi.fn()` is covered, but spying on one method of a real service with `vi.spyOn(service, 'method')` is absent.
   - **Missing `whenStable()` vs `detectChanges()` note:** Learners coming from older Angular will see `fixture.detectChanges()` everywhere online; a 2-sentence explanation of why zoneless Angular 22 prefers `await fixture.whenStable()` (async scheduling, reflects real rendering) is very helpful.
4. **Clarity & Writing**
   - **Lines 113–119:** Past-tense "lab report" style (`"the <h3> was still empty"`, `"still showed $4"`, `"failed with NG0950"`) reads slightly detached compared to present-tense instructional prose (`"Without await fixture.whenStable(), the <h3> is still empty..."`).
   - **Line 101:** `'1 drinks'` (awkward singular/plural agreement, though minor if matching an earlier template).
5. **Teaching Quality**
   - Clear progression (render -> click/output -> service fake -> failure modes) and solid `TestBed` isolation myth-buster.
   - **Recommendations:** Add a concise pure-unit/service test snippet (e.g., `TestBed.inject(CartStore)`), introduce `beforeEach` here before 20.4 relies on it, clarify Vitest globals vs imports, and use `?.textContent?.trim()`.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8` | Completeness `6.5` | Clarity `8.5` | Writing `8.5` | Teaching `8`

---

### 3. `component-harnesses.md` (20.3)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `component-harnesses` | `"Component harnesses"` | `task`
   - **Goal:** Write a harness for the drink card, use it in a test, and load several harnesses from a page.
   - **Main concepts:** `ComponentHarness`, `static hostSelector`, `locatorFor` / `locatorForOptional` / `locatorForAll`, `TestbedHarnessEnvironment.harnessForFixture` & `.loader`, `getHarness` / `getAllHarnesses`, automatic change-detection stabilization.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Line 95 (Inaccurate `locatorFor` semantics):** Table says `| locatorFor('css') | exactly one element; fails if none |`.
     - *Problem:* `locatorFor('css')` does **not** enforce "exactly one element". If multiple elements match, it silently returns the **first** match (it only rejects if **zero** elements match). Saying "exactly one" misleads learners into thinking it behaves like `HttpTestingController.expectOne`.
     - *Fix:* Change to `the first matching element; fails if none` (and line 96 to `the first matching element, or null if none`).
   - **Lines 57–65 (Missing imports):** Shows `@angular/cdk/testing/testbed` (accurate subpath!), omits `TestBed`, `DrinkCard`, `DrinkCardHarness` imports (minor continuation omission; at least include `import { DrinkCardHarness } from './drink-card-harness';`).
   - *(Verified accurate: `TestbedHarnessEnvironment` subpath, `harnessForFixture`, `loader`, automatic stability waiting, CDK prereq in lesson 18.1.)*
3. **Content Completeness**
   - **Missing `HarnessPredicate` / `.with({ ... })` filtering:** Line 81–82 uses fragile index access (`cards[1]`). A huge feature of harnesses (especially `MatButtonHarness.with({ text: 'Add' })` or custom `static with(...)` predicates) is querying by semantic label/state instead of DOM index.
   - **Missing Material harness usage example:** Line 26–27 introduces `MatButtonHarness`, yet never shows a 2-line example of loading one.
   - **Missing explanation of *why* harness methods are `async`:** Mentioning that the async API makes harnesses environment-agnostic (reusable in both `TestbedHarnessEnvironment` and browser E2E environments) clarifies the design intent.
4. **Clarity & Writing**
   - Strong "remote control" analogy and crisp markup-change motivation (`<h3>` -> `<h2>`).
   - **Line 90:** Same past-tense lab-report style (`"in a test, the menu page rendered two cards..."`).
5. **Teaching Quality**
   - Clean, idiomatic `DrinkCardHarness` implementation and very clear `harnessForFixture` vs `loader` distinction.
   - **Recommendations:** Fix line 95 (`first matching element`), briefly explain *why* harness methods are async, and show one filtering example (`MatButtonHarness.with({ text: 'Add' })` or `HarnessPredicate`) to avoid brittle `cards[1]` indexing.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8` | Completeness `7.5` | Clarity `9` | Writing `8.5` | Teaching `8.5`

---

### 4. `http-testing.md` (20.4)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `http-testing` | `"HTTP testing"` | `task`
   - **Goal:** Answer a component's request with test data, test an error response, and make sure no request was left unanswered.
   - **Main concepts:** `provideHttpClient()`, `provideHttpClientTesting()`, `HttpTestingController`, `expectOne`, `expectNone`, `match`, `flush` (success & error statuses), `verify()`.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Lines 36–41 (CRITICAL timing caveat for `createComponent` before `expectOne` in Angular 22):**
     ```ts
     const fixture = TestBed.createComponent(Menu);
     const req = http.expectOne('/api/drinks');
     ```
     - *Problem:* This ONLY works if `Menu` triggers the HTTP request synchronously in its constructor/field initializer. If `Menu` starts the request in `ngOnInit()`, an `effect()`, `httpResource()` (taught in Lesson 14.5!), or a template `async` pipe, `TestBed.createComponent(Menu)` has **not** run change detection or effects yet — `http.expectOne('/api/drinks')` will immediately fail with `"found none"`.
     - *Fix:* Explicitly state that this assumes `Menu` fires the request during construction, and add: *"If your component loads data in `ngOnInit()`, a template `async` pipe, or `httpResource()`, trigger a render/effect flush with `fixture.detectChanges()` (or `TestBed.tick()` for `httpResource`) before calling `http.expectOne(...)`."*
   - **Lines 79–90 (Subtle `r.url` vs `r.params` mismatch trap!):**
     Line 79 says `"the code requested /api/drinks?q=lat"`, and line 88 matches with:
     ```ts
     const req = http.expectOne((r) => r.url === '/api/drinks' && r.params.get('q') === 'lat');
     ```
     - *Problem:* In Angular's `HttpRequest`, `r.params.get('q')` is ONLY `'lat'` when the caller passed `{ params: ... }` (e.g., `HttpParams` or `{ params: { q: 'lat' } }`). If the code instead called `http.get('/api/drinks?q=lat')`, `r.url` is `'/api/drinks?q=lat'` and `r.params.get('q')` is **`null`** — so line 88 will **fail**!
     - *Fix:* Clarify that `r.params.get('q')` matches parameters passed via `{ params }` (and if the query string was appended directly to the URL string, check `r.urlWithParams` or `r.url`).
   - **Lines 30–34 & 68 (Undeclared symbols & prerequisite order):**
     - Line 30 uses `beforeEach` (never introduced in Lesson 20.2).
     - Lines 27–34 omit `TestBed` and `Menu` imports.
     - Line 68 uses `http.expectOne(...)` assuming `http` is in outer scope, whereas line 37 declared `const http` inside `it`.
   - **Lines 32 & 50 (Apparent tension with Lesson 14.1):** Lesson 14.1 taught that Angular 22 provides `HttpClient` automatically without `provideHttpClient()`. Here `provideHttpClient()` is included before `provideHttpClientTesting()` (which IS still the documented `TestBed` pattern, and ordering matters). Add a 1-sentence bridge explaining why `provideHttpClient()` is still paired before `provideHttpClientTesting()` in `TestBed` (and that interceptors are registered via `provideHttpClient(withInterceptors([...]))`).
3. **Content Completeness**
   - **Missing `req.request.body` and `req.request.headers` assertions:** Essential for testing `POST`/`PUT` payloads and auth headers/interceptors.
   - **Missing network errors (`req.error(new ProgressEvent('error'))`):** `flush(..., { status: 500 })` tests HTTP error responses, while `req.error(new ProgressEvent('error'))` tests network/CORS failures.
   - **Missing `afterEach(() => http.verify())` in main example:** Line 100 mentions `afterEach`, which is safer than putting `http.verify()` only at the end of an `it` block (where an earlier failed assertion skips it).
   - **Missing `httpResource` / interceptor testing note:** Both were taught in Chapter 14; a brief note showing how `HttpTestingController` tests them too completes the loop.
4. **Clarity & Writing**
   - Clear narrative and realistic error outputs.
   - **Line 45:** Same `.textContent` without `?.trim()`.
5. **Teaching Quality**
   - Good progression (GET + flush + verify -> error status -> predicate matching).
   - **Recommendations:** Add the `ngOnInit`/`httpResource` `TestBed.tick()`/`detectChanges()` timing note (most urgent), clarify `{ params }` vs inline query string for `r.params`, move `http.verify()` to `afterEach`, and add a short snippet checking `req.request.body` / `req.error(...)`.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `NEEDS REVISION`
   - **Scores:** Accuracy `7` | Completeness `7` | Clarity `8.5` | Writing `8.5` | Teaching `8`

---

### 5. `e2e-tests.md` (20.5)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `e2e-tests` | `"End-to-end tests with Cypress"` | `task`
   - **Goal:** Write a Cypress test that orders a drink, stub the API with a fixture, share steps with a custom command, and avoid flaky tests.
   - **Main concepts:** Cypress setup (`cypress.config.ts`, `baseUrl`, `open`/`run`), `cy.visit`/`cy.get`/`should`, `data-cy` selectors, automatic retryability (`defaultCommandTimeout`), `cy.intercept` + fixtures + `cy.wait('@alias')`, custom commands + TypeScript typing, `cy.session`, flaky test prevention.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Lines 103–116 (BROKEN TypeScript — `TS2669` compile error!):**
     ```ts
     // cypress/support/commands.ts
     Cypress.Commands.add('addDrink', ...);
     declare global {
       namespace Cypress { ... }
     }
     ```
     - *Problem:* Without an `import` or `export` statement, TypeScript treats `commands.ts` as a script file rather than an external module, failing with **`TS2669: Augmentations for the global scope can only be directly nested in external modules or ambient module declarations`**.
     - *Fix:* Add `export {};` at the top or bottom of `cypress/support/commands.ts`.
   - **Lines 124–133 (BROKEN `cy.session` usage — missing `cy.visit()` after `cy.session`!):**
     ```ts
     cy.session('customer', () => {
       cy.visit('/sign-in');
       ...
       cy.url().should('include', '/account');
     });
     ```
     - *Problem:* In Cypress 12+, **`cy.session()` always resets the browser page to `about:blank`** after setup or restore! If a learner writes assertions immediately after this snippet, the test runs against `about:blank` and times out after 4000ms.
     - *Fix:* Add `cy.visit('/account');` right after `cy.session(...)` and explicitly explain that `cy.session()` restores storage/cookies but clears the page to `about:blank`, so every test must `cy.visit()` its target URL afterward.
   - **Line 106 (Selector inconsistency):** Uses `cy.contains('app-drink-card', name)` (an HTML tag selector) right after teaching `data-cy` selectors (lines 67–70). Prefer `[data-cy=drink-card]` for consistency.
3. **Content Completeness**
   - **Missing `beforeEach` pattern for `cy.session`:** `cy.session` is normally placed in `beforeEach` (or a custom `cy.login()` command) so every test in the `describe` block reuses the session cleanly, often paired with a `validate` option.
   - **Missing CI server startup note:** `npx cypress run` (line 63) fails in CI unless `ng serve` is started first and waited on (e.g., `start-server-and-test` or `ng e2e` via schematic).
   - **Missing Playwright acknowledgement:** In the Angular 22 ecosystem, Playwright is widely adopted alongside Cypress. A brief 1–2 sentence note stating that Playwright follows the exact same E2E principles (stable locators, auto-waiting, network interception, auth state reuse) makes the chapter much more future-proof.
4. **Clarity & Writing**
   - Very clear structure, strong anti-flaky table, and effective `cy.wait(2000)` myth-buster.
   - **Line 43:** `should('have.length.greaterThan', 2)` assumes the learner remembers the café API has >2 drinks; fine, though quoting attribute values (`[data-cy="drink-name"]`) is safer CSS hygiene.
5. **Teaching Quality**
   - Practical end-to-end flow covering the real topics that matter (selectors, retryability, stubbing, custom commands, session caching, flakiness).
   - **Recommendations:** Fix `export {};` in `commands.ts`, add `cy.visit('/account')` + `about:blank` explanation after `cy.session()`, show `cy.session` in `beforeEach`, and briefly mention CI dev-server orchestration and Playwright.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `NEEDS REVISION`
   - **Scores:** Accuracy `6.5` | Completeness `7.5` | Clarity `9` | Writing `9` | Teaching `8.5`

---

## Chapter 21: Application Architecture

### 6. `feature-folders.md` (21.1)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `feature-folders` | `"Feature-based structure"` | `concept`
   - **Goal:** Explain why feature folders scale better than type folders, and sort a growing app into features, `shared`, and `core`.
   - **Main concepts:** Feature-based vs type-based folder layouts, Angular style guide alignment, `features` / `shared` / `core` separation, keeping small features flat and splitting by sub-feature, Angular 20+/22 CLI file naming, incremental migration plan.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Line 68 (Angular 22 file-naming inconsistency):** Table lists `shared/price.pipe.ts` (dot-separated legacy Angular <20 convention), which directly contradicts:
     1. Angular 20+/22 CLI naming (`ng generate pipe price` creates `price-pipe.ts`),
     2. Lesson 9.2 of this very course (`custom-pipes.md` line 24: `src/app/size-label-pipe.ts`), and
     3. Line 86 of this same lesson (`"Name files after what they are, as the CLI does: cart-panel.ts"`).
     - *Fix:* Change `shared/price.pipe.ts` to `shared/price-pipe.ts`.
   - *(Verified accurate: Angular style guide alignment on lines 49–50, cross-refs to lessons 7.5 and 12.3.)*
3. **Content Completeness**
   - **Where do shared domain models go?** In the "By type" tree (lines 39–40), `models/drink.ts` is shown — and then completely **disappears** from the "By feature" tree (lines 31–40) and from the `shared`/`core` table! Learners will immediately ask: *"If both `menu/` and `ordering/` use `Drink`, where does `drink.ts` live?"* Explain placing cross-feature domain types in `core/` (or a `shared/models/` / `domain/` folder).
   - **Grouping under `src/app/features/`:** Worth a 1-sentence note that apps with many features (e.g., 8+) often nest feature folders under `src/app/features/` to keep `src/app/` uncluttered.
4. **Clarity & Writing**
   - Crisp, jargon-free, well-aligned two-column directory diagram and `tree` diagram.
5. **Teaching Quality**
   - Very effective side-by-side comparison, clear 4-step migration plan, and realistic common mistakes (especially the `shared/` dumping ground).
   - **Recommendations:** Fix `shared/price.pipe.ts` -> `shared/price-pipe.ts`, explicitly show where `drink.ts` moves in the feature-based layout, and briefly mention an optional `features/` parent folder for larger apps.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8.5` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `9`

---

### 7. `layers.md` (21.2)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `layers` | `"Layers and dependency rules"` | `concept`
   - **Goal:** State the dependency rules for features, `shared`, and `core`, fix an import that breaks them, and recognise common architecture smells.
   - **Main concepts:** Unidirectional dependency flow (features -> `shared` & `core`), forbidding feature-to-feature imports, moving shared UI to `shared` vs shared state facades in `core`, communicating across features via routes, automated boundary linting (`eslint-plugin-boundaries`, `@nx/enforce-module-boundaries`), architecture smells.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Lines 36–40 (Incomplete dependency matrix — `shared` <-> `core` boundary unspecified!):**
     The rules table says:
     - `shared` | May import: `other shared code, libraries` | Must not import: `any feature`
     - `core` | May import: `libraries, its own files` | Must not import: `any feature`
     - *Problem:* Neither row explicitly forbids `shared` from importing `core` (or `core` from importing `shared`), even though lines 95–99 explicitly state that a `shared` component must NOT inject the cart store (which line 70 puts in `core/`!).
     - *Fix:* Update `shared` "Must not import" to `any feature, core state/services` and `core` "Must not import" to `any feature, shared UI`.
   - **Line 45 (Minor bundle nuance):** `"a static import pulls one feature's code into the other's lazy chunk."` Accurate in effect; slightly more precise: `"pulls code from the other feature into your lazy chunk (or forces a shared chunk), breaking lazy isolation."`
   - *(Verified accurate: cross-refs to lessons 12.3, 16.2, 21.3; `eslint-plugin-boundaries` and `@nx/enforce-module-boundaries`.)*
3. **Content Completeness**
   - **No concrete lint-rule example:** Lines 78–81 mention `eslint-plugin-boundaries` and `@nx/enforce-module-boundaries` in prose only. Even a tiny 8–10 line config snippet (or Sheriff example) makes automated enforcement feel tangible and immediately usable.
   - **Missing mention of Sheriff (`@softarc/sheriff-core`):** Very popular specifically for standalone Angular architectures without Nx, enforcing both layer boundaries and feature public APIs (`index.ts`).
   - **Missing `NG0200` on circular imports:** Line 93 mentions `"odd undefined values at startup"` for circular imports — adding `(or NG0200: Circular dependency in DI)` connects directly to Angular runtime diagnostics.
4. **Clarity & Writing**
   - Very clear, direct, and persuasive. Strong `flow` diagram and Before/After snippet.
5. **Teaching Quality**
   - Great "Architecture smells" table and sharp myth-buster about smart `shared` components.
   - **Recommendations:** Close the `shared` <-> `core` gap in the rules table, add a short boundary-rule snippet (or mention Sheriff + public API entry points), and note `NG0200` in the circular-imports smell row.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8.5` | Completeness `8` | Clarity `9` | Writing `9` | Teaching `8.5`

---

### 8. `route-providers.md` (21.3)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `route-providers` | `"Route-level providers"` | `task`
   - **Goal:** Provide a feature store on a route, share it between the feature's pages, and clean it up when the customer leaves.
   - **Main concepts:** `Route.providers`, `@Service({ autoProvided: false })`, lazy `loadChildren`, default route `EnvironmentInjector` lifetime (survives navigation away!), `withAutoCleanupInjectors()` (stable since Angular 22.2), choosing root vs route vs component scope.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Major praise — Verified 100% accurate for Angular 22.2+!**
     - Correctly explains that route `EnvironmentInjector`s are **NOT** destroyed by default when navigating away (an error countless Angular tutorials get wrong).
     - Accurately documents Angular 22.2's newly stabilized `withAutoCleanupInjectors()` (promoted from `withExperimentalAutoCleanupInjectors()`).
     - Accurately uses Angular 22's `@Service({ autoProvided: false })` (matching Lesson 11.3).
   - **Lines 25–45 & 70–73 (Missing imports in `Try it` and config snippets):**
     - `staff.routes.ts` lacks `import { Routes } from '@angular/router';` (plus component/store imports).
     - `staff-store.ts` lacks `import { Service, signal } from '@angular/core';`.
     - `app.config.ts` lacks `import { provideRouter, withAutoCleanupInjectors } from '@angular/router';`.
     - *Fix:* Add concise imports (all blocks stay well under the 25-line limit).
   - **Line 80 (Minor SSR/app-teardown nuance):** Table says root services are destroyed `"never"`. More precisely: `"never during navigation (only when the app is destroyed, e.g. SSR request end)"`.
3. **Content Completeness**
   - **Missing critical caveat — `withAutoCleanupInjectors()` is router-wide!** Enabling `provideRouter(routes, withAutoCleanupInjectors())` affects **every** route injector across the entire app, not just `/staff`. If another feature intentionally caches state in a route provider across navigations, turning this on globally changes its behaviour (and interacts with custom `RouteReuseStrategy`). Must be called out!
   - **Missing `DestroyRef` / `takeUntilDestroyed()` mention:** Line 75 mentions `ngOnDestroy`; also mentioning `DestroyRef.onDestroy` / `takeUntilDestroyed()` aligns with modern Angular 22 cleanup taught in Chapters 8 & 15.
   - **Missing note on guards/resolvers & feature tokens:** Route `providers` are also available to child guards (`canActivate`) and resolvers (and can hold feature-scoped `InjectionToken`s or `provideEnvironmentInitializer`), though note `canMatch` runs *before* the route's injector is created.
4. **Clarity & Writing**
   - Crystal clear, well-paced, sharp myth-buster (`You might think / Actually`).
   - **Lines 58–59, 65–66, 75–76:** Past-tense lab-report phrasing (`"in a test, a counter... was set to 2"`). Present tense reads more naturally in a `task` lesson.
5. **Teaching Quality**
   - Exemplary accuracy on a tricky Angular 22.2 feature, with a super clear 3-tier scope table and decision list.
   - **Recommendations:** Add imports to code blocks, explicitly warn that `withAutoCleanupInjectors()` is global to the router, and mention `DestroyRef` / `takeUntilDestroyed()` alongside `ngOnDestroy`.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `9.5` | Completeness `8` | Clarity `9` | Writing `8.5` | Teaching `9`

---

### 9. `micro-frontends.md` (21.4)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `micro-frontends` | `"Micro frontends"` | `concept`
   - **Goal:** Decide whether micro frontends fit a project, slice them by business capability, and define a small contract with versioned deploys.
   - **Main concepts:** Independent team deployments as the real driver, costs vs modular monolith, vertical slicing by business capability, small explicit contracts, immutable versioned deploy URLs + host version list/manifest, Module Federation & Native Federation.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Lines 76 vs 85 (Self-contradiction: `"types-only package"` exports a runtime `const`!):**
     Line 76: `// contracts/loyalty.ts: a types-only package both sides install`
     Line 85: `export const POINTS_CHANGED = 'points-changed';`
     - *Problem:* `export const` emits runtime JavaScript — it is **not** types-only! In a truly types-only (`@types/...` / `.d.ts` / `import type`) package, importing a runtime `const` fails or drags runtime code into both bundles.
     - *Fix:* Either reword line 76 to `"a tiny shared contract package both sides install"` OR replace line 85 with a type (`export type LoyaltyEventName = 'points-changed';`).
   - **Lines 115–117 (Missing Angular 22 esbuild / Webpack deprecation context):**
     Mentions `"Tools such as Module Federation or Native Federation"` as equivalent options without noting that **Angular 22 deprecated the Webpack builders** in favor of the esbuild-based `@angular/build:application` builder — so **Native Federation** (which uses browser ES modules + import maps with esbuild) is the modern Angular 22 fit, whereas classic Webpack Module Federation requires the deprecated Webpack builder (or a custom Rspack/MF2 setup).
3. **Content Completeness**
   - **Manifest cache headers:** Lines 101–113 explain immutable caching for `/loyalty/2.3.0/main.js`, which is great, but omit the crucial other half: the **version list / manifest** (`host -> list`) must NOT be long-cached (`Cache-Control: no-cache`), otherwise hosts stay pinned to old versions!
   - **Backward-compatible contract evolution:** Since host and remote deploy independently, contract changes must be additive/backward-compatible (otherwise deploying one side breaks the other mid-rollout).
   - **Shared Angular singleton versioning & routing coordination:** Brief note that sharing Angular across MFEs saves bytes only when teams stay on compatible Angular versions, and that shell routing typically delegates URL prefixes (e.g. `/loyalty/*`) to each MFE.
4. **Clarity & Writing**
   - Exceptionally pragmatic, clear, and well-structured. Both `tree` and `sequence` diagrams add real visual clarity.
5. **Teaching Quality**
   - Refreshingly honest architectural guidance (pushing modular monolith first!).
   - **Recommendations:** Fix the `types-only` vs `export const` contradiction on lines 76/85, add the Angular 22 Native Federation vs deprecated Webpack Module Federation distinction, and note non-cached manifest vs immutable versioned bundles + backward-compatible contract changes.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8` | Completeness `8` | Clarity `9.5` | Writing `9` | Teaching `9`

---

### 10. `angular-elements.md` (21.5)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `angular-elements` | `"Angular Elements"` | `task`
   - **Goal:** Turn a rating component into a custom element, pass it values by attribute and property, and listen to its events from plain JavaScript.
   - **Main concepts:** `@angular/elements`, `createApplication`, `createCustomElement`, `customElements.define` (mandatory hyphen), `ViewEncapsulation.ShadowDom`, inputs as kebab-case attributes & camelCase properties, outputs as DOM `CustomEvent` (`event.detail`), shipping built files.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Lines 49, 80, 104 (REAL runtime type-coercion bug in the lesson's own example!):**
     - Line 49 writes `readonly maxStars = input(5);` (no `transform: numberAttribute`).
     - Line 80 writes `<cafe-rating drink="Latte" max-stars="3"></cafe-rating>`.
     - Line 104 correctly notes `"Attribute values are always strings, so pass numbers and objects as properties."`
     - *Problem:* Without `{ transform: numberAttribute }`, `<cafe-rating max-stars="3">` passes the **string `"3"`** into `maxStars` — violating its inferred `InputSignal<number>` type! Template interpolation `{{ maxStars() }}` hides the bug, but any arithmetic (`maxStars() + 1` -> `"31"`) or numeric loop breaks at runtime.
     - *Fix:* Change line 49 to `readonly maxStars = input(5, { transform: numberAttribute });` (importing `numberAttribute` from `@angular/core`) and explain that `numberAttribute` / `booleanAttribute` coerce string attributes safely, while objects/arrays must be passed as JS properties.
   - **Lines 92–93 (Ghost `"red text colour"` never present in code!):**
     States: `"The widget's own red text colour applied inside its shadow root."`
     - *Problem:* Look at `Rating` (lines 38–52): there is **no `styles` property and no red text color anywhere in the component!**
     - *Fix:* Add `styles: 'p { color: crimson; }'` (or `red`) to `@Component` on lines 39–46 so the Result matches the code, or delete that sentence.
   - **Lines 38–51 (Missing imports in `rating.ts`):** Uses `Component`, `ViewEncapsulation`, `input`, `output` with no `import` statement. Add `import { Component, ViewEncapsulation, input, numberAttribute, output } from '@angular/core';` (block stays at 16 lines, ≤25).
   - **Lines 108–109 (Missing `<script type="module">` for Angular 22 esbuild output):**
     `"The host page loads the generated JavaScript and CSS files with <script> and <link> tags."`
     - *Problem:* Angular 22's `application` builder emits **ES modules**; loading them with a plain `<script src="...">` throws `SyntaxError: Cannot use import statement outside a module`. Also, production builds add filename hashes (`main-XXXX.js`) unless `--output-hashing=none` is set, and Shadow DOM component styles are bundled inside the JS rather than an external `<link>`.
     - *Fix:* Specify `<script type="module" src="...">` and note `--output-hashing=none` (or versioned manifest URLs from 21.4).
3. **Content Completeness**
   - **Missing double-registration guard:** In micro frontends or hot-reloading hosts, calling `customElements.define('cafe-rating', ...)` twice throws `NotSupportedError`. Showing `if (!customElements.get('cafe-rating')) { ... }` is essential production practice.
   - **Missing `createApplication({ providers: [...] })` note:** Real custom elements often need providers (e.g., HTTP interceptors or config tokens) passed into `createApplication({ providers: [...] })`.
   - **Missing `customElements.whenDefined('cafe-rating')` note:** Since `createApplication().then(...)` is async, mentioning `whenDefined` helps when host scripts need to wait for element upgrade.
4. **Clarity & Writing**
   - Clean structure, good Angular-to-Custom-Element mapping table, and real browser error quote on line 119.
   - Fix the ghost red-text claim on lines 92–93.
5. **Teaching Quality**
   - Very accessible introduction to Web Components via Angular Elements.
   - **Recommendations:** Add `transform: numberAttribute`, add `styles` (or remove ghost red-text text), add imports to `rating.ts`, specify `<script type="module">`, and add the `customElements.get(...)` guard.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `NEEDS REVISION`
   - **Scores:** Accuracy `6.5` | Completeness `7.5` | Clarity `8.5` | Writing `8.5` | Teaching `8`

---

### 11. `cli-maintenance.md` (21.6)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `cli-maintenance` | `"Updating and extending a project: ng update and ng add"` | `task`
   - **Goal:** Check for updates, update Angular one major version at a time with migrations, and add a library with `ng add`.
   - **Main concepts:** `ng update`, automatic code migrations, clean Git tree requirement, upgrading one major version at a time, `update.angular.dev`, `ng update` flags, `ng add` (install + setup schematic), `ng add` flags (`--dry-run`, `--defaults`, `--skip-confirmation`), ongoing maintenance habits.
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Line 71 (`--migrate-only` missing mandatory `--from` flag!):**
     Table says: `| --migrate-only | runs migrations again without changing versions |`.
     - *Problem:* Running `ng update @angular/core --migrate-only` **errors out** unless `--from=<version>` is also provided (and it only accepts a single package at a time).
     - *Fix:* Change to `| --migrate-only --from=21 | runs migrations for one package from a starting version without changing package versions |` (and note `--to` defaults to the installed version).
   - *(Verified accurate: `update.angular.dev`, Angular 21->22 example, `Repository is not clean` message, `--allow-dirty`, `--create-commits`, `--next`, `--force`, `ng add @angular/material`, `--dry-run`/`-d`, `--defaults`, `--skip-confirmation`.)*
3. **Content Completeness**
   - **Missing optional standalone migrations (`ng generate @angular/core:...`):** In modern Angular (v17–v22), many high-value migrations are opt-in schematics rather than automatic `ng update` migrations (e.g., `ng generate @angular/core:signal-input-migration`, `control-flow`, `inject`, `route-lazy-loading`, `cleanup-unused-imports`, and migrating off the deprecated Angular 22 Webpack builder to `@angular/build:application`). Mentioning opt-in schematics is vital for Track 3 Angular 22 maintenance.
   - **Missing Node.js & TypeScript version prerequisite check:** A top cause of `ng update` failures is an unsupported Node.js version; mention checking Node.js requirements on `update.angular.dev`.
   - **Missing release cadence / LTS note:** Line 18 says `"about every six months"`; briefly noting Angular's 18-month support window (6 months active + 12 months LTS) explains *why* staying current matters operationally.
4. **Clarity & Writing**
   - **Line 80 (Undefined jargon):** Uses `"setup schematic"` without ever defining **schematic** (unlike `Migration`, which was neatly defined on lines 23–24). Add a brief parenthetical: `"setup schematic (a code-generation script shipped with the library)"`.
   - Otherwise crisp, readable, and well-structured.
5. **Teaching Quality**
   - Very practical 4-step upgrade workflow and strong `npm install` vs `ng update` myth-buster.
   - **Recommendations:** Fix the `--migrate-only` row to include `--from`, define "schematic" on first use, and add a brief section/callout on opt-in `ng generate @angular/core:...` migrations (including migrating off the deprecated Webpack builder) and Node.js version checks.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8.5` | Completeness `7.5` | Clarity `8.5` | Writing `9` | Teaching `8.5`

---

## Chapter 22: Advanced TypeScript

### 12. `unions-and-narrowing.md` (22.1)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `unions-and-narrowing` | `"Union types and narrowing"` | `concept`
   - **Goal:** Model a loading state as a discriminated union, narrow unions and `unknown` values, and make a `switch` fail to compile when a case is missing.
   - **Main concepts:** Literal & nullable unions, control-flow narrowing (`===`, `typeof`, `Array.isArray`, `in`, discriminant checks), discriminated unions, exhaustive checking with `never`, `unknown` vs `any`, user-defined type guards (`value is T`).
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Lines 96–97 (BROKEN Angular template narrowing advice!):**
     States: *"In a component, keep the state in one signal: `state = signal<OrderState>({ status: 'loading' })`, and use `@switch (state().status)` in the template."*
     - *Problem:* Calling `state()` in `@switch (state().status)` does **NOT** narrow subsequent `state()` calls inside `@case ('ready') { {{ state().drinks.length }} }`! Angular's template type checker (like TypeScript) cannot narrow a signal/function call expression — it fails with **`TS2339: Property 'drinks' does not exist on type 'OrderState'`**.
     - *Fix:* You **must** capture the signal value in a `@let` variable first, and you can also use Angular's `@default never;` for exhaustive template checking:
       ```html
       @let current = state();
       @switch (current.status) {
         @case ('loading') { <p>Loading…</p> }
         @case ('ready') { <p>{{ current.drinks.length }} drinks</p> }
         @case ('failed') { <p>{{ current.error }}</p> }
         @default never;
       }
       ```
   - **Lines 124–126 (Unsafe `isDrink` type guard — runtime crash hole!):**
     ```ts
     function isDrink(value: unknown): value is Drink {
       return typeof value === 'object' && value !== null && 'name' in value && 'price' in value;
     }
     ```
     - *Problem:* Only checks property *existence*, NOT property *types* (and omits `id`!). `{ name: 123, price: null }` passes `isDrink` and crashes at runtime when treated as `Drink`. Worse, TypeScript **does not verify** the implementation of a `value is T` type guard, so teaching an incomplete guard without warning learners creates false confidence.
     - *Fix:* Check `typeof` on each required field (works with zero casts in TypeScript 4.9+ after `in` narrowing!):
       ```ts
       function isDrink(value: unknown): value is Drink {
         return (
           typeof value === 'object' && value !== null &&
           'id' in value && typeof value.id === 'number' &&
           'name' in value && typeof value.name === 'string' &&
           'price' in value && typeof value.price === 'number'
         );
       }
       ```
       And explicitly warn that TypeScript trusts type-guard bodies blindly (and `JSON.parse` should be wrapped in `try/catch` for malformed JSON).
   - **Line 57 (Slightly imprecise table cell):** `| x === null, x !== undefined | without null or undefined |`. Inside `if (x === null)`, `x` is narrowed **to** `null`, not "without null". Change to `x !== null, x !== undefined` (or `x != null`).
   - *(Verified accurate: `TS2322`, `TS18047`, `TS2339`, `TS18046` error codes; `never` exhaustiveness pattern.)*
3. **Content Completeness**
   - **Missing `instanceof` narrowing:** Very common in Angular (e.g., `if (err instanceof HttpErrorResponse)` in error handlers). Add a row to the narrowing table!
   - **Missing assertion functions (`asserts value is T`):** Useful advanced companion to `value is T` (e.g., `function assertDrink(v: unknown): asserts v is Drink`).
   - **Missing schema-validator pointer:** Briefly noting that for complex API/storage payloads in production apps, teams often use runtime validators (e.g. Zod/Valibot) instead of hand-writing large type guards.
   - **Missing `@default never;` in Angular templates:** A standout Angular template feature directly tied to this lesson's `never` exhaustiveness section!
4. **Clarity & Writing**
   - Very clear progression and strong `unknown` vs `any` myth-buster.
   - Line 112–113 & 138: Same past-tense lab-report phrasing (`"In a test, ..."`).
5. **Teaching Quality**
   - Excellent conceptual framing (impossible boolean combinations -> discriminated union -> exhaustive `never` -> `unknown`).
   - **Recommendations:** Fix lines 96–97 to show `@let` + `@switch` + `@default never;`, harden `isDrink` with `typeof` checks + warning about unverified type-guard bodies, fix line 57 to `x !== null`, and add `instanceof` to the narrowing table.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `NEEDS REVISION`
   - **Scores:** Accuracy `6.5` | Completeness `7.5` | Clarity `9` | Writing `9` | Teaching `8.5`

---

### 13. `utility-types.md` (22.2)
1. **Lesson Overview**
   - **Slug / Title / Kind:** `utility-types` | `"Utility types, satisfies and as const"` | `task`
   - **Goal:** Build a patch type and a new-drink type from `Drink`, check a config object with `satisfies`, and derive a union type from an `as const` array.
   - **Main concepts:** `Partial`, `Required`, `Pick`, `Omit`, `Record`, `Readonly`, `satisfies`, `as const` + `(typeof SIZES)[number]`, inference boundaries (annotate parameters, exported returns, HTTP calls, empty/nullable signals; infer locals and `computed`).
   - **Learner level:** Advanced.
2. **Technical Accuracy**
   - **Line 57 (`Readonly<T>` missing shallow caveat):** Table says `| Readonly<T> | properties cannot be reassigned | a drink in a signal |`.
     - *Problem:* `Readonly<T>` is **shallow** — nested objects and arrays inside `T` can still be mutated (`frozen.tags.push('iced')` compiles!), which silently breaks signal immutability.
     - *Fix:* Note explicitly that `Readonly<T>` is shallow (and mention `readonly T[]` for arrays).
   - **Line 38 (Domain design improvement — `DrinkPatch` allows patching `id`):** `Partial<Drink>` allows `{ id: 999 }`. Using `Partial<Omit<Drink, 'id'>>` (or `Partial<NewDrink>`) is safer in real APIs *and* demonstrates composing utility types!
   - **Line 53 (`Required<T>` nuance):** `Required<T>` removes optional `?` properties, NOT `| null` or `| undefined` from explicit union types (that's `NonNullable<T>`). Worth a 1-line note so learners don't expect `Required<{ name: string | null }>` to eliminate `null`.
   - **Line 114 (Minor precision):** `"A signal created as signal(null) has the type null only."` Technically `WritableSignal<null>` (its value type is `null` only). Very clear as written.
   - *(Verified accurate: `TS2353`, `TS2741`, `TS2540`, `TS2339`, `TS2322`; `Record<string, string>` under Angular's default `tsconfig` where `noUncheckedIndexedAccess` is false; `satisfies`; `as const`.)*
3. **Content Completeness**
   - **Missing other core utility types:** As the final Advanced TypeScript lesson in the course, briefly covering `NonNullable<T>`, `ReturnType<T>`, `Parameters<T>`, `Extract<T, U>` / `Exclude<T, U>`, and `Awaited<T>` (even in a compact 3–4 row addendum) rounds out the toolkit.
   - **Missing `as const satisfies` combination:** Combining `as const satisfies Record<string, string>` gives both literal values *and* shape validation — an iconic modern TS pattern.
   - **Missing user-defined generics in Angular:** Generics are only mentioned passively on line 23 (`"a generic type built into TypeScript"`). A short note/example of writing your own generic type (e.g., `ApiResult<T>`) would fit Track 3 well.
4. **Clarity & Writing**
   - Very crisp, clean, practical, and finishes the course on a high note.
   - Lines 46, 59, 80, 97: Recurring past-tense `"In tests, ... failed with..."` phrasing.
5. **Teaching Quality**
   - Super clear `satisfies` before/after example, memorable `as const` + `(typeof SIZES)[number]` recipe, and an immediately useful "Annotate or infer?" table.
   - **Recommendations:** Note that `Readonly<T>` is shallow, show composing `Partial<Omit<Drink, 'id'>>` and `as const satisfies`, clarify `Required<T>` vs `NonNullable<T>`, and briefly list `ReturnType` / `NonNullable` / `Exclude`.
6. **Verdict & Scores (1–10)**
   - **Verdict:** `PASS WITH IMPROVEMENTS`
   - **Scores:** Accuracy `8.5` | Completeness `7.5` | Clarity `9.5` | Writing `9` | Teaching `9`

---

## Quiz Review (Chapters 20–22 — All 32 Questions)

**Summary:** Out of **32** questions (`testing-01`..`testing-11`, `arch-01`..`arch-12`, `tsadv-01`..`tsadv-09`), **27 passed cleanly**, **2 have technical inaccuracies/caveats that should be fixed**, and **3 have minor explanation/distractor polish opportunities**.

*(Global quiz note: all 28 `single-choice` questions in Batch 6 store the correct answer at option `"a"`. Assuming the quiz UI shuffles options at runtime, this is fine; if it ever renders options unshuffled, randomize the option positions.)*

### Flagged Questions (Technical / Accuracy Fixes Needed)
1. **`arch-09` (`angular-elements`, lines 5339–5364) — Mirrors the string-into-number coercion bug from Lesson 21.5**
   - *Problem:* Prompt asks: `"A custom element wraps a component with maxStars = input(5). Which HTML sets it?"` with answer `` `<cafe-rating max-stars="3">` ``. Without `transform: numberAttribute`, passing `max-stars="3"` sets a numeric signal input (`InputSignal<number>`) to the **string `"3"`** at runtime!
   - *Proposed fix:* Change the prompt to `maxStars = input(5, { transform: numberAttribute })` (or use a string input such as `drinkTitle = input('')` with `` `<cafe-rating drink-title="Latte">` ``) so the question teaches bug-free Angular Elements code.
2. **`testing-08` (`http-testing`, lines 5020–5045) — Explanation predicate caveat**
   - *Problem:* The question itself is solid, but the explanation says: `"Match with a function instead: expectOne(r => r.url === '/api/drinks' && r.params.get('q') === 'lat')."` As noted in Lesson 20.4, `r.params.get('q')` only works when query params were passed via `{ params }`; if the URL string literally included `?q=lat`, `r.url` is `'/api/drinks?q=lat'` and `r.params.get('q')` is `null` (and `expectOne('/api/drinks?q=lat')` also matches directly).
   - *Proposed fix:* Update the explanation to: `"Either match the full URL string ('/api/drinks?q=lat') or, when query params are passed via HttpParams/{ params }, use a predicate: expectOne(r => r.url === '/api/drinks' && r.params.get('q') === 'lat')."`

### Minor Polish Opportunities (Technically Correct, Could Be Stronger)
3. **`arch-06` (`route-providers`, lines 5258–5283):** Correct answer (`a`), but the explanation should remind learners that `StaffStore` must also be `@Service({ autoProvided: false })` (otherwise root auto-providing would still let routes outside `/staff` inject a root instance).
4. **`testing-09` (`http-testing`, lines 5047–5072):** Correct answer (`a`) and good distractor `req.error(500)`. Expanding the explanation by one clause (`"req.error() is for network ProgressEvent failures, not numeric HTTP status codes"`) makes the feedback much more educational.
5. **`tsadv-04` (`unions-and-narrowing`, lines 5528–5553):** Correct answer (`a`). Adding `"unlike object, unknown also allows primitives such as null or strings that JSON.parse can return"` strengthens the explanation against distractor `d`.
- *(Quality note on distractors: `testing-04` option c `"Delete the test"`, `testing-05` option c `"Delete DrinkApi before the test"`, `testing-10` options c/d `"Run the test twice"` / `"Remove the check"`, and `arch-11` option b `"npm cannot install Angular"` are throwaway distractors. Replacing them with realistic misconceptions would raise assessment rigor for Track 3.)*

**Passed cleanly (27/32):** `testing-01`, `testing-02`, `testing-03`, `testing-04`, `testing-05`, `testing-06`, `testing-07`, `testing-10`, `testing-11`, `arch-01`, `arch-02`, `arch-03`, `arch-04`, `arch-05`, `arch-07`, `arch-08`, `arch-10`, `arch-11`, `arch-12`, `tsadv-01`, `tsadv-02`, `tsadv-03`, `tsadv-05`, `tsadv-06`, `tsadv-07`, `tsadv-08`, `tsadv-09`.

---

## Batch 6 Cross-Lesson Observations

1. **Strong Angular 22 Modernization Overall:** Batch 6 consistently uses Vitest (`vi.fn()`, zero Jasmine/Jest leakage), zoneless `await fixture.whenStable()`, Angular 22's `@Service({ autoProvided: false })`, and Angular 22.2's stable `withAutoCleanupInjectors()` with accurate route-injector lifetime semantics.
2. **4 High-Priority Technical Fixes (`NEEDS REVISION` lessons):**
   - `unions-and-narrowing.md`: `@switch (state().status)` does NOT narrow `state()` (requires `@let current = state();`) + unsafe `isDrink` type guard missing `typeof` checks.
   - `e2e-tests.md`: `cypress/support/commands.ts` fails TS compilation (`TS2669`, needs `export {};`) + `cy.session()` missing subsequent `cy.visit()` after Cypress clears to `about:blank`.
   - `angular-elements.md`: `maxStars = input(5)` without `transform: numberAttribute` receives string `'3'` from `max-stars="3"` + ghost `"red text colour"` claim with no `styles` in the component + missing `<script type="module">` note.
   - `http-testing.md`: `createComponent()` -> `http.expectOne()` fails if requests start in `ngOnInit()` / `httpResource()` (needs `detectChanges()` / `TestBed.tick()` caveat) + `r.params` only works with `{ params }`, not inline query strings.
3. **Recurring Stylistic / Continuity Patterns:**
   - **"In a test, ... was/failed..." lab-report phrasing:** Appears across 7+ lessons (`unit-tests`, `component-harnesses`, `http-testing`, `route-providers`, `angular-elements`, `unions-and-narrowing`, `utility-types`) — and caused the ghost "red text colour" leak in `angular-elements.md`. Converting to direct present tense makes lessons read cleanly as documentation rather than experiment logs.
   - **Missing imports in `task` snippets:** `unit-tests.md` (`of`), `route-providers.md` (`Routes`, `Service`, `signal`, `provideRouter`, `withAutoCleanupInjectors`), and `angular-elements.md` (`Component`, `ViewEncapsulation`, `input`, `output`) omit imports even though all blocks have ample headroom under the 25-line cap.
   - **Prerequisite gap (`beforeEach`):** Used in `http-testing.md` (20.4) without being introduced in `unit-tests.md` (20.2).
   - **Angular 22 esbuild/Webpack context:** Neither `micro-frontends.md` (Native Federation vs Webpack Module Federation) nor `cli-maintenance.md` (migrating to `@angular/build:application` / opt-in `ng generate @angular/core:...` migrations) mentions Angular 22's Webpack builder deprecation — adding a brief note in both would sharpen the Angular 22 professional relevance.
   - **Naming consistency:** `feature-folders.md` line 68 uses legacy `shared/price.pipe.ts` instead of Angular 22's `shared/price-pipe.ts` (used in Lesson 9.2).

---
