# Climate Prediction Module

This module fetches weather data based on the farmer's location and feeds it to other modules.

## Data Shown to the User
1. Today's weather (temperature, humidity, rainfall, UV index)
2. Tomorrow's weather forecast
3. 7-day extended forecast (rainfall probability, temperature range, wind)
4. Severe weather alerts (flood risk, drought risk, frost warning)

## How It Works
- Uses the device **GPS/geolocation** to get the farmer's current coordinates
- Also allows **manual location input** so farmers can check weather for a farm they are not physically at
- Weather API: **OpenWeatherMap** (free tier for basic; paid for hyper-local accuracy) or **IMD (India Meteorological Department)** for India-specific data

## Output to Other Modules
- Sends temperature, humidity, and rainfall forecast data to → [[crop management guides]]
- Sends drought/flood risk signals to → [[irrigation strategies]]
- Vague "other weathers" is now defined as: extended 7-day forecast + severe weather alerts