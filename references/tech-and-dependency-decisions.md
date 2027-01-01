# Technical, Framework & Dependency Decision Guide

Use this reference during **Phase 1 (Understand)**, **Phase 2 (Plan)**, and **Phase 3 (Build)** to choose the right architecture, keep dependencies lean, and engineer for speed.

---

## 1. Existing Project vs. New Project Playbook

### Working in an Existing Project
Before editing or installing anything:
1. Read `package.json` (or equivalent build config), lockfile, routing setup, and styling setup (CSS modules, Tailwind, vanilla CSS, Sass, CSS-in-JS).
2. Identify the existing test, lint, typecheck, and build commands.
3. **Preserve working architecture:** Do not migrate frameworks, rewrite the router, or rip out an existing styling library unless explicitly requested.
4. **Avoid dependency drift:** Reuse libraries already installed in the repo (e.g., existing icon set, validation library, or UI primitives) instead of adding a competing package.
5. **Respect boundaries:** Keep changes scoped to the task and preserve existing working pages, APIs, and data contracts.

### Starting a New Project
Choose the simplest stack that cleanly satisfies the requirements:

| Project Type | Recommended Stack | Avoid Overengineering With |
| :--- | :--- | :--- |
| **Single-page marketing site, portfolio, event page, or simple landing page** | Semantic HTML + modern CSS + minimal vanilla JS (or Vite if bundling/TS helps) | Heavy SPA frameworks, client-side state stores, or multi-megabyte animation suites |
| **Multi-page content site, docs, blog, or marketing site with shared layouts** | Astro, Eleventy, or static-first Next.js/SvelteKit (zero/minimal client JS) | Client-only React SPA with blank loading screens |
| **Interactive web app, dashboard, or authenticated SaaS product** | Next.js, SvelteKit, Remix, or Vite + React/TypeScript (SSR/hybrid when SEO or initial load matters) | Reinventing routing/state poorly in ad-hoc scripts |
| **E-commerce or SEO-critical dynamic site** | SSR / ISR / static-hybrid framework with edge caching | Pure CSR where crawlers and first paint suffer |

---

## 2. Dependency & Library Gate

Before installing **any** external dependency, pass this 4-question gate:
1. **Can native browser/platform APIs do this cleanly?** If yes, do not install a package.
2. **Is the bundle cost proportional to the user benefit?** Never add a 40KB library for one simple transition or date format.
3. **Is it actively maintained, accessible, and tree-shakeable?** Prefer headless, accessible primitives over rigid styled kits when building custom brand designs.
4. **Does the project already have something that solves this?** Never install two date libraries, two icon sets, or two form validators.

### Prefer Native Web Platform Capabilities Over Libraries

| Need | Native Capability to Prefer |
| :--- | :--- |
| Layouts & alignment | CSS Grid, Subgrid, Flexbox, Container Queries (`@container`) |
| Conditional parent styling | CSS `:has()` |
| Modals & confirmation dialogs | Native `<dialog>` (`showModal()`, built-in Escape & backdrop) |
| Tooltips, dropdowns, popovers | HTML Popover API (`popover`, `popovertarget`) + CSS Anchor Positioning (with graceful fallback) |
| Accordions & disclosures | Native `<details>` / `<summary>` |
| Smooth scroll & scroll reveals | CSS `scroll-behavior`, `IntersectionObserver`, or CSS Scroll-Driven Animations (with fallback) |
| Form validation | HTML constraint validation (`required`, `type`, `pattern`, `minlength`) + small custom validity/error-state JS |
| Formatting dates/numbers/currency | Native `Intl.DateTimeFormat`, `Intl.NumberFormat`, `Intl.RelativeTimeFormat` |
| HTTP requests | Native `fetch` + `AbortController` |

When a library **is** warranted:
- Complex accessible widgets (comboboxes, date pickers, multi-selects, rich data grids) where ARIA keyboard semantics are subtle and error-prone.
- Complex schema validation across client + server (e.g., Zod) when already part of a TypeScript app.
- Charting/data visualization when interactive tooltips, zoom, or complex layouts exceed lightweight inline SVG.

---

## 3. Animation & Motion Decision Rules

Motion should clarify spatial relationships and confirm user actions—never delay content or distract.

- **Default to CSS:** Use CSS `transition` and `@keyframes` for hover/focus states, menus, accordions, and subtle reveals.
- **Justify JS animation libraries:** Only add a motion library (e.g., Motion/GSAP) when building genuine gesture-driven interactions, shared-layout transitions, or complex orchestrated timelines that CSS cannot express cleanly.
- **Animate composited properties only:** Prefer `transform` and `opacity`. Avoid animating `width`, `height`, `top`, `left`, `margin`, or `box-shadow` on large layers.
- **Respect `prefers-reduced-motion`:** Always include a `@media (prefers-reduced-motion: reduce)` rule that removes or replaces motion with instant/subtle opacity changes.
- **Never gate core content on scroll animations:** Content must remain visible and readable even if JS fails or a user scrolls quickly.

---

## 4. Performance Engineering Playbook

Target Core Web Vitals and 95+ Lighthouse scores through architecture, not hacks:

### Largest Contentful Paint (LCP)
- Do not lazy-load the hero/LCP image; set `fetchpriority="high"` and `decoding="async"` (or `sync` if tiny) and preload critical hero imagery if discovered late.
- Inline or minimize critical CSS; avoid render-blocking third-party scripts in `<head>`.
- Self-host or properly preload fonts (`font-display: swap`), subset to needed weights/characters, and match fallback font metrics to avoid text jumps.

### Cumulative Layout Shift (CLS)
- Always set explicit `width` and `height` (or CSS `aspect-ratio`) on images, videos, embeds, and ad/dynamic slots.
- Reserve space for async UI (banners, skeletons, dynamic status messages) so content never jumps underneath the user's cursor.

### Interaction to Next Paint (INP) & JavaScript Discipline
- Ship zero JS for static sections when using static/island architectures.
- Code-split heavy below-the-fold widgets (charts, maps, rich editors, modals) with dynamic `import()`.
- Avoid unnecessary React/framework re-renders: keep state local, derive values instead of syncing via effects, and avoid expensive synchronous work inside input/scroll handlers.
- Debounce or throttle high-frequency listeners (`resize`, `scroll`, `input` search) and use passive event listeners where appropriate.

### Caching, Security & Clean Engineering
- Use static generation or SSR with appropriate cache headers for non-personalized pages.
- Keep secrets strictly server-side (environment variables never exposed to client bundles).
- Validate and sanitize user inputs; handle network/server failures gracefully with clear user feedback.
