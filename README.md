# GridCharge AI
### EV Infrastructure Intelligence & Charging Demand Optimization

GridCharge AI is an end-to-end data science research project designed to analyze electric vehicle charging demand, forecast future infrastructure requirements, identify demand hotspots, and support data-driven charging station planning.

The project combines machine learning, time-series forecasting, geospatial analysis, anomaly detection, infrastructure stress testing, and graph algorithms in a unified analytical pipeline.

## Project Objectives

- Forecast EV charging demand across multiple urban zones.
- Identify high-demand areas for potential charging infrastructure.
- Evaluate demand across multiple forecasting horizons.
- Analyze infrastructure requirements under different EV adoption scenarios.
- Estimate charging costs, investment requirements, and potential carbon savings.
- Identify unusual charging-demand patterns.
- Demonstrate shortest-path routing using Dijkstra's algorithm.

## Technical Architecture

| Component | Method / Technology |
|---|---|
| Data Generation | Synthetic EV charging dataset |
| Data Processing | Pandas, NumPy |
| Demand Prediction | Random Forest Regressor |
| Model Evaluation | MAE, RMSE, R², MAPE |
| Explainability | Permutation Feature Importance |
| Spatial Segmentation | K-Means Clustering |
| Multi-Horizon Forecasting | Separate Random Forest models |
| Anomaly Detection | Isolation Forest |
| Infrastructure Planning | Demand-based allocation heuristic |
| Route Optimization | Dijkstra's Shortest Path |
| Visualization | Matplotlib, Seaborn |
| Model Persistence | Joblib |

## Core Modules

### 1. EV Charging Demand Prediction
Predicts hourly charging demand using engineered temporal, historical, and zone-level features.

### 2. Multi-Horizon Forecasting
Generates demand predictions for:
- 1 hour
- 3 hours
- 6 hours
- 24 hours

### 3. Geographic Intelligence
Uses K-Means clustering and distance-based analysis to identify potential infrastructure hotspots and evaluate geographic coverage.

### 4. Infrastructure Stress Testing
Evaluates charging infrastructure requirements under different demand-growth scenarios, helping identify potential capacity bottlenecks.

### 5. Investment & Cost Intelligence
Explores illustrative infrastructure investment, operating costs, charging revenue, and maintenance assumptions.

### 6. Explainability
Uses permutation feature importance to understand which input variables have the greatest influence on model predictions.

### 7. EV Adoption & Carbon Intelligence
Models future adoption scenarios and estimates potential emissions reductions using explicitly illustrative assumptions.

### 8. Anomaly Detection
Applies Isolation Forest to identify unusual charging-demand observations.

## DSA Implementation: Dijkstra's Algorithm

The project implements Dijkstra's shortest-path algorithm using a priority queue (min-heap).

**Real-world application:** Finding the minimum-distance route through a weighted network to reach a proposed EV charging location.

The implementation uses a synthetic graph with distance-based edge weights. It demonstrates shortest-path computation; it is not a live road-navigation system.

**Time Complexity:** O((V + E) log V)  
**Space Complexity:** O(V + E)

## Dataset

This project uses a programmatically generated synthetic dataset representing hourly EV charging activity across 12 Mumbai-inspired urban zones over 120 days.

The dataset is intended for experimentation and model development. It is not an official dataset of Mumbai EV charging stations or real charging transactions.

## Key Outputs

- Charging-demand prediction models
- Multi-horizon forecast results
- Zone-level demand analysis
- Geographic clustering and coverage analysis
- Infrastructure stress-test reports
- Investment and cost estimates
- Permutation feature importance
- Anomaly detection results
- Carbon-impact scenario estimates
- Dijkstra shortest-path demonstration
- Research visualizations and exported reports

## Project Structure

```text
GridCharge-AI/
│
├── reports/
│   ├── forecasting/
│   ├── optimization/
│   ├── investment/
│   └── research_findings.json
│
├── visualizations/
│   ├── demand_analysis.png
│   ├── forecasting_analysis.png
│   └── infrastructure_analysis.png
│
├── models/
│   └── trained_model_artifacts
│
├── data/
│   └── synthetic_dataset.csv.gz
│
├── requirements.txt
├── DATA_DICTIONARY.md
├── project_metadata.json
└── README.md
```

*The exact files included depend on the GitHub release package generated
