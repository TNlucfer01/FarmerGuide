# Architecture — AI Agriculture App

This document defines the backend, database, and cloud infrastructure for the app.

## Stack Overview

| Layer | Technology | Reason |
|---|---|---|
| **Mobile App** | React Native | Cross-platform (iOS + Android), single codebase |
| **Backend API** | FastAPI (Python) | Easy ML integration, async support, fast |
| **Database** | PostgreSQL | Relational, handles per-farm structured data well |
| **Local Cache** | SQLite (on-device) | Offline support for last-known data |
| **Cloud Platform** | Google Cloud Run | Auto-scaling, pay-per-use, easy Docker deployment |
| **Model Hosting** | Hugging Face Spaces (free) or Cloud Run | Disease detection model inference endpoint |
| **Storage** | Google Cloud Storage | Stores uploaded leaf images |

## API Design

### Core Endpoints
- `POST /predict/disease` — accepts image, returns disease name + treatment
- `GET /weather?lat={}&lon={}` — returns today + 7-day forecast
- `GET /soil?lat={}&lon={}` — returns SoilGrids data for GPS coordinates
- `POST /soil/manual` — accepts user-entered NPK/pH/moisture values
- `GET /market?crop={}&district={}` — returns current price + 4-week forecast
- `GET /advisory` — aggregates all module outputs, returns crop management advice

### Response Format (All Endpoints)
```json
{
  "status": "success" | "partial" | "error",
  "data": { ... },
  "missing_inputs": ["soil", "market"],
  "timestamp": "2026-02-23T11:07:00Z"
}
```
- `partial` status is returned when some modules failed — advisory still generated from available data

## Data Flow

```
Farmer Input (photo / GPS / manual readings)
         ↓
   Mobile App (React Native)
         ↓
   FastAPI Backend (Cloud Run)
    ├── Disease Engine → Hugging Face Model API
    ├── Climate Engine → OpenWeatherMap API
    ├── Soil Engine    → SoilGrids REST API
    └── Market Engine  → AgMarknet Data + Prophet Model
         ↓
   Advisory Module (crop management guides logic)
         ↓
   Response → Mobile App → Farmer
```

## Offline Strategy
- On first load, cache weather + soil + market data locally (SQLite)
- Show cached data with a **"Last updated: X hours ago"** banner
- Disease detection requires internet — prompt user to retry when connected
- Local JSON knowledge base for sustainable practice rules (bundled with app, no API call needed)

## Model Retraining Plan
- Disease model: retrain quarterly using newly uploaded farmer images (with feedback loop — farmer can mark if diagnosis was wrong)
- Market model (Prophet): retrained weekly as new AgMarknet data arrives, fully automated via a cron job on Cloud Run
- Soil classification model: retrain annually (soil type data changes slowly)

## VRA (Variable Rate Application) — Feasibility
- VRA (giving farmers a precision map of which field zones need fertilizer) requires GIS + drone/satellite imagery per-farm
- **Decision: Defer to v3.** Out of scope for v1 and v2. Acknowledge it in UI as "Advanced Feature — Coming Soon"
