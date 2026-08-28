# 📊 Project 2 — Formula 1 Exploratory Data Analysis & Visualization

## 📌 Project Overview

This project is the second stage of my Formula 1 Data Analytics work completed as part of the **CodeAlpha Data Analytics Internship**.

The Formula 1 dataset collected during Project 1 was explored and analysed using Python to identify patterns in driver performance, constructor performance, seasonal points, starting and finishing positions, and positional changes during races.

Statistical analysis and Matplotlib visualizations were used to transform the collected data into meaningful insights.

---

## 🎯 Objectives

- Understand the structure and characteristics of the dataset.
- Analyse Formula 1 driver performance.
- Compare constructor performance.
- Investigate seasonal point patterns.
- Identify race winners and leading drivers.
- Explore the relationship between starting and finishing positions.
- Engineer a feature for positions gained or lost.
- Use statistical analysis to support visual observations.
- Communicate findings through clear visualizations.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- VS Code

---

## 📊 Dataset Overview

The analysed dataset contains:

- **120 race-result records**
- **4 seasons:** 2022–2025
- **4 unique race names**
- **29 drivers**
- **12 constructors**

---

## ⚙️ Feature Engineering

A new feature called **Position Gained** was created:

`Position Gained = Grid - Position`

### Interpretation

- **Positive value** → Driver gained positions.
- **0** → Driver maintained the starting position.
- **Negative value** → Driver lost positions.

This allowed race performance to be analysed beyond points and finishing position alone.

---

# 🔎 Exploratory Data Analysis

## 1. Total Points by Season

| Season | Points |
|---|---:|
| 2022 | 204 |
| 2023 | 203 |
| 2024 | 204 |
| 2025 | 202 |

### Finding

The total points represented in the dataset remained relatively stable across all four seasons.

---

## 2. Race Winners

Race winners were identified by filtering records where:

`Position == 1`

**Max Verstappen** recorded the highest number of race wins in the dataset.

---

## 3. Constructor Performance

The leading constructors by total points were:

| Constructor | Points |
|---|---:|
| Red Bull | 241 |
| Ferrari | 158 |
| Mercedes | 152 |
| McLaren | 104 |
| Aston Martin | 61 |

Red Bull recorded the highest total with **241 points**, giving it an **83-point advantage over Ferrari** within the analysed dataset.

---

## 4. Top Drivers by Total Points

| Driver | Points |
|---|---:|
| Max Verstappen | 150 |
| Sergio Pérez | 91 |
| George Russell | 88 |
| Charles Leclerc | 83 |
| Carlos Sainz | 69 |
| Lando Norris | 61 |
| Lewis Hamilton | 45 |
| Fernando Alonso | 44 |
| Oscar Piastri | 43 |
| Esteban Ocon | 28 |

**Max Verstappen** recorded the highest total with **150 points**.

---

## 5. Starting Grid vs Finishing Position

A scatter plot was created to investigate the relationship between:

- Starting grid position
- Finishing position

The calculated correlation coefficient was approximately:

**r = 0.631**

This indicates a **moderate-to-strong positive relationship**.

Drivers starting closer to the front generally tended to finish closer to the front, although the relationship was not perfect and several exceptions were observed.

---

## 6. Largest Individual Position Gain

The largest positional improvement identified in the dataset was:

**Max Verstappen**

- Starting Grid: **15**
- Finishing Position: **2**
- Positions Gained: **13**

---

## 7. Average Positions Gained

To reduce misleading comparisons caused by very small sample sizes, only drivers with at least **5 race records** were included in the final average-position comparison.

Selected results included:

| Driver | Average Position Change |
|---|---:|
| Lance Stroll | +4.60 |
| Kevin Magnussen | +2.60 |
| Alexander Albon | +1.60 |
| Lewis Hamilton | +1.43 |
| Max Verstappen | 0.00 |
| Charles Leclerc | -2.14 |
| Sergio Pérez | -2.17 |

Among eligible drivers, **Lance Stroll** recorded the highest average positional improvement, while **Sergio Pérez** recorded the largest average positional loss.

---

# 📈 Data Visualizations

The project includes visualizations for:

- Total Points by Season
- Winning Drivers
- Constructor Performance
- Top Drivers by Total Points
- Starting Grid vs Finishing Position
- Average Positions Gained per Race

The visualizations were interpreted using an:

**Observation → Insight → Action**

framework to move beyond simply displaying data and instead communicate meaningful analytical findings.

---

# 💡 Key Insights

- Max Verstappen recorded the highest driver points total and most race wins in the dataset.
- Red Bull recorded the highest constructor points total.
- Starting grid position showed a meaningful relationship with finishing position.
- The Grid–Position correlation was approximately **0.63**.
- Drivers can still gain or lose substantial positions regardless of their starting grid position.
- Lance Stroll recorded the highest average positional improvement among drivers with at least five race records.
- Overall season-level points represented in the dataset remained relatively stable.

---

# 🎯 Recommendations

Based on the analysis:

- Teams could place greater emphasis on qualifying performance because better starting positions were associated with better finishing positions.
- Drivers consistently gaining positions could be investigated further to understand factors associated with their race performance.
- Drivers with negative average positional changes could be analysed for potential contributing factors such as race pace, starts, strategy, pit stops or reliability.
- Constructor and driver performance could be compared across individual seasons to identify changes over time.

---

## ⚠️ Dataset Scope

The dataset contains selected Formula 1 race results collected for this project.

It does **not represent every race from the complete 2022–2025 Formula 1 seasons**. Therefore, all rankings, findings and conclusions should be interpreted within the scope of the collected dataset.

---

## ➡️ Next Stage

The major findings from this analysis were subsequently transformed into an interactive **Power BI dashboard in Project 3**.

---

## 👤 Author

**Muhammad Usman Sarfraz**

BSc (Hons) Computer Science with Artificial Intelligence  
University of Chester

**CodeAlpha Data Analytics Internship**