# React Deep-Dive Roadmap

Backbone: **Namaste React** (Akshay Saini) + **react.dev** + internals resources.
Proper start: **Jan 1, 2027** (~12 weeks). Light start before Dec 23; vacation Dec 24 – Jan 1.

Workflow: watch the episode → build in the practice app → ask doubts in chat → answers go to [INTERVIEW-NOTES.md](INTERVIEW-NOTES.md).

---

## Phase 0 — Warm-up (now → Dec 23, light)
- [ ] Closures (critical for hooks / stale closures)
- [ ] Reference vs value equality
- [ ] Immutable updates (spread, `structuredClone`)
- [ ] Event loop & microtasks
- [ ] ES modules
- [ ] Namaste React: first 3–4 episodes
- [ ] react.dev Learn: "Describing the UI"
- [ ] react.dev Learn: "Adding Interactivity"

## Phase 1 — Core mental model (Weeks 1–3)
- [ ] JSX → `React.createElement` → element objects; element vs component vs instance
- [ ] What triggers a render; render phase vs commit phase
- [ ] State as a snapshot; batching; functional updates
- [ ] Keys & reconciliation (why index keys break)
- [ ] `useEffect` deep: deps, cleanup timing, fetch race conditions
- [ ] `useRef`, controlled vs uncontrolled forms
- [ ] Lifting state up; custom hooks
- [ ] Read: "You Might Not Need an Effect" (react.dev)
- [ ] Read: "A Complete Guide to useEffect" (Dan Abramov, overreacted.io)

## Phase 2 — Internals (Weeks 4–6)
- [ ] Fiber architecture: fiber tree, `current` vs `workInProgress`, work loop
- [ ] Hooks as a linked list on the fiber → why Rules of Hooks exist
- [ ] Reconciliation diffing heuristics (type + key, O(n))
- [ ] Concurrent rendering: lanes, `useTransition`, `useDeferredValue`
- [ ] Suspense (throwing promises)
- [ ] `useEffect` vs `useLayoutEffect` vs browser paint
- [ ] Synthetic events & root delegation
- [ ] StrictMode double invocation
- [ ] Build: "Build Your Own React" (pomb.us)
- [ ] Read: JSer.dev "React Internals Deep Dive"
- [ ] Skim source: `ReactFiberHooks.js`, `ReactFiberWorkLoop.js`

## Phase 3 — Performance, patterns, ecosystem (Weeks 7–8)
- [ ] `memo` / `useMemo` / `useCallback`: when they help, when they don't
- [ ] Read: "Before You memo()" (Dan Abramov)
- [ ] React Compiler
- [ ] Context re-render problem; state colocation; composition via `children`
- [ ] Compound components, render props, HOCs, error boundaries, portals
- [ ] Redux Toolkit, Zustand, TanStack Query
- [ ] TypeScript with React
- [ ] React Testing Library + Vitest
- [ ] React DevTools Profiler

## Phase 4 — React 19 + Next.js (Weeks 9–11)
- [ ] `use()`, Actions, `useActionState`, `useOptimistic`, `useFormStatus`, ref as prop
- [ ] Server Components: RSC payload, `"use client"` boundary
- [ ] Next.js App Router: layouts, streaming SSR, hydration, Server Actions
- [ ] Next.js caching layers, middleware
- [ ] CSR vs SSR vs SSG vs ISR vs streaming (tie to TTFB / FCP / LCP / INP)

## Phase 5 — Interview mode (Week 12+)
Machine coding:
- [ ] Autocomplete (debounce + cache)
- [ ] Infinite scroll
- [ ] Nested comments
- [ ] File explorer
- [ ] OTP input
- [ ] Virtualized list
- [ ] Tic-tac-toe
- [ ] Pagination
- [ ] Modal with focus trap

From scratch:
- [ ] Mini `useState`
- [ ] `useDebounce`
- [ ] `useFetch` with abort
- [ ] Tiny store with `useSyncExternalStore`

- [ ] Mock interviews in chat
- [ ] (Optional) Nest.js — backend, Angular-style DI/decorators
