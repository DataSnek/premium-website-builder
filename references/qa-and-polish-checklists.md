# QA, Verification & Final Polish Checklists

Use these checklists during **Phase 4 (Refine)**, **Phase 5 (Test)**, and **Phase 6 (Final Polish)**. Mark items pass/fail based on actual inspection and execution—never assume a check passed without verifying it.

---

## 1. Design & Visual Craft Checklist (Phase 4)

- [ ] **Distinct identity:** Does this look intentionally designed for this specific product rather than a generic AI template?
- [ ] **Visual hierarchy:** Is the primary message and primary action immediately clear within 3 seconds?
- [ ] **Typography:** Readable body size (`>= 16px`), comfortable line length (`45–75ch`), consistent heading scale, no orphaned/awkwardly wrapped nav items or headings.
- [ ] **Spacing & alignment:** Consistent vertical rhythm between sections, aligned grid edges, balanced padding inside containers and buttons.
- [ ] **Surface restraint:** No gratuitous gradients, random glassmorphism, floating blobs, or unnecessary cards wrapping everything.
- [ ] **Copy & honesty:** Natural, domain-specific copy; zero lorem ipsum, zero AI cliché buzzwords, zero fabricated testimonials/stats/awards.
- [ ] **Assets & icons:** Single consistent SVG icon style (zero emoji UI icons), sharp images, correct aspect ratios, no stretched or clipped subjects.

---

## 2. Responsive & Multi-Viewport Checklist (Phase 5)

Inspect the real rendered site at all five tiers:
- [ ] **Small mobile (~360px):** Zero horizontal scroll/overflow, readable text, clean mobile nav, touch targets `>= 44x44px`.
- [ ] **Large mobile (~414–430px):** Balanced margins, forms and CTAs comfortable to tap, no squished multi-column rows.
- [ ] **Tablet (~768px):** Intentional grid adaptation (not stretched mobile or cramped desktop).
- [ ] **Laptop (~1280px):** Clean desktop navigation, balanced above-the-fold composition, crisp alignment.
- [ ] **Large desktop (~1440px+):** Max-width containers prevent overly wide text lines or awkward empty voids.

---

## 3. Functional & UX States Checklist (Phase 5)

- [ ] **Every link & button works:** Zero dead links (`#` stubs), zero nonfunctional buttons, zero unfinished sections.
- [ ] **Navigation:** Active page/section states work; mobile menu opens, closes on Escape/outside click/link click, and restores focus.
- [ ] **Forms:** Validation catches invalid input with clear inline messages; submit shows proper loading/disabled state, handles errors gracefully, and shows a clear success state.
- [ ] **Interactive widgets:** Modals, tabs, accordions, filters, and drawers behave predictably and cleanly.
- [ ] **Edge states:** Thoughtful empty, loading, error, and no-results states exist wherever data is dynamic.
- [ ] **Micro-interactions:** Hover, focus-visible, active, and disabled states feel crisp and consistent; `prefers-reduced-motion` is respected.

---

## 4. Accessibility (WCAG 2.1 AA) & SEO Checklist (Phase 5)

- [ ] **Semantic landmarks:** Proper `<header>`, `<nav>`, `<main>`, `<footer>`, and a single logical `<h1>` with non-skipped heading levels.
- [ ] **Keyboard navigation:** Entire page is operable via `Tab`, `Shift+Tab`, `Enter`, `Space`, and `Escape` with no keyboard traps.
- [ ] **Focus visibility:** Clear, high-contrast `:focus-visible` indicator on every interactive control.
- [ ] **Accessible names & labels:** Every form input has a visible `<label>` (or clear `aria-label` when icon-only); icon-only buttons have accessible names; decorative icons have `aria-hidden="true"`.
- [ ] **Color & contrast:** Text meets `>= 4.5:1` (`>= 3:1` for large text/UI controls); meaning is never conveyed by color alone.
- [ ] **Images:** Meaningful `alt` text on informative images; `alt=""` on purely decorative images.
- [ ] **SEO basics:** Accurate `<title>`, `<meta name="description">`, `lang` attribute on `<html>`, canonical URL, Open Graph tags, and JSON-LD structured data where relevant.

---

## 5. Engineering, Runtime & Performance Checklist (Phase 5 & 6)

- [ ] **Build & static analysis:** Production build succeeds; TypeScript typecheck and linter pass with zero errors.
- [ ] **Console & network:** Zero runtime errors, hydration mismatches, unhandled promise rejections, or 404/broken asset requests in the browser.
- [ ] **Media & fonts:** Hero/LCP image is optimized and prioritized; below-the-fold images are lazy-loaded; all media has explicit dimensions to prevent CLS; fonts load cleanly without layout jumps.
- [ ] **Bundle & code hygiene:** No unused dependencies, no dead files/components, no leftover `console.log` statements, no exposed secrets.
- [ ] **Performance audit (when available):** Run Lighthouse or local audit tools and address flagged bottlenecks (aiming for 95+ targets where the environment supports it).
- [ ] **Honest verification report:** Report exactly which checks were run and passed, and explicitly note any check that could not be run in the current environment.
