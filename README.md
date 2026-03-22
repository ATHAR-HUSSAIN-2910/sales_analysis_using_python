# 📊 Retail Sales Data Analysis 

## 🏢 Project Overview
This project is an end-to-end data analysis of a relational retail sales dataset encompassing 25,000 orders, 3,000 customers, and 250 products. The objective is to perform rigorous data cleaning, ensure relational integrity, and extract actionable business insights regarding sales trends, profitability, and customer segments.

## 🛠️ Tech Stack
* **Python** (Pandas, NumPy) for Data Cleaning & EDA
* **Matplotlib & Seaborn** for Data Visualization
* **Jupyter Notebooks** for interactive analysis

## 📂 Project Structure
* `datasets/`
  * `raw_data/` - Original, uncleaned datasets.
  * `clean_data/` - Processed datasets ready for analysis.
* `notebooks/`
  * `01_Data_cleaning.ipynb` - Handles missing values, validates logical business rules (e.g., Profit/Discount calculations), and ensures relational integrity.
  * `02_Exploratory_Data_Analysis.ipynb` - Deep dive into KPIs, category performance, and geographic distribution.
  * `03_Data_Visualization.ipynb` - Executive summary and polished visual storytelling of sales trends.

## 🏆 Key Business Findings
* **Most Profitable Category:** Office Supplies leads with a 23% profit margin despite not having the highest total sales volume.
* **Top Performers:** Desk and Notebook sub-categories command premium 25–27% margins.
* **Discount Threshold:** Discounts above 30% are actively causing losses ($392K in detected losses).
* **Geographic Strength:** Germany represents the #1 market, with Munich as the top-revenue city.

## 🚀 How to Run
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Launch Jupyter and run the notebooks in order (01 -> 02 -> 03).
