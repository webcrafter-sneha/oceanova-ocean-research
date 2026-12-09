# Oceanova React v3

## Run
```bash
npm install
npm run dev
```
Open the Local URL Vite prints. Build with `npm run build`.

## Features
- Cinematic animated ocean hero and scroll experience
- Clickable species profiles, search and Fish/Plants/Ice categories
- Water lab: temperature, salinity, pH, oxygen, turbidity, clarity
- Region selector linking to official ocean data sources
- Clickable ocean depth zones
- Responsive React + Vite app

## Exact hero image
The hero uses a cinematic underwater photo as a stand-in. To use the exact Oceanova image from the earlier chat, save it as `public/oceanova-hero.jpg` and change `hero` in `src/main.jsx` to `/oceanova-hero.jpg`.

## Data accuracy
Water lab figures are educational reference context, not live regional readings. The region links open official data portals; the application does not fabricate real-time values. Copernicus Marine Viewer provides current mapped variables including temperature, salinity, currents, sea ice, pH and oxygen. NOAA World Ocean Atlas provides quality-controlled climatological profiles.
