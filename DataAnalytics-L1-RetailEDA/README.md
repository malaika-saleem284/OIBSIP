# 📊 Exploratory Data Analysis on Retail Sales Data

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

> **Oasis Infobyte Internship (OIBSIP)** · Data Analytics Track · Level 1 – Task 1

---

## 📌 Project Overview
This project performs a complete **Exploratory Data Analysis (EDA)** on four years of retail transaction data from a US superstore. The goal is to uncover sales trends, seasonal patterns, customer behaviour and product performance, and to turn these findings into **actionable business recommendations**.

## 📂 Dataset
| Attribute | Details |
|-----------|---------|
| **Source** | [Superstore Dataset – Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) |
| **Records** | 9,994 rows × 21 columns (9,993 after cleaning) |
| **Time Period** | January 2014 – December 2017 |
| **Key Columns** | Order Date, Segment, Region, Category, Product Name, Sales, Quantity, Discount, Profit |

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook (VS Code)

## 🔍 Analysis Workflow
1. **Data Loading & Inspection** – shape, data types, missing values
2. **Data Preparation** – datetime conversion, data type correction, duplicate removal
3. **Descriptive Statistics** – mean, median, mode and standard deviation
4. **Time Series Analysis** – monthly and quarterly sales trends
5. **Customer Analysis** – distribution by segment and region
6. **Product Analysis** – top 10 best-selling products and revenue by category
7. **Correlation Analysis** – heatmap of numerical variables
8. **Discount Impact Analysis** – average profit at each discount level
9. **Conclusion** – key findings and business recommendations

## 💡 Key Insights
| Area | Finding |
|------|---------|
| 📈 **Growth** | Sales grew steadily, with Q4 rising from ~$180K (2014) to ~$280K (2017) |
| 📅 **Seasonality** | September, November and December are peak months; January and February are the weakest |
| 👥 **Customers** | Consumer is the largest segment (409 customers); West and East are the strongest regions |
| 📦 **Products** | Office Supplies sell the most units, but Technology earns the highest revenue ($836,154) |
| 💸 **Discounts** | Discounts do not increase sales, and **every discount of 30% or more results in a loss** |

## ✅ Business Recommendations
1. **Cap discounts at 20%** – higher discounts caused losses at every level, with the worst at 50% (-$311 per order).
2. **Plan for seasonality** – increase stock and marketing before Q4, and run targeted campaigns in Q1 to reduce the post-holiday drop.
3. **Prioritise Technology** – promote high-value tech products and bundle them with fast-moving office supplies to raise average order value.
4. **Expand weaker markets** – target the South region and the Corporate and Home Office segments with tailored offers.

## 📁 Project Structure 


## ▶️ How to Run
```bash
git clone https://github.com/malaika-saleem284/OIBSIP.git
cd OIBSIP/DataAnalytics-L1-RetailEDA
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook Malaika_Saleem_L1_Task1.ipynb
```

## 🎥 Demo & Post
- **LinkedIn Post (with demo video):** [View Post](https://lnkd.in/p/ePVBWsYF)

## 👩‍💻 Author
**Malaika Saleem**
Data Analytics Intern – Oasis Infobyte
[LinkedIn](https://www.linkedin.com/in/malaika-saleem-311030428) · [GitHub](https://github.com/malaika-saleem284)