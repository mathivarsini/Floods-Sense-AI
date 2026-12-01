# FloodSense AI — Data Sources & Feasibility Research

## 1. Research Objective

Identify accessible datasets and data sources required to build the FloodSense AI prototype.

## 2. Required Data Categories

### Rainfall and Weather

Purpose:
- Flood-risk estimation.
- Rainfall accumulation analysis.
- Forecast-based scenarios.
- Historical rainfall comparisons.

Potential sources:
- India Meteorological Department (IMD).
- India Open Government Data (data.gov.in).
- IMD gridded rainfall.
- NASA Global Precipitation Measurement (GPM).

Status: Sources identified; access and integration to be verified.

### Geography and Terrain

Purpose:
- Geographic visualization.
- Low-lying area analysis.
- Elevation and slope features.
- Flood impact mapping.

Potential sources:
- OpenStreetMap.
- Bhuvan / NRSC.
- USGS EarthExplorer.

Status: Sources identified; data selection pending.

### Infrastructure

Required:
- Roads.
- Bridges.
- Hospitals.
- Schools.
- Shelters.
- Critical facilities.

Potential source:
- OpenStreetMap.
- Local government information.
- Manually curated sample data.

Status: To be collected for the selected pilot area.

### Citizen Reports

Required fields:
- Report ID.
- Location.
- Timestamp.
- Severity.
- Description.
- Evidence reference (optional).

Source:
- FloodSense AI reporting interface.

Status: We will generate sample reports for testing.

### Emergency Requests and Resources

Required:
- Request location.
- Urgency.
- Severity.
- Vulnerability indicators.
- Team/resource availability.

Source:
- Simulated prototype dataset.

Status: Sample data will be created.

## 3. Initial Data Strategy

We will not depend on all real-world data sources for our first prototype.

Initial development will use:
- Sample rainfall records.
- Simulated forecasts.
- OpenStreetMap geographic data where available.
- Sample citizen reports.
- Sample emergency requests.
- Sample rescue resources.

Real data integration will be added after the MVP is working.

## 4. Data Limitations

- Data availability may differ by region.
- Historical rainfall may not provide street-level prediction.
- Citizen reports may be inaccurate or incomplete.
- Infrastructure maps may be incomplete or outdated.
- Simulated data must be clearly identified.
- Risk scores are prototype estimates, not official flood warnings.

## 5. Research Status

Status: Initial sources identified.

Next steps:
1. Select the SIH problem statement.
2. Choose a pilot location.
3. Verify data access and formats.
4. Obtain sample datasets.
5. Create the first dataset inventory.
6. Document data quality and limitations.
7.