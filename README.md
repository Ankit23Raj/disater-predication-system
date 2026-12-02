# 🌍 AI-Based Disaster Alert and Response System

A modular machine-learning early-warning framework that assesses **flood, earthquake, wildfire and storm** risk and generates a clear, human-readable alert for each hazard.

> **Project Report** submitted in partial fulfillment of the degree of *Bachelor of Engineering in Computer Science & Engineering*, Chandigarh University (July 2026).

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange)
![Status](https://img.shields.io/badge/Status-Academic%20Prototype-lightgrey)

---

## 📌 Overview

Many disaster-monitoring systems still depend on delayed manual reporting, isolated sensor readings and static threshold rules. This project explores a data-driven alternative: four independent hazard modules, each with its own feature set and model, that convert environmental inputs into a **risk level** and a **location-specific warning message**.

The system is a **decision-support prototype**. It is not an autonomous decision-maker and is not a certified government early-warning system.

## ✨ Features

- **Four hazard modules:** Flood, Earthquake, Wildfire, Storm
- **Two-stage prediction** for earthquake, wildfire and storm: occurrence probability first, then severity
- **Risk levels:** Low / Moderate / High / Critical / Extreme
- **Human-readable alerts** with location, risk level and safety message
- **Explainability:** feature-importance charts for every trained model
- **Consistent class interface** across all modules (data generation, training, prediction, alerting)
- **Web dashboard (DisasterAI Pro)** with data-input forms, risk gauge, trend charts and sign-in

## 🧠 How It Works

| Module | Main Inputs | Model | Output |
|---|---|---|---|
| **Flood** | Rainfall, 7-day average rainfall, river level, temperature, humidity, elevation, slope, soil permeability | Random Forest Regressor | Flood risk score (0–1) |
| **Earthquake** | P/S-wave velocity, micro-tremors, fault distance, tectonic stress, ground deformation, historical magnitudes, radon, etc. | Random Forest Classifier + Gradient Boosting Regressor | Occurrence probability + magnitude |
| **Wildfire** | Temperature, humidity, wind speed, vegetation dryness, elevation, slope, fire history, fuel load | Random Forest Classifier + Gradient Boosting Regressor | Occurrence probability + intensity |
| **Storm** | Wind speed, central pressure, sea-surface temperature, coastal slope, latitude, ocean-current anomalies | Random Forest Classifier + Gradient Boosting Regressor | Occurrence probability + intensity |

**Pipeline:** Input data → Occurrence check → (if likely) Severity estimation → Risk level → Warning message.
The flood module skips the occurrence step and outputs its risk score directly.

## 📊 Results

Evaluated on held-out **synthetic** test data:

| Module | Dataset | Occurrence Accuracy | Error Metric |
|---|---|---|---|
| Flood | 1,000 records | – | R² 40.75%, MAE 0.0880 (0–1 scale) |
| Earthquake | 2,000 records (476 events) | 88.75% | Magnitude MAE ±0.53 |
| Wildfire | 2,000 records (1,340 events) | 90.75% | Intensity MAE ±0.75 |
| Storm | 2,000 records (400 events) | 93.25% | Intensity MAE ±0.38 |

### Sample scenario validation

| Module | Scenario | Prediction | Alert |
|---|---|---|---|
| Flood | Mumbai, monsoon | Risk ≈ 64% | High |
| Earthquake | Tokyo, active fault zone | 84% probability, M5.1 | High |
| Wildfire | California, high-risk zone | 100% probability, intensity 8.6 | Extreme |
| Storm | Gulf of Mexico, hurricane season | 93% probability, intensity 5.0 | Extreme |

> ⚠️ **Important:** All models were trained and validated on synthetic data because authoritative real-time sensor data was not available. The figures show the soundness of the approach, not real-world early-warning accuracy.

## 🗂️ Project Structure

> Adjust file and folder names to match your repository.

```
.
├── flood_module.py
├── earthquake_module.py
├── wildfire_module.py
├── storm_module.py
├── app/                  # Web dashboard (DisasterAI Pro)
├── docs/
│   └── Disaster_Alert_Report.pdf
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Python 3.9 or later

### Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install scikit-learn pandas numpy matplotlib
```

### Usage

Each hazard module is a Python class with the same methods:

```python
from flood_module import FloodModule

module = FloodModule()
module.generate_data()          # 1. Create synthetic training data
module.train_model()            # 2. Train and print metrics

result = module.predict({       # 3. Predict for a location
    "rainfall": 120,
    "river_level": 6.5,
    "soil_permeability": 0.3,
    # ... remaining features from the feature set
})

level = module.assign_risk_level(result)             # 4. Low / Moderate / High / ...
print(module.generate_alert("Mumbai", level, result))  # 5. Human-readable warning

module.plot_feature_importance()   # 6. Check what drove the prediction
```

You can also supply your own CSV of historical data in place of the synthetic generator, as long as the column names match the module's feature set.

### Class Interface

| Method | Purpose |
|---|---|
| `generate_data()` | Builds a synthetic, hazard-specific dataset |
| `train_model()` | Splits data, trains the model(s), sets the trained flag |
| `predict(input_features)` | Returns probability or risk score, plus severity where applicable (errors if the model is untrained) |
| `assign_risk_level(prediction)` | Maps the prediction to a risk category |
| `generate_alert(location, risk_level, prediction)` | Produces the warning message |
| `plot_feature_importance()` | Shows the most influential features |

## ⚠️ Limitations

- Trained on synthetic data, not real sensor feeds
- The flood module has a lower R² (40.75%) because of a simple simulated dataset
- Earthquake output is a probabilistic risk estimate, not an exact prediction of time or place
- Not certified for use as an official early-warning system

## 🔮 Future Work

- Replace synthetic data with real historical datasets and live sensor, satellite or weather-API feeds
- Improve the flood model with richer hydrological variables
- Add a database and logging layer for monitoring and retraining
- Automated SMS / push-notification alert dispatch
- Explore deep-learning and remote-sensing approaches
- Fairness and bias audit once real-world data is used

## 🛠️ Tech Stack

Python 3 · scikit-learn · pandas · NumPy · matplotlib

## 👤 Author

**Ankit Raj** (24BCS11309)
B.E. Computer Science & Engineering, Chandigarh University

**Supervisor:** Rishav Raj Singh
**Head of Department:** Dr. Jasmeet Kaur

Project work carried out as part of an internship with **Parmartha – A Hand For You Foundation**.

## 📚 References

1. Breiman, L. (2001). *Random Forests.* Machine Learning, 45(1), 5–32.
2. Friedman, J. H. (2001). *Greedy Function Approximation: A Gradient Boosting Machine.* Annals of Statistics, 29(5), 1189–1232.
3. Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python.* JMLR, 12, 2825–2830.
4. McKinney, W. (2010). *Data Structures for Statistical Computing in Python.* SciPy Proceedings.

## 📄 License

Add a license of your choice (for example MIT) and update this section.
