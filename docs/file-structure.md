# Use this exact Nuxt structure (do not invent additional folders):

- assets/css/main.css
- layouts/default.vue
- pages/index.vue
- pages/projects/index.vue
- pages/projects/clearcheck.vue
- components/SiteHeader.vue
- components/HeroSection.vue
- components/ExperienceSnapshot.vue
- components/SelectedProjects.vue
- components/HowIWork.vue
- components/SiteFooter.vue

Global design tokens (colors/typography/spacing) must live in assets/css/main.css only.

pages/* should only compose components in the order defined by docs/website-spec.md.
