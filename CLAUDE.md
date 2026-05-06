# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev       # Start dev server at http://localhost:3000
npm run build     # Production build
npm run generate  # Static site generation
npm run preview   # Preview production build
```

Format code with Prettier (run before committing):
```bash
npx prettier --write .
```

No test suite is configured.

## Architecture

**Nuxt 3** app using file-based routing (`pages/`) and auto-imported components. Node 22 is required (see `.nvmrc`).

**Styling** combines Tailwind CSS v4 (utility classes) with scoped `<style>` blocks for component-specific animations. Prettier sorts Tailwind classes automatically — always run the formatter after editing class strings.

**PrimeVue** is the UI component library, themed with a custom grayscale "Noir" preset defined in `config/primveue/noir.js`. Adjust colors there rather than overriding per-component.

**Scroll animations** use the browser's `IntersectionObserver` API with CSS keyframes (`fadeIn`, `fadeInRight`, `scaleIn`, `slideInDown`) defined in scoped styles. Staggered delays are applied via Tailwind delay utilities (`.delay-100` through `.delay-700`).

**`AppCallToAction`** is a reusable CTA component that accepts `title`, `description`, and `buttonText` props and renders a `mailto:` link — the email address is hardcoded inside the component.

## Prettier Config

`.prettierrc` enforces: single quotes, no semicolons, 100-char line width, trailing commas (`all`), Tailwind class sorting. The `prettier-plugin-tailwindcss` plugin must stay in sync with the Tailwind version.
