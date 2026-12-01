# GAMES.GG GTA 6 Clothing Store Map

Live: https://therealog7.github.io/gta6-clothing-map/

## Embed on games.gg

```html
<iframe
  src="https://therealog7.github.io/gta6-clothing-map/?share=https%3A%2F%2Fgames.gg%2Fguides%2FYOUR-GUIDE-SLUG"
  title="GTA 6 clothing store map"
  style="width:100%;height:720px;border:0;border-radius:12px"
  loading="lazy"
  allow="clipboard-write"></iframe>
```

Under 760px wide the store list turns into a bottom sheet, so the same iframe works on phones (use about 640px height there).

## URL options

| Option | Example | What it does |
|---|---|---|
| `cat` | `?cat=Footwear` | Opens with one store type selected |
| `store` | `?store=s020` | Opens with one store selected (ids are in stores.json) |
| `q` | `?q=Ocean Beach` | Opens with a search filled in |
| `theme` | `?theme=light` | Light theme |
| `share` | `?share=<games.gg page URL>` | "Copy link" buttons point to the games.gg page, not this host |

When someone picks a store, the page sends `{type: "gtamap:select", id, name}` to the parent page with `postMessage`, so games.gg can track it in analytics.

## Data

`stores.json` holds all 113 stores. `x`/`y` are pixels on Rockstar's official 2805 x 3840 Leonida map poster. `confidence: "county"` means only the county is known, so the pin sits in the middle of that county. The page shows these the same as other pins.

Store names and areas come from public guides (PowerPyx, tech4gamers, The Click). Map art: Grand Theft Auto VI, Rockstar Games.
