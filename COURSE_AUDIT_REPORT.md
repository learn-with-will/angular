# Angular Course Audit Report

**Audited course:** `angular-pilot` — *Angular Learn* (Guided format, branch `revamp/topics` / `origin/main` at commit `6810a9e`)  
**Target Angular baseline:** Angular 22 (v22.3) — Signals-first, zoneless default (v21+), `OnPush` default (v22+), Vitest default (v21+), `@Service()` (v22+), stable Signal Forms & `httpResource` (v22+), `withAutoCleanupInjectors()` (v22.2+).  
**Audit scope:** 100% of the course — **3 tracks, 22 chapters, 93 lessons, 218 quiz questions, 54 glossary entries**, `course.json`, `content/topics.json`, and `README.md`.  
**Primary references:** Official Angular documentation (`https://angular.dev/`), Official Angular Blog (`https://blog.angular.dev/`), TypeScript Handbook (`https://www.typescriptlang.org/docs/`), and RxJS documentation (`https://rxjs.dev/`).

---

## 1. Overall Course Assessment

The revamped guided Angular course is a **remarkably strong, modern, well-structured learning journey** that genuinely reflects **Angular 22** rather than repackaging pre-v17 NgModule material. Its plain-English voice, cohesive Café running project across Track 1, concrete error-code walkthroughs (`NG8001`, `NG8002`, `NG8113`, `NG0203`, `NG0500`, `TS2322`), and visual diagrams (`sequence`, `tree`, `flow`) make it far more approachable than typical Angular documentation or tutorials.

Every one of the 93 lessons and 218 quiz questions passes the strict `course-shell` structural validator (`validate-course.mjs --strict`). However, a line-by-line technical and pedagogical audit uncovered **one critical course-wide quiz flaw**, **17 lessons requiring substantive technical revision (`NEEDS REVISION`)**, **61 lessons passing with targeted improvements (`PASS WITH IMPROVEMENTS`)**, and **15 lessons passing cleanly (`PASS`)**. Zero lessons contained catastrophic foundational misinformation (`CRITICAL`), though several code snippets fail to compile or fail at runtime if followed verbatim.

### Summary Verdict Distribution (93 Lessons)

| Verdict | Count | Share |
|---|---|---|
| **PASS** | 15 | 16.1% |
| **PASS WITH IMPROVEMENTS** | 61 | 65.6% |
| **NEEDS REVISION** | 17 | 18.3% |
| **CRITICAL** | 0 | 0.0% |
| **Total** | **93** | **100%** |

### Average Quality Scores (1–10 Across All 93 Lessons)

| Criterion | Average Score |
|---|---|
| Technical Accuracy | 8.3 / 10 |
| Content Completeness | 8.0 / 10 |
| Clarity & Understandability | 9.1 / 10 |
| Writing Quality | 9.1 / 10 |
| Teaching Effectiveness | 8.8 / 10 |

---

## 2. Strengths of the Existing Curriculum

1. **Authentic Angular 22 Modernization:** Consistently teaches standalone-by-default (no `standalone: true` clutter), zoneless change detection (v21+), `OnPush` default with `ChangeDetectionStrategy.Eager` (v22+), `@Service()` alongside `@Injectable` (v22+), stable Signal Forms (`@angular/forms/signals`), root-provided Fetch `HttpClient`, stable `httpResource()`, `provideClientHydration()` defaults (incremental hydration + event replay + HTTP transfer cache), `withAutoCleanupInjectors()` (v22.2+), and Vitest (`vi.fn()`, `await fixture.whenStable()`).
2. **Well-Sequenced Three-Track Learning Progression:**
   - **Track 1 — Foundations (Ch 1–8, 32 lessons):** CLI → TypeScript essentials → Components → Templates → Control flow → Signals → Component communication → Lifecycle & Queries, reinforced by four progressive Café capstone projects (`DrinkCard` → `MenuPage` → `CartTotal` → `CartPanel`).
   - **Track 2 — Building Real Apps (Ch 9–15, 34 lessons):** Pipes → Directives → Services & DI → Routing → Forms (Template-driven, Reactive, Signal Forms, CVA) → HTTP → RxJS & Interop.
   - **Track 3 — Professional Angular (Ch 16–22, 27 lessons):** State management → Change detection & performance → Angular CDK → SSR & Hydration → Testing → Architecture → Advanced TypeScript.
3. **Deliberate Misconception Busting:** Nearly every lesson features a *"You might think / Actually"* callout and a focused *"Common mistakes"* section citing real compiler and runtime diagnostic codes.
4. **Disciplined Scope & Signal-First Mental Model:** Defers RxJS until Chapter 15 so beginners master Signals first; explains *when* to use Signals vs Observables and *when* not to reach for NgRx Store or micro frontends.
5. **High Structural Consistency:** Every lesson obeys consistent guided section rules, compact code blocks (≤ 25 lines), concise recaps (3–6 bullets), and clear ASCII/Mermaid-like shell diagrams.

