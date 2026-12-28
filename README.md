# Should I Fly a Kite?

**[https://shouldiflyakite.com](https://shouldiflyakite.com)** — a free kite-flying weather checker. Enter any location and get a live 0–100 kite score plus a plain verdict: **YES, EH… or NOPE**.

- **Live forecasts** from [Open-Meteo](https://open-meteo.com/) (wind, gusts, rain probability, temperature, 48-hour hourly breakdown).
- **Monthly climate averages** from a 3-year daily Open-Meteo archive for **536 cities**.
- **Kite score weights:** wind 45%, gusts 25%, rain 20%, temperature 10%, with safety caps for extreme wind and rain. Full rules on the [methodology page](https://shouldiflyakite.com/methodology).
- **Cost and privacy:** free, no API key, no accounts, no cookies. Aggregate visitor counts use self-hosted Umami. About the project: [shouldiflyakite.com/about](https://shouldiflyakite.com/about).

## What's in this repo

- `openapi.json` — OpenAPI 3.0 specification for the public API (also live at [shouldiflyakite.com/openapi.json](https://shouldiflyakite.com/openapi.json)).
- `llms.txt` — LLM-friendly site index (also live at [shouldiflyakite.com/llms.txt](https://shouldiflyakite.com/llms.txt)).

## API examples

Base URL: `https://shouldiflyakite.com`

```bash
# Live weather for a coordinate (London): current conditions + 2-day hourly data
curl -s "https://shouldiflyakite.com/api/weather?lat=51.5074&lon=-0.1278"

# Search cities to get coordinates and slugs
curl -s "https://shouldiflyakite.com/api/geocode?q=london"

# Monthly kite climate averages for one city slug
curl -s "https://shouldiflyakite.com/api/climate?city=london"

# Full baked monthly climate dataset for all 536 cities
curl -s "https://shouldiflyakite.com/api/climate"
```

`climate` entries return `{name, country, slug, source, months:[{month, temp_c, precip_mm, wind_mph, gust_mph, good_days}]}`. A **good kite day** has daily mean wind 8–25 mph, gusts ≤31 mph and under 2 mm of precipitation.

## Markdown pages (no HTML parsing needed)

Every content page returns clean Markdown when you send `Accept: text/markdown`:

```bash
curl -s -H "Accept: text/markdown" https://shouldiflyakite.com/city/london/best-time-to-fly-a-kite
curl -s -H "Accept: text/markdown" https://shouldiflyakite.com/kite-weather-apps
curl -s -H "Accept: text/markdown" https://shouldiflyakite.com/methodology
```

Supported page types: `/city/*`, `/city/*/best-time-to-fly-a-kite`, `/locations`, `/cities` and filter pages, `/statistics*`, `/guides*`, `/glossary*`, `/compare*`, `/kite-weather-apps`, `/about` and `/methodology`.

## Explore the site

- [Statistics](https://shouldiflyakite.com/statistics) — windiest cities, best kite cities, good kite days per year.
- [Guides](https://shouldiflyakite.com/guides) — how to read the wind, choose a kite and fly safely.
- [Kite weather apps compared](https://shouldiflyakite.com/kite-weather-apps) — honest 6-app comparison with a stated methodology.
- [Glossary](https://shouldiflyakite.com/glossary) — kite score, wind gusts, Beaufort scale, knots and more.

Bug reports, data corrections and API questions: open an issue on this repository.
