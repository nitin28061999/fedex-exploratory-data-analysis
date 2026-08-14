# 🚚 FedEx Logistics & Shipment Exploratory Data Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=python&logoColor=white)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://seaborn.pydata.org/)

## 📌 Executive Summary

This project conducts an end-to-end **Exploratory Data Analysis (EDA)** on FedEx logistics and shipment operational data. The primary goal is to dissect shipment delays, analyze routing efficiency, evaluate carrier performance, and uncover actionable insights to optimize supply chain turnaround times and delivery SLAs.

---

## 🎯 Key Business Objectives

1. **Shipment Delay Drivers:** Identify key bottlenecks causing arrival and departure delays across origin-destination pairs.
2. **Route Efficiency:** Pinpoint high-density, high-delay corridors to recommend re-routing or capacity adjustments.
3. **Temporal Patterns:** Analyze peak delay windows by day of the week, hour of the day, and seasonal trends.
4. **Operational SLA Optimization:** Provide data-backed recommendations to reduce turnaround time and improve on-time delivery percentages.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3.8+
* **Data Processing & Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Development Environment:** Google Colab / Jupyter Notebook

---

## 🔍 Key Data Insights

* **Peak Delay Windows:** Departure delays spike heavily during late evening transit windows, cascading into next-day delivery SLA breaches.
* **Corridor Bottlenecks:** A small percentage of origin-destination hub pairs account for a disproportionate share of total transit delays.
* **Volume vs. Capacity:** High parcel volume during peak days directly correlates with non-linear increases in processing latency at major sorting hubs.

---

## 💡 Strategic Business Recommendations

* **Hub Capacity Re-allocation:** Shift sorting loads away from overworked transit nodes during peak hours.
* **Predictive SLA Margins:** Adjust customer-facing delivery estimates dynamically based on historic route latency during high-volume periods.
* **Proactive Fleet Scheduling:** Optimize driver and aircraft dispatch schedules around high-delay hourly windows to buffer against downstream bottlenecks.

---

## 📂 Project Structure

```bash
├── data/                  # Raw and cleaned dataset files
├── notebooks/             # Google Colab / Jupyter Notebooks with step-by-step EDA
├── visuals/               # Plots, charts, and dashboard screenshots
├── README.md              # Project documentation
└── requirements.txt       # Python dependencies
