# Weather Desk

An interactive, API-driven weather web application built with HTML, Tailwind CSS and vanilla JavaScript.

- **Course:** CSE-2340 Software Development I, International Islamic University Chittagong
- **Assessment:** Mini Project 3-4 (MP3-MP4), individual
- **Repository:** `<add GitHub repository URL>`
- **Live site:** `<add Vercel URL>`

## Features

- Search for any city and choose the right match from a list.
- Current temperature, conditions, feels-like temperature, humidity and wind speed.
- Five-day forecast with high/low temperatures and chance of rain.
- Filter the forecast: all days, rain likely (40% or more) or dry.
- Save favourite cities. Saved cities stay after the page is refreshed (`localStorage`).
- Loading, empty and error messages for every request.
- Responsive layout for phones, tablets and desktops.

## Requirements Covered

| Requirement | Where it is in the code |
|-------------|-------------------------|
| DOM manipulation and dynamic rendering (MP3) | `renderSearchResults()`, `renderCurrent()`, `renderForecast()`, `renderSavedCities()` |
| Event handling and JavaScript logic (MP3) | Event sections 8 to 12 (`addEventListener`); `map()`, `filter()`, `find()`, `some()`, `forEach()` |
| API integration and async operations (MP4) | `searchCities()` and `loadWeather()` using `fetch()` and `async/await`, with loading, error and empty states |
| Local Storage (MP4) | `readSavedCities()` and `writeSavedCities()`, key `weather-desk-saved-cities` |

## APIs Used

Both are free and need no API key.

- [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) to turn a city name into coordinates.
- [Open-Meteo Weather Forecast API](https://open-meteo.com/en/docs) for current weather and the daily forecast.

Weather data by Open-Meteo.com. Location data from GeoNames.

## How to Run

1. Download or clone the repository.
2. Open `index.html` in a web browser.

An internet connection is needed for the weather data, the Tailwind CSS CDN and the Google Fonts. No installation or build step is required.

## Project Structure

```
weather-desk/
├── index.html   Page structure, Tailwind styling and JavaScript
└── README.md
```

## Where to Change Things

| To change | Edit |
|-----------|------|
| Rain chance used by the "Rain likely" filter | `RAIN_CHANCE_LIMIT` in section 2 |
| Number of cities shown in search results | `MAX_SEARCH_RESULTS` in section 2 |
| Number of forecast days | `forecast_days=5` in `loadWeather()` |
| Temperature or wind units | `&temperature_unit=` / `&wind_speed_unit=` in the forecast URL, and the `°C` / `km/h` text in `renderCurrent()` |
| Weather descriptions and icons | `weatherCodes` and `iconShapes` in section 2 |
| Colours | Tailwind classes such as `cyan-700` and `slate-900` in the HTML |
| Saved-cities storage key | `STORAGE_KEY` in section 2 |

## AI-Assisted Development Log

_To be completed by the student._

**Problem understanding**

**AI tool(s) used and representative prompts**

**What AI suggested, and what I accepted, changed or rejected**

**Implementation decisions and reasons**

**Tests performed and results**

**One error investigated and how it was fixed**

**What I can now do independently**
