# 📊 World Population Distribution Analysis — SkillCraft Technology DS Task 1

## 📌 Objective
Create bar charts and histograms to visualize the distribution of 
population data across countries and continents using the World 
Population Dataset.

---

## 📦 Dataset
- **Source:** Kaggle — World Population Dataset
- **Countries Analyzed:** 234
- **Columns:** Population data from 1970 to 2022, Area, Density, Growth Rate
- **Link:** https://www.kaggle.com/datasets/iamsouravbanerjee/world-population-dataset

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|------|---------|
| Python 3.13 | Core programming language |
| Pandas | Data loading & cleaning |
| NumPy | Numerical computations |
| Matplotlib | Chart creation |
| Seaborn | Beautiful visualizations |
| Jupyter Notebook | Development environment |

---

## 📊 Charts Created

### 1. Top 10 Most Populated Countries
![Top 10 Countries](top10_countries.png)

### 2. Population Distribution Histogram
![Population Histogram](population_histogram.png)

### 3. Population by Continent
![Continent Analysis](continent_analysis.png)

### 4. Population Growth Rate Distribution
![Growth Rate](growth_rate.png)

### 5. Population Density Distribution
![Density Analysis](density_analysis.png)

### 6. World Population Share
![Population Share](population_share.png)

### 7. Population Trend Over Time
![Population Trend](population_trend.png)

---

## 🔍 Key Insights

- **World Population (2022):** 7.97 Billion people across 234 countries
- **Most Populated:** China leads with the highest population
- **Least Populated:** Vatican City has the smallest population
- **Most Dense:** Macau is the most densely populated territory
- **Fastest Growing:** Moldova has the highest growth rate
- **Dominant Continent:** Asia holds the largest share of world population
- **Average Growth Rate:** 1.0096 across all countries
- **Median Population:** Most countries have around 5.56 Million people
- **Skewed Distribution:** A few very large countries dominate — most 
  countries are actually small in population

---

## 📈 Visualizations Summary

| Chart | Type | Variable |
|-------|------|---------|
| Top 10 countries | Horizontal Bar | 2022 Population |
| All countries distribution | Histogram | 2022 Population |
| Countries under 50M | Histogram | 2022 Population |
| Population by continent | Bar Chart | Continent totals |
| Countries per continent | Bar Chart | Count |
| Growth rate distribution | Histogram | Growth Rate |
| Fastest growing countries | Bar Chart | Growth Rate |
| Density distribution | Histogram | Density per km² |
| Most dense countries | Bar Chart | Density |
| Population share | Pie Chart | World % |
| Population trend | Line Chart | 1970–2022 |

---

## 💡 Key Learnings
- **Histograms** reveal distribution shape — world population is 
  heavily right-skewed (few huge countries, many small ones)
- **Bar charts** make category comparisons instantly clear
- **Mean vs Median** — mean is pulled up by China/India, 
  median better represents a "typical" country
- **Data visualization** turns raw numbers into actionable insights

---

## ✅ Skills Gained
- Data loading & exploration with Pandas
- Distribution analysis & statistical summaries
- Histogram creation & interpretation
- Bar chart & pie chart visualization
- Multi-chart dashboard layout with Matplotlib
- Drawing business insights from visual data

---

## 📁 Repository Structure

```
SCT_DS_1/
├── analysis.ipynb           ← Full Jupyter Notebook
├── dataset.csv              ← World Population Dataset
├── top10_countries.png      ← Top 10 populated countries
├── population_histogram.png ← Population distribution
├── continent_analysis.png   ← Continent breakdown
├── growth_rate.png          ← Growth rate analysis
├── density_analysis.png     ← Density distribution
├── population_share.png     ← World population share
├── population_trend.png     ← Historical trend
└── README.md                ← Project documentation
```



