# Cloud City Weather (CCW)

A clean, mobile-friendly light cloud-mode weather web app inspired by Bespin’s luminous clouds with soft rose and warm sandstone accents. Built with plain HTML, CSS, and JavaScript — no build step, no Node.js, no login, and no API keys required.

## Features
- **Current Weather & Geolocation**: Use browser geolocation or search any city worldwide with instant autocomplete, plus a `°F / °C` (`mph / km/h`) toggle.
- **Plain-Text Weather Summary**: Narrative overview of current conditions and the next 12 hours, broken down across the next 4, 4–8, and 8–12 hours, plus key alerts and highlights (storms, ice/snow, rain totals, gusts, visibility, UV, temperature swings, and daylight timing).
- **Personalized Outdoor Comfort Profile**: Tune your ideal feels-like temperature range, max humidity, max wind speed, rain tolerance, and sky vibe (or pick a preset like *Cloud City Local*) to see whether you’ll be comfortable outside now and your best outdoor window over the next 24 hours.
- **Interactive 24-Hour Graphic**: Continuous hourly graph with values directly on each dot, toggleable **Temp**, **Feels Like**, **Precip** (with rain/snow/mix icons and red hail/ice risk dots), and **Humidity** lines, standout **NOW** marker, and subtle Sunrise/Sunset markers.
- **Live Precipitation Radar**: Interactive pan/zoom light-mode radar map with animated playback and timeline scrubber.
- **Interactive 7-Day Forecast**: Days of the week with dates, precipitation chance, weekly temperature range bars, and tap-to-expand hour-by-hour forecasting (with both Hourly List and Graph views when hourly data is available).

## Data Sources
- Weather & Geocoding: [Open-Meteo](https://open-meteo.com/)
- Live Radar: [RainViewer](https://www.rainviewer.com/)
- Light Basemap & Labels: Esri Light Gray Canvas

## Usage
Open `index.html` directly in any modern browser, or host it as a static page (e.g., GitHub Pages) to use browser geolocation on iPhone/mobile.
