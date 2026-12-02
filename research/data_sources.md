# FloodSense AI - Tamil Nadu Statewide Data Source Research

## 1. Project Overview

Project: FloodSense AI

Domain: Disaster Management

Pilot Coverage: Tamil Nadu, India

Focus:
AI-powered real-time flood risk detection, prediction
and emergency coordination.

Initial Testing Regions:
1. Karur - Tiruchirappalli
2. Chennai - Tiruvallur
3. Tirunelveli - Thoothukudi

Long-term Goal:
Expand the system across Tamil Nadu districts.

## 2. Official Data Sources

### 2.1 India Meteorological Department (IMD)

Website:
https://api.imd.gov.in/public/api_reference.html

Required data:
- District-wise rainfall
- State-wise rainfall
- Five-day rainfall forecasts
- District weather warnings
- Current weather observations
- AWS/ARG observations

Application:
Rainfall monitoring and early warning indicators.

### 2.2 Tamil Nadu Surface Water and Ground Water Department

Official data portal:
https://nwdp.nwic.gov.in/

Required datasets:

A. Hourly Rainfall Telemetry
https://nwdp.nwic.gov.in/en/dataset/rainfall-telemetry-hourly-tamil-nadu-sw-gw

B. Hourly River Water Levels
https://nwdp.nwic.gov.in/dataset/river-water-level-telemetry-hourly-tamil-nadu-sw-and-gw-department

C. Daily River Discharge
https://nwdp.nwic.gov.in/en/dataset/river-discharge-manual-dailly-tamil-nadu-surface-water-groundwater-department

Required information:
- Station ID
- Observation timestamp
- District and location
- Rainfall measurements
- River water levels
- River discharge

Application:
Hydrological monitoring and flood-risk analysis.

Note:
Verify individual station locations, district coverage,
measurement availability and data access before integration.

### 2.3 Central Water Commission (CWC)

Website:
https://nwdp.nwic.gov.in/

Dataset:
River Water Level - Telemetry Hourly

Application:
Additional river-level observations and historical
hydrological analysis.

The Cauvery dataset is a candidate for our initial
river-system validation.

### 2.4 National Remote Sensing Centre (NRSC)

Website:
https://www.nrsc.gov.in/nrscnew/Apps_DMS.php

Required information:
- Historical flood maps
- Flood inundation maps
- Flood duration maps
- Flood hazard information
- Satellite-based flood monitoring

Application:
Flood-affected area identification and validation.

### 2.5 ISRO Bhuvan

Website:
https://bhuvan.nrsc.gov.in/

Required information:
- Digital Elevation Models
- Terrain information
- Drainage networks
- Water bodies
- Geographic information

Application:
Geospatial flood-risk analysis.

### 2.6 Tamil Nadu District Administrations

Required information:
- District Disaster Management Plans
- Vulnerable-area maps
- First-responder information
- Relief centres
- Rescue resources
- Emergency coordination details

Application:
Local emergency response and risk-zone validation.

## 3. Initial Pilot Regions

Phase 1:
Karur - Tiruchirappalli
Focus: Cauvery river system.

Phase 2:
Chennai - Tiruvallur
Focus: Urban and riverine flooding.

Phase 3:
Tirunelveli - Thoothukudi
Focus: Southern river basins and rainfall.

Phase 4:
Other Tamil Nadu districts.
Focus: Statewide expansion.

These are proposed testing regions and require
validation using official historical and geographic data.

## 4. Data Integration Strategy

| Data | Provider | Purpose |
|------|----------|---------|
| Rainfall | IMD | Rainfall analysis |
| Hourly rainfall | TN SW-GW | Local monitoring |
| River levels | TN SW-GW / CWC | River monitoring |
| River discharge | TN SW-GW | Hydrological analysis |
| Weather forecast | IMD | Early warning |
| Flood maps | NRSC | Inundation validation |
| Terrain | Bhuvan | Geographic analysis |
| Emergency resources | District administration | Response coordination |

## 5. Data Quality and Validation

Before integration:

1. Verify official source.
2. Verify geographic coverage.
3. Check observation timestamps.
4. Check measurement units.
5. Identify missing values.
6. Check update frequency.
7. Verify historical coverage.
8. Record source attribution.
9. Distinguish historical from live data.
10. Validate predictions against observations.

## 6. Proposed Technical Architecture

Frontend:
React + Vite

Backend:
Java + Spring Boot

Database:
SQLite for initial prototype.

Mapping:
Leaflet + OpenStreetMap.

Data Processing:
Java-based data ingestion and validation.

Prediction:
Flood-risk scoring followed by a validated
prediction model.

## 7. Research Limitations

- Statewide station coverage requires verification.
- Not every dataset provides live observations.
- API access and authentication requirements
  need investigation.
- District-level flood histories may vary in format.
- Elevation and drainage data require preprocessing.
- Emergency resource information must be verified.

## 8. Research Conclusion

FloodSense AI will investigate the integration of
official meteorological, hydrological, satellite and
geospatial data.

The initial prototype will focus on three geographical
clusters before expanding across Tamil Nadu.

The system will combine rainfall observations,
river-level information, geographic characteristics
and historical flood information to support
flood-risk assessment and emergency coordination.