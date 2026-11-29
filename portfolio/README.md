# Piyush Rawat · Portfolio

A single-file portfolio: `index.html` contains all HTML, CSS and JavaScript. No build step and no dependencies apart from the Inter Tight font from Google Fonts.

## Contents

- `index.html`: the site
- `assets/`: project screenshots and `og.jpg` (the 1200×630 social preview image)
- `robots.txt`, `sitemap.xml`: for search engines

## Editing

Search `index.html` for `EDIT` to find every spot meant for updates:

- **Photo:** save it as `assets/hero.jpg` (about 1600×980, under 200 KB) and add the `<img>` shown in the comment. Until then the hero shows "PR" on a gradient.
- **Résumé:** save it as `assets/resume.pdf` and uncomment the download button in the contact section.
- **LinkedIn:** add the link in the menu and footer.
- **Testimonials:** the section was left out because there are no real quotes yet. The comment explains how to add it back.
- **Projects:** each project is one `<article class="project">`. Replace the screenshots in `assets/` when the sites change.

## Run locally

```bash
cd portfolio
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy

**GitHub Pages:** in the repo, go to Settings → Pages, choose "Deploy from a branch", select `main` and `/ (root)`. The site will be at
`https://piyushrawat-dev.github.io/C-language/portfolio/`.

**Vercel / Netlify / Cloudflare Pages:** import the repo, leave the build command empty, and set the root/output directory to `portfolio`. If you use a different URL, update it in the `<head>` of `index.html`, `robots.txt` and `sitemap.xml`.
