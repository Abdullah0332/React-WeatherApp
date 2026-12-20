# React Weather App

A React app that shows the current weather for a city and country, using the OpenWeatherMap API.

## Features

- Form for city and country, with a message when either field is empty
- Current, minimum and maximum temperature in degrees Celsius
- Weather description and an icon chosen from the OpenWeatherMap condition code

## Built with

- React class components (Create React App)
- Axios
- Bootstrap
- [Weather Icons](https://github.com/erikflowers/weather-icons) by Erik Flowers

## Project structure

```
src/App.js                      API request, state and icon mapping
src/components/Form.js          city and country form
src/components/WeatherData.js   weather display
```

## Getting started

Requires Node.js and Git, because the `weather-icons` package is installed from its GitHub repository.

```bash
npm install
npm start
```

The development server runs at http://localhost:3000.

## Configuration

The app needs an OpenWeatherMap API key. It is read from the `API_KEY` constant in `src/App.js`, not from an environment variable, so replace that value with your own key.

## Status and limitations

- Learning project from 2020. It uses older library versions.
- Failed requests, such as an unknown city, are not handled.
