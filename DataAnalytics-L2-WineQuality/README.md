# Level 2, Task 2: Wine Quality Prediction

- **Intern:** Malaika Saleem
- **Track:** Data Analytics
- **Program:** Oasis Infobyte Internship (OIBSIP)

## Objective

Train and compare multiple classification models (Random Forest, SGD and SVC) that predict the quality of red wine from its physicochemical properties such as acidity, density and alcohol content.

## Dataset

- Red Wine Quality dataset from the UCI Machine Learning Repository (`winequality-red.csv`)
- 1599 rows and 12 columns (11 chemical features and the quality score)
- 1359 rows remain after removing 240 duplicate rows

## Tech Stack

Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Project Workflow

1. Loaded the dataset and checked its structure, null values and duplicates
2. Removed 240 duplicate rows to avoid data leakage
3. EDA: feature distributions, class distribution of quality scores and a correlation heatmap
4. Discussed class imbalance (quality scores 3, 4 and 8 are very rare)
5. Feature engineering: grouped quality into Good (>= 6) and Bad (<= 5)
6. Stratified 80/20 train/test split
7. Standardised the features with StandardScaler
8. Trained three classifiers: Random Forest, SGD Classifier and SVC
9. Evaluated each model with accuracy, precision, recall, f1-score and a confusion matrix
10. Plotted the Random Forest feature importance and compared all models

## Results

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Random Forest | 0.768 | 0.800 | 0.750 | 0.774 |
| SGD Classifier | 0.724 | 0.748 | 0.722 | 0.735 |
| SVC | 0.754 | 0.781 | 0.743 | 0.762 |

## Key Findings

- Random Forest was the best model on all four metrics, so it is the most suitable for deployment here.
- Alcohol, sulphates and volatile acidity are the most important features for predicting wine quality.
- Grouping the quality scores into good and bad gave balanced classes and a more reliable evaluation.

## Files

- `Malaika_Saleem_L2_Task2.ipynb`: main notebook with code and explanations
- `wine+quality/winequality-red.csv`: dataset

## How to Run

1. Install the libraries: `pip install pandas numpy matplotlib seaborn scikit-learn`
2. Open `Malaika_Saleem_L2_Task2.ipynb` in Jupyter Notebook or VS Code
3. Run all cells from top to bottom

## Demo and Post

- Demo video: (link will be added)
- LinkedIn post: (link will be added)


