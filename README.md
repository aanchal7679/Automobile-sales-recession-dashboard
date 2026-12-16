# 🚘 Automobile Sales & Recession Impact Analysis Dashboard

## 📌 Project Overview
Acting as a Data Scientist for **XYZAutomotives**, I analyzed historical automobile sales data (1980–2023) to evaluate how economic recessions impact vehicle demand, pricing sensitivity, unemployment effects, and advertising expenditure. The project consists of two deliverables:
1. **Static & Geospatial Data Analysis (`Automobile_Sales_Visualization.ipynb`):** Deep-dive visual analysis across six historical recession periods (1980, 1981–82, 1991, 2000–01, 2007–09, and 2020 COVID-19) using **Matplotlib**, **Seaborn**, and **Folium**.
2. **Interactive Executive Dashboard (`automobile_sales_dash.py`):** A dynamic web dashboard built with **Plotly** and **Dash** featuring interactive dropdown callbacks for switching between Recession Period Statistics and Yearly Statistics.

- **Tools & Libraries:** Python, `pandas`, `Matplotlib`, `Seaborn`, `Folium`, `Plotly`, `Dash`

---

## 🛠️ Part 1: Exploratory Visualizations (`Matplotlib`, `Seaborn`, `Folium`)
- **Historical Sales & Recession Trends (Line Plots):** Tracked yearly average automobile sales from 1980 to 2023 with recession annotations, alongside dual-series comparisons of advertising spend vs. sales during non-recession periods.
- **Vehicle Segment Breakdown (Grouped Bar Charts):** Compared average sales across 5 vehicle categories (*SuperMiniCar*, *SmallFamilyCar*, *MediumFamilyCar*, *ExecutiveCar*, and *Sports*) between recession and non-recession eras.
- **Macroeconomic & Seasonal Drivers (Subplots, Bubble & Scatter Plots):** Evaluated GDP fluctuations, monthly seasonality weights, consumer confidence, vehicle price elasticity, and unemployment rate impacts during recessions.
- **Advertising Budget Allocation (Pie Charts):** Contrasted total ad spend during recession vs. non-recession periods and broke down recession ad share by vehicle class.
- **Regional Sales Choropleth (`Folium`):** Built an interactive US state-level choropleth map highlighting regional sales volume during economic downturns.

---

## 📊 Part 2: Interactive Plotly & Dash Dashboard (`automobile_sales_dash.py`)
Built an interactive two-dropdown dashboard with dynamic callbacks (`update_input_container` and `update_output_container`) that automatically enables/disables the year selector based on the chosen report mode:

### 1. Recession Period Statistics View
Displays 4 recession-focused charts: average sales fluctuation across recession years, average vehicles sold by type, total advertising expenditure share by vehicle type, and unemployment rate impact across vehicle classes.

![Recession Period Dashboard](recession-dashboard.png)

### 2. Yearly Statistics View
Allows directors to select any year (1980–2023) to inspect overall yearly sales trends, monthly seasonality totals, average vehicles sold by type for the selected year, and yearly advertising share by vehicle category.

![Yearly Statistics Dashboard](yearly-dashboard.png)

---

## 🔍 Key Insights & Findings
- **Segment Vulnerability:** Overall automobile sales drop sharply during recessions—especially for luxury/discretionary segments (**ExecutiveCar** and **Sports**)—while economical segments (**SuperMiniCar** and **SmallFamilyCar**) remain more resilient.
- **Advertising Strategy:** XYZAutomotives significantly reduces total advertising expenditure during recessions and shifts the remaining budget toward lower-priced, high-demand vehicle categories.
- **Macroeconomic Sensitivity:** Higher unemployment rates (particularly above 3%) and higher average vehicle prices strongly suppress sales volume during economic downturns.

---

## 📂 Repository Files
- `Automobile_Sales_Visualization.ipynb` — Complete Jupyter Notebook with Matplotlib, Seaborn, and Folium visualizations
- `automobile_sales_dash.py` — Standalone Python script for running the interactive Plotly & Dash web application
- `recession-dashboard.png` — Screenshot of the Dash app displaying Recession Period Statistics
- `yearly-dashboard.png` — Screenshot of the Dash app displaying Yearly Statistics (2005 view)

