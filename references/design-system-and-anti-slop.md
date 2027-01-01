# Design System & Anti-Slop Craft Guide

Use this reference during **Phase 2 (Plan)** and **Phase 4 (Refine)** to establish an original visual identity and eliminate generic AI aesthetics.

---

## 1. Deriving an Original Visual Direction

Before picking colors or fonts, answer four questions about the actual product:
1. **Domain & Trust Model:** Is this editorial, developer tooling, luxury retail, industrial/B2B, local service, personal portfolio, or consumer app? What makes a real user trust this category?
2. **Primary Visual Anchor:** What should carry the page—crisp typography, product UI/screenshots, photography, data/diagrams, or interactive utility?
3. **Information Density:** Does the audience want calm editorial breathing room or high-signal scannable density?
4. **Signature Detail (Pick 1–2, not 10):** A deliberate typographic pairing, a crisp hairline grid, a tactile surface contrast, or a focused accent color used sparingly.

---

## 2. AI Slop Anti-Patterns vs. Professional Craft

| Area | Avoid (AI Slop) | Do Instead (Professional Craft) |
| :--- | :--- | :--- |
| **Hero Layout** | Centered headline + gradient pill badge + 2 generic buttons + abstract floating illustration every time | Match the hero to the product: editorial split, typographic statement, immediate product preview, or direct utility entry |
| **Color Palette** | Default dark navy + neon purple/cyan gradient; low-contrast gray text on dark backgrounds | Build a restrained palette: 1–2 neutral surfaces, 2–3 ink levels with WCAG AA contrast, 1 purposeful accent, semantic status colors |
| **Cards & Surfaces** | Putting every single element inside identical rounded shadow cards with colored icon circles | Let typography, alignment, dividers, and whitespace structure content; reserve cards for genuinely discrete, comparable items |
| **Effects** | Random `backdrop-filter: blur()`, glowing borders, floating blobs, animated gradient text everywhere | Crisp 1px borders, subtle surface step shifts, restrained shadows calibrated to the light/dark surface |
| **Typography** | Generic single-weight look, oversized headings with loose tracking, giant wall-of-text paragraphs | Clear scale hierarchy, tight display tracking (`-0.02em` to `-0.03em`), readable body size (`16px–18px`), comfortable measure (`45–75ch`), `tabular-nums` for numbers/prices |
| **Section Rhythm** | Every section using the exact same centered 3-column card grid | Vary section structure naturally: asymmetric splits, editorial lists, dense comparison tables, full-bleed media, compact callouts |
| **Copy** | "Elevate your workflow", "Unleash the power of", "Seamless next-gen solution", lorem ipsum | Specific, concrete language describing what the product actually does and who it helps |
| **Social Proof** | Invented testimonials, fake "10,000+ happy customers", fabricated logos or awards | Only use real, user-provided proof; if none exists, omit the section or clearly ask the user |
| **Icons & Media** | Emojis as UI icons (🚀 ✨ 🔥), stretched stock photos, random mismatched illustrations | One cohesive SVG icon set with consistent stroke width; crisp, properly cropped, relevant imagery or clean CSS/SVG diagrams |

---

## 3. Design Token Architecture

Define semantic tokens first so every component stays consistent and easy to evolve.

### Color Roles (Semantic, not raw hexes scattered in components)
- **Surfaces:** `--bg-canvas`, `--bg-surface`, `--bg-subtle`, `--bg-elevated`
- **Ink / Text:** `--text-primary`, `--text-secondary`, `--text-muted`, `--text-on-accent`
- **Borders:** `--border-subtle`, `--border-default`, `--border-strong`
- **Accent & Interaction:** `--accent-primary`, `--accent-hover`, `--focus-ring`
- **Semantic States:** `--status-success`, `--status-warning`, `--status-danger` (each with accessible foreground/background pairs)

Contrast minimums:
- Normal text (< 18px regular / < 14px bold): **>= 4.5:1**
- Large text & UI controls/borders: **>= 3:1**

### Typography & Spacing
- **Font Pairing:** Limit to 1–2 font families (e.g., expressive display + neutral sans, or neo-grotesque sans + monospace for technical/data content). Load only the weights actually used.
- **Fluid Type:** Use `clamp()` for display/section headings so transitions across viewports stay proportional without jarring jumps.
- **Spacing Scale:** Stick to a consistent rhythm (e.g., 4px/8px base: `4, 8, 12, 16, 24, 32, 48, 64, 96, 128`). Section padding should scale down cleanly on mobile.
- **Radii & Borders:** Choose one coherent radius family (sharp `0–4px`, balanced `6–12px`, or soft `12–16px`) and nest inner radii mathematically (`outer - padding`).

### Interaction & Motion Tokens
- **Durations:** Fast micro-feedback `120–180ms`, UI state transitions `200–280ms`, larger layout/drawer reveals `280–350ms`. Never make routine interactions feel sluggish.
- **Easing:** Natural deceleration (`cubic-bezier(0.2, 0.8, 0.2, 1)` or `ease-out`) for entrances; brisk ease-in for exits.
- **States:** Every interactive element must define distinct `default`, `hover`, `focus-visible`, `active`, and `disabled` states.

---

## 4. Responsive Adaptation Strategy

Build **mobile-first** and deliberately adapt each viewport tier—never just shrink desktop down:

| Viewport Tier | Width Range | Adaptation Priorities |
| :--- | :--- | :--- |
| **Small Mobile** | `320px–375px` | Single-column flow, compact section padding, zero horizontal overflow, readable body >= 16px (prevents iOS input zoom), touch targets >= 44x44px, clean drawer/disclosure nav |
| **Large Mobile** | `390px–430px` | Comfortable reading margins, stacked forms with full-width primary actions, swipeable or stacked tables/comparisons |
| **Tablet** | `768px–1023px` | 2-column grids where appropriate, balanced split sections, visible secondary actions without cramped nav bars |
| **Laptop** | `1024px–1366px` | Full desktop navigation, multi-column layouts, comfortable max-width container (`1120px–1280px`), hover states active |
| **Large Desktop** | `1440px+` | Constrain line lengths and container max-widths so content does not sprawl awkwardly; use generous outer margins or deliberate wide media |

Key responsive rules:
- Use `overflow-x: clip` (not blind `overflow: hidden` that breaks `position: sticky`) only after fixing the actual overflowing child.
- For tables on small screens, provide an intentional mobile layout (card-stacked rows or a clearly scrollable wrapper with visual scroll affordance).
- Use CSS Container Queries (`@container`) when a reusable component appears in both narrow sidebars and wide main columns.

---

## 5. Visual Assets & Iconography

- **Aspect Ratios:** Always reserve space (`width`/`height` attributes or CSS `aspect-ratio`) and use `object-fit: cover` with intentional `object-position` so faces/subjects are never awkwardly cropped or stretched.
- **Modern Formats & Sizing:** Serve WebP/AVIF where supported, use `srcset`/`sizes` for responsive images, and keep hero images lean (typically under 150–250KB when optimized).
- **SVG Discipline:** Inline small UI icons or use an SVG sprite; optimize paths and inherit `currentColor` for clean theme/state transitions.
- **No Unnecessary Asset Requests:** Do not load external icon CDN fonts or heavy illustration packs for 5 icons.
