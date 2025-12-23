# Furkan’s Portfolio (Nuxt 3)

A text-first personal website that communicates backend engineering credibility. The project follows the non-negotiable rules in `docs/website-spec.md`, including the mandated Nuxt file layout and dual dark/light themes.

## Project Purpose
- Deliver a calm, documentary-style experience that highlights real production work.
- Showcase Hero → Experience Snapshot → Selected Projects → How I Work → optional Writing → Footer in that exact order.
- Provide a `/projects` index and `/projects/clearcheck` case study page with the required section sequences.
- Support an accessible theme toggle that respects `prefers-color-scheme`, persists user choice, and swaps CSS variables through `data-theme`.

## Source Of Truth Files
- `docs/website-spec.md` — visual system, layout rules, forbidden elements, and theme toggle requirements.
- `docs/tasks.md` — ordered implementation checklist.
- `docs/file-structure.md` — exact Nuxt directories/files; do not invent extra folders.
- `docs/website-content.md` — canonical page content and toggles (e.g., optional writing section).

## Local Development
Install dependencies and run Nuxt in dev mode:

```bash
npm install
npm run dev
```

### Production Build & Preview
```bash
npm run build
npm run preview
```

## Implementation Notes
- Keep all design tokens (colors, typography, spacing) inside `assets/css/main.css`.
- Pages may only compose the section components declared in `docs/file-structure.md`.
- Before shipping, run through the tasks checklist to confirm accessibility, theme fidelity, and the absence of forbidden UI.
