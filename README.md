# ForestWatch
Cloud based forest disturbance monitoring and alert system
# ForestWatch

Cloud-based forest disturbance monitoring and alert system.

## 🚀 Overview
ForestWatch is an automated cloud-based platform designed to detect and track forest disturbances over time. Utilizing satellite imagery and automated pipelines, the system processes environmental shifts and directly alerts users when significant changes are detected.

## 🛠️ Tech Stack & Features
* **Core Algorithm:** Built entirely in Python.
* **Satellite Data:** Powered by Sentinel-1A SAR (Synthetic Aperture Radar) imagery, enabling cloud-covered and nighttime monitoring.
* **Automated Alerts:** Disturbance logs are compiled and transmitted once a week directly to users via the **Telegram Bot API**.
* **ETL Pipeline:** Robust, cloud-optimized, and fully operational (working online to date).

## ⚠️ Current Status & Calibration
* **Data Processing:** The end-to-end ETL (Extract, Transform, Load) pipeline is live and stable.
* **Ground-Truthing:** Please note that the predictive models currently require localized calibration through physical groundwork and field data verification to ensure optimal regional accuracy.

## 📦 Getting Started

### Prerequisites
* Python 3.8+
* A Telegram Bot Token (generated via `@BotFather`)
* Valid Copernicus Dataspace / Sentinel Hub API credentials

### Installation & Run
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd forestwatch-ng
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Run the primary ETL execution script:
   ```bash
   python main.py
   ```
