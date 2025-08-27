# 🌍 Business Intelligence Project: Climate Change Data

## 📖 Project Overview
This project explores **climate change data** using a business intelligence (BI) approach.  
The analysis focuses on temperature change, CO₂ emissions, and renewable/non-renewable energy production, with the goal of identifying global trends and providing policy-relevant insights.


---

## 📂 Data Sources
Datasets were obtained from the [IMF Climate Data Portal](https://climatedata.imf.org/pages/access-data):

- **Annual Surface Temperature Change** (1961–2021, 224 countries)  
- **Renewable & Non-renewable Energy Generation** (2000–2022, 220 countries)  
- **CO₂ Emissions by Industry & Country** (1995–2018, 66 countries, 45 industries)  

---

## 🎯 Analytical Questions
1. Which countries are most affected by climate change (temperature rise)?  
2. What is the correlation between CO₂ emissions and climate change?  
3. What is the correlation between CO₂ emissions and renewable vs. non-renewable energy?  
4. Which industries contribute the most to CO₂ emissions, and which countries are most impacted?  
5. How can renewable energy strategies be proposed to key countries based on current energy profiles?  

---

## 🗄️ Data Modeling
- **Star schema design** with two fact tables:  
  - **Fixed data fact table** (temperature, renewable/non-renewable energy, aggregated by country/year)  
  - **Dynamic data fact table** (CO₂ emissions by industry)  
- **Dimension tables** include countries, industries, and time.  
- This design avoids redundancy and supports flexible analysis across dimensions.  

---

## ⚙️ Data Processing
Implemented in `data_preprocessing.ipynb`:
- **Transformation**: reshape datasets, drop irrelevant columns, derive attributes  
- **Integration**: unify country codes (ISO3), merge datasets  
- **Cleaning**: handle missing values, duplicates, and harmonize names  
- **Export**: final processed CSVs (ready for Tableau)  

---

## 📊 Key Insights
- **Temperature rise** is most severe in Europe.  
- A **small group of countries** are responsible for the majority of global CO₂ emissions.  
- **Energy generation** shows heavy reliance on non-renewables in top-emitting nations.  
- **Industries with highest emissions**:  
  1. Electricity, Gas, Steam & Air Conditioning  
  2. Basic Metals  
  3. Non-Metallic Minerals (cement, glass)  
  4. Land Transport & Pipelines  
  5. Coke & Refined Petroleum Products  
- **Proposed renewable strategies** include solar and wind for the US, hydro & solar for China, offshore wind for Japan, hydro for Russia, and decentralized solar for India.  

---

## 🖥️ Running the Project

- Data preprocessing is performed using **Python 3.11.8**  
- Install dependencies:
  ```bash
  pip install -r requirements.txt
