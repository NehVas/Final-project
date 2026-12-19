# Hearth & Crumb — Artisan Bakery

A responsive, single-page bakery website built with semantic HTML5 and CSS3. It is a front-end learning project demonstrating mobile-first responsive design, Flexbox, CSS Grid, fluid typography, responsive images and container queries.

## Run / view
1. Download the project
2. Open `index.html` in a modern browser. No build tools or dependencies are required
3. For the most reliable local preview, use VS Code Live Server or run `python -m http.server 8000` in this folder and visit `http://localhost:8000`
4. An internet connection is needed for the Google Fonts and Unsplash-hosted photos

## Files
- `index.html` — page structure, content, form and responsive image markup.
- `styles.css` — all styling and responsive rules.
- `README.md` — setup and breakpoint notes.
- `Written report.pdf` — project brief, design decisions, code excerpts, testing plan and limitations.

## Breakpoints and rationale
The project is mobile-first: base CSS is designed for a narrow viewport around 360px. Breakpoints are based on when content can comfortably support another column, rather than matching named devices.

- **560px:** navigation links can fit beside the logo and CTA; product cards move from one to two columns; form fields can sit side by side.
- **820px:** the hero and order area become two-column compositions; product cards use three columns; the gallery gains a more editorial arrangement.
- **1100px:** five product cards fit in one row while retaining readable card widths; gallery spacing and composition are refined for wide layouts.

The `@container orderform (min-width: 520px)` rule is independent of viewport breakpoints: it changes form field layout based on the form's own available width.
