# 🚲 Washington D.C. Bike Sharing Data Analysis (2011–2012) — Tableau Dashboard

An interactive Tableau dashboard exploring two years of bike-sharing usage data to uncover temporal, weather-driven, and behavioural rental patterns.

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)

## 📌 Overview
Bike-share systems generate rich, continuous behavioural data — every rental is a timestamped signal shaped by weather, season, and day type. This project visualizes two years (2011–2012) of Washington D.C. bike-share data to surface rental trends and support data-driven urban mobility and sustainable transport planning.

## 📊 Dataset
- **Size:** 731 daily records
- **Fields:** date, season, year, month, holiday, weekday, working day, weather situation, temperature, "feels-like" temperature, humidity, windspeed, casual riders, registered riders, total rentals (`cnt`)

## 🛠️ Tools & Technologies
Tableau

## 🔍 Approach
- Built an interactive dashboard segmenting rentals by **season, month, and day type** (weekday/weekend/holiday)
- Layered in **weather variables** (temperature, humidity, windspeed, weather situation) to see their effect on ridership
- Compared **casual vs. registered rider** behaviour — these two groups have very different usage patterns
- Designed for exploration: filters let a viewer drill from yearly trends down to daily weather effects

## 📈 Key Insights
- Ridership is strongly seasonal, peaking in warmer months
- Registered riders dominate weekday commute patterns; casual riders skew toward weekends and good weather
- Adverse weather conditions show a clear dampening effect on both rider segments

## 📁 Repository Contents
| File | Description |
|---|---|
| `Ca1 Data Visualisation Tableau.twb` | Tableau workbook |
| `bike sharing dataset.csv` | Dataset (731 days) |
| `ca1 Data Visualisation Report.pdf` | Full report |

## 👤 Author
**Harsanbruno Maria Joseph Esuraj** — MSc Data Analytics, Dublin Business School
[LinkedIn](https://linkedin.com/in/harsanbruno) · [GitHub](https://github.com/harsanbruno2003-glitch)
