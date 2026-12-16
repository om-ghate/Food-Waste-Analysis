# ♻️ Food Inventory, Demand & Waste Intelligence

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Analysis-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualizations-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0?style=for-the-badge)

An end-to-end Exploratory Data Analysis (EDA) investigating spoilage drivers, demand-supply mismatches, promotional impact, and operational waste patterns across **8,000 commercial food inventory records** spanning **January 1, 2025 to December 31, 2025**.

---

## 📋 Table of Contents
- [Project Overview](#-project-overview)
- [Dataset Schema & Preprocessing](#-dataset-schema--preprocessing)
- [Repository Structure](#-repository-structure)
- [15 Analytical Problem Statements & Solutions](#-15-analytical-problem-statements--solutions)
  - [Category 1: Food Waste Magnitude, Distribution & Trends (Q1–Q3)](#category-1-food-waste-magnitude-distribution--trends-q1q3)
  - [Category 2: Food Waste Drivers & Operational Factors (Q4–Q7)](#category-2-food-waste-drivers--operational-factors-q4q7)
  - [Category 3: Waste Category & Business-Level Comparisons (Q8–Q11)](#category-3-waste-category--business-level-comparisons-q8q11)
  - [Category 4: Food Inventory, Promotions & Demand Alignment (Q12–Q15)](#category-4-food-inventory-promotions--demand-alignment-q12q15)
- [Executive Summary & Recommendations](#-executive-summary--recommendations)
- [Limitations & Future Scope](#-limitations--future-scope)
- [How to Run Locally](#-how-to-run-locally)

---

## 🎯 Project Overview

Commercial food businesses—including supermarkets, restaurants, cloud kitchens, and cafeterias—lose significant inventory daily due to overproduction, expiry, demand fluctuations, and storage issues. This project follows a structured analytical pipeline (**Understand → Clean → Question → Analyse → Visualise → Interpret → Conclude**) to convert raw operational logs into practical inventory-planning insights.

### Key Highlights
- **46,179 total units wasted** across **8,000 daily inventory records** (`365` days in `2025`).
- **Prepared Food** is the single largest waste category (**13,362 units**, or **28.9%** of total waste).
- **Supermarkets** account for nearly half (**46.0%**, or **21,248 units**) of all recorded waste across business types.
- **Overproduction** is both the most frequent waste driver (**33.8%** of waste records) and the most severe per incident (**19.50 units/record**).
- **Remaining Stock** correlates strongly with **Waste Quantity** ($r = 0.943$), confirming that excess unsold inventory directly translates into spoilage.

---

## 🗂️ Dataset Schema & Preprocessing

### 1. Dataset Dimensions & Structure
- **Rows & Columns:** `8,000` records × `16` columns (`0` duplicate rows).
- **Business Types (4):** `Restaurant` (2,455), `Supermarket`, `Cafeteria`, `Cloud Kitchen`.
- **Food Categories (6):** `Prepared Food` (1,479), `Bakery`, `Fruits`, `Vegetables`, `Meat`, `Dairy`.

| Column Name | Data Type | Description | Missing Values Handled |
| :--- | :--- | :--- | :--- |
| `Inventory_ID` | `string` | Unique identifier for each inventory log (`INV000001`–`INV008000`) | None (`0.00%`) |
| `Date` | `datetime64` | Record date (`2025-01-01` to `2025-12-31`), parsed via `pd.to_datetime()` | None (`0.00%`) |
| `Business_Type` | `string` | Operating segment (`Supermarket`, `Restaurant`, `Cloud Kitchen`, `Cafeteria`) | None (`0.00%`) |
| `Food_Category` | `string` | Product group (`Prepared Food`, `Fruits`, `Bakery`, `Vegetables`, `Meat`, `Dairy`) | None (`0.00%`) |
| `Purchase_Quantity` | `int64` | Total units procured/prepared for the day | None (`0.00%`) |
| `Units_Sold` | `int64` | Total units sold to customers | None (`0.00%`) |
| `Remaining_Stock` | `int64` | Unsold units left at end of cycle (`Purchase_Quantity - Units_Sold`) | None (`0.00%`) |
| `Shelf_Life_Days` | `float64` | Expected shelf life in days | `235` (`2.94%`) → Imputed with **Median (`4.0`)** |
| `Storage_Temperature` | `float64` | Storage temperature (°C) | `186` (`2.33%`) → Imputed with **Median (`7.5`)** |
| `Daily_Demand` | `float64` | Estimated daily customer demand (units) | `210` (`2.62%`) → Imputed with **Median (`94.0`)** |
| `Promotion` | `string` | Whether an active promotional discount ran (`Yes` / `No`) | None (`0.00%`) |
| `Weather` | `string` | Daily weather condition (`Sunny`, `Cloudy`, `Rainy`, `Hot`) | `203` (`2.54%`) → Imputed with **Mode (`Sunny`)** |
| `Waste_Quantity` | `int64` | Total units discarded as food waste | None (`0.00%`) |
| `Waste_Reason` | `string` | Recorded cause (`Overproduction`, `Expired`, `Low Demand`, `Storage Issue`, `No Waste`) | None (`0.00%`) |
| `Donation_Made` | `string` | Whether surplus food was donated (`Yes` / `No`) | `233` (`2.91%`) → Imputed with **Mode (`No`)** |
| `Waste_Level` | `string` | Severity tier (`Low`, `Medium`, `High`) | None (`0.00%`) |

### 2. Feature Engineering
- **`Month_Period`:** Extracted `YYYY-MM` period strings from `Date` (`dt.to_period('M')`) for monthly time-series aggregation.
- **`Is_Weekend_Calc`:** Derived boolean weekday/weekend flag (`dt.day_of_week >= 5`) to compare weekend vs. weekday stock turnover.

---

## 📁 Repository Structure

```text
Food-Waste-Analysis/
├── Food_Waste_Analysis.ipynb   # Full Jupyter Notebook with code, markdown cards & charts
├── food_waste_dataset.csv      # Raw dataset (8,000 inventory records)
├── images/                     # Exported high-resolution visualizations (Q1–Q15)
│   ├── q01_waste_by_category.png
│   ├── q02_waste_levels_distribution.png
│   ├── ...
│   └── q15_weekday_vs_weekend_movement.png
└── README.md                   # Project documentation & analytical report
```

---

## 🔍 15 Analytical Problem Statements & Solutions

The investigation is organized into **4 analytical categories** addressing **15 core business questions**.

---

### Category 1: Food Waste Magnitude, Distribution & Trends (Q1–Q3)

#### Problem 1: Which food categories have the highest total and average food waste per record?
- **Method:** Grouped `Waste_Quantity` by `Food_Category` using `.sum()` and `.mean()`, sorted descending, and plotted side-by-side bar charts.
- **Solution & Findings:**
  - **Prepared Food** recorded both the highest total waste (**13,362 units**, ~**28.9%** of all waste) and highest average waste (**9.03 units/record**).
  - **Fruits** (**7,123 units** total; **4.98** avg) and **Bakery** (**7,055 units** total; **5.66** avg) ranked second and third in volume.
  - **Dairy** recorded the lowest total waste (**5,301 units**) and lowest average waste (**4.56 units/record**).
  - **Actionable Takeaway:** Prioritize tighter batch sizing, portion control, and shelf-life tracking in **Prepared Food**.

![Total and Average Food Waste by Category](images/q01_waste_by_category.png)

---

#### Problem 2: Which food waste levels (`Low`, `Medium`, `High`) occur most frequently?
- **Method:** Computed frequency counts via `.value_counts()` on `Waste_Level` and mapped severity colors (`Low` = green, `Medium` = amber, `High` = red).
- **Solution & Findings:**
  - **Low** waste occurred most frequently with **4,331 records** (**54.1%**).
  - **Medium** waste accounted for **2,397 records** (**30.0%**).
  - **High** waste occurred least frequently with **1,272 records** (**15.9%**).
  - **Actionable Takeaway:** While most daily logs fall into the `Low` tier, auditing the operational triggers behind the **1,272 `High`-waste incidents** offers the fastest route to cutting acute spoilage.

![Distribution of Food Waste Levels](images/q02_waste_levels_distribution.png)

---

#### Problem 3: How does total food waste quantity change over the months?
- **Method:** Extracted `Month_Period` (`2025-01` to `2025-12`) from `Date`, aggregated monthly `Waste_Quantity`, and visualized the annual trajectory with annotated line markers.
- **Solution & Findings:**
  - **October (`2025-10`)** recorded the peak monthly waste at **4,580 units**, followed by **July (`2025-07`)** at **4,290 units** and **January (`2025-01`)** at **4,161 units**.
  - **June (`2025-06`)** recorded the lowest monthly waste at **2,961 units**, followed by **February (`2025-02`)** at **3,023 units**.
  - Waste fluctuated cyclically across the year rather than following a monotonic upward or downward trend.
  - **Actionable Takeaway:** Align procurement buffers with seasonal demand shifts—especially ahead of **October** and **July** spikes.

![Total Food Waste by Month](images/q03_monthly_waste_trend.png)

---

### Category 2: Food Waste Drivers & Operational Factors (Q4–Q7)

#### Problem 4: What are the most common recorded reasons for food waste?
- **Method:** Filtered out `'No Waste'` entries (`df['Waste_Reason'] != 'No Waste'`) and calculated relative proportions across the **4,585 active waste records** using a donut chart.
- **Solution & Findings:**
  - **Overproduction:** **1,550 records (33.8%)** — #1 most frequent cause.
  - **Expired:** **1,411 records (30.8%)** — #2 cause.
  - **Low Demand:** **1,295 records (28.2%)** — #3 cause.
  - **Storage Issue:** **329 records (7.2%)** — least frequent cause.
  - **Actionable Takeaway:** Over 92% of waste incidents stem from demand/production mismatches and expiry rather than cold-chain failures; focus on dynamic batch sizing and FEFO (First-Expired, First-Out) stock rotation.

![Distribution of Food Waste Records by Reason](images/q04_waste_reasons_donut.png)

---

#### Problem 5: Is waste quantity different when a promotion is running?
- **Method:** Grouped `Waste_Quantity` by `Promotion` (`Yes` vs. `No`) to evaluate total waste share and per-record averages.
- **Solution & Findings:**
  - **Non-promotional periods (`No`)** accounted for **82.2%** of total recorded waste, with an average of **5.89 units/record**.
  - **Promotional periods (`Yes`)** accounted for **17.8%** of total waste, with an average of **5.29 units/record** (**0.60 units lower** per record).
  - **Actionable Takeaway:** Targeted markdowns and timely promotions help clear slow-moving perishable stock before expiration.

![Share of Total Food Waste by Promotion Status](images/q05_waste_by_promotion_status.png)

---

#### Problem 6: How does waste vary by weather condition on average?
- **Method:** Computed mean `Waste_Quantity` across `Weather` categories (`Sunny`, `Cloudy`, `Hot`, `Rainy`) using `sns.barplot()`.
- **Solution & Findings:**
  - **Rainy** weather produced the highest average waste at **~12.08 units/record**—more than double every other condition.
  - **Cloudy** weather averaged **~5.45 units/record**, **Sunny** averaged **~4.08 units/record**, and **Hot** weather recorded the lowest average at **~3.00 units/record**.
  - **Actionable Takeaway:** Rainy days sharply curb foot traffic and walk-in orders; integrating short-term weather forecasts into daily prep schedules can prevent weather-induced overstock.

![Average Food Waste by Weather](images/q06_waste_by_weather.png)

---

#### Problem 7: Which waste reasons have the highest average waste quantity?
- **Method:** Filtered active waste logs (`Waste_Reason != 'No Waste'`) and calculated mean `Waste_Quantity` per reason.
- **Solution & Findings:**
  - **Overproduction** generated the highest severity per incident at **~19.50 units/record** (nearly 3× higher than expiry or storage issues).
  - **Expired** (**~6.82 units/record**) and **Storage Issue** (**~6.80 units/record**) showed nearly identical moderate severity.
  - **Low Demand** had the lowest per-incident severity at **~3.16 units/record**.
  - **Actionable Takeaway:** **Overproduction** is a dual threat—highest in both frequency (`33.8%`) and batch loss (`19.50 units`)—making conservative batch preparation the #1 operational lever.

![Average Waste Quantity by Waste Reason](images/q07_avg_waste_by_reason.png)

---

### Category 3: Waste Category & Business-Level Comparisons (Q8–Q11)

#### Problem 8: Which business types generate the most food waste?
- **Method:** Aggregated total `Waste_Quantity` by `Business_Type` and visualized percentage contributions via an exploded pie chart.
- **Solution & Findings:**
  - **Supermarkets:** **21,248 units (46.0%)** — largest waste generator.
  - **Restaurants:** **24.1%** of total waste.
  - **Cloud Kitchens:** **18.8%** of total waste.
  - **Cafeterias:** **5,125 units (11.1%)** — lowest total waste.
  - **Actionable Takeaway:** Supermarkets generate nearly half of all food waste due to high stock volumes and broad assortments, requiring stricter inventory turnover controls.

![Contribution of Business Types to Total Food Waste](images/q08_waste_by_business_type.png)

---

#### Problem 9: How does waste quantity compare with units sold across food categories?
- **Method:** Grouped `Units_Sold` and `Waste_Quantity` by `Food_Category`, computed descriptive waste-to-sales ratios, and plotted horizontal grouped bars.
- **Solution & Findings:**
  - **Prepared Food:** **13,362 units wasted** vs. **141,030 units sold** — highest waste-to-sales ratio at **~9.47%**.
  - **Bakery:** **7,055 wasted** vs. **120,944 sold** (**~5.83%**).
  - **Meat:** **6,654 wasted** vs. **121,920 sold** (**~5.46%**).
  - **Fruits:** **7,123 wasted** vs. **139,350 sold** (**~5.11%**).
  - **Vegetables:** **6,684 wasted** vs. **138,904 sold** (**~4.81%**).
  - **Dairy:** **5,301 wasted** vs. **113,529 sold** — lowest waste-to-sales ratio at **~4.67%**.
  - **Actionable Takeaway:** Prepared Food loses nearly **1 unit for every 10.5 units sold**, more than double the loss rate of Dairy.

![Food Category: Sales vs Waste Comparison](images/q09_sales_vs_waste_by_category.png)

---

#### Problem 10: What is the average waste quantity for each business type and food category?
- **Method:** Built a 2D pivot table (`Food_Category` × `Business_Type`) aggregating mean `Waste_Quantity` and rendered an annotated heatmap.
- **Solution & Findings:**
  - **Highest Hotspot:** **Supermarkets – Prepared Food** averaged **14.19 units/record**, followed by **Cloud Kitchens – Prepared Food** (**9.8 units**) and **Supermarkets – Meat** (**8.5 units**).
  - **Lowest Waste Cell:** **Cafeterias – Fruits** averaged **2.58 units/record**.
  - **Supermarkets** recorded the highest average waste across **all 6 food categories**, while **Prepared Food** was the #1 waste category inside Supermarkets, Cloud Kitchens, and Restaurants.
  - **Actionable Takeaway:** Deploy targeted waste-reduction interventions specifically on **Supermarket Prepared Food** and **Cloud Kitchen Prepared Food** counters rather than uniform store-wide policies.

![Average Waste by Food Category and Business Type](images/q10_avg_waste_heatmap.png)

---

#### Problem 11: What are the most common waste reasons within each business type?
- **Method:** Plotted a grouped countplot of `Business_Type` segmented by `Waste_Reason` (excluding `'No Waste'`).
- **Solution & Findings:**
  - **Supermarkets:** Dominated by **Overproduction (611 records)** and **Expired (~572 records)**.
  - **Cloud Kitchens:** Driven primarily by **Overproduction (338 records)** and **Expired (~308 records)**.
  - **Cafeterias:** Driven primarily by **Low Demand (511 records)**.
  - **Restaurants:** Driven primarily by **Low Demand (482 records)**, closely followed by **Overproduction (~441 records)** and **Expired (~407 records)**.
  - **Actionable Takeaway:** Waste-reduction strategies must be tailored by operating model—**Supermarkets & Cloud Kitchens** need batch/stock-level caps, whereas **Cafeterias & Restaurants** need better daily footfall/demand forecasting.

![Waste Reasons Across Business Types](images/q11_waste_reasons_by_business.png)

---

### Category 4: Food Inventory, Promotions & Demand Alignment (Q12–Q15)

#### Problem 12: How are purchase quantity, units sold, remaining stock, and waste related?
- **Method:** Calculated the Pearson correlation matrix across `Purchase_Quantity`, `Units_Sold`, `Remaining_Stock`, and `Waste_Quantity` and plotted an annotated heatmap.
- **Solution & Findings:**
  - **Remaining Stock ↔ Waste Quantity:** Very strong positive correlation (**$r = 0.943$**).
  - **Purchase Quantity ↔ Remaining Stock:** Strong positive correlation (**$r = 0.744$**).
  - **Purchase Quantity ↔ Units Sold:** Strong positive correlation (**$r = 0.710$**).
  - **Purchase Quantity ↔ Waste Quantity:** Moderate-to-strong positive correlation (**$r = 0.692$**).
  - **Units Sold ↔ Remaining Stock / Waste Quantity:** Near-zero linear correlation (**$r = 0.050$** and **$r = 0.035$**).
  - **Actionable Takeaway:** Waste is overwhelmingly a function of **over-purchasing and leftover stock** rather than low sales volume alone. Trimming safety-stock buffers directly reduces end-of-day waste.

![Correlation Between Inventory & Quantities](images/q12_inventory_correlation_heatmap.png)

---

#### Problem 13: Does an active promotion reduce remaining stock quantity?
- **Method:** Grouped `Remaining_Stock` by `Promotion` status (`Yes` vs. `No`) to measure leftover stock share.
- **Solution & Findings:**
  - Records **without promotions (`No`)** held **83.8%** of total remaining unsold stock.
  - Records **with promotions (`Yes`)** held only **16.2%** of total remaining stock.
  - **Actionable Takeaway:** Promotional pricing strongly aligns with lower end-of-cycle inventory carry-over and can be deployed dynamically for items nearing expiry.

![Share of Remaining Stock by Promotion Status](images/q13_remaining_stock_by_promotion.png)

---

#### Problem 14: How do daily customer demand and actual units sold compare across food categories?
- **Method:** Computed category-level means for `Daily_Demand` and `Units_Sold` and compared them via a grouped bar chart.
- **Solution & Findings:**
  - **Average Daily Demand exceeded Average Units Sold in every single food category**, leaving a consistent gap of **7.42 to 8.49 units/record**:
    - **Meat:** `105.87` demand vs. `97.38` sold (`8.49` unit gap)
    - **Dairy:** `105.65` demand vs. `97.70` sold (`7.95` unit gap)
    - **Vegetables:** `105.32` demand vs. `97.20` sold (`8.12` unit gap)
    - **Fruits:** `104.99` demand vs. `97.38` sold (`7.61` unit gap)
    - **Bakery:** `104.59` demand vs. `96.99` sold (`7.60` unit gap)
    - **Prepared Food:** `102.77` demand vs. `95.35` sold (`7.42` unit gap)
  - **Actionable Takeaway:** Investigate whether this persistent ~7–8 unit gap reflects localized stockouts on high-demand SKUs, shelf-display unavailability, or demand-estimation bias.

![Average Daily Demand vs Units Sold by Food Category](images/q14_demand_vs_sales_by_category.png)

---

#### Problem 15: Does inventory movement differ between weekdays and weekends?
- **Method:** Engineered `Is_Weekend_Calc` (`Saturday`/`Sunday` vs. `Monday`–`Friday`) and compared mean `Units_Sold` and `Remaining_Stock`.
- **Solution & Findings:**
  - **Average Units Sold:** **96.74 units** on weekdays vs. **97.51 units** on weekends (`+0.77` units).
  - **Average Remaining Stock:** **21.12 units** on weekdays vs. **21.85 units** on weekends (`+0.73` units).
  - **Actionable Takeaway:** Sales and leftover stock remain virtually flat between weekdays and weekends; businesses should **avoid inflating weekend order quantities** based on assumed weekend surges and rely on SKU-level historical demand instead.

![Average Units Sold vs Remaining Stock (Weekday vs Weekend)](images/q15_weekday_vs_weekend_movement.png)

---

## 💡 Executive Summary & Recommendations

| Priority Area | Key Evidence from Data | Recommended Operational Action |
| :--- | :--- | :--- |
| **1. Batch Sizing & Prep Control** | **Overproduction** drives `33.8%` of incidents at `19.50 units/record`; **Prepared Food** generates `28.9%` of total waste (`9.47%` waste-to-sales ratio). | Shift Prepared Food counters (especially in **Supermarkets** & **Cloud Kitchens**) to smaller, staggered cooking batches tied to rolling demand. |
| **2. Safety-Stock Optimization** | **Remaining Stock** correlates at **$r = 0.943$** with **Waste Quantity**; weekday vs. weekend sales differ by `< 0.8%`. | Tighten daily procurement caps, eliminate blanket weekend stock increases, and enforce strict FEFO rotation. |
| **3. Weather-Aware Ordering** | **Rainy days** average **12.08 units** of waste vs. **3.00–5.45 units** on clear/hot days. | Integrate 48-hour weather forecasts into perishable ordering and prep schedules to scale down volume ahead of rain. |
| **4. Dynamic Markdowns & Donations** | Promotional items account for only **16.2%** of remaining stock and **17.8%** of waste; majority of surplus goes undonated. | Trigger automated end-of-day flash discounts on short-shelf-life stock and expand food-bank donation workflows for safe unsold surplus. |

---

## 🚧 Limitations & Future Scope

### Limitations
1. **Single-Year Scope:** Analysis is restricted to `8,000` records across calendar year `2025`.
2. **Observational Patterns:** Findings establish statistical associations (e.g., promotions, weather) rather than causal proof.
3. **Unobserved Financial & Turnover Metrics:** Unit costs, retail prices, and exact intraday stockout timestamps are not present in the dataset.

### Future Scope
1. **Financial Loss Modeling:** Incorporate unit cost and retail margin data to quantify dollar-value waste loss and promotion ROI.
2. **Predictive Demand & Waste Forecasting:** Train machine learning models (e.g., Gradient Boosting / Random Forest) using weather, promotion, shelf life, and calendar features to flag high-waste risk batches prior to procurement.
3. **Multi-Year Seasonality:** Expand across multi-year operational logs to validate holiday and seasonal spikes (such as October and July).

---

## 🚀 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/Food-Waste-Analysis.git
   cd Food-Waste-Analysis
   ```
2. **Install required dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. **Launch the notebook:**
   ```bash
   jupyter notebook Food_Waste_Analysis.ipynb
   ```
