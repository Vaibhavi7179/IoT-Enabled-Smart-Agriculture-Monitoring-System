# 🌱 IoT-Enabled Smart Agriculture Monitoring System

## 📌 Overview

The **IoT-Enabled Smart Agriculture Monitoring System** is a software-based smart farming solution developed using Python, Flask, SQLite, HTML, CSS, and Bootstrap. The system simulates agricultural sensor data and provides real-time monitoring, smart irrigation control, crop recommendations, weather forecasting, alert generation, analytics, and report generation.

This project demonstrates how IoT concepts and intelligent decision-making can be applied to modern agriculture for improving productivity, resource utilization, and sustainable farming practices.

---

## 🚀 Features

### 🌡 Environmental Monitoring

* Temperature Monitoring
* Humidity Monitoring
* Soil Moisture Monitoring
* Water Level Monitoring
* Light Intensity Monitoring

### 💧 Smart Irrigation System

* Automatic Pump ON/OFF Control
* Soil Moisture-Based Irrigation Logic
* Water Conservation Mechanism

### 🌾 Crop Recommendation

* Recommends suitable crops based on soil moisture conditions
* Supports smart farming decisions

### ☁️ Weather Forecasting

* Simulated Weather Data
* Real-Time Weather API Integration (Optional)

### 🚨 Alert System

* Low Soil Moisture Alerts
* Low Water Level Alerts
* High Temperature Alerts

### 📊 Analytics Dashboard

* Sensor Data Visualization
* Historical Data Monitoring
* Performance Analytics

### 📁 Report Generation

* CSV Report Export
* Historical Data Storage

### 🗄 Database Management

* SQLite Database
* Sensor Data Logging
* Historical Record Storage

---

## 🛠️ Technologies Used

| Technology  | Purpose                 |
| ----------- | ----------------------- |
| Python      | Backend Development     |
| Flask       | Web Framework           |
| SQLite      | Database                |
| HTML5       | Frontend                |
| CSS3        | Styling                 |
| Bootstrap 5 | Responsive Design       |
| Chart.js    | Data Visualization      |
| Pandas      | Data Processing         |
| NumPy       | Data Handling           |
| Requests    | Weather API Integration |

---

## 📂 Project Structure

```text
Smart-Agriculture-System/

│
├── app.py
├── database.py
├── simulator.py
├── irrigation.py
├── crop_recommendation.py
├── weather.py
├── reports.py
│
├── templates/
│   ├── index.html
│   └── analytics.html
│
├── static/
│   └── style.css
│
├── requirements.txt
│
└── agriculture.db
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/IoT-Smart-Agriculture-Monitoring-System.git

cd IoT-Smart-Agriculture-Monitoring-System
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Project

```bash
python app.py
```

Open browser:

```text
http://127.0.0.1:5000
```

---

## 📈 System Workflow

1. Generate Sensor Data
2. Monitor Soil Moisture
3. Analyze Temperature & Humidity
4. Perform Smart Irrigation Decision
5. Generate Alerts
6. Recommend Suitable Crops
7. Display Weather Information
8. Store Data in Database
9. Visualize Analytics
10. Generate Reports

---

## 📊 Dashboard Modules

### Home Dashboard

* Sensor Readings
* Pump Status
* Crop Recommendation
* Weather Information

### Analytics Dashboard

* Temperature Trends
* Soil Moisture Trends
* Humidity Analysis

### Reports Module

* CSV Export
* Historical Data Analysis

---

## 🔮 Future Enhancements

* Machine Learning-Based Crop Prediction
* AI Irrigation Recommendation
* Real IoT Sensor Integration
* SMS & Email Alerts
* Mobile Application Support
* Cloud Deployment
* Weather Forecast API Integration
* Farmer Recommendation System

---

## 🧪 Test Cases

| Test Case          | Expected Result    |
| ------------------ | ------------------ |
| Soil Moisture < 30 | Pump ON            |
| Soil Moisture > 30 | Pump OFF           |
| Water Level < 20   | Alert Generated    |
| Temperature > 38°C | Alert Generated    |
| Valid Data         | Stored in Database |

---

## 🎯 Project Objectives

* Improve Agricultural Productivity
* Optimize Water Usage
* Reduce Manual Monitoring
* Enable Smart Irrigation
* Support Data-Driven Farming
* Promote Sustainable Agriculture

---

## 📸 Screenshots

Add project screenshots here:

```text
screenshots/
├── dashboard.png
├── analytics.png
├── reports.png
```

---

## 👨‍💻 Author

**Vaibhavi S K**

Computer Science Engineering Student

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

---

## 📜 License

This project is developed for educational and academic purposes.

