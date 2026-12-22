# 🐍 Python to Scale

> **Most Python tutorials stop right where production outages begin.**

**An interactive field guide to advanced Python engineering.** Sixteen chapters explain CPython internals, concurrency, performance, safety and production reliability through real incidents, plain-English analogies, live simulations and runnable in-browser Python.

**Live demo:** https://bytesofashu.github.io/AdvancedPython/

> Single HTML file · no framework · no build step · no sign-up

![Python to Scale](og-image.png)

🎬 **[Watch the 50-second demo](media/python-to-scale-launch.mp4)**: four real outages replayed in the live labs.

---

## Why I built it

Advanced Python behavior is invisible in ordinary code. You can't *see* a reference count, a GIL hand-off or a byte copy. Most learning material describes these in prose. Python to Scale makes each one visible: change a parameter, and watch memory, latency or throughput react.

## Features

| | |
|---|---|
| **16 chapters, 6 tracks** | From the memory model to zero-downtime deploys |
| **16 bespoke simulations** | Reference-count balloons, a descriptor lookup ladder, a Big-O race, a CPython stack-machine stepper, an event-loop Gantt chart, a GIL "talking stick" model, an AST allowlist inspector, an LRU cache playground, a retry-storm graph, a request waterfall and more |
| **Real Python in the browser** | Every example is editable and runs via [Pyodide](https://pyodide.org) (CPython compiled to WebAssembly), loaded only on first use |
| **Seven-layer chapters** | Field story → analogy theatre → live lab → execution trace → broken vs fixed → runnable code → quiz |
| **Gamified progress** | 32 graded questions, XP, mastery tracking and a printable certificate of completion |
| **Product polish** | Landing page, about page, cheat-sheet modal, shareable chapter URLs, dark mode, mobile layout, keyboard navigation, reduced-motion support |

## Curriculum

| Track | Chapters |
|---|---|
| 1 · Internals & Data Model | Memory model · Descriptors & metaclasses · Data structures & Big-O · Bytecode & PEP 659 |
| 2 · Streaming & Concurrency | Generators · Asyncio & the event loop · The GIL & Python 3.13t |
| 3 · Safety, Types & Resources | Closures & AST allowlists · Context managers · Protocols & variance |
| 4 · High-Performance Systems | Zero-copy I/O · Profiling & bounded caching · C/Rust (PyO3) boundaries |
| 5 · Production Reliability | Backpressure, retries & circuit breakers · Observability |
| 6 · Architecture & Delivery | Packaging, Docker & graceful shutdown |

## Run it

```bash
# Option 1: just open it
open index.html            # macOS  (or double-click the file)

# Option 2: serve it locally
python -m http.server 8000 # then visit http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a repository (for example `python-to-scale`) and push `index.html`, `README.md` and `LICENSE`.
2. In the repo, go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
3. After a minute your site is live at `https://<your-username>.github.io/python-to-scale/`.
4. Paste that link at the top of this README and into the `SITE` config below.

It also works unchanged on Netlify, Vercel, Cloudflare Pages or any static host.

## Personalize before publishing

Open `index.html` and edit the `SITE` object near the top of the `<script>`:

```js
const SITE = {
  author:   "Ashutosh Sharma",
  role:     "Python / Backend Engineer",
  github:   "https://github.com/your-username/python-to-scale",
  linkedin: "https://www.linkedin.com/in/your-profile",
  website:  "",
  version:  "1.0.0",
  year:     2026
};
```

The author name also appears in the `<meta name="author">` tag and in `LICENSE`.

## Architecture

```
index.html
├── <style>        design tokens (light + dark), components, responsive & print rules
└── <script>
    ├── SITE            author / links / version config
    ├── CHAPTERS[]      all content as data: story, analogy, trace, code, quiz…
    ├── SIMS{}          16 simulation modules, one per chapter
    ├── Pyodide runner  lazy-loaded CPython (WebAssembly) with retry on failure
    ├── Router          hash routes: #/, #/about, #/certificate, #/<chapter-slug>
    └── Views           home · about · certificate · chapter template
```

Key decisions:

- **Content as data.** Each chapter is one object; a single template renders all sixteen, so adding a chapter needs no layout code.
- **Simulation lifecycle.** Every simulation receives a context object that owns its timers. Navigating away disposes them, so animations never leak between pages.
- **Lazy runtime.** The ~10 MB Python runtime downloads only when a reader first presses Run. Top-level `asyncio.run(main())` is rewritten to `await main()` because the browser page already runs an event loop.
- **Resilient persistence.** Progress lives in `localStorage`, with every access wrapped in try/catch so private browsing still works.
- **Accessibility.** Skip link, visible focus rings, ARIA live regions for feedback, `aria-current` navigation, reduced-motion support and 44 px touch targets on phones.

## Accuracy note

The simulations are **teaching models**. They show the *shape* of each behavior (who waits, what gets copied, what grows) rather than benchmark numbers, and figures in the stories are illustrative. Measure your own workloads with the profiling techniques in Chapter 12.

## Browser support

Current Chrome, Edge, Firefox and Safari on desktop and mobile. Running Python needs an internet connection the first time.

## Help write Chapter 17

This is a living field guide. The best ideas get folded into the next version, with credit to contributors.

- 🐛 **[Pitch Chapter 17](https://github.com/bytesofashu/AdvancedPython/issues/new?template=chapter-proposal.yml)**: the nastiest Python production bug you've debugged
- 🔬 **[Push a lab deeper](https://github.com/bytesofashu/AdvancedPython/issues/new?template=simulation-idea.yml)**: free-threaded 3.13t, asyncio cancellation traps, multiprocessing pickle overhead, connection pool exhaustion…
- 🧐 **[Challenge a claim](https://github.com/bytesofashu/AdvancedPython/issues/new?template=correction.yml)**: spot something oversimplified? Call it out.

## License

[MIT](LICENSE) © 2026 bytesofashu
