# CeDEx China Conference Site

Official conference website for CeDEx China (GitHub Pages).

Live site: https://cedex-china.github.io/conference/

## Local Preview

Use Jekyll (required for Liquid templates and `_data` rendering):

```sh
bundle install
bundle exec jekyll serve --livereload
```

Open: http://127.0.0.1:4000/conference/

In the dev container, Jekyll listens on `0.0.0.0` so port forwarding works.
Use the forwarded URL above (or the VS Code Ports tab), not the `0.0.0.0`
listening address printed by Jekyll.

## Deployment

Push to `main` to trigger GitHub Actions deployment.

Required repo setting:
Settings → Pages → Source: GitHub Actions

Workflow file:
`.github/workflows/deploy.yml`

## Common Content Updates

- Home page conference entries: `_data/editions.yml` (use `upcoming` or `past` for the displayed group; entries retain their file order; omit `url` for entries without a page)
- 2027 page content: `2027/index.html`
- 2026 page content: `2026/index.html`
- Speaker/schedule/navigation data: `_data/2026/*.yml`
- Shared layout: `_layouts/conference.html`
- Shared styles: `css/shared/*`
- 2026 styles: `2026/css/*`

## Contact

CedexChina@nottingham.edu.cn