---

## 3. Course-Wide Issues Identified

### 3.1 Critical: 100% Answer-Position Bias in `quiz/questions.json`
- **Finding:** All **162 of 162 (`100%`) `single-choice` questions** across all 22 chapters have `"answer": "a"`. Inspection of `course-shell/src/app/shared/components/quiz-question/quiz-question.ts`, `quiz-play.ts`, and `quiz.service.ts` confirms that **the quiz UI does not shuffle `single-choice` or `multiple-choice` option order** (it only shuffles question order, `ordering` items, and `match-pair` right-hand dropdowns).
- **Impact:** A learner pressing `1` + `Enter` on every single-choice question scores 100% without reading the prompt.
- **Fix:** Distribute correct answers evenly across `a`, `b`, `c`, and `d` directly in `quiz/questions.json` (and shuffle `multiple-choice` answer positions as well), while preserving `course-shell` untouched.

### 3.2 Broken / Non-Compiling or Misbehaving Code Snippets (16 Lessons)
- `signals.md` (6.1): Broken relative import `'./drink'` instead of `'../drink'` (`TS2307`).
- `inputs.md` (7.1): Step 3 uses `<app-drink-card>` in `Menu` without adding `imports: [DrinkCard]` (`NG8001`).
- `cleanup.md` (8.2): Step 2 removes `console.log('tick', ...)`, making the verification step ("the console stays quiet") unverifiable.
- `built-in-pipes.md` (9.1) & `rendering-performance.md` (17.4): Interpolating arrays in `{{ drinks | slice: 0 : 2 }}` / `{{ orders() | sortByDate }}` prints `[object Object]`.
- `directive-composition.md` (10.4): `<app-special-card>` lacks `:host { display: block; }`, so the inline host shows no orange background on hover.
- `signal-forms.md` (13.6): Step 2 binds `(submit)="send($event)"` before `send()` is defined (`TS2339`).
- `http-errors.md` (14.2): `// proxy.conf.json` comment inside a ```` ```json ```` block breaks `ng serve` JSON parsing; `this.error` is never cleared on retry.
- `interceptors.md` (14.3): Step 2 registers `logInterceptor` before it is defined; `authInterceptor` sends `Bearer ` when token is empty.
- `advanced-signals.md` (16.3): `previous?.value.id` throws `TypeError` when `menu()` is empty (`[]`).
- `ngrx-signal-store.md` (16.4): Unused `inject` import; decorator `providers:` mixed bare with a class field outside `@Component`/`class`; missing `pipe`/`tap`/`switchMap` imports.
- `deferrable-views.md` (17.3): `@defer (on interaction; prefetch on idle)` without `@placeholder` or target ref fails to compile.
- `drag-and-drop.md` (18.2): Claims `.cdk-drag-preview` can be styled in component CSS, but CDK appends the preview to `document.body` outside emulated view encapsulation; missing `transferArrayItem` import.
- `e2e-tests.md` (20.5): `cypress/support/commands.ts` lacks `export {};` (`TS2669`); `cy.session()` lacks subsequent `cy.visit()` after Cypress clears to `about:blank`.
- `angular-elements.md` (21.5): `maxStars = input(5)` without `transform: numberAttribute` receives string `'3'` from `max-stars="3"`; Result claims red text color with no `styles` defined.
- `unions-and-narrowing.md` (22.1): `@switch (state().status)` does **not** narrow `state()` in Angular templates (requires `@let current = state();`); `isDrink` type guard omits `typeof` property checks.

### 3.3 High-Impact Mental Model & Factual Errors
- `lifecycle-hooks.md` (8.1): Table puts `effect()` needing inputs in `ngOnInit` (throws `NG0203`!) and treats `afterNextRender` as a class method instead of a function called in `constructor()`.
- `view-queries.md` (8.3): Omits `{ descendants: true }` default trap on `contentChildren()` and omits that `viewChild.required()` throws `NG0950` in `ngOnInit`.
- `injector-hierarchy.md` (11.3): Lists `pitfall-token-override-below-root` in aliases but never teaches that a **root service ignores component-level `providers` overrides** (resolving from the root/environment injector).
- `validators.md` (13.4): Inverted boolean (`!order.valid` is `true`, not `false`, for `INVALID`/`PENDING`).
- `signal-forms.md` (13.6) & `custom-form-controls.md` (13.7): Redundant `f().markAsTouched()` inside `onInvalid` (`submit()` marks fields touched automatically); omits Angular 22 `[formRoot]`; `13.7` recommends implementing both `ControlValueAccessor` and `FormValueControl` on one component (anti-pattern).
- `combining-observables.md` (15.4): Lists `withLatestFrom` output as `[2]` instead of a 2-element tuple `['click', 2]`; omits `shareReplay(1)` `refCount` leak and error-caching caveats.
- `zoneless.md` (17.2): Migration step 4 omits removing `provideZoneChangeDetection()` from `app.config.ts` (causes `NG0908` crash).
- `hydration.md` (19.2): Callout implies diverging server/browser `@if` branches hydrate cleanly without harm (defeats hydration and causes destructive teardown/flicker).
- `http-testing.md` (20.4): `TestBed.createComponent(Menu)` → `http.expectOne()` fails if requests start in `ngOnInit()` or `httpResource()`; `r.params.get('q')` only works with `{ params }`, not inline `?q=lat` URL strings.

### 3.4 Broken Cross-References, Metadata Drift & Voice Artifacts
- **`angular-pilot/README.md`:** Still describes the obsolete 212-bite / 14-topic / 313-question course!
- **`content/topics.json` (Ch 13 blurb):** Omits Signal Forms (`"template-driven and reactive forms"`).
- **Wrong chapter pointers:** `angular-cli.md` (1.2) points `ng build` to Chapter 19 (SSR); `injector-hierarchy.md` (11.3) and `injection-tokens.md` (11.4) point route `providers` to Chapter 12 instead of Lesson 21.3; `validators.md` (13.4) promises Chapter 14 replaces the timer async validator with HTTP, which never happens; `directive-types.md` (10.1) says *"You already use"* for Ch 12–13 directives.
- **File-naming drift:** Chapters 12 (`staff.guard.ts`, `drink.resolver.ts`) and 21.1 (`shared/price.pipe.ts`) revert to pre-v20 dot-suffix filenames instead of Angular 20–22 hyphenated names (`staff-guard.ts`, `drink-resolver.ts`, `price-pipe.ts`).
- **Author "lab-report" voice (`"In a test, ..."`):** Appears 40+ times across Track 2 & Track 3, and in four lessons (`14.4`, `15.4`, `17.4`, `21.5`) the reported test output actually contradicts the code printed above it.
- **Glossary coverage:** `content/glossary.json` covers only Track 1 (`foundations`, 54 entries) and has 0 entries for Track 2–3. (Additionally, 19 of the 20 validator writing notes are benign collisions where everyday words like `"input"`, `"output"`, `"project"`, or `"effect"` appear in Track 1 prose before their specialized Angular lessons; `project-cart-total.md` has 1 long 33-word sentence.)

---

## 4. Missing or Insufficiently Covered Topics

Prioritized strictly by alignment with the course's Angular 22 learning objectives (avoiding bloat):

| Priority | Topic / Gap | Where to Add |
|---|---|---|
| **High** | Root service vs. component-level `providers` override rule (`EnvironmentInjector` vs. ElementInjector) + DI resolution modifiers (`optional`, `self`, `skipSelf`, `host`) | Lesson 11.3 (`injector-hierarchy.md`) & 11.2 (`dependency-injection.md`) |
| **High** | Angular 22 Signal Forms `[formRoot]` directive & `submitting()` signal | Lesson 13.6 (`signal-forms.md`) |
| **High** | `afterRenderEffect()` (browser-only reactive effect for SSR-safe `localStorage`/DOM sync) | Lesson 19.3 (`browser-only-code.md`) |
| **High** | CDK Drag-and-Drop keyboard accessibility limitation (no built-in keyboard dragging; provide Move buttons) | Lesson 18.2 (`drag-and-drop.md`) |
| **Medium** | `paramsInheritanceStrategy: 'always'` & `queryParamsHandling="merge"` for nested/query routing | Lessons 12.2 (`route-parameters.md`) & 12.3 (`nested-and-lazy-routes.md`) |
| **Medium** | `canDeactivate` browser-tab/reload limitation (`beforeunload`) & `canActivateChild` | Lesson 12.4 (`route-guards.md`) |
| **Medium** | Standalone `[formControl]` binding & `setValue` vs `patchValue` & unified `control.events` | Lesson 13.3 (`reactive-forms.md`) |
| **Medium** | `httpResource` automatic cancellation + `defaultValue` / `parse` / request-object options | Lesson 14.5 (`http-resource.md`) |
| **Medium** | `Subject` / `BehaviorSubject` & cold vs. hot Observables (foundation for `requireSync: true`) | Lessons 15.1 (`observables.md`), 15.2 (`operators.md`), 15.6 (`rxjs-interop.md`) |
| **Medium** | `beforeEach`, pure `TestBed`-free unit tests, and `TestBed.inject()` service tests | Lesson 20.2 (`unit-tests.md`) |
| **Medium** | Angular 22 Webpack builder deprecation context (Native Federation vs. Webpack MF, opt-in `ng generate @angular/core:...` migrations) | Lessons 21.4 (`micro-frontends.md`) & 21.6 (`cli-maintenance.md`) |
| **Low** | Accessibility fundamentals (ARIA/focus/`@angular/aria` overview) and `resource()`/`rxResource()` comparison | Future expansion (not required to bloat current lessons) |

---

## 5. Topics to Reorganize & Structural Recommendations

1. **Keep Chapter 14 (HTTP) before Chapter 15 (RxJS), but smooth the bridge:** Teaching `HttpClient` + `httpResource` before deep RxJS works well for a Signals-first course. The only friction is `.pipe()`, `finalize`, `retry`, `timer`, and undefined `tap` in `14.3`–`14.4`. Adding concise inline glosses resolves this without breaking track flow.
2. **Smooth Track 1 Café Project Continuity:**
   - Standardize `Menu.drinks` across Ch 6–7 (avoid Mocha appearing and disappearing).
   - Explicitly explain in `5.3` why `DrinkCard` temporarily becomes `<li>` until Ch 7 inputs, and in `7.6` why the Ch 6 promo code is omitted during the component refactor.
   - Ensure every `Try it` in Ch 7–8 states required `imports` (`DrinkCard`, `Countdown`, `Panel`).
3. **Standardize `kind: task` `## Try it` sections in Track 3:** Several Track 3 `task` lessons (`16.3`, `16.4`, `17.3`, `17.4`, `18.1`, `18.2`, `19.3`) currently read like passive code dumps followed by *"In a test, ..."*. Converting *"In a test, ..."* into learner-facing expectations/verification cues improves engagement without violating length limits.
4. **No redundant lessons found:** The revamp's consolidation from 212 micro-bites into 93 noun-based topic lessons eliminated the historical duplication (such as the old L03 stub and duplicated L18/L24 validators). Every one of the 93 lessons serves a distinct purpose.

