# Ahzborn Architects

Source for [ahzborn.com](https://ahzborn.com), a site built with [Hugo](https://gohugo.io) and deployed to GitHub Pages.

## Editing

- Profile links: `data/links.yaml`
- Talks: `data/talks.yaml`, with thumbnails in `assets/images` (cropped to 16:9 and resized at build time)
- Certifications: `data/certifications.yaml`, with badges in `assets/images/certifications`
- Blog posts: one folder per post under `content/blog`, with an `index.md` and its images next to it (images are resized to WebP at build time and link to the full-size original)
- Post cover image: set `image` (a file in the post's folder) and `imageAlt` in the post's front matter. It's shown at the top of the post and cropped to 1200×630 for link previews; posts without one use `static/og-image.png`
- Title, tagline and description: `hugo.toml`
- Page layouts: `layouts/home.html`, `layouts/section.html` (blog index) and `layouts/page.html` (post); styles: `assets/css/main.css`

## Running locally

```sh
hugo server
```

Then open <http://localhost:1313>.

## Deploying

Pushing to `main` runs `.github/workflows/hugo.yml`, which builds the site with Hugo and deploys it to GitHub Pages. The Hugo version is pinned in that workflow.
