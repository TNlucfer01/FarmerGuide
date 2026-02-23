# Market Forecasting Module

This module gives farmers **price trend predictions** so they can decide when and what to sell or plant.

## Approach
- **Data Source:** [AgMarknet](https://agmarknet.gov.in/) (Government of India commodity prices) — free, India-specific, covers mandis across states
- **Model:** Time-series forecasting using **Facebook Prophet** (simple to deploy, works well on seasonal agricultural price data)
- **Frequency:** Weekly price forecast for the next 4 weeks

## What the Farmer Sees
1. Current mandi price for their crop in their district
2. Predicted price direction (rising / falling / stable) for the next 4 weeks
3. Best recommended **sell window** (e.g., "Prices likely to peak in the 3rd week of March")
4. **Crop recommendation** — which crop has the highest projected demand this season

## How Real-Time Data is Collected
- AgMarknet provides a **daily CSV/API feed** — the backend fetches and stores this data
- The farmer does NOT manually enter price data — this was the original confusion
- The model trains on **historical** prices and forecasts forward

## Notes
- Offline fallback: show last cached price data with a timestamp so the farmer knows it may be outdated
