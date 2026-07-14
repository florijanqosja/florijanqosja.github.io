# florijanqosja.github.io

Personal portfolio site for **Florijan Qosja** — a single static page (`index.html`) hosted on GitHub Pages.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | The whole site (HTML + CSS + JS inline). |
| `resume.html` | Source template for the downloadable résumé PDF. |
| `static/me.png` | Profile photo used on the site and in the résumé. |
| `static/resume.pdf` | Generated résumé — this is what the site's "Resume" button links to. |
| `static/*.pdf` | Research papers (`paper.pdf`, `project_paper.pdf`). |
| `static/*Logo.*` | Company / project logos. |

## Regenerating the résumé PDF

`static/resume.pdf` is **generated from `resume.html`** — it is not edited by hand. When you change your
experience, projects, skills, or photo, edit `resume.html` and re-render the PDF.

The build uses headless Google Chrome (already installed on macOS), so there are no extra dependencies.

### macOS

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=static/resume.pdf \
  resume.html
```

### Linux

```sh
google-chrome --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=static/resume.pdf \
  resume.html
```

Run the command **from the repository root** so the relative path to `static/me.png` in `resume.html`
resolves correctly. The page size (A4) and margins are set via `@page` CSS inside `resume.html`.

### Preview before committing

Open `resume.html` directly in a browser, or render a PNG to eyeball the layout:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --window-size=900,1500 \
  --screenshot=preview.png resume.html
```

### Updating the photo

`resume.html` and `index.html` both point at `static/me.png`. Replace that file (keep a roughly square image),
then regenerate the PDF with the command above. A square source photo crops cleanly into the circular frame.

> **Tip:** `me.png` is embedded into the PDF at full resolution. If the source image is large, the PDF can get
> heavy. Downscaling `me.png` to ~400×400 keeps `static/resume.pdf` small with no visible quality loss.

## Local preview of the site

It's a plain static file — open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Hosted via GitHub Pages from the `main` branch. Pushing to `main` publishes the site.
```
