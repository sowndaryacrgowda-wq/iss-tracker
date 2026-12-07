# Live ISS Tracker

A web app that shows where the International Space Station is right now. It updates every 5 seconds, draws the ISS's recent path on a world map, and shows its speed, height, and the country it is flying over.

**Live demo:**  https://sowndaryacrgowda-wq.github.io/iss-tracker/

![ISS Tracker screenshot](screenshots/app.png)

## Features

- Live ISS position on an interactive map, refreshed every 5 seconds
- Trail showing the ISS's recent path
- Latitude, longitude, speed (km/h), and height (km)
- Shows which country or ocean the ISS is over
- Tells you if the ISS is in sunlight or in Earth's shadow
- Handles API errors and retries automatically

## How it works

1. The page asks the [Where the ISS at?](https://wheretheiss.at/w/developer) API for the ISS's position (`/v1/satellites/25544`).
2. It asks the same API which country is under those coordinates (`/v1/coordinates/{lat},{lon}`).
3. The map (Leaflet + OpenStreetMap) moves the marker and extends the trail.
4. This repeats every 5 seconds.

No API key or backend is needed. It is one HTML file using plain JavaScript.

## API testing with Postman

Before building the page, I tested the API in Postman. The collection is in the `postman` folder.

Tests included:
- Status code is 200
- Latitude is a number between -90 and 90
- Longitude is a number between -180 and 180
- Satellite name is `iss`

![Postman run results](screenshots/postman-results.png)

## Run it yourself

1. Download `index.html`.
2. Open it in a browser with an internet connection.

To import the tests, open Postman, click **Import**, and choose the file in the `postman` folder.

## Tech used

HTML, CSS, JavaScript (fetch API), Leaflet, REST APIs, Postman, GitHub Pages

## What I learned

- How REST APIs work: requests, responses, JSON, and status codes
- How to write automated API tests in Postman
- How to fetch data in JavaScript and show it on a page
- How to handle errors when an API fails
- How to deploy a project with GitHub Pages

## Credits

- ISS data: [Where the ISS at?](https://wheretheiss.at/)
- Map: [Leaflet](https://leafletjs.com/) and [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors
