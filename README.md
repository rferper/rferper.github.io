# Raquel's personal website

A Hugo site using the [Fieldnotes theme](https://github.com/maxfettinger/fieldnotes).

## Preview locally

Install Hugo Extended and run:

```powershell
hugo server -D
```

Open http://localhost:1313/. The `-D` option includes draft pages in the local preview.

## Content

- `content/_index.md`: homepage introduction
- `content/research.md`: research outputs
- `content/garden/`: selected notes for the public Digital Garden
- `content/projects/`: projects in progress
- `content/creative/`: sewing and craft projects
- `content/photography/`: photo albums
- `hugo.toml`: site settings and navigation

Keep private Obsidian notes outside this repository. Copy only a note you have reviewed and chosen to publish into `content/garden/`. Drafts in a public source repository are still visible in GitHub, so do not put private material here.

## Publishing

The GitHub Actions workflow in `.github/workflows/hugo.yaml` builds the site and deploys it to GitHub Pages when changes are pushed to `main`. The generated `public/` directory and temporary working files are not committed.
