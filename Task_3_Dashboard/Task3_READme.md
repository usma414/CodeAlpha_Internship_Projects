# 📊 Project 3 — Formula 1 Power BI Dashboard

## 📌 Project Overview

This project presents an interactive **Formula 1 Performance Dashboard** developed in Power BI as part of my CodeAlpha Data Analytics Internship.

The dashboard builds upon the Formula 1 dataset collected and analysed in the previous projects and transforms the key analytical findings into an interactive visual report.

The dashboard focuses on **driver performance, constructor performance, seasonal trends, starting and finishing positions, and positional gains** across the Formula 1 data collected from 2022–2025.

---

## 🎯 Objectives

The main objectives of this dashboard were to:

- Present key Formula 1 performance metrics in a clear visual format.
- Compare driver and constructor performance.
- Analyse points across different seasons.
- Explore the relationship between starting and finishing positions.
- Compare average positions gained or lost by drivers.
- Allow interactive filtering by season.
- Create a professional and easy-to-understand analytical dashboard.

---

## 🖼️ Dashboard Preview

![Formula 1 Power BI Dashboard](F1_Performance_Dashboard.jpg)

---

## 📊 Dashboard KPIs

The dashboard contains four main KPI cards:

- **Total Races**
- **Total Drivers**
- **Total Constructors**
- **Total Points**

---

## 📈 Dashboard Visualizations

### Top Drivers by Total Points
Ranks the leading drivers based on the total points represented in the dataset.

### Constructor Performance
Compares total points accumulated by Formula 1 constructors.

### Total Points by Season
Shows the points represented across the 2022–2025 seasons.

### Starting Grid vs Finishing Position
Uses a scatter plot to explore the relationship between a driver's starting grid position and final finishing position.

### Average Positions Gained per Race
Compares drivers based on their average positional improvement or loss during races.

---

## 🎛️ Interactivity

An interactive **Season slicer** allows users to filter the dashboard by:

- 2022
- 2023
- 2024
- 2025

The connected dashboard visuals dynamically update based on the selected season.

---

## 🧮 DAX Measures

Custom DAX measures were created for dashboard KPIs and analysis, including:

```DAX
Total Drivers =
DISTINCTCOUNT('F1_Final_Data'[Driver])

Total Constructors =
DISTINCTCOUNT('F1_Final_Data'[Constructor])

Total Races =
DISTINCTCOUNT('F1_Final_Data'[Race])

Total Points =
SUM('F1_Final_Data'[Points])

Avg Position Gained =
AVERAGE('F1_Final_Data'[Position Gained])

Race Records =
COUNT('F1_Final_Data'[Race])