# Irrigation Strategies Module

This module provides **smart irrigation advice** to the farmer based on real data — it does NOT duplicate [[sustainable agricultural practice]].

## How It Works
The irrigation strategy is triggered by the **Agronomic Engine** (see [[refrence]]) when:
- Soil moisture (from [[soil test]]) drops below a crop-specific threshold
- [[climate prediction]] forecasts more than 5 consecutive dry days
- Evapotranspiration (ET) data indicates high water loss

## Irrigation Recommendations Given to the Farmer
1. **When to irrigate** — specific date/time windows based on weather forecast
2. **How much water** — estimated volume in litres/acre based on crop type and soil
3. **Method suggestion** — drip vs flood vs sprinkler, based on crop type and terrain
4. **Water-saving alerts** — if rain is forecasted within 48 hours, advise the farmer to skip irrigation

## Data Sources
- Soil moisture: [[soil test]] (IoT sensor input or user-entered reading)
- Weather forecast: [[climate prediction]]
- Crop water requirement: knowledge base (stored locally, crop-specific tables)