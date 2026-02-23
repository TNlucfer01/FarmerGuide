# Auth & User Model — AI Agriculture App

This document defines how farmers log in and how their data is stored.

## User Model

Each account represents **one farmer**, who may own **one or more farms**.

```
User
 ├── user_id (UUID)
 ├── name
 ├── phone_number (primary login identifier)
 ├── language_preference (e.g., "en", "ta", "hi")
 └── farms[] → Farm

Farm
 ├── farm_id (UUID)
 ├── name (e.g., "North Field")
 ├── location (lat, lon)
 ├── area_acres
 ├── primary_crop
 └── soil_readings[] → SoilReading (history)
```

## Authentication Method

- **OTP-based login via phone number** (no password)
  - Most farmers in rural India have a mobile number but may not manage passwords
  - Use **Firebase Authentication** (free tier) with SMS OTP
  - On first login: asks for name, language preference, and to add their first farm

## Why Phone-Number Login
- No email dependency (many rural farmers don't have email)
- SMS OTP is well-understood by this user base
- Firebase handles OTP delivery and session management securely

## Data Isolation
- All data (soil readings, disease history, advisory outputs) is **scoped per farm**
- A user can switch between farms inside the app
- Advisory results for Farm A do not appear in Farm B

## Data Storage
| Data Type | Where Stored |
|---|---|
| User profile, farm metadata | PostgreSQL (Cloud) |
| Soil sensor readings history | PostgreSQL (Cloud) |
| Uploaded leaf images | Google Cloud Storage (linked to farm_id) |
| Disease prediction history | PostgreSQL (Cloud) |
| Last 3 days of all advisory data | SQLite (on-device cache) |

## Privacy Notes
- Farmer images (leaf photos) are stored only for model feedback — the farmer can opt out
- GPS coordinates are used only for weather + soil lookup — not shared externally
- No farmer data is sold or used for advertising