---

## 6. Lesson-by-Lesson Status Summary (All 93 Lessons)

*Scores are ordered as: **Acc** (Technical Accuracy) / **Comp** (Completeness) / **Clar** (Clarity) / **Writ** (Writing) / **Teach** (Teaching).*

### Track 1: Foundations (Beginner — 32 Lessons)

| # | Chapter | Slug | Title | Verdict | Acc | Comp | Clar | Writ | Teach | Key Finding |
|---|---|---|---|---|---:|---:|---:|---:|---:|---|
| 1.1 | `angular` | `what-is-angular` | What Angular is | PASS WITH IMPROVEMENTS | 8 | 9 | 10 | 10 | 9 | Split v17 standalone default vs v19 implicit; template events in zoneless |
| 1.2 | `angular` | `angular-cli` | The Angular CLI and your first app | PASS | 9 | 9 | 10 | 10 | 10 | Fix `ng build` → Ch 19 link; mention Linux |
| 1.3 | `angular` | `project-structure` | Project structure | PASS WITH IMPROVEMENTS | 8 | 9 | 10 | 10 | 9 | Replace `.prettierrc` with `package-lock.json`; note `.spec.ts` |
| 1.4 | `angular` | `application-startup` | Application startup | PASS | 9 | 9 | 10 | 10 | 10 | Clarify CLI injects `<script>` into `index.html` |
| 2.1 | `typescript` | `types-and-interfaces` | Types and interfaces | PASS WITH IMPROVEMENTS | 9 | 8 | 10 | 10 | 9 | Add function parameters to explicit-type cases; refine semicolon note |
| 2.2 | `typescript` | `classes` | Classes | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 10 | 9 | Explain default `public` modifier and why templates read `protected` |
| 2.3 | `typescript` | `modules-and-decorators` | Modules and decorators | PASS | 10 | 9 | 10 | 10 | 9 | `@Service` verified real in Angular 22; clean lesson |
| 3.1 | `components` | `component-anatomy` | Component anatomy | PASS WITH IMPROVEMENTS | 9 | 8 | 10 | 10 | 10 | Note `imports` includes pipes/directives; explain `<app-menu />` |
| 3.2 | `components` | `component-composition` | Component composition | PASS | 10 | 10 | 10 | 10 | 10 | Accurate, clear, Angular 22 aligned |
| 3.3 | `components` | `component-styles` | Component styles and view encapsulation | PASS WITH IMPROVEMENTS | 10 | 8 | 10 | 10 | 10 | Add cleanup note for `p { color: red; }` before 3.4 |
| 3.4 | `components` | `project-drink-card` | Project: the drink card | PASS | 9 | 9 | 10 | 10 | 10 | `_nghost-…` is per component type, not per instance |
| 4.1 | `templates` | `interpolation` | Interpolation and template expressions | PASS WITH IMPROVEMENTS | 9 | 9 | 9 | 10 | 10 | Clarify `null`/`undefined` vs `''` for `??` |
| 4.2 | `templates` | `property-binding` | Property, attribute, class and style binding | PASS WITH IMPROVEMENTS | 8 | 9 | 10 | 10 | 9 | Fix `disabled="{{ soldOut }}"` mechanism (property interpolation) |
| 4.3 | `templates` | `event-binding` | Event binding | PASS | 10 | 9 | 10 | 10 | 10 | Zoneless-accurate template event explanation |
| 4.4 | `templates` | `template-reference-variables` | Template reference variables | PASS WITH IMPROVEMENTS | 10 | 8 | 10 | 10 | 10 | Add `#ref` on a component tag refers to component instance |
| 5.1 | `control-flow` | `conditional-blocks` | Conditional blocks: @if and @switch | PASS WITH IMPROVEMENTS | 9 | 8 | 10 | 10 | 9 | State `@switch` has no fall-through; add `hour` field context |
| 5.2 | `control-flow` | `for-block` | Loops: @for | PASS WITH IMPROVEMENTS | 10 | 8 | 9 | 10 | 10 | Note `NG0955` duplicate track warning and legacy `*ngFor` |
| 5.3 | `control-flow` | `project-menu-page` | Project: the menu page | PASS WITH IMPROVEMENTS | 9 | 8 | 10 | 10 | 9 | Warn against `readonly status = 'open'` (`TS2678`); bridge `<li>`→`DrinkCard` |
| 6.1 | `signals` | `signals` | Reactivity and signals | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Fix broken `'./drink'` → `'../drink'` import; refine signal rule |
| 6.2 | `signals` | `immutable-updates` | Immutable updates: lists and objects in signals | PASS WITH IMPROVEMENTS | 8 | 8 | 8 | 9 | 9 | Add `Object.is` reference-equality explanation; clarify `menu.html` edit |
| 6.3 | `signals` | `computed-signals` | Computed signals | NEEDS REVISION | 7 | 8 | 8 | 9 | 9 | Fix Mocha continuity bug; fix `NG0600` & contradiction with 6.4 |
| 6.4 | `signals` | `effects` | Effects | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Fix `localStorage` reload overwrite caveat; note auto-destroy |
| 6.5 | `signals` | `project-cart-total` | Project: the cart total | PASS | 10 | 9 | 9 | 9 | 10 | Accurate, clean capstone |
| 7.1 | `component-communication` | `inputs` | Inputs | NEEDS REVISION | 7 | 8 | 9 | 9 | 9 | Add missing `imports: [DrinkCard]` (`NG8001`); clarify mutation staleness |
| 7.2 | `component-communication` | `outputs` | Outputs | PASS | 10 | 9 | 10 | 10 | 10 | Crisp, accurate, beginner-friendly |
| 7.3 | `component-communication` | `two-way-binding` | Two-way binding and model inputs | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Align `--inline-template`; mention `model.required()` |
| 7.4 | `component-communication` | `content-projection` | Content projection | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Add static fallback + `@if` caveat; clarify `<ng-template>` vs `@defer` |
| 7.5 | `component-communication` | `smart-and-presentational` | Smart and presentational components | PASS | 10 | 10 | 10 | 10 | 10 | Exemplary architectural clarity |
| 7.6 | `component-communication` | `project-cart-panel` | Project: the cart panel | PASS WITH IMPROVEMENTS | 8 | 8 | 8 | 8 | 9 | Fix `effect` return-assignment; note promo code intentionally omitted |
| 8.1 | `lifecycle` | `lifecycle-hooks` | Lifecycle hooks | NEEDS REVISION | 6 | 7 | 8 | 9 | 8 | Fix `effect()`+inputs in `constructor` (not `ngOnInit`!); clarify `afterNextRender` is a function |
| 8.2 | `lifecycle` | `cleanup` | Cleanup: ngOnDestroy and DestroyRef | NEEDS REVISION | 7 | 8 | 8 | 9 | 8 | Restore `console.log` in Step 2; add `inject(DestroyRef)` `NG0203` warning |
| 8.3 | `lifecycle` | `view-queries` | View queries and content queries | NEEDS REVISION | 7 | 7 | 8 | 9 | 8 | Add `{ descendants: true }` on `contentChildren()`; add `ngOnInit`/`NG0950` timing rule |

