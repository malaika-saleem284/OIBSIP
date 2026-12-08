# 👥 Customer Segmentation Analysis using RFM and K-Means

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-KMeans-F7931E?logo=scikitlearn&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-4c72b0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

> **Oasis Infobyte Internship (OIBSIP)** · Data Analytics Track · Level 1 – Task 2

---

## 📌 Project Overview
This project segments the customers of a UK-based online retailer into distinct groups based on their purchasing behaviour. Using **RFM analysis (Recency, Frequency, Monetary)** and **K-Means clustering**, customers are grouped into four actionable segments, each with a tailored marketing strategy.

## 📂 Dataset
| Attribute | Details |
|-----------|---------|
| **Source** | [E-Commerce Data – Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data) (UCI Online Retail) |
| **Records** | 541,909 transactions (392,692 after cleaning) |
| **Customers** | 4,338 unique customers |
| **Time Period** | December 2010 – December 2011 |

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, scikit-learn (StandardScaler, KMeans)
- **Environment:** Jupyter Notebook (VS Code)

## 🔍 Analysis Workflow
1. **Data Loading & Quality Check** – missing values, duplicates, cancellations, invalid quantities and prices
2. **Data Cleaning** – removed 149,217 invalid rows, fixed data types, created `TotalPrice`
3. **Descriptive Statistics** – average purchase value, purchase frequency, customer lifetime value
4. **RFM Feature Engineering** – Recency, Frequency and Monetary for every customer
5. **Preprocessing** – log transformation to reduce skewness, then `StandardScaler`
6. **Elbow Method** – selected K = 4 as the optimal number of clusters
7. **K-Means Clustering** – assigned each customer to a segment
8. **Cluster Profiling & Visualisation** – scatter plots, customer counts and revenue share per segment
9. **Marketing Recommendations** – a targeted action for each segment

## 🧩 Customer Segments
| Segment | Customers | Avg Recency | Avg Orders | Avg Spend | Revenue Share |
|---------|-----------|-------------|------------|-----------|---------------|
| 🏆 **Champions** | 713 | 12 days | 13.8 | £8,088 | **64.9%** |
| ⚠️ **At-Risk Regulars** | 1,166 | 72 days | 4.1 | £1,802 | 23.6% |
| 🌱 **New Customers** | 837 | 18 days | 2.2 | £557 | 5.2% |
| 💤 **Lost Customers** | 1,622 | 182 days | 1.3 | £341 | 6.2% |

## 💡 Key Insights
- **Only 16% of customers (Champions) generate 64.9% of total revenue.**
- Champions and At-Risk Regulars together account for almost **89% of revenue**.
- **Lost Customers are the largest group (37%)** but contribute only 6.2% of revenue.
- Customers who order more frequently consistently spend more.

## ✅ Marketing Recommendations
1. **Champions** – retain with a VIP loyalty programme, early access and exclusive offers.
2. **At-Risk Regulars** – win back with personalised "we miss you" emails and time-limited offers.
3. **New Customers** – build loyalty with a welcome series and a discount on the next order.
4. **Lost Customers** – use only low-cost reactivation campaigns, as their return value is low.

## 📁 Project Structure
```
DataAnalytics-L1-CustomerSegmentation/
├── Malaika_Saleem_L1_Task2.ipynb   # Complete analysis notebook
├── data.csv                        # Dataset
└── README.md                       # Project documentation
```

## ▶️ How to Run
```bash
git clone https://github.com/malaika-saleem284/OIBSIP.git
cd OIBSIP/DataAnalytics-L1-CustomerSegmentation
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook Malaika_Saleem_L1_Task2.ipynb
```

## 🎥 Demo & Post
- **LinkedIn Post (with demo video):** [View Post](https://lnkd.in/p/ePVBWsYF)

## 👩‍💻 Author
**Malaika Saleem**
Data Analytics Intern – Oasis Infobyte
[LinkedIn](https://www.linkedin.com/in/malaika-saleem-311030428) · [GitHub](https://github.com/malaika-saleem284)