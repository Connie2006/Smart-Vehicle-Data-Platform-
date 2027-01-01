# Smart Vehicle Data Platform 🚗

**An intelligent early-warning system for electric vehicle (EV) fleets.**

## Overview

Companies operating large vehicle fleets lose money and risk lives due to unexpected breakdowns. Although vehicle components gradually wear down, warning signs often appear in vehicle data long before a failure occurs. Without intelligent monitoring, these signs can go unnoticed, resulting in expensive repairs, delays, stranded drivers and safety risks.

The **Smart Vehicle Data Platform** helps prevent unexpected breakdowns by monitoring vehicle data, identifying unusual behaviour and detecting potential faults before they become serious.

It learns what is normal for each vehicle, detects changes in performance and provides maintenance alerts with clear explanations and recommended actions.

## The Problem

Fleet operators, including delivery companies, logistics businesses, ride-hailing services and public transport providers, face two major challenges:

1. **Fixed warning limits:** Traditional alerts only trigger when a reading exceeds a set limit. This can mean detecting problems too late or generating unnecessary alerts from temporary changes.
2. **Different vehicle behaviour:** Every vehicle is different. A temperature that is normal for one vehicle may indicate a problem in another.

### Our Solution

The platform monitors each vehicle according to its own normal operating behaviour. It identifies unusual changes, filters out temporary spikes and highlights potential problems.

Each alert includes:
- A risk level.
- An explanation of the detected problem.
- A recommended maintenance action.
- An option to acknowledge or resolve the incident.

> **Note:** This platform is designed to support maintenance decisions, not replace professional inspections or manufacturer safety guidelines. All warning limits are illustrative.

## Key Results

The platform was tested using simulated vehicle data with intentionally introduced faults.

**Evaluation:** `python -m scripts.evaluate --seeds 40`

| Performance Metric | Platform Results |
|---|---:|
| Fault cases detected | 80 / 80 |
| Healthy runs without false alarms | 80 / 80 |
| Median early detection | 6.5 hours |
| Median detection delay after fault onset | 5.8 hours |

Compared with a basic fixed-limit alarm, the platform detected developing faults earlier and avoided false alarms caused by harmless temperature spikes.

**Important:** These results are based on simulated data. Real-world performance still needs to be tested using actual vehicle data and verified maintenance records.

## How It Works

The platform follows a simple process:

1. **Collect data:** Receives vehicle information from CSV files, APIs or a simulator.
2. **Process data:** Checks, cleans and stores incoming readings.
3. **Learn vehicle behaviour:** Establishes a normal performance baseline for each vehicle.
4. **Detect unusual changes:** Identifies gradual deterioration, abnormal readings and unusual patterns.
5. **Generate alerts:** Creates maintenance incidents when warning signs persist.
6. **Display results:** Shows vehicle health, risk levels and recommended actions on a dashboard.

### System Architecture

```mermaid
flowchart LR
    A[Vehicle Data] --> B[Data Validation]
    B --> C[(SQLite Database)]
    C --> D[Vehicle Monitoring]
    D --> E[Risk Detection]
    E --> F[Maintenance Alerts]
    F --> G[FastAPI]
    G --> H[Streamlit Dashboard]
```

## Main Features

- **Vehicle Monitoring:** Tracks battery temperature, voltage, motor temperature, vibration and other vehicle readings.
- **Individual Vehicle Baselines:** Learns the normal operating behaviour of each vehicle.
- **Early Fault Detection:** Identifies unusual changes before they become serious.
- **Risk Scoring:** Combines warning limits, performance changes and machine learning.
- **Maintenance Alerts:** Provides clear explanations and recommended actions.
- **Incident Management:** Allows users to acknowledge and resolve maintenance alerts.
- **Offline Detection:** Identifies vehicles that stop sending data.
- **Fleet Dashboard:** Displays vehicle status, performance and maintenance priorities.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas & NumPy | Data processing and analysis |
| Scikit-learn | Machine learning and anomaly detection |
| Isolation Forest | Detecting unusual vehicle behaviour |
| SQLite | Data storage |
| FastAPI | Backend API |
| Streamlit | Interactive dashboard |
| Pytest | Automated testing |

## Getting Started

### Requirements
- Python 3.10 or later.
- pip (Python package manager).

### 1. Clone the repository

```bash
git clone <repository-url>
cd Smart-Vehicle-Data-Platform
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**
```bash
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Load the demo data

```bash
python -m src.ingest --demo
```

### 5. Start the API

```bash
uvicorn api.main:app --reload
```

API documentation: `http://127.0.0.1:8000/docs`

### 6. Start the dashboard

Open another terminal and run:

```bash
streamlit run dashboard/app.py
```

Dashboard: `http://localhost:8501`

### 7. Run automated tests

```bash
python -m pytest
```

## Using Your Own Vehicle Data

The platform supports CSV uploads and API integration.

Your CSV file should contain the following columns:

```text
vehicle_id
timestamp
speed_kmh
battery_temp_c
battery_voltage_v
state_of_charge_pct
motor_temp_c
vibration_mm_s
odometer_km
```

The platform validates incoming data, removes duplicates and handles missing sensor readings.

It needs approximately 60 readings per vehicle to establish a reliable individual baseline. Until then, it uses the fleet average.

Live vehicle data can also be submitted through the API.

## API Endpoints

| Endpoint | Function |
|---|---|
| `GET /vehicles` | View all vehicles |
| `GET /fleet/summary` | View fleet statistics |
| `GET /vehicles/{id}/history` | View vehicle history |
| `GET /incidents` | View maintenance alerts |
| `POST /telemetry` | Submit vehicle data |
| `POST /incidents/{id}/acknowledge` | Acknowledge an alert |
| `POST /incidents/{id}/resolve` | Resolve an alert |
| `POST /demo/reset` | Reset demo data |
| `POST /train` | Retrain the anomaly detection model |
| `GET /model/info` | View model information |
| `GET /health` | Check API status |

Write endpoints can be protected using an API key.

## Project Structure

```text
Smart-Vehicle-Data-Platform/
│
├── api/
│   └── main.py
│
├── dashboard/
│   └── app.py
│
├── ml/
│   ├── config.py
│   ├── features.py
│   └── risk_model.py
│
├── src/
│   ├── alerts.py
│   ├── pipeline.py
│   ├── database.py
│   ├── models.py
│   └── simulator.py
│
├── scripts/
│   └── evaluate.py
│
├── tests/
│
├── data/
│   └── sample_telemetry.csv
│
└── requirements.txt
```

## Future Improvements

The project is currently tested using simulated vehicle data. Future development will focus on:

- Integrating real vehicle data through OBD-II devices and telematics APIs.
- Using actual maintenance records to improve fault predictions.
- Moving from SQLite to PostgreSQL.
- Adding user authentication and access control.
- Deploying the platform using Docker and cloud services.
- Introducing email and WhatsApp maintenance notifications.
- Adding maintenance cost estimates to help fleet operators make better decisions.

## Project Status

**Currently:** Developed and tested using synthetic vehicle data.

**Next milestone:** Integration with real vehicle telemetry and maintenance records.

## Licence

This project is licensed under the MIT Licence.