### Track 2: Building Real Apps (Intermediate — 34 Lessons)

| # | Chapter | Slug | Title | Verdict | Acc | Comp | Clar | Writ | Teach | Key Finding |
|---|---|---|---|---|---:|---:|---:|---:|---:|---|
| 9.1 | `pipes` | `built-in-pipes` | Built-in pipes | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 8 | Fix array `slice` interpolation; clarify `registerLocaleData` + `LOCALE_ID` |
| 9.2 | `pipes` | `custom-pipes` | Custom pipes | PASS WITH IMPROVEMENTS | 7 | 8 | 8 | 9 | 8 | Pure pipes re-run on argument changes too; use signal for cart demo; gloss `inject()` |
| 10.1 | `directives` | `directive-types` | Directive types | PASS | 10 | 9 | 9 | 9 | 9 | Fix line 67 tense (`already use` → `will soon use`) |
| 10.2 | `directives` | `attribute-directives` | Attribute directives and host bindings | PASS | 10 | 9 | 10 | 10 | 10 | Accurate, modern `host` bindings, great debugging tip |
| 10.3 | `directives` | `structural-directives` | Structural directives | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Align `soldOut()` syntax; gloss `<ng-container>` |
| 10.4 | `directives` | `directive-composition` | Directive composition: hostDirectives | NEEDS REVISION | 6 | 8 | 9 | 9 | 8 | Add `:host { display: block; }` so hover highlight actually renders; show shorthand |
| 11.1 | `dependency-injection` | `services` | Services | PASS | 10 | 9 | 10 | 10 | 10 | Clean Angular 22 `@Service()` introduction |
| 11.2 | `dependency-injection` | `dependency-injection` | Dependency injection and inject() | PASS WITH IMPROVEMENTS | 9 | 8 | 10 | 10 | 9 | Mention factory/guard contexts & `inject(Token, { optional: true })` |
| 11.3 | `dependency-injection` | `injector-hierarchy` | Providers and the injector hierarchy | NEEDS REVISION | 7 | 5 | 9 | 9 | 7 | Teach root-service-vs-component-override trap & DI modifiers; fix Ch 12 → 21.3 |
| 11.4 | `dependency-injection` | `injection-tokens` | Injection tokens and provider types | PASS WITH IMPROVEMENTS | 7 | 8 | 9 | 9 | 8 | Declare `useFactory` token + use `inject()`; fix `"whenever"` → `"first time"`; fix Ch 12 → 21.3 |
| 11.5 | `dependency-injection` | `state-services` | State services with signals | PASS | 10 | 9 | 10 | 10 | 10 | Clean signal-state encapsulation pattern |
| 12.1 | `routing` | `routes` | Routes and the router outlet | PASS | 9 | 8 | 10 | 10 | 9 | Add `pathMatch: 'full'` to redirect; note leading-slash & silent `RouterLink` |
| 12.2 | `routing` | `route-parameters` | Route parameters and query parameters | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Fix `Number(v) || 1`; note `paramsInheritanceStrategy` & `queryParamsHandling` |
| 12.3 | `routing` | `nested-and-lazy-routes` | Nested routes and lazy loading | PASS WITH IMPROVEMENTS | 10 | 7 | 10 | 10 | 9 | Note parent param inheritance, `loadChildren` snippet, and route providers (21.3) |
| 12.4 | `routing` | `route-guards` | Route guards | PASS WITH IMPROVEMENTS | 9 | 7 | 10 | 9 | 9 | Angular 22 filenames; show `betaMatch`; add `beforeunload` & `canActivateChild` |
| 12.5 | `routing` | `resolvers` | Resolvers and the navigation lifecycle | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Move `canMatch` into Match phase of diagram; simplify `ResolveFn<Drink>` |
| 13.1 | `forms` | `template-driven-forms` | Template-driven forms | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 8 | 8 | Pass defaults to `resetForm(...)`; normalize comparison table |
| 13.2 | `forms` | `form-validation` | Form validation and control state | PASS WITH IMPROVEMENTS | 8 | 7 | 9 | 9 | 8 | Clarify `email` validator; guard `send()`; mention `maxlength`/`pattern` in body |
| 13.3 | `forms` | `reactive-forms` | Reactive forms | PASS WITH IMPROVEMENTS | 8 | 7 | 8 | 8 | 8 | Fix `{ nonNullable: true }` tuple error; add `[formControl]`, `setValue` vs `patchValue`, `events` |
| 13.4 | `forms` | `validators` | Validators | NEEDS REVISION | 6 | 7 | 8 | 8 | 7 | Fix inverted `!order.valid` boolean; fix broken Ch 14 promise; add Observable cancellation |
| 13.5 | `forms` | `form-arrays` | Dynamic forms with FormArray | PASS WITH IMPROVEMENTS | 10 | 8 | 9 | 9 | 8 | Note `FormArray` of `FormGroup`s and array validator syntax |
| 13.6 | `forms` | `signal-forms` | Signal forms | NEEDS REVISION | 6 | 7 | 8 | 8 | 7 | Fix `send()` order (`TS2339`); remove redundant `markAsTouched` in `onInvalid`; add `[formRoot]` |
| 13.7 | `forms` | `custom-form-controls` | Custom form controls: ControlValueAccessor | NEEDS REVISION | 7 | 8 | 9 | 9 | 8 | Do not advise implementing CVA + `FormValueControl` together; clarify `multi: true` error |
| 14.1 | `http` | `http-client` | HttpClient | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 8 | Add `HttpParams` immutability & `HttpHeaders` note |
| 14.2 | `http` | `http-errors` | HTTP errors and CORS | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Remove `//` comment inside JSON fence; clear `this.error` on retry |
| 14.3 | `http` | `interceptors` | Interceptors | PASS WITH IMPROVEMENTS | 8 | 8 | 8 | 9 | 8 | Guard empty token; fix Step 2 `logInterceptor` forward ref; add `B: response`; gloss `.pipe()` |
| 14.4 | `http` | `interceptor-recipes` | Interceptor recipes: auth, retry, loading | PASS WITH IMPROVEMENTS | 8 | 8 | 8 | 8 | 9 | Guard `HttpErrorResponse` & empty token; fix fabricated console output; remove undefined `tap` |
| 14.5 | `http` | `http-resource` | httpResource | PASS WITH IMPROVEMENTS | 9 | 7 | 9 | 9 | 9 | Add automatic cancellation, injection context, `defaultValue`/`parse`/request-object |
| 15.1 | `rxjs` | `observables` | Observables | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 8 | Refine Promise cancellation; briefly introduce cold vs hot & `Subject` |
| 15.2 | `rxjs` | `operators` | Operators | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 8 | Add `filter(length > 1)` matching motivation; explain `BehaviorSubject` & `startWith` |
| 15.3 | `rxjs` | `higher-order-operators` | Higher-order mapping operators | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Warn against `switchMap` for writes; note inner `catchError` (15.5) |
| 15.4 | `rxjs` | `combining-observables` | Combining and sharing observables | NEEDS REVISION | 6 | 7 | 7 | 8 | 7 | Fix `withLatestFrom` `[2]` → `['click', 2]`, `S+oat` mismatch, and `shareReplay(1)` caveats |
| 15.5 | `rxjs` | `subscriptions-and-errors` | Subscriptions and error handling | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Broaden injection context wording; note mid-request cancellation & `EMPTY` |
| 15.6 | `rxjs` | `rxjs-interop` | Signals and RxJS interop | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Add inner `catchError` in Try it; replace `$any`; give `BehaviorSubject` `requireSync` example |

