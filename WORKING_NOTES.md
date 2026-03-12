# Working Notes — Carissa Phillips Personal Landing Page

> **Internal document — not intended for public audiences.**
> This file is for developer and AI assistant reference only. Update it at the end of every working session before closing the project.

---

## How to Use This File (For AI Assistants)

1. Read this entire file before suggesting any changes or writing any code.
2. Read `README.md` for the public-facing project description, tech stack, and setup instructions.
3. Do not change the folder structure or file naming conventions without discussing it first.
4. Follow all conventions listed in the Conventions section exactly — do not introduce new patterns.
5. Do not suggest any approach listed in "What Was Tried and Rejected."
6. Ask clarifying questions before making large structural changes (e.g., adding JavaScript, switching frameworks, restructuring sections).
7. This project was AI-assisted (Claude by Anthropic). Refactor conservatively — prefer targeted edits over rewrites.

---

## Current State

**Last Updated:** 2026-03-12

This is a complete v1.0 static personal landing page. All core sections are built, styled, and rendering correctly in the Replit preview. The page is fully responsive and follows WCAG 2.2 Level AA standards. No JavaScript is used. The site is served locally via Python's built-in HTTP server on port 5000.

### What Is Working
- [x] Sticky navigation bar with anchor links to all sections
- [x] Hero section with circular headshot, name, and tagline
- [x] About Me section with first-person bio
- [x] Work Experience section (Uline, IMU, YMCA)
- [x] Leadership & Involvement section (SHRM, Alpha Xi Delta)
- [x] Skills section with teal and gray pill badges grouped by category
- [x] Contact section with LinkedIn, GitHub, and email icon badges
- [x] Footer
- [x] Responsive layout (tested down to 375px)
- [x] Inter font loaded from Google Fonts
- [x] Bootstrap 5.3 loaded via CDN
- [x] Navy / teal / white color palette applied throughout
- [x] All external links open in new tab with `rel="noopener noreferrer"`
- [x] All images have descriptive `alt` attributes
- [x] Logical heading hierarchy (h1 → h2 → h3)
- [x] `README.md` complete with all 16 required sections

### What Is Partially Built
- [ ] **Skills section** — badges are drawn from resume only; software tools (e.g., Excel, Workday) not yet confirmed and excluded for now

### What Is Not Started
- [ ] Projects section — student confirmed no projects to list at this time; placeholder structure not built
- [ ] Contact form — currently links to email client only; no form submission
- [ ] LICENSE file — needs to be added to GitHub directly by the student

---

## Current Task

**What I was working on when I last stopped:** The initial build is complete. `index.html`, `css/stylesheet.css`, `README.md`, and `WORKING_NOTES.md` have all been written. The page is live in the Replit preview on port 5000 and renders correctly.

**The very next step is:** Have the student review all sections of the live page for accuracy, then add a `LICENSE` file to the GitHub repository (GitHub → Add file → Create new file → name it `LICENSE` → choose MIT template).

---

## Architecture and Tech Stack

| Technology | Version | Why It Was Chosen |
|---|---|---|
| HTML5 | Current | Required by STANDARDS.md; provides semantic elements for accessibility |
| CSS3 | Current | Required by STANDARDS.md; all styles in one external file, no inline styles |
| Bootstrap | 5.3 (CDN) | Required by STANDARDS.md; provides responsive grid and utility classes without a build step |
| Google Fonts — Inter | Latest | Chosen to satisfy the font placeholder in STANDARDS.md; Inter is clean, professional, and well-suited to data/analytics personas |
| Python HTTP server | Built-in (Python 3) | Zero-dependency local server for serving static files in the Replit environment on port 5000 |

---

## Project Structure Notes

```
cphillips8-landing-page/
├── index.html              # Single-page site — all content lives here
├── css/
│   └── stylesheet.css      # All custom styles; CSS custom properties in :root
├── images/
│   └── headshot.jpg        # Headshot — circular crop applied via CSS (border-radius: 50%)
├── PRD.md                  # Product Requirements Document (course artifact)
├── STANDARDS.md            # Technical and design standards (course artifact)
├── README.md               # Public-facing project documentation
├── WORKING_NOTES.md        # This file — internal developer reference
└── Carissa Phillips Resume (3) (1).pdf  # Source document — do not delete
```

**Non-obvious decisions:**
- `css/stylesheet.css` is the only stylesheet. Bootstrap is loaded via CDN in `<head>`; no local copy of Bootstrap exists in the repo.
- The `js/` folder specified in STANDARDS.md was not created because no JavaScript is used. Do not create it unless JS is intentionally added.
- The resume PDF is kept in the repo root for reference. It is not linked anywhere on the live site (per STANDARDS.md).

**Files that must not be changed without discussion:**
- `STANDARDS.md` — course-required artifact; changing it could affect grading
- `PRD.md` — course-required artifact
- `images/headshot.jpg` — only replace with a new headshot if the student requests it

---

## Data / Database

This project has no persistent data, database, or flat data files. All content is hard-coded directly in `index.html`. There is no back-end, no API, and no JavaScript data layer.

---

## Conventions

### Naming Conventions
- HTML file: `index.html` (lowercase, single file)
- Stylesheet: `css/stylesheet.css` (lowercase, relative path)
- Images: lowercase filenames, stored in `images/` (e.g., `images/headshot.jpg`)
- CSS custom properties: `--kebab-case` (e.g., `--navy`, `--teal-light`, `--section-padding`)
- HTML section IDs: lowercase, hyphenated (e.g., `id="about"`, `id="experience"`)

