# nwejnkasdf.github.io

Personal homepage of Hyojung Gwon, served at **https://nwejnkasdf.github.io**.

The site is plain HTML and CSS with no build step and no framework. It was written from scratch, not from a template.
Development was assisted by an AI coding tool (Claude Code).

## Files

| File | Purpose |
|---|---|
| `index.html` | The homepage: About, Education, Experience, Projects, Publications, Awards, Contact |
| `style.css` | All styles, including dark mode and the small-screen layout |
| `404.html` | Page shown for addresses that don't exist |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are, without Jekyll |

## Run locally

From the repository folder, start any static file server, for example:

```sh
python -m http.server 8000
```

Then open http://localhost:8000.

## Edit

Each section of `index.html` is a `<section>` with an `id` that matches the navigation link (`#about`, `#education`, and so on).
To add a project, copy one `<article class="project">` block inside `#projects` and change its text.

## Deploy

GitHub Pages deploys the `main` branch from the repository root (Settings → Pages → Deploy from a branch).
Every push to `main` starts the **pages build and deployment** run in the Actions tab; the site updates once it shows a green check.

## Contributing

Issues and pull requests that improve how the site works or looks are welcome.
Please open an issue instead of a pull request for changes to personal content (introduction, education, projects).
