# MGS Sim

A free, browser-based microgrid and power system analysis tool.

Draw a single-line diagram (buses, lines, transformers, utility, diesel generators, solar PV, BESS, loads, capacitors), then run:

- **Load flow**: full AC Newton-Raphson, with voltage, voltage-drop and loading alerts
- **Short circuit**: three-phase bolted faults at every bus (IEC 60909-based)
- **Live 24 h**: 15-minute PV + BESS + diesel dispatch with SOC tracking, fuel use and renewable share

It also does Excel template import/export and JSON save/load. Everything runs in the visitor's browser, so there is no server or database. Projects are saved in the browser's local storage.

> An engineering aid for screening and teaching. It is not a certified replacement for commercial software. Verify designs, protection settings and CSP technical evaluations with validated tools and data.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Sign in at github.com and create a **New repository**, for example `mgs-sim`. Set it to **Public**. (GitHub Pages on a private repo needs a paid plan.)
2. On the new repo page, click **uploading an existing file**. Drag in `index.html`, `favicon.svg`, `README.md` and `.nojekyll`, then click **Commit changes**.
   - `.nojekyll` is a hidden file, so your file browser may not show it. It is optional; the site works without it.
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then click **Save**.
4. Wait 1–2 minutes and refresh. Your site will be live at:
   `https://<your-github-username>.github.io/mgs-sim/`

### Updating the site
Upload a new `index.html` to the repo (Add file → Upload files) and commit. Pages redeploys automatically.

### Custom domain (optional)
In **Settings → Pages → Custom domain**, enter your domain (e.g. `mgssim.example.ph`). At your DNS provider, add a `CNAME` record pointing to `<your-github-username>.github.io`, then tick **Enforce HTTPS**.

## Run locally
Double-click `index.html` to open it in a browser. An internet connection is needed for the Inter fonts and the SheetJS (Excel) library, which load from CDNs.
