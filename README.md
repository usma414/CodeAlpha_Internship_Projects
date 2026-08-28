# 🏎️ Formula 1 Data Analytics — CodeAlpha Internship

## 📌 Project Overview

This repository contains my Formula 1 Data Analytics work completed as part of the **CodeAlpha Data Analytics Internship**.

The project demonstrates an end-to-end data analytics workflow, beginning with collecting Formula 1 race data from public web pages and progressing through Exploratory Data Analysis, statistical analysis, visualization, and interactive business intelligence reporting.

### 🔄 Complete Analytics Workflow

**Web Scraping → Data Preparation → EDA → Feature Engineering → Statistical Analysis → Data Visualization → Power BI Dashboard**

The repository is divided into three tasks representing the major stages of the analytics process.

---

# 📂 Tasks

## 🌐 Task 1 — Formula 1 Web Scraping

The first stage focuses on collecting and structuring Formula 1 race-result data from public web pages using Python.

### Key Tasks

- Retrieved Formula 1 race-result data from web pages.
- Parsed HTML using BeautifulSoup.
- Extracted driver, constructor, race and performance information.
- Created a structured Pandas DataFrame.
- Checked data types and missing values.
- Validated the collected dataset.
- Prepared the resulting data for further analysis.

### Technologies

`Python` `Pandas` `BeautifulSoup` `Requests` `Jupyter Notebook`

---

## 📊 Task 2 — Exploratory Data Analysis & Visualization

The second stage analyses the collected Formula 1 dataset to identify meaningful patterns and performance trends.

### Analysis Included

- Total Points by Season
- Race Wins by Driver
- Constructor Performance
- Top Drivers by Total Points
- Starting Grid vs Finishing Position
- Correlation Analysis
- Position Gains and Losses
- Average Positions Gained
- Python Data Visualization
- Observation, Insight and Action analysis

### Technologies

`Python` `Pandas` `NumPy` `Matplotlib` `Jupyter Notebook`

---

## 📈 Task 3 — Power BI Dashboard

The final stage transforms the major analytical findings into an interactive **Formula 1 Performance Dashboard**.

### Dashboard Features

- Total Races KPI
- Total Drivers KPI
- Total Constructors KPI
- Total Points KPI
- Top Drivers by Total Points
- Constructor Points
- Total Points by Season
- Starting Grid vs Finishing Position
- Average Positions Gained per Race
- Interactive Season slicer

### Technologies

`Power BI` `Power Query` `DAX`

---

# 📊 Dataset Overview

The final dataset contains:

- **120 race-result records**
- **4 seasons:** 2022–2025
- **4 unique race names**
- **29 drivers**
- **12 constructors**

### Dataset Features

| Feature | Description |
|---|---|
| Season | Formula 1 season |
| Round | Race round |
| Race | Grand Prix name |
| Circuit | Race circuit |
| Date | Race date |
| Driver | Driver name |
| Constructor | Formula 1 team |
| Grid | Starting grid position |
| Position | Final finishing position |
| Points | Points scored |
| Laps | Number of laps recorded |
| Status | Race completion status |
| Position Gained | Difference between starting and finishing position |

---

# ⚙️ Feature Engineering

A new analytical feature was created during the EDA stage:

`Position Gained = Grid - Position`

### Interpretation

- **Positive value** → Driver gained positions.
- **Zero** → Driver maintained the starting position.
- **Negative value** → Driver lost positions.

This allowed driver race performance to be investigated beyond points and finishing position alone.

---

# 🔍 Key Findings

## 🏆 Driver Performance

**Max Verstappen** recorded the highest total driver points with:

**150 points**

He also recorded the highest number of race wins within the collected dataset.

---

## 🏎️ Constructor Performance

**Red Bull** recorded the highest constructor points total with:

**241 points**

The leading constructors were:

| Constructor | Points |
|---|---:|
| Red Bull | 241 |
| Ferrari | 158 |
| Mercedes | 152 |
| McLaren | 104 |
| Aston Martin | 61 |

Red Bull held an **83-point advantage over Ferrari** within the analysed dataset.

---

## 🎯 Starting Grid vs Finishing Position

A scatter plot was used to investigate the relationship between starting and finishing positions.

The calculated correlation coefficient was approximately:

**r = 0.631**

This indicates a **moderate-to-strong positive relationship**.

Drivers starting closer to the front generally tended to finish closer to the front, although starting position did not completely determine the final race result.

---

