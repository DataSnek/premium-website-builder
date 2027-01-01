---
name: premium-website-builder
description: >-
  Use this skill whenever building, redesigning, or significantly upgrading a
  website, landing page, web application, or frontend UI. Guides the agent to
  deliver original, fast, responsive, accessible, production-grade websites
  through a disciplined 6-phase design and engineering workflow with zero AI
  slop.
---

# Premium Website Builder

Build websites indistinguishable in craft from work produced by a senior product designer and senior frontend engineer. Every design and engineering decision must serve the actual product, audience, and user journey—never a default template.

**The standard:** A visitor should experience a fast, intuitive, trustworthy website without noticing the technology or process behind it.

---

## Core Design Philosophy: Zero AI Slop

Treat every build as a real product, not a template exercise.

- **Reject generic AI aesthetics:** Do not default to purple/blue gradients, gratuitous glassmorphism, floating background blobs, identical 3-column icon cards, or interchangeable SaaS hero templates.
- **Derive identity from the product:** Establish typography, color palette, layout rhythm, and density from the domain, audience, and content—not a preset style.
- **Make every element earn its place:** Remove decorative clutter, redundant wrappers, and animations that do not clarify state or hierarchy.
- **Write authentic copy:** Use clear, natural, domain-appropriate language. Never use hollow AI buzzwords ("unleash", "elevate", "revolutionize", "seamless synergy") or meaningless placeholder filler.
- **Never fabricate proof:** Never invent testimonials, client logos, user counts, star ratings, certifications, or business claims. If real proof is not provided, omit that section or clearly ask/flag where real content belongs.
- **Use proper iconography:** Never use emojis as UI icons. Use a single consistent SVG icon set (or clean inline SVGs) with uniform stroke weight and optical alignment.

For detailed visual craft rules, token architecture, and anti-pattern replacements, read [references/design-system-and-anti-slop.md](./references/design-system-and-anti-slop.md).

---

## Existing Project vs. New Project

Determine the project mode in Phase 1 before making architectural decisions.

### Existing Project (Brownfield)
1. **Inspect first:** Read `package.json`, config files, routing, global styles, design tokens, and existing components.
2. **Preserve working code:** Do not rewrite the project, swap frameworks, or replace a working styling system without explicit justification and user alignment.
3. **Match conventions:** Follow existing naming, folder structure, state management, TypeScript patterns, and linting rules.
4. **Upgrade surgically:** Improve visual craft, accessibility, responsiveness, and performance within the existing stack. Remove dead code only when it is clearly unused and safe to delete.

### New Project (Greenfield)
1. **Choose the lightest stack that fits the requirements:** Prefer static HTML/CSS/JS or static-first/SSR frameworks over heavy client-side SPAs when content is primarily informational.
2. **Establish the design system up front:** Define CSS custom properties (colors, type scale, spacing, radii, borders, shadows, motion tokens) before building sections.
3. **Keep dependencies minimal:** Every external package must justify its bundle cost and maintenance overhead.

For framework selection, native-API-first rules, animation budgets, and performance engineering, read [references/tech-and-dependency-decisions.md](./references/tech-and-dependency-decisions.md).

---

## Mandatory 6-Phase Workflow

Follow all six phases in order. Do not skip directly to coding, and do not stop at the first working version.

### Phase 1: Understand
- Identify the site's purpose, target audience, primary conversion/user goals, required pages/flows, and real content.
- Inspect the workspace (if existing): stack, build/test scripts, existing design tokens, assets, and constraints.
- Clarify ambiguous requirements rather than guessing business facts or inventing claims.

### Phase 2: Plan
Before writing application code, define:
1. **Visual direction:** Tone, palette roles (surface, ink, accent, semantic), font pairing, and visual rhythm suited to the brand.
2. **Information architecture & user journey:** Page structure, navigation hierarchy, primary/secondary CTAs, and how sections flow into one another.
3. **Design system tokens:** Colors (with WCAG AA contrast), fluid/responsive type scale, spacing scale, borders/elevation, and interaction states.
4. **Technical plan:** Rendering strategy (static/SSR/CSR), component boundaries, asset strategy, and any required dependencies.
5. **Simplification pass:** Cut unnecessary sections, controls, or features that add friction without serving the user.

