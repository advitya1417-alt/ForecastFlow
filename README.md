# 🌦️ ForecastFlow

> **ForecastFlow** is a simple and fun weather dashboard that brings real-time weather updates right to your screen! Just enter a city name, and ForecastFlow fetches live weather data using the OpenWeatherMap API and displays it in an easy-to-understand visualization.

---

## ✨ Features

* 🌍 Search weather by city
* 🌡️ View real-time temperature
* 💧 Check humidity levels
* 🌬️ See wind speed
* 📊 Visualize weather data with Matplotlib
* 🖥️ Simple and user-friendly interface

---

## 🛠️ Tech Stack

* 🐍 Python
* 🌐 OpenWeatherMap API
* 📦 Requests
* 📊 Matplotlib
* 🎨 Flask (for the web interface)

---

## 📂 Project Structure

```text
ForecastFlow/
│── app.py
│── weather.py
│── dashboard.py
│── config.py
│── requirements.txt
│
├── templates/
│   └── index.html
│
├── static/
│   └── weather_chart.png
```

---

## 🚀 Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/ForecastFlow.git
```

2. Move into the project folder

```bash
cd ForecastFlow
```

3. Install the required libraries

```bash
pip install -r requirements.txt
```

4. Add your **OpenWeatherMap API Key** in `config.py`

```python
API_KEY = "YOUR_API_KEY"
```

5. Run the project

```bash
python app.py
```

---

## 📸 Preview

Enter a city name, click **Get Weather**, and ForecastFlow will show:

* 🌡️ Temperature
* 💧 Humidity
* 🌬️ Wind Speed
* ☁️ Weather Condition
* 📊 A colorful weather chart

---

## 📚 What I Learned

While building this project, I learned how to:

* Connect to a public API
* Fetch and process live weather data
* Visualize data using Matplotlib
* Build a simple Flask web application
* Display dynamic content on a webpage

---

## 🎯 Future Improvements

* 📍 Auto-detect current location
* 📅 5-day weather forecast
* 🌙 Dark mode
* 🗺️ Interactive weather maps
* 🌅 Sunrise and sunset details
* ❤️ Search history

---

## 🤝 Contributing

Have an idea to make ForecastFlow even cooler? Feel free to fork the repository, improve it, and submit a pull request!

---

## ⭐ If you like this project...

Give it a ⭐ on GitHub—it really helps and motivates me to build more fun projects! 🌦️💙

