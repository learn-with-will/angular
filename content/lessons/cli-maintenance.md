---
slug: cli-maintenance
title: "Updating and extending a project: ng update and ng add"
topic: architecture
kind: task
summary: "Keep an Angular project current with ng update and its automatic migrations, and add libraries with ng add, which installs and configures them in one step."
goal: "Check for updates, update Angular one major version at a time with migrations, and add a library with ng add."
requires: [angular-elements]
aliases: [ng-update-and-add]
api: ["ng update", "ng add"]
tags: [cli, maintenance, tooling]
related: [angular-cli, project-structure]
---
## Why you need it

> **Key idea:** `ng update` changes your **packages and your code**; `ng add` **installs and sets up** a library.

Angular releases a new major version about every six months. Each one may rename an API or change a
default. Updating by hand means reading release notes and editing dozens of files. `ng update` does the
editing for you: it updates the packages and runs **migrations**, small programs that rewrite your code
to the new API. Adding a library has the same problem in reverse, and `ng add` solves it.

> **Migration:** a script shipped with a package that changes your project's code when you update to a
> new version, for example replacing a deprecated function with its successor.

## Try it

Check what can be updated:

```bash
# in the project folder
ng update
```

**Result:** in an up-to-date project the command printed:

```text
Using package manager: npm
Collecting installed dependencies...
Found 20 dependencies.
We analyzed your package.json and everything seems to be in order. Good work!
```

When updates exist, it lists each package with the command to update it.

## Updating Angular

> **Key idea:** update **one major version at a time**, with a **clean** working tree, and review what the migrations changed.

```bash
# commit first, then:
ng update @angular/core @angular/cli
```

The steps that work well:

1. Commit everything. With uncommitted files in the working tree, `ng update` stops with *Repository is
   not clean. Please commit or stash any changes before updating.* A clean tree also lets you review
   exactly what it changed.
2. Update the Angular packages one major version at a time, for example 21 to 22, not 20 to 22.
3. Read the changes the migrations made with `git diff`, build, and run the tests.
4. Update other Angular libraries, such as `@angular/cdk` or NgRx, to their matching versions.

The interactive guide at **update.angular.dev** lists the required Node.js version and manual steps for
each pair of versions.

| Option | What it does |
|---|---|
| `--create-commits` | commits each update and migration separately |
| `--next` | uses pre-release versions |
| `--force` | ignores peer dependency mismatches; use with care |
| `--migrate-only --from=21` | runs migrations for one package from the given version (`--from` is required) without changing package versions |

> **You might think:** `npm install @angular/core@latest` does the same as `ng update`.
>
> **Actually:** npm only changes the package. It does not run the migrations, so code that used a renamed
> or removed API is left for you to find.

## Adding a library

> **Key idea:** `ng add` = **install** + run the library's **setup** schematic (a code-generation script shipped with the library).

```bash
# in the project folder
ng add @angular/material
```

`ng add` installs the package, then runs the library's own setup. For Angular Material that means
asking for a theme and adding the setup to your project. Libraries that support `ng add` document it;
for others, use `npm install` and follow their guide.

| Option | What it does |
|---|---|
| `--dry-run` (`-d`) | shows what would change, without writing files |
| `--defaults` | accepts the default answers |
| `--skip-confirmation` | installs without asking first |

Run `ng add` with `--dry-run` first when you want to see which files it will touch.

## Staying current

- Update soon after each major release, when the jump is small and the migrations are fresh.
- Run Angular's opt-in migrations to modernize older code automatically—such as
  `ng generate @angular/core:signal-input-migration`, `ng generate @angular/core:control-flow`, and
  migrating off the deprecated Angular 22 Webpack builder to `@angular/build:application`
  (`ng update @angular/cli --name use-application-builder`).
- Fix deprecation warnings as they appear: they become errors in a later version.
- Keep tests running in CI, so an update that breaks something is caught at once.

## Common mistakes

- **"Repository is not clean".** `ng update` found uncommitted changes. Commit them, or pass
  `--allow-dirty` if you must.
- **Jumping several major versions at once.** Angular supports updating one major version at a time,
  with the migrations for that step. Repeat the update for each version.
- **Using npm alone to update Angular.** Code migrations are skipped. Use `ng update`.
- **Library versions left behind.** A library built for the previous Angular version can fail npm's peer
  dependency check, or break at runtime. Update Angular libraries together with Angular.

## Recap

- `ng update` lists updates; `ng update @angular/core @angular/cli` updates and runs migrations.
- Commit first, update one major version at a time, and review the diff.
- `ng add <package>` installs a library and runs its setup; `--dry-run` previews it.
- update.angular.dev lists the manual steps between versions.

**You have finished application architecture.** Next, chapter 22 covers advanced TypeScript.
