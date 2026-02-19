# manufacturing-time-series-anomaly-detection
Time-Series Manufacturing Sensor Anomaly Detection using Isolation Forest and Statistical Methods (Python, Pandas, scikit-learn, Matplotlib)

# manufacturing-sensor-anomaly-detection
Time-series anomaly detection on manufacturing sensor data using Python, Pandas, scikit-learn, and Matplotlib.

# 🏭 Manufacturing Sensor Data Anomaly Detection

## 📌 Project Overview

This project implements anomaly detection on manufacturing time-series sensor data using statistical and machine learning techniques.

Manufacturing production lines generate continuous sensor readings such as temperature, vibration, power consumption, and network metrics. Detecting abnormal patterns in this data is critical for predictive maintenance, operational efficiency, and fault prevention.

This project applies:

- Z-Score Statistical Method
- Isolation Forest (Machine Learning)

to detect anomalies and visualize them with timestamps.

---

## 🎯 Problem Statement

Manufacturing systems generate high-frequency time-series data. Abnormal readings may indicate:

- Machine faults
- Equipment degradation
- Operational inefficiencies
- Maintenance requirements

The objective of this project is to:

- Load and preprocess sensor time-series data
- Handle missing and inconsistent values
- Resample data to regular time intervals
- Apply anomaly detection techniques
- Visualize anomalies with precise timestamps

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- scikit-learn
- Matplotlib

---

## 📊 Dataset Description

The dataset contains timestamped manufacturing sensor readings including:

- Temperature_C
- Vibration_Hz
- Power_Consumption_kW
- Network_Latency_ms
- Packet_Loss_%
- Quality_Control_Defect_Rate_%
- Production_Speed_units_per_hr
- Predictive_Maintenance_Score
- Error_Rate_%
- Machine_ID
- Operation_Mode
- Efficiency_Status

---

## 🔄 Project Workflow

### 1️⃣ Data Loading
- Loaded CSV dataset
- Converted timestamp column to datetime
- Set timestamp as index

### 2️⃣ Data Cleaning
- Removed duplicates
- Handled missing values using interpolation
- Selected numeric sensor features for analysis

### 3️⃣ Time-Series Resampling
- Resampled data into 1-minute intervals

### 4️⃣ Feature Scaling
- Applied StandardScaler for normalization

### 5️⃣ Anomaly Detection

#### ✔ Z-Score Method
- Statistical threshold-based anomaly detection

#### ✔ Isolation Forest
- Machine learning-based anomaly detection
- Contamination parameter set to 1%

### 6️⃣ Visualization
- Plotted time-series data
- Highlighted anomalies using red markers
- Displayed anomaly timestamps

---

## 📈 Sample Results

Anomalies detected in:

- Temperature sensor readings
- Vibration sensor readings
- Power consumption values

(See notebook for full visualizations)

---

## 📥 How to Run This Project

### 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

## Install Required Libraries
pip install pandas numpy matplotlib scikit-learn

## Open Jupyter Notebook
jupyter notebook

# open
Manufacturing Sensor Data Anomaly Detection.ipynb

👤 Author

Pushkar
GitHub: https://github.com/Pushkar-2002



