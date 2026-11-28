# Plantly 🌱
[Japanese Readme](./README_ja.md)

A weather-powered dashboard that helps you make better plant care decisions.

Plantly analyzes weather forecasts and recent rainfall data to provide simple insights about watering, temperature, rain, and UV conditions.


## 🖼️ Screenshot

![Plantly Screenshot](assets/screenshot.png)


## 🌿 Features

- 🌦 Real-time weather data from Open-Meteo
- 📊 Hourly and daily interactive graphs
- 💧 Watering recommendations based on recent rainfall
- 🌡 Temperature summary for the next 12 hours
- ☔ Rain forecast with probability visualization
- ⚡ UV risk indicator
- 🔄 Auto-refresh every hour

Weather data is stored locally as daily snapshots (previous day data) for future analysis purposes.
Displayed weather remains real-time/current-day data.


## 🚀 Getting Started
### Requirements 
- Python 3.11+
- Internet connection

### Installation
```bash
git clone https://github.com/nycodesea/Plantly.git
cd Plantly
uv sync
```
### Configuration

Edit settings.json and set your location:

```json
{
    "timezone": "Asia/Tokyo",
    "latitude": 35.6,
    "longitude": 139.6
}
```

### Run
⚠️ By default, Plantly runs as a local web server.

If you want to use Dash debug mode instead, modify the settings at the bottom of coreapp.py.
```bash
uv run python coreapp.py
```

Then open:
```text
http://localhost:8050
```

## Built With

- [Open-Meteo](https://open-meteo.com/) - Weather forecast API
- [Dash](https://dash.plotly.com/) - Web dashboard framework
- [Plotly](https://plotly.com/) - Interactive graphs
- [Pandas](https://pandas.pydata.org/) - Data processing
- [NumPy](https://numpy.org/) - Numerical calculations

## 📈 Data Source

Weather data provided by Open-Meteo (CC BY 4.0)

https://open-meteo.com/

---
## 📄 License

MIT License
