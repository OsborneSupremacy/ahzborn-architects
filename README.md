# Ahzborn Architects

Source for [ahzborn.com](https://ahzborn.com), a one-page site built with [Hugo](https://gohugo.io) and deployed to GitHub Pages.

## Editing

- Profile links: `data/links.yaml`
- Talks: `data/talks.yaml`, with thumbnails in `assets/images` (cropped to 16:9 and resized at build time)
- Certifications: `data/certifications.yaml`, with badges in `assets/images/certifications`
- Title, tagline and description: `hugo.toml`
- Page layout: `layouts/home.html`; styles: `assets/css/main.css`

## Running locally

```sh
hugo server
```

Then open <http://localhost:1313>.

## Deploying

Pushing to `main` runs `.github/workflows/hugo.yml`, which builds the site with Hugo and deploys it to GitHub Pages. The Hugo version is pinned in that workflow.
