# Summit Check

Live mountain conditions, base to summit. This is a design prototype by Taral ([paperprotos.com](https://paperprotos.com)).

**Not for real trip decisions.** Forecasts, routes and hazards are approximate. Always check official sources.

## What's in this folder

| File | What it does |
|---|---|
| `index.html` | The whole app: page, styles and code in one file |
| `share.png` | The preview image shown when the link is shared (1200 × 630) |
| `apple-touch-icon.png` | Home-screen icon on iPhone and iPad |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Home-screen icons on Android and desktop |
| `manifest.webmanifest` | Lets phones and tablets install it like an app |
| `summit-check-logo.svg` | The logo, for your portfolio |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are |

## One thing to edit first

The link-preview tags in `index.html` assume the address **https://summitcheck.paperprotos.com/**.
If you use a different address (for example `https://yourname.github.io/summit-check/`), open `index.html`, search for `summitcheck.paperprotos.com`, and replace it in all 4 places (`canonical`, `og:url`, `og:image`, `twitter:image`). You can do this on GitHub with the pencil icon.

## Data and credits

Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0, free for non-commercial use). Alerts and forecasts from the NOAA National Weather Service. Avalanche danger from avalanche.org. Imagery from Esri, Maxar and Earthstar Geographics. Elevation from Mapzen Terrain Tiles on AWS. Peak photos from Wikipedia and Wikimedia Commons. Place search from GeoNames via Open-Meteo. Posts from Mastodon public timelines. Map library: MapLibre GL JS.
