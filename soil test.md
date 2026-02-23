# Soil Test Module

This module assesses soil quality and provides NPK, pH, and moisture data to [[crop management guides]] and [[irrigation strategies]].

## Input Methods (3 ways to get soil data)

### 1. Land Image Upload (Computer Vision)
- Farmer uploads a photo of their land/soil
- Model predicts **soil type** (clay, sandy, loam, silt) from image texture and color
- **Model choice:** MobileNetV2 fine-tuned on a soil classification dataset (e.g., from Kaggle: "Soil Types Dataset")
- Limitation: can only predict soil *type*, not NPK values — make this clear to the farmer

### 2. Geolocation-Based Soil Map
- Uses the device GPS coordinates to query a **public soil database**
- **Data source:** [SoilGrids by ISRIC](https://soilgrids.org/) — global, free REST API
- Returns: soil pH, organic carbon, clay/sand content for that GPS location
- This replaces the Google Earth custom model idea — SoilGrids already has this data globally

### 3. Manual IoT Sensor Input
- Farmer physically uses an **NPK soil sensor** (e.g., Renke RS-ECTHPH-N01 or similar affordable agri-IoT probe)
- The farmer reads the values from the device display and **manually enters** them into the app (no Bluetooth/hardware integration needed in v1)
- Fields: Nitrogen (mg/kg), Phosphorus (mg/kg), Potassium (mg/kg), pH, Moisture (%)
- v2 upgrade path: add Bluetooth sensor pairing

## Output to Other Modules
- Soil type, NPK, pH, moisture → [[crop management guides]]
- Soil moisture → [[irrigation strategies]] (triggers irrigation advice if moisture is low)
