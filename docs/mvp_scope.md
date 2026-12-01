# FloodSense AI — MVP Scope

## MVP Goal

Build a working prototype demonstrating flood-risk assessment, citizen reporting, cascading impact analysis, rescue prioritization, and scenario simulation.

## MVP Features

### 1. Flood Risk Map

- Interactive map.
- Color-coded flood-risk areas.
- Display risk level for each zone.
- Show relevant roads and critical facilities.

### 2. Flood Risk Scoring Engine

- Calculate risk using available input factors.
- Provide a score and risk category.
- Explain contributing factors.
- Initially use a transparent rule-based model.
- Later evaluate machine-learning models if suitable data is available.

### 3. Citizen Flood Reporting

- Submit a flood report.
- Select location.
- Report severity.
- Add description and evidence.
- Record report time.

### 4. Report Confidence Assessment

- Estimate report reliability.
- Evaluate report freshness.
- Detect potential duplicate reports.
- Display confidence and its contributing factors.

### 5. Flood Impact Chain Engine

- Represent infrastructure as a connected graph.
- Identify potentially affected roads and critical facilities.
- Analyze connectivity disruptions.
- Display the potential cascading impact.

### 6. Rescue Priority Engine

- Register emergency requests.
- Assess urgency and vulnerability.
- Calculate a transparent priority score.
- Explain the factors behind prioritization.

### 7. What-If Scenario Simulator

- Increase or decrease simulated rainfall.
- Close a road or bridge.
- Add an emergency request.
- Change resource availability.
- Compare baseline and scenario outcomes.

### 8. Emergency Dashboard

Display:

- Flood-risk overview.
- Active citizen reports.
- Potential infrastructure impacts.
- Emergency requests.
- Rescue priority list.
- Scenario results.
- Suggested response actions.

## Out of Scope for Initial MVP

- Physical IoT sensor deployment.
- Nationwide production deployment.
- Autonomous rescue decisions.
- Guaranteed flood or route predictions.
- Large-scale deep-learning training from scratch.
- Native Android and iOS applications.
- Full satellite-image processing pipeline.

## Development Strategy

1. Create a basic working prototype using sample data.
2. Develop the modules separately.
3. Integrate the modules into one application.
4. Test using realistic flood scenarios.
5. Integrate real data sources where feasible.
6. Improve the model and system based on evaluation.

## Success Criteria

- The dashboard loads and works.
- Flood-risk scores can be calculated.
- Citizen reports can be submitted and displayed.
- Impact-chain analysis produces understandable results.
- Emergency requests can be prioritized with explanations.
- Scenario changes produce updated results.
- The prototype can be demonstrated reliably.
-