## 🔄 Position Changes

The largest individual positional improvement identified in the dataset was recorded by:

### Max Verstappen

**Starting Grid: 15 → Finishing Position: 2**

**Positions Gained: 13**

For the average-position analysis, only drivers with at least **5 race records** were considered to reduce the influence of very small samples.

Among eligible drivers, **Lance Stroll** recorded the highest average positional improvement at approximately:

**+4.6 positions per race**

---

# 📈 Python Data Visualization

Matplotlib visualizations were created for:

- Total Points by Season
- Winning Drivers
- Constructor Performance
- Top Drivers by Total Points
- Starting Grid vs Finishing Position
- Average Positions Gained per Race

The visual analysis followed an:

### Observation → Insight → Action

framework to translate charts into meaningful analytical conclusions and potential areas for further investigation.

---

# 📊 Power BI Dashboard

The final stage involved developing an interactive:

## Formula 1 Performance Analysis | 2022–2025

### Driver, Constructor & Race Performance Dashboard

The dashboard combines KPIs, driver rankings, constructor performance, seasonal trends, starting-grid analysis and positional-change analysis into a single interactive report.

### Dashboard KPIs

- Total Races
- Total Drivers
- Total Constructors
- Total Points

### Dashboard Visualizations

- Top Drivers by Total Points
- Constructor Points
- Total Points by Season
- Starting Grid vs Finishing Position
- Average Positions Gained per Race

### Interactivity

A **Season slicer** enables users to explore the dashboard across:

`2022 | 2023 | 2024 | 2025`

---

# 🖼️ Power BI Dashboard Preview

![Formula 1 Power BI Dashboard](Task_3_Dashboard/F1_Performance_Dashboard.jpg)

The complete interactive Power BI report is available in the `Task_3_Dashboard` folder.

---

# 🛠️ Technology Stack

| Area | Technologies |
|---|---|
| Programming | Python |
| Data Collection | Requests, BeautifulSoup |
| Data Manipulation | Pandas, NumPy |
| Exploratory Analysis | Pandas |
| Statistical Analysis | Correlation Analysis |
| Visualization | Matplotlib |
| Business Intelligence | Power BI |
| Data Transformation | Power Query |
| Measures | DAX |
| Development Environment | Jupyter Notebook |
| Version Control | Git & GitHub |

---

# 📁 Repository Structure

    CodeAlpha_F1_Data_Analytics/
    │
    ├── Task_1_Web_Scraping/
    │   ├── F1_Web_Scraping.ipynb
    │   ├── F1_Scraped_Data.csv
    │   └── README.md
    │
    ├── Task_2_EDA_Visualization/
    │   ├── F1_EDA_Visualization.ipynb
    │   ├── F1_Final_Data.csv
    │   └── README.md
    │
    ├── Task_3_Dashboard/
    │   ├── F1_Performance_Dashboard.pbix
    │   ├── F1_Performance_Dashboard.jpg
    │   └── README.md
    │
    └── README.md

---

# 🎓 Skills Demonstrated

This project demonstrates practical experience in:

- Web Scraping
- Data Collection
- Data Validation
- Data Preparation
- Exploratory Data Analysis
- Feature Engineering
- Statistical Analysis
- Correlation Analysis
- Data Visualization
- Data Storytelling
- Power BI
- Power Query
- DAX
- Dashboard Development
- Interactive Reporting
- Insight Generation
- Git & GitHub

---

# ⚠️ Dataset Scope

The dataset contains selected Formula 1 race results collected specifically for this internship project.

It does **not represent every race from the complete 2022–2025 Formula 1 seasons**.

All rankings, statistics and conclusions presented in this repository should therefore be interpreted within the scope of the collected dataset.

---

# 🚀 Conclusion

This Formula 1 project demonstrates an end-to-end data analytics workflow, beginning with web-based data collection and progressing through data preparation, exploratory analysis, feature engineering, statistical investigation, visualization and interactive dashboard development.

The project strengthened my ability to:

- Collect and structure real-world web data.
- Explore and analyse datasets using Python.
- Engineer new analytical features.
- Support observations using statistical measures.
- Communicate insights through effective visualizations.
- Develop interactive dashboards using Power BI and DAX.
- Present a complete analytics project through GitHub.

---

## 👤 Author

**Muhammad Usman Sarfraz**

BSc (Hons) Computer Science with Artificial Intelligence  
University of Chester

**CodeAlpha Data Analytics Internship**