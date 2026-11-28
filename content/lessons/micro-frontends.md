---
slug: micro-frontends
title: "Micro frontends"
topic: architecture
kind: concept
summary: "When splitting one UI between teams that deploy separately is worth it, how to slice it, and the contract and versioned deploys that keep parts independent."
goal: "Decide whether micro frontends fit a project, slice them by business capability, and define a small contract with versioned deploys."
requires: [route-providers]
aliases: [micro-frontends-when, mfe-integration-contract]
api: []
tags: [architecture, micro-frontends]
related: [angular-elements, layers, feature-folders]
---
## Why you need it

> **Key idea:** micro frontends solve a **team** problem: several teams must **release independently**.

The café chain's app has grown: one team builds ordering, another loyalty points, a third the staff
tools. Each release needs all three teams to test together, so the fastest team waits for the slowest.
**Micro frontends** split the UI into parts that each team builds, tests and deploys on its own, and a
host page puts them together at runtime.

> **Micro frontend:** a part of a web UI that one team owns end to end and deploys separately; a host
> application loads the parts and composes them into one product.

## When they are worth it

> **Key idea:** choose them for **independent deploys**, not because they sound modern.

| Good reasons | Poor reasons |
|---|---|
| several teams must release on their own schedules | "it scales better" |
| a large product with clear business areas | one team of five developers |
| replacing a legacy app piece by piece | avoiding the work of a good folder structure |

The costs are real:

| Cost | What it looks like |
|---|---|
| duplicated code | each part may download its own copy of Angular |
| inconsistent UX | spacing, buttons and error messages differ between parts |
| integration work | contracts, versions, shared sign-in, routing between parts |
| operations | several pipelines, several versions in production, more ways to fail |

Try the cheaper option first: a **modular monolith**. One app, with feature folders (lesson 21.1),
enforced dependency rules (lesson 21.2) and lazy routes, gives most of the code isolation with none of
the runtime integration. Many teams that reach for micro frontends needed only that.

> **You might think:** micro frontends make each part faster to build.
>
> **Actually:** they make each part faster to **release** on its own. If every release still needs all
> teams to test together, you pay the costs without the benefit.

## Slicing

> **Key idea:** slice **vertically**, by business capability, so one team owns a whole user goal.

```tree
Host shell | routing, header, sign-in; loads the parts @primary
  [order] Ordering | team A: own repo, pipeline and deploys @green
  [loyalty] Loyalty points | team B @green
  [staff] Staff tools | team C @green
```

Each part owns its pages, logic and API calls. Slicing horizontally, for example one team for all
forms and another for all lists, recreates the problem: every feature needs every team.

## The contract

> **Key idea:** the parts share a **small, explicit** contract, and nothing else.

The host and a part are built separately, so the compiler cannot check that they still fit. Agree on a
contract and keep it small:

```typescript
// contracts/loyalty.ts: a tiny shared contract package both sides install
export interface LoyaltyWidgetInputs {
  customerId: string;
}

export interface PointsChangedDetail {
  points: number;
}

export const POINTS_CHANGED = 'points-changed';
```

| Part of the contract | Example |
|---|---|
| inputs the host passes | `customerId` |
| events the part sends | `points-changed` with `{ points }` |
| how it is loaded | a custom element tag (lesson 21.5) or a remote module |

The more state and behaviour the parts share, the less independent they are. Shared sign-in and a
shared design system are normal; shared stores between parts usually are not.

## Versioned deploys

> **Key idea:** deploy each release to a **new, unchanging URL**, and let the host choose the version.

```sequence
actor host: Host app
actor list: Version list
actor cdn: CDN @green
host -> list: which version of loyalty?
list --> host: 2.3.0
host -> cdn: load /loyalty/2.3.0/main.js
note cdn: never overwritten, cached for a long time
```

If every release overwrote `/loyalty/main.js`, browsers and CDNs could keep serving old copies, a broken
release would reach every host at once, and there would be nothing to roll back to. With versioned
URLs, rolling back means pointing the version list at the previous number. Unlike the versioned bundles
themselves, the version manifest (`host -> list`) must **not** be long-cached (serve it with
`Cache-Control: no-cache`), and contract changes should stay backward-compatible while old and new
releases overlap during rolling deploys.

Tools such as Module Federation or **Native Federation** load remote parts at runtime and share
libraries such as Angular between them. Because Angular 22 deprecated its Webpack builders in favor of
the esbuild-based `application` builder, Native Federation (built on standard ES modules and import
maps) is the natural Angular 22 fit over classic Webpack Module Federation. They help with loading; the
decisions above still have to be made by the teams.

## Common mistakes

- **One small team adopts micro frontends.** All the costs, none of the benefit. Use a modular monolith.
- **Horizontal slices.** Every feature needs several teams again. Slice by business capability.
- **Overwritten bundle URLs.** Caches serve mixed versions and rollbacks are impossible. Version every
  release.
- **A large shared store.** The parts cannot change independently. Keep the contract small.

## Recap

- Micro frontends let teams release parts of one UI independently, at a real cost.
- Prefer a modular monolith until independent deploys are truly needed.
- Slice by business capability, and keep a small typed contract of inputs and events.
- Deploy each release to a versioned, never-changing URL.

**You now know when to split a frontend.** Next, lesson 21.5 packages a component as a custom element.
