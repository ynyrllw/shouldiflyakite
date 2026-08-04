# Should I Fly a Kite?

**https://shouldiflyakite.com** — a free kite-flying weather checker. Enter any location and get a live 0–100 kite score: wind 45%, gusts 25%, rain 20%, temperature 10%. Over 80 is a YES, 50–79 is an EH, under 50 is a NOPE.

## What's here

This repo publishes the public API docs for the site:

- `openapi.json` — the full OpenAPI 3.0 spec (live at `/openapi.json`)
- `llms.txt` — an LLM-friendly index of the site for AI assistants (live at `/llms.txt`)
- Every content page also renders as markdown: send `Accept: text/markdown` on any page request (e.g. guides, city pages).

## The site

- **Forecast** — live score, verdict, and a two-day hourly timeline for any location.
- **Cities** — filterable "best cities to fly a kite" pages by month, region and wind; every combination has its own shareable page.
- **Statistics** — kite flying statistics: windiest cities, best kite cities, good kite days per year.
- **Guides** — how to read the wind, choose a kite, and where to fly.

No API key, no cookies, no tracking. Wind data courtesy of [Open-Meteo](https://open-meteo.com/).

## Base URL

```
https://shouldiflyakite.com
```

See `openapi.json` for the full API surface: `/api/weather` (live forecast), `/api/climate` (monthly averages for a city slug), `/api/geocode`, and more.
