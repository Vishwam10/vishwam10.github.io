# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

This is **vishwam10.github.io** -- a personal GitHub Pages site for user Vishwam. It is currently a minimal static site with placeholder content and custom font assets, intended to be built out into a full portfolio/profile page.

- **URL**: https://vishwam10.github.io
- **Hosting**: GitHub Pages (automatic deployment from the `master` branch)

## Repository Structure

```
vishwam10.github.io/
├── index.html                           # Main site page (plain HTML, no doctype/head/body yet)
├── README.md                            # GitHub profile README template
├── CLAUDE.md                            # This file
├── AmazonEmber_Rg.ttf                  # Amazon Ember Regular font (TTF)
├── EmberModernDisplayStd-Bold.woff2    # Ember Modern Display Bold (WOFF2)
└── EmberModernDisplayStd-Regular.woff2 # Ember Modern Display Regular (WOFF2)
```

All files are at the root level. There are no subdirectories, no build tooling, and no package management.

## Technology Stack

| Layer         | Technology          |
|---------------|---------------------|
| Markup        | Plain HTML          |
| Styling       | None yet            |
| JavaScript    | None yet            |
| Fonts         | Amazon Ember, Ember Modern Display Std |
| Build system  | None (static files) |
| Deployment    | GitHub Pages        |
| CI/CD         | None                |
| Testing       | None                |

## Development Workflow

### Local Development

No build step is required. To preview the site locally, open `index.html` in a browser or use any static file server:

```bash
# Python
python3 -m http.server 8000

# Node.js (npx)
npx serve .
```

### Deployment

Pushing to the `master` branch automatically deploys via GitHub Pages. There is no build pipeline -- files are served as-is.

### Git Conventions

- **Default branch**: `master`
- No `.gitignore` is configured. Be careful not to commit sensitive files, `node_modules/`, or OS artifacts.
- Commit messages have historically been brief ("Add files via upload"). Prefer descriptive messages going forward.

## Key Conventions

- **Flat structure**: All files live at the repository root. If adding assets (images, CSS, JS), consider creating organized subdirectories (e.g., `assets/`, `css/`, `js/`).
- **Font files**: Three font files are included but are not yet linked in `index.html`. When building out the site, reference them via `@font-face` CSS rules.
- **No frameworks**: This is a vanilla HTML project. Do not introduce heavy frameworks without explicit instruction.
- **Static only**: There is no server-side processing. All content must work as static files served by GitHub Pages.

## Guidelines for AI Assistants

1. **Keep it simple**: This is a minimal static site. Avoid over-engineering or introducing build tools unless explicitly requested.
2. **Preserve fonts**: The included font files (Amazon Ember, Ember Modern Display) are intentional assets. Do not remove them.
3. **Valid HTML**: When modifying `index.html`, ensure the output is well-formed HTML5 with proper `<!DOCTYPE html>`, `<html>`, `<head>`, and `<body>` tags.
4. **No dependencies assumed**: There is no `package.json` or build system. Do not assume `npm`, `yarn`, or any tooling is available unless explicitly set up.
5. **GitHub Pages compatibility**: All changes must work with GitHub Pages static hosting. No server-side code, no build steps required at deploy time.
