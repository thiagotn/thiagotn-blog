---
title: "Summary: How I fixed 55 bugs in a week by making my monorepo more agent friendly (Takuya Matsuyama / craftzdog)"
date: 2026-12-19
description: "Summary of Takuya Matsuyama's (craftzdog) vlog: restructuring the Inkdrop monorepo so AI agents copy good patterns instead of bad ones — and how strict lint rules became a bug-finding machine."
tags: ["engineering", "ai", "agents", "architecture"]
---

> *Summary of Takuya Matsuyama's vlog, known as craftzdog — solo developer of Inkdrop, a Markdown note-taking app for Electron and React Native. In the video, he shares how he restructured his monorepo so his AI agents copy good patterns instead of bad ones, and how strict lint rules became a bug-finding machine — 55 bugs, all written by him by hand. The video was published on December 14, 2026.*

---

In his previous video, Takuya migrated 39 repositories into a monorepo to boost his agentic coding. It worked so well that he decided to go further: restructure the entire monorepo so his AI agents **copy good patterns instead of bad ones**. Along the way, 55 bugs surfaced and got fixed — all written by him by hand.

## The problem: agents that repeat the same mistakes

After the monorepo migration, Takuya noticed that reviewing AI-generated code was eating a lot of time. His agents kept making the same missteps:

- Inserting comments justifying their changes, which were boring and useless
- Patching the wrong files just to reach the goal
- Going with local minimum solutions instead of thinking broadly across the whole project structure

He tried writing more rules for his agents, but it didn't solve the issues. Then he watched a talk by Lauren Tan (poteto), *"All Code Is Slop (Except Mine)"* — the same talk [I already summarized here on the blog](/en/posts/resumo-confiar-agents-ia-codigo-lauren-tan/).

## The inspiration: your codebase is the agent's memory

Lauren's key point: **your codebase is one of the largest inputs for agents**. It works as their memory. If the codebase has bad patterns, the next agent will replicate them — because they look like the established pattern. Code arrives so fast now that it grows like something organic. She calls this *organic architecture*.

Her practical recommendation: whenever you correct your agent, make it a **deterministic check** — a lint rule — instead of adding another line to your rules or your AGENTS.md.

> "If the codebase has bad pattern, the next agent will replicate it. Because it looks like the established pattern."

Takuya also got Claude Ultra free for six months through Anthropic's *Claude for Open Source* program, thanks to his OSS activity. This let him use Claude Sonnet without worrying about the token allowance — the perfect time to try Lauren's principles.

## Restructuring directories: structure as context

Directory structure is a form of context. Takuya reads a directory name as the scope or role of the code in it — and AI agents read it that way too. Lauren's principle is to **group code by features and layers**, not by generic categories like `utils` and `modules`.

Takuya fixed two main things:

### 1. Import boundaries

The main process and the renderer can no longer import each other. That is prohibited, and lint reports it if they do. Every IPC (internal process call) channel is now typed against a shared contract. And only the main process writes the config file.

### 2. Desktop app layout

| Before | After |
|---|---|
| Grouped by kind (components, hooks, actions separate) | Grouped by feature |
| Imports scattered | Import only via `index.ts` |
| Implicit boundaries | Explicit and enforced boundaries |

Each feature folder holds its own components, hooks, actions, reducers, command handlers, and tests. The rest of the app imports everything only through the feature's `index.ts`. He applied the same pattern to the mobile app and the web editor — all three apps share one shape.

While restructuring, he found many illegal imports that crossed the boundaries. This was the bad pattern he had made himself.

## The realization: I was doing the same as my agents

While restructuring, Takuya realized something uncomfortable: **he had been working just like his agents**.

When he started Inkdrop, he forked the Atom editor — a mature open-source project. It was his first time building an Electron app and he didn't know the patterns, so he blindly followed Atom's directory structure and coding patterns, assuming they were best practices.

It worked for a while. But as the app grew, those patterns no longer fit. One directory ended up with hundreds of flat files, many with the `-utils` suffix, hiding the scope and role of the code — for him and for agents alike.

> "I did with Atom's code exactly what my agents do with mine. I followed whatever pattern was already there without asking whether it still fit."

This realization changed how he saw the problem. Agents aren't being lazy — they're doing exactly what every developer does when inheriting a codebase: following the existing pattern.

## Strict lint as guardrail and bug finder

Takuya adopted the `@nkzw/oxlint-config` by Christoph Nakazawa — creator of Jest, Yarn, React Native, and Metro, now at VoidZero. It's an *anti-slop* config: strict rules so agents can't make silly mistakes, with attention to performance.

Adoption wasn't trivial. Initially, it reported **11,589 findings across 2,422 files**. But it already paid off:

- `rules-of-hooks` alone found **18 real bugs** — hooks called after an early return or inside a loop
- Refactoring business logic with agents to satisfy new lint rules required revisiting the current design and flow

The `react-hooks/exhaustive-deps` rule was especially productive. It requires every dependency of `useEffect` to be listed — adding one changes when the effect runs. Before each fix, his agents wrote **component tests against the old code**. None of these projects had component tests before.

### 55 bugs — all mine

Those tests found far more bugs than the rule itself. **55 bugs fixed so far**, each with a test that failed first. Concrete example: the editor's search bar subscribed on every effect run and never unsubscribed — a single "find next" jumped over several matches. A basic mistake.

> "These bugs were all written by me by hand. Yeah, I'm not perfect."

He expects to find more bugs before the work is finished — 13 bugs on mobile are already pinned by tests, waiting for fixes.

## Why tests became economically viable

Takuya hadn't been writing unit tests except for critical parts (data store and authentication). As a solo developer, it was economically impossible. But now agents write code at drastically fast speed — almost like managing a team at a company in the pre-AI era.

> "This scale can't be managed without thorough unit tests for every module, including the UI components."

The equation shifted: the cost of writing tests is no longer the bottleneck because agents write them. The cost of *not* having tests increased because the speed of code generation makes regressions far more likely.

## What didn't go smoothly

Not everything worked without friction:

- **Automatic fixers aren't always safe** — sometimes they apply fixes that break other things
- **Mass moves conflict with open branches** — reorganizing directories with PRs in flight causes conflicts
- **Require cycles on mobile** — circular dependencies that only surface after restructuring
- **Verification lags behind the code** — tests and checks can't keep up with generation speed

Lauren Tan said in another talk: *"It's not really a secret. It's a lot of hard work."* Takuya confirms — there was no shortcut.

## The shift in the engineering task

For Takuya, the engineering task has changed in nature:

> "From improving code by hand to building high trust with agents through tools and design."

It's no longer about improving code manually, but about **building high trust with agents through tools and design**. The new structure and boundaries made his codebase something he's happy for an agent to copy. The stricter lint rules turned out to be a bug finder — because they forced tests into code that never had any.

As a next step, he's eager to add more *runtime verification*. He closes with direct advice:

> "If your agents keep making the same mistakes, I hope this helps you look at your codebase first."

---

*Source: [How I fixed 55 bugs in a week by making my monorepo more agent friendly](https://www.youtube.com/watch?v=32bQj6giCIg) — Takuya Matsuyama (craftzdog), published December 14, 2026. Companion blog post on [devas.life](https://www.devas.life/how-i-fixed-55-bugs-agent-friendly-monorepo/).*
