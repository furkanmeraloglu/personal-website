# Implementation Tasks
1. Mirror the non-negotiable Nuxt structure from `docs/file-structure.md` exactly; keep tokens in `assets/css/main.css` and ensure pages compose only the documented components.
2. Establish design tokens per spec: define CSS variables for both dark and light palettes, lock typography scale, spacing system, and global layout constraints (1040px max width, 24px/16px gutters).
3. Build the default layout shell plus header/navigation with links to every required page/section, and include an accessible theme toggle control positioned in the header.
4. Implement the theme toggle behavior: respect `prefers-color-scheme`, persist overrides (e.g., `localStorage`), and flip a root attribute (`data-theme="dark|light"`) without layout shifts or slow transitions.
5. Implement homepage sections in the mandated order (Header, Hero, Experience Snapshot, Selected Projects, How I Work, optional Writing, Footer) using the approved components and tokens.
6. Create the `/projects` index page that lists projects using the card rules and consistent layout spacing.
7. Create the `/projects/clearcheck` case study page following the strict section order defined in the spec.
8. Render the Writing section and header link only when the content file enables it.
9. Run a final compliance pass: confirm no forbidden elements exist, keyboard navigation works, and both themes meet color contrast and typography requirements.
