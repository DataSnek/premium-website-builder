# Premium Website Builder

A reusable AI coding skill that guides coding agents to design and engineer original, fast, responsive, accessible, production-grade websites with **zero AI slop**.

## Structure

```text
premium-website-builder/
├── SKILL.md                                     # Core workflow, design philosophy, and rules
└── references/
    ├── design-system-and-anti-slop.md           # Visual direction, anti-patterns, tokens, responsive tiers
    ├── tech-and-dependency-decisions.md         # Stack selection, native APIs, motion, Core Web Vitals
    └── qa-and-polish-checklists.md              # Visual, responsive, functional, a11y/SEO & perf checklists
```

## What It Covers

- **Zero AI Slop Philosophy:** Rejects generic templates, gratuitous gradients, floating blobs, emoji UI icons, buzzword copy, and fabricated social proof.
- **6-Phase Mandatory Workflow:** Understand → Plan → Build → Refine → Test → Final Polish.
- **Existing vs. New Projects:** Clear guardrails for surgical brownfield upgrades vs. lightweight greenfield builds.
- **Dependency & Motion Discipline:** Native web platform APIs first, justified dependencies only, GPU-composited motion, and `prefers-reduced-motion` support.
- **Verification & Honesty:** Actionable QA checklists across 5 viewport tiers (`320px` to `1440px+`), WCAG 2.1 AA accessibility, SEO, and Core Web Vitals—with strict rules against claiming unverified checks.

## Installation

### Global (All Projects — Antigravity)
Clone into your global skills directory:

```bash
git clone https://github.com/DataSnek/premium-website-builder.git ~/.gemini/config/skills/premium-website-builder
```

### Project-Specific (Workspace)
Clone into your repository's `.agents/skills/` directory:

```bash
git clone https://github.com/DataSnek/premium-website-builder.git .agents/skills/premium-website-builder
```
