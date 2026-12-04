# React Weather App (WeatherNow)

A responsive, multi-page weather app made with React, React Router and the Open-Meteo API.

## What the app does
- **Three pages** with React Router: Home (`/`), About (`/about`) and Contact (`/contact`). One Navbar is shared by all pages and changes pages without reloading.
- **Live weather:** when the app opens it loads the weather for Kathmandu (using `useEffect`). A dropdown lists 6 cities; choosing a different city fetches new temperature, humidity and conditions.
- **Saved settings:** the temperature unit (°C / °F) and the theme (light / dark) are saved in `localStorage`, so they stay after a refresh or restart.
- **Contact form** with Name, Email and Message fields, each with a matching `<label>`.

## API choice
I used **Open-Meteo** (https://open-meteo.com/en/docs) because it is free for non-commercial use and does **not need an API key**, so the project runs straight after install. Example request:

    https://api.open-meteo.com/v1/forecast?latitude=27.7172&longitude=85.324&current=temperature_2m,relative_humidity_2m,weather_code,wind_speed_10m

The API gives the temperature in Celsius. The app converts it to Fahrenheit itself, so changing the unit does not need a new request.

## API keys / environment variables
None are needed.

## How to run it
You need Node.js 18 or newer.

    npm install
    npm run dev

Then open http://localhost:5173 in the browser.

To make a production build: `npm run build`

## Folder structure
    src/
      components/   Navbar.jsx, WeatherCard.jsx
      pages/        Home.jsx, About.jsx, Contact.jsx
      hooks/        useLocalStorage.js
      services/     weatherApi.js (the fetch call)
      data/         cities.js, weatherCodes.js
      App.jsx       the routes + saved settings
      main.jsx      starts the app
      styles.css    all the styles (light/dark + mobile)

## Avoiding infinite render bugs
The `useEffect` in `Home.jsx` has `[city]` as its dependency list, so it only runs on the first load and when the city changes. It also has a cleanup (`ignore = true`) so an old, slow response cannot replace the new city's data.

## Reset the saved settings
Open DevTools → Application → Local Storage and delete the `unit` and `theme` keys.
