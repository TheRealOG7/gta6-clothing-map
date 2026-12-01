# GAMES.GG GTA 6 Clothing Store Map

Live (temporary host): https://therealog7.github.io/gta6-clothing-map/

A single static page. No build step, no backend, no API keys. Files:

| File | What it is |
|---|---|
| `index.html` | The whole app (Leaflet 1.9.4 from cdnjs, GAMES.GG Paper tokens) |
| `stores.json` | All 113 stores with pixel positions on the map |
| `leonida.jpg` | Rockstar's official Leonida map poster (2805 x 3840) |
| `og.jpg` | 1200 x 630 social share image |
| `logo.svg` | GAMES.GG logo used in the share image |

## Embed on games.gg (for now)

```html
<iframe
  src="https://therealog7.github.io/gta6-clothing-map/?share=https%3A%2F%2Fgames.gg%2Fguides%2FYOUR-GUIDE-SLUG"
  title="GTA 6 clothing store map"
  style="width:100%;height:720px;border:0;border-radius:12px"
  loading="lazy"
  allow="clipboard-write; web-share"></iframe>
```

- `web-share` lets the Share button open the phone's share sheet from inside the iframe. `clipboard-write` lets desktop copy the link.
- Under 760px wide the store list becomes a bottom sheet, so the same iframe works on phones (about 640px height there).

## Moving it onto games.gg (recommended)

1. Copy the 5 files above to a games.gg path, for example `games.gg/tools/gta6-clothing-map/`.
2. Update the absolute URLs in the `og:` and `twitter:` meta tags in `index.html` to the new address.
3. Add the response header `Content-Security-Policy: frame-ancestors 'self' https://games.gg` so other sites cannot embed it. This only works as a server header, not a meta tag, and GitHub Pages cannot set headers.
4. Take the GitHub Pages copy down once the games.gg version is live.

Hosting it first-party also keeps the visited list in normal first-party storage instead of partitioned third-party iframe storage.

## Features

- Filter by store type, search by name or area, URL keeps the current state.
- **Mark visited**: tick stores in the popup or the list. Progress bar shows "N of 113 visited" (per filter). "Hide visited" hides ticked stores. Saved in `localStorage` key `gtamap:visited:v1` on the player's device, no login.
- **Share**: on phones opens the system share sheet, on desktop copies a link. Store links add `?store=<id>`. A second Share button shares the player's progress.

## URL options

| Option | Example | What it does |
|---|---|---|
| `cat` | `?cat=Footwear` | Opens with one store type selected |
| `store` | `?store=s020` | Opens with one store selected (ids are in stores.json) |
| `q` | `?q=Ocean Beach` | Opens with a search filled in |
| `theme` | `?theme=light` | Light theme |
| `share` | `?share=<games.gg page URL>` | Shared links point to the games.gg page, not this host |

## Events for analytics

The page sends these to the parent page with `postMessage`:

- `{type: "gtamap:select", id, name}` when someone opens a store
- `{type: "gtamap:visited", id, name, visited, total}` when someone ticks or unticks a store

## Data

`stores.json` holds all 113 stores. `x`/`y` are pixels on the map image. `confidence: "county"` means only the county is known, so the pin sits in the middle of that county. The page shows these the same as other pins.

Pin icons follow the GTA 6 map legend shapes (shirt for clothing, sneaker for shoes, scissors for barbers and salons, heart with banner for tattoos), drawn by GAMES.GG. Colours split the store types for filtering.

Store names and areas come from public guides (PowerPyx, tech4gamers, The Click). Map art: Grand Theft Auto VI, Rockstar Games.