### Phase 3: Build
Implement the complete website to production standards:
- **Semantic HTML & Accessibility from line 1:** Proper landmarks (`header`, `nav`, `main`, `section`, `footer`), heading hierarchy (`h1` once per page, no skipped levels), native `<button>` and `<a>` elements, accessible labels, and visible `:focus-visible` states.
- **Mobile-first responsive CSS:** Design for small mobile first, then adapt layout, navigation, typography, and spacing upward through tablet, laptop, and wide desktop. Prevent horizontal overflow at every width.
- **Real, complete interactions:** Every link, button, menu, modal, tab, and form must actually work. Include thoughtful hover, focus, active, loading, empty, error, and success states.
- **Performance by construction:** Optimize images (modern formats, explicit dimensions/aspect ratios, `loading="lazy"` below the fold, `fetchpriority="high"` on LCP hero media), avoid layout shifts (CLS), minimize client JS, and avoid render-blocking assets.
- **Respect `prefers-reduced-motion`:** Disable or simplify non-essential motion when requested by the user's OS.
- **Clean engineering:** Focused reusable components, TypeScript where appropriate, proper validation and error handling, no hardcoded secrets, no dead code.

### Phase 4: Refine
Critically review the actual rendered site—never settle for the first working draft:
- Inspect typography hierarchy, line lengths (45–75ch for body copy), vertical rhythm, and alignment across sections.
- Check visual balance, contrast, spacing consistency, and surface restraint.
- Verify mobile and tablet layouts are genuinely adapted—not squished desktop layouts.
- Tighten copy, remove redundant visual elements, and ensure micro-interactions feel crisp and responsive rather than sluggish.

### Phase 5: Test
Run all available checks against the real implementation:
1. **Build & static checks:** Run project build, TypeScript typecheck, and linter.
2. **Responsive verification:** Check layouts across small mobile (~360px), large mobile (~414px), tablet (~768px), laptop (~1280px), and large desktop (~1440px+). Confirm zero horizontal overflow, clipped text, or overlapping elements.
3. **Functional verification:** Test every interactive control (navigation, mobile menu, forms, validation, error/success states, modals, filters, links).
4. **Accessibility & SEO check:** Test keyboard-only navigation (`Tab`, `Shift+Tab`, `Enter`, `Escape`), focus visibility, contrast, `alt` attributes, page `<title>`, meta description, heading order, canonical URL, and structured data where relevant.
5. **Runtime & performance check:** Check browser console and network tab for errors, failed requests, or oversized assets. Run Lighthouse or available performance audits when possible (target 95+ across Performance, Accessibility, Best Practices, and SEO as a goal, never a fabricated claim).

Use the full verification checklist in [references/qa-and-polish-checklists.md](./references/qa-and-polish-checklists.md).

### Phase 6: Final Polish
- Fix every issue uncovered in Phases 4 and 5.
- Remove unused assets, temporary files, console logs, and unnecessary dependencies.
- Re-run verification after final edits.
- **Honest reporting:** Only state that something was tested, audited, or measured if you actually ran that check and observed the result.

---

## Non-Negotiable Rules

1. **Quality over haste**, without wasting time on overengineering.
2. **Originality over generic templates**—every site must look built for its specific subject.
3. **Performance over visual gimmicks**—fast load and instant responsiveness beat heavy effects.
4. **Simplicity over complexity**—prefer native HTML/CSS and minimal abstractions.
5. **Working functionality over appearance alone**—no fake buttons, dead links, or nonfunctional UI.
6. **Consistency across every page and component**—shared tokens, spacing, radii, and states.
7. **Mobile is first-class**—mobile UX must feel as deliberate as desktop.
8. **No unfinished work**—never leave broken layouts, placeholder lorem ipsum, or half-wired forms.
9. **Justified dependencies only**—never add a library without a clear need that native capabilities cannot cleanly meet.
10. **Always inspect and refine**—the first working version is a draft, not the deliverable.
