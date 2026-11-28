# Angular Learn

The content of the Angular course at <https://learn-with-will.github.io/angular/>: **93 guided lessons** across **3 tracks and 22 chapters** (rebuilt for **Angular 22**, signals-first and zoneless), plus a bank of **218 quiz questions** and a beginner glossary.

This repository holds **content only**. The site itself (lesson reader, guided roadmap, quizzes, progress, optional sign-in) is the shared [course shell](https://github.com/learn-with-will/course-shell), which every course uses.

```text
course.json              name, tracks, lesson kinds, brand colours, home page copy, code languages
content/topics.json      the 22 chapters in roadmap order across 3 tracks
content/lessons/*.md     one guided lesson per file (concept, task, build, troubleshoot)
content/glossary.json    plain-English definitions for Foundations terms
content/images/*         screenshots used in lessons
quiz/questions.json      the 218-question bank
assets/favicon.ico
```

## Tracks

1. **Foundations** (Chapters 1–8, 32 lessons) — Angular CLI, TypeScript essentials, components, templates, control flow, signals, component communication, lifecycle, and four hands-on Café projects.
2. **Building real apps** (Chapters 9–15, 34 lessons) — Pipes, directives, services & DI, routing, forms (template-driven, reactive, and signal forms), HTTP (`HttpClient` and `httpResource`), and RxJS.
3. **Professional Angular** (Chapters 16–22, 27 lessons) — State management, change detection & zoneless performance, Angular CDK, SSR & hydration, testing (Vitest, harnesses, Cypress), architecture, and advanced TypeScript.

## Working on the course

Clone the shell next to this folder, then run its commands with this folder as the argument:

```bash
git clone https://github.com/learn-with-will/course-shell.git ../course-shell
cd ../course-shell
npm ci
npm run dev -- ../angular-pilot                 # live preview at http://localhost:4200
npm run validate -- ../angular-pilot --strict   # the check the deploy runs
npm run build -- ../angular-pilot               # production build
```

Node 22.18 or later is required.

## Adding or editing a lesson

1. Create or edit `content/lessons/<slug>.md` with guided front-matter (`slug`, `title`, `topic`, `kind`, `summary`, `goal`, `tags`, optional `requires`, `api`, `aliases`, `related`) and the required sections for its `kind` (`concept`, `task`, `build`, or `troubleshoot`).
2. Keep every code block at most 25 lines, `## Recap` at 3–6 bullets, and `## Common mistakes` at 1–5 bullets.
3. Register new slugs in `content/topics.json` and add matching questions to `quiz/questions.json`.
4. Run `npm run validate -- ../angular-pilot --strict` from `course-shell`.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which calls the shell's reusable workflow: it validates this course in strict mode, builds it with the latest shell, and publishes it to GitHub Pages.
