---
slug: feature-folders
title: "Feature-based structure"
topic: architecture
kind: concept
summary: "Organise an app by feature instead of by file type, with shared and core areas, so one change stays in one folder."
goal: "Explain why feature folders scale better than type folders, and sort a growing app into features, shared and core."
requires: [e2e-tests]
aliases: []
api: []
tags: [architecture, structure]
related: [layers, route-providers, project-structure]
---
## Why you need it

> **Key idea:** put files that **change together** in the **same folder**.

The café app started with folders named `components/`, `services/` and `models/`. Now it has 60
components. Adding a "seasonal drinks" feature means editing a component in one folder, a service in
another, a model in a third, and routes in a fourth. Nobody can tell which files belong to which part
of the app, or what is safe to delete. Organising by **feature** puts everything about seasonal drinks
in one place.

> **Feature:** a part of the app that serves one user goal, such as the menu, ordering or staff
> management.

## By type or by feature

```text
By type: one change touches four folders       By feature: one change stays in one folder
src/app/                                        src/app/
  components/                                     menu/
    menu-page.ts                                    menu-page.ts
    drink-card.ts                                   drink-card.ts
    order-form.ts                                   menu-api.ts
  services/                                         menu.routes.ts
    menu-api.ts                                   ordering/
    order-api.ts                                    order-form.ts
  models/                                           order-api.ts
    drink.ts                                        ordering.routes.ts
                                                  core/
                                                    models/drink.ts
```

| Question | By type | By feature |
|---|---|---|
| Where is everything about ordering? | spread over several folders | `ordering/` |
| Can I delete a feature safely? | hard to tell | delete one folder, and its route |
| Can a feature be lazy-loaded? | its files are mixed with others | yes: one `routes` file per folder |

Angular's own style guide recommends organising a project by feature areas, and avoiding folders that
group code by type.

## Shared and core

> **Key idea:** code used by **several** features goes **down** into `shared` or `core`.

Not everything belongs to one feature:

```tree
src/app
  [features] menu/, ordering/, staff/ | one folder per user goal @blue
  [shared] shared/ | reusable UI with no feature knowledge: buttons, price pipe @green
  [core] core/ | app-wide services created once: auth, error handling, HTTP setup @amber
```

| Folder | Contains | Example |
|---|---|---|
| a feature folder | pages, components, services, routes for one goal | `ordering/order-form.ts` |
| `shared/` | presentational components, pipes, directives used by several features | `shared/price-pipe.ts` |
| `core/` | app-wide services, setup, and shared domain models used across features | `core/auth.ts`, `core/models/drink.ts` |

A `shared` component takes data through inputs and reports through outputs (lesson 7.5). It never injects
a feature's store, because then it would belong to that feature. Domain models used by only one feature
stay inside that feature folder, while shared models such as `drink.ts` go in `core/models/` (or
`shared/models/`—pick one convention consistently). Larger apps with many features often group their
feature folders under `src/app/features/` to keep `src/app/` tidy.

## Inside a feature

Small features stay flat. When a feature grows, group it by **sub-feature**, still not by type:

```text
src/app/ordering/
  ordering.routes.ts
  cart/            cart-panel.ts, cart-store.ts
  checkout/        checkout-page.ts, payment-form.ts
  order-api.ts
```

Name files after what they are, as the CLI does: `cart-panel.ts` for the `CartPanel` component.

> **You might think:** feature folders are only for large apps.
>
> **Actually:** they cost nothing in a small app, and moving files later is the expensive part. Start
> with a folder per feature as soon as there are two features.

## A plan for moving

1. Make a folder for each feature, and move its pages and components there.
2. Move each service to the feature that uses it, or to `core/` if the whole app needs it once.
3. Move reusable UI to `shared/`, and remove any feature knowledge from it.
4. Give each feature a `routes` file and load it lazily (lesson 12.3).

## Common mistakes

- **A `shared/` folder that holds everything.** It becomes the old type folders again. Keep only truly
  reusable, feature-free code there.
- **A shared component injects a feature service.** It is not shared. Move it into the feature, or pass
  data through inputs.
- **Deep folder trees.** Five levels of folders slow everyone down. Keep features flat until they grow.

## Recap

- Organise by feature: everything one user goal needs lives in one folder.
- `shared/` holds feature-free UI; `core/` holds app-wide services created once.
- Each feature gets its own routes file, so it can be lazy-loaded.
- Start this way early; moving files later costs more.

**You now know where code goes.** Next, lesson 21.2 adds rules for which folder may import which.
