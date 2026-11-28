# Natthanon Samranjai · Portfolio

Personal portfolio website: who I am, my skills, selected projects, experience, and contact details.

**Live site:** https://wanth092.github.io/

## Tech

- Plain HTML, CSS, and JavaScript, with no framework and no build step
- Fonts: Plus Jakarta Sans and JetBrains Mono (Google Fonts)
- Hosting: GitHub Pages (deploys from the `main` branch)

## Structure

```
index.html        page content (Hero, About, Skills, Projects, Experience, Contact)
styles.css        layout, colors, responsive rules (breakpoints at 960px and 720px)
main.js           mobile menu, active-section highlight, footer year
assets/           profile photo, CV (PDF), favicon
VIBE_CODING.md    how this site was built with AI (assignment write-up)
```

## Run locally

```bash
python -m http.server 5510
# open http://localhost:5510
```

## Updating project screenshots

Each project has a placeholder block marked with a `TODO` comment in `index.html`.
Put the image in `assets/projects/` and replace the placeholder `div` with:

```html
<div class="shot"><img src="assets/projects/your-image.png" alt="What the screenshot shows"></div>
```
