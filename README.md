# Anywhere Weather 🌍

A tiny single-page web app: search any city on Earth and see its current
weather plus a 7-day forecast. No sign-up, no API key, no build step —
just open `index.html` in a browser.

Built for **MLH Global Hack Week: Open Source Week** — challenge
**“Hack with a Public API”**.

## Public APIs used

All from [Open-Meteo](https://open-meteo.com/) (free, no key required):

- **Geocoding API** — turns a city name into coordinates
  (`https://geocoding-api.open-meteo.com/v1/search`)
- **Forecast API** — current temperature, feels-like, humidity, wind,
  precipitation and a 7-day daily forecast
  (`https://api.open-meteo.com/v1/forecast`)

## How to run

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## What I built during the week

- City search with instant results for popular cities
- Current conditions card (temperature, feels-like, humidity, wind, precipitation)
- 7-day forecast strip with daily high/low and rainfall
- WMO weather-code descriptions, timezone-aware local times

## License

MIT — see `LICENSE`.