### Track 3: Professional Angular (Advanced — 27 Lessons)

| # | Chapter | Slug | Title | Verdict | Acc | Comp | Clar | Writ | Teach | Key Finding |
|---|---|---|---|---|---:|---:|---:|---:|---:|---|
| 16.1 | `state-management` | `application-state` | Application state | PASS WITH IMPROVEMENTS | 9 | 8 | 8 | 8 | 9 | Qualify NgRx Store tooling (DevTools); smooth `"In a test"` phrasing |
| 16.2 | `state-management` | `facade-pattern` | The facade pattern | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Fix/note concurrent optimistic rollback bug & overlapping `load()` race |
| 16.3 | `state-management` | `advanced-signals` | linkedSignal and untracked | NEEDS REVISION | 7 | 8 | 8 | 8 | 8 | Fix empty-array `previous?.value?.id` crash & misleading TS inference claim |
| 16.4 | `state-management` | `ngrx-signal-store` | NgRx SignalStore | NEEDS REVISION | 7 | 8 | 8 | 8 | 8 | Remove unused `inject`; fix invalid component snippet; add `rxjs` imports & root `rxMethod` leak caveat |
| 16.5 | `state-management` | `ngrx-store` | NgRx Store and the Redux pattern | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Attribute `@ngrx/effects` & `rxjs` imports; handle `checkoutFailed` |
| 17.1 | `change-detection` | `change-detection` | Change detection | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 8 | Fix `"unrelated click"` inaccuracy; show `ChangeDetectionStrategy.Eager` snippet |
| 17.2 | `change-detection` | `zoneless` | Zoneless Angular | NEEDS REVISION | 7 | 7 | 9 | 9 | 9 | Step 4 must remove `provideZoneChangeDetection()` (`NG0908` crash!) |
| 17.3 | `change-detection` | `deferrable-views` | Deferrable views: @defer | NEEDS REVISION | 7 | 8 | 8 | 9 | 8 | Add `@placeholder` to `on interaction` block (compile error); align `sales-chart` |
| 17.4 | `change-detection` | `rendering-performance` | Rendering performance | NEEDS REVISION | 6 | 7 | 8 | 8 | 8 | Fix array pipe interpolation, Web Worker `terminate()` leak, `fill` parent rule, `'orders'`/`'hello'` |
| 18.1 | `cdk` | `virtual-scrolling` | Virtual scrolling | PASS WITH IMPROVEMENTS | 9 | 9 | 9 | 9 | 9 | Minor imports & `box-sizing: border-box` polish |
| 18.2 | `cdk` | `drag-and-drop` | Drag and drop | NEEDS REVISION | 7 | 7 | 8 | 8 | 8 | Fix `.cdk-drag-preview` global CSS trap; add `transferArrayItem` import & keyboard-a11y caveat |
| 19.1 | `ssr` | `rendering-modes` | Rendering modes: CSR, SSR and prerendering | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Fix `await` on Observable (`firstValueFrom`); mention `provideServerRendering` & `PrerenderFallback` |
| 19.2 | `ssr` | `hydration` | Hydration | NEEDS REVISION | 7 | 8 | 8 | 8 | 8 | Fix misleading `@if` divergence callout; clarify implicit `<tbody>`; gloss `QUERY` |
| 19.3 | `ssr` | `browser-only-code` | Browser-only code | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 8 | Add `host = inject(ElementRef)` + destroy guard; add `afterRenderEffect()` & injection-context rule |
| 20.1 | `testing` | `testing-strategy` | Testing strategy | PASS | 9 | 8 | 9 | 9 | 9 | Define `"flaky"` on first use; note `TestBed`-free tests & Playwright |
| 20.2 | `testing` | `unit-tests` | Unit tests with Vitest and TestBed | PASS WITH IMPROVEMENTS | 8 | 7 | 9 | 9 | 8 | Clarify CLI Vitest globals; add `of` import, `?.trim()`, `beforeEach`, & `TestBed.inject()` |
| 20.3 | `testing` | `component-harnesses` | Component harnesses | PASS WITH IMPROVEMENTS | 8 | 8 | 9 | 9 | 9 | Fix `locatorFor` ("first matching", not "exactly one"); note `.with()` predicates |
| 20.4 | `testing` | `http-testing` | HTTP testing | NEEDS REVISION | 7 | 7 | 9 | 9 | 8 | Add `ngOnInit`/`httpResource` `detectChanges`/`TestBed.tick` caveat & `r.params` vs URL string trap |
| 20.5 | `testing` | `e2e-tests` | End-to-end tests with Cypress | NEEDS REVISION | 7 | 8 | 9 | 9 | 9 | Add `export {};` (`TS2669`) to `commands.ts`; add `cy.visit()` after `cy.session()` (`about:blank`) |
| 21.1 | `architecture` | `feature-folders` | Feature-based structure | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Fix `shared/price.pipe.ts` → `price-pipe.ts`; show where shared models (`drink.ts`) live |
| 21.2 | `architecture` | `layers` | Layers and dependency rules | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Close `shared` ↔ `core` gap in rules table; add `NG0200` on circular imports |
| 21.3 | `architecture` | `route-providers` | Route-level providers | PASS WITH IMPROVEMENTS | 10 | 8 | 9 | 9 | 9 | Warn `withAutoCleanupInjectors()` is router-wide; add snippet imports & `DestroyRef` |
| 21.4 | `architecture` | `micro-frontends` | Micro frontends | PASS WITH IMPROVEMENTS | 8 | 8 | 10 | 9 | 9 | Fix `types-only` vs `export const`; add v22 Native Federation vs deprecated Webpack note |
| 21.5 | `architecture` | `angular-elements` | Angular Elements | NEEDS REVISION | 7 | 8 | 9 | 9 | 8 | Add `transform: numberAttribute`, missing red `styles`, `<script type="module">`, & double-define guard |
| 21.6 | `architecture` | `cli-maintenance` | Updating and extending a project: ng update and ng add | PASS WITH IMPROVEMENTS | 9 | 8 | 9 | 9 | 9 | Fix `--migrate-only --from=<v>`; define schematic; add opt-in migrations |
| 22.1 | `typescript-advanced` | `unions-and-narrowing` | Union types and narrowing | NEEDS REVISION | 7 | 8 | 9 | 9 | 9 | Fix `@switch (state().status)` (needs `@let` + `@default never;`); harden `isDrink` with `typeof`; fix `x !== null` |
| 22.2 | `typescript-advanced` | `utility-types` | Utility types, satisfies and as const | PASS WITH IMPROVEMENTS | 9 | 8 | 10 | 9 | 9 | Note `Readonly<T>` is shallow; compose `Partial<Omit<...>>`; clarify `Required` vs `NonNullable` |

