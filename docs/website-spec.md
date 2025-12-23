# Personal Website Specification
**Role:** Backend Engineer — Design, Layout, Content & Ruleset

This document defines the **non-negotiable rules** for generating a personal website. Any AI system consuming this file MUST follow these rules strictly. Deviation is considered a bug.

---

## 1. PURPOSE
The website exists to:
* Communicate backend engineering credibility.
* Demonstrate system-level thinking.
* Showcase real-world, production experience.
* Be readable and trustworthy within 3–5 minutes.

**This is NOT:**
* A marketing landing page.
* A design showcase.
* A personal blog with visual experiments.

---

## 2. DESIGN PHILOSOPHY
**Core Values:** Calm, Precise, Minimal, Text-first, Long-term maintainable.

* **Reference:** Interpret the principles of *brittanychiang.com* (Conceptual only; do NOT clone).

---

## 3. COLOR PALETTE (DARK-FIRST)

### 3.1 Color Variables
| Variable | Value |
| :--- | :--- |
| `--bg-primary` | `#0f172a` |
| `--bg-secondary` | `#111827` |
| `--bg-tertiary` | `#020617` |
| `--text-primary` | `#e5e7eb` |
| `--text-secondary` | `#94a3b8` |
| `--text-muted` | `#64748b` |
| `--heading-primary` | `#f8fafc` |
| `--accent` | `#64ffda` |
| `--mono-text` | `#cbd5f5` |
| `--border-subtle` | `rgba(148, 163, 184, 0.15)` |

### 3.2 Usage Rules
* **Accent color:** ONLY for links and hover states.
* **No gradients.**
* **No neon colors.**
* **No full-accent backgrounds.**

### 3.3 Light Theme Color Variables
Use the same CSS custom property names defined above, but override the values when `[data-theme="light"]` (or the equivalent hook) is applied.

| Variable | Value |
| :--- | :--- |
| `--bg-primary` | `#f8fafc` |
| `--bg-secondary` | `#e2e8f0` |
| `--bg-tertiary` | `#cbd5f5` |
| `--text-primary` | `#0f172a` |
| `--text-secondary` | `#334155` |
| `--text-muted` | `#475569` |
| `--heading-primary` | `#0f172a` |
| `--accent` | `#64ffda` |
| `--mono-text` | `#1e293b` |
| `--border-subtle` | `rgba(15, 23, 42, 0.12)` |

### 3.4 Color System Rules
* Dark palette is the default; light palette activates only when the light theme is selected by the user or OS preference.
* Keep contrast ratios WCAG AA+ in both palettes.
* Do not mix tokens (e.g., no dark text colors inside light theme scope).
* Accent color remains identical in both palettes for brand consistency.

---

## 4. TYPOGRAPHY SYSTEM

### 4.1 Fonts (Locked)
* **Primary body:** Nunito Sans
* **Section headings:** Roboto Slab
* **Technical/meta:** JetBrains Mono
* **Maximum font families:** 3

### 4.2 Font Weights
| Font | Allowed Weights |
| :--- | :--- |
| Nunito Sans | 400, 600, 700 |
| Roboto Slab | 500, 700 |
| JetBrains Mono | 400 |

### 4.3 Type Scale
| Element | Font | Size | Weight | Line Height |
| :--- | :--- | :--- | :--- | :--- |
| Hero Name | Nunito Sans | 52–56px | 700 | 1.1 |
| Page Title | Roboto Slab | 36–40px | 700 | 1.25 |
| Section Title | Roboto Slab | 24–28px | 500 | 1.3 |
| Body Text | Nunito Sans | 16–18px | 400 | 1.6–1.7 |
| Meta Text | JetBrains Mono | 13–14px | 400 | 1.4 |

**Typography Rules:**
* No italics for body text.
* No all-caps paragraphs.
* Paragraphs NEVER use Roboto Slab.

---

## 5. SPACING SYSTEM
**Base unit:** 8px
**Allowed values ONLY:** 4px, 8px, 16px, 24px, 32px, 48px, 64px, 96px.

---

## 6. LAYOUT SYSTEM
* **Max content width:** 1040px
* **Desktop padding:** 24px
* **Mobile padding:** 16px

**Layout Rules:**
* Single-column layout.
* No full-bleed sections.
* No masonry.
* No asymmetry.

---

## 7. HOMEPAGE STRUCTURE (ORDER IS MANDATORY)
1. Header / Navigation
2. Hero
3. Experience Snapshot
4. Selected Projects
5. How I Work
6. Writing (optional)
7. Footer

---

## 8. PROJECT CASE STUDY PAGE
**Section Order (Strict):**
1. Header
2. Problem & Context
3. Constraints & Requirements
4. Architecture & Design Decisions
5. Implementation Highlights
6. Outcomes & Impact
7. Lessons Learned
8. Navigation

**Case Study Rules:**
* Text-first.
* No screenshots.
* No code dumps.
* Calm, factual tone.

---

## 9. COMPONENT RULES
### Cards
* Padding: 24px
* Gap: 24px
* Background: `bg-secondary`
* No shadows.

### Borders
* Use `border-subtle` only.

---

## 10. ACCESSIBILITY
* WCAG AA for body text.
* No pure white text.
* Minimum body size: 16px.
* Keyboard navigable links.

---

## 11. FORBIDDEN ELEMENTS
The following **MUST NOT** exist:
* Skill bars
* Percentages
* Testimonials
* Certifications
* Decorative dividers
* Code screenshots
* Emojis
* Heavy animations

---

## 12. FINAL PRINCIPLE
This website should feel like:
> A well-written internal engineering document that happens to be public.

---

## 13. THEME TOGGLE
* Provide a single toggle control in the header to switch between dark and light themes; label it explicitly (icon-only is insufficient).
* Respect `prefers-color-scheme` on first load, then persist any user override via `localStorage` (or equivalent) and rehydrate without flashes.
* Toggle implementation MUST update a root attribute (`<html data-theme="dark|light">`) that scopes the CSS variable overrides listed in Section 3.
* Target size must be at least 44px with visible focus states; use only accent color for the active indicator.
* Limit transitions to color/background properties and keep them ≤200ms to avoid distracting animations.

---

## 14. FILE STRUCTURE (NON-NEGOTIABLE)
The filesystem MUST match the structure defined in `docs/file-structure.md`. Do not introduce additional directories or relocate files outside of this layout.
* Assets, layouts, pages, and components must exist exactly as listed (e.g., `assets/css/main.css`, `pages/projects/clearcheck.vue`, etc.).
* Global design tokens (colors, typography, spacing) live only in `assets/css/main.css`.
* Page files compose the components in the precise order defined in this spec; do not inline section markup inside pages.
