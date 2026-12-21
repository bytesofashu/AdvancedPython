# Python to Scale: resume & interview kit

Everything below is written to be true of the project as built. Edit freely, but keep any numbers you add honest (for example, real visitor counts or GitHub stars once you have them).

---

## One-line summary

> Interactive web guide to advanced Python engineering with 16 chapters, 16 live simulations and in-browser Python execution via WebAssembly.

## Resume bullets

Pick 2–3. Each one leads with what you built and ends with why it matters.

**Projects section, general**

- Designed and built **Python to Scale**, an interactive learning product covering advanced Python (memory model, asyncio, the GIL, zero-copy I/O, resilience patterns) across 16 chapters, 16 custom simulations and 32 graded assessments.
- Integrated **Pyodide (CPython compiled to WebAssembly)** so every code example runs in the browser with no server, lazy-loading the ~10 MB runtime on first use to keep initial page load small.
- Architected a **zero-dependency single-file app** with a data-driven content model, hash-based routing, and a simulation registry whose lifecycle contexts dispose timers on navigation, preventing animation and memory leaks.
- Shipped production polish: responsive mobile layout, dark mode, keyboard navigation, ARIA live regions, reduced-motion support, progress persistence and a printable completion certificate.

**For backend / Python roles** (emphasize the domain knowledge)

- Authored 16 production-incident case studies with runnable fixes covering reference-count leaks, N+1 queries, retry storms, GIL contention, unbounded caches and SIGTERM handling in containers.
- Built visual models of CPython internals, including a bytecode stack-machine stepper showing PEP 659 specialization and an event-loop Gantt chart contrasting blocking calls with `await`.

**For frontend / full-stack roles** (emphasize the engineering)

- Implemented 16 interactive simulations in vanilla JavaScript and Canvas (Gantt timelines, AST tree visualizer with a hand-written parser, LRU cache, request waterfall) with no framework.
- Delivered an accessible, responsive SPA in a single static file deployable to any host, with persistent progress via `localStorage` and print-optimized certificate output.

## Short project description (portfolio site / LinkedIn "Projects")

> **Python to Scale** turns advanced Python concepts into things you can see and play with. Each of its 16 chapters opens with a real production incident, explains the idea with an everyday analogy, then lets you run a live simulation: watch a memory leak grow, see the event loop freeze on a blocking call, or race a list scan against a hash lookup. Every example runs as real Python in the browser through WebAssembly. Built as a single dependency-free HTML file.
>
> Tech: JavaScript, HTML, CSS, Canvas, Pyodide/WebAssembly, localStorage. [Live demo] · [Source]

## LinkedIn post (optional)

> I built Python to Scale, a free interactive guide to the parts of Python that are hard to see: reference counting, the GIL, the asyncio event loop, zero-copy buffers, retry storms and graceful shutdown.
>
> Each chapter starts with a real production incident, explains it with an analogy, and gives you a simulation to play with. You can also run every code example in the browser, because it ships real CPython compiled to WebAssembly.
>
> It's one HTML file, no framework, no build step. Try it here: [link]. Feedback welcome!

---

## Interview talking points

Be ready to go one level deeper on any of these.

**"Walk me through the architecture."**
Content is data: each chapter is an object in a `CHAPTERS` array, and one template renders all of them. Simulations are registered in a `SIMS` map by name. A tiny hash router picks a view (home, about, certificate or a chapter). State lives in one object and is persisted to `localStorage`.

**"What was the hardest bug?"**
Timer leaks. Each simulation uses `setInterval`/`setTimeout`, and navigating to another chapter left old timers firing against detached DOM. The fix was a per-render context object (`makeCtx`) that records every timer it creates; the router calls `dispose()` before rendering the next view.

**"Why no framework?"**
The goal was a file that opens from disk, deploys anywhere and has zero dependencies to update. The UI is mostly static templates plus small, self-contained widgets, so a framework would add bundle size and build tooling without much benefit. I'd reach for one if the app needed shared component state across many views or a team contributing to it.

**"How does in-browser Python work?"**
Pyodide is CPython compiled to WebAssembly. I load it lazily on the first Run click and cache the promise, resetting it on failure so the user can retry. One gotcha: the page already runs an event loop, so `asyncio.run(main())` fails; the runner rewrites a top-level `asyncio.run(x)` to `await x`. Threads and subprocesses aren't available, so the GIL and process-pool chapters use simulations instead.

**"How did you handle accessibility?"**
Keyboard navigation (arrow keys between chapters, focusable controls), visible focus rings, a skip link, `aria-live` regions for quiz feedback and simulation results, `aria-current` on the active chapter, `prefers-reduced-motion` support, and 44 px touch targets on coarse pointers.

**"What would you do next?"**
Split content into JSON files and add a small build step if the chapter count grew; add automated tests for each simulation; collect anonymous completion analytics; add a contribution guide so others can write chapters.

**Pick any chapter and explain the concept.** Know at least three cold. Good picks: the memory model (refcount leak), asyncio (blocking vs await), and resilience (backoff with jitter).

---

## Before you share it

- [ ] Edit the `SITE` config in `index.html` (name, role, GitHub, LinkedIn).
- [ ] Replace `Your Name` in the `<meta name="author">` tag and in `LICENSE`.
- [x] Deployed to GitHub Pages: https://bytesofashu.github.io/AdvancedPython/
- [ ] Take two screenshots (desktop home page and a chapter on mobile) for the README and your portfolio.
- [ ] Work through every chapter once yourself, so you can demo any of it live.
