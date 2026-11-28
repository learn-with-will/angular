---
slug: layers
title: "Layers and dependency rules"
topic: architecture
kind: concept
summary: "Which code may import which: features depend on shared and core, never on each other; enforcing the rules, and the smells of a decaying architecture."
goal: "State the dependency rules for features, shared and core, fix an import that breaks them, and recognise common architecture smells."
requires: [feature-folders]
aliases: [dependency-rules, pitfall-architecture-smells]
api: []
tags: [architecture, dependencies]
related: [feature-folders, route-providers, facade-pattern]
---
## Why you need it

> **Key idea:** imports must point **one way**: from features **down** to shared and core.

Folders alone do not keep an app tidy. One day the ordering feature imports a component from the menu
feature, "just this once". Then menu imports a service from ordering. Now neither can change without
breaking the other, and neither can be loaded on its own. **Dependency rules** say which folder may
import from which, so this cannot happen quietly.

> **Dependency:** code that another piece of code imports and therefore needs. If A imports B, A
> depends on B.

## The rules

```flow
features: Features | menu, ordering, staff @blue
shared: shared | feature-free UI @green
core: core | app-wide services @amber
features -> shared: may import
features -> core: may import
```

| From | May import | Must not import |
|---|---|---|
| a feature | `shared`, `core`, libraries | another feature |
| `shared` | other `shared` code, libraries | any feature, `core` services/state |
| `core` | libraries, its own files | any feature, `shared` UI |

Why forbid feature-to-feature imports?

- **Coupling:** a change inside one feature breaks another.
- **Bundles:** a static import pulls one feature's code into the other's lazy chunk.
- **Ownership:** a team cannot change "its" feature without asking another team.

## When two features need the same thing

> **Key idea:** shared code moves **down** a layer; features **cooperate** through core, not imports.

The ordering page needs the drink card from the menu feature.

| Option | Result |
|---|---|
| import `DrinkCard` from `menu/` | breaks the rule; ordering now depends on menu |
| copy the component | two copies drift apart |
| **move `DrinkCard` to `shared/`** | both features import it from below |

```typescript
// Before: src/app/ordering/order-summary.ts
import { DrinkCard } from '../menu/drink-card';
```

```typescript
// After: src/app/ordering/order-summary.ts
import { DrinkCard } from '../shared/drink-card';
```

For shared **state**, such as the cart that both menu and ordering use, put a facade or store in `core/`
(lesson 16.2). Features read it and call its methods; neither imports the other. To send the customer
from one feature to another, use routes, not imports.

## Enforcing the rules

> **Key idea:** a rule only code review remembers will be broken; let a **linter** check it.

Lint tools can fail the build when an import crosses a forbidden boundary. Common choices are
`eslint-plugin-boundaries`, Sheriff (`@softarc/sheriff-core`), and—in Nx workspaces—`@nx/enforce-module-boundaries`.
You describe the layers once, for example by folder, and every forbidden import becomes a lint error in
the editor and in CI.

## Architecture smells

> **Term:** an **architecture smell** is a sign that the structure is decaying, even if the app still works.

| Smell | Symptom | Fix |
|---|---|---|
| a feature imports another feature | changing one breaks the other | move the shared code down |
| `shared/` imports from a feature | a "shared" component needs a feature store | move it into that feature, or pass data by inputs |
| every page imported eagerly in `app.routes.ts` | one big initial bundle | lazy routes per feature (lesson 12.3) |
| per-feature state in `core/` | state leaks between features and never resets | provide it on the feature's route (lesson 21.3) |
| circular imports | odd `undefined` values at startup (or `NG0200: Circular dependency in DI`) | find the cycle and move the common part down |

> **You might think:** a `shared` component that injects the cart store is still shared, because two
> features use it.
>
> **Actually:** it now depends on the cart, so it can only be used where the cart exists. Give it
> inputs and outputs, and let each feature connect it to the cart.

## Common mistakes

- **"Just this once" imports between features.** They are never removed. Move the code to `shared`.
- **Rules written in a README only.** They drift. Enforce them with a lint rule.
- **Everything moved to `shared` to make the linter quiet.** `shared` then becomes a dumping ground. Only
  feature-free code belongs there.

## Recap

- Features may import `shared` and `core`; nothing imports a feature.
- Code two features need moves down a layer; shared state lives in a facade in `core`.
- Lint rules such as `eslint-plugin-boundaries` enforce the rules automatically.
- Watch for smells: sideways imports, smart "shared" code, eager routes, per-feature state in `core`.

**You can now keep dependencies pointing one way.** Next, lesson 21.3 scopes services to a feature.
