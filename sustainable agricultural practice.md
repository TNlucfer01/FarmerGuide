# Sustainable Agricultural Practices Module

This module provides farmers with targeted, **actionable sustainable farming advice** based on their soil, crop, and climate data.

## How It Works
Rather than a generic guide, advice is generated dynamically based on inputs from other modules:

| Input Received | Sustainable Practice Advised |
|---|---|
| High Nitrogen in soil (from [[soil test]]) | Reduce chemical fertilizer; introduce legume cover crops |
| Low rainfall forecast (from [[climate prediction]]) | Mulching to retain moisture; drought-tolerant crop varieties |
| Disease detected (from [[plant disease prediction]]) | Integrated Pest Management (IPM); avoid overuse of pesticides |
| Market shows low crop prices (from [[market forecasting]]) | Suggest intercropping or crop rotation for next season |

## Knowledge Base
- A **local, offline JSON knowledge base** is bundled with the app
- It contains pre-defined rules: `IF condition THEN advice` (expert system style)
- This does NOT need a large ML model — rule-based logic is sufficient and reliable for v1
- Example rule: `if soil_pH < 6.0 → "Add agricultural lime to raise pH before planting"`

## Output
- 3–5 bullet-point sustainable practice tips, specific to the farmer's current situation
- Tips are shown alongside [[crop management guides]] output
