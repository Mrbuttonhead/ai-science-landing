# CLAUDE.md — AI Assistant Guide for ai-science-landing

## Project Overview

Single-page marketing/landing site for the **Bayer AI Science Lab**. Built as a static client-side application with advanced scroll-driven animations, a particle physics canvas, dark/light theme support, and a roadmap timeline. No backend, no API routes, no SSR.

## Tech Stack

- **Build tool:** Vite 5 (dev server on port 3000, production output to `dist/`)
- **Language:** Vanilla JavaScript (ES Modules, no framework)
- **Styling:** Vanilla CSS with CSS custom properties for theming
- **Animation libraries:** GSAP 3.12, Three.js 0.160 (listed as deps but primary animations are hand-rolled)
- **Smooth scrolling:** @studio-freight/lenis 1.0
- **Module type:** ESM (`"type": "module"` in package.json)

## Directory Structure

```
ai-science-landing/
├── package.json              # Dependencies and scripts
├── vite.config.js            # Vite config (root: src/, output: dist/)
├── setup.js                  # One-time scaffolding script (not used at runtime)
├── .gitignore
├── .vscode/
│   └── settings.json         # Prettier format-on-save settings
└── src/                      # All source code (Vite root)
    ├── index.html            # Single-page HTML entry point (284 lines)
    ├── main.js               # App initialization and scroll animations (410 lines)
    ├── components/
    │   └── ParticleField.js  # Canvas-based particle physics simulation (301 lines)
    └── styles/
        └── main.css          # All styles with theme variables (967 lines)
```

## Commands

```bash
npm run dev       # Start Vite dev server at http://localhost:3000 (auto-opens browser)
npm run build     # Production build → outputs to dist/
npm run preview   # Preview production build locally
npm install       # Install dependencies
```

There are no test, lint, or format commands configured.

## Architecture & Key Patterns

### Page Sections (in order)
1. **Loader** — Full-screen overlay with binary rain animation, fades out on load
2. **Navbar** — Fixed header with brand logo, nav links, theme toggle
3. **Hero** — Full-viewport section with particle canvas background, animated title, CTA
4. **Vision & Mission** — Text content, fade-in on scroll via IntersectionObserver
5. **Roadmap** — Scroll-driven SVG circuit path connecting 8 milestone cards (Q1 2026–Q4 2027)
6. **Metrics** — 4 stat cards with animated counters triggered by scroll
7. **Footer** — Copyright and links

### ParticleField (`src/components/ParticleField.js`)
- Class-based canvas component creating 200 animated molecules
- Two modes: `hero` (particles repel from mouse) and `surround` (centripetal pull to target)
- Controlled externally via custom events: `pf:setMode`, `pf:setTarget`
- Color palette: 60% cyan (#00BCFF), 25% green (#89D329), 15% magenta (#FF3162)
- Respects `prefers-reduced-motion` media query

### Theme System
- Toggled via `data-theme` attribute on `<html>` (`"light"` or `"dark"`)
- Persisted to `localStorage`
- CSS custom properties switch all colors per theme
- Dark: `#0B1220` background; Light: white background

### Animation Approach
- **CSS:** `@keyframes` for UI animations (fade, pulse, glow, bounce)
- **Canvas:** `requestAnimationFrame` loop for particle physics
- **Scroll-driven:** SVG `stroke-dasharray` path drawing tied to scroll position
- **IntersectionObserver:** Triggers entrance animations and counter increments
- **Staggered reveals:** CSS `animation-delay` creates cascading effects

### State Management
All state is in-memory JavaScript variables or DOM attributes:
- Theme state → `data-theme` attribute + `localStorage`
- Particle mode → internal class property
- Milestone powered state → CSS class toggling
- No external state management library

## Conventions

- **No framework** — pure DOM manipulation, no virtual DOM or components library
- **No TypeScript** — plain JavaScript throughout
- **CSS-first animations** — prefer CSS `@keyframes` and transitions; canvas only for particle field
- **Single HTML file** — all page structure lives in `src/index.html`
- **Single CSS file** — all styles in `src/styles/main.css` using BEM-like class names
- **ES Module imports** — use `import`/`export`, no CommonJS
- **Glassmorphism design** — `backdrop-filter: blur()` with semi-transparent backgrounds
- **Fluid typography** — `clamp()` for responsive font sizes
- **No environment variables** — all configuration is hardcoded

## Important Notes for AI Assistants

- The Vite root is `src/`, not the project root. The HTML entry point is `src/index.html`.
- `setup.js` is a one-time scaffolding script — do not modify it for runtime changes.
- There are no tests, no linting, and no CI/CD pipeline configured.
- The project has no `.env` files and uses no environment variables.
- All interactivity is client-side. There is no server, no API, no database.
- When adding new sections, follow the existing pattern: add HTML to `index.html`, styles to `main.css`, and initialization logic to `main.js` inside the `DOMContentLoaded` handler.
- The particle field is performance-sensitive — avoid blocking the main thread during its animation loop.
- GSAP and Three.js are listed as dependencies but the current codebase primarily uses hand-rolled animations. Check actual usage before assuming these libraries are integrated.
