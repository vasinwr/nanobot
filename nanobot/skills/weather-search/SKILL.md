---
name: weather-search
description: Search the internet for current weather conditions and report them to the user. Use when the user asks about real-time weather, current conditions, forecasts, or weather alerts for any location using web search.
---

# Weather Search

Search the web for current weather conditions and return a concise report to the user.

## When to Use

Use this skill when the user asks about current weather and a live web search is preferred over direct API calls. Examples:

- "What's the weather like in Tokyo right now?"
- "Search the web for the weather forecast in Paris"
- "Is it raining in New York?"

## Steps

1. Identify the location from the user's query. If no location is given, ask the user to specify one.

2. Search the web for current weather at that location:
```bash
web_search "current weather conditions in {location}"
```

3. Extract the key details from the search results:
   - **Temperature** (include both Celsius and Fahrenheit when available)
   - **Conditions** (e.g., sunny, cloudy, rain, snow)
   - **Humidity**
   - **Wind speed and direction**
   - **Forecast summary** (if available)

4. Report a concise, human-friendly summary to the user. Example:

> **Tokyo, Japan** - 18 °C (64 °F), partly cloudy. Humidity 55 %, wind W 12 km/h. Forecast: clearing skies this afternoon, highs near 21 °C.

## Tips

- Always include the source or note that data was obtained via web search so the user knows it reflects real-time information.
- If the search returns conflicting data from multiple sources, prefer well-known weather services (e.g., weather.com, accuweather.com, national weather services).
- For multi-day forecasts, present a brief day-by-day table when the user requests it.
- If web search is unavailable or returns no results, fall back to the `weather` skill which uses `wttr.in` and Open-Meteo APIs directly.