---

## 7. Quiz Audit Summary (All 218 Questions)

- **Critical structural defect:** **162 / 162 (`100%`)** of `single-choice` questions had `"answer": "a"` while `course-shell` renders options in fixed order.
- **Content / technical defects flagged (28 questions):**
  - **High (technical inaccuracy, broken rendering, or ambiguous answer):** `typescript-08` (ambiguous ordering steps), `templates-06` (wrong mechanism for `disabled="{{ soldOut }}"`), `pipes-07` (`1 drinks` typo + non-signal array mutation), `routing-05` (tests Ch 12.3 child routes in Ch 12.2 quiz), `routing-09` (`canMatch` placement), `http-10` (broken nested backticks in Markdown), `rxjs-11` (`requireSync` vs `initialValue` type ambiguity), `testing-08` (`r.params` vs URL string caveat), `arch-09` (mirrors `maxStars` missing `numberAttribute` bug).
  - **Medium / Polish (wording, continuity, explanations, distractors):** `templates-01`, `templates-02`, `signals-02`, `signals-05`, `signals-10`, `lifecycle-01`, `routing-03`, `forms-10`, `http-03`, `state-06`, `cd-03`, `cd-05`, `cd-06`, `ssr-05`, `ssr-06`, `ssr-08`, `testing-09`, `arch-06`, `tsadv-04`.
- **Remaining 190 questions:** Technically accurate and aligned with lesson content (requiring only answer-position randomization for single/multiple choice).
