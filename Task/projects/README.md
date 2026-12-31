# Lattice — AI Systems & Web Engineering Architecture

A structured, mobile-first landing page built strictly with **HTML5**, **CSS3**, and **Tailwind CSS v4** (zero custom JavaScript runtime).

## Project Structure

```text
projects/
├── index.html                          # Main semantic landing page (zero JS)
├── package.json                        # Tailwind CSS v4 CLI build scripts
├── src/
│   └── input.css                       # @theme tokens, typography, and pure-CSS interactive controls
└── assets/
    ├── css/
    │   └── styles.css                  # Compiled & minified Tailwind CSS v4 stylesheet
    ├── fonts/
    │   └── material-symbols-outlined.woff2  # Self-hosted 34-icon Google Material Symbols subset
    └── images/                         # Bespoke Google Gemini studio visuals
        ├── hero-architecture.jpg
        ├── process-blueprint.jpg
        ├── core-ai-layers.jpg
        ├── adjacent-robotics.jpg
        ├── adjacent-digital-twin.jpg
        └── future-milestones.jpg
```

## Key Features

- **Zero Runtime JavaScript**: Mobile navigation drawer, 6-phase development inspector, Core AI category filter, expandable card specs, exclusive FAQ accordion, and brief radio pills are implemented using pure HTML & CSS (`:checked`, sibling combinators, and native `<details>`).
- **Tailwind CSS v4 Design Tokens**: Defined in `src/input.css` via `@theme` with WCAG AA/AAA verified background-to-text contrast pairings and a consistent concentric corner-radius scale.
- **Google Assets**: Typography uses **Plus Jakarta Sans**, **Inter**, and **JetBrains Mono** from Google Fonts; icons use **Google Material Symbols Outlined** (self-hosted subset for reliable offline/online rendering); visuals are generated with Google Gemini.
- **Mobile-First & Overflow-Safe**: Designed from `320px` upward with `min-w-0` safety on grid/flex items, `overflow-x: clip` preserving sticky header positioning, aspect-ratio media frames, and contained horizontal scrolling on the platform comparison table.

## Commands

```bash
# Rebuild minified Tailwind CSS v4 stylesheet
npm run build

# Watch for changes during editing
npm run dev
```

Open `index.html` directly in any modern browser—no build server or runtime script is required to view the compiled page.
