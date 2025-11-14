# Weather App

A simple weather application built with React and Material-UI.

## Features

- Display current weather information for a given city.
- Toggle between light and dark mode.

## Setup

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd 02_weather
    ```
2.  **Install dependencies:**
    ```bash
    npm install
    ```

## Usage

1.  **Start the development server:**
    ```bash
    npm run dev
    ```
    This will open the application in your browser at `http://localhost:5173/` (or another port if 5173 is in use).

2.  **Build for production:**
    ```bash
    npm run build
    ```
    This will create a `dist` folder with the production-ready build.

## API Key

This application uses the OpenWeatherMap API. You will need to obtain an API key from [OpenWeatherMap](https://openweathermap.org/api) and replace the placeholder in `script.jsx` with your actual API key.

```javascript
const API_KEY = 'YOUR_API_KEY'; // Replace with your actual API key
```
