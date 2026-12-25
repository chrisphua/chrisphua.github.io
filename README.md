# chrisphua.github.io

Static files in `site/`, published to GitHub Pages by `.github/workflows/ci.yml` on every
push to `main`. No build step.

- `site/index.html` — blank for now.
- `site/apps/<App>/` — each app's privacy and support pages; its front page only leads there.
  App Store and Google Play listings link to these addresses, so keep the paths stable.
- `site/app-ads.txt` — the ad networks check it.

Releases of this repo host app downloads: Ganymede's pianos and drum kits (the app fetches
them from here, so never delete those releases or make this repo private), and MyDownloader (the `MyDownloader` release is replaced in place by
MyDownloader's own release workflow). Support questions arrive as this repo's issues.
