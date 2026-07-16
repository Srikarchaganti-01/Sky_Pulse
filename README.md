<div align="center">

# Sky Pulse

**Real-time weather information powered by location and APIs.**

[![Live Demo](https://img.shields.io/badge/demo-live-brightgreen?style=flat-square)](https://srikarchaganti-01.github.io/Sky_Pulse/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](#license)
[![API](https://img.shields.io/badge/API-OpenWeather-EB6E4B?style=flat-square)](#api-integration)
[![Deployment](https://img.shields.io/badge/deployed%20on-GitHub%20Pages-181717?style=flat-square&logo=github)](https://srikarchaganti-01.github.io/Sky_Pulse/)

[Live Demo](https://srikarchaganti-01.github.io/Sky_Pulse/) · [Repository](https://github.com/Srikarchaganti-01/Sky_Pulse)

</div>

<br>


<br>

## Overview

Sky Pulse retrieves a user's current coordinates through the browser's Geolocation API and fetches live weather data for that location from the OpenWeather API. It demonstrates frontend API integration end to end — from requesting a browser permission, through an asynchronous network call, to rendering the result in a dynamic interface — built entirely with vanilla JavaScript.

## Features

| Category | Details |
|---|---|
| Location detection | Requests browser permission and retrieves current latitude/longitude |
| Automatic fetching | Coordinates are passed directly to the OpenWeather API on load |
| Weather data | Temperature, weather condition, location name, and additional metrics (humidity, wind, etc.) |
| Interface | Responsive layout with dynamic, API-driven content updates |

## How It Works

```mermaid
flowchart TD
    A[User] --> B[Browser Geolocation API]
    B --> C[Latitude & Longitude]
    C --> D[OpenWeather API]
    D --> E[Weather Dashboard]
```

1. The user opens the application.
2. The browser prompts for location permission.
3. The Geolocation API returns the user's coordinates.
4. The coordinates are sent as parameters to the OpenWeather API.
5. The response is parsed and rendered into the dashboard.

## API Integration

**OpenWeather API**
Supplies current weather data — temperature, conditions, and related metrics — for a given set of coordinates. Requests are made asynchronously and the response is used to populate the UI without a page reload.

**Geolocation API**
A native browser API used to request permission and retrieve the user's current latitude and longitude, which serve as the input to the weather request.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| APIs | OpenWeather API, Browser Geolocation API |
| Deployment | GitHub Pages |

## Project Structure

```
Sky_Pulse/
├── index.html
├── app.js
├── app.css
└── assets/
    └── icons/
```

## Getting Started

### Installation

```bash
git clone https://github.com/Srikarchaganti-01/Sky_Pulse.git
cd Sky_Pulse
```

### Running Locally

1. Obtain an API key from [OpenWeather](https://openweathermap.org/api).
2. Add the key to the relevant constant in `app.js`.
3. Serve the project with any static file server:

   ```bash
   npx serve .
   ```

4. Open the served URL and allow location access when prompted.


## Project Highlights

- Built using vanilla JavaScript, without frameworks
- Real-world integration of a third-party REST API
- Practical use of a native browser API (Geolocation)
- Asynchronous data fetching and error handling
- Dynamic, API-driven UI updates

## Future Roadmap

- Multi-day weather forecast
- Manual location search
- Weather history tracking
- Refined animations
- Improved responsive design
- Weather alerts
- Dark mode

## License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.

## Developer

<div align="center">

**Srikar Chaganti**

[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat-square&logo=About.me&logoColor=white)](https://srikarchaganti-01.github.io/portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Srikarchaganti-01)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/srikar-chaganti-57ba17319)

</div>

---

<div align="center">

<sub>Weather, wherever you are.</sub>

</div>
