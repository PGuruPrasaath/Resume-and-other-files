# Guru Prasaath Pushparaj — Portfolio

Predictive maintenance, condition monitoring, digital twins and ML for engineering systems.

**Live site:** https://guru-prasaath.github.io/

Three editions of the same page (F1 and Rocket open in light theme; the sun icon toggles dark), switchable from the "Edition" pill in the bottom corner:

| File | Edition | Theme |
|---|---|---|
| `index.html` | Classic | Clean dark/light, vibration-signal hero |
| `f1.html` | F1 | Start lights, live lap telemetry (speed/throttle/brake), sector colours, carbon fibre |
| `rocket.html` | Rocket | Countdown, ascent-trajectory hero, starfield, scroll altimeter, "systems check" |

Want a different edition as the landing page? Rename that file to `index.html` (and update the switcher links).

## Deploy on GitHub Pages
1. Create a public repo named `guru-prasaath.github.io`.
2. Upload `index.html`, `f1.html`, `rocket.html` and this README to the repo root.
3. **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main` / `(root)` → Save.
4. Live in about a minute at `https://guru-prasaath.github.io/` (F1: `/f1.html`, Rocket: `/rocket.html`).

Plain HTML/CSS/JS, no build step; only external resource is Google Fonts.
