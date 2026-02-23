# Crop Management Guides Module

This is the **central advisory output module**. It receives processed data from all 4 engine modules and generates actionable crop management advice for the farmer.

## Inputs from Other Modules
1. [[plant disease prediction]] → disease type, severity, recommended treatment
2. [[climate prediction]] → temperature, rainfall forecast, drought/flood risk
3. [[soil test]] → NPK levels, pH, soil moisture, soil type
4. [[market forecasting]] → current price trend, recommended crop for the season

## Output to the User
The module combines all inputs and produces:
1. **Crop Choice Recommendation** — e.g., "Based on your soil pH and rising pulse prices, plant Soya Bean this season"
2. **Crop Management Guide** — step-by-step care plan (seeding, fertilizing, harvesting schedule)
3. **Sustainable Agricultural Practices** → see [[sustainable agricultural practice]]
4. **Irrigation Strategy** → see [[irrigation strategies]]

## Fallback Logic
- If a module fails to provide data (e.g., no soil sensor input), the system should clearly inform the user which data is missing and provide a **partial recommendation** based on available inputs only.
- Minimum required inputs to generate advice: at least **climate data + one of** (soil data OR market data).