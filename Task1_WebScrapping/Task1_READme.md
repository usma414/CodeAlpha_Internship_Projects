# 🏎️ Project 1 — Formula 1 Web Scraping

## 📌 Project Overview

This project was completed as part of my **CodeAlpha Data Analytics Internship**.

The objective was to collect Formula 1 race-result data from publicly available web pages using Python and transform the extracted information into a structured dataset suitable for further analysis.

The collected dataset contains selected Formula 1 race results from **2022 to 2025** and serves as the foundation for the subsequent Exploratory Data Analysis, visualization, and Power BI dashboard projects.

---

## 🎯 Objectives

- Extract Formula 1 race-result data from public web pages.
- Understand and navigate HTML page structures.
- Convert web-based information into a structured dataset.
- Validate the collected data before analysis.
- Prepare the dataset for EDA and visualization.

---

## 🛠️ Technologies Used

- Python
- Pandas
- BeautifulSoup
- Requests
- Jupyter Notebook

---

## 📊 Dataset Features

The scraped dataset contains the following features:

| Column | Description |
|---|---|
| Season | Formula 1 season |
| Round | Race round |
| Race | Grand Prix name |
| Circuit | Circuit where the race was held |
| Date | Race date |
| Driver | Driver name |
| Constructor | Formula 1 team |
| Grid | Starting grid position |
| Position | Final finishing position |
| Points | Points scored |
| Laps | Number of laps recorded |
| Status | Race completion status |

### Dataset Summary

- **120 race-result records**
- **4 seasons:** 2022–2025
- **4 unique race names**
- **29 drivers**
- **12 constructors**

---

## 🔄 Web Scraping Workflow

The project followed the following workflow:

1. Identified the Formula 1 race-result web pages.
2. Sent HTTP requests to retrieve the required web content.
3. Parsed the HTML structure using BeautifulSoup.
4. Located the relevant race-result information.
5. Extracted race, driver, constructor and performance information.
6. Stored the extracted records in Python data structures.
7. Converted the collected records into a Pandas DataFrame.
8. Inspected the dataset structure and data types.
9. Converted the `Date` column into datetime format.
10. Checked for missing values and validated the resulting dataset.
11. Prepared the data for Exploratory Data Analysis.

---

## 🔍 Data Validation

After scraping, the dataset was inspected to ensure that it was suitable for further analysis.

The validation process included:

- Checking rows and columns.
- Reviewing column names.
- Checking data types.
- Checking for missing values.
- Examining unique seasons.
- Examining unique races.
- Reviewing drivers and constructors.
- Reviewing descriptive statistics for numerical variables.

---

## 💡 Key Learning Outcomes

Through this project, I gained practical experience in:

- Web scraping with Python.
- Navigating HTML structures.
- Using BeautifulSoup and Requests.
- Building custom datasets from web-based information.
- Structuring data using Pandas.
- Validating collected data.
- Preparing raw data for downstream analytics.

---

## ➡️ Next Stage

The resulting dataset was used in **Project 2 — Formula 1 Exploratory Data Analysis & Visualization**, where driver performance, constructor performance, seasonal trends and race-position behaviour were investigated.

---

## 👤 Author

**Muhammad Usman Sarfraz**

BSc (Hons) Computer Science with Artificial Intelligence  
University of Chester

**CodeAlpha Data Analytics Internship**