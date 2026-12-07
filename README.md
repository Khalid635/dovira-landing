# DOVIRA landing page

Source for the DOVIRA product website, live at https://getdovira.vercel.app.

- `index.html` — the full landing page (self-contained, no build step)
- `demo-2min.mp4` — the 2-minute demo video embedded on the page
- `dovira-hero.mp4` / `dovira-hero.webm` / `dovira-hero-poster.jpg` — hero video and its poster frame

## Run locally

No dependencies and no build step. Open `index.html` in a browser, or serve the folder with any static file server, e.g.:

```bash
python -m http.server 8000
```

## Deploy

Deployed on Vercel from this repository; pushing to `main` publishes the update.

Download buttons link to the [DOVIRA GitHub Releases](https://github.com/Khalid635/dovira/releases) page (latest pre-release first) rather than a pinned version, so the page stays correct across releases.
