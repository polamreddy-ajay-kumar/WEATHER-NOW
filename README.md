# WeatherNow: City Weather Dashboard

**SkillMe Full Stack Engineer Virtual Internship — Week 3**

A responsive weather dashboard that shows live weather for any city using the free [Open-Meteo API](https://open-meteo.com/) (no API key needed).

## Features
- Search any city and see its current temperature, condition, wind speed, humidity and a 7-day forecast
- Two chained API calls with `async/await`: city name → coordinates (Geocoding API) → weather (Forecast API)
- "Loading..." message while data is fetched, and the Search button is disabled to stop repeated requests
- "City not found" message for unknown cities, and a friendly message for network or server errors
- °C/°F toggle that works with live data (temperatures are stored in Celsius and converted only when rendering)
- Weather icons and emojis chosen from Open-Meteo weather codes
- Page background tint changes with the current condition
- **Stretch goal:** "My Location" button using `navigator.geolocation` (skips the geocoding step)
- Accessible search form, responsive layout, icons embedded in the code (no separate image files)

## Project files
- `index.html` — page structure
- `style.css` — layout, styling and responsive rules
- `script.js` — API calls (`getCoordinates`, `getWeather`), data conversion (`toAppData`), render functions, weather code helpers, toggle, search and location handling

## How it works
1. `getCoordinates(city)` calls `https://geocoding-api.open-meteo.com/v1/search` and returns the first match (or `null` when there is no `results` field).
2. `getWeather(lat, lon)` calls `https://api.open-meteo.com/v1/forecast` for current weather and 7 daily values.
3. `toAppData()` converts the response into the same shape as `sampleWeather`, so the Week 2 render functions keep working.

## Run locally
Open `index.html` in a modern browser with an internet connection (needed for the weather API and the Google Fonts). "My Location" needs a secure page (https such as GitHub Pages, or localhost) and your permission.
