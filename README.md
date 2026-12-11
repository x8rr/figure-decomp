# figure-decomp

A local mirror of **Figure OS**, a browser-based "desktop OS" web app, ripped from
<https://base-figure.figure-softwares.workers.dev/> so it can be read, studied and run offline.

> Not my project. All code, art and videos belong to their original authors. This is an
> unmodified copy of the site's static files plus a tiny local server.

## Run it

You need Python 3. No other dependencies.

```bash
python3 serve.py        # then open http://localhost:8787
```

`serve.py` mimics Cloudflare's routing (`/set-up` → `set-up.html`). Opening `index.html`
straight from disk half-works, but the first-run redirect gets confused over `file://`.

On first load you get the setup wizard (`set-up.html`). Finish or skip it and the desktop boots.
Setup state lives in your browser's `localStorage` (`figure_os_step1_v8`), so clear site data
to see the wizard again.

## What's inside

| Path | What it is |
| --- | --- |
| `index.html` | Desktop shell: boot screen, lock screen, dock, windows |
| `script.js` | Basically the whole OS (window manager, apps, widgets, settings) |
| `style.css` | All the desktop styling |
| `set-up.html` | First-run onboarding wizard |
| `script/Apps/*/` | Individual apps loaded into windows (AppStore, Settings, Ps5, FigureCloud, Wallpaper, …) |
| `Videos/` | Boot animation, logos and the video wallpapers (most of the repo's size) |
| `sw.js` | Scramjet proxy service worker (see below) |
| `serve.py` | Local static server; not part of the original site |

## What doesn't work offline

- **Iframe apps.** Discordd, FigTube, Cine, Crunchy, Web, Airdrop, VM, Android and Cini are
  just one-line wrappers around other websites. Those sites were never part of this one and
  aren't mirrored.
- **The proxy.** `sw.js` imports `/scramjet.all.js`, which already 404s on the live site.
- **Remote content.** App icons are hotlinked from third-party CDNs, the Wallpaper apps pull
  from a remote API, and the Ps5 app downloads its game list from a GitHub repo at runtime.
  All of these need an internet connection.
- One web font (Azonix) is CORS-blocked on `localhost`, so some headings use a fallback font.
