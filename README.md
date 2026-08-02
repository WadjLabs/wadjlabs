# wadjlabs.ai

The Wadj Labs website — a plain static site served from this repository via GitHub Pages at [wadjlabs.ai](https://wadjlabs.ai).

## Structure

| Path | Purpose |
|---|---|
| `index.html` | The single page. |
| `styles.css` | All styling (theme-aware, no external dependencies). |
| `CNAME` | Custom domain for GitHub Pages (`wadjlabs.ai`). |
| `.nojekyll` | Serve files as-is; skip Jekyll processing. |
| `.github/workflows/pages.yml` | Builds and deploys on every push to `main`. |

No build step, no dependencies. Open `index.html` directly, or serve locally:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Deploying

Pushes to `main` deploy automatically. In the repo's **Settings → Pages**, set
the source to **GitHub Actions**, then point DNS for `wadjlabs.ai` at GitHub
Pages (an `ALIAS`/`ANAME` on the apex to `wadjlabs.github.io`, or the four
Pages `A` records).