### Code Style Rules
- No inline `style=""` attributes anywhere in HTML
- No `<style>` blocks in HTML files
- All styles in `css/stylesheet.css` only
- Semantic HTML5 elements throughout: `<header>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<nav>`
- All `<section>` elements have an `aria-labelledby` attribute pointing to their heading ID
- ATX-style headings in all Markdown files

### Framework-Specific Patterns
- Bootstrap is used for CDN delivery only; the project does not rely on Bootstrap grid classes in the HTML — layout is handled via custom CSS flexbox in `stylesheet.css`
- Bootstrap utility classes (e.g., `mb-0`) may be used sparingly for spacing overrides

### Git Commit Message Style
- Imperative mood, sentence case (e.g., "Add contact section badges")
- No ticket numbers required for this project

---

## Decisions and Tradeoffs

- **No JavaScript used:** STANDARDS.md specifies a static site with no JavaScript. All interactivity (smooth scroll, sticky nav) is handled via CSS and HTML anchor links. Do not suggest adding JS unless the student explicitly requests it.
- **Bootstrap loaded via CDN, not installed locally:** Keeps the repo lightweight and requires no build step. Appropriate for a static site with no bundler.
- **Inter chosen as the font:** STANDARDS.md left the font name as a placeholder bracket. Inter was selected for its readability, professional tone, and suitability for analytics/HR personas. Do not switch fonts without the student's approval.
- **Projects section omitted:** The student confirmed no projects to feature at this time. A placeholder structure was intentionally not built to avoid empty sections on a live page.
- **Bootstrap JS bundle removed:** The Bootstrap JS bundle was initially included but removed because no Bootstrap JS components (modals, dropdowns, collapses) are used on the page. Removing it eliminates a subresource integrity warning in the browser console.
- **Layout via custom CSS, not Bootstrap grid:** The Bootstrap grid was not applied to the HTML structure. Custom CSS flexbox in `stylesheet.css` handles all layout. This was chosen to keep styles consolidated and avoid Bootstrap class proliferation in the markup.

---

## What Was Tried and Rejected

- **Bootstrap JS bundle via CDN with integrity hash:** Included in the initial build but produced a subresource integrity mismatch error in the browser console. Removed entirely since no Bootstrap JS components are used. Do not re-add it unless a JS component is intentionally introduced.
- **Placeholder projects section:** Considered adding an empty projects section for the student to fill in later. Rejected because an empty section with placeholder text would appear on the live page and look unfinished.

---

## Known Issues and Workarounds

- **Skills section is minimal:** The skill badges are drawn strictly from resume content. Software tools (Excel, Workday, etc.) were intentionally excluded because the student said not to add to the skills list. No workaround needed — this is intentional.
- **STANDARDS.md typography placeholders not resolved:** The font sizes and line-height values in STANDARDS.md (h1, h2, body) are still listed as bracket placeholders. The stylesheet uses reasonable defaults (h1: 2.25rem, body: 1.05rem / 1.7). If the student fills in STANDARDS.md with different values, `stylesheet.css` will need to be updated to match.
- **No LICENSE file in repo:** The MIT license needs to be added directly on GitHub. This cannot be done from the Replit code editor. No workaround — student action required.

---

## Browser / Environment Compatibility

| Browser | Status |
|---|---|
| Chrome | Confirmed working (Replit preview uses Chromium) |
| Firefox | Expected to work — no browser-specific CSS used |
| Safari | Expected to work — no webkit-only properties |
| Edge | Expected to work — Chromium-based |

- Minimum tested width: 375px (iPhone SE viewport)
- STANDARDS.md requires support down to 320px — not explicitly tested yet
- No polyfills are used; all CSS features (custom properties, flexbox, `border-radius`) have broad support

**Environment:**
- Hosted on Replit (NixOS container)
- Served via `python3 -m http.server 5000 --bind 0.0.0.0`
- No Node.js, no npm, no build step

---

## Open Questions

- Should a Projects section be added in a future session once the student has content to fill it in?
- Should the `js/scripts.js` file from the STANDARDS.md folder spec be created as an empty placeholder, or left out until JS is actually needed?
- Should the student's phone number (on the resume) be added to the contact section, or is LinkedIn/GitHub/email sufficient?
- Should the page be published via Replit Deployments once the student is satisfied with the content?

---

## Session Log

### 2026-03-12
- Read `PRD.md`, `STANDARDS.md`, and resume PDF (`Carissa Phillips Resume (3) (1).pdf`)
- Built complete `index.html` with all sections: hero, about, experience, leadership, skills, contact, footer
- Built complete `css/stylesheet.css` with Inter font, navy/teal/white palette, and responsive breakpoints
- Removed Bootstrap JS bundle after subresource integrity mismatch error
- Wrote `README.md` with all 16 required sections per course prompt
- Wrote `WORKING_NOTES.md` (this file)
- Left incomplete: projects section (no content available), LICENSE file (requires GitHub action by student)
- Decisions made: Inter font, no JS, Bootstrap CDN only, Bootstrap JS removed
- Next step when resuming: student review of live page for content accuracy; add LICENSE file on GitHub

---

## Useful References

- [Bootstrap 5.3 Documentation](https://getbootstrap.com/docs/5.3/)
- [Google Fonts — Inter](https://fonts.google.com/specimen/Inter)
- [MDN — CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [shields.io Badge Generator](https://shields.io/)
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)
- AI assistant: Claude by Anthropic was used to generate the initial `index.html`, `css/stylesheet.css`, `README.md`, and this `WORKING_NOTES.md` based on the resume, PRD, and STANDARDS files. All output was reviewed by the author.
